# Wails（wailsapp/wails）深度调研

> 本文是 2026-12-05 增补进报告的篇目，数据采集日期为 2026-12-05；其余九篇明细的数据日期是 2026-11-25。文中"官方宣称"指项目文档或维护者的自述，"实测数据"都注明是谁、在哪台机器、哪个版本上测的，"我的判断"是我的推断。Wails 目前有 v2 与 v3 两条活跃版本线，本文以 v3 为主、v2 为辅。

## 一页看懂

Wails 是 Lea Anthony（GitHub 登录名 leaanthony，常驻悉尼）创建并主导的 Go 桌面应用框架：后端用 Go 写，界面交给操作系统自带的 WebView，前端经自动生成的类型化绑定调用 Go 方法。README 一句话定位："**Build desktop applications using Go & Web Technologies.**"，特性列表里写明 "Uses native rendering engines - _no embedded browser_!"（`README.md`）。仓库创建于 2018 年 12 月，在报告收录的 Go 框架里 star 最多（约为第二名 mygo 的五倍半）。它最独特的三件事：

1. **Go 后端加系统 WebView，绑定由静态分析生成。** 注册为 Service 的普通 Go 结构体，其导出方法自动成为前端可调用的函数，Go 的 struct 变成 TypeScript 的 class 或 interface、enum 变成 TypeScript 的 enum（`v3.0.0` 发布说明）；方法名被折算成确定性的哈希 ID，前端调用的是 `$Call.ByID(…)`。运行时的默认传输是对进程内 `/wails/runtime` 的 HTTP fetch，可以用 `setTransport()` 换成 WebSocket 或自定义协议。
2. **v3 的显式对象模型。** Application、Window、Service、Event 都是显式创建、直接调用的对象，窗口、菜单、对话框、事件、托盘等能力收在 `app.Window`、`app.Dialog`、`app.SystemTray` 这样的 manager 里（`concepts/manager-api.md`）。发布说明的说法是："v3 is a ground-up rework of Wails. Applications, windows, services, events and platform features are now explicit objects you create and talk to directly, so multiple windows, system trays and background services are a normal part of the model rather than workarounds."
3. **把工程化做成可拆开看的东西，并且公开发实验。** 构建系统是项目里的 Taskfile，官方称之为 "A build system you can see"，而不是一条不透明的命令；交叉编译有明确矩阵（Windows 目标免 CGO，macOS 与 Linux 目标经带 Zig 的 Docker 镜像）；此外还有三个公开的实验——CGO-free 的 macOS 与 Linux 后端、名为 Wake 的原生 YAML 构建系统、让 AI 工具驱动运行中应用的内置 MCP 服务。

成熟度：v2 稳定线自 2022-09 起已发 29 个正式版，至今并行维护；v3 从 2023-01 的首个 alpha 到 2026-10-26 转正用了三年零九个月，转正后按"每晚 nightly、每两周一个 minor"的节奏发版。安全面是新变量：2026-10-18 一次性公开 9 条安全通告、11-01 再添 1 条，10 条里 5 条高危。37,273 star，默认分支近 52 周 1,933 次提交，贡献者条目 492 个（含匿名），但主导者一人的提交占前 100 名总和的 62%。最适合：Go 技术栈、要覆盖桌面三平台、界面用 Web 技术的团队。最不适合：需要正式移动端支持的项目、要在窗口里加载不可信网页内容的应用、以及要求"有已发布性能数据可查"的选型。

| 关键数据（采集日期 2026-12-05） | |
|---|---|
| 语言构成 | Go 61.6%、HTML 23.9%、TypeScript 2.9%、JavaScript 2.6%、CSS 2.4%、Objective-C 1.9%、Java 1.4%（languages.json） |
| 许可证 | MIT |
| 创建时间 | 2018-12-15 |
| 最新版本 | v3.1.0（2026-11-01）；v2.17.1（2026-11-01，v2 稳定线） |
| Star / Fork / open issue+PR | 37,273 / 1,957 / 439（issue 196 + PR 243） |
| 平台 | Windows、macOS 12+、Linux（amd64/arm64）；iOS/Android 为实验性；另有 server 模式 |
| 渲染方式 | 系统 WebView：WebView2 / WKWebView / WebKitGTK（v3 默认 GTK4 + WebKitGTK 6.0）/ Android WebView |

## 项目档案

| 身份信息 | 值（来源：`wails/meta.json` 与 GitHub API，2026-12-05） |
|---|---|
| 仓库 | github.com/wailsapp/wails（默认分支 `master`；v2 与 v3 同仓，分别在 `v2/` 与 `v3/` 目录） |
| 作者 / 组织 | 个人主导：Lea Anthony（leaanthony），bio 为 "Creator of Wails… Co-creator of xbar… Hardcore Gopher."，831 followers；GitHub 组织 wailsapp |
| 官网 | https://wails.io（v3 文档）；v2 文档在 https://v2.wails.io |
| 许可证 | MIT |
| 创建时间 | 2018-12-15T23:14:06Z |
| 语言构成 | Go 61.6%、HTML 23.9%、TypeScript 2.9%、JavaScript 2.6%、CSS 2.4%、Objective-C 1.9%、Java 1.4%、Go Template 1.0%、NSIS 0.9%、C 0.6% |
| Star / Fork / Watch | 37,273 / 1,957 / 163（subscribers） |
| open issue+PR | 439（issue 196，PR 243）；已关闭 issue 2,483 |
| 仓库体积 | 613,284 KB |
| release | GitHub release 共 391 个（v0 到 v3 全部计入） |
| 是否单人项目 | 是强主导型：前 100 名贡献者条目合计 6,984 次提交，其中 leaanthony 4,335 次（62%），github-actions[bot] 860，taliesin-ai 336，tmclane 231，stffabi 188，popaprozac 131，dependabot[bot] 97，misitebao 94，fbbdev 80，atterpac 79；提交过百的只有 6 个条目，其中 2 个是机器人 |

时间线（据 GitHub releases 与 Go 模块代理）：

- 2018-12-15 仓库创建；2019-04-25 最早的 GitHub release（v0.11.2）；v0 线共 13 个正式版，到 2019-10-23 的 v0.18.5；2020-05-21 至 2021-12-10 是 v1 线，60 个 release（从 v1.6.0-pre3 到 v1.16.9）。
- 2021-01-04 v2.0.0-alpha.1；2021-09-27 v2.0.0-beta.0；2022-09-13 v2.0.0-rc.1；2022-09-22 **v2.0.0**。
- 2023-01-19 v3.0.0-alpha.0；alpha 线持续三年半，共 122 个预发布版（alpha.0 到 alpha.102，含 alpha2.x 变体）。
- 2024-06-16 v2.9.0；2025-11-08 v2.11.0（绑定加入 origin 校验）。
- 2026-06-14 v3.0.0-alpha.102；07-06 v2.13.0（修复 origin 校验绕过）；08-02 v3.0.0-beta.0；08-10 v2.14.0。
- 2026-10-18 v2.17.0 发布，同日公开 9 条安全通告；10-20 v3.0.0-beta.34；**10-26 v3.0.0**；11-01 v3.1.0、v2.17.1 与第 10 条安全通告。
- 2026-12-04 最新 nightly 为 v3.2.0-nightly.20261204；12-05 默认分支最新提交，仍在高频迭代。

## 背景与动机

作者与出发点都能在 README 的 FAQ 里找到一手材料。名字一条写得很坦率：作者看到 WebView 时想的是 "What I really want is tooling around building a WebView app, a bit like Rails is to Ruby"，所以最初是 "a play on words (Webview on Rails)"，"It just so happened to also be a homophone of the English name for the Country I am from. So it stuck"。"Is this an alternative to Electron?" 的回答是 "Depends on your requirements. It's designed to make it easy for Go programmers to make lightweight desktop applications or add a frontend to their existing applications"；"Who is this project aimed at?" 的回答是 "Go programmers who want to bundle an HTML/JS/CSS frontend with their applications, without resorting to creating a server and opening a browser to view it"。README 末尾还有一节 "Inspiration"，声明 "This project was mainly coded to the following albums"，列了十三张。README 的贡献者一节写着 "The contributors list is getting too big for the readme!"，名单移到了 wails.io/credits。

