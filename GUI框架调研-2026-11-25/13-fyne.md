# Fyne（fyne-io/fyne）深度调研

> 本文是 2026-12-05 增补进报告的篇目，数据采集日期为 2026-12-05；2026-11-25 的九篇明细（01 至 09）数据日期是 2026-11-25。文中"官方宣称"指项目文档、README、发布说明或官网的自述，"实测数据"都注明是谁、在哪台机器、哪个版本上测的，"我的判断"是我的推断。Fyne 项目没有发布过任何端到端性能基准，本文也没有自行构建或运行任何 Fyne 程序，性能部分全部是官方宣称与源码层面的分析。

## 一页看懂

Fyne 是 Go 语言里体量最大的跨平台 GUI 工具包：GitHub 28,874 star，在本报告的 14 个对象里排第六，前面五个里四个是 Rust 项目，唯一的 Go 项目是走 WebView 路线的 Wails——所以它是 Go 自绘工具包里 star 最多的一个。仓库 2018 年 2 月创建，默认分支叫 `develop`，许可证是 BSD-3-Clause。README 的开场是："[Fyne](https://fyne.io) is an easy-to-use UI toolkit and app API written in Go."，"It is designed to build applications that run on desktop and mobile devices with a single codebase."，仓库简介是 "Cross platform GUI toolkit in Go inspired by Material Design"。它最值得记住的三件事：

1. **全部自己画，只有一种观感。** 文档的说法是 "Fyne is built entirely using vector graphics, which means applications written with Fyne will scale to any size beautifully"（`architecture/scaling.md`），整套工具包由 `canvas` 包里的图元搭成——"The complete Fyne toolkit is made up of these primitive graphical types."（`architecture/organisation.md`）。控件长什么样由主题决定，不取各平台的原生控件，所以同一个应用在 Windows、macOS、Linux、Android、iOS 和浏览器里长得完全一样，代价是它不像任何一个系统的自带应用。
2. **一套 API，四个驱动。** 桌面与浏览器走 GLFW 驱动，iOS 与 Android 走 mobile 驱动，2.7 起多了一个给非标准设备用的 embedded 驱动，另有一个把界面画进内存图像的 software 实现。官方 wiki 把 macOS、Windows、Linux（X11 与 Wayland）、树莓派、三个 BSD、iOS、Android 都列为完全支持。
3. **没有附带条件的开源许可，加上八年不断线的发布。** 2019-03 的 v1.0.0 到 2026-11-27 的 v2.8.3 共 63 个 release，其中 62 个由 andydotxyz 一人发布；2.x 的导入路径将近六年没有变过，大改动靠 `FyneApp.toml` 里的迁移开关逐个让应用选择进入。

成熟度：最新版 v2.8.3（2026-11-27），默认分支近 52 周 1,526 次提交；243 名贡献者，但首位占前 10 名提交的 59%。短板也清楚：无障碍 2.8 才加入、默认关闭、角色只有四种；没有自己的输入法接口；不播视频、不放音频、核心里没有 WebView；没有已发布的性能数据。最适合：Go 团队做要在桌面与手机上观感一致的工具类应用、内部工具、跨平台的小型产品，尤其是希望一个二进制拷过去就能跑的场景。最不适合：对输入法与读屏有硬性要求的产品；要播视频、嵌网页的应用；没有 C 编译器、不能接受 cgo 的构建环境。

| 关键数据（采集日期 2026-12-05） | |
|---|---|
| 语言构成 | Go 93.65%、C 1.81%、GLSL 1.48%、Objective-C 1.39%、JavaScript 0.80%、Java 0.70%（languages.json，按字节） |
| 许可证 | BSD-3-Clause |
| 创建时间 | 2018-02-04 |
| 最新版本 | v2.8.3（2026-11-27）；Go 模块代理上已有 v2.8.4-rc2 |
| Star / Fork / open issue+PR | 28,874 / 1,591 / 747（issue 649 + PR 95） |
| 平台 | Windows、macOS、Linux（X11 / Wayland）、FreeBSD / OpenBSD / NetBSD、iOS、Android、Web（Wasm）、嵌入式设备 |
| 渲染方式 | 自绘：桌面 OpenGL 2.1、嵌入式 GLES 3.1、WebGL；另有软件渲染器 |
| 语言 API | 仅 Go（模块路径 `fyne.io/fyne/v2`） |

## 项目档案

| 身份信息 | 值（来源：`fyne/meta.json` 与 GitHub API，2026-12-05） |
|---|---|
| 仓库 | github.com/fyne-io/fyne（默认分支 `develop`，另有 `master` 与 `release/v2.0.x` 到 `release/v2.8.x` 九条发布分支） |
| 作者 / 组织 | andydotxyz 主导；GitHub 组织 fyne-io，44 个公开仓库；2021 年 Packt 出版的 Fyne 专著在官网博客上公布的扉页致谢署名 Andrew Williams |
| 官网 | https://fyne.io；文档 https://docs.fyne.io；应用目录 https://apps.fyne.io |
| 许可证 | BSD-3-Clause |
| 创建时间 | 2018-02-04T22:07:16Z |
| 语言构成 | Go 4,277,800 B、C 82,760 B、GLSL 67,737 B、Objective-C 63,303 B、JavaScript 36,694 B、Java 31,992 B、HTML 4,156 B、Makefile 1,759 B、Assembly 1,044 B、CSS 466 B |
| Star / Fork | 28,874 / 1,591 |
| open issue+PR | 747（issue 649，PR 95）；已关闭 issue 2,768，已关闭 PR 2,827 |
| 仓库体积 | 122,614 KB |
| release | GitHub release 共 63 个（v1 线 19 个，含 2 个预发布；v2 线 44 个） |
| 是否单人项目 | 名义上不是：贡献者 243 名。实际上高度集中：andydotxyz 6,897 次提交、Jacalz 1,564、toaster 1,547、dweymouth 497、fpabl0 241、sdassow 212、MaxGyver83 194、Vinci10 183、stuartmscott 151、charlesdaniels 139；前 10 名合计 11,625 次，首位占 59.3%，前 3 名占 86.1%；63 个 release 里 62 个的发布者是 andydotxyz |
| Go 版本要求 | `go 1.22.0`（develop 分支 `go.mod`） |

时间线（据 GitHub releases 与官网博客）：

- 2018-02-04 仓库创建；2019-03-19 v1.0.0，标题 "Fyne's first major release"。
- 2019-12-13 v1.2.0 "1.2 brings Mobile Support"。
- 2021-01-25 v2.0.0：导入路径改为 `fyne.io/fyne/v2`，引入数据绑定、存储仓库、动画与新主题 API；两天后官网博客宣布 Fyne 专著出版。
- 2022-06-07 v2.2.0：系统托盘、Web 驱动技术预览、JSON 主题。
- 2023-09-01 v2.4.0；2024-07-14 v2.5.0：国际化、系统字体回查、Wayland 与 Web 驱动补完。
- 2025-04-10 v2.6.0：新线程模型与 `fyne.Do`；2025-10-16 v2.7.0：新图元与 embedded 驱动。
- 2026-07-11 v2.8.0 "is our biggest release since v2.0.0!"：着色器、无障碍（默认关闭）、定时通知；**2026-11-27 v2.8.3**，最新稳定版。

## 背景与动机

官网的愿景页把出发点写得很直白："The Fyne project is based around the premise that it should be free and simple to develop an application that can run on all platforms without modification or adaptation."，目标是 "the nirvana of cross-platform native application development"，首页的标语是 "Easily build native apps that work everywhere"。这里的"native"指的是安装与运行方式——README 写 "All Fyne apps will work without pre-installed libraries, this is one reason the apps are so portable"，快速上手页写 "your Fyne applications will not require any setup or dependency installation for end users!"——而不是指使用系统的原生控件。恰恰相反，Fyne 从第一版起就选择自己画：v1.0.0 的发布说明列出的主干是 "Canvas API (rect, line, circle, text, image)"、"Widget API (box, button, check, entry, form, group, hyperlink, icon, label, progress bar, radio, scroller, tabs and toolbar)"、"Light and dark themes" 与 "OpenGL driver for Linux, macOS and Windows"，并交代 "The entire toolkit is developed using scalable graphics so that it looks clean and crisp on different devices and screen densities. This release only supports desktop applications but watch this space :)."。

第二个动机是观感的统一。仓库简介说它 "inspired by Material Design"，几何文档专门比较了两者的尺度基准："their baseline DPI is [160]"，"For example an icon that is `18` tall in Fyne would be sized at `24` in a standard material design (for example Android) app."。也就是说 Fyne 借了 Material 的间距与层级思路，但没有照搬它的尺寸表，更没有在 Android 上用 Material 的原生控件。编译选项里的 `hints` 标签会把这件事变成可执行的提醒："Running with `hints` will log when your application does not follow material design or other recommendations."

