# MyGo（egoist/mygo）深度调研

> 本文数据日期为 2026-11-25；标 * 的数字与注明"v0.11"的说法，于 2026-12-05 按 v0.11.1 刷新过（见文末"参考资料与核实说明"）。

## 一页看懂

MyGo 是 EGOIST（GitHub 登录名 egoist）主导的 Go 桌面应用框架，2026-09-26 创建，README 一句话定位："**Desktop apps in Go, with native UI or a web frontend.**"（`README.md`）。它最独特的三件事：

1. **一个框架两条渲染路线，且可在同一个应用里混用**：一类窗口显示网页（跑在系统自带 webview——macOS 的 WKWebView、Windows 的 WebView2、Linux 的 WebKitGTK），前端经自动生成的 TypeScript 客户端类型化调用 Go；另一类窗口是纯 Go 编写、由 MyGo 自己在 GPU 上绘制的"原生 UI"（`ui` 包），没有 HTML、JavaScript 和 webview 进程。
2. **桌面端零 cgo**：通过 purego（dlopen + 汇编 trampoline）和 Windows syscall 调用系统能力，`CGO_ENABLED=0` 即可从任意机器交叉编译全部桌面平台（`docs/architecture.md`）。
3. **工程化闭环罕见地完整**：签名与公证、NSIS/DMG/deb/RPM/PKGBUILD 打包、bsdiff 差量自动更新、Sparkle 风格更新窗口、GitHub Actions 全流程，甚至移动端（v0.10.0 起 iOS/Android）都有 `mygo publish` 直达商店。

成熟度：仅两个多月、0.x 阶段、API 多次 breaking，但 7,558 star、86 个 release、npm 近 30 天 32,253 次下载（2026-12-05 刷新；11-25 时是 6,814 star、84 个 release、28,248 次），热度与迭代速度在 Go GUI 生态里罕见。最适合：Go 技术栈的桌面工具、启动器、面板、终端类应用，以及需要"网页窗口 + 自绘窗口"混用的产品；最不适合：要求 API 稳定承诺的长期项目、需要平台原生控件观感（应看 NSGo/Asuka）或以移动端为主战场的应用。

| 关键数据（采集日期 2026-11-25；标 * 的行于 2026-12-05 按 v0.11.1 刷新） | |
|---|---|
| 语言构成* | Go 92.2%、TypeScript 2.9%、Swift 1.6%、Kotlin 1.6%、Zig 0.6%（languages.json，按字节） |
| 许可证 | MIT |
| 创建时间 | 2026-09-26 |
| 最新版本* | v0.11.1（2026-12-02），共 86 个 release |
| Star / Fork / open issue+PR* | 7,558 / 504 / 336 |
| 平台 | macOS 12+、Windows 10/11（x64/arm64）、Linux（x64/arm64）、浏览器（WASM）、iOS/Android（v0.10.0 起） |
| 渲染方式 | 网页窗口用系统 webview；原生 UI 用 Metal / Direct3D 11（或 WARP）/ OpenGL / WebGL 2 自绘，另有 CPU 光栅后备 |

## 项目档案

| 身份信息 | 值（来源：`mygo/meta.json`，2026-11-25；标 * 的行于 2026-12-05 刷新） |
|---|---|
| 仓库 | github.com/egoist/mygo |
| 作者 / 组织 | 个人：egoist（EGOIST），公司署名 Umida Inc.，bio "CEO of ChatWise.app" |
| 官网 | meta.json homepage 为 https://mygo.run；README 内赞助链接用 mygo.egoist.dev，两个域名并存 |
| 许可证 | MIT |
| 创建时间 | 2026-09-26T15:21:37Z |
| 语言构成* | Go 20,279,856 字节（92.2%）、TS 630,293（2.9%）、Swift 360,185（1.6%）、Kotlin 342,573（1.6%）、Zig 126,181（0.6%）、Rust 81,879（0.4%）、Metal/HLSL/GLSL 各 0.1%–0.2% |
| Star / Fork / Watch* | 7,558 / 504 / 21（subscribers） |
| open issue+PR* | 336 |
| 仓库体积* | 198,498 KB（含 544KB 的 architecture.md） |
| release* | 86 个，最新 v0.11.1（2026-12-02）；tag 共 91 个 |
| 是否单人项目* | 名义上单人主导但非孤立：贡献者列表（含匿名）共 154 行，egoist 1,047 次提交居首，pseudoyu 156 次，joei4cm 95 次，登录名 claude 92 次（AI 辅助开发的直接痕迹），github-actions[bot] 43 次，其余 zzstar101 40、cunninghamcard-bit 35、saanuregh 34、echoVic 31 等（11-25 时 egoist 是 992 次、pseudoyu 117 次） |

时间线（据 releases.json 与 meta.json）：

- 2026-09-26 仓库创建；次日（09-27）连发 v0.1.1–v0.1.3，npm 包 mygo-cli 同日首发。
- 2026-10-08 v0.3.0：自述"breaking release for apps using `ui`"，重构元素生命周期。
- 2026-10-14 v0.5.0：输入时序改为"控件构造返回前写回指针"；`App.Locale` 语义变更。
- 2026-10-27 v0.7.0；11-06/07 v0.8.x；11-11 v0.9.0 引入实验性 native modules。
- 2026-11-17 v0.10.0：iOS 与 Android 支持落地，同期发布 `native-sqlitecore`（11-08）等非版本号 release。
- 2026-12-01 v0.11.0：发布说明自述 "441 commits from 55 people since 0.10.0"，引入页面到 Go 的类型化流、IPC 中间件、下载控制、页面驱动窗口，重做原生 UI 的元素身份机制，并带一组不兼容改动；12-02 v0.11.1 修复版。
- 2026-12-04 `main` 分支最新提交是一条 `fix(website)`（commits.json，2026-12-05 采集），仍在高频迭代。

## 背景与动机

作者背景（`gh api users/egoist` 核实）：EGOIST，2014-09-15 加入 GitHub，14,051 followers，844 个公开仓库，坐标中国，bio 为 "CEO of ChatWise.app"（一款 AI 聊天客户端）。历史代表作按 star 排序为 tsup（11,345）、poi（5,152）、docute（3,796）、devdocs-desktop（3,100）——长期做前端工具链与桌面壳。mygo 周边仓库显示其当前重心已迁移：mygo-music（1,542 star 的插件化原生音乐播放器）、gorex（365）、godraw（262）、uma（45）、2048 等全部用 MyGo 原生 UI 编写。注意：任务简报提醒 sirv 不是他的作品，经核实属实，其作品清单中无 sirv。

动机可从三个层面还原。其一，Go 桌面生态长期缺一个"Electron 级工程体验"的方案：现有库（Gio、Fyne）要么自绘但工程化薄，要么走系统 webview 但 IPC 无类型。architecture.md "Goals and constraints" 一节明说："**The API has the feel of Electron (app lifecycle, windows, menus, dialogs) but is Go-first**: typed IPC with a generated TypeScript client…"。其二，两条渲染路线并置是明确的产品判断：`docs/README.md` 写道 "Web pages suit rich documents, existing web code and what only a browser does; native UI suits tools, settings, inspectors and utilities, and apps that must start instantly."（网页适合富文档与既有 Web 代码，原生 UI 适合工具、设置、检查器和必须秒开的应用）。其三，作者本人就是最大的用户：mygo-music、gorex 等产品级应用直接建在同一账号下，形成 dogfooding 闭环，这也解释了框架对音频、终端、拖放、更新这些"做产品才碰得到的脏活"覆盖得异常细。

设计宣言没有独立 manifesto 文档，但 architecture.md 开篇的约束清单扮演了这个角色：低开销（hello-world 约 7 MB 二进制、macOS 上约 35 MB 物理内存占用、空闲 0% CPU）、无 cgo、两类窗口、Bun 仅作开发工具不进产物、"Great DX over API parity"（宁要开发体验不要 API 齐全）。同作者的 Asuka（320 star）走的是"自有语言 + 平台原生控件"路线，两项目文档互相引用（`clone-asuka/docs/mygo.md`），可见作者在刻意实验不同的技术路线。

## 架构总览

分层清晰是 MyGo 最突出的内部设计（以下均出自 `docs/architecture.md`）：

