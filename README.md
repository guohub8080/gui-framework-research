# Rust / Go GUI 框架调研报告（2026-11-25 重做版；2026-12-05 增补 Tauri、Wails、Dioxus、Fyne、Slint）

> 调研对象 14 个：**mygo、Asuka（明日香）、egui、GPUI、gpuikit、GPUI Kit、NSH（Native Shell）、NSGo、iced**，以及 2026-12-05 增补的 **Tauri、Wails、Dioxus、Fyne、Slint**
> 数据采集时间：前 9 个为 2026-11-25，后 5 个为 2026-12-05；mygo 的版本与 star 等头条数字于 2026-12-05 刷新到 v0.11.1。每篇明细按纯汉字计都不少于 1 万字，见文末索引。

## 0. 这份报告是怎么做出来的

这一版把上一版推倒重做。所有事实都来自一手材料，不再依赖搜索引擎摘要：

- 用 `gh api` 拉取每个仓库的元数据、发布记录正文、贡献者与提交数据；
- 把 9 个仓库里的 8 个完整浅克隆到本地，逐篇阅读 README、设计文档、CHANGELOG 和源码；GPUI 因源码在体量巨大的 Zed 主仓库里，改为取其文件树与关键文件；
- 从 crates.io 与 npm 取每个库的版本历史与下载量；
- 2026-12-05 增补路线 C（系统 WebView）的两个代表 Tauri 与 Wails：同样走 `gh api` 加浅克隆，逐篇读官方文档、CHANGELOG 与源码；另读了 Tauri 团队持续基准仓库的原始 JSON、两份安全审计报告，以及两个仓库的安全通告；Wails 的版本与下载量取自 Go 模块代理与 npm。
- 同日再增补 Rust / Go 社区里另外三个体量最大的项目 Dioxus（Rust，WebView 路线）、Fyne（Go，自绘）、Slint（Rust，自绘）：主仓与文档仓浅克隆，逐篇读 README、架构笔记、文档源文件、发布说明与源码；版本与下载量取自 crates.io、Go 模块代理与 GitHub API。五篇增补明细里的英文引语，写完后用脚本逐条与克隆下来的源文件比对，发现并改正了十几处凭印象抄错一个词、或归因错了出处的引语。
- 同日把 mygo 从 v0.10.0 刷新到 v0.11.1：重新拉取仓库数据与 npm 下载量，浅克隆 v0.11.1 标签核对受影响的文档，读了 v0.11.0 与 v0.11.1 的发布说明，改正了一处已过时的说法（macOS 签名不再只能在 Mac 上做）。
- 同日把 NSH、NSGo、iced 三篇补写到位：初稿按纯汉字计只有 8,100–8,400，补写时按各仓库 2026-11-25 当天最后一个提交的归档回源（经代理按提交哈希克隆太慢，改用仓库归档），补了布局样式、后端边界、依赖与更新机制、测试与控件契约等内容，英文引语同样用脚本逐条核对；检查脚本顺带补了一处盲区——正文里的短引号词或中文直引号会让同一行后面的引号配对错位，真正的引语反而漏检。补写中改正了三篇初稿的几处旧错：NSH 的 GPUI 后端视频限制与两句引语、NSGo 一处与 NSH 方向相反的右到左规则（记为存疑）、iced 的"没有官方快照测试"与一句转述充作的引语。

行文上严格区分三类内容：**项目自己的说法**（标注"官方宣称"）、**实测数据**（注明是谁测的、什么机器、哪个版本）、**我的分析**（标注"我的判断"）。各框架的 star 数、下载量只是量级参考，不宜当成质量指标。

## 1. 一览表

| 项目 | 作者/组织 | 语言 | 谁来画界面 | 平台 | 许可证 | 创建 | 最新版本 | Stars |
|---|---|---|---|---|---|---|---|---|
| **Tauri** | Tauri Programme（The Commons Conservancy 名下） | Rust | 系统 WebView（WebView2 / WKWebView / WebKitGTK） | Windows、macOS、Linux、iOS、Android | MIT / Apache-2.0 | 2019-07 | v2.13.0（2026-11-28） | 113,555 |
| **Dioxus** | DioxusLabs（jkelleyrtp 主导） | Rust | 系统 WebView（桌面与移动）、浏览器 DOM（Web）；原生渲染器为实验性 | Windows、macOS、Linux、Android、iOS、Web、服务端 | MIT / Apache-2.0 | 2021-01 | 0.7.10（2026-07-30）；CLI 单独发了 0.7.11（2026-11-27） | 40,024 |
| **Wails** | leaanthony（个人主导） | Go | 系统 WebView（WebView2 / WKWebView / WebKitGTK） | Windows、macOS、Linux（iOS/Android 实验性） | MIT | 2018-12 | v3.1.0（2026-11-01） | 37,273 |
| **egui** | emilk（Rerun 赞助） | Rust | GPU 自绘，immediate mode | Web、Linux、macOS、Windows、Android | MIT / Apache-2.0 | 2019-01 | 0.37.0（2026-10-15） | 32,474 |
| **iced** | hecrj（Kraken 旗下 Cryptowatch 赞助） | Rust | GPU 自绘（wgpu）或 CPU 软渲染，Elm 架构 | Windows、macOS、Linux、Web | MIT | 2019-07 | 0.14.0（2025-12-07） | 32,121 |
| **Fyne** | fyne-io（andydotxyz 主导） | Go | GPU 自绘（OpenGL），Material 风格的单一观感 | Windows、macOS、Linux、三个 BSD、iOS、Android、Web、嵌入式 | BSD-3-Clause | 2018-02 | v2.8.3（2026-11-27） | 28,874 |
| **Slint** | SixtyFPS GmbH | Rust（另有 C++ / JS / Python 绑定） | GPU 自绘（FemtoVG / Skia）或软件渲染 | Windows、macOS、Linux、Android、iOS、Web、嵌入式 Linux、MCU | 三选一：GPLv3 / Royalty-free / 商业 | 2020-05 | 1.19.1（2026-11-24） | 24,823 |
| **GPUI Kit** | Longbridge（长桥） | Rust | 基于 GPUI | macOS、Windows、Linux、WebAssembly | Apache-2.0（文档文字 CC BY 4.0） | 2024-06 | v0.11.0（2026-11-23） | 21,322 |
| **mygo** | egoist | Go | GPU 自绘，**或**系统 WebView | macOS 12+、Windows 10+、Linux、iOS、Android | MIT | 2026-09 | v0.11.1（2026-12-02） | 7,558 |
| **NSH** | Longbridge（长桥） | Rust + TSX | 各平台**原生控件** | iOS、Android、macOS、Windows、Linux、GPUI、终端、Web | Apache-2.0 | 2026-10 | v0.7.0（2026-11-25） | 3,400 |
| **GPUI** | Zed Industries | Rust | GPU 加速，immediate/retained 混合 | macOS、Linux、Windows（另有一个独立仓库 1,692 star） | Apache-2.0 | 2022-06 | crate 0.2.2（2025-10-22） | 在 Zed 仓库内 |
| **NSGo** | ONEO（oneo.me） | Go + TSX | 各平台**原生控件** | macOS、iOS、tvOS、watchOS、Android、Windows、Linux、Web、鸿蒙（预览）、四家小程序（实验） | Apache-2.0 | 2026-10 | v0.3.0（2026-11-23） | 751 |
| **Asuka 明日香** | egoist | 自研语言，编译到 C | 各平台**原生控件** | iOS、Android、macOS、Windows、Linux、Web | MIT | 2026-10 | v0.2.12（2026-11-20） | 320 |
| **gpuikit** | iamnbutler | Rust | 基于 GPUI | 桌面（随 GPUI）+ Web（WebGPU） | Apache-2.0 / MIT | 2023-10 | 0.9.0（2026-09-04） | 206 |

