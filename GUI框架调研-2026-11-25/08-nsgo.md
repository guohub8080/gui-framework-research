# NSGo：把 NSH 的原生 UI 设计移植到 Go

> 本文为 GUI 框架调研系列第 08 篇（同目录另有 01~07、09 各篇）。数据采集于 2026-11-25，全部事实来自本地克隆仓库 `clone-nsgo`（nsgo-dev/nsgo）与 GitHub API JSON，出处见文末。

## 一页看懂

NSGo 自我定位的原文（`README.md`）是："A cross-platform native UI engine with a Go backend: app logic, the reactive graph and layout run in Go, and each platform draws with its own native UI." 即：应用逻辑、响应式图与布局跑在 Go 里，各平台用它自己的原生控件绘制。它与 Longbridge 的 Rust 框架 NSH 的关系写在同一行："It follows the design of Native Shell (NSH), for teams that want NSH's model without writing Rust."——为想要 NSH 模型但不想写 Rust 的团队做的 Go 移植。

它最独特的三件事：其一，**一台 Mac 构建所有目标**——macOS、iOS（含 App Clips）、tvOS、watchOS、Android、Windows、Linux、Web 全部用 Go 编译，只额外要 Xcode 与 x86_64 Android 模拟器的一个 NDK clang，不需要 Android SDK、JDK、GTK 或 Windows 工具链（`README.md`"Highlights"）；其二，**Go 引擎 + 原生视图**——引擎 goroutine 持有响应式图与布局，每次 commit 产出一批挂载项，薄平台后端把项应用到原生视图（`ARCHITECTURE.md`）；其三，**TSX 签名沙箱包**——像 NSH 一样用 TSX 写应用，经 goja（纯 Go JS 引擎）运行，热更新保留状态，以 Ed25519 签名的 `.nsgopkg` 包分发并被能力沙箱约束。

成熟度：项目自述"NSGo is early, and its API is not stable yet"（`README.md`）。仓库创建于 2026-10-21，35 天后发到 v0.3.0（2026-11-23），迭代极快但历史极短。最适合：想用 Go 做跨手机/桌面/TV/手表/网页/小程序的团队，且接受 API 变动；最不适合：需要稳定 API、生产级社区支持，或只需要单一桌面平台精细控制的项目。

| 关键数据 | 值 |
| --- | --- |
| 语言 | Go 92.07%、Java 5.95%、JS 0.68%、TS 0.44%、Swift 0.26%（languages.json，按字节） |
| 许可证 | LICENSE 为 Apache-2.0（README 徽章）；meta.json 检出为 "Other/NOASSERTION"，因 NOTICE 附加条款 |
| 创建时间 | 2026-10-21（原 oneo-me 名下，后转移至 nsgo-dev） |
| 最新版本 | v0.3.0（2026-11-23），共 3 个 release |
| Star / Fork | 751 / 49（meta.json，2026-11-25） |
| 平台 | macOS、iOS+App Clips、tvOS、watchOS、Android、Windows、Linux、Web、HarmonyOS（Preview）、微信/QQ/支付宝/抖音小程序（Experimental） |
| 渲染方式 | 各平台原生视图（AppKit/UIKit/Android Views/Direct2D/GTK4/DOM 等），非自绘 |
| 数据日期 | 2026-11-25 |

## 项目档案

| 项目 | 值 |
| --- | --- |
| 仓库 | github.com/nsgo-dev/nsgo（仅此一个仓库；曾以 oneo-me/nsgo 存在，任务简报已核实为同一仓库转移） |
| 作者/组织 | oneo-me（个人，显示名 ONEO，自述"Indie Developer"，博客 oneo.me，账号创建于 2014-06-17）；nsgo-dev 组织创建于 2026-11-12，含 8 个公开仓库：nsgo、goja（其 fork）、game、nsgo-media、nsgo-website、nsgo-icons-kubai、nsgo-icons-flags、nsgo-pet |
| 官网 | nsgo.dev（含文档、在线 gallery、llms.txt） |
| 许可证 | Apache-2.0（LICENSE；GitHub API 检出 NOASSERTION，见第 18 章说明） |
| 创建时间 | 2026-10-21T13:55:59Z |
| 语言构成 | 见第 1 章表；仓库体积 119,896 KB |
| Star/Fork/Watch | 751 / 49 / 751（watchers），订阅者 4 |
| Open issue+PR | 270（meta.json）；撰稿当日复核为 277，逐页统计约 258 个 issue + 19 个 PR |
| 发布版本 | 3 个：v0.1.0（11-16）、v0.2.0（11-19）、v0.3.0（11-23），均非预发布 |
| 贡献者 | 17 人；houko 2338、oneo-me 540、iFwu 30、Heyana 14、J4ck1e2000 9（commits 数，contributors.json） |
| 是否单人项目 | 事实上一由两人主导：houko 与 oneo-me 合计 2878/2967 次提交（约 97%）；houko 显示名"小莫"，自述在东京的全栈工程师 |

时间线（全部有据）：

- 2026-10-21：仓库创建（创建者当时账号为 oneo-me）。
- 2026-11-03：gallery 自行设计，"Primitives and Components as groups of their own and no search"（`docs/architecture/nsh.md`）。
- 2026-11-08：决定"走自己的路"，Go 代码视为可信原生代码、只有 TSX 沙箱化；goja 定为 TSX 引擎（`nsh.md`、`tsx.md`，两处均注明 "decided by the user"）。
- 2026-11-10：三平台基准数据落盘（`benchmark/results/`）；更新器路线决定（采用 Sparkle/WinSparkle 而非 NSH 的自替换，`nsh.md`）。
- 2026-11-12：nsgo-dev 组织创建。
- 2026-11-16：v0.1.0 发布，首个 release。
- 2026-11-19：v0.2.0 发布，新增 HarmonyOS 预览目标（#79）、StoreKit 2 内购（#353）等。
- 2026-11-23：v0.3.0 发布，音频覆盖全部桌面与手机、`nsgo publish` 上架、终端后端等。
- 2026-11-25：最新提交（最近 100 条提交中 houko 43 条、oneo-me 39 条，commits.json）。

## 背景与动机

动机写在 README 的副标题与 NOTICE 里。README 明确目标用户："for teams that want NSH's model without writing Rust"——NSH（Longbridge 的 Native Shell）验证了"Go/Rust 引擎 + 平台原生视图"的路线，但其核心是 Rust；NSGo 把这套设计整体搬到 Go，让 Go 团队不用跨语言。`NOTICE` 第一段逐字声明了渊源与界限："NSGo is a Go port of Native Shell (NSH) … Copyright 2026 Longbridge … NSGo is not affiliated with, or endorsed by, Longbridge."，并说明移植方式："The Go packages ported from NSH are modified: Rust is translated into Go, names follow Go conventions, and behavior differs where ARCHITECTURE.md records it."——移植设计而非逐行抄码，行为差异记录在 ARCHITECTURE.md。

作者背景（只陈述账号可核实事实）：oneo-me（ONEO）是独立开发者，GitHub 资料自述"INFJ · Indie Developer · Powered by AI and caffeine."，拥有 41 个公开仓库；主要贡献者 houko（小莫）自述"FullStack Engineer In Tokyo"。两人之外的 15 位贡献者提交合计不足 90 次。2026-11-12 成立 nsgo-dev 组织，把仓库、goja fork、game、nsgo-media 等收拢到组织名下，README 也换用组织徽章。

移植纪律写在给贡献者与编码智能体的 `AGENTS.md`"Principles"里，可视为该项目的设计宣言：把 NSH 检出当作只读参考（"Treat NSH's checkout beside the repository … as read-only reference. Never edit, commit or vendor it."，固定在最新 release tag 而非 main）；默认保留 NSH 的行为与命名，偏离必须"record why in the owning subject"；测试必须是 NSGo 自己的，"no test reads NSH's checkout, runs NSH's apps or cases"；"Never hand-write C"——系统 API 一律走 purego 或 `syscall`，cgo 只在 Go 自身要求的链接场景（iOS、x86_64 Android）出现；Swift 只允许出现在三处没有 Go 通道的 Apple API（小组件扩展、watchOS 的 SwiftUI 宿主、StoreKit 2 库）；Android 的 `classes.dex`/`classes.jar` 预编译提交并由维护者机器人重建；"Mark unimplemented designs as goals or open questions; never document them as existing behavior"——这条让文档与实现的边界保持诚实；以及两条产品级原则："Use native views, at MyGo's quality"与"Build the web as a desktop app, not a web page"（Web 目标要像桌面应用而非网站，按钮上不许出现手型光标之类网站习气）。

要解决的问题，README"Highlights"可归纳为四点：跨端不用为每个平台配工具链（"Every platform from one Mac"）；不牺牲原生体验（"Native views. Text, input methods, scrolling, menus and accessibility are each platform's own"）；细粒度响应式更新而非每帧重建（"Components run once and signals update only what reads them"）；以及把 NSH 的动态交付能力（TSX 热更新、签名沙箱包）带进 Go 生态。与 MyGo 的关系值得一提：NSGo 直接复用了 MyGo 的多个部件（着色器编译器的 fork、终端、`dsstore.go`、权限引导），并在 `nsh.md` 的"Consistency across platforms"表中把 MyGo 列为对照——MyGo 自己用 GPU 画所有视图，NSGo 则选择"Native views, alike everywhere at MyGo's quality"：以原生视图实现 MyGo 级别的一致观感。

## 架构总览

`ARCHITECTURE.md` 开篇一句话概括了全架构："A Go engine owns the reactive graph, the shadow tree, styles, layout and text. Each commit produces one batch of mount items, and a thin platform backend applies it to native views and runs what animates on its own frame clock."

分层（`docs/architecture/layers.md`，层级测试 `internal/moduletest/layering_test.go` 在每个目标上强制只向下导入）：

