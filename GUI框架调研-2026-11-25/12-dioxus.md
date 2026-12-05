# Dioxus（DioxusLabs/dioxus）深度调研

> 本文是 2026-12-05 增补进报告的篇目，数据采集日期为 2026-12-05；2026-11-25 的九篇明细（01 至 09）数据日期是 2026-11-25。文中"官方宣称"指项目文档、README、发布说明或官网的自述，"实测数据"都注明是谁、在哪台机器、哪个版本上测的，"我的判断"是我的推断。Dioxus 项目没有发布过可复现的端到端性能基准，本文也没有自行构建或运行任何 Dioxus 程序，性能部分全部是官方宣称与源码层面的分析。

## 一页看懂

Dioxus 是本报告收录的 Rust 框架里 star 第二多的一个（40,024，仅次于同走 WebView 路线的 Tauri），也是其中最像前端框架的一个：把 React 的组件、props 与 hooks 搬进 Rust，界面用类 JSX 的 RSX 写，样式直接用 HTML 与 CSS，一套组件代码可以渲染到浏览器、桌面与手机的系统 WebView、服务器（SSR 与 LiveView），以及一个实验性的 GPU 自绘渲染器。README 的开场是："Build for web, desktop, and mobile, and more with a single codebase. Zero-config setup, integrated hot-reloading, and signals-based state management. Add backend functionality with Server Functions and bundle with our CLI."，仓库简介只有一句 "Fullstack app framework for web, desktop, and mobile."。它最值得记住的三件事：

1. **React 的心智模型，加一层自己的命令行工具。** 组件是返回 `Element` 的函数，状态放在 `use_signal` 这类 hook 里，更新靠显式的 `.read()` 与 `.write()`，文档自述 "You can think of state management in Dioxus as a hybrid of React and SolidJS, where reactivity is automatically tracked, but components are free to run multiple times throughout their lifetime."。围绕这套模型，`dx` 命令把新建、开发服务器、热重载、打包、组件注册表、自更新全部收在一起，0.7 还加入了改 Rust 代码不重编译的实验性热补丁。
2. **一个虚拟 DOM，多个渲染器。** 核心只负责组件树、diff 与事件，通过 `WriteMutations` 这一个 trait 把变更交给渲染器：Web 端交给一段叫 Sledgehammer 的 JS 解释器，桌面与移动端走 wry 与 tao 的系统 WebView，原生渲染器走 Blitz 与 Vello，LiveView 把变更流式发给浏览器，SSR 直接产出 HTML 字符串。README 的口号是 "Render using web-sys, webview, server-side-rendering, liveview, or even with our experimental WGPU-based renderer."。
3. **"全栈"是它区别于其他 Rust GUI 框架的卖点。** 服务端函数就是一个加了 `#[get]` 或 `#[server]` 的 Rust 函数，客户端直接当函数调用；底层是 Axum，README 把 WebSockets、SSE、流式传输、文件上传下载、表单、中间件都列成内置能力。

成熟度：仓库创建近五年，没有 1.0。稳定线是 0.7（库 crate 停在 0.7.10，2026-07-30；CLI 单独发了 0.7.11，2026-11-27），主分支已经是 0.8.0-alpha.4；从 0.4 到 0.7 的每个小版本都有不兼容改动，0.8 又在做一轮 crate 改名。GitHub 上 46 个 release（28 个正式、18 个预发布），其中 35 个由 jkelleyrtp 一人发布。最适合：熟悉 React 的 Rust 团队做 Web 优先、顺带要桌面与移动端的产品；需要服务端渲染与前后端同构的站点；想把一套界面同时交付浏览器与桌面、又不想引入前端构建链的团队。最不适合：想要 GPU 自绘原生观感的应用（原生渲染器还是实验性的）；对包体与内存极度敏感的工具（WebView 路线的固有代价）；不能接受每半年迁移一次 API 的长期项目。

| 关键数据（采集日期 2026-12-05） | |
|---|---|
| 语言构成 | Rust 93.77%、HTML 1.79%、R 1.65%、JavaScript 1.22%、TypeScript 0.96%（languages.json，按字节；R 是 GitHub 自动识别的结果，仓库里没有 `.r` 文件） |
| 许可证 | MIT OR Apache-2.0（GitHub 识别为 Apache-2.0） |
| 创建时间 | 2021-01-15 |
| 最新版本 | 库 crate 0.7.10、CLI 0.7.11；主分支 0.8.0-alpha.4 |
| Star / Fork / open issue+PR | 40,024 / 2,008 / 971（issue 688 + PR 283） |
| 平台 | Web（Wasm）、Windows、macOS、Linux、Android、iOS、服务端（SSR、LiveView）、实验性原生渲染 |
| 渲染方式 | 系统 WebView（桌面与移动）、浏览器 DOM（Web）、Blitz 加 Vello 或 Skia（实验性） |
| 语言 API | 仅 Rust |

## 项目档案

| 身份信息 | 值（来源：`dioxus/meta.json` 与 GitHub API，2026-12-05） |
|---|---|
| 仓库 | github.com/DioxusLabs/dioxus（默认分支 `main`；83 个分支，含 `v0.4` 到 `v0.7` 四条版本分支） |
| 作者 / 组织 | Jonathan Kelley（jkelleyrtp）主导；GitHub 组织 DioxusLabs，80 个公开仓库 |
| 官网 | https://dioxuslabs.com；文档 https://dioxuslabs.com/learn/0.7/ |
| 许可证 | MIT OR Apache-2.0 |
| 创建时间 | 2021-01-15T01:57:26Z |
| 语言构成 | Rust 6,459,222 B、HTML 123,194 B、R 113,447 B、JavaScript 83,951 B、TypeScript 65,883 B、Makefile 13,973 B、Shell 10,492 B、Handlebars 9,891 B，其余不足 0.1% |
| Star / Fork | 40,024 / 2,008 |
| open issue+PR | 971（issue 688，PR 283）；已关闭 issue 2,007 |
| 仓库体积 | 58,236 KB |
| release | GitHub release 共 46 个（28 个正式、18 个预发布），发布不全，部分版本只上了 crates.io |
| 是否单人项目 | 名义上不是：贡献者 419 名。实际上高度集中：jkelleyrtp 3,136 次提交、ealmloff 2,244、mrxiaozhuox 343、nicoburns 138、DogeDark 117、reinismx 66、marc2332 63、TeFiLeDo 63、dependabot[bot] 47、t1m0t 36；前 10 名合计 6,253 次，前两名占 86.0%，首位占 50.2% |
| Rust 版本要求 | 库 `rust-version = "1.85.0"`，CLI `1.93.0`；edition 2024 |

时间线（据 GitHub releases 与 crates.io）：

- 2021-01-15 仓库创建；2021-01-20 `dioxus` crate 首个版本 0.1.0 上架 crates.io；2022-01-03 的 v0.1.0 发布说明标题是 "Introducing Dioxus v0.1"。
- 2022-03-10 v0.2.0：终端渲染器、路由器、Fermi 全局状态、HTML 转 RSX；2023-05-10 v0.3.2（0.3 整条线唯一的 GitHub release）：LiveView、热重载、Skia 与 WGPU 渲染器、多窗口桌面。
- 2023-08-02 v0.4.0：类型安全路由、全栈、Suspense、CLI 打包与 lint。
- 2024-03-28 v0.5.0：信号重写，"Complete rewrite of `dioxus-core`, removing all unsafe code"；2024-12-09 v0.6.0："Our goal is to build a "Flutter but better."。
- 2025-10-31 v0.7.0：Subsecond 热补丁、原生渲染器、Axum 集成、WASM 拆分、Stores。
- 2026-07-30 v0.7.10，稳定线最后一个库版本；**2026-11-27 v0.7.11（仅 CLI）与 v0.8.0-alpha.4 同日发布**。

## 背景与动机

v0.1.0 的发布说明列了五条设计目标：Familiar（"Offer a React-like mental model and API surface"）、Robust（"Avoid runtime bugs by moving rules and error handling into the type system"）、Performant、Productive、Extensible。出身交代得很直白：v0.5.0 的发布帖写道 "Originally, I built Dioxus as a rewrite of Yew with the intention of supporting proper server-side-rendering."——它是对 Yew 的一次重写，出发点是服务端渲染。FAQ 里对"为什么是 hooks"的回答同样直白："There are plenty Rust Elm-like frameworks in the world - we were not interested in making another! Instead, we borrowed hooks from React."；对"为什么不用纯函数调用"的回答是 RSX 这个 DSL 是 "barely a DSL"，读起来就像在拼装嵌套的结构体。

第二个动机是把 Rust 推向"高层应用开发"。v0.7.0 的发布帖有一段定位陈述：Rust 在基础软件上已经证明自己，而 Dioxus 0.7 是让它 "one step closer to being suitable for rapid, high-level development" 的一步，他们把这叫作 high level Rust。这句话解释了 Dioxus 与 iced、egui 的分野：后两者做的是工具与控件的渲染库，Dioxus 做的是带服务端、带打包、带组件库的应用框架——v0.6.0 的口号 "Flutter but better" 说的是同一件事。