表中"创建"是仓库创建时间（GPUI Kit 最初叫 gpui-component，NSGo 最初在 oneo-me 名下）。Tauri、Dioxus、Wails、Fyne、Slint 五行是 2026-12-05 采集的；mygo 一行的版本与 star 于同日刷新，其余为 2026-11-25。

## 2. 最重要的一件事：界面由谁来画

这 14 个框架表面相似，实质分属三条路线。选型的第一步是选路线，而不是选库。

### 路线 A：框架自己在 GPU 上画（8 个）

egui、iced、GPUI、GPUI Kit、gpuikit、mygo 的原生 UI，以及 2026-12-05 增补的 Fyne 与 Slint，都属于这一类。界面在所有平台上长得一样，动画与自定义绘制不受限制，代价是文本输入、输入法、无障碍、系统控件质感都要框架自己实现，做不到原生控件那样与系统完全一致。

- **egui**：immediate mode，每帧重新跑一遍界面代码，没有回调、不保存控件引用。最简单、最容易嵌进游戏引擎，但布局能力与控件精细度有限。
- **iced**：Elm 架构，Model / Update / View 分离，类型安全、结构清晰，发布节奏慢（0.13 是 2024-09，0.14 是 2025-12）。
- **GPUI**：Zed 编辑器的界面框架。README 的说法是：view 在每帧开始时被调用，构建出一棵 element 树，用类 Tailwind 的 API 做布局与样式，再交给 GPUI 变成像素；它同时提供"高层声明式的 view"和"低层命令式的 element"两套写法，所以叫混合模式。README 明说仍是 pre-1.0，并建议通过阅读 Zed 源码来学习。
- **GPUI Kit**：在 GPUI 之上补齐"产品级"的部分——组件、数据表格、代码编辑器、Dock 布局、无障碍、集成测试，从长桥自己的商业客户端 Longbridge Pro 里抽出来的。
- **Fyne**（Go）：界面全部由 `canvas` 包里的图元（矩形、线、圆、文字、图像）自己画，长什么样由主题决定，不取各平台的原生控件，所以各平台观感完全一致、都带一点 Material 的味道。一套 API 配桌面与浏览器共用的 GLFW 驱动、移动端驱动，2.7 起又加了一个给非标准设备用的 embedded 驱动。无障碍 2.8 才加入，默认关闭，角色只有四种；没有自己的输入法接口。
- **Slint**（Rust）：界面用自带的 `.slint` 声明式语言写，编译期生成原生代码，业务逻辑可以用 Rust、C++、JavaScript 或 Python 写。渲染器有 FemtoVG、Skia 与软件渲染三种，窗口后端有 winit、Qt、linuxkms，覆盖面从桌面一直铺到没有操作系统的微控制器。API 稳定在 1.x，许可三选一（GPLv3、要求署名且不含嵌入式的免费许可、商业许可）。

### 路线 B：用各平台自己的原生控件（3 个）

Asuka、NSH、NSGo 属于这一类。框架只负责状态、布局和属性下发，实际绘制与交互交给 UIKit、Android Views、AppKit、Win32、GTK 等系统控件。好处是输入法、无障碍、滚动惯性、系统质感都是原生的，内存占用低；代价是每个平台一套后端，能力与成熟度参差不齐，视觉上做不到所有平台一致。

- **NSH**（Rust）：后端最多——除了五个系统平台，还有 GPUI、终端（ratatui）和 Web。独门能力是运行时加载**签名的 TSX 模块包**，在宿主控制的沙箱里跑，面向插件与 AI 生成的界面。
- **NSGo**（Go）：按 NSH 的设计做的 Go 移植，平台表更宽（tvOS、watchOS、鸿蒙、四家小程序），但多数新平台标注为预览或实验。
- **Asuka**（自研语言）：同一作者（egoist）的另一个实验。组件只运行一次，状态变更只把"读到它的属性"推给平台，不做树 diff。

### 路线 C：用系统自带的 WebView 显示网页（3 个专做这一路线，另有 1 个把它作为并列选项）

界面最终是 HTML / CSS（Tauri 与 Wails 上由任意前端框架写，Dioxus 上由 Rust 里的 RSX 生成），交给操作系统自带的浏览器引擎去画，框架只负责开窗口、把前端资源打进安装包、并提供界面调用原生代码的通道。好处是安装包小（不捆绑浏览器）、现成的 Web 前端团队零迁移、渲染与系统浏览器同源；代价是同一个应用在不同平台的引擎不同（Windows 的 WebView2 基于 Chromium，Apple 是 WebKit，Linux 是 WebKitGTK），渲染与 API 支持随系统版本漂移，内存也不省——引擎进程省不掉。这一路线是 2026-12-05 增补的，三个专做此路线的框架 star 数在全报告里排前三名。