```text
应用（examples/*：gallery、tray、tsx、plugins…）
  └─ 入口 nsgo（Run/NewView）── internal/backend（选后端）
       └─ tsx（goja/页面引擎上的 TSX 应用、bundler、签名包）
            └─ ui（NSGo 外观的样式组件，88 个顶层文件）
                 └─ base（无样式组件，60 个顶层文件 + 148 个子包文件）
                      ├─ mobile / desktop / web / audio / cloud / gamepad…
                      └─ core（响应式图、元素、样式、布局、文本、服务）
                           └─ internal/driver（挂载协议、事件、TextEngine）
                                └─ internal/platform/<target>（各平台后端）
                                     └─ internal/engine（引擎 goroutine、每 commit 一批）
```

从应用代码到屏幕的完整数据流（`ARCHITECTURE.md`"Core flows"与 `docs/architecture/core.md`）：

1. **Render**：组件的 `Render(cx) Node` 只运行一次，把 signal 绑定到元素字段（`XFunc func() T`）；`Show`/`Each`/`Dynamic`/`Catch` 四种 region 只重建自己的区间。一次 commit 解析样式、准备文本、布局，产出一份 `MountBatch`。
2. **Mount**：后端"with a single hop to its main thread"收到批次，按序应用挂载项到原生视图；平台服务以事件应答。
3. **Input**：原生手势变成引擎事件，入队不阻塞；处理器在引擎上执行，引出下一次 commit。

核心抽象及关系：`core.Signal`/`Memo`/`Effect`（Solid 1.9 的调度顺序）是响应式基底；`Scope` 是所有者与上下文（Go 无 goroutine 局部状态，代码经 `cx *Scope` 找到图）；host element（`View`、`Text`、`Scroll`、`List`、`Image`、`Canvas`…）是零值即默认值的 struct；组件是任何有 `Render(cx) Node` 方法的类型；region 与 `Holder` 管内容复用；`Overlay`/`Modal`/`Screen` 管层级与导航；`internal/driver` 的挂载协议是 core 与所有后端之间唯一契约（Android 的 Java 侧 `Protocol.java` 逐项与 Go 驱动对号测试，`TestJavaProtocolMatchesTheDriver`）。

架构不变式（`ARCHITECTURE.md`"Boundaries"）：响应式图只属于引擎 goroutine、永不加锁，其他 goroutine 经 `Scope.Post` 进入；主线程只在有界的平台路径等待引擎——"A resized macOS, Windows or Linux window waits up to 16 ms for layout"；动画跑在平台帧时钟上且空闲即停，引擎"never a commit per frame"；一个引擎即一个应用、无全局状态，宿主可嵌入多引擎；"Go code, an app's and its components', is trusted native code; only TSX is signed, sandboxed and held to capabilities"。

ASCII 总览图：

```text
        Go 应用组件 / TSX 应用(goja)
                 │ Render once, signal 绑定
        ┌────────▼────────┐   Scope.Post   ┌──────────────┐
        │ engine goroutine │◄──────────────│ 其他 goroutine │
        │  core: 响应式图   │               └──────────────┘
        │  shadow tree     │
        │  styles/layout   │◄── internal/layout（Taffy 0.15 移植）
        │  text 准备       │◄── TextEngine（引擎侧）
        └────────┬────────┘
           MountBatch（每 commit 一份）
        ┌────────▼────────────────────────────────────┐
        │ 平台后端（主线程一跳内按序应用）                 │
        │ macos: purego+ObjC  ios/tvos: 同后端+SDK 链接 │
        │ watchos: SwiftUI 宿主  android: Go 可执行+管道 │
        │ windows: COM/D2D/DWrite  linux: purego+GTK4  │
        │ web: syscall/js→DOM  小程序: 逻辑层 wasm      │
        └────────┬────────────────────────────────────┘
           原生视图（事件回报 → 下一次 commit）
```

## 渲染与绘制模型

NSGo 不自绘像素：它把每个元素变成平台原生视图，由系统绘制。平台矩阵（`README.md`"Platforms"与 `ARCHITECTURE.md`"Platforms"）：macOS 用 AppKit 与 Core Text（经 purego 调 Objective-C 运行时，`CGO_ENABLED=0`）；iOS/tvOS 用 UIKit 与 Core Text（同一 `internal/platform/ios` 后端，链接 Xcode SDK）；watchOS 是特例——没有公开 UIKit/Core Animation，工具把 SwiftUI 宿主链接进 Go 可执行文件，每个视图是 Go 用 Core Graphics 画入的节点；Android 用 Android Views（Go 可执行文件由预编译 Java 运行时启动、经管道通信）；Windows 用 Direct2D 与 DirectWrite（`syscall` 与 COM）；Linux 用 GTK 4、Pango、Cairo（purego 加载），WebKitGTK 与 GStreamer 供 WebView 与视频；Web 用 WebAssembly 里的 `syscall/js` 生成 DOM 元素；HarmonyOS（Preview）在 ArkWeb 里跑 wasm 引擎，ArkTS 渲染层用 ArkUI `FrameNode` 绘制；小程序（Experimental）在逻辑层跑 Go wasm，`setData` 把视图树交给渲染层。

谁画什么：普通视图的边框、圆角、阴影、背景由各后端按 `styles.md` 规则映射到原生绘制（Windows Direct2D、Linux Cairo、macOS Core Animation）；文本永远用平台文本栈（Core Text/Pango/DirectWrite）；`Canvas` 元素回放引擎的绘制指令；`Shader` 视图跑着色器。动画与合成在平台侧："`What animates runs on the platform's frame clock, which stops when idle`"（`ARCHITECTURE.md`），引擎不逐帧提交——`docs/architecture/animation.md` 管这三种：样式 `Transition`、动画值与布局动画都由平台执行。

着色器是 NSGo 自有栈：`internal/shader`、`internal/shader/wgsl`、`internal/shaderir` 是 Ebitengine 的 Kage 编译器的 fork（经 MyGo，NOTICE 有署名），把 Go 语法与 WGSL 编译进 IR，再写成 MSL、GLSL 或 HLSL，不经过 naga/wgpu。GPU 3D 能力（`gpu` 包）在 `ARCHITECTURE.md` 中标注 "designed, not yet built"，但 `CHANGELOG.md` 的 Unreleased 段已记录大量 gpu 落地：Metal（macOS/iOS）、Windows Direct3D 11、Linux OpenGL 3.3、Android GLES 3.0、Web 的 WebGPU 主路径 + WebGL 2 回退，以及计算着色器、MSAA、管线缓存等。

托管原生视图（`docs/architecture/native-views.md`）：`WebView`、`Video`、`Native` 三种元素把平台视图嵌进树中，"Each follows NSH's design and behavior on every target; NSGo changes only the API's shape to Go's"。一个 config 项携带全部状态（`ItemWeb`/`ItemVideo`/`ItemNative`），命令（历史、脚本、seek）走独立条目，平台只在视图的事件掩码内上报。tvOS 明确报告 `Env.HasWebView` 为 false 并以 `WebError` 应答——各平台能力差异被显式建模而非含糊处理。

动画模型有专篇（`docs/architecture/animation.md`）。总原则一句话："Style transitions, animated values and layout animations run on the platform's main thread, stepped by its own frame clock, so a running animation costs the engine nothing per frame."布局在引擎里跑，所以帧时钟只搬动平台不需要引擎就能画的东西：被绘制属性的过渡与动画值都不改视图的 frame，尺寸与位置的变化走布局动画（`Scope.AnimateLayout`，对应 React Native 的 `LayoutAnimation.configureNext`）。动画值是一张应用一次性建好的图：`Timing`、`Spring`、`Decay` 移动单个值，`Sequence`、`Parallel`、`Stagger`、`Delay`、`Loop` 组合它们，`Interpolate`、`Add`、`DiffClamp` 等节点做派生；驱动器是闭式函数——"Drivers are closed-form functions of the time since they started, so dropped frames change nothing"，丢帧不改变轨迹。帧时钟各平台不同：macOS 用 display link（macOS 14 之前退回 60 Hz 定时器），Windows 是等待 `DwmFlush` 的 goroutine，Linux 用 `GdkFrameClock`，Android 用 `Choreographer`，小程序的逻辑层没有显示帧，只能用 16 ms 定时器。文档的 Where Go departs from NSH 一表列了几处 NSH 没有的能力：`TransitionLayout` 让视图因自身样式变化而移动缩放；`OnTransitionEnd` 由 core 计时；还有离场——"`Presence` is `Show` whose branches leave with their exits, gpui-base's `Presence` and Motion's `AnimatePresence`, which NSH lacks."

两个实验性目标的边界在专篇里写得直白。**小程序**（`docs/architecture/miniprogram.md`）：引擎整个跑在逻辑层（Go 编译成 wasm，经 `WXWebAssembly` 一类的加载器载入），渲染层只是一个递归的 `nsgo-node` 组件按 frame 画视图，文本在 Go 里断行、由离屏 canvas 量宽，画布回放进一张离屏 canvas 再当图片显示；"every platform holds each package to 2 MB"，所以模块单独放进分包，并靠去掉着色器编译器、`GOEXPERIMENT=nojsonv2` 等手段压体积。文档记录 2026-11-09 的测量：`examples/embedded` 压到 1.9 MB、`gallery-miniprogram` 2.0 MB，离上限约 40 KB，并注明这是历史测量而非当前保证。TSX 在小程序上不可用："TSX does not run: a mini program evaluates no code it did not ship, which the page's engine needs, and goja does not fit. The tool refuses apps that link `tsx`."**HarmonyOS**（`docs/architecture/harmonyos.md`）：状态标为 preview，`nsgo build -target harmonyos` 用 Go 组装 HAP，引擎以 wasm 跑在 ArkWeb 里，ArkTS 渲染层用 ArkUI 的 `FrameNode` 画视图；`examples/hello` 的 HAP 是 9.4 MB，gallery 是 85 MB；页面上的数字来自 OpenHarmony 7.0（API 26）x86_64 模拟器。已知约束包括剪贴板只能写不能读（读取需要普通 HAP 拿不到的 system_basic 权限）、`Shader` 在渲染层没有对应视图、卡片由 ArkTS 自己画而引擎画不到。NSH 的 HarmonyOS 后端是 NSH 之外的社区平台，NSGo 移植的是设计而非代码。