版本脉络体现了三次取舍。v2（2022-09）确立了沿用至今的基本形态：`wails.Run(&options.App{...})` 加 `Bind`，运行时库在 Go 与 JavaScript 两侧各有一份，`wails dev` 用 Vite 做热更新，v2 的介绍页强调 "No CGO or external DLLs required on Windows" 与 "Applications built with Wails are Apple & Microsoft Store compliant"（`website/docs/introduction.mdx`）。v3 的动机在发布说明里写成了"重做"：窗口、托盘、后台服务在 v2 里要靠变通，v3 把它们做成模型的一部分；构建系统从一条不透明命令改成 Taskfile，理由是让开发者 "read, extend and debug"；发版从按功能改成按时间。

治理方式是个人主导加成文流程。`contributing/release-policy.md` 写明 "Release rights are limited to the project Lead"，"Contributors never tag or publish"，他们只在 PR 标题或描述里写用户可见的变更；README 写明新功能与公开行为的改变要走 WEP（Wails Enhancement Proposal），"submitted as a draft pull request rather than a feature-request issue"；移动端、CGO-free 后端与 MCP 服务被明确定性为实验，"outside the stable compatibility contract"（`v3/wep/README.md`）。实验的发布哲学写在 `experimental/index.md`："We'd rather try things in public and learn fast than ship only what we're already certain about"，同一页也提醒 "Don't build anything load-bearing on them without being ready for churn"。商业支持来自赞助：发布说明致谢了 JetBrains、ZSA 与 CodeRabbit。

## 架构总览

按 `concepts/architecture.md`、`contributing/runtime-internals.md` 与源码，v3 的分层如下：

```
应用前端（任意框架编译出的 HTML / JS / CSS，跑在系统 WebView 里）
      │  绑定函数 $Call.ByID(...) → fetch("/wails/runtime")      ▲  ExecJS 注入执行、事件下发
      ▼                                                            │
@wailsio/runtime（npm，TypeScript 运行时）──HTTP POST（JSON）──▶ Go 应用进程（单个二进制，前端资源 go:embed）
                                                              ├─ internal/assetserver：进程内应答静态资源与 /wails/runtime
                                                              ├─ pkg/application：App、Window、Service、Event 与 Manager API
                                                              ├─ messageprocessor_*.go：call / window / dialog / clipboard / events …
                                                              ├─ bindings.go：reflect 分发到服务的导出方法
                                                              └─ 平台后端：WebView2（Windows，无 cgo）/ WKWebView（macOS）/ GTK + WebKitGTK（Linux，cgo；purego 实验中）
```

应用的最小写法（`concepts/build-system.md`）：

```go
//go:embed frontend/dist
var assets embed.FS

func main() {
    app := application.New(application.Options{
        Name: "My App",
        Assets: application.AssetOptions{
            Handler: application.AssetFileServerFS(assets),
        },
    })
    app.Window.New()
    app.Run()
}
```

后端能力通过 Service 暴露：普通 Go 结构体经 `application.NewService(&GreetService{...})` 注册，导出方法即可被前端调用；Service 可以实现可选的 `ServiceStartup` 与 `ServiceShutdown` 接口（`v3/pkg/application/services.go`），也能提供 HTTP 路由。应用级的操作经 Manager 触达。管理器一页称 API "organises application functionality into twelve focused areas (one logger plus eleven managers)"，页面实际列出的是十二个 manager：`app.Window`、`app.ContextMenu`、`app.KeyBinding`、`app.Browser`、`app.Env`、`app.Dialog`、`app.Event`、`app.Menu`、`app.Screen`、`app.Clipboard`、`app.SystemTray`、`app.Autostart`；源码里 `App` 结构体上另有 `GlobalShortcut` 与 `Updater` 两个字段（`v3/pkg/application/application.go`）。这一页还声明 v3 与 v2 是干净的分界："Wails 3 is a clean break from v2 — there is no per-call wrapper layer to maintain compatibility with the old `app.NewWebviewWindow(...)`-style API"。

**绑定的生成与调用**是 Wails 最核心的一条链路（`contributing/binding-system.md`）。生成侧用 `go/packages` 做静态分析：收集服务、方法签名、参数与返回类型、模型以及 `//wails:inject`、`//wails:ignore` 这类指令注释，不支持的类型直接在构建期报错；输出是每个服务一个 ES 模块，放在 `frontend/bindings/<完整 Go import 路径>/` 下（v2 的 `frontend/src/wailsjs/` 目录在 v3 里不复存在）。每个方法由"全限定名的 FNV-1a 哈希"得到一个数值 ID，生成的代码形如 `return $Call.ByID(2042131923, msg)`，加 `-names` 则生成 `$Call.ByName("pkg.Struct.Method", ...)`；每次 `wails3 dev` 或 `wails3 build` 都会重新生成并覆盖。调用侧由 `pkg/application/messageprocessor_call.go` 接收，按 ID 或名字在绑定表里查找并调用。这一页文档对性能宣传做了一次难得的澄清，原文是：Don't read older claims of "zero reflection at runtime" too literally — the generator avoids reflection, but the runtime dispatcher uses it.

**传输的真实路径**要专门说，因为概念页与运行时实现并不一致。`concepts/bridge.md` 写的是 "No HTTP, no IPC, no process boundaries. Just **direct function calls** with **type safety**"；而运行时源码 `v3/internal/runtime/desktop/@wailsio/runtime/src/runtime.ts` 的默认实现是对 `window.location.origin + "/wails/runtime"` 的 `fetch(..., { method: 'POST' })`，请求体是 JSON，带 `x-wails-client-id` 与 `x-wails-window-name` 两个头，超过阈值的请求体分块发送；`application_options.go` 的注释原话是 "The default transport uses HTTP fetch requests to /wails/runtime + events via js.Exec in webview"。这条 HTTP 请求不出机器，由进程内的 asset server 经 WebView 的自定义协议应答，没有网络套接字，但确实是一次完整的请求与响应序列化。v3.0.0 的已知限制也印证了这一点："bound-method calls from child frames go over HTTP to `/wails/runtime`, so the guard does not restrict them"。变更日志里还有一条修复能说明路径：Linux 上 asset server 曾在工作 goroutine 里完成 `WebKitURISchemeRequest`、在 GTK 主线程之外调用非线程安全的 WebKit2GTK 函数，长时间运行的应用在频繁加载资源时会反复崩溃（#5631、#5557）。想换通道可以用 `setTransport()` 实现 `RuntimeTransport` 接口，仓库自带 WebSocket 传输的示例（`v3/examples/websocket-transport`）。Android 是例外：WebView 投递不了 fetch 的 POST 请求体，所以改走 `window.wails.invokeAsync` 这个 JavascriptInterface 桥。

对照 v2 可以看到这是一次有意的改动。v2 的运行时脚本 `v2/internal/frontend/runtime/desktop/ipc.js` 直接用 WebView 的消息通道：Windows 上是 `window.WailsInvoke = (message) => window.chrome.webview.postMessage(message)`，macOS 与 Linux 上是 `window.webkit.messageHandlers.external.postMessage(message)`。v3 里这些原生通道仍然注册着（macOS 的 `addScriptMessageHandler` 名为 `external`，Linux 的 `register_script_message_handler(manager, "external")`，Windows 的 `WebMessageReceived` 回调），供框架自己的控制消息与事件使用，而绑定调用改走了 HTTP。v2.5.0 的发布说明早就交代过前提：AssetServer 对 HTTP 请求体的支持依赖 WebKit2GTK 2.40 以上（当时要加 `webkit2_40` 标签）；v3 把默认传输换成 HTTP POST 之后，Linux 基线随之上抬到更新的 WebKitGTK，是我的推断。

**资源服务**有两种模式，由构建标签切换（`contributing/asset-server.md`）。开发模式下 asset server 把非运行时路径的请求反向代理到 `FRONTEND_DEVSERVER_URL` 指向的前端开发服务器（CLI 设 `WAILS_VITE_PORT`，默认 9245），静态文件直接从磁盘读，于是 Vite 的热更新照常工作；生产模式下前端产物经 `go:embed` 进二进制，请求先找嵌入资源、找不到回落 `index.html` 以支持单页应用路由，无扩展名的文件嗅探前 512 字节判断类型，并 "disallows `file://` navigation and sets `nosniff`"。移动端文档强调资源 "are served directly from Go memory, not a localhost server. No open ports, no loopback, no extra latency"。