```
应用代码（Go + 可选前端）
      │
package mygo     公共 API：窗口、IPC 路由与编解码、菜单、协议处理、信任检查
      │  AppHandler / WindowHandler（核心实现的回调接口）
internal/platform  极小的同步契约：Backend、Window、Surface
      ├─ internal/darwin   → purego → AppKit/WKWebView/Metal/Core Text
      ├─ internal/linux    → purego → GTK3/WebKitGTK/GtkGLArea/Pango
      ├─ internal/windows  → syscall → Win32/WebView2/D3D11/DirectWrite
      ├─ internal/web      → WebAssembly + WebGL 2
      ├─ internal/mobile   → iOS/Android（经 cgo 链接）
      └─ internal/fake     → 无 GUI 测试后端
```

原文总结："Keeping policy in the core is what lets `internal/fake` test almost all behavior without a GUI, and keeps each backend a thin translation layer."——策略全部留在核心包，后端只做翻译。库内还有 `ffi` 包供应用/插件以同样的 purego 机制绑定自己的 Rust/Zig/C 动态库（terminal 与 sqlite 插件即由此加载 libghostty-vt 与 Zig 编译的 SQLite）。

一次"从应用代码到屏幕"的完整数据流（原生 UI 窗口）：goroutine 任意线程调用公开 API → `loop.go` 的 `postMain` 把闭包排进 FIFO 队列并 `Backend.Signal` 唤醒主线程（macOS 用 CFRunLoopSource，Linux 用 `g_idle_add`）→ 主线程输入事件进入 `WindowHandler.SurfaceEvent` → 状态变更触发重绘请求（`RequestFrame`：macOS 是暂停的 CADisplayLink，Windows 是 `InvalidateRect`，Linux 是 GTK frame clock）→ 视图函数重建元素树 → `ui` 完成布局与绘制指令 → `internal/scene` 生成场景 → `internal/gpu` 用 d3d11/metal/gl 渲染，或 `internal/raster` 走 CPU → `PresentPixels`/交换链上屏。

线程模型四条铁律：主 goroutine 锁定主线程（`runtime.LockOSThread`）；所有 platform 方法与回调都在主线程；所有公开方法可在任意 goroutine 调用（`onMain` 同步等待、`await` 在主线程上泵原生事件防死锁）；事件监听器在主线程同步执行（可取消事件如 `OnClose` 需立即答复系统），IPC 调用则各自跑独立 goroutine，因此绑定方法可以阻塞。

webview 窗口的通信面：页面端 `packages/bridge` 编译为注入的 bridge.js，`postMessage(JSON)` 上行，`Eval` 批量下行；`internal/tsgen` 从 Go 代码生成 TypeScript 客户端；跨语言值按 Go `encoding/json/v2` 规则转 JSON。实验性 native modules（v0.9.0 起）则是另一条路：Go 接口由 Swift/Kotlin/Rust/Zig 实现，生成代码经 `@_cdecl`/`#[no_mangle] extern "C"`/Zig `export` 暴露 C 入口，双方用零反射的二进制编码按声明顺序读写值，纹理经 IOSurface 共享给 GPU（`docs/native-modules.md`）。v0.11 在网页窗口的通信面上加了三样东西（`docs/bindings.md`、`docs/windows.md`）：绑定方法可以用 `*mygo.Source[T]` 参数接收页面流式传来的值，文档称之为 "the other direction of a channel"，适合上传分块、录音采样这类持续输入，Go 侧用 `Recv`、`Values`、`Close` 读取，页面的 `AbortSignal` 可以取消；`mygo.Intercept` 注册中间件，包住每一次对绑定方法的调用，用途是 "authentication, logging, rate limiting, metrics, in one place instead of in every method"，插件的调用和 `mygo:window.*` 的调用也走这条链。中间件在调用自己的 goroutine 上运行，位于页面通过信任检查、参数解码之后，方法执行之前；不调用 `next` 就直接短路，方法不会执行，页面的 promise 被拒绝；`Intercept(a, b)` 让 `a` 包住 `b` 再包住方法，要在 `App.Run` 之前注册才能覆盖全部调用。`mygo.ControlDownload` 把下载的进度与暂停、恢复、取消交给应用（应用自有 scheme 的下载各平台都能暂停与恢复；浏览器引擎发起的下载只有 Windows 能暂停与恢复，macOS 与 Linux 只能取消）。另外 `mygo.BindWindowControls()` 是可选开启的：调用之后，网页里的 `currentWindow` 才能读写窗口的位置、尺寸、焦点与状态，不调用就不会链接这部分代码。

## 渲染与绘制模型

谁负责画：网页窗口由系统 webview 的浏览器引擎画，MyGo 不碰；原生 UI 窗口完全由 MyGo 自绘，不使用平台原生控件。`docs/ui/rendering.md` 给出各后端：macOS 用 Metal，Windows 用 Direct3D 11（无可用 GPU 驱动时退到系统软件渲染器 WARP），Linux 在 GTK 提供的 GtkGLArea 里用 OpenGL，浏览器编译为 WebAssembly 后用 WebGL 2（与 Linux 共用同一套 shader）。绘制风格是典型的现代 GPU UI：一个 shader 从"到边缘的距离"计算圆角矩形、边框、渐变和阴影，任意尺寸与缩放下保持锐利；文字来自一个只上传增量的 glyph atlas；SVG 图形也按尺寸烘进 atlas，移动、滚动、变色不再重绘。

CPU 光栅后备（`internal/raster`）被当作一等公民而非摆设：Linux 上 OpenGL 跑不到 GPU（虚拟机、WSL）时走 CPU，官方给的量级是"整窗约 1 毫秒（高密度屏、多核），典型局部变更（按钮悬停）不足 0.1 毫秒"，因为只重绘脏区并交给合成器。环境变量 `MYGO_GPU=0/1` 可强制切换，便于对比调试。

帧调度是按需绘制而非持续刷新："MyGo draws a frame only when something changes: input, `Invalidate`, `After`, or an animation that moves. An idle window draws nothing"，且空闲两秒后释放内存中的帧缓冲。动画窗口在 macOS 上保留三帧缓冲（比平时多一帧，否则 120 Hz 显示器会丢帧），代价约每像素 4 字节。帧率默认锁显示刷新率（帧 pacing），`MYGO_UNCAPPED=1` 可解除以测量极限——Windows 上会启用 `DXGI_FEATURE_PRESENT_ALLOW_TEARING`，rendering.md 用了一整张表详述四平台 uncapped 的行为差异，这种细节密度在同一代框架里很少见。诊断用 `MYGO_FRAME_STATS=1` 输出每帧 build/layout/paint/present 各阶段耗时与 GC 参与，例如文档中的样例行：17.3 ms 的帧中 present 占 11.5 ms。

浏览器目标可以脱离 CLI 构建：`GOOS=js GOARCH=wasm go build -o app.wasm .` 再配 Go 自带的 `wasm_exec.js` 装载即可（`docs/ui/browsers.md`），`mygo build -platform web` 则直接产出可部署的静态站点。WSL 场景官方给了 `GALLIUM_DRIVER=d3d12` 让 Mesa 借用宿主 GPU 的做法。窗口关闭时的资源回收也被明确记录：关闭的引擎丢弃视图、末帧元素、状态与场景，位图仅在应用仍持有时存活（architecture.md、image.md）。

网页内嵌（`ui.WebView`）后的合成策略也属于渲染模型：页面是系统 webview 渲的，MyGo 在其上"挖洞"显示，原生 UI 绘制在页面之上的部分（菜单、对话框、徽标）正常盖上去；玻璃插件的 `Glass{Native: true}` 在 macOS 26+ 能让系统 Liquid Glass 真实地压在页面之上（`docs/ui/web-view.md` 的 Limits 一节）。

## 状态管理与更新模型

原生 UI 的模型一句话：**视图是状态的函数，每帧整体重建**。`docs/ui/README.md`："view builds the window's interface from the state, for every frame."。这属于 immediate-mode 家族（文档自认"As in Dear ImGui and egui"），没有 retained widget 树、没有 diff：大多数帧完整运行视图函数，MyGo 重新布局并放置每一个元素，成本随元素数量而非变更量增长（`docs/ui/performance.md`）。

数据流的关键约定是**构造即写回**：值控件接收状态指针，用户编辑在构造函数返回前就通过指针写回，下一条语句读到的是新值（v0.5.0 把这个时序定为 breaking change 落地）：

```go
if ui.TextInput(c, &app.query).Placeholder("Search").Changed() {
    app.results = search(app.query)  // 构造返回时 app.query 已是新值
}
```

一个物理帧可包含多个构建 pass：用户敲一个字母，先跑一遍视图应用输入，再跑一遍让此前构建的元素反映新值——所以"打一个字母构建两次视图"（architecture.md）。轮询式查询（`Clicked()`）与回调式（`OnClick`/`OnChange`，视图构建完成后执行）并存，后者用于修改正在遍历的集合。