第三个动机是 Go 语言的空白。据我的印象，仓库创建的 2018 年，Go 社区做跨平台界面的常见做法是 Qt 或 GTK 的绑定，以及包一层网页的外壳，缺少纯 Go、自绘、顺带把打包工具做齐的方案——这一点本文没有做史料核实（我的判断）。Fyne 把命令行工具、应用元数据、上架流程都收进了同一个项目，v1.0.0 的功能表里就有一条 "Tools for embedding data and packaging releases"。2021 年 1 月，Packt 出版了第一本 Fyne 专著，官方博客说它 "covers most aspects of building a Fyne app"，含五个完整示例。

资金与组织方式决定了它的节奏。愿景页的表述是 "The Fyne project, framework and related apps are all developed and supported by our excellent team of volunteers and the community."，并 "continue to ask for donations to the project"；赞助页指向 GitHub Sponsors。与 Fyne 关联的商业实体是 Fyne Labs：官网博客说 FyneConf "was sponsored by [Fyne Labs](https://fynelabs.com)"，首页展示的 Nomad、Notes、DICOM 查看器三个应用的仓库都在 fynelabs 名下。没有风投、没有基金会，也没有企业版的分层许可——BSD-3-Clause 之下没有可售卖的附加条款。这套结构换来了八年的连续发布，也意味着关键路径上的工作量高度依赖一个人，后面生态一节会给出数字。

## 架构总览

Fyne 的包结构在官方文档里有一页逐个说明（`architecture/organisation.md`）：`fyne.io/fyne/v2` "provides the basic definitions common to all Fyne code"，`app` 包负责启动应用，`canvas` 包 "provides all of the drawing APIs within Fyne"，`container` 包 "provides containers that are used to lay out and organise applications"，`data/binding` 包 "contains ways of binding data sources to widgets"，`dialog` 包 "contains dialogs such as confirm, error and file save/open"，`storage` 包 "provides storage access and management functionality"，`test` 包是测试辅助，`widget` 包里是 "All the widgets and interactive elements within Fyne"。源码目录与此一一对应，另有公开的 `driver/desktop`、`driver/mobile`、`driver/embedded`、`driver/software`、`lang`、`layout`、`theme`、`data/validation`，以及收在 `internal/` 下不对外暴露的驱动、绘制器与缓存。

四个抽象把这套结构撑起来。

**第一是 Driver。** `driver.go` 的定义只有一句话："Driver defines an abstract concept of a Fyne render driver."。接口负责开窗口（`CreateWindow`、`AllWindows`）、跑事件循环（`Run`，注释是 "Run starts the main event loop of the driver."）、量文字（`RenderedTextSize`）、驱动动画（`StartAnimation`、`StopAnimation`）、提供设备信息（`Device`）、把外部协程的调用排回主上下文（`DoFromGoroutine`）。`internal/driver/` 下有四个实现：`glfw`（包注释："Package glfw provides a full Fyne desktop driver that uses the system OpenGL libraries. This supports Windows, Mac OS X and Linux using the gl and glfw packages from go-gl."，同一个驱动在 WebAssembly 下经 `fyne-io/glfw-js` 也跑在浏览器里）、`mobile`（iOS 与 Android）、`embedded`（2.7 新增，发布说明写 "New Embedded driver (for running on non-standard drvices)"，输入事件由宿主自己喂进来）、以及两者共享的 `common`。mobile 驱动带的说明是："This directory is a fork of the golang.org/x/mobile package. It has largely deviated from the original package to better support fyne."

**第二是 CanvasObject 与它的两个子类。** 窗口里的一切都是 `CanvasObject`：有位置、尺寸、可见性与最小尺寸。`canvas` 包的图元是其中不可交互的那一半，包注释明说 "These types are designed to be non-interactive, by design."，需要交互就说明该写一个控件了。控件是可交互的另一半，接口 `fyne.Widget` 只比 `CanvasObject` 多一个方法：`CreateRenderer() WidgetRenderer`。

**第三是控件与渲染器的分离。** 自定义控件教程开头写道："A widget is split into two areas - each implementing a standard interface - the fyne.Widget and the fyne.WidgetRenderer. The widget defines behaviour and state, with the renderer being used to define how it should be drawn to screen."。`WidgetRenderer` 接口有 `Layout(Size)`、`MinSize()`、`Refresh()`、`Objects()`、`Destroy()` 五个方法，本质是"一组图元加一个布局"。以 `widget.Button` 为例，类型定义只有 `Text`、`Importance`、`Icon`、`OnTapped` 这些字段，没有任何关于怎么画的信息；画它的是 `buttonRenderer` 里的一张图标、一段文字和一个阴影。文档指出渲染器可以复用："it is entirely possible to re-use a renderer from another widget - especially if your widget is a lightweight wrapper around another standard control."

**第四是容器加布局。** 几何文档的模型是 "Fyne apps are based on 1 canvas per window."，"Each canvas has a root CanvasObject which can be a single widget or a Container for many sub-objects whose size and position are controlled by a Layout."。容器只持有子对象与一个 `Layout`，布局接口只有 `Layout([]CanvasObject, Size)` 与 `MinSize([]CanvasObject) Size` 两个方法。

把这四块串起来看一次交互：按钮被点一下，驱动在事件循环里把指针事件分发到画布，画布找到焦点或命中的对象调用其 `Tapped()`；控件的回调修改了某个导出字段后调用 `Refresh()`；`Refresh` 通知所属画布把该对象标脏，并在下一个时钟沿由渲染器重画；重画完成后驱动顺带刷新无障碍树。整个过程没有树比对，没有响应式依赖图，也没有跨线程的锁——2.6 之后所有回调都跑在同一个协程上。这些机制在下面几节逐个展开。

## 渲染与绘制模型

**图形接口只有 OpenGL 一条线。** 桌面绘制器的包注释是 "Package gl provides a full Fyne render implementation using system OpenGL libraries."。具体版本写在构建标签里：`gl_core.go` 引入的是 `github.com/go-gl/gl/v2.1/gl`，也就是桌面 OpenGL 2.1；`gl_es.go` 引入的是 `github.com/go-gl/gl/v3.1/gles2`，面向 ARM 与嵌入式设备；`gl_gomobile.go` 走 mobile 驱动自带的 GL 封装；`gl_wasm.go` 走 `fyne-io/gl-js`。在全部 Go 源码里检索 `vulkan` 与 `metal` 都是零命中——没有 Vulkan，没有 Metal，也没有 Direct2D。选 OpenGL 2.1 是兼容性优先的结果：它覆盖 2009 年以后的几乎所有桌面显卡与虚拟机，代价是只有一套很旧的固定管线加可编程着色器的组合，现代 GPU 的能力用不上（我的判断）。编译选项里的 `gles` 标签 "Force use of embedded OpenGL (GLES) instead of full OpenGL. This is normally controlled by the target device and not normally needed."

**另有一个软件绘制器。** `internal/painter/software/painter.go` 的自我描述是 "Painter is a simple software painter that can paint a canvas in memory."，`Paint(c fyne.Canvas) image.Image` 把一棵对象树画成标准的 Go 图像。它服务于三件事：不依赖显卡的单元测试、无窗口环境下的截图，以及 `driver/software` 包提供的无窗口画布。

**画什么。** `canvas` 包二十个源文件，图元如下：矩形、圆、椭圆、线、正多边形（`RegularPolygon`）、任意多边形、圆弧、贝塞尔曲线、正方形、线性与径向渐变、文字、图片、`Raster`、模糊、阴影、着色器，外加驱动位移动画的 `Animation`。其中任意多边形、贝塞尔曲线、椭圆、模糊、着色器是 2.8 加入的，阴影的硬件加速也是 2.8：发布说明写 "Hardware accelerated shadow support for various canvas elements"，官网博客的说法是加阴影 "no longer costs you a stack of images or a slow software blur"。`Raster` 是给自定义绘制留的口子，文档说 "This object draws pixels exactly at the pixel density of the output device."——它给你一张按设备像素密度分配的画布，画什么由你的 `Generator func(w, h int) image.Image` 决定。

**着色器是 2.8 最有想象力的一项。** `canvas.Shader` 的注释写它 "is drawn using a custom GLSL fragment shader. The shader is rendered inside the object's bounds"，并且 "Two source variants are held so that the object renders on both desktop OpenGL (core profile) and OpenGL ES / mobile / web targets."——所以 `Source` 与 `SourceES` 两个都要给。片元着色器拿到三个内置 uniform：`frame`（输出帧尺寸）、`bounds`（对象范围）、`time`（配合 `NewShaderAnimation` 的动画时间）；`Textures` 映射成 `sampler2D`，`Uniforms` 映射成 `float`。绘制器里对应的是一张按名字缓存程序的表："lazily compiled programs for user shaders"。

**绘制器内部结构。** GL 绘制器的结构体持有字形图集（`atlas paint.GlyphAtlas`）、排队的批量顶点与用户着色器程序表；文字先光栅化进图集，再以纹理 quad 的形式批量提交。绘制结果按对象缓存在 `internal/cache` 里——渲染器缓存、文字缓存、纹理缓存各有各的过期时间，基础有效期是一分钟（`ValidDuration = 1 * time.Minute`），每次画完一帧后调用 `cache.Clean(refreshed)` 清理。对长时间不被重画的窗口，主循环会调用 `markCacheAlive` 走一遍对象树，把缓存续期，避免切回窗口时全部重新光栅化。