**并发模型**：主线程由各平台的 `mainthread` 机制独占（macOS 经 Cgo 到 Foundation，Linux 经 GTK，Windows 用 `AttachThreadInput`），窗口与 WebView 的操作排回主线程；绑定方法的每次调用各自跑在 goroutine 里，`messageprocessor_call.go` 为每个 `call-id` 登记一个可取消的 context（`context.WithCancel(context.WithoutCancel(ctx))`），前端可以发"取消调用"的消息，服务方法里用 `ctx.Done()` 就能收到取消。事件分三层：应用事件（`events.Common.ApplicationStarted` 这类）、窗口事件（`events.Common.WindowFocus`、`WindowDidResize`）、自定义事件，事件名常量由 `wails3 generate constants` 从 Go 事件类型生成。

**cgo 的分布**决定了交叉编译的难易。`runtime-internals.md` 的说法是 "Linux is heavily Cgo by necessity"（`linux_cgo.go` 约 69 KB，加上 `linux_cgo_gtk4.*` 约 50 KB 以上；GTK3 旧路径另有约 80 KB 的 `linux_cgo_gtk3.go`），macOS 与 Windows 只在必要处用 cgo；实验特性页则写明 "Windows already builds without cgo and is unaffected"。v3.1.0 加入的 CGO-free 后端用 purego 在运行期加载系统库，把 macOS 与 Linux 也纳入"无 C 工具链"的行列，目前是实验。

**server 模式**是 v3 独有的形态（`guides/server-build.md`）：加 `server` 构建标签后，同一份应用代码变成不创建原生窗口的纯 HTTP 服务，用于部署到服务器与容器、在没有显示服务的环境里跑集成测试，以及"桌面与网页共用一份代码"；每个浏览器标签页被表示成一个名为 `browser-1`、`browser-2` 的"窗口"。

文档对安全的自我描述值得单独一提。`concepts/architecture.md` 的 Security Model 一节写的是 "Wails provides a secure-by-default architecture"：前端被标为不可信，桥层负责校验"方法是否存在、类型是否正确、是否允许访问"，列出的四项特性是方法白名单（只有显式注册的 Service 的导出方法可调）、类型校验、没有 eval、按窗口隔离的调用上下文。这套描述在"窗口里的网页内容就是应用自己的前端"这个前提下成立；它没有回答的问题是：当窗口里混入并非应用自己的网页内容（第三方 iframe、远程页面）时，边界在哪里。2026 年 10 月那批安全通告里与运行时相关的几条，恰好都落在这个没有被回答的问题上（见"版本演进与 API 稳定性"）。

## 渲染与绘制模型

谁负责画：系统 WebView 的引擎，Wails 自己不画任何像素。README 的表述是 "Uses native rendering engines - no embedded browser!"；v2 介绍页补充 "It does not embed a browser, so it delivers a small runtime. Instead, it reuses the native rendering engine for the platform"。三个桌面平台的引擎分别是 WebView2、WKWebView 与 WebKitGTK，移动端是 iOS 的 WKWebView 与 Android 的 Android WebView（配 `WebViewAssetLoader`）。

Linux 的栈在 v2 与 v3 之间换了一代，这是本次调研里 Wails 最实质的变化之一。v2 用 GTK3 加 WebKitGTK 4.0（包名 `libgtk-3-dev` 与 `libwebkit2gtk-4.0-dev`，`website/docs/guides/linux-distro-support.mdx`），v2.9.0 起可以用 `-tags webkit2_41` 编 4.1 版。v3 的默认栈是 **GTK4 加 WebKitGTK 6.0**，变更日志显示它是到 alpha.93 才升为默认的；GTK3 与 WebKitGTK 4.1 的旧路径仍在，面向 "distributions that don't yet ship WebKitGTK 6.0 (Ubuntu 22.04 LTS, Debian 12, Fedora ≤ 39, RHEL 9.x)"，文档写明它 "supported through the v3.0.x line"，"`-tags gtk3` will be removed in v3.1"（`guides/build/linux.md`）。不过 v3.1.0 已于 2026-11-01 发布，master 上 `linux_cgo_gtk3.go` 仍在、v3.1.0 的发布说明与变更日志里没有移除记录，旧路径的实际寿命目前以文档为准还是以代码为准并不明确。两套栈有可见的差异：GTK4 的文件对话框默认走 `xdg-desktop-portal`，默认目录与自定义过滤器的表现与 GTK3 不同；GTK4 支持在标题栏放汉堡按钮式的 `LinuxMenuStylePrimaryMenu`；分数缩放依赖 GTK 4.14 起的 `gdk_monitor_get_scale`。

选新栈的好处是拿到更新的 WebKit 与更多特性，代价是把基线抬高了：仍在支持期内但没有 WebKitGTK 6.0 的发行版只能走旧路径，而旧路径的寿命被限定在 v3.0.x。对比之下 Tauri v2 的 Linux 基线是 WebKitGTK 4.1（Ubuntu 22.04 / Debian 12），到 v3.0.0-alpha.0 才把 GTK3/GTK4 做成构建期可选（见 10-tauri.md）；两家的动作指向同一个问题——WebKitGTK 的 API 大版本更替快、发行版跟进慢（我的判断）。

macOS 上 WebKit 随系统更新，生成的构建任务以 macOS 12.0 及以上为部署目标，文档同时说明这只是标准构建的部署目标，"not a claim that every custom build configuration supports older systems"（`getting-started/installation.md`）。窗口透明有一处私有 API 依赖：要让 WebView 本身透明，需要设 `Mac.Backdrop: application.MacBackdropTransparent` 并以 `-tags private_mac_apis` 构建，否则 HTML 与 CSS 的透明背景不会透到原生层（`features/windows/frameless.md`）。

与 Tauri 相同，"系统 WebView"意味着渲染随平台漂移。Tauri 官方有一页专门的 Linux 图形排障文档（见 10-tauri.md），Wails 的 `troubleshooting/` 目录下只有索引、`mac-syso` 与 `windows` 三项，没有 Linux 的对应页面。video 示例的 README 用一张状态表说明平台差异：只有 Windows 标了 "Working"，Mac 与 Linux 两格是空的（`v3/examples/video/README.md`）。

## 状态管理与更新模型

Wails 没有自己的界面状态模型。前端的视图状态归所用框架，Go 侧的状态就是普通的 Go 结构体：架构文档的示例注释写的就是 "Define a service (just a regular Go struct)"，字段即状态，方法即对外接口。框架提供的是把两侧接起来的三样东西——同步的绑定调用、异步的事件、以及流。

绑定调用是请求与响应：前端 `await Greet("World")`，Go 方法返回，Promise 兑现；Go 方法返回 `error` 时 Promise 被拒绝（`contributing/binding-system.md` 的映射表）。调用带 context，服务可以通过 `ctx.Value(application.WindowKey).(application.Window)` 拿到发起调用的窗口，从而知道"是谁在问我"（`concepts/bridge.md`）。

事件是发布与订阅：Go 侧 `app.Event.Emit("custom", data)`，Go 侧与 JS 侧都能订阅；发布说明称事件负载带类型、两端都可用，另有一类平台系统事件（主题切换、休眠与唤醒）。需要持续推送时用 Stream：v3.0.0-beta.8 加入，"bidirectional byte streams between Go and JavaScript with the WebSocket programming model and no listening socket"，Go 侧 `app.HandleStream(name, handler)` 声明一条流，前端 `Stream(name)` 得到一个 WebSocket 形状的对象（变更日志；指南见 `guides/streams.md` 与 `guides/streams-from-websockets.md`）。文档对大对象的态度很明确："Avoid streaming large byte slices over the bridge — serve them via the asset server instead"。

因此更新模型同样是"调用与事件"而非响应式：Go 状态变化不会自动反映到界面，必须由 Go 显式发事件，或由前端重新调用。Wails 没有提供类似 Tauri `Channel` 的独立原语，流式需求由 Stream 与自定义传输承担。

## 布局与样式系统

布局与样式由 WebView 的 CSS 引擎负责，Wails 没有自己的布局算法、样式表或设计令牌。框架层面与"样式"相关的是窗口外观：

