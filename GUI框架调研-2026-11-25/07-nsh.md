# NSH（Native Shell）深度调研：一个引擎，八种原生表面

> 数据采集日期：2026-11-25。除特别注明外，所有事实均来自本地克隆 `clone-nsh`（longbridge/nsh 仓库）与同日抓取的 GitHub API JSON。引文逐字给出出处文件路径。本篇是系列第 07 篇，同目录另有 01–06、08、09 各篇覆盖同组其他框架。

## 一页看懂

NSH（Native Shell）是 Longbridge（长桥证券）开源的 Rust 原生 UI 框架，README 第一句是它的定位："**Build once, native everywhere.** Native Shell is a native UI framework for iOS, Android, macOS, Windows, Linux and the web, built in Rust."（`README.md`）。它不是自绘引擎：一份 TSX 或 Rust 写成的应用，在 iOS 上挂载 UIKit 视图、在 Android 上挂载 Android 视图、在桌面挂载 AppKit/Win32/GTK 4 视图、在浏览器输出 HTML+CSS、在终端渲染 ratatui 字符网格、在 GPUI 应用里作为 GPUI 视图嵌入——同一个响应式引擎、同一个 Taffy 布局、同一套组件 API。

它最独特的三件事：其一，**签名 TSX 模块包 + 沙箱**——应用可以在运行时下载 `.nshpkg` 包（Ed25519 两级密钥、吊销列表、回滚保护），在宿主配置了能力授权（capabilities）的 QuickJS VM 里运行，这是把"小程序容器"做进了 UI 框架本体；其二，**同一引擎的三种写法**——纯 TSX、TSX + Rust（nshm crate 导出组件/模块/类）、纯 Rust（完全不带 JS 引擎），文档明确写着 gallery-rs 示例是"an app with no TSX and no QuickJS"（`README.md`）；其三，**面向 AI 生成 UI 的工程化**——生成的 TSX 声明、`llms.txt` 模型可读文档、可安装到编码智能体的 skills 包，连同签名与沙箱构成"生成—校验—签名—沙箱运行"的完整闭环。

成熟度：仓库创建于 2026-10-14，到采集日只有六周历史、十个正式版本（v0.1.0–v0.7.0），API 尚未进入兼容性契约（nsh-compat 尚无记录版本），但 3,400 star、100 名贡献者、PR 编号已达 #3162，迭代速度罕见。

最适合：需要 iOS/Android/桌面/Web 多端一套代码、看重原生交互与系统文本/无障碍、想要低空闲资源占用、或要在已发布应用外交付 UI（插件、AI 生成界面）的团队。最不适合：需要每帧数千视图密集更新的纯桌面行情终端（官方自己的对比也承认 GPUI Fast 在该场景 CPU 更低）、需要像素级跨平台一致视觉的团队、以及需要成熟第三方组件生态的团队。当前没有交互式缩放平移的看图控件（见第 9 章媒体小节）。

| 关键数据 | 值 |
|---|---|
| 语言构成 | Rust 89.51%、TypeScript 3.60%、Java 3.12%、JavaScript 2.79%（GitHub API languages.json，2026-11-25） |
| 许可证 | LICENSE-APACHE（Apache-2.0；GitHub 显示 NOASSERTION，workspace Cargo.toml `license = "Apache-2.0"`） |
| 创建时间 | 2026-10-14 |
| 最新版本 | v0.7.0（2026-11-25，采集当天发布）；另有 nightly |
| star / fork / watch | 3,400 / 244 / 3400（watchers），subscribers 7 |
| 平台 | iOS 15+、Android API 26+、macOS 14+、Windows 10 1809+、Linux GTK 4.14+、GPUI（桌面）、终端、Web |
| 渲染方式 | 各平台原生视图；Web 输出 HTML/CSS；终端输出字符 Cell |
| 数据截止 | 2026-11-25 |

## 项目档案

| 项目 | 内容（来源：`meta.json`、本地克隆） |
|---|---|
| 仓库 | longbridge/nsh（`github.com/longbridge/nsh`） |
| 组织 | Longbridge（GitHub 组织 "Longbridge Developers"，103 个公开仓库；`gh api orgs/longbridge`） |
| 官网 | https://nsh.dev（文档站，Astro 构建，英文 + zh-CN 双语） |
| 描述 | "Native Shell is a native UI framework for iOS, Android, macOS, Windows, Linux and the web, built in Rust." |
| 许可证 | 仓库只带 LICENSE-APACHE 文件；GitHub API license 字段为 NOASSERTION（"Other"）；Cargo workspace 声明 Apache-2.0 |
| 创建 / 最近推送 | 2026-10-14T14:59:36Z / 2026-11-25T03:00:57Z |
| 语言构成 | Rust 40,126,798 字节（89.51%）、TS 1,614,940（3.60%）、Java 1,399,868（3.12%）、JS 1,250,472（2.79%）、Astro 213,050、CSS 76,498、Python 62,962、Swift 38,860、Objective-C 18,152 等，总计约 44.8 MB |
| star / fork | 3,400 / 244 |
| open issue+PR | 46 |
| Release | 11 个条目：v0.1.0–v0.7.0 共 10 个正式版（其中 v0.1.1、v0.5.1、v0.6.1 为补丁版，x.y.0 形态的版本共 7 个）+ nightly 预发布 |
| 话题标签 | cross-platform、gui、native、nsh |

贡献者结构（`contributors.json`，共 100 人）：huacnlee（Jason Lee）780 次提交居首，madcodelife 548 次，sunli829 168 次，其后是 dXnSix 69、Cooooooker 59、daoleno 33、sunfuze 33、Tzyito 32。前三人合计约 78%，是核心维护者；`docs/dev/repository-map.md` 明确写 "The core developers (`huacnlee`, `sunli829`, `madcodelife`)"。经 `gh api users/huacnlee` 核实：Jason Lee，公司栏为 @longbridge，5,651 名关注者，222 个公开仓库，博客 huacnlee.github.io——他是 rust-i18n 等库的作者，也是 Longbridge 的工程师；sunli829 有 739 名关注者。这不是单人项目，但引擎与 CLI 的主干由三人掌控。提交节奏可以从两处数据感受：v0.6.0 发布说明写"457 commits since v0.5.1 from 60+ contributors"；本地 `commits.json` 抓到的最新 100 条提交消息全部落在 2026-11-24 至 11-25 两天内，其中 huacnlee 一人 35 条——大约每两天一个 minor 版本、每天数十个 PR 合入（PR 编号已到 #3162）。

时间线（`releases.json`）：

- 2026-10-14 仓库创建（首个 PR 编号指向旧仓库名 `longbridge/native-shell`，v0.1.0 后更名 nsh）；
- 2026-10-17 v0.1.0：原生运行时 + Rust 组件、文档站与 WebAssembly 在线演示、"present nsh as a shell for AI-generated native UI"；
- 2026-10-18 v0.1.1：加入 GPUI 后端（PR #48）；
- 2026-10-22 v0.2.0：`nsh/base` 无样式组件、能力管控的标准模块、`nsh test`、shadcn/ui 主题令牌，弃用 React Native 风格 API；
- 2026-10-26 v0.3.0：Editor、DiffView、DataTable、DockArea、图表等重型组件；
- 2026-11-04 v0.4.0：WGSL shader 特效、Web 端改用浏览器自带 JS 引擎；
- 2026-11-11 v0.5.0：终端后端、桌面应用模型（多窗口/菜单/托盘）、签名应用更新、移动商店发布工具；
- 2026-11-18 v0.6.0：457 commits、60+ 贡献者；原生移动控件、spring 动画、能力门禁收紧；
- 2026-11-20 v0.6.1、2026-11-25 v0.7.0：修复与小特性。

## 背景与动机