并发规则明确：视图在主线程读取状态；其他 goroutine 修改状态必须经 `Window.Update(func(){...})` 排到主线程并自动出帧，`Window.Invalidate` 只出帧不执行代码，轮询型数据可用 `mygo.RunOnMain` 比较、变了才 `Invalidate`，避免每秒无谓重建（`docs/ui/views.md`）。

元素值是"一次性"的：每个 `ui.Element` 值属于一个构建 pass，内部是 16 字节的（owner, arena slot, 32 位 generation）校验组，窗口关闭后引擎全部清空，旧元素不可能别名到复用节点；开发构建与 Tester 对过期使用直接诊断，生产构建静默降级（architecture.md）。需要跨帧持久的身份用 `ui.Handle`，跨帧回调收纳在 `ui.Services`，元素级本地状态用 `ui.Local`（`io.Closer` 会在元素不再构建时自动关闭，`OnUnmount` 是轻量替代）。`c.Key(...)` 给控件稳定身份（类似 React key），集合重排时状态跟着 item 走。工具链还配了静态检查：`mygo vet` 专抓"把构建期值存进结构体/包变量/goroutine"这类生命周期错误。v0.11 给 Key 加了一条时序规矩：`Element.Key` 若链在读取状态的调用（`Local`、`Clicked`、`Hovered`、`FocusBind`、`OnUnmount`、`ContextMenu` 等）之后，运行中的应用会记录一次，`ui.Tester` 直接 panic，所以测试套件会失败；正确做法是先给元素 Key，或者用 `c.Key` 在构建之前给下一个控件 Key（`docs/ui/migration.md` 的 v0.11 一节）。网页窗口则没有这套模型——状态在前端框架手里，Go 侧经事件/频道推送。

## 布局与样式系统

布局算法是 **flexbox 为主 + grid**，单位是设备无关像素 DIP，API 面貌刻意贴 CSS（`docs/ui/layout.md`）：`Row`/`Column`/`Box` 对应 flex 容器，`Grow(1)` 即 `flex: 1`，`Gap`/`Padding`/`Margin` 支持一到四个值，`Margin(0, ui.Auto)` 的 auto margin 居中、`Justify`/`AlignItems`/`Wrap` 与 CSS 同名同义，还有 baseline 对齐（`AlignItems(ui.Baseline)` 让大号价格与小号单位首行对齐）。`ui.Grid` 按 CSS grid 方式铺行列。定位三件套：`Absolute` + `Top/Right/Bottom/Left`（含 `Sticky` 粘滞）、`Attach(at, self)` 把元素某点锚到父盒子某点（`ui.AnchorTopRight` 等，徽标场景）、流内 `Top` 做相对偏移。z-index 只在兄弟间生效，语义等价于"每个非 0 z-index 造一个 CSS stacking context"，布局、Tab 焦点序和无障碍阅读序仍跟树走——文档专门解释了为什么不能拿它替代树序。

RTL（右到左）做得系统化：`PaddingStart/End`、`MarginStart(ui.Auto)`、`AnchorTopEnd` 等逻辑属性全套存在，`tt.SetDirection` 可在测试器里翻转方向（`docs/ui/right-to-left.md` 存在专篇）。

样式表达是 **Go 惯用链式方法 + 主题对象**，没有 CSS 类名或 Tailwind 方案：`ui.Text(c, "…").FontSize(40).Bold().TextColor(t.TextMuted)`。主题 `c.Theme()` 跟随系统深浅色，可整份复制后改：`WithAccent(ui.Hex("#7c3aed"))` 换强调色、`Spacing` 是全局间距单位（默认 4，3 紧凑、5 宽松，控件内边距、复选框大小、表格行高都是它的倍数）、`t.Space(3)`/`t.Rem(2)` 提供 rem 式缩放、`ScrollbarStyle` 能把滚动条调成 VS Code 式方条。失焦窗口的强调色自动褪灰（`InactiveAccent`），tooltip/toast 用主题反转色。状态驱动而非选择器驱动：styling.md 一节标题就叫 "State, not selectors"，即样式在构建时由代码状态决定，不存在样式表匹配。设计令牌体系即主题的这组字段（颜色、间距、字号、圆角、滚动条），没有独立 token 文件格式。v0.11 改了一条与焦点有关的默认外观：没有键盘焦点的 List、Table、Outline 把选中行显示成灰色（主题的 `SurfacePressed`），有焦点的那个列表才用强调色，与 AppKit 的表格一致；自己给选中行着色的代码要改用 `row.Emphasized()` 或 `ListState.Emphasized(c)` 判断，否则会画成浅灰底白字，需要保留强调色的列表可以设 `ListState.KeepAccent`（`docs/ui/migration.md`）。同一份迁移指南还列了几处向平台看齐的小改动：禁用的元素与菜单项在指针悬停时也显示提示；空格键按下时让按钮呈按下状态、松开时才点击（Enter 仍在按下时点击）；设置 `ScrollState` 的偏移会中止进行中的 `ScrollTo`，与网页上设置 `scrollTop` 会中止平滑滚动一致。

## 文本、输入法与无障碍

文本栈不用自研：layout 与 raster 由系统文本引擎完成——Windows 用 DirectWrite、macOS 用 Core Text、Linux 用 Pango、浏览器用 canvas（architecture.md 的 internal/text 图）。默认字体取系统界面字体（Segoe UI / SF / GTK 桌面字体），按脚本与 emoji 自动回退，RTL 文本按原序排版。`ui.RegisterFont` 注册自带字体（嵌入 Inter.ttf 即用），`Font("Inter, Noto Sans JP")` 列表回退，`ui.FontFamilies()` 枚举全系统字体供字体设置用（首次调用查询系统要几十毫秒，之后缓存）。富文本组件覆盖段落属性、链接、Markdown；代码编辑器对标 Zed，号称任意大小文件、多光标、折叠、补全。SVG 里的 `text` 元素同样走这套文本栈逐行排版（`docs/ui/image.md`）。v0.11 给 Markdown 组件加了 front matter：文档开头的 YAML 或 TOML 元数据由 `ExtFrontmatter` 扩展读取，`EnableFrontmatter` 会把它显示成一个默认折叠的代码块（`docs/ui/markdown.md`）；同一版把 `ExtTagFilter` 并入了默认扩展集，从 Markdown 写出的 HTML 会像 GitHub 的 tagfilter 那样转义 `<script>`、`<style>`、`<iframe>` 等原始标签，这既是安全加固也是行为变化。代码编辑器可以在行之间放块（`State.Blocks`）、在光标下方显示浮层（`State.ShowPopup`、`State.Rect`），`DiffPatch` 与 `FormatPatch` 能写出 diff 查看器可读的补丁；macOS 上超长段落的断行不再平方级变慢（见性能一节）。

IME 支持在 input.md 与 architecture.md 里都占了重头：文本输入向输入法暴露光标周边上下文（macOS 按住按键出声调符号、日语 IME 二次转换、候选预测）；surface 层到 `SetTextInput` 上报光标周边各 512 rune；组合期间按键归属输入法（macOS 有 marked text 时不发 `keyDown:`、Windows 变 `VK_PROCESSKEY`、GTK 过滤）；韩文 IME 无 marked text 的合成（辅音元音替换音节、Backspace 退字母）有专门段落。组合被 Escape 放弃时各平台的边角行为（如微软日语 IME 发空 `WM_IME_COMPOSITION`）也记录在案。

无障碍是自绘框架最难啃的部分，MyGo 的做法是自建 accessibility 树并接到各平台 AT：VoiceOver（macOS）、Orca（Linux）、Narrator/NVDA（Windows）把窗口当普通应用读——角色、名称、值、状态齐全，还能像键盘鼠标那样操作控件（accessibility.md 开篇声明）。元素可用 `Role`/`Label`/描述标注，live region 有 polite/assertive 之分（`RoleStatus`/`RoleLog` 礼貌读、`RoleAlert` 立即读），`c.Announce` 显式播报。测试器能断言 AT 视角：`tt.AccessByRole(ui.RoleStatus, "Reply")` 返回 `ui.AccessInfo`（含 `aria-*` 对应的 `Checked`/`Selected`/`PosInSet` 等全量状态），`tt.UseScreenReader()` 模拟读屏后 `tt.Announcements()` 断言播报内容。嵌入的 web view 页面也在无障碍树里：VoiceOver/Orca 能进出页面（Windows 上 WebView2 把页面元素放在自己的子窗口里，Narrator 能就地找到 web view）。移动端 VoiceOver/TalkBack 同样覆盖（v0.10.0 release notes）。Bidi 与 emoji 依赖系统引擎回退，未发现独立文档专页，此点不计为已验证能力。