- **Tauri**（Rust）：全报告里体量最大的一个（113,555 star）。Rust 核心进程加系统 WebView 进程，两者之间只走异步 IPC；把前端当不可信区对待，用 Permissions、Capabilities、Scopes 三层配置决定"哪个窗口的网页能调哪些命令"，配有两份公开的渗透测试报告；iOS 与 Android 自 2.0 起是正式平台；有持续更新的官方基准。v3 还在 alpha，把 WebView 运行时做成构建期可选并新增 CEF。
- **Wails**（Go）：本报告里 Go 框架中 star 最多的一个（37,273）。v3 于 2026-10-26 转正，Service 的导出方法经静态分析变成前端的类型化绑定；默认传输是对进程内 `/wails/runtime` 的 HTTP fetch；构建系统是可读可改的 Taskfile；移动端还是实验。2026 年 10 至 11 月公开了 10 条安全通告，权限与安全边界是事后在补；没有发布任何端到端性能数据。
- **Dioxus**（Rust）：把 React 的组件与 hooks 搬进 Rust，界面用类 JSX 的 RSX 写、样式用 HTML 与 CSS，编译出来的 DOM 交给系统 WebView 去画；同一套组件还能渲染到浏览器、服务端（SSR 与 LiveView）和一个实验性的 GPU 渲染器。它和 Tauri 共用 wry 与 tao 两个底层库，区别是谁来写界面——Tauri 交给任意前端框架，Dioxus 交给 Rust 程序员。近五年没有 1.0，每个小版本都有不兼容改动。
- **mygo** 把 WebView 作为与自绘并列的第二条路线：同一个应用的窗口可以一部分是网页（WKWebView / WebView2 / WebKitGTK），一部分是自绘的原生 UI，两种窗口可混用。GPUI Kit 另有一个实验性的 `webview` crate（基于 Wry）。其余 9 个框架都不提供 WebView（Fyne 的附加组件目录里有一个第三方的，Slint 有一个实验性的 Servo 集成示例，都不算内置）。

## 3. 关系图谱

```
egoist ──┬── mygo          Go，GPU 自绘 / 系统 WebView
         └── Asuka 明日香   自研语言 → C，各平台原生控件

Zed Industries ── GPUI（源码在 Zed 主仓库，Apache-2.0）
                   ├── GPUI Kit      Longbridge，21k star，原 gpui-component
                   ├── gpuikit       iamnbutler，单人项目，基于 gpui-unofficial
                   └── gpui-fast     Longbridge 维护的 GPUI 分支

Longbridge ──┬── GPUI Kit
             └── NSH  ── NSGo（ONEO 的 Go 移植，声明与 Longbridge 无隶属关系）
                 └─ 复用了 MyGo 的着色器编译器、终端等代码

emilk ── egui          immediate mode          hecrj ── iced   Elm 架构

Tauri Programme（tauri-apps）── Tauri    Rust + 系统 WebView
                                ├── wry      WebView 抽象层，GPUI Kit 的实验性 webview crate 与 Dioxus 也基于它
                                └── tao      窗口库

leaanthony ── Wails             Go + 系统 WebView

DioxusLabs ── Dioxus            Rust，组件树渲染到系统 WebView 或浏览器 DOM
              ├── 复用 Tauri 团队维护的 wry 与 tao（没有组织上的关联）
              ├── blitz        模块化 HTML/CSS 引擎，实验性原生渲染器的底座
              └── taffy        布局库，Blitz 与 Slint 都在用

fyne-io ── Fyne                 Go，OpenGL 自绘

SixtyFPS GmbH（slint-ui）── Slint    Rust，声明式语言 + GPU 自绘
```

几个容易混淆的点：

- **Tauri、Wails、Dioxus 与上面各家没有组织上的关联**，代码上的交集有三处：GPUI Kit 那个实验性的 `webview` crate 基于 Wry；Dioxus 的桌面渲染器同样建在 Wry 与 Tao 之上，Wry 是 Tauri 团队（tauri-apps 组织）维护的 WebView 抽象层；Dioxus 的打包器从 Tauri 组织的 `binary-releases` 仓库下载 NSIS 与 linuxdeploy 两个二进制工具。
- **Dioxus 与 Slint 的交集是 Taffy**：这个布局库是 DioxusLabs 的项目（3,851 star），自述是跨团队协作的项目，Slint 的核心与 Dioxus 的 Blitz 引擎都拿它做 flexbox 布局，Servo、Bevy、Zed、Lapce 也在用。
- **GPUI Kit 就是以前的 gpui-component**，2026-09 改名，旧仓库地址自动跳转，是同一个项目（21,322 star）。
- **gpuikit 与 GPUI Kit 是两个毫不相干的项目**，名字只差一个字符。gpuikit 作者的 `why.md` 记录了改名撞车的经过：作者的项目 2024-05 至 2025-11 期间就叫 `gpui-kit`，后来改成 `gpuikit`，而 gpui-component 在 2026-09-03 用上了 `gpui-kit` 这个名字。
- **NSGo 只有一个仓库**，`oneo-me/nsgo` 是旧地址。它的 NOTICE 写明是 NSH 的 Go 移植、"not affiliated with, or endorsed by, Longbridge"。
- **Asuka 与 mygo 同属 egoist**，但路线相反。Asuka 文档里有一篇《Asuka and MyGo》专门比较两者。

## 4. 媒体能力：开箱能不能看图、播视频、放声音

这是选型时最容易被忽略、上手后最先撞到的问题。逐个仓库核实的结果如下。