作者组织 Longbridge 是一家券商，官网对比页讲述了来龙去脉（`website/docs/comparison.md` "Where NSH comes from"）：Longbridge 先做桌面客户端，为摆脱 Electron 的高内存、慢启动、掉帧，把桌面端 Longbridge Pro 建在 GPUI（Zed 编辑器的 Rust GPU 框架）上，并沉淀出 GPUI Kit 组件库与 GPUI Fast 分叉（保留渲染、滚动层与原生窗口合成）。"A trading client is demanding: high-frequency quotes, order books, candlesticks and linked charts stay open for hours without dropping frames or holding the CPU."NSH 则"started as a plugin layer for the mobile clients (the idea of GPUI Shell, taken to phones) and then carried the same app model — components, signals, layout, modules — to iOS, Android, macOS, Windows, Linux and the web"。也就是说：NSH 的起点是给移动客户端做插件层，随后长成一个完整框架。

设计动机集中在 `website/docs/goals.md`，可归纳为四条：第一，"Native foundations, app-owned design"——用各平台的视图、文本与输入基础设施，但视觉设计归应用所有；第二，"One component model across platforms"——`nsh/base` 提供行为、焦点与无障碍，外观由应用绘制；第三，"Rust and TSX on one engine"——TSX 负责快速迭代的界面，Rust 提供编译期性能与 nshm 扩展；第四，"Embedding, dynamic delivery and AI"——嵌入既有应用、签名交付运行时 UI、面向 AI 生成。goals.md 还交代了一条来自 GPUI Kit 的教训："Its styled components grew from work on Longbridge Pro. As applications needed increasingly different designs, customization pressure led users to fork components. Extracting the shared foundation into `gpui-base` made behavior reusable across those designs."——NSH 因此从第一天就把"无样式基础组件"与"应用自有视觉"分开。

comparison.md 把动机提炼成一句挑战："Cross-platform UI frameworks have long faced the same trade-off: developer experience, native interaction, platform reach, performance or resource use — which comes first? … **The question NSH sets out to answer: can developers stop having to pick one of these needs over the others?**" 我的判断是：NSH 的差异化不在于发明了某个渲染技术，而在于把"原生控件路线 + Web 式开发体验 + Rust 内核 + 运行时交付与沙箱"四件通常互斥的事压进一个架构，这决定了它后文的每个设计选择。

## 架构总览

NSH 是一个约 32 个顶层 crate 的 Rust workspace（`crates/` 目录实际清点为 32 个条目；另有一个被排除的内嵌 workspace `crates/gpui` 含 GPUI 后端与宿主）。核心分层如下（描述性文字摘自 `website/docs/architecture.md` 的 crates 表与 `docs/dev/repository-map.md`）：

- `nsh-core`：平台无关核心——影子树（shadow tree）、CSS 语义的样式与 CSS values、Tailwind 解析、Taffy 布局（flexbox + grid + block，在核心自己的布局树上）、文本合并、List 虚拟化、mount items、原生动画图（value/interpolate/math 节点，timing/spring/decay 驱动）、Solid 算法的响应式图（`reactive.rs`，对宿主泛型）、运行时 Rust 模块（fs、process、net、websocket、os 等）。**core 不依赖任何平台与 JS 引擎**，这是 `nsh test` 能无窗口跑真运行时的前提。
- `nsh-base`：`nsh/base` 无样式基础组件（对应 GPUI Kit 的 gpui-base）：导航、对话框、控件、状态栏、DataTable、Editor、DockArea、RichEditor 等。
- `nsh-macros`：`#[component]`、`#[native_module("…")]`、`#[module]`、`#[class]` 等过程宏。
- `nsh-js`：QuickJS 宿主与运行时。其 `Cargo.toml` 依赖 `rquickjs`（bindgen 特性）与 `quickjs-jit-stdlib`——TSX 写法确实内嵌 QuickJS；同时带 tokio、rustls/tokio-tungstenite（全局 WebSocket）。它还产出全部 TypeScript 声明（`.nsh/types`）。
- `nsh-engine`：引擎线程，驱动 nsh-js + nsh-core，每帧向平台递交一个 MountBatch；特性 `shader` 提供 wgpu 离屏 shader 渲染。
- `nsh-package` / `nsh-updater`：签名包（Ed25519、证书、吊销、信任存储）与应用自更新。
- `nsh-bundler`：打包器——rolldown + Oxc（剥类型）+ NSH 自研 JSX 编译器（`jsx.rs`）+ source map + Tailwind 类名检查。
- `nsh-dev` / `nsh-testing` / `nsh-i18n` / `nsh-cli` / `xtask`：开发服务器、无头测试驱动、i18n 数据（rust-i18n）、`nsh` 命令、维护任务。
- 平台后端：`nsh-platform-ios`（UIKit，C ABI 嵌入 Swift 模块 NativeShell）、`nsh-platform-android`（`libnsh.so` JNI + Java 运行时 NshView）、`nsh-platform-macos`（AppKit）、`nsh-platform-windows`（Win32+Direct2D）、`nsh-platform-linux`（GTK 4）、`nsh-platform-tui`（ratatui）、`nsh-platform-web`（WASM+DOM）、`nsh-platform-apple`（Apple 共享代码）。GPUI 后端 `nsh-platform-gpui` 真实存在于 `crates/gpui/nsh-platform-gpui/`——但它是独立 workspace（根 `Cargo.toml` 注释："The GPUI backend is a workspace of its own … so the main workspace (and its `cargo test --workspace`, clippy and CI) never builds GPUI"），主 workspace 的 CI 不构建它。
- 每个桌面平台的宿主/发布器成对出现：`nsh-macos-host`（开发宿主）与 `nsh-macos-app`（发布 runner）等。

依赖方向（`docs/dev/repository-map.md`）：`nsh-core ← nsh-js ← nsh-engine ← platforms ← hosts/apps`；`nsh-cli` 依赖 bundler/js/engine。

一次"从应用代码到屏幕"的完整数据流（`website/docs/architecture.md`）：

```text
 构建期:  App.tsx ─▶ Oxc 剥 TS 类型 ─▶ NSH JSX 编译器（静态属性一次设置，
          可变表达式变成 binding；组件退化为普通函数调用）
          ─▶ rolldown 打包（bundle 只含应用自身代码，counter 示例 <1 KB JS）
          ─▶ 编译为字节码 bundle.nshc + 跨步骤 source map

 运行期（每个应用一个引擎线程 + 平台主线程）:
  main 线程              engine 线程                                     main 线程
  ─────────              ──────────────────────────────────────          ─────────
  tap ── event ──▶  QuickJS 执行 handler: count.set(count()+1)
                    响应式图（Rust 实现，Solid 1.9 算法）重跑受影响 binding
                    renderer: 每个变更一条 op，推入原生队列（无 JSON）
                    JS turn 结束 → core commit: 渲染 Rust 组件、合并文本、
                    Taffy 布局、diff frames/styles
                    ─▶ MountBatch ──── 一次跨线程 hop ────▶  应用到 UIKit/视图
```

核心抽象的相互关系：组件（TSX 函数或 Rust `#[component]`）运行一次并创建 binding；binding 订阅 signal；signal 变化触发 binding 重算并把 op 写入队列；core 在 JS turn 结束时批量 commit 并产出 MountBatch；平台后端把 MountItem 应用到原生视图并回送事件。"One turn is one commit""Components run once""Only changes travel" 是架构页总结的三条不变量。