- **无边框与自定义标题栏**：`Frameless` 加 `TitleBar.AppearsTransparent` 之后标题栏完全由 HTML 与 CSS 绘制。Windows 上的亮点是 `WebView2CompositionHosting`：文档的原话是 "Wails tracks DOM rectangles marked with `--wails-non-client-region`, maps them to Windows hit-test values such as `HTMINBUTTON`, `HTMAXBUTTON`, and `HTCLOSE`"，于是自定义的最大化按钮也能触发 Windows 11 的 Snap Layouts，鼠标输入再被转发回合成托管的 WebView（`features/windows/frameless.md`）。macOS 上对应的是透明标题栏与 `Mac.Backdrop`。
- **Liquid Glass**：v3.0.0 发布说明称支持 "native Liquid Glass on macOS 26 with a fallback on earlier versions"，仓库有 `liquid-glass` 示例；无边框文档页里没有出现 liquid 字样，具体 API 以示例为准（本文未读示例源码）。
- **多窗口**：`app.Window.New()` 与 `NewWithOptions(...)`，每个窗口有自己的选项、事件与生命周期（`features/windows/multiple.md`）。
- **菜单与上下文菜单**：应用菜单、上下文菜单、托盘菜单都可在运行期更新。发布说明称上下文菜单可以 "from HTML with WML attributes" 声明；WML（Wails Markup Language）在运行时参考页里列出五个声明式属性（`wml-event`、`wml-window`、`wml-target-window`、`wml-openurl`、`wml-confirm`），而专门的 WML 指南页目前只是一句 "This page is a placeholder"（`guides/advanced/wml.md`）。
- **notch 窗口**：macOS 上可以把窗口延伸到刘海区并安全地避开它（`features/windows/notch-windows.md`）。

## 文本、输入法与无障碍

与 Tauri 一样，这三件事全部交给系统 WebView，框架不做文本整形、输入法组合与无障碍树。文档的情况也类似：在英文文档里检索 `IME`、`input method`、`accessib`、`screen reader`、`VoiceOver`、`Narrator`，命中的只有对话框页里一句 "Accessibility built-in"、示例模板按钮上的 `aria-label`、变更日志里"给 helloworld 模板加 aria-label 以便 Appium 测试"一条（PR #4760），以及 iOS 的 `DisableInputAccessoryView` 选项，没有任何专门页面。

与 Tauri 不同的是，Wails 在"网页能向系统要什么"上提供的是一个很小而清晰的开关：`WebviewWindowOptions.Permissions` 是一张表，键是五种能力（麦克风、摄像头、定位、通知、剪贴板读取），值是三种策略（Default、Allow、Deny）（`features/windows/permissions.md`）。这一页把各平台的差异写得相当细，也顺带交代了一段历史：在加这张表之前，Wails 在 Windows 上无条件调用 `SetGlobalPermission(Allow)`，"silently granting all capabilities"；Linux 的 WebKitGTK 没有原生权限提示，目前只接通了摄像头与麦克风，其余三种 "not yet wired up and remain denied regardless of the policy you set"；macOS 上 Allow 只是跳过 WebKit 自己的询问，系统的 TCC 授权仍然独立生效，且 macOS 12 以下没有对应的委托方法。

对输入法与无障碍是否达标，本文只能给出推断：三个桌面引擎在这两项上与各自的系统浏览器同级，常见场景应当可用；但 Linux 从 WebKitGTK 4.x 换到 6.0 之后的实际表现、Android 各家 WebView 的差异，官方文档没有背书，我也未做运行时实测。

## 组件与平台能力清单

Wails 不提供界面组件库。它提供的是"应用外壳"层面的能力，v3 全部收在核心包里，不再像 Tauri 那样拆成插件（据 `v3.0.0` 发布说明与 `docs/mpress/content/features/`）：

| 能力 | 是否自带 | 实现方式 |
|---|---|---|
| 窗口 | 自带 | 多窗口、无边框、自定义标题栏、notch 窗口、每窗权限映射 |
| 菜单 | 自带 | 应用菜单、上下文菜单、托盘菜单，可运行期更新 |
| 系统托盘 | 自带 | 亮暗两套图标、macOS template icon、可把窗口附到托盘图标上 |
| 对话框 | 自带 | 原生消息与询问对话框、文件打开与保存，另有自定义对话框 |
| 通知 | 自带 | 原生桌面通知，可带操作按钮 |
| 剪贴板 | 自带 | `app.Clipboard`，文本读写 |
| 快捷键 | 自带 | 窗口与应用级按键绑定、全局快捷键；macOS 上字母快捷键跟随键盘布局的实际标注 |
| 拖放 | 自带 | 文件拖放与 HTML5 拖放；原生层拦截事件，落点判定在 JavaScript 里完成 |
| 登录启动 | 自带 | `app.Autostart`：macOS 用 SMAppService（打包的 .app，macOS 13+）或 LaunchAgent，Windows 用 `HKCU\…\Run` 注册表键，Linux 用 XDG 的 `.desktop` |
| 应用内更新 | 自带 | `app.Updater`，见下文 |
| 浏览器、环境、屏幕 | 自带 | `app.Browser` 打开网址与文件；`app.Env` 取系统信息与深浅色；`app.Screen` 管显示器与坐标换算 |
| 单实例、文件关联、自定义 URL 协议 | 自带 | `v3.0.0` 发布说明列明 |
| 服务端路由 | 自带 | Service 可以提供 HTTP 路由，另有 gin 的集成指南 |
| 混淆构建 | 自带 | `wails3 build --obfuscated`，经 garble；绑定生成器可输出稳定的绑定 ID |
| AI 控制（MCP） | 实验 | `mcp` 构建标签 |
| 移动端能力 | 实验 | 触觉、定位、生物识别、通知、安全存储、分享等，见 Kitchen Sink 示例 |

拖放的实现方式值得一提，因为它说明了 Wails 处理平台差异的思路（`contributing/runtime-internals.md`）：三平台都是 "a JavaScript-first approach"——原生层只负责拦截系统拖放事件并通知 JavaScript，真正的落点查找与 DOM 交互由运行时脚本完成（目标元素带 `data-file-drop-target` 标记），JavaScript 再把文件路径与目标元素回传给 Go，Go 发出 `WindowFilesDropped` 事件。文档还记录了 GTK 上必须区分"外部文件拖入"与"页面内 HTML5 拖放"的原因：两者都要经过 GTK 的拖放信号，靠检查目标类型里有没有 `text/uri-list` 来分辨。

### 图片查看、视频播放与音频

| 能力 | 是否自带 | 实现方式 |
|---|---|---|
| 图片显示 | WebView 的 `<img>` | 资源经 `go:embed` 进二进制，由进程内 asset server 提供 |
| 看图控件（缩放/平移） | 不自带 | 无内置图片查看器，由前端实现 |
| 视频播放 | WebView 的 HTML5 `<video>` | 编解码能力取决于系统 WebView；macOS 可开 `EnableAutoplayWithoutUserAction` |
| 音频播放 | WebView 的 HTML5 `<audio>` | 同上 |
| WebView | 即窗口本体 | 另可用 `WebviewWindowOptions` 创建独立窗口 |

**图片显示**：没有框架级图片组件。打包进二进制的前端资源（包括图片）由 asset server 从内存提供；文档提醒 "Large Assets — embedding bloats the binary. Serve big media from a separate origin or stream it through a custom `http.Handler`"（`contributing/asset-server.md`）。看图器需要前端自己做。

**视频与音频**：没有框架级播放器，播放能力就是 WebView 的 HTML5 媒体能力。官方的态度是给示例而不是给组件：`v3/examples/video` 的 README 只有一句 "This example shows support for HTML5 video"，平台状态表里只有 Windows 标了 Working。相关的配置项只有少量 WebView 偏好，例如 macOS 的 `EnableAutoplayWithoutUserAction`（映射到 `WKWebViewConfiguration.mediaTypesRequiringUserActionForPlayback`）与 `AllowsAirPlayForMediaPlayback`（`features/windows/options.md`）。Linux 的 WebKitGTK 依赖系统安装的 GStreamer 插件，v2 文档的 Linux 指南有一节 "GStreamer error when using Audio or Video elements"（`website/docs/guides/linux.mdx`）；v3 的英文文档与变更日志里检索不到 GStreamer，这一点相对 Tauri 2.13.0（Linux 的 deb、rpm、pacman 包随包分发 GStreamer 插件）是缺口。DRM、媒体键、画中画同样未见于文档，不计为已核实能力。

## 开发体验与工具链

前置要求（`getting-started/installation.md`、`v3.0.0` 发布说明）：Go 1.26 或更高，官方推荐 1.26.10 或 1.27.3 及以后（含一处 `crypto/x509` 的安全修复）；用官方前端模板时需要 Node.js；平台依赖方面 Linux 要 `gcc` 构建工具加 `gtk4` 与 `webkitgtk-6.0`（或旧的 GTK3 与 WebKitGTK 4.1），Windows 要 WebView2 运行时，macOS 要 Xcode 命令行工具（`xcode-select --install`）。`wails3 setup` 是引导式向导，检查系统并安装缺的东西；`wails3 doctor` 随时可打印环境诊断。