## 状态管理与更新模型

响应式模型是 Solid 的图：`docs/architecture/core.md` 写明 "The graph follows NSH's (Solid 1.9's scheduling): signals, memos, render effects for element bindings and user effects for the app, run in that order after each batch."。应用代码形态（README 示例）：

```go
func Root(cx *core.Scope) core.Node {
	count := core.NewSignal(cx, 0)
	return core.View{Style: core.Style{Padding: core.All(24), Gap: 12}, Children: []core.Node{
		core.Text{ContentFunc: func() string { return fmt.Sprintf("Pressed %d times", count.Get()) }},
		ui.Button{Text: "Press me", OnPress: func() { count.Update(func(n int) int { return n + 1 }) }},
	}}
}
func main() { nsgo.Run(Root) }
```

一次状态变更的传导：`count.Update` 写 signal → 标记所有下游读者 → memo 先返回缓存旧值、待批次结算后再实算 → 批次后按序跑 render effects（更新绑定的元素字段）与用户 effects → `Tree.Commit` 至多八轮，每轮三阶段（`core.md`"Commit"）：**Resolve**（继承文本样式、准备变更文本）→ **Layout**（`internal/layout` 的 CSS block/flexbox/grid，增量进行）→ **Emit**（对每个被标记视图逐部件与上次发送对比，"view style, props, events, text, input, scroll"，再对子序做最长有序段以外的重插）。commit 的成本是"what changed, not what the tree is"：变更标记节点，遍历只走被标记节点。

布局增量化的规则直接来自 NSH 的布局树：变更停在 relayout boundary——两维均为固定点值的在流 flex 项（不收缩、auto basis、非基线对齐）或绝对定位视图；边界以其父给它的最后值独立重排，只有尺寸/基线/溢出变化才冒泡；文本内容变了但"measures as before"则不布局。像素对齐照搬 NSH 的做法（尺寸先按整像素计数、边缘先对齐到 1/64 像素再取 float32，帧不跨像素就不重发）。

与 retained/immediate 模式的关系：这是 retained 模式——组件运行一次，native 视图常驻，引擎维护影子树并做 diff；与 MyGo 每帧重建视图（benchmark/README.md："MyGo builds its view every frame"）形成对照。NSGo 也没有 React 式的组件重跑：组件 `Render` 只执行一次，"under a scope of its own"。

并发与线程模型：图属于引擎 goroutine、永不加锁；跨 goroutine 用 `Scope.Post`；开发构建（`nsgodev`）与测试构建（`nsgocheck`/`nsgotest`）对每个开启 `RootOptions.CheckCommits` 的图做所有权断言——非图 goroutine 的写会 panic 并给出 `Scope.Post` 诊断，release 构建则编译掉这些检查；WebAssembly 上因浏览器回调可能在受管 goroutine 恢复而省略 goroutine-ID 断言，但保留 commit 一致性检查。真值的保持靠测试：开启 `CheckCommits` 后每次 commit 跟随一次全量重布局并逐节点比对，"panics on what the first missed"（`core.md`）。

信号之外的持久状态也是 NSGo 自建（`core.md`"Reactive graph"与"Storage and directories"，原文注明 "State beyond single values is NSGo's own, built on signals, as NSH has none"）：`From` 跟随另一 goroutine 上的数据源并在图消费前合并到达项；`NewSelector` 每键一个 signal、无读者即回收（Go 没有代理可跟踪字段读取，`Collection` 因此按键把条目放在各自的 signal 里，等价 Solid store 的数组）；`Persisted` 把带版本的 JSON 存进 `Scope.Storage`；`History` 只记录自己的写入（同一批次里 effect 的写入与应用的写入无法区分）。存储本身按 NSH 的 `nsh/storage`：键值字符串、5 MB 配额，原生目标落在数据目录的 `storage.json`，Web 存 `localStorage` 的 `nsgo:<app id>:` 前缀下；`Scope.ProvideStorage` 可给子树（如 TSX 插件）划独立分区，应用的 `Storage` 既列不出也清不掉分区键；密钥不入普通存储，走平台安全存储 `Scope.Secrets`。

错误模型：应用代码 panic 被 recover 并送到最近的 `Catch`；引擎内部 panic 则终止该引擎并销毁全部挂载表面，报 `PanicError`。资源加载走 `NewResource`（Solid 的 createResource）：独立 goroutine 抓取、只认最新一次、结果经 `Post` 入图；`Suspense` 也按 Solid 语义实现——这是 NSH 没有而 NSGo 补的。

## 布局与样式系统

布局引擎 `internal/layout` 不是调库而是移植：`ARCHITECTURE.md` 写 "Layout (`internal/layout`) ports Taffy 0.15's algorithms step by step and passes every Taffy fixture that applies to NSH's features."，测试夹具（`internal/layout/testdata/`）取自 Taffy 仓库（NOTICE 署名，MIT）。支持 CSS block、flexbox 与 grid；默认值遵循 React Native（列方向、不收缩、无自动最小尺寸），左右在 RTL 子树中互换。机制上沿用 relayout boundary 与"最深边界优先"的增量重排（见第 6 章）。

样式的表达是三层：类型化 `core.Style` 结构（零值即默认，`Style.Merge` 组合，文本字段沿树继承如 CSS）；CSS 字符串解析器（`ParseColor` 等，服务类名与 TSX）；以及 **Tailwind 类名**——`core/classes.go` 实现，`core/tailwind_palette.go` 内置 Tailwind 默认调色板（NOTICE：从 tailwindcss 转为 sRGB，"as NSH converts it"）。NSH 用 CSS 字符串表达阴影/渐变/滤镜/字体，NSGo 改为类型化构造器（`LinearGradient`、`Blur`），`nsh.md` 给的理由是 "Styles are typed; `ParseColor` and the CSS parsers serve classes and TSX"。API 习惯服从 Go 的零值语义：NSH 的 `closeOnEscape` 默认 true，NSGo 用反义 `NoCloseOnEscape`（"The zero value must be the default"）。

状态样式按 NSH 顺序叠加：`Checked`/`Indeterminate`/`Selected`（应用设置）→ `Hover`/`Focus`/`Active` → `Disabled` 压顶；`GroupStyle` 先随组状态。平台专属 prop 有命名字段：`View.IOS.BackdropMaterial`、`View.Android.Ripple`、`View.Desktop.WindowDrag`；两平台共有的提升为顶层字段。

主题：`docs/architecture/themes.md` 管主题与主题文件；NSGo 相对 NSH 加了"每子树一个主题与外观"（`nsh.md`"What NSGo adds"："A theme and an appearance per subtree, a neutral palette by default and a warm one as `ui.WarmDuskTheme`"）。暗色模式按平台外观事件走 `Env`；`ui`（88 个顶层源文件）给 base 的组件统一套 NSGo 外观，`ui/plainshell.go`/`ui/shell.go` 提供外壳形态。`AGENTS.md`"Components"规定了 `ui` 组件的样式纪律，可以看作设计令牌层面的约定：外观一律来自 `Variant`（`ButtonVariant` 等，零值即默认），不许布尔字段或共享颜色类型；多数组件只有一个尺寸，需要多档的用 `Size`（default/small/large，零值默认），目前只有 `Button`、`Tabs`、`Switch`；任何尺度下同一形状的（`Avatar`、`Spinner`、`ProgressRing` 等）改用点值 `Size`。交互观感也有明文：按下与否只有 default/selected 两态（列表无 hover/press 态，只有弹出的菜单行跟随指针）；不碰指针光标，"`pressables keep the platform's arrow`"，`Style.Cursor` 只留给文本框与缩放拖拽；一切滚动要跟手并有惯性，越界行为随平台（macOS/iOS 橡皮筋、Android 拉伸、Windows/Linux 触控板停住）。设备差异被收敛：`core` 与 `base` 自己"change nothing by device"，尺寸与形态的差异是组件作者、`ui` 或应用的职责（`nsh.md`"Consistency"表）。

`docs/architecture/styles.md` 把一个 `Style` 怎么变成各后端画出来的东西写成了规范，有三点值得单独记。其一，类型化的方式：样式跟的是 NSH 的样式设计，只是把 CSS 字符串换成 Go 值——"Styles follow NSH's `styles.md` with Go values in place of CSS strings: constructors (`LinearGradient`, `Blur`, `Ring`, `DropShadow`) build what apps write, and every zero value is unset."零值即未设是 Go 端的默认值语义，文档还专门定义了 `Zero`（大于 0 的最小 float32）表示设了但长度为零，`Transparent` 同理，免得零值与未设混为一谈。状态样式的叠加顺序照搬 NSH（checked、indeterminate、selected、focus-within、hover、focus、focus visible、active、`aria-*` 各态、`data-*`，disabled 压在最上）。其二，类名是 NSH tailwind 模块的移植（`core/tailwind*.go`、`core/classes.go`），NSH 的类名测试也移植过来跑；解析结果按引擎缓存在两代各至多 1024 条的缓存里，和文本测量共用淘汰策略。NSGo 在这里**超出了 NSH**：支持 `peer` 变体（`peer-checked:`、`peer-disabled:` 等），文档自陈 "This extends NSH, which has no peers, so sibling labels and field parts can follow controls without duplicated state bindings."；还支持关系变体与任意选择器（`has-[>svg]:px-3`、`[&_svg]:size-4`，支持列表、后代/子/兄弟组合器、`:is`、`:where`、`:not`、`:has`），解析有上限："Parsing is bounded to 2048 characters and eight nested functions."；没有原生含义或语法不合法的类名（`p-.5`、不带单位的 `w-[100]`）记为未知并只告警一次。其三，各后端画不出的东西列了一张表：iOS 上除 opacity 与 drop shadow 之外的滤镜不画；Android 一栏是 "Masks, skews, blurs, backdrop filters and drop shadows before Android 12"；Linux 一栏是 "Liquid Glass, which shows the backdrop filters"。Liquid Glass 在 Apple 平台落到 `NSGlassEffectView` 或 `UIGlassEffect`（26 及以后），Web 端则用 HTML-in-Canvas 搭一个整应用的舞台来跑共享的 WebGL 2 玻璃着色器，浏览器不支持时回落到 CSS 的 `backdrop-filter`。另有一个细节能看出对缩放的在意：Apple 后端把放大超过半档（到 4 倍为止）的视图里的文字与画布按倍数重画，缩放时仍然清晰。