| 框架 | 图片显示 | 看图控件（缩放/平移） | 视频播放 | 音频播放 | WebView |
|---|---|---|---|---|---|
| **Tauri** | WebView 的 `<img>`（本地文件经 asset 协议，受 scope 约束） | 不自带 | WebView 的 HTML5 `<video>`；Linux 需 GStreamer 插件，2.13.0 起可随包分发 | WebView 的 HTML5 `<audio>` | 即窗口本体 |
| **Wails** | WebView 的 `<img>` | 不自带 | WebView 的 HTML5 `<video>`；官方视频示例的状态表里只有 Windows 标了可用 | WebView 的 HTML5 `<audio>` | 即窗口本体 |
| **Dioxus** | WebView 的 `<img>`（`asset!()` 在构建期缩放、转格式） | 不自带 | WebView 的 HTML5 `<video>`；Linux 受 WebKitGTK 制约 | WebView 的 HTML5 `<audio>` | 即窗口本体；导航在首次加载后锁死 |
| **Fyne** | 自带 `canvas.Image`（内置 JPEG 与 PNG，SVG 经 `oksvg`） | 无 | 不自带 | 不自带 | 核心没有；附加组件目录里有一个第三方的 |
| **Slint** | 自带 `Image` 元素（默认只启用 PNG、JPEG、SVG） | 无专用组件（`maps` 示例演示了平移缩放） | 不自带；官方给了 ffmpeg 与 gstreamer-player 两个集成示例 | 不自带 | 不自带；`examples/servo` 为实验性集成 |
| **mygo** | 自带 `ui.Image` | 未见 | **自带** `ui.Video`：系统媒体框架硬解（MP4/MOV 的 H.264+AAC，macOS/Windows/浏览器支持 HLS），另有纯 Go 的 GIF/APNG 解码器 | **自带** `audio` 包：Go 内混音，WAV/Ogg/MP3，变速不变调，媒体键与 Now Playing | 自带 |
| **Asuka** | 自带 `Image` | 未见 | **自带** `Video`：AVPlayer / Media3 ExoPlayer / GStreamer；Windows 上是 WebView2 里的 `<video>` | **自带** `platform/audio`：AVPlayer / ExoPlayer / MCI / GStreamer | 自带 |
| **NSH** | 自带 `Image` | 未见 | **自带** `Video`：五个平台的系统播放器（Windows 用 Media Foundation + Direct2D 自画控制条） | **自带** `Sound` 与 `AudioPlayer`（GPUI 后端不支持音频） | 自带 |
| **NSGo** | 自带 `Image` | 未见 | **自带** `core.Video` | **自带** `audio` 包（移植自 NSH） | 自带 |
| **iced** | 自带 `image`、`svg` | **自带 `image::Viewer`**（0.25–10 倍缩放，可平移） | 不自带 | 不自带 | 不自带 |
| **egui** | 自带（`ui.image` + `egui_extras::install_image_loaders`） | 无 | 不自带（wiki 登记了第三方 lumina-video） | 不自带 | 不自带 |
| **GPUI** | 自带 `img`、`svg` 元素 | 无 | 不自带 | 不自带（Zed 仓库里的 `audio` crate 是 Zed 自己的 GPL 代码，不属于 GPUI） | 不自带 |
| **GPUI Kit** | 转发 GPUI 的 `img()`/`svg()`，另有 `avatar`、`carousel` | 未见 | 不自带 | 不自带播放；只有做语音**输入**的 `speech` 模块 | 实验性（`webview` crate，基于 Wry） |
| **gpuikit** | 无专门组件 | 无 | 不自带 | 不自带 | 不自带 |

结论很干脆：

1. **视频和音频播放，自带播放器组件的只有 4 个**——mygo、Asuka、NSH、NSGo。原 9 个里的其余 5 个只解决图片显示，要做播放得自己接第三方库；Tauri、Wails 与 Dioxus 走的是另一条路——不自带播放器，播放靠 WebView 的 HTML5 媒体能力，Linux 上都受制于系统是否装了 GStreamer 插件（Tauri 2.13.0 起可随包分发，Wails 与 Dioxus 未涉及）；Fyne 与 Slint 也不自带，Slint 官方给了两个外部集成示例，Fyne 一个都没有。
2. **可缩放平移的看图控件只有 iced 自带**（`image::Viewer`）。原生控件路线的三个框架、mygo、Tauri、Wails、Dioxus、Fyne 与 Slint 都没有现成的看图器，需要用缩放样式加手势自己拼（Tauri 与 Wails 上由前端实现，Dioxus 上靠 CSS 与 RSX）。
3. 这恰好对应两条路线的取舍：原生控件路线把系统播放器当普通视图嵌进来，所以媒体能力天然齐全；GPU 自绘路线要自己解码、上传纹理、对时钟，所以多数选择不做。WebView 路线则把问题交给了系统浏览器引擎。

## 5. 跨框架基准数据

目前唯一能横向比较的数据来自 **NSGo 仓库**里的基准测试，由 **NSGo 作者所测**，引用时必须记住这一点。测于 2026-11-10，每个场景 3 轮、每轮 10 秒取中位数。被测版本都早于当前版本：mygo v0.8.3（现为 v0.11.1）、NSH 0.4.0（现为 0.7.0）、GPUI Kit 0.9.1（现为 0.11.0）。

macOS（Apple M1 Max，arm64）：

| 指标 | NSGo | NSH | mygo | GPUI Kit | GPUI Kit + GPUI Fast |
|---|---|---|---|---|---|
| 计数器应用包体（MB） | **7.5** | 31.5 | 9.8 | 14.3 | 15.8 |
| 计数器启动（ms） | **285.1** | 323.9 | 397.4 | 291.8 | 309.1 |
| 计数器内存（MB） | 23.8 | **20.3** | 30.4 | 35.0 | 35.4 |
| 1 万行列表滚动：内存（MB） | 40.0 | **29.9** | 64.7 | 66.1 | 71.9 |
| 1 万行列表滚动：进程 CPU % | 26.6 | **21.0** | 33.2 | 30.3 | 23.5 |
| 40 条行情每帧改 10 条：进程 CPU % | 50.7 | 39.8 | 42.5 | 51.3 | **38.7** |
| 行情场景：合成器 CPU % | 25.1 | 26.4 | 24.1 | 20.9 | 22.7 |

要点：

- **包体**：NSGo 最小，mygo 次之；NSH 在 Windows 上到 43.3 MB，GPUI Kit 在 Linux 上到 36.9 MB。
- **内存**：原生控件路线（NSH、NSGo）明显更低，因为绘制交给了系统合成器。
- **CPU**：行情高频更新场景里 GPUI Fast 在 Windows 与 Linux 上明显领先（17.5% 与 11.0%），macOS 上 NSH 最低。
- **方法论**：原生视图把绘制交给合成器，GPU 渲染器在进程内自己画，所以严格比较要把"进程 CPU + 合成器 CPU"相加。Windows 上的合成器读数需要管理员权限，数据有噪声。
- NSGo README 宣称"启动比 NSH、MyGo、GPUI 快"，只在空闲计数器场景成立；列表和行情场景里 mygo 的启动更快（206.9 ms 与 200.5 ms，对比 NSGo 的 317.1 ms 与 359.1 ms）。