**帧的节拍。** `internal/driver/glfw/loop.go` 里，事件循环由一个 60 Hz 的定时器驱动：`eventTick := time.NewTicker(time.Second / 60)`。每次到期先 `pollEvents()`，再对每个窗口判断是否需要重画，判断条件浓缩在一个三参数函数里：`decideRepaint(visible, ready, checkDirtyAndClear)`——窗口可见、上一帧已就绪、画布确实脏了，三者同时成立才重画。也就是说静止的窗口不产生绘制，连续动画的上限是每秒 60 帧，帧率是写死的常量，不随显示器的刷新率变化（我的判断）。重画之后紧跟着一句 `w.updateAccessibility()`，无障碍树是搭绘制便车更新的——这解释了后面会提到的一个现象：macOS 上读屏软件的请求最多每帧被应答一次。

**单位与缩放。** 几何文档："Each canvas has its origin at the top left (0, 0) every element of the UI may be scaled depending on the output device and so the API does not describe pixels or exact measurements."。坐标是 `float32`，单位是与设备无关的逻辑像素，基准 DPI 随系统、取不到时 "falls back to 120DPI"。缩放是自动的："If a Fyne window is moved to another screen it will re-scale and adjust the window size accordingly!"，官方称之为 "auto scaling"；也可以用 `fyne_settings` 工具或 `FYNE_SCALE` 环境变量强制指定。全矢量是这件事的前提——"Fyne is built entirely using vector graphics, which means applications written with Fyne will scale to any size beautifully (not just whole number increments)."，小数倍的缩放也不会把线条画糊。

## 状态管理与更新模型

Fyne 没有虚拟 DOM，没有信号，没有响应式依赖追踪。检索两套文档仓库与全部源码，"virtual dom" 零命中。它的模型是三样东西叠起来的：直接改字段、显式 `Refresh()`、可选的数据绑定。

**直接改字段。** 控件的行为与状态以导出字段和回调的形式暴露：`label.Text`、`entry.Text`、`entry.OnChanged`、`button.OnTapped`、`check.Checked`。更新界面就是赋值之后调用 `Refresh()`，入门页的示例只有两行：`message.SetText(formatted)`，`SetText` 内部替你调用了刷新。`BaseWidget.Refresh()` 做三件事：清掉缓存的主题、把最小尺寸的代数归零、调用渲染器的 `Refresh()`。最小尺寸带一层代际缓存——`MinSize()` 只有在主题或内容变化后才重新向渲染器要，否则直接返回上次的结果。

**数据绑定。** 2.0 引入，文档："Data binding was introduced in Fyne v2.0.0 and makes it easier to connect many widgets to a data source that will update over time."。绑定既可以是自管的（`binding.NewString()`），也可以挂在外部变量上（`binding.BindInt(*int)`）。支持绑定的控件都有一个 `...WithData` 构造函数，例如 `widget.NewLabelWithData(str)`；已有控件可以用 `Bind()` 与 `Unbind()` 挂接或摘除。API 文档列出的类型覆盖 bool、bytes、float、int、rune、string、uri、untyped，每种各有值、列表、树三种形态，另有 map；它们之间的转换、双向绑定、偏好设置绑定各占一页文档。2.6 给绑定包加了泛型，2.7 给 `List` 与 `Tree` 加了泛型。

绑定的更新是通知式的：`DataItem` 上挂监听器，`Set` 时逐个调用，监听器再触发控件刷新。没有细粒度依赖图，也没有自动批处理——一次 `Set` 对应一次刷新通知，同一次回调里改十个绑定就是十次通知，由主循环合并到下一帧（我的判断）。

**线程模型是 2.6 的重头戏。** 此前的 Fyne 允许从任意协程调用界面 API，内部靠大量锁保证安全，性能与稳定性都要付出代价。2.6 改成单协程模型，文档："Since Fyne v2.6.0 all Fyne events and callbacks happen on the same goroutine - this allows for higher performance and much better thread safety than any previous version."。自己起的协程要改界面，必须排到主上下文执行：`fyne.Do(fn)` 是不等结果，`fyne.DoAndWait(fn)` 是等。`thread.go` 的注释提醒 "Developers should use this only from within goroutines they have created."。文档给出了延迟量级："the code will execute between when you request it and the next frame to draw - which could be up to 15ms later"。发布说明宣称的效果是 "can see up to 3x speed increase depending on the number of graphical elements and how frequently they are updated"——官方宣称，没有测试条件。

这次改动是破坏性的，项目为此专门造了迁移机制。`explore/migrations.md` 解释："To allow this to happen without major API changes we have introduced a migrations system."，做法是在 `FyneApp.toml` 里加一节：

```toml
[Migrations]
  fyneDo = true
```

未声明迁移的应用在 2.6 到 2.8 仍按旧方式运行，2.8 起启动时会打警告（"Apps that have not migrated to the fyne.Do thread handling will warn on app launch"），文档说明新模型 "will be default from v2.9.0"。建议的时间窗是一年："It is recommended to stay up to date with migrations within a year of them being introduced, as the toolkit will switch all these features on over time (following deprecation lifecycle)."。迁移在正式标记之前可以先试：`go build -tags migrated_fynedo .`。

**动画。** 动画不放在画布对象上，而是一个独立的 `fyne.Animation`：`fyne.NewAnimation(d, fn)` 接收时长与一个以 0 到 1 为参数的回调，由驱动的 `StartAnimation` 驱动，曲线是 `AnimationCurve` 类型的函数，内置线性、缓入、缓出、缓入缓出四种。想让一个对象移动，就在回调里按进度改它的位置并刷新。不需要动画时可以用 `no_animations` 标签整体关掉非必要动画。

## 布局与样式系统

**布局是接口，容器是组合。** `layout` 包的十一个源文件提供十种标准布局，与文档一一对应：水平与垂直的 Box、Border、Center、Form、Grid、GridWrap、Padded、RowWrap（2.7 新增）、Stack（2.4 之前叫 Max，发布说明："The `Max` container and layout have been renamed `Stack` for clarity"）。`container` 包为每种布局配了快捷构造函数：`NewHBox`、`NewVBox`、`NewBorder`、`NewCenter`、`NewForm`、`NewGridWithColumns`、`NewGridWithRows`、`NewAdaptiveGrid`、`NewGridWrap`、`NewPadded`、`NewStack`、`NewWithoutLayout`，再加 `NewHScroll`、`NewVScroll`、`NewHSplit`、`NewVSplit`、`NewAppTabs`、`NewDocTabs`、`NewNavigation`、`NewClip`、`NewInnerWindow`、`NewMultipleWindows`、`NewThemeOverride`。复杂界面靠嵌套：一个 Border 容器的中间放一个 VBox，VBox 里再放 Grid。没有约束求解器，没有 CSS 选择器，也没有声明式的布局语言。

布局算法是自下而上的两遍：先问每个子节点的 `MinSize()`，布局按各自规则算出容器的最小尺寸；窗口默认就开成内容的最小尺寸——"By default a window will be the right size to show its content by checking the `MinSize()` function"，再大一点的尺寸由你 `Resize`。排版出错时用 `debug` 标签看框线，2.4 的发布说明："Layout debugging (with `-tags debug` build flag)"。

**样式不在控件上，在主题里。** 控件设计文档有一句话是理解 Fyne 的钥匙："the API is all about behaviour and state - but very little that controls the actual look of an element. This is by design."。你不能给单个按钮改背景色、圆角或字体——没有样式属性，没有类名，没有内联样式。能调的只有控件自己的几个枚举：`Button` 的 `Importance`（低、中、高、危险、警告、成功六档）、图标位置、对齐，`Label` 的 `Importance` 与文字大小（2.6），`Entry` 的 `TextStyle`。要改观感只有两条路：换整个主题，或者自己写控件。

主题接口只有四个方法（`extend/custom-theme.md`）：

```go
type Theme interface {
	Color(ThemeColorName, ThemeVariant) color.Color
	Font(TextStyle) Resource
	Icon(ThemeIconName) Resource
	Size(ThemeSizeName) float32
}
```

颜色、字体、图标、尺寸都是按名字查表。变体只有明与暗两种（`ThemeVariant`），跟随系统设置，也可以用 `FYNE_THEME=light` 强制。自定义主题的推荐写法是只覆盖要改的项，其余回落到默认主题。主题可以按容器分组覆盖：2.5 的发布说明 "ThemeOverride container for grouping items with a different theme"，同版本起控件应当用 `theme.ForWidget()` 取主题而不是 `theme.Default()`。主题也可以用 JSON 描述（2.2 "Allow dynamic themes via JSON templates"，2.7 加了带回落的 `FromJSONWithFallback`）。间距是硬约定：布局用 `theme.Padding()`，标准值是 4；控件内容内缩用 `theme.InnerPadding()`，标准值是 8——文档要求自定义控件沿用，否则与标准控件对不齐。

