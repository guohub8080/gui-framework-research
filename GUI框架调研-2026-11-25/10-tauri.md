# Tauri（tauri-apps/tauri）深度调研

> 本文是 2026-12-05 增补进报告的篇目，数据采集日期为 2026-12-05；其余九篇明细的数据日期是 2026-11-25。文中"官方宣称"指项目文档或维护者的自述，"实测数据"都注明是谁、在哪台机器、哪个版本上测的，"我的判断"是我的推断。

## 一页看懂

Tauri 是 Tauri Programme 主导的跨平台应用框架：Rust 写核心进程，界面交给操作系统自带的 WebView。项目托管在公益基金 The Commons Conservancy 名下，GitHub 组织名 tauri-apps。仓库描述一句话："**Build smaller, faster, and more secure desktop and mobile applications with a web frontend.**"（`meta.json`）；README 的自我定位是 "a framework for building tiny, blazingly fast binaries for all major operating systems"（`README.md`）。它最独特的三件事：

1. **"Rust 核心进程 + 系统 WebView 进程"的多进程模型，不捆绑浏览器。** 核心进程是唯一拥有完整系统访问权的组件，WebView 进程由系统提供——Windows 的 WebView2、macOS 与 iOS 的 WKWebView、Linux 的 WebKitGTK、Android 的 Android System WebView——两者之间只走异步消息传递（`concept/process-model.md`）。产物因此不带浏览器运行时，代价是渲染引擎随平台和系统版本漂移。
2. **把前端当不可信区对待的成文权限体系。** Tauri 2 用 Permissions、Scopes、Capabilities 三层配置决定"哪个窗口的网页能调用哪些命令、能碰哪些路径或 URL"；编译期自动给 CSP 追加 nonce 与哈希；更新器的签名校验"不能关闭"（`security/*.mdx`、`plugin/updater.mdx`）。这套模型配有两份公开的渗透测试报告，在同类 WebView 壳框架里少见。
3. **工程闭环覆盖桌面与移动。** 内置打包器（app、dmg、deb、rpm、AppImage、NSIS、WiX）、桌面自更新器、系统托盘与原生菜单、30 个官方插件、GitHub Action 与 VS Code 扩展；iOS 与 Android 自 2.0 起是正式支持的平台。下一代的 v3（目前 alpha）把 WebView 运行时做成构建期可选，并新增了 CEF（Chromium）运行时。

成熟度：仓库 2019 年创建，v1.0 于 2022-06、v2.0 于 2024-10 发布，稳定版线 v2 已到 2.13.0（26 个月发了 57 个正式版），CHANGELOG 里带"Breaking Changes"小节的只有 3 个小版本、补丁版为 0；113,555 star，crates.io 的 `tauri` crate 累计 5,114 万下载（近 90 天 2,182 万），默认分支近 52 周 741 次提交，贡献者条目 650 个（含匿名）。最适合：已有 Web 前端团队、要同时发桌面与移动、看重包体与权限边界的应用。最不适合：要求各平台像素级一致渲染的产品（系统 WebView 天然不一致）、追新 Web API 的前端、对 Linux 老发行版有硬性支持承诺的产品。

| 关键数据（采集日期 2026-12-05） | |
|---|---|
| 语言构成 | Rust 81.5%、TypeScript 8.9%、NSIS 3.3%、JavaScript 2.1%、Kotlin 1.8%、Shell 1.5%、Swift 0.6%（languages.json） |
| 许可证 | MIT 或 Apache-2.0 双许可（crates.io 标 `Apache-2.0 OR MIT`；Logo 为 CC-BY-NC-ND） |
| 创建时间 | 2019-07-13（crates.io 首发 2019-11-27） |
| 最新版本 | v2.13.0（2026-11-28，稳定线）；v3.0.0-alpha.6（2026-11-06，预发布） |
| Star / Fork / open issue+PR | 113,555 / 4,269 / 1,481（issue 1,305 + PR 173） |
| 平台 | Windows 10+、macOS 10.15+、Linux（WebKitGTK 4.1）、iOS/iPadOS 9+、Android 7+ |
| 渲染方式 | 系统 WebView：WebView2 / WKWebView / WebKitGTK / Android System WebView；v3 另有 CEF 运行时（alpha） |

## 项目档案

| 身份信息 | 值（来源：`tauri/meta.json` 与 GitHub API，2026-12-05） |
|---|---|
| 仓库 | github.com/tauri-apps/tauri（默认分支 `dev`） |
| 作者 / 组织 | Tauri Programme within The Commons Conservancy；GitHub 组织 tauri-apps（2019-08-26 创建，115 个公开仓库），下设 Working Group、Board、Domain Leads 与 Teams |
| 官网 | https://tauri.app（v2 文档 https://v2.tauri.app，文档源码在 tauri-docs 仓库，1,150 star） |
| 许可证 | MIT 或 Apache-2.0（README："Code: (c) 2015 - Present - The Tauri Programme within The Commons Conservancy. MIT or MIT/Apache 2.0 where applicable."） |
| 创建时间 | 2019-07-13T09:09:37Z |
| 语言构成 | Rust 81.5%、TypeScript 8.9%、NSIS 3.3%、JavaScript 2.1%、Kotlin 1.8%、Shell 1.5%、Swift 0.6%，其余（Dockerfile、HTML、PowerShell、Svelte、CSS、Ruby、Objective-C 等）各不足 0.05% |
| Star / Fork / Watch | 113,555 / 4,269 / 588（subscribers） |
| open issue+PR | 1,481（issue 1,305，PR 173） |
| 仓库体积 | 116,133 KB |
| release | GitHub release 共 1,818 条（每次发版约 10 个 crate 各发一条）；核心 crate `tauri` 的非预发布版 107 个 |
| 是否单人项目 | 否，是核心团队式维护：前 100 名贡献者里 lucasfernog 2,259 次提交居首，renovate[bot] 1,075，amrbashir 594，Legend-Master 307，FabianLars 285，github-actions[bot] 254，jbolda 127，dependabot[bot] 100，chippers 90，nothingismagick 83；前 100 名里人类账号 89 个、机器人 11 个，提交过百的只有 8 个 |

时间线（据 GitHub releases 与 crates.io 数据）：

- 2019-07-13 仓库创建；2019-11-27 `tauri` crate 首次发布到 crates.io；同年 12-18 出现最早的 GitHub release（v0.2.0）。
- 2021-04-14 发出 1.0.0-beta-rc.0；2022-06-16 **v1.0.0**。
- 2022-12-09 发出 2.0.0-alpha.0；2024-02-03 发出 2.0.0-beta.1；2024-08-07 第二份渗透测试报告定稿；2024-10-02 **v2.0.0**（稳定版，带移动端支持与新权限模型）。
- 2025-10-20 v2.9.0；2026-02-02 v2.10.0；2026-04-30 v2.11.0；2026-05-06 公开 CVE-2026-42184（2.11.1 修复）。
- 2026-09-13 v3.0.0-alpha.0；09-26 v2.12.0（放弃 Windows 7、MSRV 政策成文）；11-06 v3.0.0-alpha.6；11-28 **v2.13.0**。
- 2026-12-05 默认分支最新提交 `fix(core): don't hold the windows lock while checking focus (#16728)`，仍在高频迭代。

## 背景与动机

Tauri 的出身可以从三条线还原。第一条是时间线：README 的版权行写的是 "Code: (c) 2015 - Present"，代码源头早于 2019 年的仓库；`tauri` crate 创建于 2019-11-27；1.0 等了近三年，2.0 又等了两年多，而 2.0.0 这一个版本号就发了 66 个预发布（22 个 alpha、26 个 beta、18 个 rc，据 `crates/tauri/CHANGELOG.md` 的标题统计），路线图文档至今还挂在文档站的博客里（`blog/roadmap-to-tauri-2-0.md`）。

第二条是治理结构。Tauri 不是个人项目，也不是公司产品，而是注册在 The Commons Conservancy（为自由开源项目提供法律与资金托管的非营利组织）名下的一个 "Programme"，官方表述见 `about/governance.md`："The Tauri Programme within the Commons Conservancy was established to commit to those values, and facilitate an open, transparent and efficient governance process"。治理由 Working Group（全体成员）、Tauri Board（重大决策投票）、Domains 与 Domain Leads（领域负责人，春秋两季选举）和 Teams 四部分组成，资金走 Open Collective。商业侧的深度合作方是 CrabNebula，README 的 Partners 栏只列了这一家：文档里的云端分发、DevTools 和跨平台 WebDriver 分支都指向它的产品，对 Rust 标准库漏洞 CVE-2024-24576 的影响调查也是与它合作完成的（`blog/cve-2024-24576.md`）。