egui、iced、Asuka、gpuikit，以及 2026-12-05 增补的五个框架都不在这份基准里，目前没有可引用的横向数据。

**路线 C 另有一份口径不同的数据**：Tauri 团队维护着一个持续运行的基准仓库（`benchmark_results`，GitHub Actions runner，hyperfine 预热 3 次后跑 10 次取均值），README 明说不同平台的 runner 速度差异很大、跨平台结果不可直接比较，所以不与上面的表并列。hello_world 场景 2026-12-05 的结果：

| 平台 | 二进制体积 | 启动 mean | 峰值内存 |
|---|---:|---:|---:|
| Linux（ubuntu-latest） | 3.04 MiB | 0.730 s | 391 MiB |
| macOS（macos-latest） | 2.85 MiB | 0.903 s（方差极大，0.535–1.785 s） | —（基准未记录） |
| Windows（windows-latest） | 2.82 MiB | 0.431 s | —（基准未记录） |

- **磁盘体积是这条路线真正的优势**：Tauri 的 hello_world 约 3 MiB，同一基准里 Electron 留下的最后一条记录（2023-09-24）是 158.78 MiB，相差约 50 倍。此后基准不再跑 Electron。
- **内存并不省**：Linux 上峰值 391 MiB，只比 Electron 的 454 MiB 低约 14%，因为 WebKitGTK 自己也要起一堆进程。"用系统 WebView 所以省内存"的说法在这组数据面前站不住（我的判断）。
- **Wails 没有发布任何端到端基准**，文档里的"约 15 MB 包体、约 10 MB 内存"没有测试条件，不能与上表并列。
- **Dioxus、Fyne、Slint 也都没有可复现的端到端基准**。Dioxus 只在一个量虚拟 DOM 自身开销的基准文件的注释里留了几个数字（没有版本与日期），而它的包体数字在 README、FAQ 与文档之间对不上（Web 端 50kb 与 70kb，桌面 3 MB 与 5 MB）；Fyne 能引用的只有发布说明里的定性宣称；Slint 仓库里没有任何已发布的基准数字。

## 6. 热度与成熟度

| 指标 | egui | iced | GPUI Kit | mygo | NSH | NSGo | Asuka | gpuikit |
|---|---|---|---|---|---|---|---|---|
| 仓库历史 | 约 7 年 10 个月 | 约 7 年 4 个月 | 约 2 年 5 个月 | 约 2 个月 | 约 6 周 | 约 5 周 | 约 4 周 | 约 3 年 1 个月 |
| 发布节奏 | 约每两个月一个版本 | 大版本间隔一年以上 | 约每周一个版本 | 86 个版本 / 2 个多月（12-05 刷新） | 7 个小版本 / 6 周 | 3 个版本 / 1 周 | 11 个版本 / 1 周 | 9 个版本 / 10 个月 |
| 主要维护者人数 | 多人，emilk 主导 | 基本一人 | 多人，huacnlee 主导 | egoist 主导，100+ 贡献者 | 多人，100+ 贡献者 | 基本一人 | 一人 | 一人 |
| 累计下载 | 3319 万（crate） | 349 万（crate） | 52 万（gpui-kit crate，9 月上架） | npm 包近 30 天 3.2 万（12-05 刷新） | — | — | — | 2074（crate） |
| 当前阶段 | 自述 "still work in progress" | 自述 "experimental" | 自称用于商业产品 | 0.x，无稳定 API | 0.x，每周发版 | 自述 "early" | **Alpha**，明示无兼容性 | **Pre-1.0**，单人 |

几点观察：

- 下载量只能当热度参考。egui 的数字被大量 CI 构建放大，但它是 Rust GUI 里事实上的默认选择，这一点没有争议。
- **2026 年 9 至 10 月集中出现了一批新项目**：mygo（09-26）、NSH（10-14）、NSGo（10-21）、Asuka（10-29），全部在两个月内。它们都带着"面向 AI 编码智能体"的设计（技能包、llms.txt、AGENTS.md），发布极频繁，API 都还不稳定。
- GPUI Kit 和 NSH 同属 Longbridge，主要维护者重叠（huacnlee、madcodelife）。
- GPUI 的获取方式目前比较乱：官方 crate 停在 0.2.2，独立仓库里只有一句 "See you in a few weeks."，实际使用要靠社区发行版（gpui-pre、gpui-unofficial）。

2026-12-05 增补的五个框架，单列一张表，口径与上表对齐：

| 指标 | Tauri | Wails | Dioxus | Fyne | Slint |
|---|---|---|---|---|---|
| 仓库历史 | 约 7 年 5 个月 | 约 8 年 | 约 5 年 11 个月 | 约 8 年 10 个月 | 约 6 年 7 个月 |
| 发布节奏 | v2 稳定线 26 个月 57 个正式版（3 个带 Breaking Changes）；v3 在 alpha | v2 四年 29 个正式版；v3 转正后 nightly 加每两周一个 minor（发布说明写的是每周） | 0.1 到 0.7 共七个大版本，间隔从两个月拉长到十一个月；GitHub 46 个 release，crates.io 59 个版本 | 63 个 release（v1 线 19 个、v2 线 44 个）；2.x 的小版本间隔六到十个月，各带 3 到 5 个修复版 | 1.0 之后 19 个 minor，间隔多在两到三个月；1.0 到 1.18 标注 breaking change 的只有两条 |
| 主要维护者人数 | 核心团队式：贡献者条目 650 个，前 100 名里人类账号 89 个 | 个人主导：leaanthony 一人占前 100 名提交的 62% | 贡献者 419 名，前两名占前 10 名提交的 86%；46 个 release 里 35 个由 jkelleyrtp 发布 | 贡献者 243 名，首位占前 10 名提交的 59%；63 个 release 里 62 个由 andydotxyz 发布 | 贡献者 313 名，两名核心占前 10 名提交的 77% |
| 累计下载 | crates.io `tauri` 累计 5,114 万；npm `@tauri-apps/api` 月下载 2,168 万 | Go 不公布下载量；npm `@wailsio/runtime` 月下载 23.8 万 | crates.io `dioxus` 累计 416 万，近 90 天 161 万 | Go 不公布下载量 | crates.io `slint` 累计 303 万，近 90 天 141 万 |
| 当前阶段 | v2 稳定（2.13.0），v3 预发布 | v3 刚转正（2026-10-26），v2 仍在维护 | 0.7.10 稳定，无 1.0，每个小版本都有不兼容改动；主分支已是 0.8 alpha | v2.8.3；2.x 的导入路径近六年没有变过 | 1.x 稳定（1.19.1），1.0 于 2023-04 |
| 安全记录 | 两份公开渗透测试报告；7 条历史通告（最近一条 CVE-2026-42184，2.11.1 修复） | 2026 年 10 至 11 月公开 10 条通告（5 高危），v3.0.0 修复其中 9 条 | 0 条通告 | 0 条通告 | 3 条中危通告，全部出在开发工具 `slint-viewer` 与 `slint-lsp` 上 |