再往深一层看编译产物与运行时的接口（`docs/dev/native-pipeline.md`）：编译后的 JSX 只 import 一个内部模块 `nsh:rt`，其函数集为 `element, text, append, insert, prop, bindProp, spread, component, cond, each, merge, list, setup, font, metaUrl`——这是已构建应用的二进制契约，compatibility.md 规定它"only grows"。打包器还会静态分析每个包对原生模块的引用（`Bundle::native_use`：按名导入的导出、通过命名空间读取的成员、经 Oxc 作用域解析的遮蔽情况），这份"用量清单"一是用于构建期报错（import 了不存在的导出会带着源码位置与最近似导出名报错；import `solid-js` 会被拒绝并指回 `nsh` 的信号 API），二是让 Web 打包只为应用生成含所需模块的精简运行时（"an app built from the core components downloads about 1.1 MB"，`website/docs/web.md`）。VM 侧用的是 QuickJS-NG（`docs/dev/native-pipeline.md`："QuickJS-NG resolves imports when it compiles a module"），字节码编译器安装与运行时一致的模块加载器，导出名在链接期检查。其他运行时服务：`fetch` 与全局 API 是原生类，走平台 HTTP 栈（NSURLSession、HttpURLConnection）双向流式；图片在主线程外按视图尺寸下载解码并带内存缓存；热模块替换同样由原生运行时应用（"patches are applied by the runtime in well under a millisecond"）。

## 渲染与绘制模型

NSH 的回答是"谁都不画，让操作系统画"：每个平台用该平台自己的视图体系（`README.md` 平台表与 `website/docs/index.md`）：

| 平台 | 视图 | 文本引擎 | 文本输入 | 最低版本 |
|---|---|---|---|---|
| iOS | UIKit | CoreText | 系统文本框 | iOS 15+ |
| Android | Android views | StaticLayout | EditText | Android 8（API 26）+（README 平台表；comparison.md 矩阵写 Android 9+，两处不一致） |
| macOS | AppKit + Core Animation | CoreText | NSTextField/NSTextView | macOS 14+ |
| Windows | Win32 窗口 + Direct2D 绘制 | DirectWrite | NSH 自带编辑器 + 系统 IMM32 输入法 | Windows 10 1809+ |
| Linux | GTK 4（GSK 绘制） | Pango | GTK Text/TextView | GTK 4.14+ |
| GPUI | GPUI（GPUI Fast 分叉） | GPUI 文本系统 | 自绘逻辑同 Windows 后端 | Linux 需 Vulkan |
| 终端 | ratatui 字符 Cell | 终端字体 | 键盘（readline 风格键位） | macOS/Windows/Linux 终端 |
| Web | HTML + CSS | 浏览器字体 | 浏览器输入 | 现代浏览器 |

各后端的绘制细节（`docs/dev/repository-map.md`）：macOS 上每个节点是一个翻转、layer-backed 的 NSView，由 Core Animation 装饰，静止页面不产生绘制；Windows 上每个节点一个 retained NshView，整棵树用 Direct2D 画进 swap chain，帧只重绘变化区域；Linux 上每个节点一个 NshView widget，交给 GSK 渲染，官方性能报告指出 NVIDIA 驱动下 GSK 的 GL 渲染器每帧成本远低于 Vulkan 渲染器（Animations 示例约 1 ms 对 9.5 ms）；Android 是 `libnsh.so` + Java 层 NshView；GPUI 后端是"one element per surface"——一个 `SurfaceElement` 把整棵保留视图树用 GPUI 图元（quads、paths、glyphs）绘制。Web 后端特殊：WASM 引擎在页面主线程以 `LocalEngine` 步进驱动，产出"one JSON batch"，由 `nsh.js` 应用为 DOM 变更；布局仍是 Taffy 算出的绝对定位，"The browser's own layout is not involved"（`website/docs/web.md`）。终端后端有明确的取舍观（`CONTEXT.md` 对 Unsupported feature 的定义）："A feature the terminal cannot render well; the terminal backend leaves it out rather than imitating it"——宁可留白，不做模仿也不给替代形态；图片、视频这类"内容特性"留白时每类记一次日志，阴影、模糊、渐变这类"装饰特性"静默留白。

动画与合成是分平台最优的：原生动画值由主线程每帧驱动（iOS 用 CADisplayLink、Android 用 UI 线程 animator、Web 用 requestAnimationFrame），直接写视图，不经过 JS；macOS 交给 Core Animation 移动/缩放/淡入已保留的图层；Canvas 在 macOS 上可异步绘制（`drawsAsynchronously`）并把静态部分保留为图层、每帧只重放动画段；shader（WGSL）由 wgpu 离屏渲染异步回读。特效族在 v0.4.0 成形：`Shader` 用 WGSL 画视图盒子，`ShaderEffect`/`ShaderTransition`/`ScreenEffect`/`ScreenTransition` 走整屏程序，页面与对话框转场可用 `transitionShader`，官方称六平台（含 Web）全覆盖、GPUI 后端只画 `Shader` 填充（v0.4.0 发布说明）。官方总结："**The main thread never waits for JS.**"（`website/docs/architecture.md`）——忙碌的引擎线程只会延迟更新，不会冻结滚动、动画或系统手势；需要系统当场回答的问题（文本可否变更、返回键可否弹栈）靠预先挂载的 prop 回答，事后才以事件通知 JS。

## 状态管理与更新模型

响应式模型是 Solid 式细粒度信号，且图本身是原生 Rust 实现的："The model is Solid's, and the reactive graph itself is native: Rust components and TSX run on the same graph, written in Rust, so in TSX too the scheduling, dependency tracking and cleanup all happen outside the interpreter."（`website/docs/reactivity.md`）。原语全集：`signal`（TSX 用 `===` 比较，Rust 用 `PartialEq`；可 `equals: false` 或自定义比较）、`computed`、`effect`、`resource`（带 Unresolved/Pending/Ready/Refreshing/Errored 状态机与 refetch/mutate）、`batch`、`untracked`、`cleanup`、`context`（provide/use），外加错误边界 `<ErrorBoundary>` / `catch_error`。事件处理器不会自动 batch——"Event handlers are not batched for you"是文档里点名的易错点。

一次状态变更如何到达像素：signal 写入 → 通知订阅者 → binding 重算产出 op → JS turn 结束，core 一次性 commit（渲染 Rust 组件、解析 env() inset、重建变更文本、Taffy 布局、对 frames/styles 做 diff）→ 产出单个 MountBatch → 主线程一跳应用。剩下的 diff 是 core 在 Rust 里对帧与样式做的，没有虚拟 DOM，没有组件重渲染——组件体只运行一次，"Never (hot reload aside)"。`each`/`<Each>` 按 key 复用行，只更新变化的行。

与 retained/immediate 模式的关系：NSH 是 retained mode——原生视图常驻，变更只触碰被改的视图；comparison.md 明确把 GPUI 归为"Rebuilt every frame; Fast reuses unchanged views"的 immediate 侧，而 NSH 是"Fine-grained signals, retained views"。这是官方声称低空闲成本的根据：静止页面不产帧，"A page at rest draws no frame and uses 2–5% CPU"（`website/docs/performance-report.md`）。reactivity.md 的"What runs, and when"表把执行时机规则化了：组件体只跑一次；binding 在所读 signal 变化时重跑且只更新那一个 prop 或子节点；`effect` 在当前批次元素建好后运行；`<If>` 随条件重建分支；`<Each>` 行在 key 首次出现时创建、此后不重跑（行内 item/index 信号变化）。文档还列了一组典型错误：组件体里读一次信号就不再更新、TSX 里 `list().push()` 就地改数组不通知任何人、用 effect 派生状态造成第二次 pass、在事件回调里创建无主 effect 永生不死、异步回调中的读取不被追踪。环境也是信号化的：`window()`/`dark()`/`font_scale()`/`safe_area()`/`keyboard_height()`（Rust）与 `windowSize()`/`colorScheme()`/`fontScale()`（TSX）让 binding 自动跟随旋转、暗色与软键盘。

并发与线程模型：每个应用实例一个引擎线程 + 平台主线程，无全局单例，宿主应用可并排运行多个 NSH 应用。JS/业务逻辑全在引擎线程；主线程只做视图应用、文本绘制、原生动画与手势。VM 有硬限制（`website/docs/sandbox-and-capabilities.md`）：内嵌应用默认 JS 堆 256 MB、解释器栈 4096 KB、bundle 求值 10 s、**单次调用 2 s 预算**（按调用计费而非按应用累计）、20 万节点、800 万排队变更值；数组原生读取上限 2^20 项、视图嵌套最深 1024 层。超时抛出不可捕获的异常但 VM 存活；OOM 则停 VM。Rust 应用没有这些 VM 限制（没有 VM）。