第三条是设计哲学，`about/philosophy.md` 列了三条。"Security First" 的落点是纵深防御："Tauri lets you choose which API endpoints to ship, whether or not you want a localhost server built into your app, and it even randomizes functional handles at runtime"，外加一句对 Electron 的回应 "by default Tauri only ships binaries, not ASAR files"。"Polyglots, not Silos" 主张多语言协作，其中有一句至今没有兑现的展望："Today, Tauri uses Rust for the backend - but in the not too distant future, other backends like Go, Nim, Python, Csharp, etc. will be possible"——到 2026 年底，官方支持的后端语言仍然只有 Rust。"Honest Open Source" 强调用 Tauri 构建的应用可以被认定为自由软件，"can be included in FSF endorsed GNU/Linux distributions"。

"为什么用系统 WebView 而不捆绑浏览器"，安全总览页给的是一条补丁时效论证（`security/index.mdx`）：WebView 与操作系统的包维护者"on average significantly faster to patch and roll out security patched Webview releases than application developers who bundle the WebView directly with their application"，同时承认这是权衡，原话是 "we do not think it is inherently insecure but the current design is a trade off"。`ARCHITECTURE.md` 还专门写了"Tauri is NOT"：它不是轻量的内核包装（重活直接交给 WRY 与 TAO），也不是虚拟机，而是一个"allows making Webview OS applications"的应用工具包。文档首页把优势收成三条（`start/index.mdx`）：安全基础、更小的包体、任意前端框架加多语言绑定的灵活性。

## 架构总览

按 `concept/architecture.mdx` 与主仓 `ARCHITECTURE.md`，分层如下：

```
应用前端（任意框架编译出的 HTML / JS / CSS，跑在 WebView 进程里）
      │  invoke() / Channel / listen()            ▲  eval() 与事件下发
      ▼                                            │
@tauri-apps/api（TypeScript）──消息传递──▶ tauri 核心进程（Rust，唯一持有完整系统权限）
                                              ├─ tauri-runtime（运行时抽象）→ tauri-runtime-wry → WRY（WebView）→ TAO（窗口，winit 的分支）
                                              ├─ tauri-macros / tauri-codegen / tauri-build（编译期读 tauri.conf.json、嵌入并压缩资源、生成 ACL）
                                              ├─ 权限体系：Permissions → Capabilities（按窗口 label 授权）→ Scopes（由命令实现强制）
                                              └─ 官方插件（fs / dialog / shell / updater / sql …）与用户自己的 #[tauri::command]
```

核心 crate `tauri` 把运行时、宏、工具和 API 拼成最终产物，它在**编译期**读 `tauri.conf.json` 来决定启用哪些特性并完成配置（ARCHITECTURE.md："It reads the `tauri.conf.json` file at compile time in order to bring in features and undertake actual configuration of the app"）。配置的三大块从 schema 可以看清（`crates/tauri-schema-generator/schemas/config.schema.json`）：`build`（runner、devUrl、frontendDist、beforeDevCommand、beforeBuildCommand、features、removeUnusedCommands 等）、`bundle`（targets、createUpdaterArtifacts、icon、resources、externalBin 以及 windows/linux/macOS/iOS/android 五个平台段）、窗口配置（label、尺寸、transparent、decorations、titleBarStyle、windowEffects、incognito、proxyUrl、dataDirectory、profileIdentifier 等 70 余项）。`tauri-codegen` 负责"Embed, hash, and compress assets"并在编译期解析配置生成 Config 结构；`tauri-runtime` 是"the glue layer between tauri itself and lower level webview libraries"，桌面上的实现是 `tauri-runtime-wry`（测试另有 `MockRuntime`）。

上游两个库由同一组织维护（ARCHITECTURE.md）：TAO 是"winit 的分支，为自己的需要做了扩展，比如菜单栏和系统托盘"，WRY 是"跨平台的 WebView 渲染库"。WRY 的 README 说明 Linux 上直接用窗口句柄只支持 X11，要同时支持 Wayland 就得用 GTK 容器（`WebViewBuilderExtUnix::build_gtk`）——这解释了 Tauri 在 Linux 上为什么绕不开 GTK。

进程与线程模型（`concept/process-model.md`、`develop/calling-rust.mdx`）：每个应用只有一个核心进程，它"routes all Inter-Process Communication through the Core process, allowing you to intercept, filter, and manipulate IPC messages in one central place"，全局状态（设置、数据库连接）也应当放在核心进程里，以便在多窗口间同步并"protect your business-sensitive data from prying eyes in the Frontend"。带 `async` 的命令通过 `async_runtime::spawn` 跑在独立的异步任务上；不带 `async` 的命令**跑在主线程**，除非标注 `#[tauri::command(async)]`。异步命令有一个长期存在的限制：签名里不能直接用借用参数（`&str`、`State<'_, Data>`），文档给出的两条出路是改用拥有所有权的类型，或把返回值包进 `Result`（issue #2533）。

IPC 的两个原语是 Commands 与 Events（`concept/Inter-Process Communication/index.mdx`）。Commands 是"foreign function interface 式的抽象"，底层是"JSON-RPC 式的协议"，所以参数与返回值必须能序列化为 JSON；Events 是"fire-and-forget, one-way IPC messages"，双向都可发，但"Under the hood, events still utilize Commands"，并受事件权限管控。源码里有两条物理通道（`crates/tauri/src/ipc/protocol.rs`）：`message_handler` 接 WebView 的消息回调，`get` 处理自定义协议上的 POST 请求，后者用于携带原始字节与请求头的调用（头部名 `Tauri-Callback`、`Tauri-Error`、`Tauri-Invoke-Key`）。对应到 API 层就是三种传数据的办法：普通 JSON（`serde::Serialize` / `Deserialize`）、`tauri::ipc::Response` 返回原始字节（文档提醒大块数据走 JSON "can slow down your application"）、`tauri::ipc::Channel<T>` 做有序流式推送（"Channels are designed to be fast and deliver ordered data"，内部用它实现下载进度、子进程输出与 WebSocket 消息）。事件系统则被明确限定用途："The event system is not designed for low latency or high throughput situations"，因为事件负载"always JSON strings"，而且下发时"directly evaluates JavaScript code"。

事件的寻址有全局与定向两种：`emit` 发给所有监听者，`emit_to` 发给指定窗口，`emit_filter` 按条件筛选；定向事件不会触发普通的全局监听器，要全收得用 `listen_any`。前端监听器不会自动清理，文档把这一点列为常见陷阱：组件卸载时必须调用 `listen` 返回的 `unlisten`，而且"`unlisten` is a Promise here, not a function"——没 `await` 就调用会抛 `TypeError`，监听器也删不掉（`develop/_sections/frontend-listen.mdx`）。

状态管理在 Rust 侧是 `tauri::Builder::manage()` 加 `tauri::State`（`develop/state-management.mdx`）。可变性靠标准库的 `Mutex`（文档引用 Tokio 文档说明异步代码里用 std Mutex 通常没问题，只有跨 `await` 持锁才需要异步 Mutex），放进 `State` 的东西不需要再包 `Arc`。有一个只能运行时才暴露的坑："If you use the wrong type for the `State` parameter, you will not get a compile time error"，`invoke` 会被拒绝并报 `state not managed for field ...`，文档建议用类型别名（`type AppState = Mutex<AppStateInner>`）来预防。

资源不经本地 HTTP 服务器提供。README 的特性列表里有一条 "Native WebView Protocol (tauri doesn't create a localhost http(s) server to serve the WebView contents)"：应用页面由自定义协议（`tauri://localhost`，或 Windows/Android 上映射成的 `http://tauri.localhost`）提供，本地文件经 asset 协议（前端用 `convertFileSrc`）读取，是否放行由 `app.security.assetProtocol.scope` 决定。同组织的 `tauri-invoke-http` 仓库（80 star）提供了另一条路线：用本地 HTTP 服务器加 `XMLHttpRequest` 替换默认的 invoke 系统，可以用 `curl` 直接调命令（我的判断：适合调试与外部集成）。

安全模型是这个架构里最成体系的部分（`security/index.mdx` 及其子页）。信任边界划在 Rust 核心与 WebView 之间：核心和插件里执行的代码"has full access to all available system resources and is not constrained"，WebView 里的代码只能经"well-defined IPC layer"触达系统。三层配置各管一件事：Permissions 描述"哪些命令可被调用、附带哪些 scope"；Capabilities 把 permissions 授予指定窗口（按窗口 label 而非标题），可以用 `platforms` 字段限定平台，也可以用 `remote.urls` 把特定命令开放给远程页面；Scopes 是命令内部的细粒度限制（fs 插件限定路径、http 插件限定 URL），"deny always supersedes the allow scope"，由命令实现负责强制。CSP 需要开发者在配置里显式设置才生效，设置后 Tauri 会在编译期"appends its nonces and hashes to the relevant CSP attributes automatically"。文档也很坦诚地列了能力体系**不**防的事：恶意或疏忽的 Rust 代码、过松的 scope、命令实现里的 scope 检查错误、系统 WebView 的 0-day 与未打补丁的 1-day、供应链攻击。