左右方向上 NSGo 与 NSH 有一处需要留意的分歧。NSH 的布局文档说物理属性留在原侧、逻辑属性才跟随方向（见本系列第 07 篇）；NSGo 的 Go 字段则反过来："Left and right of insets, margins, paddings, borders and corners swap right to left, as React Native's do, so they are its start and end: NSGo has no separate start and end fields."类名的说法是："Layout swaps left and right right to left, so physical classes (`pl-*`, `mr-*`, `left-*`, `rounded-l-*`, `text-left`) set the other side then and follow the direction, and logical ones (`ps-*`, `start-*`, `rounded-s-*`) stay put."这与 NSH 的规则正相反，从 NSH 迁到 NSGo 的右到左界面不能想当然；这一点我只核对了文档、没有实测，列为存疑。

## 文本、输入法与无障碍

文本遵循 NSH 的分工：文本的准备与布局在引擎侧经平台 `TextEngine` 完成，"the main thread only draws the result"（`ARCHITECTURE.md`"Boundaries"）。字形由平台栈给出——Core Text（macOS/iOS/tvOS）、Pango（Linux）、DirectWrite（Windows）、HarmonyOS 的原生 `Text`（`harmonyos.md`："text is drawn by a native `Text` in the font the engine measured with, so the layout and the glyphs are the platform's"）。`docs/architecture/text.md`（36 KB）定义 `TextEngine`、`Input` 与选区；小程序特例是逻辑层无 DOM，文本"breaks into lines there on an offscreen canvas's widths"（`miniprogram.md`）。

输入法（IME）在测试文档中有最具体的证据：`nsgotest` 的 `Compose`/`Commit` 步骤在真实平台上走各系统输入通路——"AppKit's and UIKit's marked text, Chrome's `Input.imeSetComposition`, GTK's preedit signal, IMM's composition string … and Android's `InputConnection`"（`docs/architecture/testing.md`）。`ui.FormSection` 等组件处理键盘避让；键盘高度事件与输入附件视图（`mobile.InputAccessoryView`，iOS 的 `inputAccessoryView`、Android 显示在键盘上方）在 `core.md` 有定义。

无障碍继承 NSH 的第一原则——可访问性是平台自己的：各后端把元素映射到平台无障碍树，HarmonyOS 上"a view's test id, pointer behavior and accessibility text, description, level, group and disabled/invalid states reach ArkUI's attributes"（`harmonyos.md`）。`docs/architecture/interaction.md`（55 KB）覆盖 Accessibility、指针、焦点、触摸、手势与拖放；`core/accessibility.go` 与测试（`accessibility_test.go`）在 core 层有对应。`nsgotest` 的选择器即以无障碍词汇命名界面（`role:`、`label:`），测试体系（第 11 章）因此对无障碍属性有回归。路线图仍把"Keyboard, popups and screen readers"单列一节（`docs/roadmap.md`），说明屏幕阅读器覆盖仍在收敛。

双向文本与本地化：`i18n` 包 + 每包 YAML 消息目录（工具编译为 Go 代码，`docs/architecture/languages.md`），CLDR 数据在 `internal/cldr/tables.go`（NOTICE 署名）；README 与 v0.1.0 均承诺 "right-to-left layout"，v0.3.0 补了"right-to-left mirroring of native controls on every desktop and phone"。emoji 目录来自 emojibase-data（NOTICE）。系统标题栏的排版也归这一层管：iOS/Android 有 `HeaderHeight` 环境时，core 给屏幕铺 NSH 式系统头，`HeaderTitleStyle`/`HeaderLargeTitleStyle` 及其 `Func` 形式可在 iOS 与 Android 上独立覆盖字体、字号、字重与斜体（"zero fields preserve native defaults"，`core.md`——这是 NSGo 相对 NSH 只给头栏颜色之外的增补）；Android 的大标题是 Material 3 大顶栏实现：64 dp `Toolbar` 钉在状态栏下配 22 sp 收起标题，下方至少 88 dp 的带区放 28 sp headline（默认合计 152 dp），随屏幕顶部滚动线性收缩并交叉淡化进工具栏标题。像素级细节同样有交代：布局帧按环境设备像素取整，"at Android's 2.625 a text of 56 pixels is not laid out 58 tall"（`core.md`，文本向上取整到整像素）。

## 组件与平台能力清单

组件按 ARCHITECTURE 的 Code map 统计（本仓库源码，2026-11-25）：`base` 顶层 60 个非测试文件 + 子包 148 个（`base/datatable`、`base/dock`、`base/plot`、`base/toast`、`base/dragdrop`、`base/commitgraph`、`base/camera`、`base/flow`、`base/textview`、`base/editor`、`base/diff`、`base/richeditor`、`base/terminal`、`base/formula`、`base/diagram` 等）；`ui` 顶层 88 个 + 子包 15 个。代表性条目：

| 类别 | base 提供 | 说明 |
| --- | --- | --- |
| 控件 | button、checkbox、radio、switch、slider、input、numberinput、select、combobox、tabs、menu、tooltip、pagination、otpinput、emojipicker、colorpicker（含 slider/area/field/eyedropper 全家桶） | 无样式，行为/状态/无障碍内建 |
| 复杂组件 | `DataTable`（README："a million-row"，虚拟化）、`dock`（可停靠面板）、`plot`（图表）、`toast`、`calendar`/`datepicker`/`timefield`、`tree`、`resizable` | 各自成包 |
| 编辑器 | `editor`（代码）、`diff`、`richeditor`（ProseMirror 结构 + Tiptap 扩展语义，NOTICE 署名；MIT） | 富文本内核文档 richeditor.md |
| 终端 | `terminal`：Ghostty 的 libghostty-vt（purego 加载/浏览器 wasm），iTerm2 主题 | NOTICE 署名 MyGo/Ghostty |
| 图形 | `formula`（TeX/Typst 数学，Untie 排版，NewCMMath 字体）、`diagram`（Mermaid，经 limu/Pele）、`flow`（有向图分层布局）、`commitgraph`（Git 修订图）、`camera`（可平移缩放的内容平面） | TextView 的 `RenderMath`/`RenderDiagram` |
| 文本视图 | `textview` + highlight：Markdown/HTML/应用块、代码高亮 | textview.md |

平台能力（服务层，`docs/architecture/services.md` 167 KB 为最大单篇）：桌面窗口/面板/托盘/全局快捷键（应用自管，参考 Avalonia）、菜单；移动导航、系统 tab bar、通知、权限（含 macOS 拖拽进系统设置的权限引导，来自 MyGo PermissionFlow）、选择器、分享、触感；内购（v0.2.0 起 StoreKit 2）；`cloud`（iCloud KV/ubiquity、Play Games 存档）、`gameservices`、`gamepad`（W3C 布局）、`microphone`（macOS/iOS/Windows WASAPI/Linux PulseAudio-ALSA，Android 前台服务录音）；小组件与 Live Activities（macOS/iOS 时间线 + 工具编译的 SwiftUI 扩展）；App Clips；设计未建成的有 remote push、contacts/calendar、蓝牙（各有 open decisions）；定位与运动（v0.3.0 扩展）。

示例即组件能力的活文档：`examples/` 下 20 个目录，每个都在 ARCHITECTURE 的 Code map 里有一句职责——`gallery`（NSH gallery 的 Go 版，网站跑它的 web 构建）、`gallery-tsx`（gallery 的 TSX 版）、`gallery-miniprogram`（裁进 2 MB 的小程序版）、`previews`（文档里标记代码块逐块挂载的组件示例）、`embedded` 与 `embed-desktop/-ios/-android/-web`（同一应用被四类宿主嵌入）、`tsx`（Tailwind 风格的 TSX 应用）、`plugins`（签名 TSX 包的安装与调用，测试覆盖篡改/吊销/过期包的拒绝）、`orbit`（环形透视的六个活动原生视图 + 地表拨盘着色器）、`widgets`（macOS/iOS 小组件与 Live Activity）、`appclip`（咖啡店 App Clip 点单）、`hello`（全目标构建的问候 + App Clip，用于试安装器）、`pip`（画中画）、`tray`、`shell`、`tui`（终端后端）、`android-native`。多数带 headless 测试，README 说 gallery "with headless tests"。

### 图片查看、视频播放与音频

| 能力 | NSGo 是否自带 | 实现 |
| --- | --- | --- |
| 图片显示 | 自带 | `core.Image`/`ui.Image`，平台加载解码 |
| 看图控件（缩放/平移） | **不自带** | 未见交互式看图控件；`base/camera` 是内容平面，可自行组合 |
| 视频播放 | 自带 | `core.Video`，各平台系统播放器 |
| 音频播放 | 自带 | `core.Sound`/`core.AudioPlayer` + `audio` 包 |
| WebView | 自带 | `core.WebView`，各平台引擎 |

**图片显示**：`docs/architecture/images.md` 规定 `Image` 源可为 URL、文件、`asset:` 资源路径、应用持有的字节，或应用画的像素（`ImageSource.Pixels`，v0.2.0 加，不编码直接换入）；位图、动图 GIF/WebP 与 SVG 都按图片加载；`asset:` 源以 `@Nx` 变体声明像素密度，core 发送像素比例对应那张。支持 `ResizeMode`（Fit/Center/ScaleDown）、`ObjectPosition`、`Sampling`（nearest 映射到各平台的 nearest 过滤）、`BlurRadius`（Apple 用 Core Image、Web 用 CSS `blur()`、Android 12+ 用 `RenderEffect`、Windows 用 Direct2D 高斯、Linux 用 GSK）、淡入 `FadeDuration`。图片加载是跨平台统一的一份 Go 代码："`One Go loader, `internal/platform/imageload`, over each system's HTTP client`"（core.md 的 Go/NSH 差异表）。