第三个动机是迭代速度。Dioxus 最出名的基础设施是热重载与热补丁：改 RSX 的字面量不重编译，改 Rust 函数体靠 Subsecond 打补丁。0.5 的发布帖里有一条自嘲式的内部规矩："we have an unofficial rule: only one rewrite per year"，并且交代了那一轮的日程——"We started this new rewrite on January 1st of 2024, completed it by Feburary 1st, and then spent another month and a half writing tests, squashing bugs, and polishing documentation."（拼写照录）。他们在用一年一次的大改换架构上的自由度，再用工具链把改架构的痛苦从日常开发里抹掉。

资金与组织方式决定了它的取向。README 的说法是 "Dioxus has grown from a side project to a small team of fulltime engineers."，支持方是 FutureWei、Satellite.im 与 GitHub Accelerator；长期目标是 "to become self-sustaining by providing paid high-quality enterprise tools"。也就是说 Dioxus 走的是开源核心加企业工具的路线，与 Slint 的许可分层、Fyne 的纯捐赠都不同。发布流程文档 `RELEASING.md` 暴露了集中度："Only `jkelleyrtp` currently has sufficient rate-limits to publish all the crates at once."，crates.io 上的所有者也只有 Jonathan Kelley 本人或 Dioxus Labs 的发布组织。这份文档自述 "accurate as of Dec 17, 2024"，已经近两年没有更新。

## 架构总览

仓库的 `notes/CRATES.md` 把工作区按依赖方向分成六层："Framework depends on Core libraries, Core libraries on Core, and Core on Base. The CLI sits to the side: it uses Base crates but no crate depends across the CLI boundary."。数量是 Base 17 个、Core 14 个、Core libraries 7 个、Framework 11 个、CLI 10 个，另有 5 项只用于测试。

- **Base**：与 Dioxus 核心无依赖的通用件——`generational-box`（信号的存储层）、`subsecond`（热补丁运行时）、`manganis`（`asset!()` 宏）、`const-serialize`、`dx-env`、`dioxus-logger`。
- **Core**：与渲染器无关的界面模型——`dioxus-vdom`（虚拟 DOM、调度、事件、Suspense，以及渲染器要实现的 `WriteMutations`）、`dioxus-signals`、`dioxus-hooks`、`dioxus-stores`、`dioxus-html`、`dioxus-ssr`、`dioxus-rsx`（解析与代码生成）、`dioxus-document`。
- **Core libraries**：路由器（`dioxus-router` 加 `dioxus-history`）、定时器 hook、平台条件编译宏（`web!`、`desktop!`、`server_only!` 等）、开发工具协议。
- **Framework**：伞形 crate `dioxus`（`launch` 与 `LaunchBuilder`）加四个渲染器——`dioxus-web`、`dioxus-desktop`（"Desktop and mobile renderer using a system webview (wry/tao)"）、`dioxus-native`（"GPU renderer using Blitz and Vello, with windowing"）、`dioxus-liveview`——以及无头的 `dioxus-native-dom`、几个渲染器共用的 JS 解释器 `dioxus-interpreter-js`，和全栈的四个 crate。
- **CLI**：`dx` 二进制及其辅助 crate，包括遥测、结构化输出、RSX 格式化、HTML 到 RSX 的转换、WASM 拆分工具。

需要提醒的是这份文档描述的是主分支（0.8 alpha），不是稳定线：0.7 里 `dioxus-core` 就是虚拟 DOM 本身，0.8 才把它改名为 `dioxus-vdom`、把 `dioxus-core` 这个名字让给一个新的门面 crate。

撑起这套分层的有三个抽象。

**第一是虚拟 DOM 本身。** `notes/architecture/01-CORE.md` 描述的 `VirtualDom` 结构里有四样东西：`scopes: Slab<ScopeState>`（所有组件作用域的槽位分配器）、`dirty_scopes: BTreeSet<ScopeOrder>`（按高度排序的待重渲染集合）、共享的异步运行时、以及接收调度消息的通道。前四个作用域是固定的：ROOT（0）、ROOT_SUSPENSE_BOUNDARY（1）、ROOT_ERROR_BOUNDARY（2）、APP（3，用户根组件）。首次渲染由 `rebuild()` 从根作用域递归建起整棵树；之后的更新流程是五步：`wait_for_work()` 轮询调度器与挂起的 future，`process_events()` 消费 `SchedulerMsg::Immediate(scope_id)`，`render_immediate()` 按高度从上到下取出脏作用域，对每个作用域执行 `run_and_diff_scope()`，diff 产生的变更写进 `WriteMutations`。调度优先级是脏作用域最高、其次轮询任务、最后才是副作用；`ScopeOrder` 是 `(height, id)` 的复合键，放进 `BTreeSet` 后天然保证父组件先于子组件重跑。带 key 的列表 diff 分三趟：先从头匹配前缀，再从尾匹配后缀，中间段用 `FxHashMap` 做旧键到新键的查找，处理插入、删除与移动。

**第二是 `WriteMutations` trait。** 架构文档的说明是："All renderers implement `WriteMutations` which defines how VirtualDOM changes translate to real DOM operations. This abstraction enables the same component code to run on web, desktop, mobile, and server."。四个渲染器各有各的实现："Web: Delegates to Sledgehammer JS"、"Desktop: Accumulates in MutationState, sends via WebSocket"、"Native: Applies directly to Blitz DOM"、"Liveview: Accumulates and sends via WebSocket"。自定义渲染器的门槛也因此很低，文档的说法是 "only really require processing `Mutations` and sending `UserEvents`"。接口本身在 0.8 变了样：架构笔记列的还是带节点 id 的旧方法（`append_children(id, count)`、`load_template`、`create_placeholder`、`assign_node_id`、`replace_node_with`），而主分支 `packages/vdom/src/mutations.rs` 里已经是一台显式的栈机——`push_id`、`child`、`pop` 三个栈操作，加上 `create_element`、`create_text`、`append_children`、`replace_with`、`insert_before`、`insert_after`、`set_attribute`、`set_text`、`add_event_listener`、`remove_event_listener`、`remove`、`set_id`。节点先压栈、再弹出挂到父节点，这与浏览器 DOM 的批量操作天然对齐，也正是 Sledgehammer 解释器的工作方式。笔记落后于源码，是这个仓库的常态（我的观察）。

**第三是模板。** RSX 宏在编译期把每个视图降成一份静态的 `Template`，只有动态部分在运行时参与 diff——"RSX macros generate static `Template` definitions at compile time. Only dynamic parts are diffed at runtime, making updates extremely efficient."。热重载也建在它上面：两次构建之间的模板差异可以被算出来、经 WebSocket 发给运行中的应用，于是改 RSX 字面量不需要重编译。

两条设计决策值得单独记住。其一，"Single VirtualDOM: Even multi-window desktop apps share one VirtualDOM for simpler state management"——多窗口应用里所有窗口共享一棵组件树，窗口只是不同的渲染目标。其二，"Binary Protocols: Desktop and liveview use Sledgehammer binary format for compact mutation encoding"——变更以二进制批量编码，Web 端也用同一套格式。设计文档列出的未来方向同样能说明现状：自研打包器替换 tauri-bundler、远程设备热重载的隧道、给工作区的库 crate 打热补丁、全架构通用的单个 APK、第一方的数据库与鉴权。

## 渲染与绘制模型

Dioxus 自己不画像素。五个渲染器分成三类。

**第一类：浏览器里的 DOM。** `dioxus-web` 把应用编译成 WebAssembly，变更交给 Sledgehammer 的 JS 解释器执行：模板只序列化一次存在 JS 侧，之后按引用实例化；解释器自己维护一个"正在构造的节点"栈；事件用根元素上的单个委托监听器接收，从事件目标沿 DOM 向上找 `data-dioxus-id` 属性定位到目标元素。水合分几步：服务端渲染的 HTML 带 `dio_el` 数据属性，客户端收到 base64 编码的水合上下文，以 `skip_mutations = true` 重建虚拟 DOM，再遍历已有的 DOM 分配元素 ID，Suspense 边界则流式水合。文档称 "The Web is the best-supported target platform for Dioxus."。