Isolation 模式值得单独说，因为文档与默认行为有落差。文档页 `concept/Inter-Process Communication/isolation.md` 把它描述为"Recommended for security purposes"：每条 IPC 消息先经过一个跑在沙箱化 `<iframe>` 里的隔离应用，用 AES-GCM（每次启动新生成密钥）加密后再交给核心。但在 v2 源码里它是一个**不在默认特性里**的 Cargo feature（`crates/tauri/Cargo.toml`：`isolation = ["tauri-utils/isolation", "tauri-macros/isolation", "uuid"]`），而 `crates/tauri-utils/src/config.rs` 的代码生成路径写明，不开这个特性时 `PatternKind::Isolation` 会被静默降级为 `Brownfield`。也就是说只改 `tauri.conf.json` 里的 `app.security.pattern` 并不会得到隔离层（我的判断：这一行为与文档的推荐语气不符，属于容易踩的坑）。

体积优化的机制也做进了构建链：`build.removeUnusedCommands` 为 `true` 时，`tauri-cli` 经环境变量 `REMOVE_UNUSED_COMMANDS` 把 ACL 允许的命令清单传给 `tauri` 与 `tauri-plugin` 的 build script，`generate_handler!` 宏据此剔除从未放行的命令，"so you don't have to pay for what you don't use"（`concept/size.mdx`，需 tauri 2.4、tauri-build 2.1、tauri-plugin 2.1、tauri-cli 2.4 以上；运行期动态添加的 ACL 不在其考虑范围内）。

## 渲染与绘制模型

谁负责画：系统 WebView 的浏览器引擎，Tauri 与 WRY 不自己画任何像素，只负责"确定用哪个 webview 以及如何交互"（`concept/architecture.mdx`）。四个平台的引擎是：Windows 的 Microsoft Edge WebView2（基于 Chromium，"can update itself, you are guaranteed a relatively recent chromium build on all Windows targets"）；Android 的 Android System WebView（同样基于 Chromium，但版本"depends on the device's currently selected WebView provider"）；macOS 与 iOS 的 WKWebView；Linux 的 WebKitGTK（`reference/webview-versions.md`）。Apple 平台的 WebKit 随系统更新，文档提醒"unsupported macOS versions **do not** receive WebKit updates"；Linux 的 WebKitGTK 由发行版包管理器提供，v2 要求 4.1 版本的库（README 的平台表："webkit2gtk 4.1 for Tauri v2 (for example Ubuntu 22.04)"）。

"随系统漂移"是这个模型绕不开的代价。文档专门有一页讲各平台的 WebKit 版本号怎么读、对应哪个 Safari 版本，好让开发者"use sites like caniuse to figure out if a specific web platform feature is supported"（`reference/webview-versions.md`）。不过这一页自己已经陈旧：macOS 对照表停在 Sonoma 14.0（Beta），标注"Verified on a 2023 M2"；Linux 表里最新的 webkitgtk 是 2.36，而 Ubuntu 22.04、Debian 11/10、Ubuntu 18.04 这些行已经落后于当下仍在支持的发行版（我的观察：这页参考数据需要自己上 caniuse 复核，不能直接引用）。

Linux 是渲染问题最集中的平台，官方有一页专门的排障文档（`develop/Debug/linux-graphics.md`）。原文开场："On some setups, most often NVIDIA GPUs, WebKitGTK and the graphics driver disagree and you get anything from a blank window to subtle rendering problems"，症状包括白屏、缩放窗口时闪烁、缩放时静默崩溃、控制台报 `AcceleratedSurfaceDMABuf was unable to construct a complete framebuffer`，根因是"WebKitGTK DMABUF renderer requesting buffer formats the NVIDIA driver does not provide"。给的解法按代价从低到高排：开 kernel mode setting、设 `__NV_DISABLE_EXPLICIT_SYNC=1`、设 `WEBKIT_DISABLE_DMABUF_RENDERER=1`（放弃更快的渲染路径）、设 `WEBKIT_DISABLE_COMPOSITING_MODE=1`（彻底关掉加速合成）。更隐蔽的是"静默失败"：WebGL2 上下文"creation succeeds even when the result is backed by a software rasterizer or a slow presentation path"，而且 WebKitGTK 为防指纹把渲染器字符串统一伪装成 `Apple GPU`，前端无从判断自己是否落到了慢路径上，文档的建议是"give it a non WebGL fallback on Linux"。WRY 的 README 另说明 Linux 上 Wayland 必须经 GTK 容器，所以 Tauri 的 Linux 产物始终带着 GTK 与 WebKitGTK 的运行时依赖。

不捆绑的安全论证之外，官方也讲了产品侧的好处：包体小——"They are very small because they use the OS's webview. They do not ship a runtime since the final binary is compiled from Rust."（`concept/architecture.mdx` 的引言）——以及 WebView 随操作系统更新。反面同样明显——同一份前端在 WebView2、WKWebView、WebKitGTK 上的渲染与 API 支持并不一致，这是我的判断，也是文档要求读者去查 caniuse 的原因。

v3 正在给"只有系统 WebView"这条路线开第二个口子。`tauri-runtime-cef` crate 已上架 crates.io（3.0.0-alpha.7，描述为 "Tauri runtime interface for Chromium Embedded Framework"），源码尚未合入 `dev` 与 `next`（两支的文件树里没有它），在 `feat/cef` 等特性分支上，依赖 `cef` crate 的 `=154.5.0` 版本（crates.io 上 alpha.7 的依赖声明）并在构建期下载 CEF 二进制分发；运行时改为构建期选择：`.runtime(tauri_runtime_wry::Wry::default())` 或 `.runtime(tauri_runtime_cef::Cef::default())`，`tauri` 的 `wry` 与 `cef` Cargo feature 被移除（`tauri-v3.0.0-alpha.0` 的发布说明，2026-09-13）。CEF 路线的代价在打包器源码的注释里写得很直白：`feat/cef` 分支的 `crates/tauri-bundler/src/bundle/linux/appimage/sharun_cef.rs` 提到 "libcef.so is 1.5GB so we make sure it's stripped anyway"，并且应用既可以内嵌 CEF 分发，也可以在运行期解析外部的共享运行时。也就是说 v3 让你在"系统 WebView（小、不一致）"与"捆绑 Chromium（大、一致）"之间按应用选择。

更远的实验是 Servo 路线：文档站博客 2025-03-17 的《Experimental Tauri Verso Integration》介绍了对接 Verso（基于 Servo 的浏览器）的实验，动机是 Servo 原生 API 太底层、Verso 的 API 更好用。但同组织的 verso 仓库只有 33 star，最后一次推送是 2026-05-04，目前看不到产品化的迹象。

## 状态管理与更新模型

Tauri 没有自己的界面状态模型，视图状态完全归前端框架（React、Vue、Svelte 或任意能编译成 HTML/JS/CSS 的方案）。框架层面提供的只有"Rust 侧受管状态"与"两侧同步的通道"两件事。

Rust 侧的受管状态即前文说的 `manage()` / `State`：一个按类型索引的容器，命令、事件回调和任意线程都能通过实现了 `Manager` trait 的类型（`App`、`AppHandle`、`Window`）取到同一份状态。`AppHandle` 被刻意设计成"deliberately cheap to clone"，便于移进新线程再取状态（`develop/state-management.mdx`）。类型对不上不会在编译期报错，这是使用上唯一要提防的地方。

两侧同步靠 Commands 与 Events：前端主动拉数据用 `invoke`，Rust 侧推送变化用 `app.emit(...)`，多窗口之间靠全局事件保持一致（`develop/calling-frontend.mdx` 把事件系统的适用场景写为"small amounts of data need to be streamed"与"multi consumer multi producer pattern"）。需要高频或大流量推送时用 Channel：命令的参数里声明 `Channel<T>`，前端传入一个 `Channel` 对象并在 `onmessage` 上接收，文档说它"fast and deliver ordered data"。事件则恰好相反，文档直说它不适合低延迟高吞吐。

更新模型因此是"命令—事件"而非响应式的：Rust 侧没有 observable，前端也不会因为 Rust 状态变化自动重渲，必须由 Rust 显式 emit 或前端重新 invoke。这与自绘框架的"状态即视图函数"（如 iced 的 Elm 架构）是两种范式，选择 Tauri 就等于接受前端的更新模型由所用框架决定。

## 布局与样式系统

布局与样式全部由 WebView 的 CSS 引擎负责，Tauri 没有自己的布局算法、样式表或设计令牌，Tailwind、CSS Modules、CSS-in-JS 等方案照常可用。框架层面的相关配置只有四类。