**看图控件**：不自带。9 框架对照中只有 iced 自带 `image::Viewer`；NSGo 的 `base/camera` 提供可平移缩放的平面（"A plane the user pans and zooms around the app's content"，ARCHITECTURE.md Code map），配合 `Image` 可以自己拼出查看器，但需要自写交互。

**视频播放**：`core/video.go` 定义 `Video` 结构：源可为 URL/文件/`asset:`；属性有 `Paused`、`Muted`、`Volume`、`Rate`（`VideoInfo.RateChangeable` 告知是否可变速）、`Repeat`、`ResizeMode`、`Controls`；进度回调 `OnProgress`（默认 250 ms，最小 16）。亮点有三：一是 **画中画**——`PictureInPicture`/`AutoPictureInPicture` 在 iOS、tvOS、macOS、Android 与支持的浏览器上可用，`Ref.StartPictureInPicture` 启停，`picture-in-picture.md` 是专门设计文档，v0.3.0 还把"native Picture in Picture"列为亮点；二是 **透明视频**——macOS 上 HEVC with alpha（QuickTime/MPEG-4）、Linux 上 GStreamer codecalpha 插件的 VP8/VP9 WebM 可透出下层视图，平台保不住 alpha 的本地文件报 `MediaErrorAlphaUnsupported`（`core/video.go` 注释逐平台写明，roadmap #1360 跟踪其余平台）；三是 **独立音轨** `AudioSource`（macOS/iOS/tvOS）与 `AudioSession` 控制（iOS 静音模式行为）。播放器本体是平台各自的：AVKit/AVPlayer、Android MediaPlayer、Windows Media Foundation（控件条是 NSGo 自绘）、GTK/GStreamer、HarmonyOS（进度已可报）。示例 `examples/pip`。

**音频播放**：`docs/architecture/audio.md` 开篇即出处："NSGo ports NSH 0.5.0's audio design (`nsh/docs/dev/audio-design.md`) for issue #36. The `audio` package uses `Sound` for short sounds and `Player` for long audio. macOS, iOS, Windows, Linux, Android and the web have backends, and `nsgotest` provides a fake."。短音效解码一次、可重叠、可声像（`Voice{Volume, Rate, Pan}`），长音频流式边播边解（`OnProgress`/`OnEnd`/`OnError`）；真实代码：

```go
audio.LoadSound(cx, audio.Source{URI: "asset:sounds/click.wav"}, func(click *audio.Sound, err error) {
	if err != nil { return }
	click.Play(audio.Voice{Volume: 0.5, Rate: 1.2, Pan: -0.5})
})
player := audio.NewPlayer(cx, audio.Source{URI: "https://example.com/voice.m4a"}, audio.PlayerOptions{...})
```

iOS 的唯一 `AVAudioSession` 由 `internal/audiosession` 按最高请求级别仲裁（视频、语音、麦克风与播放器共享）；v0.3.0 加入 `audio.NewOutput` 的拉式 PCM、无缝循环与音频时钟调度，麦克风录制补齐 Windows/Linux。这与 mygo 的"Go 内混音"路线不同：NSGo 用各平台原生播放器/输出，mygo 在 Go 里混音。

**WebView**：`core/webview.go` + `native-views.md`：Apple 用 WKWebView、Android 用 `android.webkit.WebView`、Windows 用子窗口 WebView2、Linux 用 WebKitGTK 6.0、HarmonyOS 用 ArkWeb；tvOS 明确 `HasWebView=false`；`Muted` 各平台语义有差（Windows/Linux 静整个视图，macOS 12+/iOS 15+ 挂起媒体，Android 在 roadmap #114）；受限 WebView 的顶层导航按 `WebHosts`/`AccessWebSchemes` 在原生侧拦截。缺口补法：三者都自带，唯一缺口是看图交互，用 `base/camera` + `Image` 组合，或对文件场景用 `desktop.QuickLook`（Windows 预览处理器/GNOME Sushi，roadmap #1372 已验收大半）。

## 开发体验与工具链

前置要求（README）：Go 1.27.3+；iOS/tvOS/watchOS 另需 Xcode；x86_64 Android 模拟器另需 NDK clang。起步四条命令：

```sh
go mod init example.com/hello
go get github.com/nsgo-dev/nsgo
go get -tool github.com/nsgo-dev/nsgo/cmd/nsgo
go tool nsgo init     # -template tsx 得到 TSX 应用
go tool nsgo dev      # -target web|ios_simulator|tvos_simulator|watchos_simulator|android|miniprogram_wechat …
go tool nsgo doctor   # 报告本机能构建/运行哪些目标，其余缺什么
```

配置文件是 `nsgo.yaml`（`nsh.md` 工具链表："Hand-edited configuration is YAML"，对照 NSH 的 `nsh.json`）。命令矩阵（`docs/architecture/tool.md`，106 KB 专篇）：`init`（新应用）、`dev`（热重载）、`build`（各目标包）、`run`、`test`、`check`（逐包 vet）、`doctor`、`publish`（App Store Connect/Google Play/itch.io）、`keygen/certify/verify/revoke`（签名包）、`mcp`（给智能体的 MCP 服务）。

dev 循环的机制密度很高：`nsgo dev` 起一个 8080（或下一个空闲口）的 dev 服务器，dev 构建带 `nsgodev` 标签，dev 客户端跟随 `/_nsgo/events`，把失败构建输出以 overlay 盖在运行中的应用上。安全设计少见地讲究：每个会话生成 32 字节 token，所有读/改应用状态的端点要求 `X-NSGo-Token` 常量时间比较，无 token 返回 401；token 经地址片段 `#nsgo-token=` 交给页面并立刻移入 `sessionStorage`；服务器拒绝非本机 Host。热重载保窗口状态（macOS/Windows 恢复上一常规帧；#658 跟踪更多）。调试面：`-devtools` 提供内嵌 DevTools 页（列出组件、signal、计算运行次数与来源站点，overlay 高亮每 commit 新建/移动/重样式的视图）；`-trace` 输出每批次及成因（signal 写的调用点经 TSX source map 映射回 TSX 行）；`-profile cpu|heap|trace` 走 Go pprof；`-debug` 经 Delve；`-layout` 打开布局审计（颜色/网格/标尺沿用 knothhe 的 mygo-layout-audit，NOTICE 署名）；`-automation` 让工具驱动运行中的应用（`nsgo mcp` 暴露 MCP）。Android 有 `-android-host` 模式：Go 进程在开发机上跑，经 adb 重连进已装 Activity（#661）。

一台 Mac 构建全部目标的机制（ARCHITECTURE"Platforms"与 `tool.md`）：所有目标都由 Go 编译；目标名是 OS+架构（`macos_arm64`、`windows_x64`），通用 Mac 包与双 ABI Android App Bundle 把多架构合并。桌面安装器也用 Go 写：Linux 包、Windows 原生安装/卸载器（`cmd/nsgo/authenticode` 用 Go 签名 Authenticode 与 MSIX）、磁盘映像 Finder 布局（`dsstore.go` 来自 MyGo）配 `hdiutil`；Windows 资源索引用 Go 重写 MRT Core 格式（`cmd/nsgo/pri`，NOTICE 署名 Microsoft）而不调 Windows SDK 工具。TSX 包预编译进产品，产品不带编译器；消息目录编译成 Go 提交在旁，`go build` 无需额外工具。

TSX 这条腿的实现在 `docs/architecture/tsx.md`，与 NSH 的差异是结构性的。打包器不用 NSH 的 Oxc 加 rolldown，而是 esbuild 的 Go API——"`tsx/bundler` compiles with esbuild's Go API, so no Node is needed"——再由移植自 `jsx.rs` 的 `jsx.go` 在 goja 的解析器上改写每个 JSX 调用。引擎上，除 Web 外每个目标都用 goja，Web 用页面自己的引擎，"which keeps goja out of the WebAssembly (13 MB less in `examples/tsx`'s package)"；文档列了被否决的替代方案：经 cgo 的 QuickJS（每个目标都要 cgo 与 C）、`modernc.org/quickjs`（只有 Linux）、wazero 上跑 QuickJS 的 wasm（iOS 禁止生成代码，等于再套一层解释器）、系统的 JavaScriptCore（每平台一座桥，Android 的只能出进程运行）。goja 的短板文档不回避：没有字节码（"Bytecode: none to save, so bundles carry source, compiled as they load."）、没有完整的堆上限（"remains open because the host and all goja runtimes share Go's heap"）、没有 `Intl`（由 `intl.go` 用 `golang.org/x/text` 的 CLDR 数据补）、速度 "slower than QuickJS on pure JS"。沙箱沿用了 NSH 的能力模型并把读法收紧："an unknown capability is not granted and an unknown key inside one drops it, so what a runtime does not know never widens access"；默认限额是加载 10 秒、每个 JS 切片 2 秒、栈深 1,000（独立应用 10,000）、节点 20 万、计量内存 64 MiB，节点超额时 VM 以 `ERR_NSH_QUOTA_EXCEEDED` 停下，任何 catch 都拦不住。Web 目标是例外：页面引擎的 realm 与页面同源——"The iframe is no sandbox: the app has the page's authority."，带能力的包在 Web 上要么被拒绝，要么在显式设置 `Sandbox.WebUnisolated` 后以页面权限运行。

## 测试体系

NSGo 的测试主张是"像用户一样"：`README.md`："Tests that act as users do. `nsgotest` presses, types and reads what is on screen, headless or on each platform with native input and screenshots."。README 自带的示例即真实测试代码：

```go
func TestPress(t *testing.T) {
	app := nsgotest.Start(t, Root)
	app.Press("role:button Press me")
	app.Find("text:Pressed 1 times")
}
```