CLI（`reference/cli.md`）：

| 命令 | 作用 |
|---|---|
| `wails3 init [-n] [-t]` | 从模板建项目，默认模板 `vanilla`，`-l` 列出全部模板，`--git` 可指定模板仓库 |
| `wails3 dev` | 开发模式：起前端开发服务器（Vite，默认端口 9245）、前端热更新、Go 改动重建；应用退出时收掉它启动的后台进程 |
| `wails3 build [--tags] [--obfuscated]` | Taskfile `build` 任务的薄封装：`--tags` 变成 `EXTRA_TAGS` 变量，`--obfuscated` 经 garble 构建 |
| `wails3 package` / `wails3 task <name>` | 执行平台的 `package` 任务 / 任意 Taskfile 任务，不带名字时 `--list` 列出全部 |
| `wails3 generate bindings [-ts] [-names]` | 静态分析生成前端绑定，`-ts` 出 TypeScript，`-names` 用方法名代替数值 ID |
| `wails3 generate icons` / `build-assets` / `constants` | 由源图生成各平台图标 / 由 `build/config.yml` 生成 `build/` 目录下的平台产物 / 生成 JS 事件名常量 |
| `wails3 signing` / `entitlements` / `sign` | 签名向导、macOS entitlements 向导、执行平台的 `*:sign` 任务 |
| `wails3 doctor` / `doctor-ng` | 环境诊断报告 / 较新的 TUI 版本 |
| `wails3 tool …` | `package`（出 deb、rpm、archlinux 包）、`lipo`（合出 universal 二进制）、`capabilities`（探测 GTK3/GTK4 与 WebKit）等 |
| `wails3 mcp` | 启动项目级 MCP 服务（代理启动时走 stdio，终端里走回环的 Streamable HTTP） |

开发循环里前端是 Vite 的热更新，Go 改动触发重建；v2 时代就有的"在浏览器里开发"能力延续到 v3 的 server 模式（见测试一节）。

构建系统是 v3 与 v2 体验差异最大的地方。v2 是一条命令带一堆开关：`wails build -nsis -platform windows/arm64 -upx -obfuscated -webview2 download`，`-webview2` 有 download、embed、browser、error 四种策略（`website/docs/reference/cli.mdx`）。v3 改成项目内的 Taskfile：根 `Taskfile.yml` 引入 `build/` 下按平台拆分的任务文件，任务命名空间是 `darwin:`、`windows:`、`linux:`，交叉编译、输出路径、图标、打包都通过任务与 `build/config.yml` 控制；文档明说 `wails3 build` 上 "There are no `-platform`, `-o`, `-skipbindings`, `-clean`, `-debug`, `-devbuild`, `-icon`, `-ldflags`, or `-package` flags"（`concepts/build-system.md`）。文档对构建耗时给出的量级是首次 10 到 45 秒、增量 5 到 15 秒，属于官方宣称，无测试条件说明。

交叉编译的矩阵（`guides/build/cross-platform.md`）：

| 主机 → 目标 | Windows | macOS | Linux |
|---|---|---|---|
| Windows | 原生 | Docker | Docker |
| macOS | 原生 Go | 原生 | Docker |
| Linux | 原生 Go | Docker | 原生 |

"原生 Go"指用 Go 自带的交叉编译、`CGO_ENABLED=0`，任意主机都能出 Windows 包；显式设 `CGO_ENABLED=1` 时非 Windows 主机自动切到 Docker。macOS 与 Linux 目标因为 WebView 集成需要 CGO，非原生主机要用 `wails3 task setup:docker` 准备的镜像（下载约 800MB，内含 Zig 交叉编译器与 macOS SDK），连 Linux x86_64 出 Linux ARM64 也要走它。交叉编译出的 macOS 二进制没有签名，分发前要在 macOS 或 CI 上补签；文档自己的建议是正式发布用各平台的原生 CI 运行器，完全避开交叉编译。

三个实验特性的开关都是环境变量或构建标签：`WAILS_PUREGO=1`（或 `-tags purego`）启用 CGO-free 后端，之后 "Build a macOS or Linux binary from any OS with plain `go build`"，不再需要 Docker；`WAILS_EXP_USE_WAKE=1` 启用 Wake，用一份 `wails.yaml` 描述应用、前端、目标平台、包与签名，从 Taskfile 迁移是单向的；`WAILS_MCP=1` 让 CLI 自动加上 `mcp` 标签。实验文档反复提醒两件事：CLI 与框架要使用同一个提交（试用开发版时装 `@master`），以及 "Test it on the target operating system and architecture"。

## 测试体系

应用开发者这边有三层，边界很清楚。

第一层是普通 Go 单元测试。Service 是普通结构体，直接 `go test` 即可；前端的组件测试用 Vitest 一类工具，把生成的绑定函数 mock 掉（`guides/testing.md` 里是 `vi.mock('./bindings/…/userservice', …)`）。

第二层是端到端，但方式特别：用 Playwright 打的是 **server 构建**而不是原生窗口（`guides/e2e-testing.md`）。应用以 `go run -tags server,production .` 编译成 HTTP 服务（默认 `127.0.0.1:8080`），Playwright 的 `webServer` 配置负责启动它并等待端口，然后在默认的 Chromium 里测界面与真实的 Go 服务调用。文档开宗明义写了它测不到什么："It does not automate native WebView windows, operating-system menus, tray icons or native file dialogs. Test those separately on each supported desktop platform."也就是说浏览器里过的用例证明的是前端与 Go 的契约，原生壳的行为要另行在三个平台上验证。

第三层是给 AI 代理用的：内置 MCP 服务让 "Claude Code, IDE assistants, or any MCP client" 可以 "inspect, test, and drive a **running** Wails application"（`guides/mcp-service.md`）。能力包括列出与控制窗口、查询 DOM、在窗口里执行 JavaScript、用带动画光标的鼠标与键盘操作（"so you can watch the agent work"）、调用绑定的 Go 方法、等待事件；`screenshot_dom` 取的是 DOM 结构快照而非像素。MCP 服务只在带 `mcp` 构建标签时编入，默认监听 `127.0.0.1:9099`，绑定到非回环地址必须设 `WAILS_MCP_TOKEN`，文档明说 "Production builds should **not** include the `mcp` tag"。这是目前少见的能力：把"让代理看着界面点一遍"做进了框架，虽然还是实验。

框架仓库自身的测试（`contributing/testing-ci.md`）：单元测试与代码同目录，`pkg/` 包 "Use the **black-box style** … where it improves API hygiene"；对新增与改动的逻辑 "expected to have 100% Go statement coverage"，并要求量所改的包而不是看仓库整体百分比；另有绑定生成器的往返测试、CLI 测试、模板构建测试，以及 `go test -race ./...` 的竞态检测。CI 的 `build-and-test-v3.yml` 跑 Go 1.26 与 1.27 矩阵，Linux 默认 GTK4 与 WebKitGTK 6.0、旧变体设 `BUILD_TAGS=gtk3`，并注明 "Native launch and interaction must be checked separately"——框架自己也不在 CI 里自动验证原生界面的交互。

## 打包、分发与更新

打包由 Taskfile 的平台任务完成（`reference/cli.md`、`concepts/build-system.md`）：`wails3 package` 执行当前平台的 `package` 任务，产物落在项目的 `bin/` 下；`wails3 task` 可以点名调用别的任务，例如 `darwin:build:universal`、`darwin:package:universal`。v3.0.0 发布说明列出的产物是 Windows 的 NSIS 安装器与 MSIX 包、macOS 的 DMG 与 app bundle、Linux 的 AppImage、deb、rpm 与 Arch 包，并称签名覆盖全部平台。macOS 的 universal 二进制由 `darwin:build:universal` 任务构建两种架构后用 `wails3 tool lipo` 合并。访问私有 macOS API 要加 `private_mac_apis` 构建标签；`wails3 signing` 与 `wails3 entitlements` 是两个交互式向导，`wails3 tool sign` 支持 `--notarize` 与 `--keychain-profile` 等参数。