**字体的三层来源。** 发行包里自带 Noto Sans 的四个字重、DejaVu Sans Mono、Inter、一套符号字体与 EmojiOneColor，所以默认情况下不依赖系统字体，`no_emoji` 标签可以剔掉表情字体换更小的二进制。2.5 起允许指定自己的字体资源，并在内置字体缺字形时回查系统字体："Look up system fonts for glyphs that cannot be found embedded"。文本排版走 `go-text/typesetting`（排版整形与断行）与 `go-text/render`（光栅化），两者由同名的 go-text 组织维护（本文没有核对它与 Fyne 维护者的重叠）。

**国际化的位置也在这里。** 2.5 起工具包自带的字符串有十五种语言的翻译，文件在 `lang/translations/` 下，含简体中文。应用自己的字符串用 `lang.L("...")` 标记，译文是按语言子标签命名的 JSON 文件，经 `//go:embed` 嵌入后一句 `lang.AddTranslationsFS` 加载；文档说这些文件 "can be crowd-sourced by popular platforms like Weblate"。需要注意的是这只覆盖文字，不覆盖布局镜像：源码里检索 right-to-left、bidi、TextDirection 都没有命中，Fyne 没有从右到左排版的开关。

## 文本、输入法与无障碍

**文本控件。** `Label` 显示单段文字；`RichText` 显示带样式的分段内容，并能直接从 Markdown 生成（`widget.NewRichTextFromMarkdown`），2.8 起支持表格、任务列表、删除线、嵌套列表与引用；`TextGrid` 是等宽的字符网格，适合终端与代码；`Entry` 是输入框，有多行、密码、校验（配合 `data/validation`）、撤销重做（2.5）、光标动画等变体与能力；`Label` 自 2.6 起也能选中复制。2.8 加了下划线与删除线两种文字样式。

**非拉丁文字是逐步修出来的。** v2.3.0 的发布说明写着 "Improved text handling to support non-latin alphabets"，同一份说明的修复列表里有 "Displaying unicode or different language like Bengali doesn't work (#598)"；v2.5.0 修了 "Kannada characters not rendering correctly (#2654)"；v2.8.3 修了一条对中文用户很要紧的问题："For some CJK strings, fallback font selection oscillates between two fonts every character or few (#6450)"。持续集成在 Linux 上显式安装了 `fonts-noto-cjk`，说明中日韩文字的回归是被测到的。

**输入法：没有接口，只有透传。** Fyne 自己没有预编辑（preedit）文本、没有候选窗定位、没有输入法开关的 API。桌面端的文字输入走 GLFW 的字符回调：`window_desktop.go` 里注册 `win.SetCharCallback(w.charInput)`，`window.go` 的 `processCharInput` 把收到的 rune 交给焦点对象或画布级的 `OnTypedRune`。注释说得很清楚："Characters do not map 1:1 to physical keys, as a key may produce zero, one or more characters."。这条通道对已经上屏的文字是通的——输入法把组合好的汉字当作字符事件送进来，`Entry` 就能收到。不通的是组合过程本身：预编辑文本不会显示在输入框里，候选窗的位置 Fyne 管不了。Android 驱动里对应的位置留着一句话："Software keyboard input, leaving for scribe/IME."

社区为这件事努力过。2024-02-06，一位第三方作者提交了 PR #4614 "Add IME support"，正文写道："As everyone knows, fyne does not currently support IME. This is fundamentally caused by the fact that glfw does not support IME, and cannot be resolved by fyne's efforts alone."，办法是同时改 go-gl/glfw 和 Fyne，支持 Windows、macOS、Linux（X11 与 Wayland），不支持 Android 与 iOS。这个 PR 在 2025-09-06 关闭，没有合并。它要修的 #618 "The input method is located outside the app" 开于 2020-01-15，2026-12-05 仍然开放，标签是 Internationalisation 与 information-needed。2026-10-15 又有人开了 #6606，标题是 "Chinese IME candidate window is positioned at the top-left instead of below the focused Entry/search box"，正文里写 "I am a Chinese user, and the app I am developing with Fyne needs to support Chinese input."，四天后作为 #618 的重复关闭。另一个开放中的 #2777（2022-02-14）报告 "Chinese input method string truncated when typing into `widget.NewEntryWithData' "。结论：中文能输入，但输入体验不达标，而且框架层面没有可用的接口去修（我的判断）。对一个以国际化为卖点的工具包，这是最名不副实的一处。

**无障碍：2.8 起步，默认关闭。** 公开接口只有一个：控件实现 `fyne.Accessible`，提供 `AccessibilityLabel()` 与 `AccessibilityRole()`。角色是字符串枚举，总共四种：`button`、`container`、`link`、`text`。没有复选框、单选、开关、滑块、表格、标题、菜单这些角色，读屏软件只能把 Fyne 应用读成一堆按钮和文本。整个功能藏在 `accessibility` 构建标签后面，发布说明："Adding accessibility support (currently off by default, use -tags accessibility to test)"。

平台实现看构建标签就够了。macOS 是 `accessibility && darwin`，经 cgo 链接 Foundation、AppKit、ApplicationServices，角色映射为按钮对应按钮、文本对应静态文本、链接对应按钮、其余一律编组；Windows 是 `accessibility && windows`，链接 ole32 与 oleaut32，逐层遍历画布内容、菜单与所有覆盖层收集元素，注释写 "Use flat model: skip containers, only add leaf elements"；iOS 与 Android 各有一个文件，分别经 UIAccessibility 与 JNI 上报。Linux 没有实现：`accessibility_notdarwin.go` 的标签是 `!accessibility || (!darwin && !windows)`，三个函数体都是空的。v2.8.0 的发布说明提到 "Linux Wayland testing of Accessibility"，但源码里没有 AT-SPI 的桥接文件。

成熟度可以从一个细节看出：2026-10-11 提交、目前仍开放的 PR #6598 "Improve macOS accessibility responsiveness"，正文说 "AX requests are answered promptly instead of once per frame tick"——现有的 macOS 桥只在每帧绘制之后处理一次读屏请求，而静止的窗口按前面讲的机制根本不重画，读屏软件要等动画或重绘才有回应。这个 PR 的做法是在两帧之间用 `glfw.WaitEventsTimeout` 等待原生事件。它在修的方向是对的，也说明这一层还在打地基。

## 组件与平台能力清单

**控件。** `widget` 包五十来个源文件。文档的控件清单分三组：标准控件二十一个（Accordion、Activity、Button、Card、Check、Entry、FileIcon、Form、Hyperlink、Icon、Label、PopUp、Progress bar、RadioGroup、RichText、Select、SelectEntry、Separator、Slider、TextGrid、Toolbar），集合控件四个（List、Table、Tree、GridWrap），容器控件六个（AppTabs、Clip、DocTabs、Navigation、Scroll、Split）。源码里还有文档清单没列的 Calendar 与 DateEntry（2.6）、Markdown 渲染、菜单与弹出菜单。集合控件按需创建条目，源码注释写 "List is a widget that pools list items for performance"，文档对 `Table` 的描述是 "provides a high performance scrolled two dimensional display of many sub-items"。

**对话框。** `dialog` 包近三十个文件：确认、信息、错误、输入、表单、自定义、颜色选择器、进度与不确定进度、文件打开与保存、文件夹选择。文件对话框在每个平台各有实现——macOS 原生面板、Windows 原生对话框、Linux 的 XDG 门户与 Flatpak 分支、移动端与 Web 各一份。

**窗口与桌面能力。**

| 能力 | 状态 | 依据 |
|---|---|---|
| 多窗口 | 内建 | `App.NewWindow`；`SetMaster` 决定关哪个窗口退出应用 |
| 主菜单 | 内建 | `Window.SetMainMenu`；macOS 默认用原生菜单条，`no_native_menus` 标签可关 |
| 系统托盘 | 内建（2.2） | `desktop.App` 的 `SetSystemTrayMenu`、`SetSystemTrayIcon`、`SetSystemTrayWindow`（2.7，左键单击显示窗口） |
| 窗口置顶与定位 | 内建（2.8） | `desktop.Window` 的 `RequestAlwaysOnTop`、`RequestPosition`、`RequestFullScreenSecondary` |
| 通知 | 内建 | `App.SendNotification`；2.8 起有 `ScheduleNotification` 与 `CancelScheduledNotification` |
| 剪贴板 | 内建 | `App.Clipboard()`，窗口级接口已弃用 |
| 快捷键 | 内建 | `Canvas.AddShortcut`、`ShortcutHandler`、`desktop.CustomShortcut` |
| 文件拖入 | 内建（2.4） | `Window.SetOnDropped(func(Position, []URI))` |
| 对象拖拽 | 内建 | `Draggable` 接口与 `Dragged`、`DragEnd` |
| 打开链接 | 内建 | `App.OpenURL` |
| 偏好设置 | 内建 | `App.Preferences()`，需 `app.NewWithID` 提供唯一 ID；2.4 起支持列表 |
| 密钥存储 | 2.9 才有 | `App.SecretPreferences`，develop 分支已可见，未发布 |
| 云同步 | 内建（2.3） | `App.SetCloudProvider` 与 `fyne.io/fyne/v2/cloud` 包 |
| 缓存目录 | 内建（2.8） | `App.Cache()`，可被系统清理的临时文件 |
| 应用元数据 | 内建 | `App.Metadata()` 读 `FyneApp.toml` |
| 单实例、登录启动、应用内更新、全局快捷键、深链接 | 没有 | 全部 Go 源码检索 `single.instance`、`autostart`、`updater`、`global.hotkey`、`deep.link` 均零命中 |