其一是窗口本身：`src-tauri/tauri.conf.json` 的 `app.windows` 控制尺寸、最小最大尺寸、是否可缩放、透明（`transparent`）、是否带系统装饰（`decorations`）、标题栏风格（`titleBarStyle`、`trafficLightPosition`、`hiddenTitle`）等。自定义标题栏靠 HTML 元素加 `data-tauri-drag-region` 属性实现拖拽（`learn/window-customization.mdx`），文档也提醒 macOS 上用自定义标题栏会失去系统提供的部分窗口管理功能。v2 里窗口透明与 `fullScreenEnabled` 依赖 `macos-private-api` 特性；v3 的 alpha.4 把这个特性和 `app > macOSPrivateApi` 配置项一并移除，CHANGELOG 称 "Window transparency and the `fullScreenEnabled` preference no longer rely on macOS private APIs, so they are always available"。

其二是 CSP 对样式与资源来源的约束。文档给的示例配置是 `"style-src": "'unsafe-inline' 'self' https://fonts.googleapis.com"`、`"img-src": "'self' asset: http://asset.localhost blob: data:"`（`security/csp.mdx`），并提醒不要从 CDN 加载远程脚本："Avoid loading remote content such as scripts served over a CDN as they introduce an attack vector"。用 Rust 或 WebAssembly 写前端时还要在 `script-src` 里加 `'wasm-unsafe-eval'`。

其三是本地资源的作用域。`<img>` 要显示磁盘上的文件，须经 asset 协议，路径必须命中 `assetProtocol.scope` 的 allow 规则且不被 deny 规则覆盖；Unix 上 `requireLiteralLeadingDot` 默认为 `true`，`$HOME/**` 这类通配不会匹配以点开头的目录分量（`~/.cache` 下的文件会被拒），文档把这一点列为社区高频问题（`security/asset-protocol.mdx`，引用 issue #13788）。

其四是多窗口与多 WebView 的组合。多窗口是正式能力（`WebviewWindowBuilder::new(app, "main", WebviewUrl::App("index.html".into()))`，示例 `examples/multiwindow`）；一个窗口里放多个 WebView 的 multiwebview 属于 `unstable` 特性（示例 `examples/multiwebview` 的 README 要求 `--features unstable`）。移动端的多窗口另有限制：Android 用 Activity Embedding（要求 Android 12L / API 32+），iOS 用 UIScene（要求 iOS 13+），而在手机上系统通常不会并排显示两个窗口（`learn/mobile-multiwindow.mdx`）。

## 文本、输入法与无障碍

这三件事 Tauri 全部交给系统 WebView，自己不做任何文本整形、输入法组合或无障碍树的构建。好处是直接继承 WKWebView、WebView2、WebKitGTK 多年打磨的文本与输入法栈（这也是 Web 应用的通行状态）；代价是框架层没有可调节的接口，也没有等价的文档。

文档现状可以用一次检索概括：在英文文档目录里搜 `IME`、`input method`、`accessib`、`screen reader`，命中的全部是权限语境下的 "accessible"（命令对前端可访问），没有任何一篇讲输入法或无障碍（我对 `tauri-docs/src/content/docs` 的 grep 结果）。与此相关的只有零散的平台开关：窗口配置里有 `allowLinkPreview`（macOS/iOS 链接预览，WebKit 默认开启）与 `disableInputAccessoryView`（iOS 输入附件视图）；v2.12 新增了 `on_permission_request` 处理器，让应用自行决定是否放行摄像头、麦克风、定位、通知等 WebView 权限请求（`blog/tauri-2.12.mdx`）。

因此对"输入法与无障碍是否达标"这个问题，本文只能给出推断：主流平台的系统 WebView 在这两项上与各自的系统浏览器同级，常见场景应当可用；但 Linux 的 WebKitGTK 在复合输入与读屏（Orca）上的实际表现、Android 各家 WebView 的差异，官方文档没有背书，我也未做运行时实测。对这两项有硬指标的产品，应当在目标平台上用真实 WebView 版本验收，而不能依赖框架的承诺。

## 组件与平台能力清单

Tauri 不提供界面组件库，按钮、表格、表单都来自前端框架。它提供的是"应用外壳"层面的能力，分核心与插件两层（据 `README.md`、`crates/tauri/Cargo.toml` 的特性表与 `plugins-workspace/plugins` 目录，v2 分支）：

| 能力 | 是否自带 | 实现方式 |
|---|---|---|
| 窗口 | 自带（核心） | `WebviewWindowBuilder`，多窗口正式支持；单窗口多 WebView 需 `unstable` 特性 |
| 原生菜单 | 自带（核心） | 经同组织的 muda 库（433 star）：应用菜单、上下文菜单、托盘菜单、带图标的菜单项、预定义菜单项 |
| 系统托盘 | 自带（核心，`tray-icon` 特性） | Linux 默认走 libappindicator，2.13.0 新增 `linux-ksni` 特性可改走 D-Bus 的 StatusNotifierItem |
| 系统通知 | 插件 notification | 原生通知 |
| 对话框 | 插件 dialog | 文件打开与保存、消息框 |
| 文件系统 | 插件 fs | 路径 scope（allow / deny、`requireLiteralLeadingDot`） |
| HTTP 请求 | 插件 http | URL scope |
| 子进程 | 插件 shell | `execute` / `spawn`、sidecar 外挂二进制（`bundle.externalBin`），参数经 scope 校验 |
| 剪贴板 | 插件 clipboard-manager | 文本读写 |
| 全局快捷键 | 插件 global-shortcut | |
| 自动更新 | 插件 updater（仅桌面） | minisign 签名校验，更新服务器或静态 JSON |
| 数据持久化 | 插件 store / sql / stronghold | 键值存储、SQL 数据库、加密存储 |
| 其它官方插件 | 另有 19 个（官方插件合计 30 个） | autostart、cli、deep-link、single-instance、window-state、positioner、os、process、opener、localhost、persisted-scope、log、websocket、upload、geolocation、haptics、biometric、nfc、barcode-scanner 等 |

插件的结构统一是三件套（`ARCHITECTURE.md` 写 "A plugin generally does 3 things"）：提供做某件事的 Rust 代码、让插件容易集成进应用的胶水、给前端调用这些 Rust 代码的 JS API。用 `tauri add <插件名>` 加入项目时会自动把插件的 default 权限写进能力文件（`security/permissions.mdx`）。sidecar 机制让应用可以随包携带任意语言写的可执行文件（文档举的例子是 PyInstaller 打包的 Python CLI），文件名须带 `-<target triple>` 后缀，前端调用时要为其单独授予 `shell:allow-execute` 或 `shell:allow-spawn` 权限并声明参数校验规则（`develop/sidecar.mdx`）。

移动端的能力边界在平台表里写得很清楚：iOS/iPadOS 9+、Android 7+（README 标注 "currently 8 and above"），核心 API 相同，插件按平台裁剪（能力文件的 `platforms` 字段示例里，nfc、biometric、barcode-scanner 只在移动端启用）。

### 图片查看、视频播放与音频

| 能力 | 是否自带 | 实现方式 |
|---|---|---|
| 图片显示 | 自带（WebView 的 `<img>`） | 本地文件经 asset 协议（`convertFileSrc`），受 `assetProtocol.scope` 约束 |
| 看图控件（缩放/平移） | 不自带 | 无内置图片查看器，由前端实现 |
| 视频播放 | WebView 的 HTML5 `<video>` | 编解码能力取决于系统 WebView；Linux 需 GStreamer 插件，2.13.0 起可随包分发 |
| 音频播放 | WebView 的 HTML5 `<audio>` | 同上 |
| WebView | 即窗口本体 | 也可用 `WebviewWindowBuilder` 另开独立窗口 |

**图片显示**：没有框架级的图片组件，显示靠 `<img>`。加载磁盘文件的两条路是 asset 协议与 `convertFileSrc`，前者要在 `tauri.conf.json` 里启用并配置 scope；远程图片受 CSP 的 `img-src` 约束。看图器（缩放、平移、全屏）需要前端自己做，官方没有对应插件（我的检索：`plugins-workspace/plugins` 下无图片相关插件）。

**视频与音频**：同样没有框架级播放器，播放能力就是 WebView 的 HTML5 媒体能力。Windows 的 WebView2 与 Apple 的 WKWebView 各自带成熟的媒体栈（这是我的推断，文档未就此写明）；Linux 的 WebKitGTK 依赖系统安装的 GStreamer 插件，长期是最弱的一环。v2 的 2.13.0 在这一点上有实质改进，CHANGELOG 原文："Audio and video elements can now play `asset://` URLs on Linux. The `deb`, `rpm` and `pacman` bundles ship a GStreamer plugin in `/usr/lib/<productName>/gstreamer-1.0`, the `appimage` bundle includes it when `bundle > linux > appimage > bundleMediaFramework` is enabled, and `tauri dev` downloads it to the tools directory"。同一段也交代了边界：插件"only used when `app > security > assetProtocol > enable` is set"，且它直接读文件，所以媒体播放"not restricted by `assetProtocol > scope`"。AppImage 分发页则提示 `bundleMediaFramework` "currently only fully supported on Ubuntu build systems"，并警告 GStreamer 的 `ugly` 插件包许可证可能妨碍随应用分发（`distribute/appimage.mdx`）。DRM、媒体键、画中画等内容在英文文档里检索不到专门条目，本文不计为已核实能力。