几个值得注意的对比：这五个项目的年龄和成熟度远超 2026 年 9 至 10 月出现的那一批。版本号过 1.0 的是 Tauri、Wails、Fyne、Slint 四个，Dioxus 仍在 0.x；而"下一代都在路上"的是 Tauri（v3 在 alpha）与 Wails（v3 刚重做完），Dioxus 的 0.8 也正在改 crate 名，只有 Fyne 与 Slint 的当前版本线是安稳的——Fyne 靠 `FyneApp.toml` 里的迁移开关让应用自己选择何时进入新行为，Slint 靠强制启用的兼容特性把前向兼容做成编译期检查。选型时要想清楚押哪条版本线。

## 7. 选型速查

| 你的情况 | 推荐 | 理由与提醒 |
|---|---|---|
| Rust 写工具、调试面板、游戏内界面 | **egui** | 最简单、控件最全、生态最大；接受每个版本都有 breaking changes |
| Rust 做产品级桌面应用（编辑器、金融终端） | **GPUI + GPUI Kit** | 性能与自定义能力最强；注意 GPUI 的获取方式与 pre-1.0 状态 |
| Rust 做结构清晰、类型安全的中等规模应用，或想要看图控件 | **iced** | Elm 架构友好，自带 `image::Viewer`；发布慢，视频音频要自己接 |
| Go 写桌面应用，要单文件、低内存，还要播视频放音乐 | **mygo** | 同时自带视频与音频的 Go 方案只有它与 NSGo（见媒体表），mygo 胜在桌面端无 cgo、单文件；才两个多月历史 |
| Go + 各平台原生控件，目标包括手表、电视、小程序 | **NSGo** | 平台覆盖最广，但多数新平台只是预览或实验 |
| Rust + 原生控件，还要运行时下发界面或让 AI 生成界面 | **NSH** | 签名 TSX 模块包与沙箱是独门能力；只有六周历史 |
| 需要各平台原生观感与输入体验，且愿意赌一门新语言 | **Asuka** | 仅建议观察学习，不要进生产 |
| 用 GPUI 快速搭 AI 聊天类界面 | **gpuikit** | 有流式 Markdown 渲染；单人维护，下载量极低 |
| 手里已有 Web 前端，团队写 Rust，桌面与移动都要发 | **Tauri** | 权限模型成文、移动端是正式平台；"600KB、省内存"的口号与官方基准对不上，Linux 的渲染与媒体要在真机验收 |
| 手里已有 Web 前端，团队写 Go，只发桌面 | **Wails** | 绑定生成成熟、构建系统透明；v3 才转正六周，窗口里不要加载不可信网页，文档里的性能数字别照抄 |
| Rust 团队懂 React，Web 优先，顺带要桌面与移动端，或要做服务端渲染 | **Dioxus** | 一套组件覆盖浏览器、WebView 与服务端，热重载与热补丁是同类里最顺手的；没有 1.0，每个小版本都有不兼容改动，文档有 54 个空白页 |
| Go 写跨平台工具，要各平台观感一致、一个二进制拷过去就能跑 | **Fyne** | 许可没有附加条件、八年连续发布；无障碍 2.8 才加入且默认关闭，没有输入法接口，不播视频、不嵌网页，构建需要 cgo |
| Rust 或 C++ 做产品级界面，桌面与嵌入式（含微控制器）都要覆盖 | **Slint** | 稳定的 1.x API、成套的设计工具、从桌面铺到 MCU；许可有署名或付费条件，不内置视频、音频、WebView |

选之前先回答三个问题：

1. **界面要不要长得像系统自带的应用？** 要，选原生控件路线（NSH / NSGo / Asuka）；不要，选自绘路线（egui / iced / GPUI 系 / Fyne / Slint）或 WebView 路线。
2. **要不要播放视频或音频？** 要，且不想自己接解码库，候选立刻缩到 mygo、Asuka、NSH、NSGo（Tauri、Wails、Dioxus 靠 WebView 的 HTML5 播放，Linux 上要自己确认 GStreamer；Fyne 与 Slint 都不自带）。
3. **团队写 Rust 还是 Go？** 两个语言社区目前各有一个"全家桶"：Go 是 mygo 与 NSGo，Rust 是 GPUI Kit 与 NSH。如果手里已经有一套 Web 前端，先看路线 C：Rust 选 Tauri，Go 选 Wails。Go 另有自绘的 Fyne；Rust 另有 React 风格的 Dioxus（也是 WebView 路线）与声明式的 Slint。

## 8. 风险清单