**第二类：系统 WebView。** `dioxus-desktop` 同时承担桌面与移动端，包描述是 "WebView renderer for Dioxus"，基于 wry 0.57.0 与 tao 0.37.1，特性 `os-webview`。它与 Tauri 共享这两个底层库——中文版 README 的说法是两家 "确实共享诸如 Tao 和 Wry 这样的库：由 Tauri 团队维护的窗口和 Webview 库"。它的工作方式与 Tauri、Wails 有一个关键区别：Rust 进程与 WebView 之间的变更走一条 WebSocket。`packages/desktop/src/edits.rs` 的头部注释完整交代了来龙去脉：最初用的是 wry 自定义协议上的长轮询，"Due to bugs in wry on android, we switched to a websocket connection that the webview connects to."；WebSocket 的好处是能高效发二进制（注释里还算了最大帧长 9.22 艾字节），代价是 "Using websockets does mean we need to handle security and content security policies ourselves."；防护手段是一把随机密钥——"The code here generates a random key that the webview must use to connect to the websocket."，并通过初始化脚本建立连接，"without leaking the key to the webview itself in case there's untrusted content in the webview"；设备休眠导致连接被杀时自动换端口重连。

事件上行则走 wry 的 IPC：页面脚本 `window.postMessage`，wry 的 `with_ipc_handler` 截获，取出 `dioxus-data` 头里的 base64 JSON，解析成 `IpcMessage { method, params }`。认识的方法名只有四个：`user_event`、`query`、`browser_open`、`initialize`，其余归入 `Other`。

页面地址随平台不同：Android 是 `https://dioxus.index.html/`，Windows 是 `http://dioxus.index.html/`，其余平台是 `dioxus://index.html/`，同一协议还负责 `__events` 与 `__file_dialog` 路径以及应用自己注册的处理器。导航策略写在 `webview.rs` 的处理函数里：指向应用自身的地址只允许加载一次，注释是 "After the page has loaded once, don't allow any more navigation"；`http://`、`https://`、`mailto:` 开头的外链一律转交系统浏览器并拒绝在 WebView 内跳转（"External links always open somewhere else"）；其余地址交给应用自己的回调，默认放行——"By default, external links are allowed. This keeps things like iframes working."。两个平台各有补丁：Android 强制启用 https scheme，"needed for secure context API, like the geolocation API"；Windows 关掉了 WebView 的默认快捷键，"to disable the reload shortcut"。WebView 还可以以子窗口模式运行：示例 `wgpu_child_window.rs` 的说明是 "Demonstrate how to use dioxus as a child window for use in alternative renderers like wgpu."，代码借自 wry 的同名示例，配置项是 `with_as_child_window()`——也就是把 Dioxus 的界面嵌进一张 wgpu 绘制的表面里。

**第三类：实验性的原生渲染器。** `dioxus-native` 的描述是 "Native renderer for Dioxus based on blitz"，README 明确标注 "Experimental Native Renderer"。它把虚拟 DOM 的变更直接应用到 Blitz 的 DOM 上，由 Blitz 完成样式、布局与绘制。Blitz 是 DioxusLabs 自己做的模块化 HTML 与 CSS 引擎（4,581 star），`CRATES.md` 的概括是 "Stylo for style, Taffy for layout, Parley for text, AnyRender for paint"——样式用 Firefox 的 Stylo，布局用自己的 Taffy，文本用 Parley，绘制经 AnyRender 走 Vello 或 Skia。主分支把 Blitz 的各个 crate 钉在 `=0.3.0-beta.6`。渲染后端是可选特性：`vello-gpu`、`vello-cpu`、`skia`、`skia-pixels`、`skia-softbuffer`；默认特性里有 `accessibility`、`system-fonts`、`file-dialog`、`html`、`svg`、`woff`、`text-transform-icu`。架构文档对它的定位很克制："Not a browser engine - custom native rendering pipeline"，CSS 支持是 "CSS 2.1+ parser (not full CSS 3)" 加 "Flexbox-based layout model"。Blitz 工作区里甚至有一个实验性的 JavaScript 引擎（Boa）和一个 Chrome DevTools 协议服务器，都未发布。

**另外两个不算"画"的渲染器。** `dioxus-ssr` 把虚拟 DOM 渲染成带水合标记的 HTML 字符串；`dioxus-liveview` 让应用 "run on the server and render in the browser"：服务端是一个任务池，每个客户端一个固定在某个线程上的任务与一条 WebSocket 连接，虚拟 DOM 跑在那个任务里，变更以二进制帧下发，事件上行。文档提醒了它的代价："Events that would be fast enough on other renderers like controlled inputs, can be frustrating to use in the liveview renderer."，路线图页直接写着 "LiveView support is very young."，并说明它将来会并入 `dioxus-fullstack`。0.2 时代的终端渲染器已经出局：它后来拆成独立仓库 `rink`，现已归档。

## 状态管理与更新模型

Dioxus 的状态管理是三层叠起来的：hook 提供存储槽，信号提供响应式，generational-box 提供内存安全。

**hook 是存储槽。** 所有 hook 建立在 `use_hook` 之上：首次调用时运行初始化函数并分配一个槽位，之后每次调用返回槽内值的克隆。文档说明了实现方式："Internally, the "hook index" is incremented by 1 on every call to `use_hook` and reset to 0 before the component re-renders."。hook 靠调用顺序对号入座，所以有与 React 相同的三条规则：不能写在条件分支里、不能写在闭包里、不能写在循环里。内置的 hook 有 `use_signal`、`use_effect`、`use_memo`、`use_resource`、`use_future`、`use_context` 等。

**信号是唯一的可变状态来源。** 文档："Dioxus provides a single source of mutable state: the **Signal**."。与 SolidJS 不同，读写是显式的："Unlike SolidJS, *reads* and *writes* of value are **explicit**. Rust does not have an equivalent to JavaScript's Proxy, so reactivity is traced by calls to `.read()` and `.write()`."。`.read()` 会订阅当前作用域，`.peek()` 读取但不订阅（源码注释："without subscribing to updates"）；数值类型的信号直接支持算术运算，`Signal<bool>` 有 `toggle()`。组件则可以多次运行——这是它与 Solid 的根本差别。文档宣称做了两项超出 React 的优化："automatic property memoization and automatic reactivity tracking"。

派生状态有 `Memo`（经 `use_memo` 创建，要求 `PartialEq`）与 `MappedSignal`。`Memo` 的语义值得写清楚，因为它不是惰性的：闭包在它读过的信号每次被写入时都会重新运行，只是输出没变（`PartialEq` 判等）时不会触发下游重跑。0.7 加入了 `Store`："reactive nested data that lazily creates a signal per field for fine-grained subscriptions"，也就是给嵌套数据的每个字段惰性地建一个信号，避免读一个字段就订阅整个对象。

**generational-box 是底座。** 它让引用拥有 `Copy` 语义："Dioxus uses `generational-box` to provide `Copy` semantics for references. This enables signals and other reactive primitives to be freely passed around without explicit cloning."。做法是代际校验：指针带一个代数，存储侧比对代数，不一致就返回 `BorrowError::Dropped`。设计文档把这条列为决策之一："Generational GC: References are invalidated by generation counters, preventing use-after-free without runtime overhead per access"。另一条决策是"基于作用域的清理"：所有状态（信号、任务、上下文）都挂在组件作用域的生命周期上，作用域销毁时统一清理。

**异步与服务端函数。** 组件可以提前返回一个挂起的 future（Suspense），`use_resource` 与 `use_future` 把异步结果接进界面。服务端函数是全栈的核心：一个异步函数加上 `#[get("/api/hello-world")]` 或 `#[server]`，宏在客户端生成请求编解码、在服务端生成 Axum 处理器，并用 `inventory::submit!` 在编译期注册。文档列的四条约束是：必须是异步函数；必须返回 `Result<T, E>`；参数要么可序列化、要么实现 Axum 的请求提取 trait；返回类型同理。文档的总结是："Ultimately, a server function is just an axum endpoint - you can cleanly use the entirety of the Axum ecosystem with server functions!"。桌面与移动端也能用服务端函数——0.6 的发布说明把它列为一项标题特性："Inline Server RPC for Desktop and Mobile apps."。

## 布局与样式系统

Dioxus 没有自己的布局引擎，布局就是 CSS 布局。文档："Unlike many other UI frameworks that introduce their own styling systems, Dioxus embraces the web's native styling approach: **HTML and CSS**. This means you can use all the CSS knowledge, tools, and frameworks you already know and love."。写法有三种：`style: "background-color: blue; color: white;"` 这样的内联字符串；`background_color: "blue"` 这样把每个 CSS 属性当属性写（文档的说法是 "CSS property names are referenced via their snake_case variant"），值可以是任意 Rust 表达式；以及 `class` 配外部样式表。RSX 里还允许带引号的自定义属性名（文档的例子是 `"data-my-button-id": 123`），用来挂 data 属性和自定义选择器。

样式表经 `asset!()` 宏引入，构建期自动压缩；图片经同一个宏引入，可以指定尺寸、格式（如 AVIF）与质量，构建期处理；SCSS 会自动编译；每个资源的名字在打包后带哈希，便于 CDN 永久缓存。这套资源系统叫 manganis，机制是把资源元数据写进二进制的链接段，`dx` 在构建后提取、处理、再回填 URL——文档原话是 "assets are recorded as linker symbols that `dx` collects and optimizes"。库里的资源也会被收集，所以组件库可以自带图片与样式。0.8.0-alpha.4 的发布说明称资源元数据的常量求值快了约 13 倍（每个资源）。