模型（`docs/architecture/testing.md`）：每份挂载批次进入原生视图模型（`nsgotest/model.go`），查询读帧、样式、props、带 span 的文本、输入、滚动偏移、动画值与画布节点；无头运行用 `core.ApproxTextEngine` 与 `core.ManualClock`（帧只在时钟前进时跑），音频以 fake 记录 `Sounds`/`Players` 并可拒绝播放。选择器仿 Playwright：`id:`、`label:`、`text:`（子串，`text:"Save"` 全文）、`role:<role> <name>`、`view:<node>`、裸字符串作为测试 ID，`label:`/`text:`/role 名支持 `/regexp/flags`。步骤覆盖点按/长按/拖拽/滚动/捏合/旋转/悬停/键盘（含 IME 组合）/文件拖放/窗口关闭/焦点——每个步骤在目标上发送平台真实输入，无头则模拟。测试等待规则：每步最多 2 秒时钟取帧直到动画/过渡/列表节奏结束。

平台运行：`go tool nsgo test -target <t>` 在各平台以其原生输入跑（Windows/Linux 后端测试开真窗口查输入、服务与像素，ARCHITECTURE"Verification"）；CI 在 macOS 与 web 上各跑完整 gallery，保留 JUnit 与截图。TSX 测试：`tsx/tsxtest` 把 `*.test.tsx` 作为 Go 测试跑在 `nsgotest` 上（对齐 NSH 的 `nsh-testing`）。`nsgotest` 还为内购、云存储、游戏服务、手柄、小组件提供进程内 fake，并新增 macOS 无窗口原生绘制入口（`PlatformTextEngine`/`Render`，"This is an NSGo addition beyond NSH's model"）；Windows/Linux 的无窗口绘制仍在 roadmap #565。