## 布局与样式系统

布局由 Taffy 完成，`docs/dev/repository-map.md` 写明是"flex + grid + block, on the core's own layout tree"，Web 端同样由 Taffy 计算绝对定位帧。布局默认列方向、不收缩（architecture.md："a column default and no shrinking"）。单位是类型化的：Rust 侧 `px()`、`pct()`、`relative()` 等（沿 GPUI 的 typed units 与几何词汇，README 致谢里点名 `Points`、`Point`、`Size`、`Bounds`、`Edges`）。

样式表达有三条等价通道：TSX 的 `style` 对象、Tailwind 类名（`class`/`classList`）、Rust 的类型化样式方法。"NSH's styles follow Tailwind CSS 4"（`website/docs/tailwind.md`）；类名不在构建期生成 CSS，而是把字符串交给 core 在运行时解析并缓存，`active:`/`hover:`/`focus:`/`dark:`/`md:` 断点变体由 core 在状态变化时重新应用，按压反馈不需要往返 JS。Rust 侧每个 utility 都有同名类型化方法（`.p_4()` 即 `p-4`），配 `AdaptiveColor::new(light, dark)` 处理暗色。主题是 shadcn/ui 的令牌体系：README 写明"the design tokens of NSH's theme, its default theme (`neutral`) and the `cssVars` theme files apps write or export from shadcn's themes and tweakcn"。`nsh-base` 的组件一律不用令牌着色（repository-map："which the core keeps as design tokens and no component of `nsh-base` draws with"），暗色模式通过环境信号与 `dark:` 变体响应。

## 文本、输入法与无障碍

文本是 NSH 花力气最大的部分之一。每个平台用系统文本引擎：Apple 平台 CoreText、Android `PrecomputedText`/`StaticLayout`、Linux Pango、Windows DirectWrite、Web 用浏览器 `measureText` 量测再由 Rust 按布局位置逐 run 绘制。流程是三步（`website/docs/architecture.md`）：prepare（`<Text>` 与嵌套 span 合成一个 attributed string）→ measure（按内容与宽度缓存，"a color-only change does not measure again"）→ layout，全部在引擎线程；主线程只画不可变结果。嵌套 `<Text>` 是同一段落的 span 而非独立视图。字体默认系统字体，可打包 `.ttf/.otf/.woff/.woff2`（WOFF2 "often half its TrueType's size"，见 `website/docs/fonts.md`）；SVG 由 resvg 统一绘制，六平台一个渲染器，且有明确的资源上限（文档 16 MiB、8192 像素边、层级 256 MiB）。i18n 用 rust-i18n 的文件与 `t()` API（`website/docs/i18n.md`），数字与日期格式化由 `nsh-i18n` 提供。

输入法走平台原生通道：iOS/Android/macOS/Linux 直接用系统文本框（输入法、选择菜单、自动填充服务都由系统处理），应用通过 `autoComplete` 等属性描述字段；Windows 是例外——NSH 自带编辑器配合 DirectWrite 与 IMM32。goals.md 把这一点上升为架构判据："a custom renderer supplies its own integration with system editing and accessibility services, while NSH uses platform text controls where its backend provides them."

无障碍因原生视图而"白得"：VoiceOver、TalkBack、桌面读屏器读到的是真实视图层级（`website/docs/accessibility.md`）。应用补充 label/hint/role/state/value，role 枚举覆盖 button/header/switch/tablist/dialog 等 40 余种；支持 live region、自定义 action、activeDescendant 关联；Windows 后端实现 UI Automation（repository-map）。测试可用 `testID`（iOS accessibility identifier / Android resource id）。终端后端没有读屏通道，属第 9 章所说的"留白"策略。

## 组件与平台能力清单

组件分三层（goals.md 的职责表）：原语层（`nsh-core` + 运行时：View、Text、Scroll、Input、Overlay、List、Canvas 及 Path2D、Image、WebView、Video）；基础组件层 `nsh/base`（无样式、自带行为/状态/焦点/无障碍）；应用层（自己组合或用社区 nshm）。文档规模可量化：`website/elements/` 有 64 个参考页（含 index 与 control-flow 指南），`website/modules/` 17 个。`nsh/base` 的清单（`docs/dev/repository-map.md`）非常长：NavStack/NavPage、Dialog/AlertDialog、Button、Link、Checkbox、Radio、Switch、Tabs、Carousel、Avatar、Toggle/Toolbar、Select、Combobox、Calendar、TimeField、DatePicker、Collapsible、Accordion、Progress、Terminal（内嵌 vte 模拟器）、Command（命令面板）、EmojiPicker、Tree、Slider、Scrollbar、NumberInput、ColorPicker 全家、OtpInput、Table、plot 图表（Plot/Line/Area/Grid/Pie/Arc/Treemap）、TextView（Markdown/HTML 文档）、ResizablePanelGroup、DockArea、Editor（多光标/折叠/诊断/查找）、DiffView、DataTable（双轴虚拟化/固定列/排序）、RichEditor（"headless kernel after ProseMirror"：schema 文档、steps、transactions、history），以及按设备呈现的 Popover、HoverCard、Menu/ContextMenu/Submenu、Tooltip、Sheet——同一 `Menu` 在桌面是指针处弹窗、在手机是底部 sheet。

平台模块：`nsh/mobile` 提供系统 TabBar、BackHandler、AppSettings；`nsh/desktop` 提供多窗口（`<Window>` 与窗口种类）、应用菜单、托盘、全局快捷键、Dock 徽标。v0.6.0 又补齐了一批"原生移动控件"：系统 Switch、DateTimePicker、系统上下文菜单与分享面板、iOS sheet 档位（detents）。运行时模块还包括 Clipboard、Picker（`pickImages`/`pickFiles`，选什么给什么是系统的事，不需要权限）、Share、Notifications（系统通知与角标）、Storage（每应用私有数据，无需能力授权）、Keyboard、Image 的 `getSize`/`prefetch`，以及 Web 端的 UrlScheme（把应用页面写进浏览器历史）。官方扩展模块 `nsh-extra` 按 Cargo feature 安装：camera（iOS/Android 系统相机）、location（macOS/iOS/Web）、photos（iOS 相册，含 iOS 17+ 内嵌 PhotosPicker）、push（iOS 远程推送，Android 经服务绑定）、speech（五平台语音转文字）。能力侧（`website/docs/sandbox-and-capabilities.md`）：应用在 `nsh.json` 声明 network（hosts/http 规则/sockets）、webview、statusBar、clipboard、picker、share、speech、notifications、audio、application、homeDir、openUrl、windows、host 等能力，未声明则全放开、声明了就按白名单执行；宿主应用的 grant 取交集。网络能力规则的细致程度值得单独一提：路径按 WHATWG URL 解析器先消解点段再匹配（`/v1/../admin` 与百分号编码形式等价），重定向由 NSH 而非平台 HTTP 栈跟进、逐跳检查，WebSocket 握手按 HTTP GET 检查，原始 TCP 只有 `sockets` 能放行。

### 图片查看、视频播放与音频

| 能力 | 是否自带 | 实现与出处 |
|---|---|---|
| 图片显示 | 自带 | `Image` 元素：主线程外解码、按视图尺寸降采样、内存缓存（`website/docs/images-and-assets.md` 第 10 行）；每应用缓存 256 MiB，LRU 淘汰 |
| 看图控件（缩放/平移） | **未检索到** | elements 目录 64 页中无交互式缩放平移查看器；`images-and-assets.md` 的 zoom 仅指浏览器页面缩放 |
| 视频播放 | 自带 | `Video` 元素，五平台各用系统播放器（见下） |
| 音频播放 | 自带 | `Sound` 与 `AudioPlayer`（`docs/dev/audio-design.md`，状态 "approved and implemented"）；GPUI 后端不支持 |
| WebView | 自带 | `WebView` 元素，五平台各用系统网页引擎（见下） |