应用内更新是 v3 的新组件（`guides/updater.md`）。`app.Updater` 是一个状态机，状态从 `unconfigured`、`idle`、`checking` 一直到 `verifying`、`ready` 与 `error`，每次迁移都发出事件；更新源是可插拔的 `Provider`，内置 GitHub Releases、keygen.sh、Sparkle AppCast 与开放的 Wails Update Manifest 协议，也可以自己实现；下载后做签名或摘要校验（支持 ed25519、ed25519ph、ecdsa-p256），解包到暂存目录，重启时原子替换、失败回滚，并自带一套可换肤的默认界面。有两条边界要记住：更新暂存在已安装二进制旁边的 `wails-update-*` 目录，所以安装目录必须可写；在 AppImage 里更新器替换并重启的是 `$APPIMAGE` 指向的那个文件，而不是只读的挂载点。v3.0.0 相对 beta.34 的变更里有一条与更新安全直接相关："validate an update before replacing the installed application, so a damaged update rolls back instead of breaking a working app"。

v2 的打包仍在 `wails build` 一条命令里：`-nsis` 出 Windows 安装器，`-platform` 指定目标（`darwin/universal`、`windows/arm64` 等），`-upx` 压缩（文档提醒 UPX 在 Apple Silicon 上有问题，Windows 上部分杀毒软件会误报），`-obfuscated` 经 garble 混淆。

## 性能

Wails 没有发布过端到端的性能数据。仓库里能找到的只有微基准（`v3/pkg/application/*_bench_test.go`，覆盖事件、窗口、绑定、系统托盘、JSON 等）与一个 GTK4 基准目录，结果没有成文；这一点与 Tauri 的持续基准仓库形成对照。

**官方宣称**（均无测试条件说明）：

| 指标 | Wails（官方宣称） | 对照（官方宣称或注明口径） | 出处 |
|---|---|---|---|
| 二进制体积 | 约 15 MB（开发版约 50 MB，含调试符号） | Electron 约 150 MB | `concepts/architecture.md`、`quick-start/why-wails.md` |
| 基线内存 | 约 10 MB | Electron 100 MB 以上 | 同上 |
| 启动时间 | 小于 0.5 秒 | Electron 2 到 3 秒 | 同上 |
| 单次绑定调用开销 | 小于 1 毫秒，每段各小于 0.1 毫秒 | HTTP/REST 5 到 50 毫秒；IPC 1 到 10 毫秒 | `concepts/bridge.md` |
| 构建耗时 | 首次 10 到 45 秒，增量 5 到 15 秒 | | `concepts/build-system.md` |

对这组数字需要打三个折扣。第一，内存口径。架构文档的内存模型把内存分成三块：Go 堆 "Typically 5-10MB for simple apps"，WebView 内存 "Typically 10-20MB"，桥的缓冲小于 1 MB。也就是说"基线内存约 10 MB"数的只是 Go 进程自己；而 WebView 引擎的进程（Windows 上是 WebView2 的若干子进程，Linux 上是 WebKitGTK 的网络与辅助进程）不可能只有 10 到 20 MB。可以参照 Tauri 团队在其官方基准里对同类架构的测量：一个仅打开空窗口的 Tauri 应用在 Linux 上峰值内存是 391 MiB，即便剥掉 Tauri 框架层、只剩 Wry 的裸 WebView 壳也有 260 MiB（见 10-tauri.md）。Wails 与 Tauri 用的是同样的系统 WebView，没有理由相差一个数量级（我的判断）。第二，"小于 1 毫秒"与"No HTTP"的说法出自同一页，而默认传输就是 HTTP 请求；进程内回环上一个轻量请求确实可能在 1 毫秒内完成，但文档没有给出测量，v2 的消息桥与 v3 的 HTTP 传输之间也没有对比数据。同一页还称 "Large data (>1MB) uses shared memory where possible"，默认的 HTTP 传输是否真的实现了零拷贝，文档与本文读到的运行时代码都没有交代。第三，与 Electron 的三组对比没有注明平台、机器与版本，不宜直接引用。

可以确认的性能相关事实是设计层面的：绑定调用跑在独立 goroutine 里，不阻塞界面；大请求体会分块发送并在 Go 侧重组；v3.1.0 的 `Changed` 一节二十余条几乎全部署名 taliesin-ai，内容是清一色的分配优化（MIME 嗅探缓冲延迟分配、已知扩展名跳过嗅探、UUID 字符串转换减为一次分配、复用已编译的路由正则、打包暂存时流式复制可执行文件等），说明团队在持续压运行时与工具链的开销，但这些改动的实际收益同样没有数字。

## 生态与社区

规模数据（2026-12-05）：GitHub 37,273 star、1,957 fork；Go 模块代理上 `github.com/wailsapp/wails/v3` 有 170 个版本、`/v2` 有 155 个版本（Go 不公布下载量，本文无法给出）；npm 的 `@wailsio/runtime` 近 30 天下载 238,142（2026-11-04 至 12-03）。维护活跃度：默认分支近 52 周 1,933 次提交，近 4 周 55 次；开放的 issue 196 个、开放的 PR 243 个。分支列表的前 100 个里有 30 个以 `agent/` 开头（`agent/engineer-linux/*`、`agent/engineer-windows/*`、`agent/multica-maintainer/*` 等），提交榜第二名 taliesin-ai 有 336 次提交、v3.1.0 的改动几乎全部出自其手——平台工程与文档维护有明显的代理分工痕迹（我的推断）。

官方周边：awesome-wails（911 star，应用清单）、go-webview2（52 star，WebView2 的 Go 绑定）、examples、docsv1、xgo 等仓库；v3 的模板覆盖 vanilla、React、Vue、Svelte，各有 JavaScript 与 TypeScript 两版，v2 时代另有 Preact 与 Lit 模板，发布说明也允许用自己的模板。文档站的规模不小：英文 211 页，另有九种语言各 211 页的译本（`docs/mpress/content/` 下的 de、fr、id、ja、ko、pt、ru、zh-cn、zh-tw 目录），README 有十二种语言版本。社区渠道是 Discord 与 GitHub Discussions，后者设有 Ideas 与 Experiments 等七个分类，路线图以 discussion #1484 的形式维护；WEP 目录下目前只有一份提案（0001-titlebar-buttons，状态 Implemented）。

贡献者结构是理解这个项目的关键：它有一个清晰的作者，也有一群稳定的核心协作者。发布说明点名致谢了 Stffabi、Travis McLane、Atterpac、Lyimmi 与 fbbdev。但架构级决策与发布权高度集中，这一点在选型时应当计入。

## 版本演进与 API 稳定性

大版本脉络（GitHub releases 与 Go 模块代理）：

| 版本 | 日期 | 要点 |
|---|---|---|
| v0.11.2 | 2019-04-25 | 最早的 GitHub release |
| v1 线 | 2020-05 → 2021-12 | 60 个 release，止于 v1.16.9 |
| v2.0.0 | 2022-09-22 | v2 稳定版：方法绑定、Go 与 JavaScript 两侧的运行时库、Vite 开发模式；此前经历 73 个 alpha、45 个 beta 与 2 个 rc |
| v3.0.0-alpha.0 | 2023-01-19 | v3 预发布开始 |
| v2.5.0 | 2023-05-13 | `wails dev` 改用 `wails://` scheme；支持 WebKit2GTK 2.40 以上 |
| v2.9.0 | 2024-06-16 | 可按 `-tags webkit2_41` 编 WebKitGTK 4.1；拖放改进 |
| v2.11.0 | 2025-11-08 | 绑定加入 origin 校验；`ContentProtection`；支持绑定泛型 |
| v2.13.0 | 2026-07-06 | 修复 origin 校验被绕过（CVE-2026-34157） |
| v3.0.0-beta.0 | 2026-08-02 | 两个多月里发了 35 个 beta |
| v2.17.0 | 2026-10-18 | dev server 加固；同日公开 9 条安全通告 |
| v3.0.0 | 2026-10-26 | v3 正式版 |
| v3.1.0 | 2026-11-01 | 首个按新发版策略产出的版本：CGO-free 后端与 YAML 构建（均为实验） |

v2 的稳定性是好的：四年里 29 个正式版，公开 API 的主体（`wails.Run`、`Bind`、runtime 包）从 2022 年沿用至今，2026 年的小版本仍在修 macOS 26 上的 WebView 崩溃这类兼容问题，v3.0.0 的发布说明也承诺 "Wails v2 isn't going away. It continues to receive critical updates"。代价是能力债：多窗口、托盘、服务化在 v2 里要么是后加的，要么得变通，这正是 v3 重做的理由。