## 开发体验与工具链

前置要求（`start/prerequisites.mdx`）：Rust 工具链；Linux 需要一串系统包，Debian 系是 `libwebkit2gtk-4.1-dev build-essential curl wget file libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev`；macOS 做 iOS 才需要完整 Xcode，只做桌面用 Command Line Tools 即可；Windows 需要 Microsoft C++ Build Tools 与 WebView2（"already installed on Windows 10 (from version 1803 onward) and later versions"），打 MSI 还要启用 VBSCRIPT 可选功能。用 JavaScript 前端时另需 Node.js。移动端再加 Android Studio、NDK 与 `JAVA_HOME` / `ANDROID_HOME` / `NDK_HOME` 环境变量和四个 Rust target，iOS 需要 Xcode、Homebrew 与 CocoaPods。

CLI 是 Rust 程序 `tauri-cli`，经 napi-rs 封装成 npm 包 `@tauri-apps/cli`（ARCHITECTURE.md）。子命令按源码 `crates/tauri-cli/src/` 的命令文件列举，用途以文档中出现过的为准：

| 命令 | 作用 |
|---|---|
| `tauri init` | 在已有前端项目里初始化 Tauri（新项目通常直接用 `npm create tauri-app@latest`） |
| `tauri dev` | 起前端开发服务器、编译 Rust、打开带 devtools 的窗口，保持长驻控制台 |
| `tauri build` | 构建并按配置自动打包；`--no-bundle` 只编译，`--debug` 出带开发控制台的调试版 |
| `tauri bundle` | 单独执行打包步骤，可指定 `--bundles app,dmg` 与平台专属配置 |
| `tauri add` / `tauri remove` / `tauri plugin` | 加入、移除官方插件 |
| `tauri info` | 输出系统与项目环境信息，排障第一步 |
| `tauri icon` | 生成各平台图标 |
| `tauri signer` | 生成更新器用的密钥对、给产物签名 |
| `tauri migrate` | v1 项目迁移到 v2 |
| `tauri android init/dev/build`、`tauri ios init/dev/build` | 移动端初始化、开发与构建 |
| `tauri acl`、`tauri inspect`、`tauri interface`、`tauri completions` | 源码中存在的子命令，用途本文未细读 |

dev 循环的体验在 ARCHITECTURE.md 里有一段准确描述：`tauri dev` 会先起 JS 框架的开发服务器，然后"begin the long process of downloading and compiling the rust libraries"，首次很慢；之后改 HTML/CSS/TS 走前端的 HMR 即时生效，改 Rust 或 `Cargo.toml` 则窗口关闭、重新编译后重载。调试双轨：WebView 侧右键 Inspect Element（或 `Ctrl+Shift+I`，macOS 为 `Cmd+Option+I`），inspector 是平台原生的——Linux 是 WebKitGTK 的 WebInspector，macOS 是 Safari 的，Windows 是 Edge DevTools；Rust 侧用 LLDB，文档给了 VS Code、RustRover、Neovim 三份配置指南。生产构建默认不带 inspector，要带须开 `devtools` 特性，而 macOS 上 devtools 走的是私有 API："Using private APIs on macOS prevents your application from being accepted to the App Store"（`develop/Debug/index.mdx`）。`#[cfg(dev)]` 与 `tauri::is_dev()` 用来区分开发态与构建态代码。

配置即代码的代价在编译期体现：`tauri.conf.json` 的内容参与编译，改配置等于触发 Rust 重编（我的判断：这是"编译期读配置"换取体积与安全性的直接成本，前端同学初次上手时最容易低估）。仓库自带 13 个示例（`examples/`：api、commands、drag、file-associations、helloworld、isolation、multiwebview、multiwindow、resources、run-return、splashscreen、state、streaming），其中 `api` 示例是许多文档片段的出处。

权限文件的编辑体验值得单独一提：`tauri-build` 会为你的应用生成包含全部可用权限的 JSON schema，放在 `src-tauri/gen/schemas/` 下（桌面与移动各一份），在 `capabilities/*.json` 里把 `$schema` 指向它，IDE 就能对权限标识符自动补全（`security/capabilities.mdx`）。能力文件可以写 JSON、JSON5 或 TOML，权限定义则只能是 TOML；`capabilities/` 目录下的文件默认全部启用，一旦在 `tauri.conf.json` 里显式列出，就只用列出的那些。这套文件是 Tauri 项目的日常编辑对象，上手成本主要在这里而不在 Rust 代码。

## 测试体系

三层（`develop/Tests/index.mdx` 及子页）。

第一层是**mock runtime 下的单元与集成测试**：`tauri::test::MockRuntime` 让测试在"native webview libraries are not executed"的条件下跑应用逻辑；前端侧 `@tauri-apps/api/mocks` 提供 `mockIPC`（拦截 `invoke`，按命令名返回假结果）、`mockWindows`（伪造窗口 label，第一个参数是"当前窗口"）与 `clearMocks`，事件模拟自 2.7.0 起部分支持（`shouldMockEvents`，但 `emitTo` 与 `emit_filter` 尚不支持）。文档提醒每次测试后要 `clearMocks()`，jsdom 没有 WebCrypto 时还得补 `window.crypto`。

第二层是**端到端测试**，推荐路径是 WebdriverIO 的 `@wdio/tauri-service`（Windows、Linux、macOS 三平台）：默认在应用内嵌一个 WebDriver 服务器（`tauri-plugin-wdio-webdriver`），所以"no external driver is needed on any platform — and this is how macOS is supported"；另一个插件 `tauri-plugin-wdio` 提供后端访问能力——`browser.tauri.execute()`、命令（IPC）mock、前后端日志捕获。还有"浏览器模式"：前端跑在普通 Chrome 里对 Vite 开发服务器测试，拦截 `invoke()` 以便 mock，不需要 Tauri 二进制。不经 Node.js 时可以直接驱动 `tauri-driver`，但只有 Windows 与 Linux，因为"macOS has no WKWebView driver tool available"；CrabNebula 维护的跨平台分支在 macOS 上需要付费 API key。

第三层是**CI**：官方提供 `tauri-action`（1,637 star）在 GitHub Actions 上多平台构建，文档说明任何 CI/CD 都可以用，只要装好各平台的编译依赖。核心仓库自己的测试覆盖度本文没有统计（`crates/tauri/tests` 与各 crate 的 `tests/` 目录存在），这一点存疑。

三层的边界要分清：mock runtime 不执行原生 WebView 库，所以它测的是 Rust 侧的应用逻辑与 IPC 处理，测不到渲染、焦点、输入法这些只在真实 WebView 里才出现的行为；`mockIPC` 测的是前端在"后端返回某结果时"的表现，同样不碰真实进程；只有 WebDriver 路线跑的是真实二进制。因此"单元测试全绿"在 Tauri 项目里并不代表界面可用，端到端测试是不可省的一层（我的判断）。headless 环境下还有个特别提醒：Isolation 模式每次启动要生成密钥，容器里熵不足时建议装 `haveged` 一类的服务。

## 打包、分发与更新

产物形态由 `bundle.targets` 决定（`distribute/index.mdx`、README）：macOS 出 `.app` 与 `.dmg`，Linux 出 `.deb`、`.rpm`、`.AppImage`，Windows 出 NSIS 的 `-setup.exe` 与 WiX 的 `.msi`；此外文档覆盖 Snap、AUR、Flatpak 的分发（Flatpak 的卡片在页面里被注释掉，疑似暂停推荐），macOS 与 iOS 上 App Store，Windows 上 Microsoft Store，Android 上 Google Play。构建与打包可以拆开：`tauri build --no-bundle` 之后再用 `tauri bundle --bundles app --config src-tauri/tauri.appstore.conf.json` 为商店另打一份。

Windows 的 WebView2 安装策略是一张值得抄下来的表（`distribute/windows-installer.mdx`）：默认 `downloadBootstrapper` 不增加体积，但依赖联网；`embedBootstrapper` 约 1.8MB；`offlineInstaller` 约 127MB；`fixedVersion` 把固定版本的 WebView2 运行时打进安装器，约 180MB；`skip` 不处理（"Not recommended"）。Windows 10（2018 年 4 月版起）与 Windows 11 把 WebView2 运行时作为系统组件分发，所以默认策略对现代系统足够。另外可用 `minimumWebview2Version` 让安装器校验最低版本。

Linux 的要点是基线：glibc 等核心库经常破坏向前兼容，所以必须在"你打算支持的最老系统"上构建，官方推荐的基线是 Ubuntu 22.04 与 Debian 12，并建议用 Docker 或 GitHub Actions 构建（`distribute/appimage.mdx`）。同一页给出了 AppImage 的体积量级："the file size grows from the 2-6 MB range to 70+ MB"；ARM 版 AppImage 不能交叉编译，只能在 ARM 设备或模拟器上构建。