**Tailwind 的说法有三套，互相打架。** v0.7.0 的发布说明写着 "Automatic tailwind: zero-setup tailwind support built-in!"，并解释 "`dx` detects if your project has a `tailwind.css` file at the root, and if it does, automatically starts a TailwindCSS watcher for you."；README 也写着 "Use the built-in TailwindCSS support or load your favorite CSS library."；0.7 文档的热重载页同样说 "When you `serve` your app, DX automatically downloads and starts the Tailwind CLI in the background."。可是同一份 0.7 文档的 Tailwind 指南，仍然把安装 NPM 与 Tailwind CLI 列为第 2、3 步，并让用户另开一个终端跑 `npx @tailwindcss/cli -i ./input.css -o ./assets/tailwind.css --watch`。源码里确实有 `packages/dx/src/tailwind.rs`，`dx` 应当能自动下载并调用 Tailwind CLI，所以自动一说更可能是现状（我的判断）；但两份文档各说各话，初学者只能靠试。

**原生渲染器下的样式是子集。** Blitz 只解析 "CSS 2.1+ parser (not full CSS 3)"，布局模型是 flexbox；文档承认 "Dioxus automatically converts your CSS to the appropriate native widget properties when applicable, though in some cases you might need to write platform-specific code to achieve your ideal native look and feel."。也就是说"一套界面到处跑"在 Web、桌面、移动三个 WebView 渲染器之间成立，换成原生渲染器就要重新对样式（我的判断）。

**样式热重载是开发体验的一部分。** CSS 文件被自动监视，改动即时生效；SCSS 改动后自动重编译；图片替换后立即出现。0.5 起资源热重载就同时支持 Tailwind 与原生 CSS。

## 文本、输入法与无障碍

**WebView 渲染器：借来的能力。** 桌面、移动与 Web 三个渲染器的文本输入、输入法、无障碍全部由系统 WebView 或浏览器原生承接。中文版 README 对此并不讳言："由于 Dioxus 使用 Webview 作为其渲染器，它自动获得了原生文本输入、粘贴处理以及其他原生功能（比如无障碍）。"——这句话是用它来对比 iced 的。输入法的候选窗、预编辑、无障碍树都是系统 WebView 自己的，Dioxus 不需要也没有在这层做工作。`dioxus-html` 的事件层照样把组合事件暴露了出来：`oncompositionstart`、`oncompositionend`、`oncompositionupdate` 三个监听器，键盘事件上有 `is_composing()` 字段，源码注释是 "Indicates whether the key is fired within a composition session."。ARIA 属性在 `dioxus-html` 里有完整的一组（`aria_current`、`aria_disabled`、`aria_hidden` 等），注释逐条链到 MDN。LiveView 是例外：受控输入每次击键都要往返服务器，文档承认会 "frustrating to use"。

**原生渲染器：接了 AccessKit，细节未验证。** `dioxus-native` 的默认特性里有 `accessibility`，展开后是 `blitz-shell/accessibility` 与 `blitz-dom/accessibility`，`lib.rs` 的文档写它 "Enables accesskit accessibility support"；Blitz 那边还有一个跨平台的 AccessKit 适配器 `accesskit_xplat`。输入法方面，`dioxus-native-dom` 里有一处 `set_ime_enabled`，但移动端软键盘与桌面输入法的实际表现本文没有验证。官方组件库以无障碍为卖点：`dioxus-primitives` 自述 "Unstyled, accessible components: accordion, dialog, menus, select, calendar, toast, etc."。

**没有专门的无障碍章节。** 在 0.7 文档源里检索 accessib，只有翻译版 README 命中；正文没有教人怎么写 `aria-*`、怎么测读屏。对以 WebView 为主的渲染器这不算致命——浏览器的那套知识直接适用——但意味着框架在平台能力之外不提供额外保障（我的判断）。

## 组件与平台能力清单

**官方组件库。** v0.7.0 引入 `dioxus-primitives`，发布说明称之为 "first-party radix-primitives implementation for Dioxus"，README 的说法是 "Get started quickly with a complete set of primitives modeled after shadcn/ui and Radix-Primitives."。它是一组无样式、带无障碍的基元：手风琴、对话框、菜单、选择器、日历、提示等。带样式的组件在另一个仓库 `dioxus-components`（360 star），`CRATES.md` 说它提供 "a registry of 45 styled components" 供 `dx components` 安装，仓库简介是 "Accessible, unstyled, foundational components for Dioxus."。周边还有 `dioxus-icons`（Lucide 图标，每个图标一个组件）、`dioxus-code`（编译期高亮，应用里不带高亮器）、`dioxus-attributes`（动态属性列表的宏）。crates.io 上 `dioxus_components` 只有 0.1.2 一个版本，累计下载 3,446 次——组件库这一块才刚起步；0.7.11 那次 CLI 补丁修的正是 `dx components`：它把内置注册表默认指到 `v0.7` 分支，"so Dioxus 0.7 users keep getting 0.7-compatible components now that `main` has moved to 0.8"。

**桌面能力（源码证据）。**

| 能力 | 状态 | 依据 |
|---|---|---|
| 多窗口 | 内建 | `Window` 组件与 `WindowConfig`；`Config::new().with_headless_root(true)` 让根窗口不显示；多窗口共享一个虚拟 DOM |
| 菜单 | 内建 | 依赖 `muda` 0.21.2；`UserWindowEvent::MudaMenuEvent`；示例 `custom_menu.rs` |
| 系统托盘 | 内建 | 依赖 `tray-icon` 0.26.1（工作区依赖声明里开了 `libappindicator` 特性）；`TrayIconEvent`；示例 `multiwindow_with_tray_icon.rs` |
| 全局快捷键 | 内建 | `global-hotkey` 0.9.0；`use_global_shortcut` hook 与 `DesktopContext` 的 `create_shortcut`、`remove_shortcut` |
| 文件对话框 | 内建 | `rfd` 0.17.2（`xdg-portal`）；协议处理器里的 `__file_dialog` 路径 |
| 拖放 | 内建 | wry 的拖放处理器；Windows 上有专门的拖放修正事件；示例 `drag_and_drop.rs` |
| 窗口控制 | 内建 | `DesktopContext`：拖动、最大化、全屏、缩放、打印、关闭行为、开发工具 |
| 自定义协议 | 内建 | `with_custom_protocol` 与异步协议处理器 |
| 执行 JS | 内建 | 0.7 文档写的是 `use_eval` hook，"allows you to run raw Javascript in the webview"；主分支已改由通用的 `Document` trait 提供 |
| 通知 | 不在核心 | 在 SDK 里：`dioxus-sdk-notification`，"Send notifications from the app."；0.7 另列了桌面与移动端的应用内 toast |
| 单实例、登录启动、深链接 | 没有 | `packages/desktop/src` 检索 `single.instance`、`autostart`、`deep.link` 均零命中 |

`DesktopContext` 暴露的方法不多：新建窗口、拖动、切换最大化、设置关闭行为、关闭、全屏、打印、缩放级别、开发工具、快捷键的注册与注销、资源处理器注册、监听 wry 与 tao 的底层事件，iOS 与 Android 上另有取底层视图的入口。够用的部分是窗口与系统集成，不够的部分要靠 `use_window` 直接下到 wry 和 tao——文档自己也是这样指路的。

**路由。** `dioxus-router` 自 0.4 起是类型安全的：路由是一个派生了 `Routable` 的枚举，`Link` 的目标就是这个枚举的值，编译器保证不会链到不存在的页面；支持嵌套路由、布局与站点地图。`CRATES.md` 的概括是 "Type-safe router: `Router`, `Link`, `Outlet`, navigation, nested routes and layouts."。0.8 把它对 `dioxus-fullstack-core` 的依赖倒转了过来，流式特性被移除。

### 图片查看、视频播放与音频

**图片。** `<img>` 元素在所有渲染器可用，`asset!()` 在构建期做缩放、转格式（AVIF、WebP）与压缩。看图控件（缩放平移）没有官方实现，示例里最接近的是 `window_zoom.rs`，那是窗口缩放。原生渲染器支持 SVG（`svg` 特性）。

**视频与音频：WebView 的 HTML5 媒体能力。** 桌面、移动与 Web 渲染器里，`<video>` 与 `<audio>` 就是网页里的那两个元素，播放能力取决于系统 WebView——与 Tauri、Wails 同一处境，Linux 上受制于 WebKitGTK 与 GStreamer。仓库里的 `video_stream.rs` 示例演示了怎样用自定义协议从本地文件流式传视频，示例注释是 "Using `wry`'s http module, we can stream a video file from the local file system."，WebView 发来 Range 头就回 206。示例自己的注释给了限制："Actually only macOS and Windows are supported. Linux will ALWAYS return empty headers."。原生渲染器没有视频实现，`<audio>` 也没有独立示例。

