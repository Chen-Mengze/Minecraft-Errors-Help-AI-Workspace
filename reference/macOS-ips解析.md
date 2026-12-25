# macOS `.ips` 崩溃报告解析

Apple ReportCrash 生成的 `.ips`（如 `bug_type 309`）是与 `hs_err` 等价的 OS 级崩溃取证文件，不是「待取的外部日志」。文件为两行 JSON：第 1 行头信息（`bug_type`／`app_name`／`timestamp`／`name`／`bundleID`），其后为完整报告体。

## 字段表

| 字段 | 含义 | 判读用途 |
|---|---|---|
| `bug_type` | 报告类型（309 = 进程崩溃/异常终止） | 确认是崩溃报告而非普通日志 |
| `procName` / `pid` / `parentProc` | 进程名与 PID | 对应启动器日志中的进程 |
| `captureTime` | 抓取时刻 | 与 `latest.log` 末行比对先后（同秒只作时点参考，不作归责） |
| `exception.type` | `EXC_BAD_ACCESS`／`EXC_BAD_INSTRUCTION`／`EXC_CRASH`／`EXC_BREAKPOINT` 等 | 异常类别 |
| `exception.signal` | `SIGSEGV`／`SIGBUS`／`SIGABRT`／`SIGILL` 等 | 与退出码 `128+n` 互证 |
| `exception.codes[1]` | 故障指令字（ARM64 陷阱类） | 反解 DCPS1/BRK/HLT/SVC，区分主动陷阱与非法取指 |
| `exception.esr` | ESR 寄存器值（ARM64，如 `0x92000007`） | EC=[31:26]：0x00 陷阱类、0x15 SVC、0x20/0x21/0x24 取指中止、0x25–0x2C 数据中止 |
| `termination.namespace` / `code` | `SIGNAL` + 信号号，或 `EXIT` + 退出码 | 终止方式；`SIGNAL` 且退出码=128+n |
| `faultingThread` | 崩溃线程在 `threads[]` 中的下标 | 定位崩溃线程，勿只看文件头 |
| `threads[i].name` / `legacyInfo.threadTriggered.name` | 线程名 | 如 `Java: C2 CompilerThread0`、`Java: Render`、`Java: main` |
| `threads[faultingThread].frames[]` | 栈帧：`imageIndex`／`imageOffset`／`symbol`／`symbolLocation` | 还原 hs_err 等价 Native frames |
| `usedImages[]` | 已加载镜像：`base`／`size`／`path`／`name` | `pc`／`lr` 落点判定（归属门槛） |
| `threadState.pc` / `threadState.lr` | 寄存器（部分样本含） | 不落任何镜像＝无 Problematic frame |

## 信号 / 退出码（macOS，128 + signal）

| signal | 编号 | 退出码 | 备注 |
|---|---|---|---|
| SIGHUP | 1 | 129 | 终端挂断 |
| SIGINT | 2 | 130 | 中断 |
| SIGQUIT | 3 | 131 | 退出 + core |
| SIGILL | 4 | 132 | 非法指令（含 EXC_BAD_INSTRUCTION） |
| SIGTRAP | 5 | 133 | 陷阱（BRK/DCPS） |
| SIGABRT | 6 | 134 | `abort()`，常见 `___BUG_IN_CLIENT_OF_LIBMALLOC...` 断言 |
| SIGBUS | 10 | 138 | 总线错误（对齐/非法地址） |
| SIGKILL | 9 | 137 | 被杀（含 OOM killer/强杀） |
| SIGSEGV | 11 | 139 | 段错误 |
| SIGPIPE | 13 | 141 | 管道破裂 |
| SIGTERM | 15 | 143 | 终止 |

## ARM64 陷阱指令反解（`exception.codes[1]` / `esr`）