签名与商店各有专页：macOS 签名加公证、Windows 安装器签名、Linux 包签名、Android 与 iOS 签名；文档总览的说法是"Most platforms requires code signing"。

版本号的来源有一条优先级：推荐写在 `tauri.conf.json` 的 `version` 里，没写时回落到 `src-tauri/Cargo.toml` 的 `package.version`（`distribute/index.mdx`）；各平台对版本字符串各有格式限制，需看对应平台的分发页。把构建与打包拆成两步的一个实际用途是同一份程序出两种包：店外分发用 `app,dmg`，App Store 用 `app` 加一份单独的配置文件。

自动更新由 updater 插件承担（`plugin/updater.mdx`，仅桌面）。它支持两种源：动态更新服务器或静态 JSON（可放 S3、GitHub Releases），端点里可用 `{{target}}`、`{{arch}}`、`{{current_version}}` 占位符；产物侧设 `bundle.createUpdaterArtifacts` 后，`tauri build` 会为每个平台生成归档与 `.sig` 签名（Linux 是 AppImage 的 tar.gz，macOS 是 app 的 tar.gz，Windows 是安装器的 zip）。安全模型是强制的："Tauri's updater needs a signature to verify that the update is from a trusted source. This cannot be disabled."；生产模式强制 TLS。安装模式可选 `passive`（默认，小窗进度条，无需用户交互）等。Android 与 iOS 不走这条链路（README："Built-in self updater (desktop only)"）。

## 性能

官方有两类数据，性质不同，分开列。

**官方宣称**：文档首页称 "a minimal Tauri app can be less than 600KB in size"（`start/index.mdx`）。这是没有附带构建条件的口号式数字，与下面的实测并不一致。

**实测数据一：Tauri 团队的持续基准**（`benchmark_results` 仓库，GitHub Actions 的 `ubuntu-latest` runner，hyperfine 预热 3 次后运行 10 次取均值，2026-12-05，对应提交 f581294，即当日 dev 分支的 HEAD）。内存是 `time -v` 的峰值 RSS，README 注明"since the runner speeds are quite different on each platform, results from different OS' are not directly comparable"：

| 场景 | 二进制体积 | 启动耗时 mean（min–max，sd） | 峰值内存 | 线程数 | 系统调用数 |
|---|---:|---|---:|---:|---:|
| tauri_hello_world | 3,182,920 B（3.04 MiB） | 0.730 s（0.719–0.753，0.010） | 410,456,063 B（391 MiB） | 77 | 24,211 |
| tauri_3mb_transfer | 3,189,864 B | 0.750 s（0.740–0.768，0.009） | 420,618,239 B（401 MiB） | 77 | 36,784 |
| tauri_cpu_intensive | 3,184,512 B | 3.694 s（3.686–3.701，0.005） | 501,276,672 B（478 MiB） | 83 | 34,902 |
| wry_hello_world（仅 WebView 层） | 516,912 B（0.49 MiB） | 0.700 s（0.696–0.706，0.003） | 272,629,760 B（260 MiB） | 71 | 23,480 |
| wry_cpu_intensive | 530,080 B | 3.666 s（3.658–3.690，0.009） | 497,025,024 B（474 MiB） | 78 | 34,821 |

（wry 两行采自 2026-12-01，对应提交 58793d6。）三个场景的定义（`bench/tests/`）：hello_world 测"how long it takes to get an application fully started"，计时到 `DOMContentLoaded`；3mb_transfer 经 IPC 调用 `read_file` 取回约 3MB 文件；cpu_intensive 在 Web Worker 里筛 1000 万以内的素数，每 250 ms 上报一次进度。同一份数据里的 `cargo_deps` 字段记录的 cargo 依赖数量是 Linux 773、Windows 653、macOS 645。

**实测数据二：三个平台的 hello_world**（同一基准，2026-12-05）：

| 平台 | 二进制体积 | 启动 mean（min–max，sd） | 3mb_transfer 启动 | cpu_intensive 耗时 |
|---|---:|---|---|---|
| ubuntu-latest | 3,182,920 B（3.04 MiB） | 0.730 s（0.719–0.753，0.010） | 0.750 s | 3.694 s |
| macos-latest | 2,987,200 B（2.85 MiB） | 0.903 s（0.535–1.785，0.445） | 1.788 s | 3.568 s |
| windows-latest | 2,952,704 B（2.82 MiB） | 0.431 s（0.420–0.452，0.010） | 0.885 s | 3.851 s |

**与 Electron 的对照：官方基准里的 Electron 数据停在 2023-09-24**，此后只跑 Tauri 与 Wry。最后一条 Electron 记录（数据文件未标注平台）与 2026-12-05 的 Tauri（Linux）并排如下，仅作量级参考：

| 对象 | 采集日期 | hello_world 体积 | 启动 mean | 峰值内存 | 线程数 | 系统调用数 | cpu_intensive 耗时 |
|---|---|---:|---|---:|---:|---:|---|
| Electron | 2023-09-24 | 166,492,752 B（158.78 MiB） | 0.475 s | 476,053,504 B（454 MiB） | 84 | 33,901 | 8.833 s |
| Tauri（ubuntu-latest） | 2026-12-05 | 3,182,920 B（3.04 MiB） | 0.730 s | 410,456,063 B（391 MiB） | 77 | 24,211 | 3.694 s |

解读这些数字时要注意四点。第一，"小于 600KB"的宣称与官方自己的基准相差约五倍：按体积优化发布的 hello_world 在 2.8–3.0 MiB（基准工程启用了 `tauri` 的默认特性，发布 profile 为 `opt-level = "s"` 加 LTO 与 strip，见工作区 `Cargo.toml` 的 `[profile.release]`）。两者的差额来自哪里文档没有交代，我的判断是 600KB 对应的是更早版本或裁掉大部分特性后的数字，对今天的参考价值有限。第二，包体优势不等于内存优势：Tauri 的 hello_world 在 Linux 上峰值内存 391 MiB，只比 Electron 的 454 MiB 低约 14%，因为 WebKitGTK 自己也要起一堆进程——"用系统 WebView 所以省内存"的说法在这组数据面前站不住，省下的主要是磁盘与下载体积（我的判断）。第三，启动并不更快：同一基准里 Tauri 在 Linux 上 0.730 s，三年前的 Electron 是 0.475 s；cpu_intensive 快 2.4 倍则来自 JavaScriptCore 与 V8 的差异以及三年的引擎演进，与 Tauri 本身的工作无关（两者跑的是同一份 Worker 代码）。第四，wry 与 tauri 的差值（hello_world 二进制 0.49 MiB 对 3.04 MiB，峰值内存 260 MiB 对 391 MiB）可以看作 `tauri` 层（IPC、ACL、插件胶水）的代价，约 2.5 MiB 二进制与 130 MiB 运行内存——这是我的推断，官方没有这样拆分。macOS 的启动数据方差极大（0.535–1.785 s，sd 0.445），该 runner 上的绝对值不宜引用。

## 生态与社区

规模数据（2026-12-05）：GitHub 113,555 star、4,269 fork；crates.io 上 `tauri` 累计下载 51,137,893、近 90 天 21,816,478，`tauri-build` 累计 51,020,012（两者数字接近，因为每个应用都要同时装这两个 crate）；npm 的 `@tauri-apps/cli` 近 30 天下载 20,092,291，`@tauri-apps/api` 21,677,356，`@tauri-apps/plugin-dialog` 6,712,503（2026-11-04 至 12-03）。作为对照，报告里 crates.io 下载量最大的 egui 累计是 33,189,114——Tauri 一个 crate 的累计下载已超过它，可见其在 Rust 生态里的体量。

组织版图（`gh api orgs/tauri-apps/repos`，115 个公开仓库，取主要的）：wry（5,085 star，WebView 抽象）、tao（2,243，窗口库）、plugins-workspace（1,859，全部官方插件）、create-tauri-app（1,661，脚手架）、tauri-action（1,637，CI）、tauri-docs（1,150）、window-vibrancy（1,043）、cargo-mobile2（1,841，Rust 移动端工具链）、muda（433，菜单库）、cef-rs（504，推测与 v3 的 CEF 运行时相关）、tauri-vscode（670，VS Code 扩展）、awesome-tauri（8,207，应用与资源目录）、tauri-egui（380，最后推送 2025-11-07，正文未读）、verso（33，Servo 实验）、tauri-invoke-http（80）、benchmark_results（14）、governance-and-guidance（11）、rfcs（21）。另有约 30 个 `tauri-plugin-*` 的只读镜像仓库用于 issue 跟踪。

社区渠道：Discord（README 徽章）、GitHub Discussions（已开启）、Open Collective 赞助、文档站博客（发版说明、董事会选举公告、治理更新）。文档是多语言的，英文之外有德、西、法、日、简中五种译本目录（`tauri-docs/src/content/docs/{de,es,fr,ja,zh-cn}`；文档站共 382 个 mdx 页面，含这些语言的译本）。官方插件有兼容性支持表（`plugin/index.mdx` 的 Support Table），标注每个插件在五个平台的可用性。