1. **API 稳定性**：原 9 个框架没有一个到 1.0。egui 每版都有 breaking changes；GPUI 自述 pre-1.0；mygo、NSH、NSGo、Asuka 的版本号都还在 0.x 的头两位；Asuka 官方明说"每天都在变，没有 API 稳定性"。2026-12-05 增补的五个里，Dioxus 同样停在 0.x：近五年四个大版本，每个小版本都有不兼容改动，0.8 正在改 crate 与环境变量的名字。其余四个版本号都过了 1.0，但 Tauri 与 Wails 处在换代的路口：Wails v3 是一次彻底重做（官方称 "a real port rather than a version bump"），转正才六周，发版按日历走；Tauri v3 把运行时改成构建期可选，还在 alpha。
2. **项目年龄**：mygo、NSH、NSGo、Asuka 四个都只有两个多月或更短的历史，star 数增长快不等于经过了生产检验。
3. **单人项目**：Asuka（egoist 一人 1651 次提交）、gpuikit（iamnbutler 一人 235 次提交）、NSGo（houko 2338 次 + oneo-me 540 次）的持续维护依赖于一两个人。Wails 的情况类似——主导者一人占前 100 名贡献者提交的 62%，发布权仅限项目 Lead。Fyne 与 Dioxus 也是同一种结构：Fyne 的首位贡献者占前 10 名提交的 59%，63 个 release 里 62 个由 andydotxyz 一人发布；Dioxus 的前两名占 86%，crates.io 的发布权在一人手里。
4. **媒体缺口**：egui、iced、GPUI、GPUI Kit、gpuikit、Fyne、Slint 都不自带视频与音频；Tauri、Wails 与 Dioxus 也不自带播放器，Linux 上依赖系统的 GStreamer 插件。
5. **命名混淆**：GPUI Kit 与 gpuikit 只差一个字符；GPUI 有官方 crate、gpui-pre、gpui-unofficial、GPUI Fast 多种发行方式。
6. **基准的立场**：目前唯一的横向基准由 NSGo 作者所测，被测竞品版本偏旧。路线 C 只有 Tauri 团队自测的纵向基准，且 Electron 对照数据停在 2023-09；Wails、Dioxus、Fyne、Slint 都没有可复现的端到端基准，Wails 文档里的"约 10 MB 内存"数的只是 Go 进程。
7. **WebView 路线的安全边界**：界面来自网页，"哪些网页内容能调用原生代码"必须有明确答案。Tauri 有三层权限模型与两份渗透测试报告，但默认安全依赖开发者配置 scope 与 CSP，Isolation 模式要开 Cargo feature 才真正启用；Wails 的权限与 origin 校验是事后补的，2026 年 10 至 11 月公开 10 条安全通告，v3.0.0 仍列着三项已知限制（Linux 同源子帧、Android 桥对所有帧暴露、子帧的绑定调用不受防护）；Dioxus 则没有权限模型——Rust 代码与界面在同一进程里，靠一把随机密钥保护变更通道、在首次加载后锁死导航，但 iframe 默认放行。
8. **Linux 基线在漂移**：Tauri v2 要 WebKitGTK 4.1（基线 Ubuntu 22.04 / Debian 12）；Wails v3 的默认栈是 GTK4 加 WebKitGTK 6.0，不少仍在支持期的发行版还没有它，旧路径的存续时间文档与代码的说法对不上。面向 Linux 分发要先核对目标发行版的包。
9. **文档与宣传的落差**：Dioxus 的 0.7 文档源里有 54 个页面是零字节的占位，打包、部署与各平台 API 都没有成文内容，路线图与架构笔记落后于源码，Tailwind 的两份文档互相矛盾；它的包体数字在 README、FAQ 与指南之间也对不上。Fyne 的安全说明页还停在 2.6 版。
10. **默认开启的遥测**：Dioxus 的命令行工具 `dx` 自 0.7 起默认上报使用数据，带一个每次安装固定的标识，需要手动关闭（`TELEMETRY=false`）。

## 9. 明细文档索引

各篇篇幅按纯汉字计都在 1 万以上（2026-12-05 复核）。NSH、NSGo、iced 三篇的初稿按纯汉字计只有 8,100–8,400，当天按各仓库 2026-11-25 的提交归档回源补写，补写后分别为 10,515、10,277、10,151，各篇文末的参考资料里注明了补写范围与出处。结构相同：一页看懂、项目档案、架构、渲染模型、状态管理、布局样式、文本与无障碍、组件清单（含图片/视频/音频小节）、工具链、测试、打包分发、性能、生态、版本演进、对比、风险建议、参考资料。第 10 至 14 篇是 2026-12-05 增补的，数据日期也是 2026-12-05：第 10、11、12 篇是路线 C（Dioxus 以系统 WebView 与浏览器 DOM 为主渲染器），第 13 篇是 Go 自绘，第 14 篇是 Rust 的声明式自绘。

| 文档 | 内容 |
|---|---|
| [01-mygo.md](GUI框架调研-2026-11-25/01-mygo.md) | 两种窗口如何混用、无 cgo 如何调用平台代码、视频与音频实现、v0.11 的新增与不兼容改动（2026-12-05 刷新） |
| [02-asuka.md](GUI框架调研-2026-11-25/02-asuka.md) | 语言特性、原生控件映射、17 篇 RFC、与 mygo 的取舍 |
| [03-egui.md](GUI框架调研-2026-11-25/03-egui.md) | immediate mode 的代价、crate 分层、版本演进、生态 |
| [04-gpui.md](GUI框架调研-2026-11-25/04-gpui.md) | Entity/View/Element 模型、各平台渲染后端、获取方式、独立化进展 |
| [05-gpuikit.md](GUI框架调研-2026-11-25/05-gpuikit.md) | 49 个元素清单、流式 Markdown、与 GPUI Kit 的区别与改名纠纷 |
| [06-gpui-kit.md](GUI框架调研-2026-11-25/06-gpui-kit.md) | 三层架构、组件实数、gpui-shell、WebAssembly 与移动端 |
| [07-nsh.md](GUI框架调研-2026-11-25/07-nsh.md) | 一套引擎八个后端、签名 TSX 模块与沙箱、性能数据 |
| [08-nsgo.md](GUI框架调研-2026-11-25/08-nsgo.md) | 与 NSH 的异同对照、一台 Mac 构建所有目标、跨框架基准 |
| [09-iced.md](GUI框架调研-2026-11-25/09-iced.md) | Elm 架构、渲染后端的变化、与 egui 的详细对比 |
| [10-tauri.md](GUI框架调研-2026-11-25/10-tauri.md) | 三层权限模型（Permissions / Capabilities / Scopes）的实际负担、进程模型、官方基准与 Electron 对照、v3 的运行时可选与 CEF |
| [11-wails.md](GUI框架调研-2026-11-25/11-wails.md) | 绑定如何由静态分析生成、默认传输实为 HTTP fetch、Taskfile 构建系统与交叉编译矩阵、v2 到 v3 的移植、10 条安全通告 |
| [12-dioxus.md](GUI框架调研-2026-11-25/12-dioxus.md) | 一个虚拟 DOM 配多个渲染器、`dx` 工具链与热补丁、自研打包器只归档不更新、文档的 54 个空白页、0.8 的 crate 改名 |
| [13-fyne.md](GUI框架调研-2026-11-25/13-fyne.md) | 图元加主题的自绘模型、`fyne.Do` 线程模型、四个驱动、只有四种角色的无障碍、缺失的输入法接口与媒体能力 |
| [14-slint.md](GUI框架调研-2026-11-25/14-slint.md) | `.slint` 语言的编译模型、多渲染器与微控制器、三选一许可证、`compat-1-18` 式的前向兼容、与 Fyne 的对比 |