通知的实现细节值得一读，因为它是 Fyne "每个平台自己写一遍"风格的样本。Windows 用一段 PowerShell 脚本拼出 toast 的 XML 再调用系统 API；macOS 的回落路径是 AppleScript，模板是 `display notification "%s" with title "%s"`，不静音时再拼上 ` sound name "default"`；Linux 走 D-Bus 的 `org.freedesktop.Notifications.Notify`，带 `suppress-sound` 或 `sound-name` 提示。两条平台限制写在注释里：门户接口 "does not expose a sound option yet, so [fyne.Notification.Silent] has no effect here"；"The freedesktop notification spec has no scheduling primitive, so scheduled notifications use the in-process scheduler with cache-backed persistence."

### 图片查看、视频播放与音频

**图片。** `canvas.Image` 有四种填充模式：拉伸（默认，不保比例）、包含、原始尺寸、裁切填满（2.7 新增，注释是 "ImageFillCover maintains the image aspect ratio whilst filling the space."）。缩放滤镜三档：平滑、最近邻、最快——"ImageScaleFastest will scale the image using hardware GPU if available"。解码器内置 JPEG 与 PNG（源码里匿名导入并注明 "avoid users having to import when using image widget"），SVG 经 `fyne-io/oksvg`，其他格式靠 `fyne-io/image`。2.8 起图片可以带圆角。

**看图控件没有。** 控件清单、附加组件目录、fyne-x 三处都没有可缩放平移的看图器。`Scroll` 容器加一张 `ImageFillOriginal` 的图片能得到可滚动的大图视图，但缩放要自己处理指针事件与 `Resize`。应用目录里倒是有第三方的图片浏览器。

**视频与音频：核心不支持。** 全仓库检索 `video` 只命中主题里的文件类型图标名（比如 `IconNameMediaVideo`）、演示程序的标签页图标与 `FileIcon`；没有任何解码或播放的包。音频同理，只有 `FileAudioIcon` 这个图标名，通知提示音交给操作系统。fyne-io 组织下没有媒体仓库。官方博客与文档也没有承诺过路线图。

**WebView：核心没有，附加组件有第三方的。** 全部 Go 源码检索 `webview` 零命中。addons.fyne.io 收录了一个 ApptrixAI 的组件 `apptrix.org/components/widget/webview`，描述是 "A rich web widget using system web libraries"，登记日期 2026-04-23。它不在 fyne-io 名下，成熟度本文没有核实。

这一节的结论与 GPU 自绘路线的其余框架一致：图片显示是开箱即用的，播放与网页都要自己接第三方库。Fyne 的特别之处是 `canvas.Shader` 与 `Raster` 两个口子留得干净——解码好的一帧图像塞给 `Image` 或 `Raster` 就能显示，做自定义的视频渲染（比如把解码器的输出帧画上去）在架构上没有障碍，只是播放器本身要自己写。

## 开发体验与工具链

**上手成本很低。** README 的第一个程序八行：`app.New()`、`a.NewWindow("Hello")`、`w.SetContent(...)`、`w.ShowAndRun()`，用 `go run main.go` 跑。README 写 "Fyne is designed to be really easy to code with."，前提是三样东西："To develop apps using Fyne you will need Go version 1.22 or later, a C compiler and your system's development tools."。cgo 是硬依赖：GLFW 与各平台的原生对话框、菜单、通知都要经 C 与 Objective-C、Java 胶水。首次编译有一次性成本，README 的提示是 "The first compilation of Fyne on Windows _can_ take up to 10 minutes, depending on your hardware. Subsequent builds will be fast."。

文档自己也有不一致的地方：快速上手页写 "Fyne requires 3 basic elements to be present, the Go tools (at least version 1.19)"，而 README 与 `go.mod` 都是 1.22。

**命令行工具 `fyne`。** 源码在独立的仓库 `fyne-io/tools`，安装方式是 `go install fyne.io/tools/cmd/fyne@latest`。`cmd/fyne/main.go` 里注册的子命令依次是 `init`、`env`、`build`、`package`、`release`、`install`、`serve`、`translate`、`version`、`bundle`。工具的版本号与工具包无关——工具最新是 v1.7.5（2026-11-27），工具包是 v2.8.3，两条线各自前进。2026 年工具的几个版本名本身就是一份平台适配清单：v1.7.3 "Play Store compatibility, version updates and some fixes"（09-30）、v1.7.4 "App Store compatibility, splash screen, build improvements, and fixes"（10-23）、v1.7.5 "Support for XCode27, universal binaries, and some fixes"（11-27）。

**应用元数据 `FyneApp.toml`。** 自 `fyne` 命令的 v2.1.0 起支持，文件放在 `main` 包所在目录：

```toml
Website = "https://example.com"

[Details]
Icon = "Icon.png"
Name = "My App"
ID = "com.example.app"
Version = "1.0.0"
Build = 1
```

有了它，打包与上架命令里的大部分参数可以省略；Linux 与 BSD 可以另加 `[LinuxAndBSD]` 一节描述 desktop entry；迁移开关放在 `[Migrations]`。2.5 的发布说明写 "FyneApp.toml will now be loaded with `go build`"，而 `App.Metadata()` 的接口注释仍然提醒，直接用 `go build` 构建时元数据 "may cause this to be unavailable"，两处说法有出入。

**编译标签。** 文档列出的标签共十个：`debug`（显示布局框线）、`flatpak`（Flatpak 沙箱适配）、`gles`、`hints`、`mobile`（在桌面窗口里模拟手机）、`no_animations`、`no_emoji`、`no_metadata`、`no_native_menus`、`wayland`。源码与持续集成里还有文档没列的 `accessibility`、`ci`、`no_glfw`、`migrated_fynedo`。`go run -tags mobile main.go` 是在桌面上预览手机布局的捷径。

**交叉编译要过 cgo 这一关。** 文档："Cross compiling with Go is designed to be simple ... Unfortunately when using native graphics calls the use of CGo in Fyne makes this a little harder."，必须设 `CGO_ENABLED=1` 并备好目标平台的 C 编译器。项目给出的答案是 fyne-cross：用 Docker 镜像装好 Linux、MinGW、FreeBSD 与 macOS SDK，"along with the Fyne requirements"，覆盖 darwin、linux、windows、freebsd 各架构以及 android 与 ios，限制是 "iOS compilation is supported only on darwin hosts."。最新版 v1.6.3（2026-07-31）。

**没有热重载。** 源码与文档里检索 `hot.reload`、`live.reload` 都是零命中，`fyne` 命令也没有 watch 类子命令。开发循环就是改代码、`go run`、看结果，靠 Go 编译器的增量构建速度撑着。

**周边工具。** `fyne_settings` 是管理主题与缩放的全局设置的图形界面；`fyne_demo` 是官方演示程序（`go install fyne.io/demo@latest`）；`Defyne` 是组织名下的可视化 IDE（242 star）；`fyne bundle` 把任意文件转成 Go 源码；`fyne translate` 辅助生成翻译文件；构建命令带 `--pprof` 可以打开性能剖析。文档站有 459 个 Markdown 页面，其中 355 页是 API 参考，全部英文，没有译本；旧的 developer.fyne.io 域名下还存着 1,751 页各版本的 API 存档与教程。

## 测试体系

测试是 Fyne 设计里花过力气的地方，控件与渲染器分离的主要理由就是这个。架构文档："This makes it much easier to test, in fact full applications can be run through unit tests in memory without ever having to render the app."；测试教程："By separating component logic from its rendering definition we can load applications without actually displaying them and test the functionality completely."，并且 "these tests all run without displaying a window or stealing your mouse - this is another benefit of the Fyne unit testing setup."。

`fyne.io/fyne/v2/test` 包二十来个文件，提供的东西分四类。第一类是替身：`test.NewApp()`、`test.NewWindow()`，以及 2.5 起自动释放资源的 `test.NewTempApp()`、`test.NewTempWindow()`。第二类是输入模拟：`test.Type`、`test.Tap`、`test.TapAt`、`test.DoubleTap`、`test.Drag`、`test.Scroll`、`test.FocusNext`。第三类是断言：`test.AssertRendersToMarkup` 与 `AssertImageMatches` 把渲染结果转成 SVG 标记或图像与基准文件比对，2.6 又加了 `RenderToMarkup` 与测试对话框的 API，2.8 加了 `AssertNotificationScheduled`，另有 `AssertNotificationSent`。第四类是画布与驱动替身：`test.NewCanvas()`、`test.NewDriver()`，可以指定用软件绘制器。