## 组件与平台能力清单

原生 UI 组件按 `docs/ui/README.md` 的目录共 13 组、65 个组件页（2026-12-05 按 v0.11.1 复核；11-25 时是约 64 个，v0.11 新增命令面板）：Actions（command-palette、button、link、menu-button、split-button、context-menu、toggle、segmented、toolbar）9 个；Choices（checkbox、switch、radio、select、slider、range-slider、stepper、rating）8 个；Text input 11 个（单/多行输入、number、decimal、search、combobox、autocomplete、token-field、editable-text、find-bar、rich-text-editor）；Code（code-editor、diff-viewer）；Markdown；日期与颜色（calendar、date-input、time-input、color-picker）；集合（list、table、tree、outline、grid-view——`List`/`Table` 只构建可见行）；容器（scroll、grid、split、collapsible、accordion、form、web-view）；导航（tabs、sidebar、breadcrumbs、history-buttons）；对话框（dialog、alert-dialog、popover、tooltip、toast）；状态（progress、spinner、meter、badge）；charts（无外观的 scales/axes/marks）；图像组（image、video、icon、avatar）。另有 motion/transitions/shaders/drawing 四大动画绘制机制。v0.11 在组件上的三处增量：新包 `ui/command` 提供命令面板 `command.Palette`，文档的说明是 "shows a searchable list of app commands over the window. It uses native UI, including in browsers, and needs no registry, background worker or extra dependency."；`ui.Table` 加了冻结列与列虚拟化——冻结列（`TableColumn.Frozen`）固定在表格开头、其余列在它下面横向滚动，`ListState.VirtualColumns` 让每行只构建可见的列及其两侧各半屏的列（前提是每列都有 `Width`）；富文本编辑器 `ui/richtext` 能读写 Markdown 表格，并把行按表格排布。

平台能力（`docs/README.md` 与 `docs/native.md` 的目录）：窗口与自定义标题栏、应用/上下文/Dock 菜单、托盘（Linux 需 libayatana-appindicator3）、对话框、通知、剪贴板（含监听与多表示）、拖放、全局快捷键、deep link、文件关联、最近文档、登录启动、开机单实例、Now Playing 与媒体键、系统强调色、电源与电池、网络状态、密钥串（Keychain / Android keystore）、文件监视、会话与 cookie、下载管理、打印权限。文档型应用有整篇 `documents.md`（自动保存、崩溃恢复、关闭前询问保存）。i18n 提供 ICU 消息目录、复数形式、类型化 Go/TS 函数与伪本地化测试。移动端（v0.10.0）追加 Haptics、SystemBars、Share、方向锁定、安全区、predictive back、Keychain/keystore 等（`docs/mobile/plugins.md`）。v0.11 又补了一批窗口与应用能力（发布说明的 "App and windows" 一节）：`WindowOptions.Position` 指定窗口位置，`Window.SetAspectRatio` 在用户缩放窗口时保持内容宽高比，`CornerRadius` 扩展到 macOS 的带标题窗口以及 Windows 10 与 Linux 的透明窗口，Windows 上多了任务栏缩略图工具栏 `Window.SetThumbBar`，`Application.SetOpenFileExtensions` 在运行时设定哪些文件会交给 `OnOpenFile`，`WasOpenedAtLogin` 判断应用是否由登录项启动；打包后的应用因 panic 退出时，panic 会写进 `PathLogs` 下的 `crash.log`。文档型应用的一批行为也在 v0.11 细化：另存为不再阻塞主线程，替换已有文件前先询问，恢复副本跟随改名后的文件，重新读取被外部改动的文件时保留用户在此期间输入的内容，取消退出时保留被丢弃的更改。文件监视在系统无法报告变化时可以改用轮询（`FileWatchOptions.Poll`）。

官方插件分两层。桌面/网页层 `docs/plugins.md` 列 13 个：fetch（Go 侧 HTTP，无 CORS）、websocket、sqlite（Zig 编译的 SQLite C 引擎，无 cgo）、watch、updater、terminal（Ghostty 的 libghostty-vt 终端模拟器）、glass（全平台 Liquid Glass + 滚动边缘 + 背景模糊）、game（固定步长游戏循环、相机、标准布局手柄）、loading（loading.dev 的 29 个加载动画）、sfsymbols（macOS 系统绘制 SF Symbols）、automation（NDJSON-over-Unix-socket 协议驱动运行中应用，附面向 agent 的 `mygo-automation` 命令行）、permissionflow（系统权限申请向导）、render（原生 UI 录制成带声音视频，GPU 绘帧 + 系统编码器）。移动层另有 13 个包：maps（MapKit/osmdroid）、location、imagepicker、camera、videoplayer、biometrics、sensors、push、purchases、preferences、background、permissionflow、sqlite（`docs/mobile/plugins.md`）。两份清单在 v0.11.1 下复核仍是 13 个加 13 个；v0.11 给其中两个加了能力：移动端的 camera 插件能读出取景框里的二维码（`Options.OnCode`，iOS 与 Android 都支持），`render` 插件可以多核绘帧（`Options.Workers`）。注意：任务简报称"14 个官方插件"，与 `docs/plugins.md` 的 13 个桌面/网页插件清单不符，原始材料为准。

### 图片查看、视频播放与音频

| 能力 | 是否自带 | 实现方式 |
|---|---|---|
| 图片显示 | 自带 `ui.Image` | PNG/JPEG/GIF/WebP/BMP 纯 Go 解码 + 自研 SVG 渲染 |
| 看图控件（缩放/平移） | 不自带 | 无交互式图片查看器；手势需用 `HandleInput` 的 `InputZoom`/`InputScroll` 自行组合 |
| 视频播放 | 自带 `ui.Video` | 系统媒体框架硬解 + 纯 Go GIF/APNG 解码器 |
| 音频播放 | 自带 `audio` 包 | Go 内混音，WAV/Ogg/MP3/FLAC/AAC/MP4 |
| WebView | 自带 | 窗口本身可为网页；原生 UI 内可嵌 `ui.WebView` |

**图片显示**：`ui.DecodeBitmap` 支持五种位图格式并按 EXIF 摆正，`ui.NewBitmap` 接 `image.Image`；位图常驻 GPU，大图缩小时用一次生成的减半 mipmap 防闪烁，`ReleasePixels()` 可释放 CPU 侧像素副本（`docs/ui/image.md`）。`Fit(ui.Contain/Cover/FillBox/ScaleDown)`、`ObjectPosition`、`Radius`、`Pixelated`（像素画整数倍缩放）一应俱全；SVG 渲染覆盖路径、渐变、clip、marker、文本、样式表与 `prefers-color-scheme` 深色自适应，不支持的特性可经 `Unsupported()` 列出降级提示。网络图有 `ui/netimage`（下载、按 HTTP 缓存头做内存与跨启动磁盘缓存、加载期间的过渡图，`MaxSide` 限制保留位图尺寸以防缩略图列表占满内存）。**但没有可缩放/平移的看图控件**——MEDIA_FACTS 清单的判断经复核属实：`docs/ui/image.md` 的 "zoom" 指像素密度处理，非交互缩放。

**视频播放**：`ui.Video` 是 `ui.VideoPlayer` 的视图外壳。系统路线 `ui/video` 用各平台媒体框架硬解：macOS AVFoundation（AVPlayer + VideoToolbox，NV12 CVPixelBuffer 经 IOSurface 零拷贝进 Metal）、Windows Media Foundation（IMFMediaEngine + DXVA，BGRA 纹理 GPU 内拷贝）、Linux GStreamer 1.x playbin（VA-API，NV12 直传 shader）、浏览器 video 元素（WebGL GPU 到 GPU 上传）；格式保证 H.264+AAC 的 MP4/MOV，HLS 在 macOS/Windows/浏览器可用，Linux 缺 GStreamer 时报 `video.ErrUnsupported`。纯 Go 路线 `ui.NewGIFDecoder`/`ui.NewAPNGDecoder` 全平台播动图（无声）——GIF 按浏览器规则叠帧与处置，10 ms 及以下的帧按 100 ms 显示；APNG 逐帧保留压缩态直至播放。自定义 `ui.VideoDecoder` 可接任何格式（文档给了 FFmpeg 自解码经 `UpdateYUV` 上屏的路径）。Player API：`Play/Pause/Seek/SetLoop/SetRate`（变速不变调）/`SetVolume/SetMuted/Position/Duration/Ready/Buffering`。调度按视频时钟走："a 24 fps video on a 120 Hz display draws 24 frames a second"（`docs/ui/video.md`）；不可见时静音视频暂停解码。文档连 Windows on Arm 的坑都写了：其 MPEG-4 读取器忽略轨道 edit list，带 B 帧的 H.264 会晚几帧，重要场景建议 `-x264-params bframes=0` 编码（示例预告片即如此）。