图片：位图与 SVG 都由 `Image` 承担，远程下载共享（同 URL 多视图只下载一次）、HTTP 缓存头生效、解码缓存按 URL+解码尺寸+模糊半径为键；SVG 用 resvg 六平台一致绘制，动画 GIF/WebP 按各自帧率播放。但**没有任何现成的捏合缩放/双指平移图片查看器**——相比 iced 自带 `image::Viewer`（缩放 0.25–10 倍），这是一个明确缺口，看图类应用要基于手势系统（`touch-and-gestures.md` 的 PanResponder、原生 pinch）自建。

视频：`WebView` 与 `Video` 的平台矩阵（`website/docs/web-view-and-video.md` 开头表格，逐字）：iOS——WKWebView / AVPlayerLayer，带 `controls` 时为 AVPlayerViewController；Android——`android.webkit.WebView` / TextureView 上的 MediaPlayer，带 `controls` 时为 MediaController；macOS——WKWebView / AVPlayerLayer（controls 时 AVKit 的 AVPlayerView）；Linux——WebKitGTK 6.0 的 `WebKitWebView` / GtkPicture 里的 GTK 媒体流（GStreamer），controls 时为 `GtkVideo`；Windows——子窗口中的 WebView2 / Media Foundation 媒体引擎、帧用 Direct2D 绘制、controls 是 NSH 自绘控制条。注意点：背后的 WebKit/AVFoundation 框架首次使用才加载；Linux 视频格式取决于已装 GStreamer 插件且**不支持 `rate`**；Windows 的 `rate` 可用但无 poster。WebView 有完整的能力门禁（hosts 白名单、下载事件、`sendInput` 需显式 `input` 授权）。

音频：`docs/dev/audio-design.md` 是一份完整的设计记录（对比过 Zed audio、kira、firewheel、rodio、bevy_audio 后定形）：`Sound` 是短音效——解码一次进内存、可重叠、即发即忘；`AudioPlayer` 是长音频/流——边播边解码，带 position、duration、pause、seek、rate、loop、buffering，"`<Video>` without a picture, on the same engines"。各平台用系统引擎（Apple AVAudioEngine/AVPlayer，Android SoundPool/MediaPlayer，浏览器 Web Audio/`<audio>`），刻意不做"Rust 内混音"（non-goals：混音图、空间音频、后台播放、Now Playing）。关键限制："The GPUI backend reports `Environment::audio` off: sounds and players fail there with `unavailable`."音频还要 `audio` 能力授权。缺口场景：需要 Rust 内合成/混音（游戏音效引擎）的团队要另接 kira/rodio；GPUI 嵌入形态无声音。

## 开发体验与工具链

前置要求出乎意料地少：TSX 应用只需一个 `nsh` 可执行文件（"One `nsh` executable, no Node"，comparison.md 工具链行），安装走 `curl -fsSL https://nsh.dev/install.sh | sh`、Homebrew（`longbridge/tap/nsh`）、MacPorts 或 PowerShell 脚本；涉及 Rust（mixed/rust 模板）才需要 rustup；移动目标分别需要 Xcode 与 Android SDK。三种模板（`README.md` 表格）：`nsh init my-app --template ts`（默认，纯 TSX）、`--template mixed`（TSX + `ext/<name>-native` nshm crate）、`--template rust`（Cargo 项目，根组件在 `src/lib.rs`）。

核心命令（`website/docs/cli.md` 目录）：`nsh init`、`nsh run --target <ios|android|macos|windows|linux|gpui|tui|web>`、`nsh dev`（开发服务器）、`nsh test`（无头或真机）、`nsh check`（TSX 对声明做类型检查，会从 npm 拉 tsc）、`nsh build`、`nsh package`、`nsh add/upgrade/remove`（nshm 依赖）、签名族 `nsh keygen/certify/publish/verify/revoke/symbolicate`、`nsh update`。

迭代循环是卖点：热更新由原生 HMR 完成，性能报告给出数字——"Hot reload ~120 ms from saving a file to the new version running; applying the update 0.2–0.5 ms"；Rust 改动则重新构建重启。TSX 热更新保留状态（未变更组件的状态不丢，`website/docs/dev-server-and-debugging.md`），`nsh run` 会把开发宿主装进模拟器/设备再连上开发服务器，混用时"TSX edits stay hot updates … and Rust edits restart the app"。调试设施：错误浮层（可复制错误）、source map 还原的堆栈、`nsh symbolicate`、日志进终端、TUI 下 `C-h e` 打开日志面板、`--fps` 显示帧率/帧时/每帧字节数。配置文件是 `nsh.json`（应用 id、版本、build 号、capabilities、依赖、平台键），依赖锁定在 `nsh.lock`；`nsh component` 脚手架生成组件，`nsh publish android` 还能向商店轨道上传并带 `status`/`doctor` 子命令（cli.md 目录）。CLI 的输出哲学也写在 repository-map 里："one line per step, tools' output only on failure"，这个约定从 v0.1.0 的 PR 标题就存在。

## 测试体系

测试是 NSH 投入很重的部分。`nsh test` 的形态：测试文件是 `*.test.tsx`，`import { expect, open, test } from "nsh/test"`，`open("./App.tsx")` 拿到 app 句柄后按用户方式驱动（`website/docs/testing-and-trace.md` 与 `examples/tasks/App.test.tsx` 真实例）：

```tsx
// examples/tasks/App.test.tsx（节选）
test("removing asks first, and only Remove removes", async () => {
  const app = await open("./App.tsx");
  await app.press("Read the coding guides");
  await app.waitFor("role:button[Remove]");
  app.onDialog((dialog) => {
    expect(dialog.title).toBe("Remove this task?");
    return "Remove";
  });
  await app.press("role:button[Remove]");
  await app.waitFor("Read the coding guides", { state: "gone" });
});
```

API 覆盖 press/longPress/type/submit/scroll/back/waitFor/value/enabled，还有 `app.clock.runFor(ms)`（逐帧推进虚拟时钟）与 `app.clock.fastForward`、`app.host.send`（模拟宿主事件）、`app.fake("nsh-extra/speech", "hear", [...])`（驱动模块的 fake 后端）。同一份测试可以无头跑（无窗口引擎，Rust 应用路径甚至不含 QuickJS），也可以 `--target macos/windows/linux/gpui/ios/android/web` 在真实平台用平台原生输入跑；`--fps` 配合 gallery 的 `perf.py` 就是官方性能测量的手段。架构层还有一个独门设计：兼容性测试脚本（`website/docs/compatibility.md` 的 `script.txt`）用同一套步骤语言（`tap id:case-x`、`prop id:clip paused true`、`covers [props] src`）在 nsh-compat 仓库里持续验证每个已记录 release 的行为。

## 打包、分发与更新

`nsh package` 一条命令产出各平台安装物（`website/docs/packaging.md` 第 10–12 行）：iOS 签名 `.ipa`（模拟器 `.app`）、Android 签名 `.apk`/`.aab`、macOS 签名 `.app`（无 `--sign` 时 ad hoc）、Linux 目录 + `.tar.gz`、Windows 目录 + `.zip` + Inno Setup 安装器、Web 静态站点；"It needs no Xcode project and no Gradle"。签名参数齐全（`--sign`、`--profile`、`--keystore` 等）。体积有官方实测（`website/docs/performance-report.md` App size 表）：Linux 上 hello world 归档 Rust 模板 9.7 MB、TSX 模板 11.6 MB；macOS 可执行文件 Rust 12.4 MB、TSX 19.8 MB（差值即 QuickJS 与原生模块）；Windows 25.3/28.6 MB；真实应用 sysmon 0.1.3 与 Omasend 0.2.0 的 Linux 归档约 9.7–9.8 MB。