仓库自己的测试跑在持续集成里（`.github/workflows/platform_tests.yml`）：矩阵是 Go 版本（`go.mod` 声明的版本与 `stable` 各一列）乘以 ubuntu-latest、macos-latest、windows-latest，命令是 `go test -race -tags ... ./...`——带竞态检测器。Linux 上额外装 `xvfb`、Mesa、Wayland、X11、xkbcommon 的开发文件与 `fonts-noto-cjk`，在虚拟显示器里跑；标签是 `ci,migrated_fynedo`，macOS 与 Windows 另加 `no_glfw`。还有一个单独的 Wayland 任务，用 `go test -race -tags no_glfw,ci,wayland ./...`。除此之外有移动端测试、WebAssembly 构建测试（用 `GOOS=js GOARCH=wasm` 构建 `fyne_demo`）和一条静态检查流水线，用的是 `golangci-lint-action@v9`。README 挂着 Coveralls 的覆盖率徽章。贡献指南的要求是 "Everything should have a unit test attached (as much as possible, to keep our coverage up)"。

仓库里有八个基准测试文件：几何计算、富文本渲染、主题、文字缓存、滚动容器（桌面与移动各一份）、软件绘制、帧处理。它们是回归防护，不是给外人比较用的，结果从未公布。

## 打包、分发与更新

**桌面包。** `fyne package -os darwin -icon myapp.png` 生成 `myapp.app`；`-os linux` 生成 `myapp.tar.gz`，"contains a folder structure starting at usr/local/"；`-os windows` 生成带图标与元数据的 `myapp.exe`（要构建两次）。图标只给一张 PNG，`.icns` 与 `.ico` 的转换自动完成。`-release` 去掉调试符号以减小体积。`fyne install` 把应用装进系统的应用目录。`fyne package -os web` 生成 WebAssembly 版本。

**上架。** `fyne release` 负责签名与商店格式，文档分别给了三个商店的流程：macOS App Store 自 `fyne` 1.4.2 起支持，产出 `.pkg` 交给 Transporter；iOS App Store 自 1.4.1 起，产出 `.ipa`——README 的示例是 `fyne release -os ios -certificate "Apple Distribution" -profile "My App Distribution" -appID "com.example.myapp"`，随后 "The above command will create a '.ipa' file that can then be uploaded to the iOS App Store."；Google Play 产出 `.apk`，要求关闭 Play 应用签名自己管理密钥。Android 还能出 `.aab`（2.2）。

**移动端。** `fyne package -os android`、`-os ios`、`-os iossimulator` 分别产出 APK、真机包与模拟器包，`fyne install -os android` 直接装到设备或模拟器。上架与移动端构建依赖 Android SDK、NDK 与 Xcode；`fyne env` 用来打印这些工具链的环境信息。

**Linux 的特殊性。** Fyne 在 Linux 上有三种分发形态：tar.gz 解压到 `/usr/local`、Flatpak（`flatpak` 标签，组织下有 `flatpak_demo` 示范仓库）、AppImage（应用站有专门页面）。Wayland 自 2.8 起默认启用："Wayland is now supported by default and will automatically be picked at runtime"。

**交叉编译与持续集成。** fyne-cross 提供 Docker 化的交叉编译，适合在 Linux 构建服务器上一次产出全部平台。

**没有的：应用内更新。** 全部 Go 源码检索 `updater`、`auto.update` 零命中。更新靠各平台的商店机制或用户重新下载。也没有单实例与登录启动。对要脱离商店直接分发桌面应用的团队，这一圈要自己补。

**一个现实的教训来自最新版本。** v2.8.3 的发布说明只有一句话是重点："This release resolves a crash for iOS apps that was introduced by Xcode 27 (be sure to also upgrade your Fyne CLI tool)."——Xcode 升级导致 iOS 应用启动即被杀，修复同时涉及工具包与命令行工具。同一天发布的 `fyne` 工具 v1.7.5 标题里就有 "Support for XCode27"。依赖系统工具链的项目都会遇到这种事，发布说明没有写问题存在了多久；它说明 Fyne 的移动端构建对 Apple 工具链的版本是敏感的（我的判断）。

## 性能

Fyne 没有发布过任何带机器型号、版本号与数字的基准。能引用的只有发布说明里的定性或半定量宣称，以及源码里可以确认的机制。

**官方宣称**（均无测试条件）：

| 版本 | 宣称 | 出处 |
|---|---|---|
| v2.6.0 | "can see up to 3x speed increase depending on the number of graphical elements and how frequently they are updated"；版本名 "With v2.6.0 Fyne is faster than ever and passing Go's race checks too :)" | GitHub release |
| v2.7.0 | "Massive performance increases on rendering"；"optimisations galore in data handling, custom themes and TextGrid" | GitHub release |
| v2.3.4 | 版本名 "Memory usage improvements and reducing CPU for item moves" | GitHub release |
| v2.8.1 | 版本名 "Big performance boosts and lots of fixes" | GitHub release |
| v2.8.3 | "Performance boost in text and scroll and reduce memory used (#6602, #6640, #6655)" | GitHub release |

"快了三倍"是 2.6 最常被引用的数字，它说的是采用新线程模型后应用可能获得的提升，取决于界面元素数量与更新频率，而不是框架本身的速度。没有对照的方法学，也没有给出任何绝对值，应当理解为方向性描述（我的判断）。

**源码里可以确认的机制有五条。** 其一，脏标记：静止的窗口不重画，只有 `Refresh` 过的对象所在画布才在下一个时钟沿重绘。其二，多层缓存：渲染器、文字度量与字形图集、纹理、SVG 各有缓存，过期时间以分钟计。其三，批量提交：文字与矩形走图集和批量顶点缓冲，减少绘制调用。其四，集合控件虚拟化：万行列表只实例化可见行。其五，单协程模型去掉了 2.5 之前散布在控件里的锁，这多半是 "3x" 的主要来源（我的判断）。

**限制也来自同一处源码。** 60 Hz 的固定时钟意味着帧率上限是 60，与显示器无关；OpenGL 2.1 意味着没有现代 GPU 的实例化绘制与计算着色器；每个窗口一个画布、整棵树在主协程上遍历，意味着非常深的对象树在每次重排时的成本是线性的、不可并行的。开放的性能相关 issue 印证了薄弱环节：#3499 "v2.3.0 Performance and Memory issues"（2022-12-25 开，24 条评论）、#5297 "Long text in multiline word wrapped entries causes massive performance issues"（2024-12-05）、#6683 "Performance issue when a .png is used as icon in a long list"（2026-11-19）、#2803 "Improve web backend performance by using inkwasm"（2022-02-23）。长文本排版、列表里的位图图标、WebAssembly 后端是用户实际撞到的地方。

**与其他框架没有可比数据。** 本报告第 5 节的跨框架基准由 NSGo 作者所测，覆盖 NSGo、NSH、mygo、GPUI Kit，不含 Fyne。Tauri 的纵向基准也不含它。选型时要判断 Fyne 够不够快，只能在目标设备上用自己的界面原型实测，重点测三件事：万行级列表滚动、大段富文本渲染、连续动画时的 CPU 占用（我的建议）。

## 生态与社区

规模数据（2026-12-05）：GitHub 28,874 star、1,591 fork；默认分支近 52 周 1,526 次提交，最近四个完整周分别是 39、12、16、16 次；开放 issue 649 个、开放 PR 95 个，已关闭 issue 2,768 个、已关闭 PR 2,827 个；Go 模块代理上有 131 个版本（46 个正式版与 85 个候选版），Go 不公布下载量，star 是唯一的热度指标。

**组织与周边。** fyne-io 名下 44 个公开仓库。与工具包直接相关的有：`examples`（640 star）、`fyne-x`（社区扩展，357 star）、`systray`（372 star）、`fyne-cross`（交叉编译，318 star）、`tools`（命令行工具，29 star）、`mobile`（gomobile 的分支）；应用有 `terminal`（331）、`defyne`（IDE，242）、`calculator`、`solitaire`、`pixeledit`、`fin`；站点与文档有 `fyne-io.github.io`、`docs.fyne.io`、`developer.fyne.io`、`apps.fyne.io`、`addons.fyne.io`；底层库有 `image`、`oksvg`、`gl-js`、`glfw-js`、`go-locale`。文本排版用的 go-text 系列不在组织名下，但同样是核心维护者在做。

**应用目录。** apps.fyne.io 收录 247 个应用条目，官方博客在 2026-03-08 庆祝过 "200 Open Source Apps"。目录里既有终端、登录管理器这类系统工具，也有 DICOM 查看器这类专业软件。它证明的是有人在用 Fyne 交付产品，而不是有多少人在用——目录靠提交收录，没有下载量数据。

**附加组件。** addons.fyne.io 收录 17 个条目：终端、动图、地图、波形显示、歌词、日期选择、自动补全输入框、图表、颜色标签、图片按钮、点云查看器、聊天与消息气泡等。其中地图、动图、自动补全来自 fyne-x。fyne-x 的自我定位很克制："This is in early development and more information will appear soon."，代码 "is intended to be production ready, but may be lacking some desirable functional features"，整体 "should be considered a work in progress"，并且 "serious consideration will be given to backward compatibility, but compatibility is not guaranteed"。它提供的 Responsive 布局按 bootstrap 的断点（576、768、992、1200 像素）响应窗口宽度，这是核心布局里没有的能力。