**WebView。** 桌面与移动渲染器本身就是 WebView，网页内容天然可显示；但导航在首次加载后被锁死（见渲染一节），`iframe` 是被明确保留的嵌入方式，加载不可信网页的安全边界要自己负责。

## 开发体验与工具链

**一条命令起步。** `dx new` 从模板仓库 `DioxusLabs/dioxus-template` 克隆出项目（四个模板：Web、Desktop、Fullstack、Liveview），`dx serve` 起开发服务器，`dx bundle` 打包。CLI 的安装有三种：官方脚本 `curl -fsSL https://dioxuslabs.com/install.sh | bash`、`cargo binstall dioxus-cli`、或从 git 源码安装；README 提醒 "If this CLI is out-of-date, you can install it directly from git or cargo-binstall"。CLI 不经 npm 分发（`@dioxus/cli` 在 npm 上不存在）。`dx` 的子命令共 16 个：`new`、`serve`、`bundle`、`build`、`run`、`init`、`doctor`、`completions`、`print`、`translate`、`fmt`、`check`、`config`、`self-update`、`tools`、`components`，其中 `doctor` 诊断工具链、`translate` 把 HTML 转成 RSX、`fmt` 格式化 RSX、`print` 给第三方工具输出结构化信息、`self-update` 自更新。0.7 的发布说明还宣布 `dx` 可以用在任何 Rust 项目上而不只是 Dioxus 项目——热补丁、打包、资源优化、带快捷键的终端界面都是通用的，Bevy 已经集成了 Subsecond。

**热重载是最大的卖点。** 文档写的是 "Dioxus provides three forms of hotreloading."——元素热重载、资源热重载、Rust 热重载。元素热重载处理 RSX 里的字面量与结构：字符串属性、格式化文本段、组件的字面量属性、条件分支与循环的内部标记，都可以不重编译即时替换；文档的规则是 "Hot-reloading works inside conditional blocks, loops, and component children."，但内部的表达式不支持即时热重载。文档列了仍需整体重建的五类改动：新变量或新表达式、RSX 之外的逻辑改动、组件签名、import 与模块结构、带函数调用的复杂属性表达式。中文版 README 在对比 Leptos 时解释了这个取舍——RSX 刻意做成"类似 Rust 的 DSL"而不是类 HTML 的语法，是为了保持与 IDE 功能（代码折叠与语法高亮）的兼容，代价是它倾向于更多的"魔法"。

**Subsecond 热补丁。** 0.7 起 `dx serve --hotpatch` 可以改 Rust 函数体而不重编译，文档的口气不小："**Dioxus 0.7 introduces experimental Rust hot-reloading**, making it the first Rust framework to support hot-reloading of actual Rust code."。原理是跳转表间接调用：可热补丁的函数经 `subsecond::call()` 调用，运行时从全局的 `APP_JUMP_TABLE` 查函数指针，补丁应用时只改跳转表，"Original executable remains untouched"；补丁是只含改动函数的动态库，经开发工具的 WebSocket 下发，用 `libloading` 加载；ASLR 的偏移以 `main` 的真实地址为锚点换算。限制写在架构文档里，条条都硬：结构体布局变化不支持，"size/alignment changes cause crashes"；只补丁项目的 tip crate，工作区里自己的库 crate 改了不生效，"While RSX hot-reloading works across a workspace, Subsecond currently does not."；"You may add new globals at runtime, but their destructors will never be called."；"Changes to static initializers will not be observed."；tip crate 里的 thread-local 变量在每次打补丁后重置为初值。平台支持是桌面三系统、Android 与 iOS 模拟器、有限的 WASM32，以及 "Not supported: iOS device (code-signing)"。文档说 Bevy 与 Iced 已经有了 Subsecond 集成——这个库正在被做成独立产品。

**遥测是默认开启的。** 0.7 起 `dioxus-cli` 每次运行发一个心跳，并定期上传日志汇总。`cli-telemetry` crate 的文档自己承认这是个有争议的做法（"Usage of telemetry in open source products can be controversial."），并列出三项它所谓的敏感数据：目标三元组、每次运行随机生成的会话 ID、以及每个 `dx` 安装一个的固定 ID（"a distinct ID per `.dx` installation which is a random number generated on initial run"）。汇总只在 CLI 运行时发送，不开 `dx` 就不上传。发布说明对这个固定 ID 的描述与代码文档不一致——0.7.0 的发布帖写的是 "An unique identifier based on a hash of your system information"，代码文档说的是首次运行时生成的随机数，存成 `.dx` 目录下的 `stable_id.json`，可以手工清空。关闭方式有三种：设置 `TELEMETRY=false`、`dx config set disable-telemetry true`、或以 `disable-telemetry` 特性编译。

**构建系统的三种模式。** `notes/architecture/02-CLI.md` 把 `BuildMode` 分成三态：`Base` 是普通的 cargo 构建，`Fat` 是带全部符号、可被热补丁的构建，`Thin` 只重编改动的部分并带上 ASLR 锚点。构建进度用 ratatui 画在终端里，支持 `r` 重编、`p` 暂停、`v` 显示细节。

**文档的规模与缺口。** 文档仓 `docsite` 共 638 个 Markdown 文件，分属 0.3 到 0.7 五个版本线；0.7 线 179 个。缺口在于：0.7 的 179 个页面里有 54 个是零字节的占位文件——`guides/apis`（桌面、原生、窗口、组件、SDK）、`guides/deploy`（Web、iOS、macOS、Linux、Windows、SSG）、`guides/tools`（打包、`serve`、VS Code）、`guides/organization`、`essentials/advanced` 的大部分与 `essentials/router` 的大部分；`SUMMARY.md` 把这些条目都注释掉了，所以它们不进目录。换句话说，打包与分发、各平台的 API 细节、测试的 CI 与 Docker 用法，在 0.7 文档里是没有成文内容的。路线图页也是旧的：它还写着 "multi-window apps require support from Dioxus core and are not ready"，而仓库里多窗口的示例与 `Window` 组件早已存在；它对移动端的说法是 "Mobile support is very young."。README 自己也有一处过时：它让用稳定版的读者去看 0.6 分支的示例，而稳定版已经是 0.7。

## 测试体系

**官方文档给的三条路。** 组件测试用 `pretty-assertions` 加 `dioxus-ssr`，把两段 RSX 渲染成字符串比对；hook 测试没有现成库，文档的原话是 "Dioxus does not currently have a full hook testing library, but you can build a bespoke testing framework by manually driving the virtual dom."；端到端测试用 Playwright，配置里用 `dx serve` 起开发服务器，端口 8080，超时十分钟。针对最后这个缺口，DioxusLabs 另有一个实验性的 `dioxus-test` 仓库，`CRATES.md` 的描述是 "Renders a Dioxus app headlessly on the native renderer so tests can interact with and query the DOM, with control over render lifecycle and async work."——它建立在原生渲染器之上，而原生渲染器本身还是实验性的。

**仓库自己的测试基建比文档厚。** `packages/playwright-tests/` 下有 24 个端到端测试项目，覆盖 Web、LiveView、全栈（错误码、错误、水合顺序、路由、挂载）、Suspense 嵌套、哈希路由、WASM 拆分、热补丁、CLI 优化、默认特性关闭、Windows 无头等场景。`oracle` 是一个内存里的模拟渲染器，"validates VirtualDOM mutation streams, for tests and fuzzing"；`fuzz` 是 `cargo-fuzz` 的目标，对虚拟 DOM 做结构化模糊测试；`subsecond-tests` 与 `cli-harnesses` 分别是热补丁与 CLI 构建的测试工程。贡献指南的测试命令是 `cargo test --workspace --tests`（Linux 上要先装 WebKitGTK 4.1 等开发包）。

**持续集成**（`.github/workflows/main.yml`）跑在 Warp 的虚拟机上，任务包括：typos、link-check、lint、docs、test-docs、三个平台的打包冒烟（`bundle-linux-smoke`、`bundle-macos-smoke`、`windows-bundle-smoke`）、Playwright 矩阵（Linux 的 stable 与 beta 工具链、macOS 的 stable）、交叉矩阵（aarch64 的 macOS、iOS、Linux、Android 目标）、`min-deps`（最低依赖版本）、`nix`。交叉矩阵里四个目标的命令并不一样：macOS 跑 `test --all --tests`，aarch64 Linux 只 `build --all --tests`，iOS 与 Android 都只是 `build --package dioxus-desktop`——移动端的验证以能否构建为主，运行时测试不在这条流水线里（我的判断）。

## 打包、分发与更新