- `esr` 的 EC（bits 31:26）：`0x00`＝未知原因类（多为 `brk`/`hlt`/`dcps` 陷阱指令）；`0x15`＝AArch64 `svc`；`0x20`/`0x21`/`0x24`＝取指中止；`0x25`–`0x2C`＝数据中止（`0x24`/`0x25` 等按 ISS 低 6 位取 DFSC 故障码）。
- `codes[1]` 低 32 位即指令字（`0xD4000001`＝`svc #0`；`0xD4200000`＋imm16＝`brk #imm`；`0xD4400000`＋imm16＝`hlt #imm`；`0xD4A00001` 类＝`dcps1`）。

## 可复用解析脚本

```python
import json, sys

def parse_ips(path):
    with open(path, "r", encoding="utf-8", errors="replace") as f:
        head = json.loads(f.readline())
        body = json.loads(f.read())
    return head, body

def summarize(path):
    h, b = parse_ips(path)
    exc = b.get("exception", {})
    term = b.get("termination", {})
    imgs = b.get("usedImages", [])
    ft = b.get("faultingThread")
    threads = b.get("threads", [])
    th = threads[ft] if isinstance(ft, int) and 0 <= ft < len(threads) else {}
    name = (th.get("legacyInfo") or {}).get("threadTriggered", {}).get("name") or th.get("name")
    print("bug_type:", h.get("bug_type"), "| proc:", b.get("procName"), "| pid:", b.get("pid"))
    print("captureTime:", b.get("captureTime"))
    print("exception:", exc.get("type"), exc.get("signal"), "codes:", exc.get("codes"), "esr:", exc.get("esr"))
    print("termination:", term.get("namespace"), term.get("code"))
    print("faultingThread:", ft, name)
    for fr in (th.get("frames") or [])[:12]:
        idx = fr.get("imageIndex")
        img = imgs[idx].get("name") if isinstance(idx, int) and 0 <= idx < len(imgs) else "?"
        print("  ", img, fr.get("symbol") or hex(fr.get("imageOffset", 0)), fr.get("symbolLocation"))
    if not (th.get("frames")):
        print("  frames: [] -> 无 Java frames")
    ts = th.get("threadState") or {}
    for reg in ("pc", "lr"):
        if reg in ts:
            addr = ts[reg]
            hit = None
            for im in imgs:
                base = im.get("base", 0); size = im.get("size", 0)
                if base <= addr < base + size:
                    hit = im.get("name"); break
            print(f"  {reg}={hex(addr)} -> {hit or '不落任何 usedImages'}")
    return b

if __name__ == "__main__":
    summarize(sys.argv[1])
```

## 固定判读顺序

1. 看 `bug_type`、`procName`／`pid`、`captureTime`，确认是本次进程的 OS 级崩溃报告。
2. 看 `exception`／`termination`：`namespace=SIGNAL` 对应 `128+signal` 退出码（HMCL 等的 exit code 可互证）。
3. 用 `faultingThread` 取线程名与 `frames`；逐帧映射 `usedImages[imageIndex]` 还原 hs_err 等价 Native frames。
4. 有 Java 帧且栈落 libjvm 内部线程 → 走执行 2 的 JVM 级判定；落 native/驱动镜像 → 方向=驱动/系统库，不归 MOD。
5. `frames: []` 且 `pc`／`lr` 均不落任何 `usedImages`（含 libjvm）→ 无 Problematic frame，不可定性到 JDK 或 MOD：按「日志断尾且已附 `.ips`」三段输出，指向 macOS 控制台／系统日志核查，不下达 `hs_err` 补采。
6. 与 `latest.log` 末行同秒只说明时点，不作归责证据；启动器自带的崩溃归因（如 `Crash reason unknown`、MODMIXIN_FAILURE）须与 `.ips` 复核。

## 归责边界

- `.ips` 是 OS 报告，不得写成「请去系统控制台取日志」的待补材料。
- 判据以 `pc`／`lr` 所落镜像为准：落 libjvm 内部线程 = JDK 自身；落驱动/native 库 = 驱动/系统库；不落任何镜像 = 无法定性，不列 MOD、不给方向枚举。
- 不在分析环境执行 `.ips` 中任何命令；不读取分析环境 Minecraft 安装目录。