**音频播放**：`audio` 包在 Go 内完成解码与混音再送系统输出，全程无 cgo，含浏览器。短音效 `audio.DecodeSound(...).Play()` 可自叠加，长音频 `OpenStream` 边播边解（提前约 1 秒）；`Player` 提供 `SetSpeed`（变调重采样）、`SetPreservesPitch(true)`（WSOLA 时间伸缩，适合 0.5×–4× 语音，约占 1% 核）、`SetLoopRange`（游戏音乐"前奏一次 + 段落循环"）、5 ms 渐变防爆音。输出固定 48 kHz 立体声、默认提前约 40 ms（`LatencyInteractive`），音乐播放器可切 `LatencyPlayback`（约 250 ms）；后端为 macOS Audio Queue、Linux PulseAudio/ALSA、Windows WASAPI、浏览器 AudioWorklet。格式 WAV 内置，Ogg Vorbis/MP3/FLAC/AAC-LC/MP4+ALAC 按 import 注册（AAC 解码器 go-aac 为 LGPL，文档明确提示许可传染边界；HE-AAC 不支持）。媒体键与系统-now-playing：`mygo.NowPlaying.Control` 接入 macOS 控制中心、Windows 音量浮窗、Linux MPRIS（`docs/audio.md`）。示例 `examples/piano` 是合成器钢琴。v0.11 给 `audio` 包加了 WAV 写出与波形峰值读取（`ReadPeaks`），并让各解码器对损坏文件在已解码的采样之后报告读错误，不再 panic。

**WebView**：见第 5 章末段与第 9 章清单——原生 UI 中嵌入系统 webview、原生控件覆盖其上、按键按平台规则回传（macOS/Linux 由 WebKit 判定未处理键上交，Windows 用隔离 world 脚本探测）、`ScrollToContainer` 把滚轮交给外层原生滚动容器。缺口总结：四项全自带，唯独缺现成"看图器"；缩放平移需用 `HandleInput` 的 pinch/scroll 事件自己实现（`docs/ui/input.md` 给了 chart 缩放平移的完整代码）。

## 开发体验与工具链

前置要求：Go 1.27.3+（README 自述；docs/README.md 写 1.27 或更高）；web 前端项目另需 Bun（仅作开发工具，native UI 项目纯 Go 即可）；运行期网页窗口在 Linux 需 `libwebkit2gtk-4.1-0`、Windows 10 需 WebView2 Runtime（Windows 11 内置），原生 UI 窗口则两者都不需要——`mygo.WebViewAvailable()` 可探测并降级。

CLI 是一个 Go 程序，`go run github.com/egoist/mygo/cmd/mygo@latest` 或 npm 的 mygo-cli 均可，也可 `go install` 后用。命令表（`docs/cli.md`）：

| 命令 | 作用 |
|---|---|
| `mygo init [-template native]` | 创建项目；native 模板无前端无 Bun，自带视图测试 |
| `mygo dev` | 构建并运行，改 `.go` 自动重建重启；web 项目同时起 Vite、热更新页面与 `src/mygo.ts` |
| `mygo build [-platform …]` | 编译打包（含签名、dmg、安装器），`-upload` 发布更新；v0.11 起 `-version` 指定版本（如取自 git 标签）、`-max-size` 给编译产物设体积上限（超限则构建失败） |
| `mygo generate` | 生成 TypeScript 客户端（`mygo dev` 自动做） |
| `mygo keygen` | 生成更新签名密钥对 |
| `mygo doctor` / `mygo devices` | 检查开发机 / 列出模拟器与设备 |
| `mygo publish -platform ios/android` | 上传 .ipa 到 App Store Connect / .aab 到 Google Play |
| `mygo native build/new/add/check/call` | native modules 的构建与脚手架 |
| `mygo i18n check` / `mygo install-skills` / `mygo vet` / `mygo migrate-ui` | 目录校验 / 安装 agent 技能 / 生命周期检查 / 源码迁移 |

dev 循环：web 前端是 Vite 热更新（页面毫秒级），Go 改动触发应用重建重启；编译失败保持旧版本运行。native 模板的项目结构刻意极简（`docs/getting-started.md`）：`main.go`、`main_test.go`（视图测试）、`go.mod`（CLI 作为 Go tool 锁版本，`go tool mygo` 运行）、`mygo.json`、`resources/icon.png`；`mygo vet` 与 `mygo migrate-ui` 都是应用目录内直接可跑的命令。生产构建经 `mygo_noinspector` 标记剔除 Inspector 与 `ffi` 的下载器（连带省掉约 1.9 MB 的 net/http，architecture.md "Binary size" 一节）。调试双轨：网页窗口右键 Inspect 或 `win.Page().OpenDevTools()`；原生 UI 有内置 Inspector（`docs/ui/inspector.md`）——元素树、样式、盒模型、帧耗时面板，F12/`Alt+Cmd+I` 打开，`Shift+Cmd+C` 拾取元素，生产构建剔除。帧级诊断靠 `MYGO_FRAME_STATS`（第 5 章）。项目配置是 `mygo.config.ts`（或纯 JSON 的 `mygo.json`）：应用名、identifier、版本、updates 公钥与源、macos/windows/linux 平台段。macOS 上开发版是独立 app bundle（`My App Dev`，identifier 加 `.dev`），数据与权限与正式版隔离。移动端 dev 循环（v0.10.0）："a change of the Go code is back on screen in about two seconds"，iOS 上新可执行文件直接替换进已装应用、Android 直推库不重跑 Gradle，`mygo.KeepState(a)` 在重启后按字段恢复应用状态。v0.11 的移动端增量（发布说明的 "Mobile" 一节）：硬件键盘可以在 iOS 与 Android 的原生 UI 文本框里输入；Android 构建支持 JDK 17 到 25、可以在 Windows 上做、原生模块的 C 代码按 16 KB 页对齐链接；可以只构建部分 ABI（`android.abis`）、给 Android 应用单独的包名（`android.identifier`）。

## 测试体系

四层结构。第一层是核心创新——**无窗口视图测试**：`ui.NewTester` 在内存里渲染帧，速度等同单元测试（`docs/ui/testing.md`）：

```go
func TestCounter(t *testing.T) {
    tt := ui.NewTester(app.view, 320, 240)
    if err := tt.Click("Increment"); err != nil { t.Fatal(err) }
    if app.n != 1 || !tt.HasText("1") { t.Errorf(...) }
}
```

指针（Click/RightClick/DragFiles/笔与触控压力）、键盘（Key/Type/Compose 模拟 IME）、菜单（RightClick + `ChooseMenuItem("Move to", "Archive")`，对系统菜单与窗口内绘菜单同样生效）、窗口环境（`SetDark`/`SetPreferences`/`SetDirection` RTL/`SetScale`）全可注入。**时间可控**是亮点：测试器自带停止的时钟，`tt.Advance(d)` 推进并按时刻运行到期帧——动画、双击判定、光标闪烁全部确定性复现，"never sleep to let something happen, advance the clock"；v0.11 起还可以用 `TesterOptions.Now` 把测试器的时钟设定在一个给定时刻。

第二层是无障碍断言：`tt.AccessByRole(ui.RoleButton, "…")` 检查 role/name/value/states 是否真到达 AT 树，`tt.AccessAll()` 全树遍历可断言"没有无名按钮"；`tt.Announcements()` 断言 live region 播报。第三层是快照：`tt.Image()` 返回末帧图像，`ui.Render` 可在任意 scale 离屏渲染（Asuka 对比文档也特别提到 MyGo 的 headless 渲染能力是其独有优势）。第四层是端到端：automation 插件让外部进程（测试框架或 AI agent）经 Unix socket 用 NDJSON 协议列窗口、按 label/Key 找元素、发输入、选菜单、截图、等帧稳定，官方提供 `mygo-automation` CLI；用 build tag `e2e` 隔离出发布产物。仓库 CI（architecture.md "Releasing"）在三个平台对每次 main 分支推送跑含 GUI 在内的完整测试，发布 tag 不重跑测试、只要求"tag 一个 CI 已通过的提交"；测试前用 `go run ./internal/prefetch` 把插件原生库与 NSIS 预下载进 Actions 缓存，保证测试不依赖网络。

## 打包、分发与更新