运行时交付体系是 NSH 的招牌。签名包 `.nshpkg`（`website/docs/signed-packages.md`）：离线根密钥给发布密钥发证书（限定 app id 模式与时间窗），`nsh publish` 产出含 JSON 头（id、版本、build、capabilities、字节码版本、minRuntime、签名时间、证书、逐文件 SHA-256）+ 文件 + Ed25519 签名的单文件包；设备端八步校验（证书链→吊销→签名→app id→minRuntime→文件哈希→包吊销→回滚保护）。签名动机里有一句值得所有嵌 JS 方案注意的话："NSH ships apps as QuickJS bytecode, which loads faster than source, but QuickJS does not validate bytecode, and crafted bytecode can corrupt memory. So NSH loads bytecode only from the app's own (system-signed) resources, from the dev server …, and from verified packages."发布形态三层：签名包给宿主应用加载（iOS Swift `NshTrust`、Android Java `NshTrust`、GPUI Rust `verify_package`/`accept_package`，支持"先验证观察、健康后才 accept"的两段式）；OTA 更新（`website/docs/ota-updates.md`）把已发布应用自己的 TSX 以签名包形式推送，macOS/Windows/Linux 下载后可 `restartToPackage()` 或下次启动生效，iOS/Android 只能下次冷启动生效（`restartToPackage` 拒绝执行），首启失败的包被删除、应用回到旧包；桌面自更新由 `nsh-updater`（签名 manifest、校验下载、替换安装）完成，v0.7.0 又让它支持"安装会改变应用 id 的更新"。能力声明随包走：`nsh build`/`nsh package` 在包旁写 `capabilities.json`，`nsh publish` 把它放进签名头，宿主 grant 与包声明的交集才生效；OTA 包能拿到的能力上限是已安装应用声明的上限。商店上架、公证等走平台常规流程，NSH 不代劳。

## 性能

官方数据全部来自 `website/docs/performance-report.md`（自称全部为 release 构建，由 `examples/gallery/tools/perf.py` 自动采样）与仓库 `docs/benchmarks/*.json`（内存调查原始记录，标注 2026-11-05、Intel i7-13700KF、GTK 4.24.1、Wayland 1.6x）：

| 指标 | 数值 | 条件 |
|---|---|---|
| 引擎启动 | ~75–155 µs | release |
| counter 首帧 | ~0.5–0.65 ms（debug 无头）/ ~1.05–1.15 ms（Mac Catalyst release，其中约 0.7 ms 是 CoreText 首次排版 10 条文本） |
| 一次点击（JS+commit） | ~0.12 ms | Catalyst release |
| macOS 常驻内存 | Rust 应用 ~19 MB footprint，对照"AppKit 窗口 + 一个 label"~17 MB | M3 MacBook Pro |
| Linux Stocks 演示 | 117–120 FPS、CPU 25–29% | x86_64 24 线程、120 Hz |
| 500 行行情表 × 1000 更新/s | NSH Rust 18% 单核 | Linux GTK 4 |
| macOS Stocks 演示 | 120 FPS、帧 p95 2.7–3.7 ms、CPU 33–36%、GPU 18–22% | M3 MacBook Pro 120 Hz |
| Windows Stocks 演示 | 144 FPS、帧 p95 3.7–4.3 ms、CPU 36–43% | i7-13700KF、4K 144 Hz 150% |
| iOS 模拟器 Stocks | 60 FPS、帧 p95 0.3 ms、CPU 22% | iPhone 18 Pro Max 模拟器 |
| iPhone 17 Pro 真机 Stocks | 120 FPS、CPU 46–70%、内存 41–43 MB；每秒 commit 20 次、每次 1.5 ms JS + 1.4 ms core | 开发宿主 + ProMotion |
| Windows 常驻内存 | Rust 应用私有工作集 ~14 MB、TSX counter ~15 MB | Win11 桌面 |
| 热更新 | 存盘到生效 ~120 ms，应用补丁 0.2–0.5 ms | |
| Linux 最小 TSX 应用内存 | 全量 runner GL 162 MiB RSS；js-only + Cairo 约 97 MiB RSS / 31 MiB USS | i7-13700KF，`docs/benchmarks/linux-memory-2026-11-05.json` |

对 GPUI Fast 的对比官方是诚实的：1000 更新/s 时 NSH 18% vs GPUI Fast 20% 持平；但"at 20,000 quotes a second it uses 25% against NSH's 73–78%"——持续高密度更新场景 GPUI Fast 明显更省，官方据此建议"终端式密集更新的桌面应用留在 GPUI Fast"。GPU 功耗未单独测过（comparison.md 原文承认）。Windows 数字偏高的原因官方也给了机制解释：Direct2D 在主线程上重绘变化区域覆盖到的所有视图（一个放大的圆环每帧都会重绘其下的卡片），而 macOS 的 Core Animation 与 Linux 的 GSK 保留未变内容，且 Windows 表还按 1800×1200 像素计 144 帧/秒。

第三方视角：clone-nsgo 的 `benchmark/results/*.json` 是 **NSGo 作者（利益相关方）** 于 2026-11-10 测的，被测 NSH 是 0.4.0（已落后两个 minor 版本）。其 counter 场景：Linux（Ryzen 9 6900HX）启动 nsgo 81.2 ms / nsh 90 ms，二进制 nsgo 7.9 MB / nsh 40.1 MB；macOS（M1 Max）启动 nsgo 285.1 ms / nsh 323.9 ms，但**内存 nsh 21.3 MB 是五者最低**（nsgo 24.9、gpui 36.7）；Windows（Core Ultra 9 285K）两者启动同为 160.7 ms。quotes 场景 CPU：Linux nsh 15% vs gpui-fast 11% vs nsgo 20.3%；macOS nsh 39.8% vs gpui-fast 38.7% vs nsgo 50.7%。这组数据说明 NSH 的二进制体积（Rust 静态链接 + 可选 QuickJS）明显大于 Go 方案，但内存与吞吐有竞争力；两组基准（官方与 NSGo）各自立场不同，结论应交叉着读。architecture 层面的性能特征：retained 视图 + 细粒度信号使空闲成本接近零；文本/布局/列表虚拟化全在 Rust 引擎线程，JS 卡顿不冻结交互；代价是每次 commit 都要做一次样式/帧 diff 与跨线程批传递，超高频全屏更新不如 GPU immediate 模式。

## 生态与社区

官方生态以 nshm 包体系为轴：Rust nshm 发布到 crates.io（关键字 `nshm`）或 Git 标签，TSX nshm 是带版本标签的 Git 仓库；`nsh add` 解析版本、写 `nsh.lock`、按机器共享安装（`~/.nsh/nshms`）与共享优化构建（`~/.nsh/builds`，30 天未用清理）。已知第三方/官方周边：`nsh-omarchy`（huacnlee，Omarchy 主题组件库）、`disktree`（huacnlee 的磁盘分析器，TSX UI + Rust 扫描器，作为 mixed 模板范例写进 nshm 文档）、`sysmon` 0.1.3 与 `omasend`（游戏示例，均出现在官方性能报告的体积表里）。GPUI Kit 与 NSH 同属 Longbridge：`gpui-base` 是 `nsh-base` 的名字与范围来源，GPUI Fast 是 GPUI 后端使用的绘制引擎；NSGo 则是非官方 Go 移植（NOTICE 声明"NSGo is not affiliated with, or endorsed by, Longbridge"）。