**社区渠道。** Gophers Slack 的 `#fyne` 频道是主阵地，贡献者另有 `#fyne-contributors`，决策投票在 `#fyne-votes`。GitHub Discussions 开着。赞助走 GitHub Sponsors 与官网的直捐。FyneConf 是年会，官网的活动页记录了 2019 到 2025 年间的若干届。

**治理。** 贡献指南的决策流程只有四条："Any decisions or votes will be opened on the #fyne-votes Slack channel and follows lazy consensus."；"Any contributors not responding in 4 days will be deemed in agreement."；"Any PR that has not been responded to within 7 days can be automatically approved."；"No functionality will be added unless at least 2 developers agree it belongs."。还有一条针对跨平台的提醒：新功能通常被要求在多个桌面与移动平台上都能工作。投票发生在 Slack 上，仓库里看不到过程；组织下虽有 `proposals` 仓库，只有 cloud、oscode、richtext 三份提案。这是与在 GitHub 上公开做 RFC 的项目最大的差别（我的判断）。

**维护者集中度。** 243 名贡献者中，andydotxyz 一人 6,897 次提交，第二、三名合计 3,111 次；前 3 名占前 10 名提交的 86%；63 个 release 里 62 个由首位发布。这个集中度与 Wails 相当，高于 Tauri，低于单人项目。好处是方向稳定、发布不僵持，风险是关键人物的风险——Fyne 没有公开的接班或共同维护者制度（我的判断）。值得注意的是 Jacalz 与 toaster 两位的提交量都在 1,500 上下，是实质上的第二、第三维护者， releases 的发布权集中在首位手里。

**商业面。** Fyne Labs 赞助过 FyneConf，并以自己的名义维护 Nomad、Notes、DICOM 查看器三个应用；没有付费支持、企业版或双许可的公开报价。官网的诉求是捐赠与赞助："we continue to ask for donations to the project"。

## 版本演进与 API 稳定性

大版本脉络（GitHub releases）：

| 版本 | 日期 | 要点 |
|---|---|---|
| v1.0.0 | 2019-03-19 | 首个正式版；画布与控件 API、明暗主题、OpenGL 驱动、打包工具 |
| v1.2.0 | 2019-12-13 | 移动端支持 |
| v2.0.0 | 2021-01-25 | 导入路径改为 `/v2`；数据绑定、存储仓库、动画、新主题 API；多处不兼容改动 |
| v2.2.0 | 2022-06-07 | 系统托盘、Web 驱动技术预览、JSON 主题、`.aab` |
| v2.3.0 | 2022-12-24 | 新主题、改进的非拉丁文字处理、云集成 |
| v2.4.0 | 2023-09-01 | 圆角、表情、表头、GridWrap、拖放入窗口、布局调试 |
| v2.5.0 | 2024-07-14 | 国际化、系统字体回查、Wayland 与 Web 补完、内嵌窗口容器 |
| v2.6.0 | 2025-04-10 | 单协程线程模型与 `fyne.Do`；迁移机制；Calendar 与 DateEntry |
| v2.7.0 | 2025-10-16 | 圆弧、多边形、正方形图元；Navigation 与 Clip 容器；embedded 驱动 |
| v2.8.0 | 2026-07-11 | 着色器、贝塞尔曲线、模糊、椭圆；定时通知；无障碍（默认关闭）；`desktop.Window` |
| v2.8.3 | 2026-11-27 | 最新稳定版；修复 Xcode 27 导致的 iOS 启动崩溃 |

发布节奏八年没有断过。v2.0 之后的功能版本间隔分别是 8、8.5、6.5、8、10.5、9、6、9 个月，中位数约 8.5 个月；每个功能版本之后跟着三到五个修复版本，间隔一到三个月。63 个 release 里有三个版本号被跳过（没有 v1.3.1、v2.2.3、v2.4.2）。

**不兼容改动的处理方式变了。** v2.0.0 是一次性的清账，发布说明的标题就是 "Changes that are not backward compatible"：坐标从整数改为 `float32`、旧主题接口改名为 `LegacyTheme`、对话框创建后不再自动显示、`Entry` 自带滚动、iOS 上的偏好设置在升级时丢失。此后 v2 线内的改动分三类。第一类是改名并保留说明，例如 `Max` 改 `Stack`（2.4）、`Polygon` 改 `RegularPolygon`（2.8），都写在发布说明的 Changed 一节。第二类是行为变化：2.8 起 `Circle` "is now always a circle filling centrally in the space"、弹出层默认不再带内边距、Wayland 默认启用。第三类是靠迁移机制放行的大改动，目前只有 2.6 的线程模型一例，2.9 起成为默认。

**最低 Go 版本一路向上。** 2.4 要求 1.17，2.5 要求 1.19，2.8 要求 1.22，并且 2.8 因此放弃了旧系统："Fyne now requires Go 1.22 as a minimum version, as a result we no longer support windows 7 or 8 and macOS 10.14 or earlier."。官方 wiki 的平台页仍写着 "macOS (10.13+)" 与 "Windows (7+)"，没有跟着更新。

**安全维护承诺是一句话，表格没跟上。** `SECURITY.md` 写 "Minor releases will receive security updates and fixes until the next minor or major release."，支持表却停在 2.6.x。`gh api repos/fyne-io/fyne/security-advisories` 返回空数组——截至 2026-12-05 没有任何已发布的安全通告。对一个不加载远程内容、不执行脚本、不内嵌网页的工具包，这个记录可信；攻击面主要在它解析的东西上——SVG（oksvg）、图片解码器、Markdown——而这些都是进程内的库，风险模型与 WebView 类框架完全不同（我的判断）。

**下一个版本的迹象。** develop 分支上标着 `Since: 2.9` 的注释已有三十多处，比较显眼的有三处：`App.SecretPreferences`（注释写它 "has the same API as [App.Preferences] but the values are kept out of the plain text preferences file"，有系统安全存储时用 "the Keychain on iOS and macOS (when running from an app bundle), the Android Keystore and the Data Protection API on Windows"）、`Notification.Silent`、以及线程模型转为默认。Go 模块代理上已有 v2.8.4 的两个候选版，说明 2.8 线还在维护。

## 与相关框架的对比

与报告内其它框架的对照（Fyne、Wails、Slint 为 2026-12-05 数据；mygo、iced 见各篇明细与总览，2026-11-25）：

| 维度 | Fyne | mygo | Slint | iced | Wails |
|---|---|---|---|---|---|
| 语言 | Go | Go | Rust 核心 + C++ / JS / Python 绑定 | Rust | Go |
| 渲染 | 自绘：OpenGL 2.1 / GLES 3.1 | GPU 自绘，或系统 WebView | 自绘：FemtoVG / Skia / 软件 | 自绘（wgpu 或 CPU 软渲染） | 系统 WebView |
| 界面描述 | Go 代码组合控件与容器 | Go 代码，或 HTML / CSS | `.slint` 声明式语言 | Elm 架构，Rust 写视图 | HTML / CSS / JS |
| 更新模型 | 显式 `Refresh()` 加数据绑定 | 声明式 UI 树 | 属性绑定，惰性细粒度 | Model / Update / View | 前端框架自管 |
| 内置组件 | `widget` 包五十来个源文件，Material 风格单一观感 | 自带控件集 | `std-widgets` 29 项，五套样式 | 基础组件，无样式系统 | 无，靠前端生态 |
| 视频与音频 | 不自带，核心不支持播放 | **自带** `ui.Video` 与 `audio` 包 | 不自带 | 不自带 | WebView 的 HTML5 媒体 |
| WebView | 核心没有，有第三方附加组件 | **自带** | 不自带 | 不自带 | 即窗口本体 |
| 平台 | 桌面（含 BSD）、Android、iOS、Web、嵌入式 | 桌面、iOS、Android | 桌面、Android、iOS、Web、嵌入式 Linux、MCU | 桌面、Web | 桌面（移动实验性） |
| 许可证 | BSD-3-Clause | MIT | 三选一（GPLv3 / Royalty-free / 商业） | MIT | MIT |
| 稳定性 | v2.8.3 稳定，v2.0 于 2021-01 | v0.10.0，无稳定 API | 1.x 稳定，1.0 于 2023-04 | 0.14.0，自述 experimental | v3.1.0 稳定，v3 于 2026-10 转正 |
| Star / 最新版 | 28,874 / v2.8.3 | 6,814 / v0.10.0 | 24,823 / 1.19.1 | 32,121 / 0.14.0 | 37,273 / v3.1.0 |

文字分析。**与 mygo**：两者都是 Go，都是同一个人群的目标方案，路线却相反。mygo 才两个多月历史，自带视频、音频与 WebView，支持不依赖 cgo 的平台调用；Fyne 有八年历史、稳定的 2.x API、BSD 许可与完整的上架流程，但媒体与网页全部缺席，且离不开 cgo。要播视频、嵌网页、做富媒体产品，现阶段只有 mygo 一个 Go 方案；要做观感统一、跨桌面与手机、三年后还能编译的工具类应用，Fyne 的确定性高得多（我的判断）。