产物形态（`docs/distribution.md`）：macOS 出签名 `.app` + 拖拽式 DMG（universal 支持）；Windows 出带图标/版本资源/清单（per-monitor DPI）的 exe + NSIS 用户级安装器（装到 `%LOCALAPPDATA%\Programs`，无需管理员，注册 URL scheme 与文件关联，末页可选运行与桌面快捷方式）；Linux 出可执行 + desktop entry + 图标 + deb/RPM/PKGBUILD + 带 `install.sh` 的用户级安装包（装 `~/.local`，自更新可用；deb/RPM 装 `/opt` 则交给包管理器更新）。桌面端无 cgo，任意机器交叉编译 `-platform darwin/universal,windows/amd64,linux/arm64,…`；Windows 安装器制作需装 NSIS。macOS 的签名原先只能在 Mac 上做，v0.11 起可以用配置项 `macos.signCommand` 指定自己的签名命令，`mygo build` 会在任何系统上运行它；文档的例子是在 Linux 的 CI 上用 rcodesign 签名、公证并把票据装订进应用（`docs/distribution.md` 的 "Signing off a Mac" 一节）。仍然离不开 macOS 的只剩 DMG 的制作，以及默认的 `codesign`。安装器的默认位置没变；v0.11 起若用户选了一个已有其他文件的目录（如 `D:\Tools`），安装器会为应用单建一个文件夹，因为卸载时会把应用的文件夹整个删除。

签名与公证走配置声明：`macos.signingIdentity` + `notarize.keychainProfile`，`mygo build` 以 hardened runtime 签名、提交 Apple 公证、把票据钉进 app 与 DMG。商店上架：iOS/Android 经 `mygo publish` 直达 App Store Connect 与 Google Play 指定轨道（`docs/mobile/building.md`）；桌面三平台未见商店直发流程，此为缺口。

自动更新是亮点工程（`docs/updates.md`）：`mygo keygen` 生成密钥对，公钥进配置并编译进应用；`mygo build` 用私钥给每平台产出归档 + `update-<os>-<arch>.json` 清单 + **对最近 3 个版本的 bsdiff 差量包**（对比 Published 归档，逐文件"未变复制、已变 bsdiff 补丁"，macOS 公证票据整文件保留；差量不比全量小就丢弃）。发布目标：GitHub Releases（`-upload` 上传草稿 release）、S3/R2（凭据走 AWS 环境变量，清单 `Cache-Control: no-cache`）、自建 HTTPS 目录。应用内 `mygo.Updater.Check/Install`：下载→验签→替换自身（macOS 退出后换 bundle 保 Dock 图标，Windows/Linux 按 `.mygo-files` 清单清理旧文件），差量失败自动回退全量；校验包括每文件 SHA-256、解包限制在应用目录内、重定向仅限 HTTPS 不超十跳；v0.11 又加了一条解包总量不超过 8 GB 的上限，超限即中止更新，并允许用 `mygo.Updater.SetHTTPClient` 换掉更新器使用的 HTTP 客户端。prerelease 渠道（`SetPrereleases(true)`）与自定义源（`SetSource`，带用户 token 拉私有清单）都有。updater 插件复刻 Sparkle 更新窗口（后台检查、展示 release notes、安装/跳过/稍后），另有 GitHub Actions 工作流推 tag 即构建签名公证三平台并发布。边界也交代清楚：应用必须可写自己的安装目录才能自更新（macOS /Applications、Windows 用户级安装、Linux 用户目录），包管理器装的（如 /opt 的 deb）`Enabled` 返回 false，更新交还包管理器；发布到自建服务器时要"清单最后上传"，避免应用读到指向缺失文件的清单。Android 网页窗口还有协议适配：自定义 scheme 改为 `https://<scheme>.localhost` 提供服务，表单 POST 到自定义 scheme 会丢 body，需改用 fetch 或绑定方法（`docs/mobile/README.md`）。

## 性能

官方数据两组，均为 MyGo 作者自测（利益相关方，注明）。第一组，`docs/ui/performance.md`：2026-10-08，Apple M5 / macOS arm64 / Go 1.27.1，`CGO_ENABLED=0 GOMAXPROCS=1`，六次采样取中位数（CPU 渲染、`ui.Tester` 稳态帧）：

| 场景 | 每帧耗时 | 每帧分配次数 |
|---|---:|---:|
| 1,000 个静态 label | 397 µs | 0 |
| 百万行 List 的可见行 | 14.5 µs | 20 |
| Diff 视图无变更 | 389 µs | 2 |
| 50 KB Markdown 整篇 | 1.3 ms | 353 |
| 同篇流式（每帧 16 字节） | 0.8 ms | 350 |

同一文档 2026-11-09 补测整窗帧成本（M5、忙碌机器）：Scroll 里 3,000 行改一个 label 11 ms，但同样 3,000 行放进 `List` 只要 0.2 ms；按钮悬停 0.3 ms；在上方输入框打一个字母 17 ms（两个构建 pass）。1,000 label 视图保温后驻留 Go 堆约 2.50 MB。v0.11.0 的发布说明另有一条排版性能修复，只给了一个对照数字：macOS 上 Core Text 给超长的从左到右段落断行不再随长度平方级变慢，"a 1 MiB paragraph used to take a minute"。

第二组，跨框架基准 `benchmarks/results.json`（**MyGo 作者测量**，2026-11-05，Mac17,3 / Apple M5 / macOS 27.0，mygo 0.7.4、egui 0.37.0、gpui 0.2.2、gpui-fast 0.1.13，5 轮取中位数，外部 proc_pid_rusage 口径）：

| 指标（中位数） | mygo | egui | gpui | gpui-fast |
|---|---:|---:|---:|---:|
| 二进制体积 | 9.3 MB | 8.3 MB | 3.5 MB | 6.0 MB |
| counter 启动 | 173 ms | 163 ms | 157 ms | 163 ms |
| counter 空闲内存 | 32.5 MB | 55.7 MB | 32.2 MB | 33.0 MB |
| counter 空闲 CPU (ms/s) | 0.085 | 0.073 | 4.179 | 0.126 |
| list 场景 CPU/帧 (ms) | 2.71 | 2.13 | 2.54 | 1.46 |
| grid 场景 CPU/帧 (ms) | 5.71 | 5.43 | 13.89 | 5.76 |
| document 场景 CPU/帧 (ms) | 4.92 | 6.04 | 3.03 | 3.04 |

最突出的数字是空闲 CPU：GPUI 4.18 ms/s 对 mygo 0.085 ms/s，印证其"settled 窗口不请求帧、display link 暂停、调度器睡眠"的设计（architecture.md 称 counter 空闲约占 0.005% 核）。内存面：architecture.md 自述 hello-world 约 7 MB 二进制 / macOS 约 35 MB 物理（含 WKWebView 进程则约 62 MB）；原生 UI 小窗空闲 44 MB；Linux counter 65–67 MB（不含 Mesa 的 122–155 MB）。NSGo 仓库 benchmark（**NSGo 作者测量**，Apple M1 Max，2026-11-10，mygo v0.8.3）给出另一组口径：counter 启动 mygo 397.4 ms / NSGo 285.1 ms / NSH 323.9 ms；counter 内存 mygo 30.4 MB / NSGo 23.8 MB / NSH 20.3 MB；二进制 mygo 9.8 MB / NSGo 7.5 MB / NSH 31.5 MB；quotes 场景 CPU mygo 42.5 ms/s、fps 120。两组第三方/官方数字方向一致：MyGo 空闲成本与内存处于第一梯队，启动在 M5 上 173 ms 但在 M1 Max 口径下偏慢（397 ms，两组机器与版本不同，不可直接互比）。其架构性能特征：按需绘制 + 脏区重绘 + atlas 复用决定了"静态界面近乎零成本"，而每帧全量重建视图意味着超大平面树（数千元素不进虚拟化 List）是已知短板，官方自己用 11 ms vs 0.2 ms 的对比承认了这一点。

## 生态与社区

官方周边：`mygo-music`（作者自己的插件化音乐播放器，1,542 star）、mygo-cloudmusic（第三方网易云原生客户端，814）、gorex（Rex 终端克隆，365）、godraw（无限画布，262）、uma（Umami 菜单栏应用，45）、2048、mygo-music-youtube-music（49）等（`gh api` 检索，2026-11-25）；mygo-showcase 汇总展示站（mygo.run/showcase）。NSGo（另一作者团队）把 MyGo 当作上游之一：NOTICE 记录了 `cmd/nsgo/dsstore.go`、`base/terminal` 的 vt/pty/mirror、permissionflow 的 macOS 权限向导移植、Ebitengine Kage shader 编译器"as MyGo, forked"四类代码复用（MIT 许可下署名保留），并在其基准中把 MyGo 作为常驻对比对象。