v2 到 v3 是真正的移植而不是升级。发布说明的原话是 "a real port rather than a version bump"，列出四处要改的地方：应用与窗口的生命周期、用 Service 取代绑定到 context 的方法、用直接的应用与窗口 API 取代 v2 的 runtime 包、重新生成的前端绑定。两个 CLI 是不同的二进制、不同的模块路径，可以并存。迁移指南（`migration/v2-to-v3.md`）逐项给了前后对照。

v3 的发版策略是本次调研里最特别的一份文档（`contributing/release-policy.md`）："Wails v3 releases on a clock, not on features"。每晚 15:00 UTC 出 nightly（没有用户可见的变更就跳过），每第二个周日 20:00（悉尼时间）出一个 minor，hotfix 手动，major 只为破坏性变更保留；CLI、Go 模块与 npm 包三者永远同一个版本号。文档专门提醒："A minor bump is not a feature milestone"，要看发布说明而不是版本号来了解变化。双周版不是从 master 的最新提交切出来的，而是回溯到最近一个三项必需检查全部通过的提交，"If none is green, nothing is released"；它还要过一道发布闸门，存在以下任一情况就拒绝打 tag：带 `P0` 或 `release-blocker` 标签的开放 issue 与 PR、上个双周版之后新开的 `regression`、仅就随包代码而言的高危 Dependabot 与代码扫描告警、仍处于 triage 状态的安全通告；闸口 "fails **closed**"，读不到告警接口就停止发布。实际节奏与文档有出入：v3.0.0 的发布说明写的是 "**Weekly releases** bump the minor version"，v3.1.0 的标题是 "Wails v3 Weekly Release"，而策略文档写的是每两周；策略说 minor 不是功能里程碑，但文档早已预告 v3.1 拿掉 `-tags gtk3` 构建路径；nightly 也不是每天都有，从 10-27 到 12-04 只出了 7 个。升级时要读发布说明，不能看版本号。

安全记录是评估 Wails 时最需要正视的部分。仓库在 2026-10-18 一次性公开了 9 条安全通告，11-01 又公开 1 条，共 10 条（5 高危、3 中危、2 低危；`gh api repos/wailsapp/wails/security-advisories`）：

| 编号 | 等级 | 问题 |
|---|---|---|
| GHSA-r5j2-ghh9-2jqw | 高 | Linux 上 WebKitGTK 的脚本消息桥用顶层 WebView 的 URI 而非发起调用的子帧 origin，内嵌 iframe 可绕过 OriginValidator |
| GHSA-47hv-j4px-h3c9（CVE-2026-34157） | 高 | `wildcardPatternToRegex` 把通配符转成正则时未锚定，`BindingsAllowedOrigins` 可被后缀匹配绕过（影响 v2 的 2.0.0 至 2.13.0 之前，CVSSv4.0 7.6） |
| GHSA-c8qg-xhgr-798r | 高 | Windows 通知在 WinRT 失败而回落到 go-toast 的 PowerShell 路径时，通知文本里的 `$(…)` 会被执行 |
| GHSA-r7hq-45w4-mfcx | 高 | v3 server 模式的 HTTP IPC 端点 `/wails/runtime` 可被带查询参数的未鉴权 GET 触发（CSRF） |
| GHSA-qg59-r6hv-pvm6 | 高 | dev server 的 WebSocket IPC 接受任意来源的连接 |
| GHSA-vfcr-9mmf-hc6m | 中 | macOS 上子帧可以进入 Wails 的框架控制通道 |
| GHSA-vwx8-cwg4-xx23 | 中 | `wails3 init -t` 把模板名未加校验地传给 `git clone`（参数注入） |
| GHSA-cv6g-2vcq-wcvx | 中 | v3 server 模式的 WebSocket 广播器接受任意来源的连接 |
| GHSA-3vcq-4frm-47ph | 低 | 恶意模板的 `frontend:build` 命令在 `wails build` 与 `wails dev` 时无感执行 |
| GHSA-cjw4-96p8-36wh | 低 | `wailsapp/mimetype` 分支的漏洞（v2.17.0 已换回上游库） |

这批通告的分布很说明问题：十条里没有一条是运行时 Go 代码的内存或并发错误。三条落在 WebView 边界（哪些网页内容可以调 IPC、子帧能不能冒充顶层），三条在 dev server 与 server 模式的来源校验，两条在命令行工具与模板（供应链），一条在通知的实现细节，一条在依赖分支。这正是 Wails 长期没有成文权限模型的代价：v2 直到 2025-11 的 2.11.0 才加入绑定的 origin 校验，而这次校验不到一年就被发现可绕过，修复版 2.13.0 于 2026-07-06 发布。v3.0.0 修复了除一条之外的全部通告（"GHSA-2p5f-2gx8-mh8m is only partly fixed"），并坦率列出了仍然开放的限制：Linux 上跨源子帧已被拦截，但同源的子帧（`srcdoc` 或 `about:blank` 的 iframe）仍可经父页到达原生消息处理器；Android 的 `window.wails` 桥对 WebView 里的所有帧暴露（"A fix is planned for 3.0.1"）；所有平台上 "Treat any iframe you embed as having access to your bound Go methods"。v2.17.0 则加固了 `wails dev` 的服务器，发布说明把此前的风险写得很直白："It previously accepted any origin and forwarded straight to the bound-method dispatcher, so a malicious page in the developer's browser could connect to `ws://localhost:34115/wails/ipc` and invoke the entire bound Go API"；修复方式是 Host 白名单、IPC 升级要求同源 `Origin` 头、外加每次启动生成的 capability cookie。

漏洞响应流程有成文政策（`SECURITY.md`）：支持 2.x.x 与 3.0.x，alpha 与 beta 不在支持范围；受理范围包括源码、官方 CLI、`@wailsio/runtime`、文档站点与发布基础设施；目标 48 小时内确认、7 个日历日内给出初判，并声明这些是 "best-effort targets, not guaranteed service-level commitments"；未提及赏金。

## 与相关框架的对比

与报告内其它路线的对照（Wails、Tauri 为 2026-12-05 数据；mygo、iced、egui 见各自明细，2026-11-25；Electron 仅引用 Tauri 官方基准仓库里 2023 年的历史数据）：

| 维度 | Wails v3 | Wails v2 | Tauri | mygo（网页窗口路线） | Electron | GPU 自绘（iced / egui） |
|---|---|---|---|---|---|---|
| 语言 | Go 核心 + 任意前端 | Go 核心 + 任意前端 | Rust 核心 + 任意前端 | Go + 任意前端 | Node.js + 任意前端 | Rust 全栈 |
| 渲染 | 系统 WebView | 系统 WebView | 系统 WebView（v3 另可选 CEF） | 系统 WebView（另有自绘原生 UI） | 捆绑 Chromium | 框架自己在 GPU 上画 |
| IPC 传输 | HTTP fetch 到进程内 `/wails/runtime`（可换传输） | WebView 消息桥 `postMessage` | WebView 消息回调 + 自定义协议 POST | `postMessage(JSON)` 上行、`Eval` 批量下行 | 进程间 IPC | 不需要跨语言 IPC |
| 权限模型 | 默认全部绑定方法对窗口内容开放；origin 校验 + 子帧防护；每窗网页能力权限表 | 同左（无权限表） | Permissions / Capabilities / Scopes 三层 + CSP | IPC 路由层的信任检查 | 无框架级默认权限模型 | 不适用 |
| Linux 栈 | GTK4 + WebKitGTK 6.0（GTK3 路径仍在） | GTK3 + WebKitGTK 4.0/4.1 | WebKitGTK 4.1（基线 Ubuntu 22.04 / Debian 12） | GTK3 + WebKitGTK（purego） | 自带 | 自带或系统窗口 |
| 移动端 | 实验性 | 无 | 正式支持 | v0.10.0 起提供 | 不支持 | 多数不支持 |
| 包体 | 官方称约 15 MB（无方法论） | 同左 | 2.8–3.0 MiB（官方 CI 基准） | 约 7–9.8 MB（作者与 NSGo 两组口径） | 158.78 MiB（2023 年数据） | 3.5–8.3 MB（mygo 基准） |
| 内存 | 未发布 | 未发布 | 391 MiB（Linux，官方 CI） | 网页窗口 hello-world 约 62 MB（macOS，含 WKWebView 进程，作者自述） | 454 MiB（2023 年数据） | 32.2–55.7 MB（mygo 作者基准） |
| Star / 最新版 | 37,273 / v3.1.0 | v2.17.1 | 113,555 / v2.13.0 | 6,814 / v0.10.0 | 未采集 | iced 32,121、egui 32,474 |