## 10. 相对上一版的更正

上一版（2026-11-25 上午）有几处结论是错的，在此明确更正：

| 上一版的说法 | 实际情况 |
|---|---|
| GPUI Kit "中"等成熟度 | 就是原 gpui-component，21,322 star，每周发版，用于商业产品 Longbridge Pro |
| gpuikit 与 gpui-kit "都需要关注" | 两个是不相关的项目；上一版没有发现它们的改名撞车史 |
| NSH "无正式 release，仅 nightly" | 有正式版本，v0.1.0（2026-10-17）到 v0.7.0（2026-11-25）共 7 个小版本 |
| nsgo "两个组织并行移植，有分裂风险" | 只有一个仓库，oneo-me/nsgo 是转移到 nsgo-dev 之前的旧地址 |
| "GPUI 正拆分为独立仓库" | 独立仓库存在，但只有一个占位 README；源码仍在 Zed 主仓库 |
| "egoist 是 cac、sirv 等库的作者" | sirv 不是作者的作品（egoist 的代表作品以明细文档核实为准） |
| NSGo "~745 star"等数字 | 已按 2026-11-25 的数据全部更新 |

另外，上一版完全没有覆盖 iced、媒体能力（图片/视频/音频）、以及四个新项目在 2026 年 9 至 10 月集中出现这一现象。路线 C 也漏了：上一版写"其余 7 个框架都不提供 WebView"没有错，但没有调研这一路线上体量最大的几个项目，已于 2026-12-05 先后补为第 10、11 篇（Tauri、Wails）与第 12 篇（Dioxus）。同一天还把 Rust / Go 社区里另外三个体量最大的项目补为第 13、14 篇——此前它们只是"未纳入的候选"里的几个名字。

## 11. 核实方法与未尽事项

**已核实**：各仓库的 star、fork、创建时间、许可证、语言构成、发布历史、贡献者结构（GitHub API，2026-11-25）；crates.io 与 npm 的版本与下载量；媒体能力（逐个读文档与源码）；跨框架基准（直接读 `benchmark/results/*.json`）。Tauri 与 Wails 的同类数据采集于 2026-12-05，另读了 Tauri 基准仓库的原始 JSON、两份渗透测试报告，以及两个仓库的安全通告；Wails 的版本数取自 Go 模块代理。Dioxus、Fyne、Slint 的同类数据同样采集于 2026-12-05，另读了三个仓库的安全通告与 Dioxus 文档仓的文件树。mygo 的刷新数据（GitHub API、npm 下载量接口、v0.11.1 标签的浅克隆与发布说明）同样采集于 2026-12-05。五篇增补明细里的英文引语，写完后都用脚本与克隆下来的源文件逐条比对过。

**未能核实或需要留意**：

- GPUI 的 iOS 与 Web 平台 crate（`gpui_ios`、`gpui_web`）成熟度不详，文件树显示它们体量很小。
- NSGo、Asuka 的 Go 模块下载数据没有取到（Go 模块代理在本机不可达）；Wails 增补时代理已可达，但 Go 模块代理本来就不提供下载量。
- 各框架官网上的宣传性数字（如 GPUI Kit 的 "120 FPS"）没有独立验证。
- HN、Reddit 等社区评价没有系统采集，各明细文档里的社区观点以其列出的实际检索来源为准。
- Tauri 官方基准在 Windows 与 macOS 两个平台没有记录内存，内存数据只有 Linux 的可用。
- Wails、Dioxus、Fyne、Slint 都没有发布端到端性能数据，本文也未自行构建测量（五篇增补明细都没有运行过任何框架程序），它们文档里的数字全部按"官方宣称"对待。
- Dioxus 的线上文档站当天抓取失败，文档缺口是按文档仓源文件统计的，无法确认线上页面是否另有内容。
- mygo 一文里没有标"v0.11"的源码级描述，仍是 2026-11-25 对 v0.10.0 时代代码的调研；v0.11 新增的功能都没有运行验证。
- 未纳入的候选：WebView 路线的 Electron、Neutralino 等（它们不是 Rust / Go 项目，只在路线 C 里作为背景提到）。Rust / Go 社区里再往下一档还有三个：Makepad（Rust，7,638 star）、Xilem（Rust，5,637 star，自述 "An experimental Rust native UI framework"）、Gio（Go，2,318 star）。这三个 2026-12-05 评估后未纳入：采用度都远低于已收录的同类，不属于主流选择——Xilem 在 crates.io 累计下载约 1.5 万次（iced 是 349 万）；Makepad 各 crate 累计约 2 万次，GitHub Releases 只有一条 2019 年的 pre-alpha（crates.io 上另有 1.0.0 版的组件 crate）；Gio 仍是 0.x（最新 v0.10.3），贡献者里第一名的提交数是第二名的十倍以上。
- 前 9 个框架的数据是 2026-11-25 的快照，后 5 个是 2026-12-05 的快照；其中 mygo 的版本、star、release 数等头条数字与 v0.11 相关的说法已于 2026-12-05 刷新；NSH、NSGo、iced 三篇在 2026-12-05 按当天提交的归档补写过，头条数字没有重新采集。这一批项目迭代极快，一个月后的数字很可能已经不同。