**打包器是自研的。** `packages/dx/src/bundler/` 下按平台分 `ios.rs`、`linux.rs`、`macos.rs`、`windows.rs`、`tools.rs`、`updater.rs`；全仓没有任何对 `tauri-bundler` crate 的依赖——与 Tauri 有关的只有三处：从 Tauri 组织的 `binary-releases` 仓库下载 NSIS 与 linuxdeploy 的二进制工具，Windows 资源脚本的生成代码注明是 winresource 与 Tauri 的 winres 的修改版，以及一句过时的注释（"Currently, we defer most of our deploy-based bundling to Tauri bundle, though we should migrate"）。架构文档把"用自研实现替换 tauri-bundler"列为未来方向，但主分支已经是自研了。支持的包类型共 12 种：macOS 的 `.app`、iOS 的 `.app` 与 `.ipa`、Windows 的 `.msi` 与 NSIS `.exe`、Linux 的 `.deb`、`.rpm`、`.AppImage`、`.dmg`、更新包、Android 的 `.apk` 与 `.aab`。打包顺序是固定的，`bundler/mod.rs` 的注释写道："raw distributable formats such as `.app`, `.deb`, `.rpm`, `.AppImage`, `.msi`, `.exe`, `.apk`, and `.aab` run before dependent archive formats like `.ipa`/`.dmg`, and `Updater` always runs last."。

**更新包只是归档，没有更新器。** `updater.rs` 把前面产出的安装包再包一层：macOS 的 `.app` 成 `.app.tar.gz`，Windows 的安装器成 `.zip`，Linux 的包成 `.tar.gz`，写到 `bundle/updater` 目录。源码注释说明它 "performs no platform-specific mutation beyond wrapping them in the selected archive container"——只做归档。运行时检查更新、下载、替换、重启的逻辑在 `packages/` 里没有找到，应用要自己接第三方更新器或商店。

**签名与移动端。** 签名走自定义命令：`CustomSignCommandSettings` 里一条 `cmd` 加一组参数，`"%1"` 会替换成待签文件的路径。macOS 的公证装订由 `dx` 代跑（0.8.0-alpha.4 的更新日志里有一条是给 `xcrun stapler staple` 加重试）。Android 的 `.aab` 经 `gradle bundleRelease` 产出，签名配置四项：`jks_file`、`jks_password`、`key_alias`、`key_password`。0.7 起可以自定义 `AndroidManifest.xml` 与 `Info.plist`。0.8.0-alpha.4 的发布说明提到 Android 库按 16 KB 页对齐链接，以及 `dx` 恢复了静态 musl 构建、gnu 构建改为需要 glibc 2.35。

**Web 端的优化。** `dx bundle` 在 Web 上做 AVIF 生成、WASM 压缩与代码压缩；0.7 的 WASM 拆分（`#[wasm_split]` 宏与 `wasm-split-cli`）把 WASM 切成按需加载的块。服务端一侧由 `dioxus-server` 承担，`CRATES.md` 的描述是 "SSR with streaming and hydration, server-function routing, incremental static generation."。

**文档缺口落在这里。** 各平台的部署指南（`guides/deploy` 下六个页面）与打包指南（`guides/tools/bundle.md`）在 0.7 文档源里都是零字节的占位——上架 App Store、公证、Linux 各发行版的包，都得去看 CLI 的帮助、示例工程或旧版本文档。

## 性能

Dioxus 没有发布过可复现的端到端基准。能找到的数字分三类。

**开发者自述的内部数字。** `packages/vdom/benches/jsframework.rs` 是一个 criterion 基准，文件头注释写明它只量框架自身的开销："This benchmark tests just the overhead of Dioxus itself."，以及 "In essence, we are measuring the overhead of Dioxus, not the performance of the "apply" phase."。注释里留下的数字是：模板化之前（Mac M1）创建 1,000 行 3 毫秒、10,000 行 30 毫秒；模板化之后分别是 580 微秒与 6.2 毫秒。作者自己补了一句："These numbers don't represent Dioxus with the heuristic engine installed, so I assume it'll be even faster."。没有版本号，没有日期，也不是第三方测的。

**FAQ 与文档里的宣称，没有方法学。** FAQ："Compared to a "pure vanilla JS" solution, Dioxus adds less than 5% of overhead and takes advantage of batched DOM manipulation."；它还称自己的 JS Framework Benchmark 成绩在不少项目上超过 wasm-bindgen 的基线。包体："For reference, Dioxus `hello-world` clocks in at around 70kb gzip or 60kb brotli, and Dioxus supports SSR."；Web 指南："A build of Dioxus for the web will be roughly equivalent to the size of a React build (70kb vs 65kb)"，但会加载得更快，因为 WebAssembly 可以边下载边编译。FAQ 另有一段为 50 KB 辩护：50 KB 的 Wasm 与 50 KB 的 JS 不是一回事，JS 要先下载再即时编译，Wasm 则流式编译，下载完即可运行。

**包体口径对不上。** 同一个 hello world，README 的平台表写 "about 50kb, comparable to React"，上面那段 FAQ 写的是 70kb；README 的桌面一栏写 "Portable <3mb binaries"，同一份 README 的打包一节写 "desktop/mobile apps less than 5mb"，桌面指南写 "typically under 5MB"。三处数字相差一倍以上，都没有测试条件，引用时只能当量级（我的判断）。

**发布说明里的倍数。** v0.2.0："Dioxus-Web is sped up by 2.5x with JS-based DOM manipulation (3x faster than React)"；v0.5.0 的标题里有 "5x Faster Desktop"；v0.8.0-alpha.4："const evaluation of asset metadata is about 13x faster per asset"。这些倍数都没有基线与测试环境。

**设计层面可以确认的机制。** 静态模板不参与 diff；变更以二进制批量编码，减少跨语言边界的调用次数；属性自动记忆化；信号订阅是细粒度的，读写显式；桌面渲染器里 Rust 代码在原生线程上运行，不经过 JS 桥。代价同样清楚：桌面与移动端的绘制成本就是 WebView 的成本，Linux 上尤其如此；虚拟 DOM 的 diff 本身有开销，FAQ 对"虚拟 DOM 是不是纯开销"的回答是承认有开销但称它是 "extraordinarily" 小的，理由是 "the inner VirtualDOM allows Dioxus to easily port into different runtimes, support SSR, and run remotely in the cloud"，而且写起来 "feel roughly like natural Rust code"。

**横向数据没有。** 本报告第 5 节的跨框架基准不含 Dioxus，Tauri 的纵向基准也不含。想比较它与其他 Rust GUI 框架，只能自己在同一台机器上用同一份界面测（我的建议）。

## 生态与社区

规模数据（2026-12-05）：GitHub 40,024 star、2,008 fork；默认分支近 52 周 302 次提交，最后四周分别是 2、0、33、1 次（末周可能未满）——主分支的提交频率不高，日常开发应该发生在特性分支上、成批合入（我的判断）；开放 issue 688 个、开放 PR 283 个，已关闭 issue 2,007 个；crates.io 上 `dioxus` 共 59 个版本，累计下载 416 万次，近 90 天约 161 万次；`dioxus-core` 累计 497 万、`dioxus-signals` 448 万、`dioxus-hooks` 428 万、`dioxus-html` 427 万、`dioxus-web` 363 万、`dioxus-desktop` 152 万、`dioxus-liveview` 94 万；`dioxus-native` 累计只有 52,465 次，`dioxus-cli` 41 万次。

**组织与周边。** DioxusLabs 名下 80 个公开仓库（其中 6 个已归档），最重要的是 `blitz`（4,581 star，"A radically modular HTML/CSS rendering engine"）、`taffy`（3,851 star，布局库，Servo、Bevy、Zed、Lapce、Slint 都在用）、`anyrender`（127 star，2D 绘制抽象）、`rustd`（255 star，"a rust compiler daemon for up to 25x faster cargo builds"）、`sdk`（309 star）、`dioxus-components`（360 star）、`awesome-dioxus`（326 star）、`docsite`、`dioxus-template`、`accessibility-cli`（103 star）。终端渲染器 `rink`（119 star）与示例集合 `example-projects`（527 star）已归档。SDK 由 8 个 crate 组成：入口、定位、通知、存储、同步、时间、工具、窗口；README 说它是社区维护的，`CRATES.md` 则把它列在 DioxusLabs 自己的仓库名下。

**社区。** README 称 Dioxus 是 "a community-driven project"，主阵地是 Discord 与 GitHub Discussions。README 有六种语言的翻译（中文、波斯文、日文、韩文、葡萄牙文、土耳其文），中文版还保留着英文版已经删掉的六节对比（对比 Tauri、Leptos、Yew、egui、Iced、Electron）。`awesome-dioxus` 收录 66 个条目，其中应用有 Ebou（Mastodon 客户端）、Uplink（点对点加密聊天）、Ambient、Bionic GPT、Floneum、OPOSSUM、Kopuz（音乐播放器）等，也有 Freyr 这样的第三方组件库。还有一个社区组织 `dioxus-community`，README 说那里收纳 "the best Dioxus crates that receive free upgrades and support"。