步骤的语义在 `docs/architecture/testing.md` 有逐条定义，严格程度值得注意：选择器匹配不到视图、匹配到多个可操作视图或匹配到禁用视图，步骤直接判测试失败。`LongPress` 是按下、走 500 ms 时钟、触发、抬起；`Drag` 是落下停 100 ms、每帧移动 10 点；`Compose` 与 `Commit` 走各平台的真实输入法通路（AppKit 与 UIKit 的 marked text、Chrome 的 `Input.imeSetComposition`、GTK 的 preedit 信号、IMM 的组合串、Android 的 `InputConnection`），Windows 上没装输入法就跳过该测试。物理键位步骤 `KeyCode` 按布局取名——"so `KeyW` is `z` on AZERTY"`。每个步骤之后会继续取帧，直到会结束的动画、待触发的 `OnTransitionEnd` 或列表的节奏结束，至多 2 秒时钟时间。真机上 `nsgo test -target <t>` 把每个测试跑在独立的进程里；Android 与 iPhone 只能经测试宿主运行，工具在构建前就拒绝没有链接 NSGo 或没有声明 `TestMain` 的包。CI 的口径文档写明："CI runs the full Go gallery on macOS and the web in independent jobs, retaining JUnit results with skip reasons and screenshots."

## 打包、分发与更新

产物形态：桌面各安装器（.dmg 布局、MSIX/原生安装器、Flatpak、AppImage、deb/rpm 系 Linux 包——`tool.md`"Installers"节，Desktop installers written in Go）；Android 的 APK/AAB 由 Go 签名（`cmd/nsgo/apk`）；`nsgo publish` 直传 App Store Connect（TestFlight）与 Google Play，含文本商店页与预上传检查；`-channel steam` 出 Steam depot（#1227），`nsgo publish itch` 传 itch.io（v0.3.0 后 changelog）。Play Asset Delivery 与 Background Assets 资源包（v0.3.0"Publishing from the tool"）。体积参考：counter 应用打包后 macOS 7.9 MB、Windows 8.4 MB、Linux 7.9 MB（benchmark results），README 宣传"about 8 MB"与之相符。

签名与公证：macOS/iOS 走 Xcode 工具链与 `nsgo.yaml` entitlements（iCloud、App Group、内购 `apple.purchases` 等）；Windows Authenticode 在 Go 里实现；HAP 签名在 HarmonyOS 目标配 `harmonyos.signing`。商店上架：README 与 v0.1.0 列"app stores, Flathub and direct downloads"；商店政策对 TSX 动态代码有明文分析（`tsx.md`"Store policies"：Apple 2.5.2/4.7、Google Play 对解释执行代码的规则，"Updating an app's own screens fits both stores"）。

自动更新与 NSH 分道：`nsh.md` 平台表记录 2026-11-10 的决定——NSH 的 `updater` 自己从签名 `latest.json` 换入新版本且只链接在手机端；NSGo 改用"Each platform's own updater"：macOS Sparkle、Windows WinSparkle，`nsgo build` 签名 appcast，Linux/Android 同一 appcast，iOS 走 App Store（`docs/architecture/updates.md`）。CI 由 Depot 赞助（README"Sponsors"："Depot sponsors NSGo's CI: its runners build and test NSGo on Linux, macOS and Windows."），合并后 CI 重建 Android `classes.dex`。

安装器的实现方式延续一台 Mac 构建全部目标的思路（`docs/architecture/tool.md` 的 Installers 与 Store packages 两节）。Windows 的安装器与卸载器是 Go 写的原生程序，载荷以 ZIP 覆盖层附在 PE 映像之后、在 Authenticode 签名之后就地读取，"so no makensis or Windows SDK is needed"；MSIX 的资源索引（MRT Core 格式）由 `cmd/nsgo/pri` 用 Go 写出，文档的说法是 "no Windows SDK runs during a build."，并对照 NSH：v0.6.1 没有 MSIX 资源索引，也没有 Flatpak 写入器；Linux 的 `.deb` 与 Arch 包在 Go 里归档，因为没有 Mac 自带 dpkg 或 makepkg；Flatpak 包是一个带校验的 OSTree 提交。产物按 `<slug>-<version>-<system>-<arch>` 命名并连同 `.sha256` 收进 releases 目录，带 GitHub 仓库的应用还会得到改自 NSH 安装脚本的 `install.sh` 与 `install.ps1`。验收记录有日期：2026-11-23 在一次性的 x86_64 Debian 13、Ubuntu 26.04 与 Arch Linux 容器里用真实包数据库安装并卸载了 macOS 上构建的 Hello 安装器，文档同时说明这些检查不启动 GUI。

更新机制（`docs/architecture/updates.md`）与 NSH 分道的理由写得很清楚：NSH 的 updater 自己下载、校验并换入新版本，NSGo 交给 Sparkle、WinSparkle 与商店，"they handle installs and restarts better than an app's own code would, and stores forbid self-updating apps anyway"。没有现成更新器的 Linux 与直装 Android 由 `updater` 包把 appcast 里的签名包流式写到磁盘、校验 SHA-256 与 Ed25519 签名，再交给 `dpkg`、`pacman`、原子替换 AppImage 或 Android 的包安装器。渠道决定谁来更新：`direct`（默认，带更新器与 appcast）、`store`（不带自更新器）、`steam`（Steam 更新 depot）、`none`；文档的告诫是 "A store bans an app that carries a self-updater or sends its users to other downloads, so a store's build must be a separate one, never a direct build uploaded as it is."。验证记录同样带日期：2026-11-11 对本地 appcast 做了 Sparkle 与 WinSparkle 的端到端更新；2026-11-23 在 Debian 上经真实 `pkexec dpkg` 升级并重启；尚未验证的也列了出来——Developer ID 或公证过的 macOS 更新、Windows on arm64、TestFlight 构建、真机 Android。

## 性能

现有公开数据是 NSGo 仓库内的基准（`benchmark/`）：**由 NSGo 作者所测**（同仓 README 与结果文件，无第三方复测），日期 2026-11-10，每例 3 轮取中位数、每轮 10 秒；被测版本 mygo v0.8.3、nsh 0.4.0、gpui-kit 0.9.1（fast 变体 gpui-fast 0.1.14）、nsgo 为 commit 03896f1。机器：darwin 为 Apple M1 Max 36 GB；windows 为 Core Ultra 9 285K 68 GB；linux 为 Ryzen 9 6900HX 32 GB。README 的宣传语"A counter app packs to about 8 MB … and starts faster than NSH, MyGo and GPUI in NSGo's benchmarks"只对 counter 场景成立；list/quotes 场景 mygo 启动反而最快（darwin 206.9/200.5 ms，数据如下）。

macOS（darwin，ms；内存为字节；fps）：

| 场景 | 指标 | gpui | gpui-fast | mygo | nsgo | nsh |
| --- | --- | --- | --- | --- | --- | --- |
| counter | 启动 | 291.8 | 309.1 | 397.4 | **285.1** | 323.9 |
| counter | 内存 | 36.7 MB | 37.1 MB | 31.9 MB | 24.9 MB | **21.3 MB** |
| list | 启动 | 264.7 | 297.7 | **206.9** | 317.1 | 332.7 |
| list | CPU+合成器 | 30.3+23.4 | 23.5+23.9 | 33.2+26.8 | 26.6+25.7 | **21**+26.4 |
| list | fps | 120 | 120 | 120 | 120 | 120 |
| quotes | 启动 | 276.7 | 320.5 | **200.5** | 359.1 | 371.6 |
| quotes | CPU+合成器 | 51.3+20.9 | 38.7+22.7 | 42.5+24.1 | 50.7+25.1 | **39.8**+26.4 |

注意 runner 说明：原生视图框架（NSGo/NSH）把绘制留给合成器，GPU 自绘框架（MyGo/GPUI）在自己进程里画，"so compare the two added"——两者相加后 NSGo 与 NSH 相当（list 场景 nsgo 52.3 vs nsh 47.4 vs gpui 53.7）；内存上 NSGo 居中（list 41.98 MB，低于 mygo/gpui，高于 nsh 的 31.3 MB）。

Windows：counter 启动 nsgo 160.7（与 nsh 并列最低，mygo 165.4）；list 启动 nsgo **21.3 ms** 最低（mygo 28.7、其余 160+），quotes 启动 mygo 30 ms 最低（nsgo 156.3）；全部 fps 259–260。Linux：counter 启动 nsgo 81.2 最低；list/quotes 各框架 fps 均 60（nsgo list 61.2），quotes CPU nsgo 20.3 为最高（nsh 15）。二进制体积：nsgo 在三平台均为最小（7.9/8.4/7.9 MB），nsh 最大（33.0/45.4/40.1 MB），gpui 15.0/19.0/38.7 MB，mygo 约 10.2–11.0 MB。

除自建基准外，roadmap 首节"Performance against NSH's baselines"用 NSH 的性能文档做基线逐项对账：2026-11-09/11-12/11-24 的多轮读数记录（如 macOS 动画层 2026-11-24："6–9% and 0.28–0.55 ms"对 NSH"5–6% and 0.17–0.25 ms"，busy Mac 场景），并坦承未完成项（Android 列表帧节奏未剖析、Windows/Android/web 的局部帧重绘）。架构上的性能特征（`core.md`/`performance.md` 的机制）：commit 成本正比于变更而非树大小；文本测量缓存；`Items` 复用与默认样式不重发（打开 gallery 的 DataTable 时 18,252 项里 2,646 项是样式/props 差异项的例子）；已知的开放问题一条很有代表性——Apple 平台每帧变更的文本层在 Core Animation 上"about 10 µs a frame"（600 数字表 120 Hz 约 90 fps；合并绘制到一层实测 135–143 fps 但牺牲逐文本变换，#51，列为 open question）。

性能监视器（`docs/architecture/performance.md`，启动参数 `--nsgo-fps`）照着 NSH 的 `nsh_engine::perf` 与 macOS HUD 做，但每个原生目标都有面板，统计口径定义得很细：引擎 goroutine 记录每次产生 commit 的唤醒，主线程记录应用批次、步进动画与处理输入的工作，每个显示刷新闭合一帧，什么都没变的刷新不算帧；`Snapshot` 给出最近一秒的速率与最近 120 帧的分布（均值、p50、p95、最大值），冷启动不计——"The first 4 frames and commits are cold and are not counted."。面板各行的含义：FPS 是最近一秒显示的帧数，MAIN 是每帧主线程时间与超出一帧刷新的占比（drop），APP 与 CORE 是每次 commit 的应用与核心耗时，HOP 是批次在两个线程之间的等待。文档的提醒与 NSH 一致："Measure release builds: a debug build's text and layout costs are not the app's."，另外装了监视器之后帧时钟每次刷新都跑，读 CPU 要看没装监视器的构建。

## 生态与社区

社区渠道：Telegram 群 `@nsgo_dev`（README"Community"，含二维码文档 `docs/assets/telegram-qr.png`）；issue/PR 在 GitHub（open 约 258+19）。赞助：Depot 赞助 CI（Linux/macOS/Windows runner）；oneo-me 开了 GitHub Sponsors 页。文档：官网 nsgo.dev/docs（组件/状态/布局/样式/导航/TSX/i18n/测试/嵌入/构建发布），在线 gallery（`nsgo.dev/gallery/`）跑的就是仓库 web 构建；README 有简中版 `README.zh-CN.md`；`docs/public/en/` 是英文公开文档源。面向 AI 智能体：README："Coding agents learn NSGo from its skill, `bunx skills add nsgo-dev/nsgo`, and read the docs as Markdown from [llms.txt](https://nsgo.dev/llms.txt)."；仓库内另有 `AGENTS.md`（贡献前必读，含 principles）与 `skills/` 目录。周边仓库（nsgo-dev 组织）：`game`（ARCHITECTURE 称 companion repository，做 Go 游戏）、`nsgo-media`、`nsgo-icons-kubai`/`nsgo-icons-flags`、`nsgo-website`、goja fork（沙箱所需的原生深度限制修复已上游提议为 dop251/goja#890，"NSGo can go back to `github.com/dop251/goja` once … available upstream"）。第三方库与基于 NSGo 的应用：材料中未见（截至 2026-11-25 项目仅 5 周大）——这是判断生态时必须承认的事实。贡献流程在 `nsgo.dev/docs/contributing/`，要求先读 ARCHITECTURE.md 与 AGENTS.md；NSH 检出被约定放在 `../nsh` 作为参考实现。

## 版本演进与 API 稳定性

| 版本 | 日期 | 要点（release 正文） |
| --- | --- | --- |
| v0.1.0 | 2026-11-16 | 首个 release：一台 Mac 构建全平台、原生视图、细粒度更新、base/ui 组件、TSX 签名包、nsgotest、nsgo 工具；"Its API is not stable yet." |
| v0.2.0 | 2026-11-19 | HarmonyOS 预览目标（#79）；StoreKit 2 内购（#353）；透明/无框窗口与面板（#567/#315）、跨 Space 窗口（#572）、指针穿透（#568）、前台应用读取（#570）、像素直显 `ImageSource.Pixels`（#107）、WebView 缩放/共享 cookie（#233/#387）等 |
| v0.3.0 | 2026-11-23 | 音频覆盖 Windows/Linux/Android/Web 并加 `audio.NewOutput`；`Scope.ScanCode`/拍照/语音识别扩展；`nsgo publish` 上架 ASC/Google Play；Flatpak/MSIX/AppImage/cask/winget/Steam depot；`nsgo dev -automation`+`nsgo mcp`；终端后端（tcell 单元格）与 libghostty-vt 增强；`ui/editor`、emoji picker、dragdrop；Android 12+ 背景模糊、Material 3 应用栏等 |

发布后主干继续高速演进：`CHANGELOG.md` 的 Unreleased 段集中记录 `gpu` 包的落地（Metal/D3D11/GLES 3.0/WebGPU+WebGL2 后端、计算着色器、MSAA、管线缓存、cubemap/纹理数组/实例化绘制）与 `cloud`、`gameservices`、`gamepad` 包；`changelog.d/` 有 34 个条目文件（如 `canvas-partial-redraws.md`、`linux-backdrop-filters.md`、`harmonyos-display-rate.md`）。政策上没有兼容性承诺：README 直说 API 不稳定，鼓励 `go get github.com/nsgo-dev/nsgo@main` 尝试主干；TSX 包层面唯一的稳定性契约是 `pkg.RuntimeVersion`——"once TSX ships nothing its modules expose is removed or renamed, as NSH's `compatibility.md` rules"（`tsx.md`）。

路线图未完成项（`docs/roadmap.md`，125 KB）：小程序仍"checked in a stand-in host alone"，QQ/支付宝/抖音未在真机验证（#1499）、`examples/hello` 2.13 MB 超出 2 MB 限制（#1505）、目标平台测试缺失（#1501）；HarmonyOS 预览缺 33 个挂载项、48 个事件、3 种视图类型的渲染（#1521），剪贴板读取因系统权限只返回空；remote push"designed but not built"且五个决策未定；contacts/calendar 设计未建（#57）；蓝牙首版契约五个问题待决（#58）；Apple TV 尺寸策略、iOS 多 scene API、`ui` 隐式呈现形态等 open questions 列在 ARCHITECTURE。GPU 三维虽在主干大量落地，但 ARCHITECTURE.md 仍标"designed, not yet built"，两者之间的时滞本身说明文档与代码都在快速移动。

## 与相关框架的对比

同组 9 个框架中，NSGo 与 NSH 是移植关系，与 MyGo 同为 Go 且有代码复用与同场基准，与 Asuka 同为"细粒度信号 + 平台原生控件"路线，与 GPUI Kit 同享 GPUI 生态（基准对手），iced/egui 是 Rust 自绘老将（有本地材料），gpuikit 是 GPUI 的 React 风格组件库。总表（数据均出自各自本地仓库/README 与本系列材料；"未核实"注明）：

| 维度 | NSGo | NSH | MyGo | Asuka | GPUI Kit | iced | egui |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 语言 | Go（TSX 可选） | Rust（TSX 为主） | Go | Asuka 语言 | Rust | Rust | Rust |
| 渲染 | 平台原生视图 | 平台原生视图（+GPUI/终端后端） | GPU 自绘（窗口可换 WebView） | 平台原生控件 | GPUI（GPU 自绘） | wgpu/tiny-skia 自绘（默认 wgpu+vello_cpu） | GPU 即时模式 |
| 原生控件 | 是（含小程序/HarmonyOS） | 是 | 否（自绘，原生窗口） | 是 | 否 | 否 | 否 |
| 平台覆盖 | 8+2 类目标，最广（含 TV/手表/小程序） | iOS/Android/macOS/Win/Linux/Web/GPUI/终端 | 桌面+手机+Web | iOS/Android/macOS/Win/Linux/Web | 桌面（macOS/Win/Linux）+ wasm | 全桌面+Web（wasm） | 桌面+Web+Android（第三方） |
| 图片/看图 | 自带 Image / 无看图控件 | 自带 / 无 | 自带 `ui.Image` / 未见 | 自带 / 未见 | 转发 GPUI img / 无 | 自带 / **自带 Viewer** | 自带 / 无 |
| 视频 | 自带（含 PiP） | 自带 | 自带 | 自带（Windows 走 WebView2） | 不自带 | 不自带 | 不自带 |
| 音频 | 自带（Sound/Player+audio 包） | 自带（GPUI 后端除外） | 自带（Go 内混音） | 自带（platform/audio） | 不自带（仅语音输入） | 不自带 | 不自带 |
| WebView | 自带 | 自带 | 自带（含窗口本体） | 自带 | 实验性（Wry） | 不自带 | 不自带 |
| 更新模型 | retained，signal 细粒度 | 同 NSGo | 每帧重建视图 | 细粒度信号 | GPUI 即时+实体混合 | Elm（Model/Update/View） | immediate |
| 包体（counter, darwin） | 7.9 MB | 33.0 MB | 10.2 MB | 未核实 | 15.0 MB | 未核实在同场 | 未核实在同场 |
| 成熟度 | early，v0.3.0，5 周 | 0.5.0（NSH 侧） | v0.8.3，较成熟 | Alpha，"changes daily" | 0.9.1，75+ 组件 | 0.14.0，18 个 release，六年项目 | 成熟 |
| 许可证 | Apache-2.0 | — | — | — | — | MIT | MIT/Apache-2.0 |

与 NSH 的异同是 NSGo 文档着墨最多的部分（`docs/architecture/nsh.md` 三张表逐项转述）。**保持 NSH 的**：架构（一引擎一面板、每 commit 一批挂载项、平台帧时钟动画）、后端选择（UIKit/Android Views/AppKit+D2D/GTK4/DOM）、API 命名（元素/props/事件/样式键/Tailwind 类名/base 组件各归其位 `core`/`base`/`mobile`/`desktop`）、算法（Solid 响应式图、Taffy 0.15 布局、NSH 的滚动物理/列表虚拟化/dock 布局/data table）、`base` 无样式规则、"像用户一样"的测试。**语言与运行时差异**：Go core + Go 应用（TSX 叠加）对 Rust core；goja（纯 Go）只跑 TSX 应用对 QuickJS（C 库）跑每个原生应用——动机是"No C and no cgo on any target"；Taffy 用 Go 移植并用夹具证明。**API 形状差异**：builder/宏 → struct 字面量；`Reactive<T>` → `func() T` 双字段；代际 arena 句柄 → 指针 + GC；future 执行器 → goroutine + `Scope.Post`；默认 true 选项 → 反义命名。**工具链差异**：预构建发行版 → `cmd/nsgo` shell 出 go 与 Xcode 工具；`nsh.json` → `nsgo.yaml`；`nsh check` 从 npm 下 tsc → `go run` 跑 TypeScript 7 检查器（"No Node or npm"）；每桌面各自构建 → 一台 Mac 构建全部。**平台机制差异**：Android 从进程内 `libnsh.so`（JNI）改为 Go 可执行文件经管道（Go 只有 cgo+NDK 才能建 Android 共享库）；iOS 宿主嵌入从 Swift 模块+C ABI 改为 Go 注册的类 + 一个 cgo 导出；更新器如前述。**新增**（第 5/9 章已列）：Go 着色器、向量图标+Lucide、自管窗口/托盘、子树主题、终端、小组件、权限引导、YAML 目录等。**不移植**：标准模块与 WebSocket、`EngineContext`、QuickJS 字节码与堆上限、GPUI 后端与 LayerFS 试验、32 位 Android。分道决策原文："NSGo has grown from NSH and now goes its own way (decided by the user, 2026-11-08)"，此后 NSH release 只是"designs to port when they suit NSGo"。

与 MyGo：同为 Go，NSGo 复用其着色器编译器 fork、终端（vt/pty/mirror）、`dsstore.go`、权限引导，且基准同场。哲学差异在渲染与一致性：MyGo 自绘求"alike everywhere"，NSGo 用原生视图求"MyGo's quality"的一致观感（`nsh.md`"Consistency"表）。基准结论（第 13 章）显示互有胜负：启动 mygo 在 list/quotes 场景更快，稳态 CPU/内存各有优势。与 Asuka（明日香）：同为信号驱动 + 平台控件，但 Asuka 用自有语言且 Alpha、无 TSX/签名包层。与 GPUI Kit：Rust/GPUI 自绘桌面框架，是 NSGo 基准的直接对手；媒体三项全缺（除实验性 WebView）。与 iced：六年项目、32,121 star、Elm 架构、GPU 自绘；媒体仅图片（含唯一的 `image::Viewer` 看图控件），无 iOS/Android 原生路线的广度。与 egui：即时模式、生态最大（crates.io 累计 33,189,114 下载），媒体三项基本全缺。对 Wails/Tauri/Flutter：与 NSGo 都跨多端，但其数据不在本地材料中，未核实其数据，只做定位层面对比——前两者以 Web 前端为核心，Flutter 自绘一切，与 NSGo"原生控件 + Go 引擎"的路线不同。

## 风险、局限与适用建议

风险清单（每条可溯源）：

1. **API 不稳定是项目自认的**：README"Status"与 v0.1.0 正文两次声明；v0.1.0 到 v0.3.0 间隔仅 7 天，主干每日多次提交，升级即可能破坏代码。
2. **单人/双人主导**：houko + oneo-me 占提交的约 97%（2967 次中的 2878）；组织 2026-11-12 才成立，巴士系数极低。
3. **多平台 × 多实验的宽度风险**：10 类目标、TSX 动态交付、gpu 三维、云/游戏服务同时在推；HarmonyOS 预览缺 33 项/48 事件（#1521），小程序只在替身宿主验证（`miniprogram.md`，roadmap #1498–#1510），真机验收大量悬在 roadmap"From NSGo's issues"表中（内购真机、Sign in with Apple 真机、计划通知真机等 2026-11 中下旬仍在验收中）。
4. **关键依赖是 fork**：沙箱依赖 `github.com/nsgo-dev/goja`（上游 dop251/goja#890 未合），上游合并前要跟随 fork 演进。
5. **生态几乎为零**：无第三方组件库、无生产应用案例见于材料；文档以仓库内 44 篇架构文档为主，第三方教程/问答缺失。
6. **基准利益相关**：性能数据由 NSGo 作者所测，README 宣传语选择性引用 counter 场景（第 13 章已逐项还原）；跨机器不可比（runner 自己声明）。
7. **元数据瑕疵**：GitHub 把许可证识别为 "Other"（NOTICE 附加段导致），自动化工具读 spdx 时需注意。

适合：Go 技术栈团队要做覆盖手机+桌面+Web（乃至 TV/手表/小程序）的产品原型或内部工具；想要原生控件观感（Liquid Glass 等平台特性有模仿实现）而非自绘统一观感；能接受每两周一次破坏性升级、愿意读 44 篇架构文档的团队；需要 TSX 热更新+签名插件机制（如可扩展宿主）的场景——这在 Go 框架里是独一份。不适合：要求 API/ABI 稳定并依赖第三方生态的生产项目（选 MyGo/iced/egui 更稳）；需要高保真自绘视觉与像素级跨平台一致（选 GPUI 系或 MyGo）；只有单一平台需求（原生 SDK 或更成熟的单平台方案更省心）；对许可证合规工具链敏感、要求 spdx 严格识别的流水线（需自行处理 NOASSERTION）。我的判断是：NSGo 现在最可靠的用法是"跟随主干的技术评估与原型"，把它当生产底座前应锁定某个 release 并自建回归（`nsgotest` 为此提供了很好的工具）。

## 参考资料与核实说明

数据采集时间：2026-11-25。本地材料（相对 `C:\Users\zhc\AppData\Local\Temp\gui-research-data\`）：

- `clone-nsgo/`：`README.md`、`README.zh-CN.md`、`NOTICE`、`ARCHITECTURE.md`、`CHANGELOG.md`、`changelog.d/`（34 项）、`docs/roadmap.md`、`docs/architecture/`（44 篇，重点引用 nsh/core/layers/tool/tsx/testing/miniprogram/harmonyos/audio/native-views/images/styles/text/themes/performance）、`benchmark/README.md` 与 `benchmark/results/{darwin,windows,linux}.json`、`core/video.go`、`core/webview.go`、`core/audio.go`、`examples/`（20 个目录）、`base/`、`ui/`（组件计数）。
- `nsgo-dev/`：`meta.json`、`releases.json`（3 个正文）、`commits.json`（最近 100 条）、`contributors.json`（17 人）、`languages.json`、`tags.json`。
- 对照：`clone-nsh/README.md`、`clone-mygo/README.md`、`clone-asuka/README.md`、`clone-gpui-kit/README.md`、`clone-iced/`（本系列 iced 材料）。
- 检索：`gh api users/oneo-me`、`gh api orgs/nsgo-dev`（组织信息与 8 仓库清单）、`gh api users/houko`、`gh api repos/nsgo-dev/nsgo/issues?state=open`（分页统计 issue/PR 构成）、`gh api repos/nsgo-dev/nsgo`（复核 open/stars）。

未能核实 / 存疑事项：

1. GitHub 许可证识别：meta.json 的 `license.spdx_id` 为 NOASSERTION（"Other"），与 LICENSE 文件为 Apache-2.0 并存——判断是 NOTICE 长文干扰检测，未做进一步验证。
2. 同日数据漂移：meta.json 记 751 star / 270 open；撰稿当日实时复核为 752 / 277（258 issue + 19 PR）。文中以 meta.json 为锚点并注明。
3. houko 与 oneo-me 的真人身份：只陈述 GitHub 账号自述（姓名/简介/注册时间/粉丝数），未也无法核实其真实身份与两账号是否相关。
4. 小程序与 HarmonyOS 的真机行为：仓库文档自述仅在开发者工具/替身宿主/模拟器验证，本文如实转述，未独立验证。
5. README"million-row `DataTable`""约 8 MB"为项目自述；前者未实测，后者与基准体积数据一致。
6. Asuka 的包体、更新模型细节取自其 README 的 Alpha 自述，未深入其源码。
7. NSGo 与 oneo 名下其他仓库（nsgo-pet、nsgo-media 等）的内容未逐一检查。
8. 右到左的方向规则：NSGo 的 `styles.md` 称 Go 字段与物理类名在右到左时换到另一侧、逻辑类名不动，与 NSH `layout.md` 的规则（物理属性留在原侧、逻辑属性跟随方向）正相反；2026-12-05 补写时只核对了文档，没有实测。

**2026-12-05 增补**：本篇初稿按纯汉字计不足 1 万，2026-12-05 补写了样式规范与各后端的绘制缺口、动画模型、小程序与 HarmonyOS 的边界、TSX 引擎选型与沙箱限额、测试步骤语义、安装器与更新渠道、性能监视器七处（其余内容仍是 2026-11-25 的调研，头条数字没有重新采集）。补写内容回源到 2026-11-25 当天最后一个提交（`9f2ee7eeedff0586759266f6f7569d7481cd6b00`，15:48 UTC）的仓库归档，逐字引文经脚本核对；新增出处在 `docs/architecture/` 下：`styles.md`、`animation.md`、`miniprogram.md`、`harmonyos.md`、`tsx.md`、`testing.md`、`tool.md`、`updates.md`、`performance.md`。