面向开发者：文档有完整简体中文翻译（`docs-zh/`，含 TRANSLATION.txt，docs-zh/README.md 开篇即中文版全文）；`mygo install-skills` 向项目 `.agents/skills/` 安装 `mygo-maintenance` agent 技能（元素生命周期等维护指南，`mygo init` 新项目自带）；website 源码含 `llms.ts`（生成 llms.txt 供 AI 阅读）；architecture.md 明确写给贡献者。插件二方生态已有第三方痕迹（NOTICE 引用了社区项目 mygo-layout-audit、limu 的 limumygo 适配器）。社区渠道：仓库 Issues（336 个开放，2026-12-05）为主，未见 Discussions（has_discussions=false）；赞助经 mygo.egoist.dev/sponsors，README 首页挂 OpenUptime 赞助横幅。对比之下 iced 的 crates.io 下载量（累计 3,494,179）体现的是四年积累，而 MyGo 两个多月 npm 32,253 次/30 天下载 + 7,558 star 的冷启动速度在 Go GUI 项目中几乎没有先例（2026-12-05 的数字，11-25 时是 28,248 次与 6,814 star；我基于本地数据对比的判断）。参与面也在变宽：v0.11.0 一个版本就有 55 人提交，发布说明的 New Contributors 一节列了 23 个首次贡献的账号。

## 版本演进与 API 稳定性

发布节奏（releases.json，86 个，2026-12-05）：

| 版本 | 日期 | 要点 |
|---|---|---|
| v0.1.1 | 2026-09-27 | 首个发布（仓库创建次日） |
| v0.3.0 | 2026-10-08 | **对 `ui` 应用 breaking**："makes native UI controls safe to rebuild"，元素存储复用不再静默错绑 |
| v0.4.0 | 2026-10-10 | AlertDialog Escape 语义、构建文件名带架构、无绑定应用不再生成空客户端 |
| v0.5.0 | 2026-10-14 | 控件构造返回前写回指针；`App.Locale` 返回应用显示语言而非用户首选 |
| v0.7.0–0.7.4 | 2026-10-27–11-01 | 高频修补 |
| v0.8.x | 2026-11-06/07 | 另有 native-sqlitecore（11-08）独立发布 |
| v0.9.0 | 2026-11-11 | native modules（实验性），官方声明"The API may change in breaking ways before it is stable" |
| v0.10.0 | 2026-11-17 | iOS/Android 全面落地；行为变化（三击选段、弹层限高、Windows 触屏滚动、Linux 托盘 ID、bfcache 事件）但"无 Go API breaking" |
| v0.11.0 | 2026-12-01 | 441 次提交、55 人参与：类型化流 `Source[T]`、IPC 中间件、下载控制、页面驱动窗口、元素身份机制重做、命令面板、多核渲染、macOS 长段落排版修复；带一组不兼容改动（见下） |
| v0.11.1 | 2026-12-02 | 修复版：Markdown 表格里的竖线与反斜杠、富文本的表格与列表、编辑器的缩进检测、一个视频测试的竞态；新增 `FlyoutOptions.BackgroundColor` |

两个多月 86 个 release（首个发布 2026-09-27 到 v0.11.1 的 66 天里发版约 1.3 个/天；v0.10.0 到 v0.11.0 只隔 14 天）说明迭代极快。API 稳定性政策没有成文文档，从证据看是**事实上的"0.x 快速演进、逐 release 列明 breaking 与迁移法"**：v0.2.13 一处 breaking（`OpenURL` 加参）在 v0.2.14 被回退改为新增 `OpenURLThen`，v0.3.0/0.4.0/0.5.0 的 release notes 都带迁移代码示例，工具链配套 `mygo migrate-ui`（源码迁移）与 `mygo vet`（生命周期检查），`docs/ui/migration.md` 专篇。v0.11.0 沿用了这个做法：发布说明里有 "Breaking changes" 一节，按 Go API、原生 UI 行为、应用与网页、TypeScript、CLI、插件分组，原生 UI 的迁移写在 `docs/ui/migration.md` 的 v0.11 一节。其中会影响现有应用的有四条：没有焦点的列表选中行变灰（见布局与样式一节）；`Element.Key` 的时序（见状态管理一节）；Windows 上的网页不再响应 Ctrl 加滚轮或 Ctrl 加加减号的缩放，要开 `PageOptions.ZoomControl`（文档的理由是界面由自家网页构成的应用，应当把页面保持在它排版时的大小，而不是让用户像在浏览器里那样缩放）；`render` 插件的 `Composition.View` 在多个 goroutine 上并发执行，不能在其中修改共享状态，设 `Options.Workers: 1` 回到旧行为。实验性区域明确圈定：native modules、`ffi`，以及 v0.10.0 的移动端。已知缺口：桌面商店直发（Mac App Store/Microsoft Store/Flathub）未见于文档（NSGo 的对比文档也以"stores"作为差异点提及自身）；桌面端更新依赖应用可写安装目录。0.1.0 之前的历史无公开材料，仓库创建即 v0.1.1。

## 与相关框架的对比

同组九框架对照（mygo 数据见前；Asuka/NSGo/egui/GPUI 系来自本地克隆与 registries；iced 关键数据来自任务给定与 `clone-iced`/`iced` 数据目录，2026-11-25 采集）：

| 维度 | mygo | Asuka | NSGo | iced | egui | GPUI | gpuikit / GPUI Kit |
|---|---|---|---|---|---|---|---|
| 语言 | Go | Asuka 自有语言 | Go（TSX 可选） | Rust | Rust | Rust | Rust |
| 渲染 | 自绘 GPU（Metal/D3D11/GL/WebGL2）或系统 webview，可混用 | 平台原生控件 | 平台原生控件 | 自绘（wgpu / vello_cpu，renderer-agnostic） | 自绘（epaint，wgpu/glow） | 自绘（自有 GPU 栈） | 基于 GPUI 自绘 |
| 原生控件 | 否（webview 除外） | 是 | 是 | 否 | 否 | 否 | 否 |
| 平台覆盖 | 桌面×3 + 浏览器 + iOS/Android | 桌面×3 + 移动 + web | iOS/Android/桌面/web | 桌面 + web（wasm） | 桌面 + web | 桌面（Zed 生态，平台 crate 在扩展） | 随 GPUI |
| 图片/视频/音频 | 全自带（含 WebView） | 全自带（含 WebView） | 全自带（含 WebView） | 仅图片（自带 `image::Viewer` 缩放平移）；视频/音频/WebView 无 | 仅图片 | 仅图片 | 图片（转发 GPUI）；Kit 有语音输入与实验性 Wry WebView |
| 更新模型 | 每帧重建视图（immediate 系） | 组件跑一次，binding 细粒度更新 | signals 细粒度 | Elm 架构（Model/Update/View） | immediate | retained + Entity | retained（GPUI） |
| 包体（macOS 参考值） | 9.3–9.8 MB | — | 7.5 MB | — | 8.3 MB | 3.5 MB | 14.3 MB（GPUI Kit 基准包） |
| 成熟度 | 2 个多月 / 86 release / 0.x | 实验性（320 star） | 早期（NSH 的 Go 移植） | 6 年+ / 32,121 star / 0.14.0 | 6 年+ / crates.io 累计 33,189,114 下载 | Zed 生产使用 | 组件库层，早期 |
| 适用场景 | Go 桌面工具、网页+自绘混用 | 跨端原生观感、自有语言 | 跨端原生观感的 Go 方案 | Rust 即时/Elm 桌面应用 | Rust 工具/调试 UI | Zed 系编辑器类 | GPUI 上要组件库 |

跨框架基准数据两处，测试方利益都需声明：mygo 仓库基准（mygo 作者测，Apple M5，第 13 章表）显示 mygo 对 egui/gpui/gpui-fast 的空闲 CPU 与内存优势明显、包体居中；NSGo 基准（NSGo 作者测，Apple M1 Max）显示 NSGo 启动与内存优于 mygo。两组都非中立第三方，仅可作量级参考。媒体能力差异的细节：九框架中只有 iced 自带可缩放平移看图控件（`widget/src/image/viewer.rs`，缩放范围 0.25–10 倍、步长 0.10）；视频与音频同为"四家自带"（mygo、Asuka、NSH、NSGo），其中 NSGo 的 `audio` 包是对 NSH 0.5.0 音频设计的移植（`core.Sound`/`core.AudioPlayer`，`docs/architecture/audio.md`），而 mygo 的 `audio` 包是原创实现且连浏览器都有 AudioWorklet 后端。