**治理与商业化。** 没有基金会，没有公开的 RFC 流程，决策权在核心团队。README 的长期目标是 "to become self-sustaining by providing paid high-quality enterprise tools"，但目前没有任何付费产品公开。架构文档的读者写得很直白——"designed to help future Claude agents (and human contributors) understand the codebase deeply"，仓库里还有面向 AI 编码模型的 `llms.txt`，0.7 的发布说明把它当成一项功能来宣传，并说不建议对应用里高风险的部分做所谓的"氛围编程"。这家团队把 AI 辅助开发当成基础设施的一部分（我的判断）。

## 版本演进与 API 稳定性

大版本脉络（GitHub releases）：

| 版本 | 日期 | 要点 |
|---|---|---|
| v0.1.0 | 2022-01-03 | 首个正式发布；React 式组件与 hooks、虚拟 DOM、SSR 与水合 |
| v0.2.0 | 2022-03-10 | 终端渲染器、新路由器、Fermi 全局状态、HTML 到 RSX 转换；桌面"接近 Electron 的功能对等" |
| v0.3.2 | 2023-05-10 | LiveView、Web 与桌面的热重载、Skia 与 WGPU 渲染器、多窗口桌面与直接访问 Tao/Wry、CLI 的 Lua 插件系统 |
| v0.4.0 | 2023-08-02 | 重写的类型安全路由器、全栈、Suspense、CLI 的 lint 与打包、Dioxus STD |
| v0.5.0 | 2024-03-28 | 信号重写、去掉生命周期与 `cx: Scope`、统一的 `launch`、资源热重载、事件系统重写 |
| v0.6.0 | 2024-12-09 | CLI 全面重写、`dx serve` 支持移动端、重做的热重载、原生应用内联的服务端函数、manganis 稳定 |
| v0.7.0 | 2025-10-31 | Subsecond、原生渲染器、Axum 集成、WASM 拆分、Stores、基元组件、基础遥测 |
| v0.7.10 | 2026-07-30 | 稳定线最后一个库版本（只修了热补丁的一个问题） |
| v0.7.11 | 2026-11-27 | 只发 CLI："only `dioxus-cli` is published, and the rest of Dioxus stays at `0.7.10`" |
| v0.8.0-alpha.4 | 2026-11-27 | 主分支线；crate 改名、环境变量改名、新的 `dioxus-core` 门面 |

**节奏。** 0.1 到 0.7 用了三年十个月，小版本间隔从两个月拉到十一个月：0.4 到 0.5 八个月，0.5 到 0.6 八个多月，0.6 到 0.7 十一个月。0.7 之后的补丁并不密：头一个月发了 0.7.1 与 0.7.2，此后半年里又发了七个，0.7.9 停在 2026-05-08；三个月后是 0.7.10，再四个月是只含 CLI 的 0.7.11。0.8 的 alpha 从 2026-05-19 开始，半年里发了五个。GitHub release 只记录了 46 个版本，crates.io 上 `dioxus` 有 59 个，说明不少补丁版本没有写发布说明。

**每个小版本都是一次不兼容。** 文档站为此保留了三份迁移指南：`migration/to_05`、`to_06`、`to_07`。0.5 是最大的一次——发布帖自己说改了十万行代码、一千四百次提交，`use_state` 与 `use_ref` 被放弃，`cx: Scope` 参数被移除，所有生命周期被去掉。0.8 正在做的改动已经写在 alpha.4 的发布说明里：crate 改名（`dioxus-core` 改为 `dioxus-vdom`，原 `dioxus-core` 这个名字让给新的门面 crate，`dioxus-core-macro` 与 `dioxus-core-template` 同步改名）、`DIOXUS_*` 环境变量改名为 `DX_*`（"`dx` still sets both names, and apps still read the old names as a fallback"）、`dioxus-base-types` 被移除、路由器不再依赖全栈 crate。没有迹象表明 1.0 在路上。

**停更与归档。** `dioxus-mobile` crate 停在 0.7.0-alpha.2（移动端并入了 `dioxus-desktop`）；`dioxus-hot-reload` 停在 0.6.0-alpha.2；定时器 hook 从 SDK 的 `dioxus-sdk-time` 挪进了主仓的 `dioxus-timers`（alpha.4 新增，crates.io 累计下载只有 213 次）；终端渲染器所在的 `rink` 已归档。

**安全记录。** `gh api repos/DioxusLabs/dioxus/security-advisories` 返回空数组——截至 2026-12-05 没有任何已发布的安全通告。`SECURITY.md` 要求私有报告（邮箱 security@dioxuslabs.com），承诺通过 GitHub 安全通告与 RustSec 数据库披露。仓库里没有第三方审计的声明。发布说明记载 0.5 的核心重写去掉了全部 unsafe 代码。对桌面应用而言真正的攻击面在 WebView 里加载了什么——前面讲过，导航在首次加载后被锁死、WebSocket 用随机密钥防护，但 `iframe` 默认放行，加载远程内容要自己把关。

## 与相关框架的对比

与报告内其它框架的对照（Dioxus、Tauri、Slint 为 2026-12-05 数据；iced、egui 见各篇明细与总览，2026-11-25）：

| 维度 | Dioxus | Tauri | iced | egui | Slint |
|---|---|---|---|---|---|
| 语言 | Rust（界面与逻辑同一种语言） | Rust 核心 + 任意前端 | Rust | Rust | Rust 核心 + C++ / Python / JS 绑定 |
| 渲染 | 系统 WebView（桌面、移动）、浏览器 DOM（Web）、实验性 Blitz 自绘 | 系统 WebView | 自绘（wgpu 或 CPU 软渲染） | 自绘（epaint） | 自绘：FemtoVG / Skia / 软件 |
| 界面描述 | RSX（类 JSX 的 Rust 宏），HTML 与 CSS | HTML / CSS / JS | Elm 架构，Rust 写视图 | Rust 里即时模式 | `.slint` 声明式语言 |
| 更新模型 | 虚拟 DOM 加信号 | 前端框架自管 | Model / Update / View | 每帧重建 | 属性绑定，惰性细粒度 |
| 内置组件 | 基元组件加 45 个样式组件（注册表） | 无，靠前端生态 | 基础组件，无样式系统 | 控件最全，单一观感 | `std-widgets` 29 项，五套样式 |
| 视频与音频 | WebView 的 HTML5 媒体 | WebView 的 HTML5 媒体 | 不自带 | 不自带 | 不自带 |
| 平台 | Web、桌面三平台、Android、iOS、SSR 与 LiveView、实验性原生 | 桌面、iOS、Android | 桌面、Web | 桌面、Web、Android | 桌面、Android、iOS、Web、嵌入式 Linux、MCU |
| 许可证 | MIT / Apache-2.0 | MIT / Apache-2.0 | MIT | MIT / Apache-2.0 | 三选一（GPLv3 / Royalty-free / 商业） |
| 稳定性 | 0.7.10，无 1.0，每个小版本有不兼容改动 | 2.13.0 稳定，v3 alpha | 0.14.0，发布节奏慢 | 0.37.0，每版都有 breaking changes | 1.x 稳定，1.0 于 2023-04 |
| Star / 最新版 | 40,024 / 0.7.10（0.8.0-alpha.4） | 113,555 / v2.13.0 | 32,121 / 0.14.0 | 32,474 / 0.37.0 | 24,823 / 1.19.1 |

文字分析。**与 Tauri**：两者同属 WebView 路线，底层共享 wry 与 tao，差别在"谁来写界面"。Tauri 让前端团队用任何 Web 框架写界面，Rust 只做核心，两边经 IPC 通信；Dioxus 让 Rust 程序员用 RSX 写界面，组件代码编译成原生代码直接在设备上跑，中文版 README 的对比是 "Tauri 的架构将您的 UI 限制在 JavaScript 或 WebAssembly。使用 Dioxus，你的 Rust 代码可以在用户的设备上原生运行，在你执行像创建线程、访问文件系统等操作时，无需任何 IPC 桥接"。代价是 Dioxus 没有前端生态：没有现成的组件市场，样式靠 CSS，复杂控件要自己写。Tauri 有成文的权限模型与公开的渗透测试报告，Dioxus 没有权限系统的概念——Rust 代码本来就在同一个进程里，不需要隔离。成熟度上差距明显：Tauri 的 v2 自 2024-10 稳定至今两年多，Dioxus 还在 0.x。同一条路线上的第三个成员是 Wails（Go）：界面同样由前端框架写，与 Tauri 的区别在核心语言而不在架构。

**与 iced、egui**：三者都是 Rust，路线不同。iced 与 egui 自己画每一个像素，离屏渲染与自定义绘制是强项，但没有 CSS、没有文本输入法的现成方案（中文版 README 说 Iced 的渲染器 "目前尚未实现"原生的文本输入与无障碍）；Dioxus 把这些交给浏览器引擎，换来原生的文本、输入法与无障碍，代价是 WebView 的内存与平台差异。egui 的即时模式对工具类界面最快；Dioxus 的保留式组件树加 hooks 更适合表单多、状态多的应用。Dioxus 的原生渲染器正是想补上这一块——让同一份 RSX 也能自绘——但它还是实验品，而 iced 的 wgpu 渲染器已经用了多年（我的判断）。