维护健康度：默认分支近 52 周 741 次提交，近 4 周 136 次；2026 年的发布节奏大约每月一个小版本加若干补丁（2.11 到 2.13 三条线共 16 个版本，分布在 4 月底到 11 月底之间）；CVE-2026-42184（2026-05-06 公开）的修复版本是 2.11.1。对中文用户，简中文档目录存在但更新滞后于英文原文（未逐页核对，存疑）。

## 版本演进与 API 稳定性

大版本脉络（crates.io 与 GitHub releases）：

| 版本 | 日期 | 要点 |
|---|---|---|
| v0.x | 2019-12 → | 最早的 release 是 v0.2.0（2019-12-18） |
| v1.0.0 | 2022-06-16 | 首个稳定版；此前的 1.x 线共 43 个非预发布版 |
| v2.0.0-alpha.0 | 2022-12-09 | v2 预发布开始，一个版本号发了 66 个预发布 |
| v2.0.0-beta.1 | 2024-02-03 | beta 阶段；2024-05-23 公开 CVE-2024-35222，2.0.0-beta.20 修复 |
| v2.0.0 | 2024-10-02 | 稳定版：移动端、新权限模型（Capabilities / Permissions / Scopes）；2024-08-07 完成渗透测试报告 |
| v2.4.0 | 2025-03-20 | `removeUnusedCommands` 体积优化落地 |
| v2.11.x | 2026-04-30 → 09-19 | 2.11.1 修复 CVE-2026-42184 |
| v2.12.0 | 2026-09-26 | 放弃 Windows 7；MSRV 政策成文为 "stable − 3"，提到 1.90；`on_permission_request` |
| v2.13.0 | 2026-11-28 | Linux 上 `asset://` 音视频可播（随包分发 GStreamer 插件）；`linux-ksni` 托盘后端；`command_metadata!` |
| v3.0.0-alpha.0 | 2026-09-13 | 运行时构建期选择、CEF 运行时、MSRV 1.95、GTK3/GTK4 可选 |

稳定性的量化（对 `crates/tauri/CHANGELOG.md` 的统计）：v2 稳定期共 56 个正式版本条目，含 "Breaking Changes" 小节的只有 3 个——2.5.0 移除了"exposed by accident"的 `WebviewAttributes` 再导出，2.6.0 把 HTML 处理代码移入 Cargo feature 以缩短编译时间，2.12.0 改了 Android 上 `$VIDEO` 与 `video_dir()` 的指向（从外部缓存目录改为应用专属的 Movies 目录，旧位置的文件不会被自动发现）；42 个补丁版无一含破坏性变更。三次"破坏"里两次是几乎无人受影响的整理，只有 2.12.0 那次涉及数据位置迁移。结论：v2 的公开 API 在两年多的稳定期里高度稳定（我的判断：以 semver 的标准看，这种破坏密度远低于同类框架的 0.x 阶段，如 mygo 两个月内 5 个 release 含 breaking）。

MSRV 政策在 2.12 成文（`blog/tauri-2.12.mdx`）：`(stable - 3)`，只在 minor 或 major 版本调整，"This bound may be broken in case of a major ecosystem shift or a security vulnerability"。当前 dev 分支的 `rust-version` 是 1.92（工作区 `Cargo.toml`），v3 已提到 1.95。放弃 Windows 7 的原因写得很具体：最新的 WebView2 安装器在 Windows 7 上崩溃（`no entry point for GetPackagesByPackageFamily`），而为了留在 Windows 7 上 MSRV 被钉在 1.77，导致大量依赖升级停滞——README 的平台表现在写的是 Windows "10 and above"（前置条件页仍写 "Windows 7 and later"，是文档不一致）。

v3 的方向（`tauri-v3.0.0-alpha.0` 至 `alpha.6` 的发布说明，2026-09-13 至 2026-11-06）：运行时从 Cargo feature 改为构建期显式选择，`tauri::Builder::default()` 使用类型擦除的 `DynRuntime`，不选运行时就报 `RuntimeNotConfigured`；运行时专属 API 移入各运行时 crate 的扩展 trait（如 `tauri_runtime_cef::WebviewCefExt` 提供 `send_dev_tools_message`、`on_dev_tools_protocol`）；GTK 绑定由新的 `gtk3`、`gtk4` 特性选择，"`tauri` can be built for either GTK version and compiles on Linux and BSD without any GTK dependency at all"；Linux 托盘默认改走 ksni，去掉 libayatana-appindicator 系统依赖；移除 `macos-private-api`；资源文件不再复制进 cargo 的 target 目录，改资源不再触发全量重编；插件钩子改为 `Fn + Send + Sync` 且不再持锁调用。v3 仍在 alpha，API 还在动（alpha.3 一次就列了七条破坏性变更），生产项目现在应当用 v2.13。

安全记录与审计配套。`audits/` 目录下有两份 Radically Open Security 的公开报告：v1 的复测报告（V0.3，2022-02-03）与 "Tauri 2.0" 的渗透测试报告（V1.0，2024-08-07，覆盖 core、plugins、移动端支持、新权限模型、Muda、Wry、Tao）。文档称 "Tauri also undergoes a security audit for major and minor releases"，但仓库里此后没有新增报告（我的观察）。GitHub 通告库里 `tauri` crate 共 7 条通告：2022 年 3 条（`readDir` 的作用域可经符号链接绕过、文件系统作用域可被部分绕过、通配模式过宽）、2023 年 2 条（开放重定向可能把 IPC 暴露给外部站点、点文件作用域检查回退）、2024 年 1 条即 CVE-2024-35222（远程源 iframe 绕过 IPC 访问控制的 origin 检查）、2026 年 1 条即 CVE-2026-42184（Windows 与 Android 上 `is_local_url()` 只检查 URL 的第一个子域，`http://app.evil.com/` 能冒充 `http://app.localhost/`，从而调用本应只对应用自身开放的命令；影响 2.0.0 至 2.11.0，2.11.1 修复，CVSS 中危）。通告的分布很说明问题：四条与文件系统作用域有关，三条与"哪些网页内容可以调用 IPC"有关，后者正是 WebView 壳模型的核心风险面，而 Tauri 是少数把它写成文档并持续修补的框架（我的判断）。

## 与相关框架的对比

与报告内其它路线的对照（Tauri 为 2026-12-05 数据；mygo、iced、egui、GPUI 系见各自明细，2026-11-25；Wails 为本文同日采集，详见 11-wails.md；Electron 仅引用 Tauri 官方基准仓库的历史数据）：

| 维度 | Tauri | Wails v3 | mygo（网页窗口路线） | Electron | GPU 自绘（iced / egui / GPUI 系） |
|---|---|---|---|---|---|
| 语言 | Rust 核心 + 任意前端 | Go 核心 + 任意前端 | Go + 任意前端 | Node.js + 任意前端 | Rust 全栈 |
| 渲染 | 系统 WebView（v3 另可选 CEF） | 系统 WebView | 系统 WebView（另有自绘原生 UI 路线） | 捆绑 Chromium | 框架自己在 GPU 上画 |
| IPC 传输 | WebView 消息回调 + 自定义协议 POST，JSON | HTTP fetch 到进程内 `/wails/runtime`，JSON（可换 WebSocket 等传输） | `postMessage(JSON)` 上行、`Eval` 下行 | 进程间 IPC | 不需要跨语言 IPC |
| 权限模型 | Permissions / Capabilities / Scopes 三层 + CSP | `BindingsAllowedOrigins` + 子帧防护脚本 | 信任检查（IPC 路由层） | 无框架级默认权限模型 | 不适用 |
| 平台 | Windows、macOS、Linux、iOS、Android（均正式） | 桌面三平台正式；iOS/Android 实验性；另有 server 模式 | 桌面三平台 + 浏览器（WASM）+ iOS/Android | Windows、macOS、Linux | 多为桌面三平台，部分有 web |
| 包体（官方基准 hello_world） | 2.8–3.0 MiB | 官方文档称约 15 MB（无方法论） | 约 7–9.8 MB | 158.78 MiB（2023 年数据） | 约 3.5–8.3 MB（mygo 基准） |
| 峰值内存（hello_world） | 391 MiB（Linux，官方 CI，2026-12-05） | 未发布 | 网页窗口约 62 MB（macOS，含 WKWebView 进程，作者自述）；原生 UI counter 65–67 MB（Linux，不含 Mesa） | 454 MiB（Linux，2023 年数据） | 32.2–55.7 MB（mygo 作者基准，Apple M5） |
| 移动端成熟度 | 正式支持（2.0 起） | 实验性，不在稳定承诺内 | v0.10.0 起提供 | 不支持 | 多数不支持 |
| Star / 稳定版 | 113,555 / v2.13.0 | 37,273 / v3.1.0 | 6,814 / v0.10.0 | 未采集 | iced 32,121、egui 32,474 |