**与 Slint**：两者都是不借浏览器引擎的自绘方案。差别首先在语言与许可——Fyne 用 Go 写，BSD-3-Clause，没有署名或付费条件；Slint 的核心是 Rust，界面是独立的声明式语言，桌面应用免费但必须署名，嵌入式要另做选择。其次是覆盖面：Slint 从桌面铺到 MCU，有声明式语言、LSP、实时预览与设计工具链；Fyne 用 Go 代码拼界面，最低做到树莓派一类带 OpenGL ES 的设备，没有设计工具。再次是成熟度的分布：Fyne 的无障碍与 Slint 走的 AccessKit 相比起步晚、覆盖窄、默认关闭；两者的输入法都没有框架级接口。

**与 iced、egui**：同属自绘，差别在语言生态与取舍。iced 用 wgpu，能吃到现代图形 API 的能力，还自带看图控件；Fyne 守着 OpenGL 2.1 换取最老硬件上的可运行性，并有移动端与 Web 两个正式驱动。egui 的即时模式对工具类界面最快上手；Fyne 是保留式控件树加显式刷新，更接近传统控件工具包的写法。

**与 Wails**：同为 Go，Wails 把界面交给系统 WebView 与 Web 前端，适合已有前端团队的桌面应用；Fyne 自己画，不依赖系统浏览器引擎，包体与内存的可预期性更好，但没有 Web 生态、没有 HTML5 媒体、也没有富文本渲染引擎（Markdown 渲染是 Fyne 自己做的子集）。Wails 的 v3 才转正六周，Fyne 的 v2 线已稳定将近六年——两者处在相反的生命周期阶段。

还有两个问题是官方文档不会替你回答的。第一是**"观感统一"值不值这个价**。Fyne 在所有平台上长得一样，也就意味着它在哪个平台上都不像原生应用：macOS 上没有原生的工具栏与交通灯按钮布局，Windows 上没有 Fluent 风格，Android 上不是 Material 组件。工具类与内部应用不在意这个；面向大众消费者的产品要在意（我的判断）。第二是**输入法这一关过不过得去**。中文、日文、韩文用户占 Fyne 目标用户的一大块，而候选窗位置、预编辑显示这两件事六年没有解决，#618 从 2020 年开到现在。产品面向 CJK 用户就要先做输入法验收，再谈别的（我的建议）。

## 风险、局限与适用建议

风险清单（按严重度）：

1. **输入法没有框架级接口。** 预编辑文本不显示、候选窗位置不可控、相关 issue 开放多年，第三方补丁未合并。面向 CJK 用户的产品必须先做真机验收。
2. **无障碍刚起步。** 2.8 才加入，默认关闭，四种角色，桌面只有 macOS 与 Windows 两座桥，Linux 没有实现，macOS 的响应性能还有待修的 PR。
3. **媒体能力空白。** 不播视频、不放音频、核心没有 WebView；看图控件也没有。
4. **没有性能数据。** 官方只有定性与"最多三倍"的宣称，开放的性能 issue 集中在长文本、列表位图与 Web 后端；帧率写死 60 Hz；图形接口停在 OpenGL 2.1。
5. **cgo 是硬依赖。** 需要 C 编译器与各平台开发工具，交叉编译要过额外一关，首次编译慢；不能用于没有 C 工具链的环境。
6. **维护者集中。** 一人占前 10 名提交的 59%，62 个 release 由同一人发布，决策投票在 Slack 上进行，外部看不到过程。
7. **应用外壳能力缺口。** 没有单实例、登录启动、应用内更新、全局快捷键、深链接；安全支持表停在 2.6.x，文档里的 Go 版本要求与 README 不一致，wiki 的平台页没有随 2.8 更新。
8. **观感不随平台。** 单一 Material 风格主题，控件不可单独改样式；要做平台质感只能自己写控件。

适合：Go 团队做跨 Windows、macOS、Linux、Android、iOS 的工具类应用与内部工具；希望一份代码同时在桌面、手机和浏览器里跑的产品原型；需要从应用直接打包上架 App Store 与 Google Play 的小团队；看重许可干净、不想要署名或付费条件的闭源或开源项目。不适合：面向大众消费者、要与原生应用比质感的作品；输入法与读屏是硬指标的产品；要播视频、放音乐、嵌网页的应用（选 mygo、Tauri 或 Wails）；需要现代图形 API 的高性能渲染（选 iced、GPUI 系或自己接 wgpu）；没有 C 工具链的构建环境。

选型建议：先用一个周末把现有的一屏界面用 Fyne 写出来，评估 Material 风格的控件观感与 `Theme` 接口够不够用；然后在目标平台上做三项验收——中文输入法（候选窗位置与预编辑）、系统缩放到 150% 与 200% 的清晰度、万行列表的滚动；移动端要尽早跑一次 `fyne release` 的完整上架流程，因为工具链版本（Xcode、NDK）的兼容问题是这个项目实际出问题最多的地方；长期项目在 `FyneApp.toml` 里启用 `fyneDo` 迁移并盯住每年一到两次的功能版本。一个具体的画像：三个人的 Go 小团队，给客户做一套要在 Windows 办公机、Mac 笔记本和 Android 平板上运行的巡检与填报工具，界面是表单加列表加图表，不需要视频，也不在乎不像系统自带应用——这正是 Fyne 的主场。反过来，手里已经有一套 Web 前端的团队，用 Wails 出活更快；只做桌面小工具的个人开发者用 Fyne 也够用，只是用不上它跨平台的那部分价值（我的判断）。

## 参考资料与核实说明

数据采集时间：2026-12-05。本地材料（均只读使用，位于 `/tmp/gui-research-2026-12-05/`，为临时目录；未构建、未运行任何 Fyne 程序）：

- 主仓浅克隆（`develop` 分支 HEAD，2026-12-05）：`README.md`、`LICENSE`、`SECURITY.md`、`CONTRIBUTING.md`、`go.mod`，根包的 `app.go`、`driver.go`、`window.go`、`canvas.go`、`canvasobject.go`、`theme.go`、`settings.go`、`preferences.go`、`notification.go`、`cloud.go`、`cache.go`、`animation.go`、`thread.go`、`accessibility.go`；`driver/desktop/{app,window}.go`；`widget/widget.go`；`canvas/{base,canvas,image,shader}.go`；`internal/driver/glfw/{driver,loop,window,window_desktop}.go` 与 `accessibility_*.go`；`internal/driver/mobile/`；`internal/driver/embedded/driver.go`；`internal/painter/{gl,software}/`；`internal/cache/base.go`；`.github/workflows/`；以及 `widget`、`dialog`、`layout`、`container`、`lang/translations`、`data/binding`、`test`、`theme` 各目录的文件清单。
- 文档源（`fyne-io/docs.fyne.io`，`content/docs/`）：`started/` 下的 hello、quick、apprun、windows、updating、goroutines、testing、packaging、distribution、metadata、mobile、webapp、cross-compiling；`architecture/` 下的 organisation、geometry、scaling、widgets；`explore/` 下的 compiling、binding、widgets、layouts、dialogs、systray、translations、preferences、migrations；`extend/` 下的 custom-widget、custom-theme。
- 官网源（`fyne-io/fyne-io.github.io`）：`content/vision/_index.md`、`content/_index.md`、`content/sponsor/_index.md`、`content/blog/`（2.8、200 Open Source Apps、Fyne Book Published、Updated Release Schedule 等）。
- 周边仓库：`fyne-io/tools`（`cmd/fyne/main.go`、README）、`fyne-io/fyne-cross`（README）、`fyne-io/fyne-x`（README、`widget/` 与 `layout/` 目录）、`fyne-io/addons.fyne.io`、`fyne-io/apps.fyne.io`、`fyne-io/proposals`。
- GitHub API JSON：`fyne/{meta,languages,participation,branches,releases-all,contributors,org-repos,issues-*,prs-*,security-advisories,tools-releases,fyne-cross-releases}.json`；另单独取了 issue / PR #4614、#618、#6606、#2777、#6598 与一次按标题检索的性能 issue 列表。
- 注册表：Go 模块代理（`fyne.io/fyne/v2` 的 `@latest` 与 `@v/list`，131 个版本）。
- 官方 wiki 的 Supported Platforms 页（经 raw 地址抓取）。

未能核实 / 存疑事项：

- 项目没有发布过性能基准，本文也未自行构建或运行任何示例；"最多快三倍"的测试条件官方没有给出。
- 无障碍在 macOS 与 Windows 上的实际表现、移动端 iOS 与 Android 桥的覆盖范围，未做运行时验证；Linux 无障碍在 v2.8.0 发布说明里写了 "testing"，源码中未见实现，两者关系未核对。
- 第三方 WebView 附加组件（`apptrix.org/components/widget/webview`）的成熟度未核实。
- 商业实体 Fyne Labs 与项目之间的资金关系没有公开材料，本文只记录了赞助与仓库归属的事实。
- 对比表里 mygo、iced、Wails 的数据引自总览与各篇明细，Slint 引自第 14 篇，本文未重新采集。
- v2.8.4 的时间表与 v2.9 的发布内容未知；develop 分支上标 `Since: 2.9` 的 API 在正式发布前仍可能变化。
- 持续集成里的 macOS 任务针对 macOS 26 有一处链接器问题的临时处理（注释引用 golang/go#69987），本文未展开。