文字分析：**与 iced** 是"Go 新锐 vs Rust 老将"的镜像——iced 六年打磨、Elm 架构、crates.io 350 万下载证明的稳定预期，对应 mygo 两个多月 86 个 release 的高风险高速度；媒体能力上 mygo 四项全自带，iced 只有图片且其 `image::Viewer` 是九框架唯一现成看图控件。**与 egui**：同属 immediate 思想，egui 纯 Rust、无音视频无 WebView、生态靠第三方（lumina-video 等），mygo 把 WebView、视频、音频、更新全部收进官方。**与 GPUI/gpuikit/GPUI Kit**：GPUI 为 Zed 而生、包体最小但空闲 CPU 高（4.18 ms/s，mygo 作者基准），组件生态要靠 Kit 补；mygo 的组件面（65 个组件，含 v0.11 的命令面板、代码编辑器与 diff 查看器）开箱即全。**与 Asuka/NSGo**（同组中另外两个"Go/跨端"方案）：核心分歧是绘制归属——mygo 自绘统一观感 + webview 补文档场景，Asuka/NSGo 用平台原生控件换"像本地应用"；NSGo 作者在 `docs/public/en/comparison.md` 的建议是"要跨手机、要原生文本/无障碍选 NSGo，要桌面统一观感、typed IPC 与签名差量更新选 MyGo"。Asuka 的 `docs/mygo.md` 仍写 MyGo 手机"coming soon"，已被 v0.10.0 超越，该说法过时。**与 Wails/Tauri/Flutter**（无本地材料，仅定位对比、数据未核实）：Wails 与 mygo 的网页窗口路线同构但只有 webview 一条腿；Tauri 同为系统 webview 路线（Rust 侧）；Flutter 是自绘全能但非 Go、不产系统观感。mygo 的差异化恰在"两条腿都能走且能混用"。

## 风险、局限与适用建议

风险清单（按严重度）：

1. **API 不稳定**：0.x 阶段两个多月内至少 6 个 release 含 breaking（v0.2.13/0.3.0/0.4.0/0.5.0/0.9.0/0.11.0），官方对 native modules 直接声明可能在任何 release 破坏性变更。生产依赖要锁版本并预留迁移成本。
2. **总线因子低**：贡献集中在 egoist（1,047 次）与 pseudoyu（156 次），pseudoyu 仍是近期高频提交者，但架构级决策高度依赖作者；登录名 claude 的 92 次提交也提示大量 AI 辅助产出，长期维护节奏未经验证。
3. **移动端与 native modules 太新**：2026-11-11/17 才落地，v0.11 又补了一批（硬件键盘、二维码扫描、Windows 上构建 Android），但落地至今不满两个月，无第三方生产案例可考。
4. **自绘 UI 的固有代价**：无平台原生控件，观感统一但"不像本地应用"；无障碍、IME、触屏等系统行为全靠自建（虽覆盖广，但与平台原生路径的差距需在目标平台上实测——此为我的推断，材料只给了实现声明）。
5. **每帧重建的性能天花板**：超大非虚拟化平面树每帧成本线性增长（官方数据 3,000 行 11 ms/帧）。
6. **Linux 运行时依赖分裂**：网页窗口要 WebKitGTK（且 DMA-BUF 渲染默认关闭）、托盘要 ayatana、视频要 GStreamer 插件、GPU 缺失退 CPU 渲染，发行版矩阵测试成本高。

适合：Go 技术栈的桌面工具/启动器/面板/终端/音乐播放器类应用（作者系产品已验证这些形态）；要"文档区网页 + 工具区自绘"混合界面的产品；需要签名、公证、差量更新、多格式打包全流程一键化的独立开发者；想要无窗口视图测试与 agent 驱动 E2E 的团队。不适合：API 稳定性是硬约束的长期项目（选 iced 或等 mygo 1.0）；以平台原生观感为硬需求（选 Asuka/NSGo，或各平台原生栈）；Rust 团队（同能力位选 egui/GPUI 系）；主要战场在手机且不写 Go 的团队（Flutter/原生，数据未核实）。选型建议：若产品是"桌面工具 + 可能的手机延伸"，mygo 目前是 Go 里工程化完成度最高的单一选择；先用 `mygo init -template native` 的视图测试跑通核心交互原型，再评估 breaking-change 承受力。

## 参考资料与核实说明

数据采集时间：2026-11-25。本地材料（均只读使用）：

- 克隆仓库：`C:\Users\zhc\AppData\Local\Temp\gui-research-data\clone-mygo\`——`README.md`、`docs/README.md`、`docs/getting-started.md`、`docs/bindings.md`、`docs/audio.md`、`docs/updates.md`、`docs/distribution.md`、`docs/native-modules.md`、`docs/plugins.md`、`docs/plugins/`（13 篇）、`docs/mobile/`（4 篇）、`docs/ui/`（README、layout、rendering、views、image、video、web-view、input、testing、performance、inspector、browsers、styling、text、motion、accessibility）、`docs/architecture.md`、`benchmarks/README.md`、`benchmarks/results.json`、`examples/`（41 个目录）、`docs-zh/`
- GitHub API JSON：`C:\Users\zhc\AppData\Local\Temp\gui-research-data\mygo\`（meta.json、releases.json、tags.json、contributors.json、languages.json、commits.json）
- npm：`C:\Users\zhc\AppData\Local\Temp\gui-research-data\registries\npm-mygo-cli.json`
- 对照：`clone-asuka\docs\mygo.md`、`clone-nsgo\NOTICE`、`clone-nsgo\benchmark\README.md`、`clone-nsgo\benchmark\results\darwin.json`、`clone-nsgo\docs\public\en\comparison.md`、`clone-iced`（README 及任务给定速查）
- 在线检索（GET）：`gh api users/egoist`、`gh api users/pseudoyu`、`gh api search/repositories?q=user:egoist…`
- 媒体能力骨架：`C:\Users\zhc\AppData\Local\Temp\gui-research-scripts\MEDIA_FACTS.md`（经回读 `docs/ui/image.md`、`docs/ui/video.md`、`docs/audio.md`、`docs/ui/web-view.md` 复核）

2026-12-05 刷新（只读使用，未构建、未运行任何 MyGo 程序）：

- `gh api` 重新拉取仓库元数据、语言构成、标签、贡献者、最近提交与全部 release；npm 下载量直接取自 npm 的下载量接口（包名 `mygo-cli`，统计区间 2026-11-05 至 2026-12-04）。
- 把 v0.11.1 标签浅克隆到 `/tmp/gui-research-2026-12-05/clones/mygo-v0.11.1/`（临时目录），读了 v0.11.0 与 v0.11.1 的发布说明，以及 `README.md`、`docs/architecture.md`、`docs/bindings.md`、`docs/windows.md`、`docs/distribution.md`、`docs/updates.md`、`docs/cli.md`、`docs/ui/README.md`、`docs/ui/migration.md`、`docs/ui/performance.md`、`docs/plugins.md`、`docs/mobile/plugins.md` 中与本文有关的部分。
- 文中标 * 的数字、版本演进表里的 v0.11 两行，以及各处注明"v0.11"的说法来自这次刷新；其余源码级描述仍是 2026-11-25 对 v0.10.0 时代代码的调研。

未能核实 / 存疑事项：

- npm mygo-cli 近 30 天下载：2026-11-25 引用的 28,248 来自任务简报，当时未能独立复验；2026-12-05 已直接取自 npm 的下载量接口（32,253）。
- v0.11.0 发布说明里的"441 commits from 55 people"与 macOS 长段落排版修复均为官方自述，本文未复测。
- 2026-12-05 的刷新只核对了上面列出的文档；`docs/ui/` 下其余页面与 v0.11.0 的 441 次提交没有逐项复核，v0.11 新增的功能（类型化流、中间件、下载控制等）也都没有运行验证。
- MyGo 官网域名两个（mygo.run 与 mygo.egoist.dev）并存于材料，主域名归属未核实。
- architecture.md 声称的无障碍/IME 细节均为官方文档自述，本文未做运行时实测。
- NSGo/mygo 两组基准的机器与版本不同，且双方均为利益相关方，绝对值不可跨表比较。
- egui 累计下载 33,189,114 转引自任务简报的 registries 数据汇总，未逐项重算。
- Wails/Tauri/Flutter 仅作定位对比，其任何数据均未核实。
- v0.7.0 与 0.6.x 的 release 正文未逐篇细读（仅扫描 breaking 关键词）。