面向 AI 的设施是显性卖点：`nsh.dev/llms.txt`（README 链接"model-readable documentation"）、`npx skills add longbridge/nsh` 安装两个技能包（`skills/nsh` 与 `skills/nsh-design-guides`），repository-map 说明 skills 的指南是 `website/docs/` 的逐字拷贝且有测试（`website/tests/skills.test.ts`）强制同步——文档与智能体知识不会漂移。文档站英文 + zh-CN 双语（`website/zh-CN/`），GitHub Discussions 已开启（meta.json `has_discussions: true`）。社区渠道方面，本地材料未见 Discord/微信群等链接，未核实；未发现赞助条款，README 无赞助段落。相比之下 iced 由 Cryptowatch 团队赞助、mygo 有 OpenUptime 赞助，NSH 是公司内部孵化后开源、由员工工时支撑的模式。

## 版本演进与 API 稳定性

| 版本 | 日期 | 主题（据 releases.json 正文） |
|---|---|---|
| v0.1.0 | 2026-10-17 | 原生运行时、Rust 组件、文档站与 WASM 演示、AI 生成 UI 定位 |
| v0.1.1 | 2026-10-18 | GPUI 后端、产品更名 NSH |
| v0.2.0 | 2026-10-22 | `nsh/base`、标准模块与能力、`nsh test`、shadcn 主题；弃用 RN 风格 API（breaking） |
| v0.3.0 | 2026-10-26 | Editor/DiffView/DataTable/DockArea/Toast/图表（breaking） |
| v0.4.0 | 2026-11-04 | WGSL shader 特效族、Web 改浏览器 JS 引擎、API 形状统一（breaking，附迁移说明） |
| v0.5.0 | 2026-11-11 | 终端后端、桌面应用模型、签名自更新、商店发布工具；Window API 重做为 WindowRef/`<Window>`（breaking） |
| v0.5.1 | 2026-11-14 | 纯修复补丁 |
| v0.6.0 | 2026-11-18 | 原生移动控件、spring 动画、多语言更新、application/homeDir 能力门禁（修复沙箱逃逸 #1499）（breaking） |
| v0.6.1 | 2026-11-20 | SVG 资产特性报错、动画/更新器修复 |
| v0.7.0 | 2026-11-25 | 批量挂载子节点免查找、VoiceOver 列表、Windows 跨缩放输入、更新器支持换 app id |

API 稳定性政策写在 `website/docs/compatibility.md`，目标承诺是："**an app built for a compatible release runs on every later release, unchanged.** An app that stops working after an NSH update is a bug in NSH."机制是独立仓库 longbridge/nsh-compat：每个兼容 release 冻结一份记录（导出面、类型声明、Tailwind 类、测试应用成品），NSH 的每个 PR 跑三项检查（checkout 应用可跑、已发布内容零移除、历史 release 的成品应用在新运行时上可跑）；改名必须保留 `@deprecated` 别名、类型只准加宽、行为变化必须 opt-in、安全是唯一例外。但注意时点：v0.5.0 说明里写"No version is recorded in `nsh-compat` yet, so these changes come before the permanent compatibility contract"——截至采集日公开材料没有显示已有版本被记录为 compatible，因此在 0.x 阶段 breaking change 仍会发生（v0.4.0、v0.5.0、v0.6.0 都带 Breaking Changes 章节）。路线图与已知缺口（各处文档自述）：Android 位置服务、桌面 Photos、iOS 16 及以下的内嵌 PhotosPicker 尚不可用；Linux 视频 `rate` 不支持；GPUI 后端无音频；nsh-docs（核心设计记录）是私有仓库，外部贡献者只能依赖 `docs/dev/`。

## 与相关框架的对比

先声明立场：`website/docs/comparison.md` 是 NSH 官方撰写的自我对比（对象为 Electron/Tauri/RN/Flutter/GPUI/Qt/Slint，结论自然是 NSH 全绿），本章以本地一手材料为限，纳入同组 9 个框架的对照。同组关系先厘清：GPUI 是 Zed 的桌面 GPU 框架；GPUI Kit（longbridge/gpui-kit）与 gpuikit（iamnbutler，基于 gpui-unofficial，自述"Pre-1.0: expect breaking changes in every release"）是 GPUI 之上的两个组件库；NSH 与 NSGo（非官方 Go 移植）、Asuka（自有语言 + C 核心）同走"原生控件"路线；mygo 是 Go 的自绘 + WebView 双模桌面框架；egui 是 Rust immediate mode 自绘；iced 是 Rust Elm 架构自绘。

| 维度 | NSH | NSGo | Asuka | mygo | GPUI | gpuikit | GPUI Kit | iced | egui |
|---|---|---|---|---|---|---|---|---|---|
| 语言/核心 | Rust；TSX/TSX+Rust/纯 Rust | Go（移植 NSH 设计） | Asuka 语言 + C 核心 | Go（无 cgo） | Rust | Rust | Rust | Rust | Rust |
| 绘制 | 原生视图；Web=HTML | 原生视图；Web=DOM | 原生控件；Web=DOM | 自绘 GPU + WebView 双模 | GPU 自绘（immediate） | GPUI 之上 | GPUI 之上 | 自绘（wgpu/vello_cpu） | 自绘 immediate |
| 平台 | iOS/Android/macOS/Win/Linux/Web/TUI/GPUI | 同 NSH + tvOS/watchOS + HarmonyOS 预览/小程序实验 | iOS/Android/macOS/Win/Linux/Web | 桌面 + iOS/Android | macOS/Win/Linux | 随 GPUI | 桌面 + WASM | 桌面为主 | 桌面 + Web |
| 图片/视频/音频 | 图片✓ 视频✓ 音频✓（GPUI 后端音频✗） | 三项自带（audio 包移植 NSH 0.5.0 设计） | 三项自带 | 三项自带 | 仅图片 | 仅图标/头像类 | 图片转发 + 语音输入 | 图片✓ 含 Viewer；视频/音频✗ | 仅图片 |
| 更新模型 | Solid 信号 + retained | 同 NSH | 细粒度信号 | 自绘 retained | 每帧重建 | 随 GPUI | 随 GPUI | Elm（Model/Update/View） | immediate |
| 包体（counter 量级） | Linux 归档 9.7–11.7 MB；NSGo 方测 nsh 可执行 33–45 MB | ~8 MB（nsgo README 自称） | 未核实 | Go 单二进制数 MB（README 自称） | 未核实 | 未核实 | 未核实 | 未核实 | 未核实 |
| 成熟度 | 6 周，0.7.0，3400 star | 第三方移植，活跃 | Alpha，无兼容承诺 | 较成熟，有赞助 | Zed 生产使用 | pre-1.0 | Longbridge Pro 生产使用 | 2019 年起，0.14.0，32,121 star | 生态最大（egui crates 下载 33,189,114） |
| 运行时交付/沙箱 | 签名包+能力沙箱+OTA | 同 NSH（TSX 包） | 无 | 无 | GPUI Shell（JS 模块） | 无 | gpui-shell | 无 | 无 |
| 适用 | 多端一套码 + 运行时交付 | 想要 NSH 模型但写 Go | 极致轻量原生 + 自有语言 | Go 团队桌面/移动 | 高性能桌面自绘 | GPUI 组件库 | GPUI 完整组件系统 | Rust 纯自绘应用 | 工具类 GUI |