文字分析。**与 Tauri**：同一个模型的两种实现，差别在取舍。Tauri 用 Rust、有 Permissions、Capabilities、Scopes 三层成文权限体系、移动端是正式平台、有持续更新的公开基准；Wails 用 Go、能力全部收在核心包而没有插件层、构建系统更透明、Linux 默认栈更新、多了 server 模式与 MCP 服务，但安全模型是事后补的，性能数据没有发布。选择的第一变量是团队语言；第二变量是要不要移动端或可审计的权限边界，这两项今天都是 Tauri 占优。**与 mygo**：mygo 的网页窗口与 Wails v2 的传输同构（都是 WebView 消息桥），但 mygo 还有纯 Go 自绘的原生 UI 这第二条腿，且桌面端零 cgo；Wails 的长处是成熟度（七年、三条版本线）、成文的发版流程与更完整的应用外壳能力。**与 Electron**：优势集中在磁盘与分发体积；内存与启动的对比只有各自的官方宣称，没有同口径数据。**与 GPU 自绘框架**：模型之别。自绘框架观感一致、空闲内存低一个量级，但组件生态要自己长，也没有"复用既有 Web 前端"这条路；Wails 的价值恰恰是让 Go 团队把既有的前端与后端直接拼成一个桌面程序。

## 风险、局限与适用建议

风险清单（按严重度）：

1. **安全边界是事后补的，而且仍有开放项。** 十条通告里与运行时相关的几条都落在 WebView 边界与开发工具的来源校验上；v3.0.0 明文列出 Linux 同源子帧、Android 桥全帧暴露、子帧绑定调用不受防护三项已知限制。任何在 Wails 窗口里嵌入不可信网页内容（包括第三方 iframe）的应用都应当先读这段已知限制。
2. **v3 转正只有六周。** API 是一次彻底重做，alpha 阶段三年半里的使用经验大多已失效；发版按日历走，minor 版本带行为变化是常态；三个吸引人的特性（CGO-free 后端、Wake、MCP）都是实验，文档的原话是 "may change shape, get renamed, or be removed entirely between releases"。
3. **移动端不在稳定承诺内。** 发布说明的原话是 "it isn't yet covered by the stability promise"。要发 iOS 或 Android 的产品，今天应选 Tauri 或原生方案。
4. **性能宣称缺少依据。** 内存、启动、调用开销都没有测试条件，也没有公开基准；"No HTTP"的描述与默认传输实现不符。按量级估计，Wails 应用的内存与 Tauri 的同类应用相当，而不是文档里的 10 MB（我的判断）。
5. **总线因子低。** 主导者占前 100 名贡献者提交的 62%，发布权仅限项目 Lead；架构级决策与安全响应都集中在一个人身上。
6. **Linux 基线在过渡期。** 默认栈换成 GTK4 与 WebKitGTK 6.0，但不少在支持期内的发行版没有它；旧路径的存续时间文档与代码的说法对不上（见"渲染与绘制模型"）。面向 Linux 分发要先确认目标发行版的包。
7. **框架级文档的空缺与不一致。** 输入法、无障碍、Linux 媒体没有专门文档；WML 指南是占位页；移动端前提写 Go 1.25+，与 1.26 的要求不一致；v2 文档安装页写 Go 1.21+，而标签 `v2.17.1` 处的 `v2/go.mod` 已是 `go 1.26.0`；发版节奏在发布说明与策略文档里一说每周、一说每两周；构建系统文档仍把 Linux 依赖写成 GTK3。

适合：Go 技术栈、要覆盖 Windows、macOS、Linux 三平台的桌面工具、内部系统、数据库与管理类客户端；已有 Web 前端、希望后端用 Go 而不是 Node.js 或 Rust 的团队；想让 AI 代理参与界面测试的早期项目（MCP 实验）。不适合：需要正式移动端支持的产品；要在窗口里加载不可信网页内容、或需要按窗口精细授权系统能力的应用（选 Tauri）；需要可引用的性能与基准数据的严格选型；不愿意跟进快速变化的团队（v3 的日历发版意味着每隔一两周就可能有行为变化）。选型建议：新项目直接上 v3，把 `wails3` 与 `@wailsio/runtime` 锁在同一个确切版本（发布策略文档的原话是 "Always pin in production"）；先在目标发行版上用 `wails3 doctor` 确认 GTK4 与 WebKitGTK 6.0，再评估是否需要 `-tags gtk3`；已有的 v2 项目不必急于迁移，但要升到 2.13.0 以后以获得 origin 校验绕过的修复，并且不要在 `wails dev` 运行时打开不信任的网页。

## 参考资料与核实说明

数据采集时间：2026-12-05。本地材料（均只读使用，位于 `/tmp/gui-research-2026-12-05/`，为临时目录；未构建、未运行任何 Wails 程序）：

- 主仓浅克隆（master 分支，HEAD c2562cb，543 MB）：`README.md`、`SECURITY.md`、`v3/go.mod`、`v3/pkg/application/{application.go,application_options.go,services.go,autostart.go,messageprocessor_call.go,bindings.go}`、`v3/internal/runtime/desktop/@wailsio/runtime/src/{runtime.ts,calls.ts,window.ts,event_types.ts}`、`v3/examples/`（目录与 video 示例的 README）、`v3/wep/README.md` 与 `v3/wep/proposals/`、`v2/go.mod`、`v2/internal/frontend/runtime/desktop/ipc.js`；另取标签 `v2.17.1` 的 `v2/go.mod`。
- v3 文档源（`docs/mpress/content/`）：`concepts/`（architecture、bridge、manager-api、build-system）、`contributing/`（runtime-internals、binding-system、asset-server、release-policy、testing-ci）、`experimental/`（index、yaml-builds）、`features/`（windows 下的 permissions、frameless、options、events）、`guides/`（security、performance、testing、e2e-testing、mcp-service、updater、server-build、build 下的 cross-platform 与 linux、mobile 的 index、streams）、`reference/cli.md`、`reference/frontend-runtime.md`、`getting-started/installation.md`、`quick-start/why-wails.md`、`guides/advanced/wml.md`、`changelog.md`。
- v2 文档源（`website/docs/`）：`introduction.mdx`、`howdoesitwork.mdx`、`gettingstarted/installation.mdx`、`reference/cli.mdx`、`guides/linux-distro-support.mdx`、`guides/linux.mdx`。
- GitHub API JSON：`wails/{meta,languages,branches,commits,releases-all,contributors}.json`；`gh api stats/participation`、`search/issues`、`repos/wailsapp/wails/security-advisories`、全局通告库的单条详情、`users/leaanthony`、组织仓库列表、Discussions 分类。
- 模块与包注册表：proxy.golang.org 的 `@latest` 与 `@v/list`；npm downloads API 的 `@wailsio/runtime`。

未能核实 / 存疑事项：

- Wails 没有发布端到端性能数据，本文也未自行构建或运行任何示例，所有性能数字均为官方宣称。
- "基线内存约 10 MB"的统计口径文档没有正面说明，本文依据架构文档的内存模型一节按"仅 Go 堆"理解，并对照 Tauri 的测量做了推断。
- 桌面端页面所用的自定义协议名称（v2 在 macOS 与 Linux 上为 `wails://`）未在本次阅读的 v3 文档中确认；移动端文档写明 iOS 用 `wails://`，Linux 上由变更日志的修复条目确认经 `WebKitURISchemeRequest` 应答。
- Liquid Glass 的具体 API 未读（只依据发布说明与示例目录）。
- 输入法与无障碍在三个引擎上的实际表现未做运行时验证；Linux 媒体播放在 WebKitGTK 6.0 下的情况文档无记载。
- `-tags gtk3` 的存续时间：文档写 v3.1 移除，v3.1.0 已发布而代码仍在，未见说明。
- v3.0.0 发布说明提到的 GHSA-2p5f-2gx8-mh8m 在 GitHub 全局通告库按 ID 查询为 404，疑为后来公开的 GHSA-r5j2-ghh9-2jqw 的早期编号，未核对。
- 双周发版的锚点日（文档写 2026-12-06，并标注 "day unconfirmed"）在采集日尚未到来，节奏是否如期无法验证。
- 对比表里 mygo、iced、egui 的数据引自各篇明细（2026-11-25），本文未重新采集；Electron 仅有 Tauri 基准仓库的历史数据。
