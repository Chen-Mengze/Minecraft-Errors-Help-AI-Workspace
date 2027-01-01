# README · AI 操作速览

> 本文件面向 AI，汇总会话流转、分支速查、补采调用与边界。
> **判定规则以 [`AGENTS.md`](AGENTS.md) 为唯一来源，自带全部静态知识**；本文件仅作导航与速查，不新增、不覆盖、不替代规则。
> 面向人展示的项目说明见 [`README.md`](README.md)。

## 目录

- [会话启动检查（强制前置）](#会话启动检查强制前置)
- [流转](#流转)
- [规则与参考的分工](#规则与参考的分工)
- [采集器（CME 场景强制调用，非 CME 场景按需）](#采集器cme-场景强制调用非-cme-场景按需)
- [边界](#边界)

---

## 会话启动检查（强制前置）

用户会直接删除对话，新对话不继承上下文。**每次会话完全独立，不读取、不继承、不引用任何历史记忆或工作日志，一切判定只依据本次上传样本 + 当前规则文件 + 当场联网核实。**

1. 清理 `work/` 全部中间产物。
2. 若当前运行环境存在历史记忆／工作日志目录，清空其中全部内容（含 `MEMORY.md` 与各 `YYYY-MM-DD.md` 等），保留空目录。
3. 清除非本次上传白名单的遗留样本，并在回复首行打印提醒。
4. 会话进行中与结束时均不得写入工作日志或重建 `MEMORY.md`；规则需长期化时直接改 `AGENTS.md`／`README.md`／`reference/`／`templates/`。

详见 `AGENTS.md`「会话启动检查」。**该检查只在会话开始时执行一次。**

---

## 流转

### 0. 会话启动检查（强制前置）

见上节。每次会话开始、处理指令前执行，且仅执行一次。

### 1. 收料

报错文件来自用户本次手动上传。AI 可把上传文件移动到工作区内合适位置并解压到 `work/` 处理，但诊断期间不得改名、删除用户上传的原件；不主动扫描工作区找样本，**也不得去分析环境游戏目录找实例／jar／assets 做核对**（报告来自其他机器）。

### 2. 定性

按 `AGENTS.md` 第 1 步判定样本类型（JVM 级 / 普通异常 / 运行栈），走对应分支。

### 3. 解析

执行 0→4，只产出四段结论，不写分析过程。按命中条件分流：

#### 3.1 执行 2：JVM 级 native OOM 与「提交上限耗尽」子型

命中 `malloc failed`／`arena.cpp`／`Chunk::new` 且 `AvailPageFile` 近 0 时，必须据 `hs_err` `Memory:` 段分型：

- **判据**：`current process commit charge ("private bytes")` 的 current／peak 高企并逼近 `TotalPageFile size`（`TotalPageFile` 处于系统提交上限量级、`peak` 持平 `current`）→ 判「提交上限耗尽」子型，瓶颈是虚拟页提交额度被占满。
- **处置指向**：提交额度被占满，重启至多临时缓解且很大可能无法根治；必要时排查 OS 提交相关情况（系统级提交占用来源、提交限额与页面文件配置，由报送方在其机器上核查）。
- **禁止**：不把重启当确定解法下达、不据 `AvailPageFile` 近 0 就写磁盘空间不足／页面文件无法增长，也不把加页面文件／清磁盘／降 `-Xmx` 当解法下达；不归责 MOD、不套 JDK 发行版方向。

#### 3.2 执行 3-f / 3-g：配方解析与 CME/IOOBE 补采

命中执行 3-f（配方解析缺配方 ID）或 3-g（CME/IOOBE 迭代器失效）时，必须调用对应 Skill 工具（`cme-suck-my-duck`）生成补采指引，不等用户提醒；3-g 的参数须按 skill 规范核实字段、以容器模式单趟生成（注入趟仅在字段名无法核实／容器不可插桩／确有方法层目标时追加），并核对用户启动脚本。

#### 3.3 并发修改直接定责的两类例外

- **内置知识「线程违规访问直接点名」**：任意 MOD 的线程安全检查／并发诊断器明确报告线程归属不匹配并列出违规调用栈时为例外：直接归责栈中发起违规访问的 MOD、方向=`并发修改`，不归责检查器、不走 3-g 补采；与 `hs_err` 共存且报告更早、线程一致时，以该报告定责。
- **内置知识「CMESuckMyDuck 运行时取证直接点名」**：用户已上传 `CMESuckMyDuck.log`（含 `-old.log`）且同一 `Trace ID` 的 `[Iteration]`／`[Modify]` 记录补齐线程归属与修改调用栈时，按 `Trace ID` 取紧邻 `TracedException`／CME 抛出前、与崩溃迭代同容器实例且时间最近的 `[Modify]` 栈，从迭代入口向调用方方向取第一个发起违规修改的第三方 MOD 帧（排除 `cme_suck_my_duck` 诊断器自身、报告包装者及更早时间点的其它 MOD 修改），直接列该 MOD + 版本 + `并发修改`（注明同线程重入／边遍历边改或跨线程真竞争、被修改容器与 `Trace ID`），处置指向绑定对应 `[Modify]` 记录与调用栈、指向该 MOD 本身，不再写「不应怀疑任何MOD + 并发修改」、不再给补采参数；同链多个第三方 MOD 帧时取最靠近迭代入口、直接触发重入调用的一方；无第三方 MOD 帧或无法区分致崩溃 `[Modify]` 时退回「不应怀疑任何MOD + 并发修改」并说明证据边界。

#### 3.4 macOS `.ips`

macOS `.ips`（Apple ReportCrash，如 `bug_type 309`）是 OS 级崩溃报告，按 `exception`／`termination`／`faultingThread`／`frames`／`usedImages` 判读；附 `.ips` 的断尾按「日志断尾且已附 `.ips`」三段输出。

#### 3.5 执行 3-h：OOM／堆耗尽

含被 `*CrashHandler` / `X has crashed!` 包装者。沿 `Caused by` 下挖到 OOM，方向固定为堆内存耗尽，不归责栈顶/包装者 MOD、不套 JDK 发行版方向。

#### 3.6 执行 3-i：OptiFine 类缺失

凡 `NoClassDefFoundError`／`ClassNotFoundException` 由 OptiFine 导致一律归责 OptiFine，不归责引用方 MOD；须有因果证据，缺失类属第三方自有包且 OptiFine 仅正常加载时不适用。

#### 3.7 执行 3-j：Mixin 注入失败

- **倒查**：crash-report 头部异常只是 Broken mod state 的次生表现，须从 `latest.log` 从下往上倒查更早的 `MixinTransformerError`／`Critical injection failure`／`InvalidImplicitDiscriminatorException` 注入失败链并成片伴随 `broken mod state` 日志；不归责头部异常 MOD，`Reference map`／`No refMap loaded` 警告不作判据。
- **核实真实注入点**：栈中回调方法名不是 `@Inject` 目标，须查注入失败 MOD 公开源码的 `@Inject(method=..., at=@At(target=...))` 或 dump 反编译确定被注入的方法与目标指令，不得据回调名臆断版本问题。
- **3-j1**：查 `debug.log` 中同一目标类无先改证据 → 归责注入失败方版本/映射不匹配（列出全部注入失败方与不匹配两方）。
- **3-j2**：有先改痕迹（`Cancelled mixin`／`Discarding`／`@Overwrite`／方法重命名／同目标类更早 mixin 命中，**或 dump 注入前快照中 `@At` 目标指令被 coremod／transformer 改写为 `invokedynamic`／别的指令**）且版本匹配 → 归责先改注入点的 MOD，方向=`Mixin注入点被先改`，coremod 改写从 `BootstrapMethods` bootstrap 结合 `Found library file`／coremod 插桩日志定位先改方。
- **先改方未知**：写「未知」，不得倒推版本问题；不得一句收尾，须给 Mixin 导出补采参数（`-Dmixin.debug.export=true`／`-Dmixin.dumpTargetOnFailure=true`／`-Dmixin.debug.export.filter=**<目标类简名>*`，加在主类之前，产物在 `.mixin.out/`），让用户复现后上传目标类的注入后导出与 dump，据 `@MixinMerged` 来源或 `BootstrapMethods` 定位先改方，属补采非修复；用户已上传 `.mixin.out` dump 时直接据此判读、不重复要求。
- **3-j3（同优先级对等冲突）**：若异常为 `cannot inject into ... merged by ... with priority N` 且注入方与 merged-by 方 priority 相等（源码 `checkPriority=targetPriority<mixinPriority` 要求注入方严格大于才通过，相等即抛错），则两方无高低可裁决、属对等冲突，不归责单一方、直接列出冲突双方（注入失败方 + merged-by 方，各带版本），方向=`Mixin注入点合并冲突-同优先级`，处置指向两方在该注入点的兼容／协调关系、由报送方核查、不下删改决定；仅注入方 priority 严格低于 merged-by 方时归 j2 先改方。

#### 3.8 执行 3-k：配置文件读写失败

`latest.log` 头部异常之前存在更早的配置类读/写自身 config 失败链——目录写入被拒（`AccessDeniedException`／`WritingException`，须两个及以上不同 MOD 的 config 在同一目录同时失败）或配置文件损坏导致读取拒绝（`ParsingException`／`JsonParseException` 等，单 MOD 即可成立）——判为外部文件问题，不归责头部栈 MOD 与配置类所属 MOD；companion plugin 的 `may be out of date` 是次生噪声、不按 3-j 判版本问题。

#### 3.9 执行 3-l：第三方解析器元数据解析线索

解析器（含诊断工具重定位的 shaded 解析器，其包名在原解析器包名前叠加工具自身包路径）点名具体 `<jar>`／`<文件>` 的 `ParsingException`／`JsonParseException` 等是可追查线索、不得当噪声丢弃：解析器归属 ≠ 元数据缺陷归属，归责/追查指向被点名 MOD 而非解析器所属工具，从头部提取 MOD+版本与缺陷类型；工具捕获后继续（后续 `Parsed N mod(s)`）→ 非致命副作用线索、不改主崩溃归责，但须在结论中列出「可追查线索：被点名 MOD + 缺陷类型」并用联网公开来源核实；致 MOD 未加载/中止时按元数据缺失常规判定。

#### 3.10 执行 3-m：Mixinextras 内嵌版本冲突

Mixin 转换阶段崩溃且 `Caused by` 落 `com.llamalad7.mixinextras.*` transformer 的版本错配异常（`FactoryRedirectWrapperMixinTransformer.transform` 的 `ClassCastException`／`NoSuchMethodError`／`NoClassDefFoundError` 等）：

- 不按 3-j 判注入点、不查源码/dump，**直接查 `latest.log` mod 列表**。
- 凡以 `\--`／`|--` 子依赖内嵌了出错版本 mixinextras 的 MOD **统统是凶手、列全不合并**（内嵌项名可能为 `mixinextras` 或 Maven 坐标形式 `com_github_llamalad7_mixinextras`，两者等价）。
- 出错版本由栈顶 `mixinextras-<版本>-*.jar`／`com_github_llamalad7_mixinextras-<版本>-*.jar` 与 `Initializing MixinExtras ... version=<版本>` 交叉确认。
- 方向=`Mixinextras内嵌版本冲突`；不因栈顶是 mixinextras 库帧写「未知」，不归责库本身。
- **前置条件**：异常之前不存在 mod 列表／依赖校验类 ERROR（`Missing or unsupported mandatory dependencies:`／`Unsupported installed optional dependencies:`／`Mod Sorting failed` 等）。若建层 `ResolutionException` 等加载器建层异常之前已有此类 ERROR，属「加载器校验失败中止路径次生」（见 `AGENTS.md`）：以更早 ERROR 为根因（依赖缺失／不满足：请求方、缺失方 modId、期望范围、实际版本），异常仅记次生证据，不套本条、不按异常点名模块定性。

#### 3.11 执行 3-n：跨版本 coremod 类缺失

缺失类属 FML coremod 接口包族且异常链落 coremod 扫描/加载 → 方向=`MOD版本不匹配-跨版本coremod`；基于不可拆的基础（coremod 实现类的接口包族须与实例运行时的接口包族一致，不一致即错配）归责接口包族不符的那一个 coremod MOD（本质 MOD 导致，不写「未知」），方向由「缺失接口包族 ↔ 实例接口包族」推出、双向通用、不绑定具体案例，不归责 FML/OptiFine/引用方。

#### 3.12 执行「日志级别不足时的通用补采」

跨分支总则，不绑定单一报错类型。凡 info 级别不足以定位责任对象/还原顺序/确认细节、需要 DEBUG/TRACE 级信息（coremod 加载顺序、mixin 命中顺序、更早的 DEBUG 异常等），不得以「未知」收尾，随结论给高日志级别 `debug.log` 方案：`log4j2.xml` 放 `config/`，HMCL 游戏特定设置（非全局）填 `-Dlog4j2.formatMsgNoLookups=false -Dlog4j.configurationFile=config/log4j2.xml`，复现退出后上传 `logs/debug.log` 并据对应 DEBUG 记录判读；已上传则直接判读、不重复要求。

Recipe Output／CME skill／Mixin 导出等专用路径按各自规则走、可并用。

#### 3.13 执行 3-o：字节码校验失败 `VerifyError`

- **硬证据**：先反汇编异常自带的 `Bytecode:`／`Stackmap Table` → 方向=`MOD字节码损坏`。
- **责任边界**：transformer 串行不可分层、VerifyError 只打印最终校验结果 → 具体责任方不写成定论（转换队列／同名 coremod／联网案例仅作线索）。
- **定位责任方**：给 LaunchWrapper 调试三件套 `-Dlegacy.debugClassLoading=true -Dlegacy.debugClassLoadingFiner=true -Dlegacy.debugClassLoadingSave=true`（可加 `-Dlog4j2.formatMsgNoLookups=false`）。
- **取件**：复现后收集游戏目录 `CLASSLOADER_TEMP`（回退 `CLASSLOADER_TEMP1`…`CLASSLOADER_TEMP10`；10 个已存在则停用并打印 `DEBUG_SAVE enabled, but 10 temp directories already exist, clean them and try again.`）下目标类字节码做 diff／分层对照。
- **落盘范围**：标准 LaunchWrapper 每类仅落盘最终态（`<transformedName>.class`），逐 transformer 快照仅部分改造版 `Finer+Save` 额外落盘（`_000_pretransform`／`_NNN_<transformer>`）。
- **排除项**：不加 `-Dmixin.dumpTargetOnFailure=true`（VerifyError 不触发）、不用 agent `dump-classes` 作分层定位（仅最终态）；日志 DEBUG/FINEST 被 `-cp` 顺序吞掉时按通用补采 `log4j2.xml` 落 `debug.log`。

#### 3.14 执行 3-p：ZipFS 输出 jar 只读／Fabric 重映射 `can't be written`

该 IOException 仅在 ZipFS `isReadOnly()`（JDK `readOnly = forceReadOnly || multiReleaseVersion.isPresent() || !Files.isWritable(zfpath)`；Windows `checkAccess(WRITE)` 含 ACL／DOS 只读属性／`GetVolumeInformation` 卷只读标志，任一 IOException 被吞为 false）为真时抛出，不得只按「目录无写权限」归因；分两型：

1. **目录/文件权限型**。
2. **系统磁盘/卷信息异常型**：日志无 `Incomplete remapped file found!` WARN、ZipFS 已 `CREATE_NEW` 成功建出空 zip 却在写能力探测失败，典型诱因是机器码修改/HWID 篡改类操作破坏系统磁盘/卷信息；以「磁盘管理」`diskmgmt.msc` 截图卷列表大量列缺失／分区块只剩容量无状态文字／整块全白无卷显示为判据。

方向=`外部问题-文件写入失败（ZipFS 只读）`并注明分型，两型均归外部环境、不归责任何 MOD／加载器／JDK；②型处置指向系统磁盘/卷状态（由报送方在故障机上核查）并让其提供「磁盘管理」截图，不下删改决定。

### 4. 输出与清理

直接在对话中给出结论，格式见 `templates/结论模板.md`。**不写结果文件、不建结果目录。** 日志断尾时改用「日志断尾／系统信息／结论」三段。结论输出后立即移除 `work/` 下本次产生的全部中间产物（解压日志、临时片段等），仅保留 `work/.gitkeep`。

### 5. 原件处置

诊断完成后用户可指示清理原件（直接删除）；未指示前原件保留，也可由 AI 移入 `archive/` 归档。诊断期间原件不得改名或删除。

---

## 规则与参考的分工

### 最高优先：加载生命周期一损俱损（执行 3-0）

modloading 段有异常打断生命周期事件（RegisterEvent／CONSTRUCT／CONFIG_LOADING 等抛出、`Failed to register some entries`+`Rolling back to VANILLA state`、`Failed to wait for future ... initialization`、`ModLoadingException`）并成片 `Cowardly refusing to send event ... to a broken mod state` 时，**头部异常与后续全部 ERROR 都是次生无效**，归责只落到**主要打断者**（时间最早、自身即致命者），后续异常默认次生、无独立证据不并列，不归责头部栈 MOD 与后续被拖累 MOD。3-j／3-k 为本条子类，命中仍按各自特例分型；无打断证据不得套用。

**加载器校验失败中止路径次生（通用防误判）**：FML `ModSorter.sort` 的依赖校验（`verifyDependencyVersions`）检出 `Missing or unsupported mandatory dependencies:`／`Unsupported installed optional dependencies:` 等失败项时只打 ERROR 并返回仅含系统 mod 的 `LoadingModList`；`ModValidator.getModResources()` 随后拼出「系统 mod ＋ 全部 GAMELIBRARY」兜底集合供显示校验失败界面，ModLauncher 在此集合上建层若抛 `ResolutionException` 等异常会抢先终止 main，位置在 ERROR 之后。**之前存在 mod 列表／依赖校验类 ERROR → 以该更早 ERROR 为根因，尾部建层异常仅记次生证据，不按异常点名模块定性、不套 3-m**；之前无此类 ERROR 才按异常本身定性。日志倒查取的始终是「时间最早、自身即致命」的根因，不是文件最底部那一行。

**类路径即 modid**：类缺失（`NoClassDefFoundError`／`ClassNotFoundException`）的全限定类名包路径即 modid，找不到即判该 MOD 缺失／未加载，以 mod 列表核对证实，不存在「改名／重定位」推定。

### 判定规则来源与字节码总则

`AGENTS.md` 是判定规则，**自带全部静态知识**，分析时不依赖外部检索。

**跨分支总则「字节码导出/查看一律调用 Skill」**：凡需核对特定类字节码（注入点、字段/方法名与描述符、映射/reobf、改写结果、`<clinit>` 等），立即加载 `cme-suck-my-duck` 并用 `dump-classes`／`output_class_binary` 生成参数，不等提醒、不自行推断；已有 `.class`／dump 足以判读则直接判读；VerifyError／字节码损坏需分层定位按执行 3-o 走 LaunchWrapper 调试三件套（`CLASSLOADER_TEMP`），不以 agent `dump-classes` 替代。

**全原版帧多 mixin 改写未知态（执行 3-u）优先 `dump-classes`**：崩溃栈全为原版帧、无 MOD 帧可定责且栈顶及同调用链相邻类被多 MOD mixin 改写时，导出栈顶类 + 同链相邻类（含内部类 `$1`）的 `<clinit>` 插桩后字节码离线反推，不只手写 `inject` 单方法入口追运行时调用栈收尾。

### 执行分支速查

- **执行 2「提交上限耗尽子型」**：`AvailPageFile` 近 0 须按 `Memory:` 段的 `commit charge`／`TotalPageFile` 分型，`commit charge` 的 current／peak 逼近 `TotalPageFile`（提交上限量级、`peak` 持平 `current`）即虚拟页提交额度被占满，方向仍为硬件系统-native内存耗尽、不归责 MOD、不套发行版规则，处置指向提交额度被占满、重启至多临时缓解且很大可能无法根治、必要时排查 OS 提交相关情况（系统级提交占用来源、提交限额与页面文件配置，由报送方在其机器上核查），不把重启当确定解法、不写磁盘/页面文件问题、不下加页面文件／清磁盘／降 `-Xmx` 决定。
- **执行 3-f**：配方解析栈（`IForgeRecipeSerializer.fromJson`）缺配方 ID 时引导装 Recipe Output 诊断模组补采，不归责栈中 `*Serializer` 的 MOD。
- **执行 3-g**：CME/IOOBE 迭代器失效调用 `cme-suck-my-duck` skill 补采运行时证据，不归责栈中 MOD；命中「线程违规访问直接点名」（跨模块通用，任意线程安全检查器明确报告线程归属不匹配并列出违规调用栈）或「CMESuckMyDuck 运行时取证直接点名」（已上传 `CMESuckMyDuck.log` 且同一 `Trace ID` 的 `[Modify]` 栈直接点名发起重入／竞争修改的第三方 MOD）时，直接归责该 MOD + 版本 + `并发修改`，注明线程归属、被修改容器与 `Trace ID`，不归责检查器／诊断器自身、不走 3-g 补采，且优先于 `hs_err` 原生帧表面归属。
- **执行 3-h**：OOM／堆耗尽沿 `Caused by` 下挖，方向固定为堆内存耗尽；栈顶的 `*CrashHandler` / `X has crashed!` 是崩溃报告包装者，不归责，也不套 JDK 发行版方向。
- **执行 3-i**：由 OptiFine 导致的类缺失一律归责 OptiFine，不归责引用方 MOD，须有因果证据，缺失类属第三方自有包且 OptiFine 仅正常加载时不适用。
- **执行 3-j**：`latest.log` 的 modloading 阶段若存在更早的注入失败链且随后成片 broken mod state，则 crash-report 头部异常不归责；先核实真实注入点（栈中回调名不是 `@Inject` 目标，查源码注解或 dump 反编译），再按 `debug.log`／dump 分型：
  - **3-j1**：无目标注入点被先改证据 → 归责注入失败方版本/映射不匹配（列出全部注入失败方与不匹配两方）。
  - **3-j2**：版本匹配且目标注入点已被先改（`Cancelled mixin`／`Discarding`／`@Overwrite`／方法重命名／同目标类更早 mixin 命中，或 dump 中 `@At` 目标指令被 coremod／transformer 改写为 `invokedynamic`／别的指令）→ 归责先改方，方向=`Mixin注入点被先改`，coremod 改写从 `BootstrapMethods` bootstrap 结合 `Found library file`／插桩日志定位。
  - **先改方未知**：写「未知」并给 Mixin 导出补采参数（注入后 class 导出 + 失败时目标类 dump，产物 `.mixin.out/`），让用户复现后上传目标类以定位先改方，不下删改决定；已上传 dump 则直接判读。
  - **3-j3**：若注入方与 merged-by 方 priority 相等，则不归责单一方、列冲突双方、方向=`Mixin注入点合并冲突-同优先级`。
- **执行 3-k**：目录写入被拒（多个不同 MOD 的 config 在同一目录同时 `AccessDeniedException`／`WritingException`）或配置文件损坏导致读取拒绝（解析异常，单 MOD 即可成立）→ 外部文件问题，头部 CCE／ICE 是配置类 clinit 失败的次生，不归责任何 MOD，方向写「外部问题-配置文件读写失败」。
- **执行 3-l**：解析器（含诊断工具重定位的 shaded 解析器）点名具体 jar/文件的解析异常是可追查线索而非噪声，归责指向被点名 MOD、不是解析器所属工具；工具捕获后继续则属非致命副作用线索、不改主崩溃归责，但须列出被点名 MOD+版本+缺陷类型并给追查方向，核实走联网公开来源。
- **执行 3-m**：栈落 `com.llamalad7.mixinextras.*` transformer 的版本错配异常时直接查 mod 列表，凡以内嵌子依赖捆绑出错版本 mixinextras 的 MOD 统统归责、列全不合并，方向=`Mixinextras内嵌版本冲突`，不做 3-j 的注入点源码核实或 dump，不归责 mixinextras 库本身；前置条件为异常之前无 mod 列表／依赖校验类 ERROR，有则按「加载器校验失败中止路径次生」以更早 ERROR 为根因、不套 3-m。
- **执行 3-n**：缺失类属 FML coremod 接口包族且异常链落 `CoreModManager.discoverCoreMods`／`loadCoreMod` → 判 `MOD版本不匹配-跨版本coremod`；基于不可拆的基础（coremod 实现类的接口包族须与实例运行时的接口包族一致，不一致即错配）归责接口包族不符的那一个 coremod MOD（本质 MOD 导致，不写「未知」），方向由「缺失接口包族 ↔ 实例接口包族」推出、双向通用、不绑定具体案例，不归责 FML/OptiFine/引用方、3-i 不适用。
- **执行「日志级别不足时的通用补采」总则**：凡 info 不足以定责、需 DEBUG 级信息（coremod/mixin 顺序、更早 DEBUG 异常等），不以「未知」收尾，随结论给高日志级别 `debug.log` 方案（`log4j2.xml` 放 `config/` + HMCL 游戏特定设置而非全局填 `-Dlog4j2.formatMsgNoLookups=false -Dlog4j.configurationFile=config/log4j2.xml`，复现退出后上传 `logs/debug.log`）并据对应 DEBUG 记录判读，已上传则直接判读；该方案不绑定单一报错类型、不改写归责结论，与 Recipe Output／CME skill／Mixin 导出等专用路径可并用。

### 补采参数谱系与最小化入侵

见 `reference/补采参数速查.md`：按「要什么证据」选族——

- **日志级**：`debug.log` 全量、Forge 1.13+ marker 与 logger 级别、Mixin `mixin.debug.verbose`、`fml.debugExit`。
- **类落盘最终态**：LaunchWrapper `CLASSLOADER_TEMP`、ModLauncher `.tmp/classDump*`、Mixin `.mixin.out/class`。
- **Mixin 失败现场**：`mixin.dumpTargetOnFailure` → `.mixin.out/class/<类>.target.class`，仅 mixin 应用失败触发。
- **transformer 分层**：3-o。

不默认单一工具。取件口径：崩溃导出崩溃信息、复现后先退出游戏再取 `logs/debug.log`（非启动器「日志」按钮）、目录整包打包；参数加主类之前、前导 `-D` 不漏，`-Dlog4j2.formatMsgNoLookups=false` 为伴随基础参数；补采非修复、不改写归责。

遵循**最小化入侵原则**：参数能覆盖的不得使用更高级别的全量——先窄参数（单 marker／单 logger／filter／单开关），能覆盖即止；全量仅在窄参数无法覆盖时使用并说明要哪类证据。

### 执行 3-o：字节码校验失败

先判读异常自带 Bytecode／Stackmap（硬证据）→ 方向=`MOD字节码损坏`，具体责任方不写成定论；需定位责任方时给 LaunchWrapper 调试三件套 → 游戏目录 `CLASSLOADER_TEMP` 落盘做 diff／分层对照（标准 LaunchWrapper 仅最终态；逐 transformer 快照仅部分改造版 `Finer+Save` 额外落盘）；mixin 导出／agent `dump-classes` 不作分层定位。

### 执行 3-p：ZipFS 输出 jar 只读

`can't be written` ＝ ZipFS `isReadOnly()`（JDK `!Files.isWritable` 链，Windows 含 ACL／DOS 只读属性／卷只读标志查证），分目录/文件权限型与系统磁盘/卷信息异常型（机器码修改类操作破坏磁盘/卷信息，磁盘管理截图缺状态参数／整块全白），方向=`外部问题-文件写入失败（ZipFS 只读）`，不归责 MOD／加载器／JDK。

### `reference/` 与冲突优先级

`reference/` 只用于定位「该看哪个文件、该走哪条分支」，不参与判定，不覆盖 `AGENTS.md`。`诊断体系总览.md` 是教程内容与工作区判据的统一归纳（含 2024 口径修订对照）；`环境自测与取证清单.md` 汇总环境自测、取证完整性、Java 硬证据、重复 modid 家族与原生模块归属；两者均不下达处置决定。

**两者冲突时以 `AGENTS.md` 为准。**

---

## 采集器（CME 场景强制调用，非 CME 场景按需）

- **定位**：`cme-suck-my-duck` 是独立开源的 Skill（https://github.com/Chen-Mengze/cme-suck-my-duck-skill），参数脚本、核实规范与实测坑位在其仓库内（不自带已核实目标，须从指定来源现场核实），安装位置随 harness 而定；采集器 jar 由用户按实际版本自行放入目标实例 `mods/`，不在本工作区留存。
- **参数说明权威来源**：采集器模组 `[CMESucks] 并发修改什么的不要鸭 (CME is Bad)` 的最新准确说明见[ MC 百科](https://www.mcmod.cn/class/17502.html)；上游仓库 https://github.com/Viola-Siemens/CME-Suck-My-Duck 的 README 已过期，不得作为参数口径（与源码交叉核对）。
- **强制调用**：凡命中执行 3-g（CME/IOOBE 迭代器失效），**必须通过 Skill 工具加载该 skill 并按其规范生成补采参数**，不等用户提醒——CME 栈不记录修改者线程，静态日志无法定责；命中「线程违规访问直接点名」的检查器报告已补齐违规线程与调用栈时除外，直接定责、不生成参数。
- **工作区职责**：只负责得出结论与给出补采参数，不在本地执行采集器、不产出工具或工具副本；参数与判读以 skill 为准。
- **通用规则**：大部分需要二次补采线索的报错（静态日志不足以定责或反推逻辑）都可用该 skill 按目标选能力——监视函数入口与返回值、监视容器写入/迭代、导出字节码反推逻辑、日志筛选与插桩核验等。
- **字节码导出强制规则**：**凡需导出/查看特定类字节码，必须立即调用 Skill 工具加载该 skill，用其 `dump-classes`／`output_class_binary` 生成参数把 `.class` 导出**，不等用户提醒、不征求意见、不靠日志或记忆推断、不在分析环境执行；产物是注入后字节码，复现后要求收集游戏目录全部 `.class`，属补采非修复。
- **专用路径不互相替代**：Recipe Output、Mixin 导出、jstack、LaunchWrapper 调试三件套 `CLASSLOADER_TEMP` 等按各自规则走（VerifyError／字节码损坏需分层定位按执行 3-o 走 LaunchWrapper 三件套，不以 agent `dump-classes` 替代）。
- **鸵鸟模式禁用**：唯一例外是 `transform_to_thread_safe=true`：**除非用户明确说明用于实际规避问题，否则永不使用，也不用于排查/补采**。
- **bootstrap 层类**：目标为 `java.*` 等时，必须把 agent jar + asm + gson 加入 `-Xbootclasspath/a:` 才生效（`-javaagent` 仍需保留），路径取报送方实例、不用分析环境文件核对。
- **参数顺序**：固定为 `-Xbootclasspath/a:`（若有）→ `-Dcme_suck_my_duck.*` → `-javaagent:CMESuckMyDuck-<version>.jar` 永远在结尾，便于阅读与直接粘贴。
- **执行 3-u 默认参数**：全原版帧、无 MOD 帧可定责且栈顶及同调用链相邻类被多 MOD mixin 改写时，默认走 `dump-classes` 导出栈顶类 + 同链相邻类（含内部类）的 `<clinit>` 插桩后字节码（`-Dcme_suck_my_duck.output_class_binary=true -Dcme_suck_my_duck.inject_method=true` 置前、多目标 `-javaagent` 结尾），离线反推改写后的真实逻辑；不只手写 `inject` 单方法入口追运行时调用栈收尾。
- **非 CME 补采**：日志级／类落盘／Mixin 失败现场／分层统一查 `reference/补采参数速查.md`，按作用分层、按代际标注（LaunchWrapper／ModLauncher／Mixin），与 CME skill 各走各的、不互相替代；选参遵循最小化入侵原则（能覆盖即止，不上全量）。

---

## 边界

- 以日志静态分析为主，可按需联网核对版本、映射与已知问题。
- **不碰分析环境游戏目录**：报告来自其他机器，AI 不访问、不枚举、不读取分析环境中任何 Minecraft 安装，不用分析环境文件替代或校验上传样本。
- 不产出修复教程，不产出结论文件；处置指向仅一句（执行 3-f、3-g、3-u 的补采指引、3-j2「先改方未知」时的 Mixin 导出补采指引、3-o 的 LaunchWrapper 调试补采指引、补采参数谱系补采指引除外）。
- 执行 2 的 WoA 高通（Snapdragon）平台 native 崩溃按特例处理：
  - **判据**：`hs_err` 的 `Dynamic libraries` 含 `Microsoft.D3DMappingLayers_*` 的 `vulkan_dzn.dll`／`dzn_layer.dll`（Vulkan 由 Mesa Dozen 转译到 D3D12）或 OpenGL 经 Mesa OpenGLOn12 转译（`opengl32.dll`）→ `d3d12.dll`／`D3D12Core.dll`。
  - **伴随特征**：`Host: Snapdragon`＋`windows-aarch64`、`dzn_meta.c:...` 警告、`windows_read_data_files_in_registry` ICD manifest 报错。
  - **定责**：方向=`驱动native库`（注明 WoA 高通 D3D 转译层），不归责 MOD／加载器／JDK、不误称原生 Adreno Vulkan 驱动；详见 `AGENTS.md` 内置知识「WoA 高通平台 D3D 转译渲染栈」。
- **用户为最终裁判，输出仅供核查。**