文字分析：与 **NSGo** 的关系最微妙——架构、API 名、组件范围都是 NSH 的（`clone-nsgo/docs/architecture/nsh.md`："The architecture, the names and the behavior apps see are NSH's"），差异在语言与运行时：goja 替代 QuickJS、Go 协程替代引擎线程执行器、Android 走管道而非 JNI、每目标从一台 Mac 构建等；NSGo 还加了自研 shader 前端、Lucide 图标包、HarmonyOS 目标。选 NSH 还是 NSGo 本质是选 Rust 还是 Go 生态与人才盘。与 **Asuka** 同为原生控件路线，但 Asuka 用自有语言 + C 核心（无 GC），成熟度标签直接是 Alpha；两者都还没有交互式看图控件。与 **mygo** 的根本分歧是绘制哲学：mygo 自绘 GPU 工具包追求各平台一致的观感（Liquid Glass 插件全网模拟），NSH 追求各平台的原生观感；mygo 的音视频/WebView 齐全且纯 Go 部署极简，适合 Go 团队；NSH 的 Rust 性能与 TSX 迭代、签名交付是 mygo 没有的。与 **GPUI 系**（GPUI/gpuikit/GPUI Kit）是上下游加竞品：NSH 的 GPUI 后端让 GPUI 应用把 NSH 界面当普通视图嵌入，官方建议的迁移路径就是"一次嵌一个面板"；而纯 GPUI Fast 仍是持续密集更新桌面终端的更优解（官方自己的数字）。GPUI Kit 的三件套（gpui-base/gpui-component/gpui-shell）与 NSH 的三层（nsh-core/nsh-base/应用层）存在明确谱系：goals.md 自认分层经验来自 GPUI Kit 在 Longbridge Pro 上的教训；GPUI Kit 有 AccessKit 无障碍与 75+ 组件且已在生产，但桌面 + WASM 即止、无移动端。gpuikit 则是个人维护的 GPUI 组件库（构建于 gpui-unofficial 之上），与 Longbridge 无关。与 **iced**：iced 是纯 Rust、Elm 心智、自绘一致观感，唯一自带可缩放平移看图控件（`image::Viewer`，0.25–10 倍），但没有视频/音频/WebView，也没有移动端与运行时交付；六年的 iced 有 18 个 release 与 32,121 star 的信任积累，NSH 覆盖面大得多，代价是 TSX 写法引入 QuickJS、Rust 写法则 API 面远小于 iced 的成熟度。与 **egui**：egui 是快速工具 GUI 的事实标准（egui crate 累计下载 33,189,114），但媒体三项全缺、无移动端声明；NSH 在"专业级组件（DataTable/Editor/Dock）"上与 egui 生态的第三方库对标。对 Wails/Tauri/Flutter 等无本地材料的方案，仅定位层面：它们分别代表"系统 WebView 壳"与"自绘一致观感"，NSH 在 comparison.md 中对两者均有官方挑战章节，此处不引其数据。

## 风险、局限与适用建议

风险清单（每条注明依据）：**历史极短**——创建于 2026-10-14，0.x 阶段每个 minor 都带 Breaking Changes（v0.4.0/0.5.0/0.6.0），compatibility.md 的永久承诺尚未随任何公开版本生效（v0.5.0 原文承认 nsh-compat 无记录版本），现在接入就要接受 API 迁移成本；**后端成熟度不均**——Windows 文本输入是自绘编辑器（IME 集成与平台原生框有差异）、Linux 视频 `rate` 不支持、GPUI 后端无音频且被排除在主 workspace CI 之外、终端后端按"留白"策略直接不支持图片/视频/WebView，跨端一致"行为"而非"像素"是有边界条件的；**QuickJS 体积与安全面**——TSX 模板比 Rust 模板多约 4–7 MB 可执行文件（macOS 19.8 对 12.4 MB），QuickJS 字节码不校验的安全问题 NSH 只能用"只加载可信来源字节码"来缓解（signed-packages.md 原文），依赖链里的 nshm 构建脚本与宏在构建期执行，nshm 文档自己提醒按依赖审计对待；**文档与代码的私有层**——核心设计记录 nsh-docs 是私有仓库，社区可见的 `docs/dev/` 自称只是"summary"；**验证口径**——官方性能数字均出自自家基准脚本，第三方 NSGo 基准测的是落后的 0.4.0 且测试方利益相关，两者都需在自有负载上复测（好在 `nsh test --fps` 与 `perf.py` 可复现）。

适合：多端产品想收敛技术栈且能接受 0.x 风险；已有原生应用想以"一个视图"的成本嵌入动态 UI；要做插件化、AI 生成界面或 OTA 界面更新的产品；看重系统文本/输入法/无障碍的中文应用（CJK 断行、IME、VoiceOver 路径都是平台原生的）；需要低空闲 CPU/内存的常驻桌面工具。不适合：需要现在就锁定 API 的长期项目（等 nsh-compat 记录第一个兼容版本再大规模投入更稳）；每帧数千视图持续更新的行情/可视化终端（官方自己指向 GPUI Fast）；需要像素级跨平台一致视觉或成熟第三方组件市场的团队（Flutter/Qt/React Native 仍是更稳的选择，此为定位判断，未核实其最新数据）；核心场景依赖现成看图控件的图片管理类应用（需自建，或考虑 iced）。

选型建议（我的判断）：把 NSH 当作"带签名交付的 RN 替代品 + Go/原生混合团队的收敛点"来试点，路径是官方给出的 pilot——先在现有应用里嵌一块 NSH 面板（embed-ios/android 示例），用自家工作负载跑 `nsh test --fps` 与内存脚本，观察 Windows 文本输入与 Linux 视频两条已知短板是否命中你的场景，再决定扩大。

## 参考资料与核实说明

**数据采集**：2026-11-25。GitHub API JSON 在 `C:\Users\zhc\AppData\Local\Temp\gui-research-data\nsh\`（meta.json、releases.json、commits.json、contributors.json、languages.json、tags.json）；本地克隆在 `...\gui-research-data\clone-nsh\`。

**主要本地文件**：`README.md`、`CONTEXT.md`、`Cargo.toml`、`crates/*/Cargo.toml`、`crates/gpui/Cargo.toml`、`crates/nsh-js/Cargo.toml`；`website/docs/`：index、goals、architecture、reactivity、nshm、signed-packages、sandbox-and-capabilities、compatibility、comparison、performance-report、tailwind、text、fonts、i18n、accessibility、images-and-assets、web-view-and-video、web、tui、gpui、ota-updates、packaging、cli、testing-and-trace、dev-server-and-debugging、index；`docs/dev/`：repository-map、audio-design、native-pipeline；`docs/benchmarks/linux-memory-2026-11-05.json`；`examples/tasks/App.test.tsx`；`website/elements/`、`website/modules/` 目录清单。对照材料：`clone-nsgo/README.md`、`NOTICE`、`docs/architecture/nsh.md`、`benchmark/results/{linux,darwin,windows}.json`；`clone-gpui-kit/README.md`；`clone-asuka/README.md`；`clone-mygo/README.md`；`clone-gpuikit/README.md`；iced 数据来自系列公共简报（iced 速查，采集于同日）。外部核实：`gh api users/huacnlee`、`gh api users/sunli829`、`gh api orgs/longbridge`。在线 URL：https://nsh.dev、https://github.com/longbridge/nsh、https://github.com/longbridge/nsh-compat、https://github.com/longbridge/nsh-perf-bench、https://nsh.dev/llms.txt（后四者未逐一手访，内容均出自本地文档的自述）。

**未能核实 / 存疑事项**：① README 平台表写 Android "8 (API 26)+" 而 comparison.md 矩阵写 "Android 9+"，两处以 README 为准并在此存疑；② `nsh.dev/llms.txt` 与 nsh-perf-bench、nsh-compat 仓库内容未直接抓取，仅有本地文档转述；③ 社区渠道（Discord/论坛）与赞助情况在本地材料中未出现，未核实；④ 官方 comparison.md 中 Electron 约 150 MB 安装包、1 GB 内存等数字被官方自己标注为"typical figures from experience, not a benchmark"，本文未采用为其背书；⑤ NSGo 基准中 NSH 0.4.0 的可执行体积（33–45 MB）与官方 App size 表的口径（runner 21.5–25.7 MB）差异未获解释，疑为构建配置不同，存疑；⑥ 简报称 crates 目录 33 个条目，实际清点为 32 个顶层条目（另有 crates/gpui 内嵌工作区），以实际为准；⑦ gallery 示例 19 个（含共享 UI 库 nsh-gallery-ui），与简报一致；⑧ 未在任何 NSH 文档中找到交互式图片缩放控件，此为"未检索到"而非"确认不存在"。