**与 Slint**：两者都想让 Rust 团队不写 Web 技术也能做界面，但取径相反。Slint 自带一门声明式语言、自己的渲染器、从桌面到 MCU 的覆盖和成套的设计工具，API 已经稳定在 1.x 三年多；Dioxus 借 React 的心智模型与浏览器的渲染能力，加上服务端、打包与热补丁这些"应用框架"的部分。Slint 的许可有署名或付费条件，Dioxus 是 MIT 加 Apache-2.0，没有附加条件。要做嵌入式选 Slint；要做全栈 Web 加桌面选 Dioxus。

还有两个问题是官方对比页不会替你回答的。第一是**押哪条版本线**。0.7 是稳定线，但主分支已经是 0.8，crate 改名与环境变量改名都会落到用户头上；每个小版本都有不兼容改动，五年里 API 的大框架变了四次（0.3 的 `cx: Scope`、0.5 的信号、0.6 的 CLI、0.7 的原生与全栈）。新项目今天从 0.7 开始，半年后多半要做一次迁移（我的判断）。第二是**文档与宣传的落差**。54 个空白的文档页面、三处对不上的包体数字、互相矛盾的 Tailwind 说明、过时的路线图与 README，说明这个团队的精力在新功能上，不在把这些收尾；选它要有读源码与看示例的准备（我的判断）。

## 风险、局限与适用建议

风险清单（按严重度）：

1. **没有稳定的 API。** 近五年四个大版本，每个小版本都有不兼容改动，0.8 正在改 crate 与环境变量的名字，1.0 没有时间表。
2. **原生渲染器不成熟。** 实验性，CSS 只支持到 2.1 加 flexbox，crates.io 累计下载只有五万多次，视频与复杂文本的表现未经验证。
3. **文档有大片空白，且与源码不同步。** 0.7 文档源里 54 个页面是零字节占位，打包、部署、平台 API、CI 与 Docker 都没有成文内容；路线图与 README 有过时陈述；Tailwind 的两份文档互相矛盾；架构笔记里的 `WriteMutations` 接口与主分支源码不一致；包体数字三处对不上。
4. **WebView 路线的固有代价。** 桌面与移动端的内存、启动速度、渲染一致性都取决于系统 WebView；Linux 上尤其弱。
5. **没有可复现的性能数据。** 全部是开发者自述的内部数字与没有方法学的倍数。
6. **维护者集中。** 前两名占前 10 名提交的 86%，crates.io 的发布权集中在一人；决策没有公开的 RFC 流程。
7. **应用外壳能力缺口。** 没有单实例、登录启动、深链接、应用内更新器；通知在 SDK 里而不在核心。
8. **遥测默认开启。** CLI 每次运行发心跳并带安装级固定 ID，需要手动关闭。

适合：熟悉 React 的 Rust 团队做 Web 优先、顺带要桌面与移动端的产品；需要服务端渲染、水合与前后端同构的站点；想用一个代码库覆盖浏览器、桌面、手机的内部工具与业务系统；看重开发时的热重载与热补丁、愿意跟着版本迁移的团队。不适合：要求 GPU 自绘的原生观感或自定义渲染（选 iced、GPUI 系或 Slint）；对包体与内存极度敏感、要在无 WebView 的环境运行的工具（选 iced、egui、Slint）；需要三年不动的 API 的长期维护项目（选 Slint 或 Tauri）；没有前端审美与 CSS 经验、又想要开箱即用观感的团队（选 Slint 或 Fyne）。

选型建议：先确认团队接受"界面是 RSX 加 CSS"这件事，用它写一屏有表单、有列表、有异步加载的界面，看 hooks 的规则与显式的 `.read()`、`.write()` 是否顺手；再在目标平台上跑一次 `dx bundle`，核对产物与签名流程，因为这一块没有文档；把 `TELEMETRY=false` 写进开发环境；新项目锁定 0.7 的确切小版本，等 0.8 出正式版再评估迁移。一个具体的画像：五个人的 Rust 小团队，做一个面向开发者的工具，主体是 Web 站点，另外要给用户一个桌面客户端——Dioxus 让他们用一套组件同时交付两端，服务端函数把 API 也收进同一个仓库。反过来，一个人做一个本地的数据查看器，要求启动快、内存小，egui 或 iced 是更省心的选择（我的判断）。

## 参考资料与核实说明

数据采集时间：2026-12-05。本地材料（均只读使用，位于 `/tmp/gui-research-2026-12-05/`，为临时目录；未构建、未运行任何 Dioxus 程序）：

- 主仓浅克隆（`main` 分支，HEAD 53c8f45）：`README.md`、`Cargo.toml`；`notes/` 下的 `CRATES.md`、`SECURITY.md`、`FAQ.md`、`RELEASING.md`、`CONTRIBUTING.md`、`architecture/` 的 00、01、02、04、05、06、07 各篇，以及 `translations/zh-cn/README.md`；`packages/desktop/` 的 `Cargo.toml` 与 `src/` 下的 `edits.rs`、`ipc.rs`、`webview.rs`、`protocol.rs`、`config.rs`、`desktop_context.rs`、`hooks.rs`、`window_component.rs`；`packages/vdom/` 的 `virtual_dom.rs`、`scopes.rs`、`mutations.rs`、`benches/jsframework.rs`；`packages/native/Cargo.toml` 与 `src/lib.rs`；`packages/native-dom/src/dioxus_document.rs`；`packages/document/src/lib.rs`；`packages/signals/src/` 的 `read.rs`、`map.rs`；`packages/hooks/` 的 `use_memo.rs` 与 `docs/derived_state.md`；`packages/cli-telemetry/src/lib.rs`；`packages/dx/src/` 的 `bundler/`、`build/request.rs`、`build/windows.rs`、`config/bundle.rs`、`config/manifest.rs`；`packages/html/src/`；`examples/08-apis/`（多窗口、托盘、菜单、快捷键、视频流、wgpu 子窗口等）；`packages/playwright-tests/` 的目录清单；`.github/workflows/main.yml`。
- 文档仓浅克隆（`DioxusLabs/docsite`，HEAD 675ad77）：`docs-src/0.7/src/` 下的 essentials（basics 的 index、signals；ui 的 styling、hotreload、escape、attributes、assets；fullstack 的 server_functions）、guides（platforms 四篇、testing 的 index 与 web、utilities 的 tailwind、depth 的 custom_renderer、tools 的 creating）、beyond 的 guiding_principles、introduction 的 roadmap、`migration/`、SUMMARY.md；另经 GitHub API 取了 docsite 的 `main` 分支文件树，统计各页面的字节数。
- GitHub API JSON：`dioxus/{meta,languages,participation,branches,releases-all,contributors,org-repos,issues-*,prs-open,security-advisories,docsite-tree,awesome-dioxus}.json`，以及各 release 的正文摘录。
- 注册表：crates.io API（30 余个 crate 的版本、累计下载、`dioxus` 的近 90 天逐日下载）；npm registry（查询 `@dioxus/cli` 不存在）。

未能核实 / 存疑事项：

- 项目没有发布可复现的性能基准，本文也未自行构建或运行任何示例；基准文件里的数字没有版本与日期。
- 包体数字在 README、FAQ 与桌面指南之间不一致（50kb 与 70kb，3 MB 与 5 MB），未能确定各自的测试条件。
- 原生渲染器的输入法、无障碍、视频与文本表现未做运行时验证；`dioxus-native-dom` 里只有一处 `set_ime_enabled`，覆盖范围不详。
- Tailwind 是否真的全自动，只依据发布说明、热重载页与源码里存在 `packages/dx/src/tailwind.rs` 推断，未读其实现，也未运行；Tailwind 指南仍要求手动安装。
- 遥测固定 ID 的生成方式，0.7.0 发布说明（系统信息的哈希）与 `cli-telemetry` 的代码文档（首次运行生成的随机数）说法不一，未读实现。
- 线上文档站是否另有内容来源未核实：0.7 文档源里有 54 个零字节的占位页面，网页抓取工具当天不可用，无法比对线上页面。
- 应用内更新：`packages/` 里没有找到更新器的运行时实现，但不排除 SDK 或社区库里有。
- 顶层架构笔记（`notes/architecture/`）描述的部分接口与主分支源码不一致，本文以源码为准的地方已在正文注明；没有逐篇核对全部 12 篇笔记。
- 对比表里 Tauri、iced、egui、Slint 的数据引自各篇明细与总览，本文未重新采集；iced 渲染器在生产中的使用年头是我的印象。
- 语言构成里的 R 1.65% 是 GitHub 自动识别的结果，仓库里没有 `.r` 文件，成因未查。