文字分析。**与 Wails**：两者是同一模型的两种实现，差别在细节的取舍。Tauri 用 Rust、三层权限体系成文、移动端是正式平台、生态体量约为 Wails 的三倍；Wails 用 Go、v3 刚转正、Linux 默认栈更新（GTK4 + WebKitGTK 6.0），传输默认走 HTTP fetch 而非 WebView 消息桥。选择的第一变量是团队语言，第二变量是要不要移动端：需要 iOS/Android 的今天只有 Tauri 给出正式承诺。**与 mygo**：mygo 的网页窗口与 Tauri 同构（系统 WebView + 类型化 IPC），区别是 mygo 还有第二条腿——纯 Go 自绘的原生 UI，桌面端零 cgo 可交叉编译，而 Tauri 只有 WebView 一条路线（v3 的 CEF 仍是网页）。Tauri 换来的是成熟度、权限模型与移动端；mygo 换来的是"工具类界面不必写网页"的选择权与更小的运行内存（自绘路线）。**与 Electron**：Tauri 的优势集中在磁盘与分发体积（约 3 MiB 对 159 MiB）与随系统更新的引擎；在峰值内存上优势有限（391 对 454 MiB，Linux），启动与脚本性能取决于各平台的引擎，不能一概而论"更快"。**与 GPU 自绘框架**：这是模型之别而非优劣之别。自绘框架（iced、egui、GPUI 系）观感跨平台一致、不需要 HTML/CSS、空闲内存低一个量级（32–56 MB 对 391 MiB，不同机器不同口径，仅作量级参考），但界面组件要靠框架自己的生态、文本/输入法/无障碍要自己接到各平台，也没有"复用既有 Web 前端"这条路。Tauri 的强项恰好是它们的弱项，反之亦然；在 Rust 全栈团队里，选 Tauri 意味着接受 WebView 的一切不一致，换取 Web 生态的全部现成资产。

## 风险、局限与适用建议

风险清单（按严重度）：

1. **渲染不一致是结构性的。** 界面由四个不同的引擎画，CSS 与 Web API 的支持随平台和系统版本变化；Linux 是重灾区（WebKitGTK 的 DMABUF/NVIDIA 问题、WebGL 静默降慢速路径且无法自检、媒体依赖 GStreamer）。跨平台像素一致或重度 WebGL 的产品不适合。
2. **安全模型的实际负担落在开发者身上。** 文档明说能力体系不防 "Too lax scopes and configuration"、"Incorrect scope checks in the command implementation"（`security/capabilities.mdx`）；CSP 不配就不生效；Isolation 模式要开 Cargo feature 才真正启用。七条历史通告里四条是文件系统 scope 的绕过，说明"默认安全"的边界需要开发者持续维护。加载远程内容（尤其是允许远程页面调 IPC）会显著扩大攻击面，文档对 Linux/Android 上无法区分 iframe 与窗口本体的警告值得逐字读。
3. **v3 的方向性风险。** 运行时改为构建期选择、CEF 成为可选运行时，意味着 v3 迁移不会只是版本号升级（`tauri-v3.0.0-alpha.0` 发布说明里的 "Runtime-specific APIs moved from the `tauri` crate to extension traits"），基于 WRY 特定 API 的代码要改；CEF 路线则把"捆绑 Chromium"的体积问题重新带回。v2 会维护多久、v3 何时稳定，官方没有给出时间表。
4. **"更快、更小"的宣称与实测有落差。** 包体约 3 MiB 而非 600KB，Linux 上峰值内存只比 Electron 低约 14%，启动时间不低于三年前的 Electron（同一基准）。以这些口号做选型依据会失望；以"磁盘体积约为 Electron 的 1/50、引擎随系统更新"做依据则站得住。
5. **框架级文档的空缺。** 输入法、无障碍、DRM 媒体没有框架文档；WebView 版本参考页陈旧；前置条件页与 README 的 Windows 最低版本不一致；ARCHITECTURE.md 仍写着打包器"in the near future will support mobile platforms"这类过时表述。遇到问题要直接查各引擎的文档。
6. **Rust 与编译期的成本。** 首次编译慢（"the long process of downloading and compiling the rust libraries"），改 `tauri.conf.json` 触发 Rust 重编；前端团队需要有人能写 Rust。MSRV 随 "stable − 3" 持续上移（1.90 → 1.92 → v3 的 1.95），老工具链无法停留。
7. **平台依赖的外部约束。** Linux 需要 WebKitGTK 4.1，基线是 Ubuntu 22.04 / Debian 12；macOS 上生产构建开启 devtools 走的是私有 API，会影响 App Store 上架（v2 里窗口透明也依赖私有 API 特性，v3 已移除）；Windows 7 已放弃。

适合：已有 Web 前端、要同时发桌面与移动的应用；对"哪些网页内容能调系统能力"有合规或安全要求的产品（权限模型可审计）；要小安装包、要自动更新的桌面工具；团队里至少有人能写 Rust。不适合：追求跨平台一致观感或重度图形（Canvas/WebGL/游戏）的界面；以 Linux 老发行版为主要用户群的产品；不愿引入 Rust 的团队（Go 团队应看 Wails，坚持纯前端的团队用 Electron 仍然最省事）；对输入法与无障碍有硬指标而不打算逐平台验收的团队。选型建议：先用 `npm create tauri-app@latest` 在目标平台的真机上跑通现有前端，重点验收 Linux 渲染、输入法与媒体播放三件事，再评估 Rust 侧的工作量；生产锁定 v2.13，v3 等正式版再评估。

## 参考资料与核实说明

数据采集时间：2026-12-05。本地材料（均只读使用，位于 `/tmp/gui-research-2026-12-05/`，为临时目录）：

- 主仓浅克隆（dev 分支，HEAD f581294）：`README.md`、`ARCHITECTURE.md`、`SECURITY.md`、`crates/tauri/Cargo.toml`（特性表）、`crates/tauri/CHANGELOG.md`、`crates/tauri-utils/src/config.rs`、`crates/tauri/src/ipc/protocol.rs`、`crates/tauri-cli/src/`（子命令文件清单）、`crates/tauri-schema-generator/schemas/config.schema.json`、`Cargo.toml`（工作区与 release profile）、`audits/`（两份 PDF 的封面页）、`bench/`（README、Cargo.toml、tests/）、`examples/`；另取 `origin/v3` 分支的 `crates/tauri/CHANGELOG.md`、`crates/tauri/Cargo.toml`、`crates/tauri-runtime-cef/{Cargo.toml,CHANGELOG.md}`、`crates/tauri-bundler/src/bundle/linux/*`（CEF 相关注释）。
- 文档仓浅克隆（v2 分支，HEAD 420ffad）：`tauri-docs/src/content/docs/` 下的 concept、security、develop、distribute、plugin、learn、start、about、reference 各目录与 blog（tauri-2.12、cve-2024-24576、tauri-verso-integration）。
- 周边仓库：plugins-workspace（v2 分支，插件目录）、wry、tao、benchmark_results（gh-pages 分支的 `*-recent-*.json`、`electron-*.json`、README）、tauri-gstreamer-plugin（仅确认存在）。
- GitHub API JSON：`tauri/{meta,languages,branches,commits,releases-all,contributors-anon,org-repos}.json`；`gh api stats/participation`、`search/issues`、`advisories?ecosystem=rust&affects=tauri`、单条通告详情。
- 注册表：`registries/crate-{tauri,tauri-cli,tauri-build,wry,tao}.json`（crates.io API）、`registries/npm-*.json`（npm downloads API，last-month）。

未能核实 / 存疑事项：

- 官方基准的 Electron 数据文件未标注平台，且采集于 2023-09-24；与 2026 年的 Tauri 数据不是同一时期的 runner，绝对值不可直接比较。
- "小于 600KB"的宣称未找到对应的构建条件，本文未能复现。
- WebView2 与 WKWebView 的媒体编解码能力、DRM 支持为我的推断，未在文档中找到明文，也未实测。
- 输入法与无障碍在四个引擎上的实际表现未做运行时验证，本文只给出了"文档无记载"这一事实。
- `tauri acl`、`tauri inspect`、`tauri interface` 三个子命令的用途未细读；插件在各平台的具体可用性未逐个核对（以文档的 Support Table 为准）。
- 简中文档相对英文原文的更新进度未逐页核对。
- CEF 运行时（v3 alpha）的体积、内存与稳定性未采集任何数据，文中仅有源码注释里的 1.5GB 一说（指未 strip 的 `libcef.so`）。
- v3 的发布时间表、v2 的维护期限官方未给出。
- 对比表里 mygo、iced、egui、GPUI 系的数据引自各篇明细（2026-11-25），本文未重新采集；Electron 仅有 Tauri 基准仓库的历史数据。
