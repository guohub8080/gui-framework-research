# Slint（slint-ui/slint）深度调研

> 本文是 2026-12-05 增补进报告的篇目，数据采集日期为 2026-12-05；2026-11-25 的九篇明细（01 至 09）数据日期是 2026-11-25。文中"官方宣称"指项目文档、README 或官网的自述，"实测数据"都注明是谁、在哪台机器、哪个版本上测的，"我的判断"是我的推断。Slint 仓库内没有任何已发布的性能基准，本文的性能部分全部是官方宣称与设计层面的分析。

## 一页看懂

Slint 是德国公司 SixtyFPS GmbH 主导开发的声明式 GUI 工具包：界面用自带的 `.slint` 标记语言描述，在编译期生成原生代码，业务逻辑可以用 Rust、C++、JavaScript 或 Python 书写。README 一句话定位："**Slint** is an open-source declarative GUI toolkit to build native user interfaces for any device."，紧接着的一句交代了跨度："Slint scales from desktop apps to mobile apps on Android and iOS, and down to embedded Linux and microcontrollers such as STM32, ESP32, and RP2040."（`README.md`）。它最独特的三件事：

1. **自带一门领域专用语言，并且在编译期把它编译成机器码。** `.slint` 文件 "are compiled ahead of time"，其中的表达式是纯函数，编译器可以内联属性、删掉常量；运行时的属性引擎把 "Components with their elements, items, and properties … laid out in a single memory region, to reduce memory allocations"（`README.md`）。对 Rust 有 `slint!` 宏与 `slint-build` 两条编译路径，对 C++ 生成头文件，对 JavaScript 与 Python 则走解释器。
2. **一套核心，多条渲染路径，从微控制器铺到桌面。** 窗口后端有 winit、Qt、linuxkms 三种，渲染器有 FemtoVG（OpenGL 或 wgpu）、Skia、软件渲染器三种，另有实验性的 Vello；软件渲染器支持 "line-by-line rendering"，是 Slint 能跑在没有操作系统的 MCU 上的原因（`docs/astro/src/content/docs/guide/backends-and-renderers/backends_and_renderers.mdx`）。
3. **三选一的许可证与"稳定 1.x"的承诺。** Royalty-free 许可（免费、要求署名、不含嵌入式）、GPLv3、商业许可三者任选其一；README 写明 "Slint follows a stable 1.x API. We evolve carefully without breaking your code"，并用强制启用的 `compat-1-18` 这样的 Cargo feature 把前向兼容做成编译期检查（`api/rs/slint/lib.rs`）。

成熟度：1.0.0 于 2023-04-03 发布，至今 41 个 1.x 版本，1.0 之后发了 19 个 minor，间隔多在两到三个月之间；从 1.0 到 1.18 的变更日志里明确标注 "breaking change" 的只有两条。24,823 star，默认分支近 52 周 5,621 次提交；crates.io 的 `slint` crate 累计下载 303 万，其中近 90 天 141 万；贡献者 313 名，但前两名占前 10 名提交的 77%。最适合：Rust 或 C++ 团队做要同时覆盖桌面与嵌入式的产品级界面、设计者与开发者并行干活的项目、内存以百 KB 计的 MCU 人机界面。最不适合：想要 Go API 的团队（官方没有）；需要视频、音频、WebView、通知、自动更新这些"应用外壳"能力的桌面应用（都不内置）；想把它当通用 Web 前端框架的团队（官方自己不推荐）。

| 关键数据（采集日期 2026-12-05） | |
|---|---|
| 语言构成 | C++ 47.6%、Rust 45.9%、C 1.9%、CMake 1.4%（languages.json，按字节；`.slint` 文件不计入） |
| 许可证 | 三选一：GPL-3.0-only / Slint Royalty-free License 2.0 / 商业许可（GitHub 识别为 NOASSERTION）；文档与示例为 MIT |
| 创建时间 | 2020-05-04 |
| 最新版本 | 1.19.1（2026-11-24）；工作区开发版本 1.20.0 |
| Star / Fork / open issue+PR | 24,823 / 1,089 / 828（issue 592 + PR 236） |
| 平台 | Windows、macOS、Linux、Android、iOS、Web（Wasm）、嵌入式 Linux、MCU |
| 渲染方式 | 自绘：FemtoVG（OpenGL / wgpu）、Skia、软件渲染器；Qt 样式经 Qt 的 QStyle；实验性 Vello |
| 语言 API | Rust（实现语言）、C++、JavaScript / Node.js（Beta）、Python（Beta） |

## 项目档案

| 身份信息 | 值（来源：`slint/meta.json` 与 GitHub API，2026-12-05） |
|---|---|
| 仓库 | github.com/slint-ui/slint（默认分支 `master`） |
| 作者 / 组织 | SixtyFPS GmbH（品牌名 Slint；许可文本写明注册于德国 Hohen Neuendorf；README 称团队成员远程分布于德国、芬兰与美国）；GitHub 组织 slint-ui，78 个公开仓库 |
| 官网 | https://slint.dev；在线编辑器 https://slintpad.com |
| 许可证 | 框架三选一；文档与示例 MIT；对本仓库的贡献按 MIT-0 授权 |
| 创建时间 | 2020-05-04T08:53:03Z |
| 语言构成 | C++ 1,628,595 B、Rust 1,569,122 B、C 65,930 B、CMake 46,845 B、GLSL 22,351 B、Python 22,171 B、JavaScript 18,015 B、Objective-C++ 14,750 B、TypeScript 12,538 B，其余各不足 1% |
| Star / Fork | 24,823 / 1,089 |
| open issue+PR | 828（issue 592，PR 236）；已关闭 issue 3,237，已关闭 PR 9,738 |
| 仓库体积 | 121,868 KB |
| release | GitHub release 共 61 个（1.x 41 个、0.x 19 个、nightly 1 个） |
| 是否单人项目 | 否，是"双核心"结构：贡献者 313 名，tronical 7,597 次提交、ogoffart 7,060 次，其后是 hunger 1,589、NigelBreslaw 676、dependabot[bot] 505、LeonMatthes 484、dfaure-kdab 352、0x6e 284、Montel 217、tilladam 211；前 10 名合计 18,975 次，前两名占 77% |

时间线（据 GitHub releases 与 `CHANGELOG.md`）：

- 2020-05-04 仓库创建；2021-06-30 v0.1.0；0.x 线共 19 个版本，到 2023-02-21 的 v0.3.5。
- 2022-02-10 v0.2.0：`sixtyfps::interpreter::CallCallbackError` 一类命名空间与 `SIXTYFPS_*` 构建选项改名为 `slint::` 与 `SLINT_*`，CHANGELOG 把它指向 "the Rust migration guide for the `sixtyfps` crate"——项目在这一版从 SixtyFPS 改名为 Slint，公司名沿用至今。
- 2023-04-03 **v1.0.0**（最低 Rust 版本提到 1.66；在线编辑器改名 SlintPad）。
- 2024-01-31 v1.4.0 到 2024-09-23 v1.8.0；2024-12-18 v1.9.0 到 2025-10-21 v1.14.0。
- 2026-02-04 v1.15.0（软件渲染器作为独立 crate `i-slint-renderer-software` 上架）；04-16 v1.16.0；06-24 v1.17.0（系统托盘与拖放元素、MSRV 提到 1.92）；09-16 v1.18.0（`FlexboxLayout`、实验性 Vello 渲染器）；**11-16 v1.19.0**（editions 机制、`slint-project.json`）；11-24 v1.19.1，最新稳定版。
- 安全通告：2026-09-18 两条、2026-11-18 一条，均为中危，全部出在开发工具 `slint-viewer` 与 `slint-lsp` 上。

## 背景与动机

名字来自四个设计目标（`README.md`）：Scalable（响应式设计、跨操作系统与处理器架构、多语言）、Lightweight（"require minimal resources, in terms of memory and processing power, and yet deliver a smooth, smartphone-like user experience on any device"）、Intuitive（设计者与开发者都该觉得顺手）、Native（"GUI built with Slint should match the end users' expectations of a native application irrespective of the platform"，"The UI design should be compiled to machine code"）。README 另列三条差异化卖点：独立的界面设计（声明式语言把界面与业务逻辑分开，"Designers can work in parallel with developers"）、工具链（Live Preview 与编辑器集成、Figma 插件）、稳定的 API。

为什么自己造一门语言，FAQ 的回答是经验之谈："From our long experience of building UI toolkits, we have learnt that a domain specific, declarative language is best suited to describe UIs"，理由是它 "strict enough for our tools to analyze and optimize to provide high graphics performance"，严格类型的绑定表达式 "offer a powerful and robust way for humans to declare relationships between properties"（`FAQ.md`）。README 的 Hello World 能看出这门语言的样子：

```slint
export component HelloWorld inherits Window {
    width: 400px;
    height: 400px;

    Text {
       y: parent.width / 2;
       x: parent.x + 200px;
       text: "Hello, world";
       color: blue;
    }
}
```

组件、元素、属性、绑定都在这一个文件里，没有模板字符串，也没有另一套样式表。支持哪些宿主语言也有明确的说法："We want to make it possible to use Slint with any programming language, and we don't favor one over another. Slint currently supports four"，列的是 Rust（实现语言）、C++、JavaScript、Python。仓库与文档里没有任何 Go 绑定；Go 模块代理甚至无法打包这个仓库（测试目录里有一个文件名含 emoji 的 `.slint` 文件，报 malformed path）。本次调研的任务清单里原以为有 Go API，一手数据不支持这一点。

背后是一家公司而不是基金会。README 的 "About us" 一节标题就是 "SixtyFPS GmbH"，自述 "Our aim is to make developing user interfaces fun for everyone: from Python, JavaScript, C++, or Rust developers all the way to UI/UX designers"，"Our team members are located remotely in Germany, Finland, and US"。仓库文本里没有融资信息；官网首页有一则欧盟资助说明，写明受助方为 SixtyFPS GmbH，项目是 "Brandenburger Innovationsfachkräfte 2022 (ESF+)"，资助期 "01.09.2025 – 31.05.2026"，内容是把网页内容嵌进 Slint 界面（成果即仓库里的 Servo 集成示例）。对开源的承诺写进了 `CONTRIBUTING.md`："We commit to upholding this foundation and pledge by promising to continue to develop Slint in the open under an open-source license compliant with the Open Source Definition"，并承诺 "to provide a royalty-free license for those who develop desktop, mobile, or web applications and do not want to use open-source components under copyleft licenses"。README 把许可概括成三句话：用 Royalty-free 许可免费做专有的桌面、移动、网页应用；用 GPLv3 免费做开源的嵌入式、桌面、移动、网页应用；用商业许可做专有的嵌入式与其他应用。

FAQ 把常见处境拆成了三种。"Can I keep my own code under a permissive license such as MIT?" 的回答是 "Yes — whichever Slint license you use, your own source files can stay under a permissive license such as MIT or Apache-2.0."，但整个产品只能二选一："Open-source the whole product? Use the GPLv3."，或者 "Want your own terms instead? Use the Royalty-free or Commercial license."。嵌入式是否算"嵌入式"是第二条分界线，FAQ 的定义是 "a computer system that performs a specific task within a larger mechanical or electrical system — for example the controller driving the screen of an appliance, a point-of-sale terminal, or a car dashboard"，并明确 "It's **not** an embedded system when your application runs on a user's own general-purpose computer or phone, installed as one application among many."。第三条常被忽略的限制是 Royalty-free 许可不得用于对外暴露 Slint API 的应用："The License does not permit the distribution of Application that exposes the APIs, in part or in total, of the Software."——做基于 Slint 的低代码工具或插件宿主要特别注意这一条（我的提醒）。

## 架构总览

```
.slint 文件（声明式 UI：元素、属性、绑定、回调、动画）
      │ 编译期：词法 → 语法 → 优化（内联常量属性）→ 代码生成
      ├─ slint-build / slint! 宏 ──▶ 生成的 Rust 代码（强类型的组件句柄）
      ├─ C++ 代码生成器 ──────────▶ C++ 头文件
      └─ slint-interpreter ───────▶ 运行期解释（JavaScript、Python、slint-viewer、Live Preview）
                      │
                      ▼
i-slint-core（运行时：属性引擎、布局、输入、项树；可 no_std；#![deny(unsafe_code)]）
                      │
        ┌─────────────┼─────────────────────┐
     窗口后端          渲染器                 平台抽象
     winit（默认）     FemtoVG（OpenGL / wgpu） slint::platform
     Qt               Skia（GL / Metal / Vulkan / D3D） + SoftwareRenderer
     linuxkms         Software（可逐行绘制）   （自定义平台、MCU）
                      Vello（实验）
```

README 对编译模型的说明是全文最清楚的一段："The `.slint` files are compiled ahead of time. The expressions in the `.slint` are pure functions that the compiler can optimize. For example, the compiler could choose to "inline" properties and remove those that are constant or unchanged."，"The compiler uses the typical compiler phases of lexing, parsing, optimization, and finally code generation. It provides different back-ends for code generation in the target language. The C++ code generator produces a C++ header file, the Rust generator produces Rust code, and so on. An interpreter for dynamic languages is also included."解释器不止服务脚本语言：LSP 的实时预览、`slint-viewer` 与应用内 Live Preview 用的都是它，文档说 "The same interpreter loads and renders your `.slint` files, so the UI looks and behaves the same."

工作区共 41 个成员（根 `Cargo.toml`），分成几层：公开 API 是 `slint`（Rust）与 `slint-build`、`slint-macros`，加上 `api/cpp`、`api/node`、`api/python`、`api/wasm-interpreter` 四个其他语言的绑定；编译器在 `internal/compiler`；运行时是 `internal/core`（crate 名 `i-slint-core`）；窗口后端在 `internal/backends`（winit、qt、android-activity、linuxkms、selector、testing）；渲染器在 `internal/renderers`（femtovg、skia、software、anyrender）；工具在 `tools`（lsp、viewer、figma_import、tr-extractor、slintpad 等）；另有 `api/slint-sc` 这个面向功能安全的安全子集。工作区的 `rust-version` 是 1.95，`edition` 是 2024。

**生成的 Rust 代码长什么样**（`api/rs/slint/lib.rs` 顶部文档）：`.slint` 里导出的、继承 `Window` 的组件映射成一个同名结构体，用 `new()` 实例化，通过 `ComponentHandle` 实现拿到一组方法——`clone_strong` 与 `as_weak`、`show` 与 `hide`、`run`（"a convenience function that first calls `show()`, followed by spinning the event loop, and `hide()` when returning from the event loop"）、`global<T>()`（访问全局单例）。根组件上的每个属性生成 `set_<property_name>` 与 `get_<property_name>`，每个回调生成 `invoke_<callback_name>` 与 `on_<callback_name>`，每个公开函数生成 `invoke_<function_name>`；连字符在 Rust 名字里换成下划线，Rust 关键字写成原始标识符。多窗口的写法是对每个实例调用 `show()`，最后调一次 `run_event_loop()`。

`build.rs` 这条路上的配置项集中在 `slint-build` 的 `CompilerConfiguration` 上（`api/rs/build/lib.rs`）：`with_include_paths` 与 `with_library_paths` 指定搜索路径，`with_style` 选样式，`with_edition` 选语言 edition，`embed_resources` 决定图片与字体是按绝对路径引用还是嵌进生成代码，`with_scale_factor` 设默认缩放，`with_bundled_translations` 与 `with_default_translation_context` 把翻译打进程序，`with_debug_info` 输出供测试后端读取的调试信息，`with_sdf_fonts` 让字体改用带符号距离场编码——文档注释说它 "reduces the binary size by using an alternative representation for fonts, trading off some rendering quality for a smaller binary footprint"，只适合 "systems with limited flash memory"。CMake 那边有对应的 `SLINT_FEATURE_*` 与 `SLINT_EMBED_RESOURCES` 选项。

句柄与线程有两条硬规则。其一，生成的组件结构体 "acts as a handle holding a strong reference (similar to an `Rc`)"，不实现 `Clone`，要显式调用 `clone_strong` 或 `as_weak`；文档特别提醒 "A strong reference should not be captured by the closures given to a callback, as this would produce a reference loop and leak the component."。其二，"the event loop must run in the main thread, in most backends, and all the components must be created in the same thread as the thread the event loop is running or is going to run"；文档的建议是 "perform the minimum amount of work in the main thread and delegate the actual logic to another thread"，工作线程回 UI 线程用 `invoke_from_event_loop`，延时与定时用 `Timer`，跑异步 future 用 `spawn_local()`。

**后端与渲染器的选择**是运行期的事（`backends_and_renderers.mdx`）：开发者自己注册的后端优先，其次看 `SLINT_BACKEND` 环境变量，否则按 qt、winit、linuxkms 的顺序尝试初始化；默认编入的只有 winit。文档的原话是 "a backend is the module that encapsulates the interaction with the operating system, in particular the windowing sub-system"，你也可以完全不要内置后端，"instead develop your own backend by implementing Slint's platform abstraction and window adapter interfaces"。渲染器在编译期选定（Rust 开 `renderer-*` 特性，C++ 设 `SLINT_FEATURE_RENDERER_*` 选项，Node.js 与 Python 的包里已编入全部渲染器），运行期用连字符接在后端后面指定，例如 `SLINT_BACKEND=winit-software`。

| 渲染器 | 加速方式 | 官方描述的要点 |
|---|---|---|
| FemtoVG | OpenGL；`renderer-femtovg-wgpu` 下为 Metal、Vulkan、Direct3D | "Highly portable"；"Text and path rendering quality sometimes sub-optimal"；Windows 上透明窗口要 Direct3D |
| Skia | OpenGL、Metal、Vulkan、Direct3D | "Sophisticated GPU acceleration"；"Heavy disk-footprint compared to other renderers" |
| Software | 无 | "Runs anywhere, highly portable, and lightweight"；支持局部绘制与逐行绘制；"Suitable for Microcontrollers"；"Text rendering currently limited to western scripts" |
| Qt | 无（经 QPainter 软件渲染） | "Available only in the Qt backend" |
| Vello | 经 Vello 的 compute 管线（WGPU） | "Experimental: it's never selected automatically, not even when it's the only renderer compiled in"；"Requires a GPU that supports compute shaders. There's no software fallback." |

**文本栈**从 `internal/core/Cargo.toml` 能直接读出来：默认特性是 `std`、`unicode`、`shared-parley`，其中 `shared-parley` 拉进 `parley`（文本布局）、`skrifa`（字形光栅化）与 `icu_normalizer`，再加上 `shared-fontique`（系统字体发现）；SVG 经 `resvg`，位图解码经 `image` crate。也就是说 Slint 不依赖操作系统的文本排版，自己排、自己光栅化——这是它能跑在裸机上的前提，也是 Web 平台上 "Slint renders text directly, instead of benefiting from the browser's text rendering" 的原因。这套库本身也在快速迭代，变更日志里 `unstable-fontique-09` 到 `unstable-fontique-012` 的改名出现了三次。

**前向兼容是编译期强制的**：`slint` crate 里有一段 `compile_error!`，不启用 `compat-1-18` 特性就直接报错，提示语是 "The feature `compat-1-18` must be enabled to ensure forward compatibility with future version of this crate"。CHANGELOG 显示这套路数从 1.0 就有，当时叫 `compat-1-0`，更早是 `compat-0-3-0`。公共 crate 与核心 crate 都带 `#![deny(unsafe_code)]`，核心 crate 的分类标签里就有 `no-std`。

**实验特性是显式的开关**（`docs/astro/src/content/docs/guide/experimental/overview.mdx`）："Experimental features are not part of stable Slint and may change at any time. Their purpose is to let us try new ideas and collect feedback before we commit to them."，"Experimental features are opt-in, one at a time."。启用方式是在 `slint-project.json` 的 `experimental-features` 里列名字，或设 `SLINT_ENABLE_EXPERIMENTAL_FEATURES=interfaces,match`；C++ 从源码构建时另传 `-DSLINT_FEATURE_EXPERIMENTAL=ON`；Node.js 与 Python 因为编译发生在加载时，要在运行应用时设这个变量。实验特性共九项：接口（interfaces）、`match` 元素、库模块（library-modules）、具名槽（named-slots）、组件容器（component-container）、`@testable`、`@shadowable`、自定义鼠标指针、数组谓词，写错名字编译器直接报错。

**Slint SC** 是值得单独一提的分支：`api/slint-sc` 是 "the subset of Slint developed for safety-related software under ISO 26262, up to ASIL B"，`lib.rs` 的头部是 `#![no_std]`、`#![forbid(unsafe_code)]`，并在非测试构建下禁用 `unwrap`、`expect`、`panic`、`unreachable`、`todo`；安全手册同时写明 "Slint SC isn't released or certified yet, and these documents are a work in progress"（`docs/safety/src/content/docs/index.mdx`）。

## 渲染与绘制模型

谁负责画：Slint 自己画。官方专门有一页把它的响应式模型与 React 对照，开头的提示是 "There is no web browser as part of Slint to render the UI. There is no DOM or shadow DOM."（`docs/astro/src/content/docs/guide/language/concepts/reactivity-vs-react.mdx`）。界面由 `Rectangle`、`Image`、`Text`、`Path` 这些内置项组成，叠在它们上面的输入项是 `TouchArea`、`FocusScope`、`TextInput`，效果有 `BoxShadow` 与 `BackdropBlur`，1.17 起矩形有了内阴影与阴影扩散（文档注明只在 Skia 下支持）；winit 后端下由 FemtoVG、Skia 或软件渲染器把项树画成像素。

"Native"这个设计目标需要分开看。README 写的是："NOTE: When Qt is installed on the system, the `qt` style becomes available, using Qt's QStyle to achieve native looking widgets."——只有 Qt 样式是真的借平台原生控件的外观来画；其余样式（Fluent、Material、Cupertino、Cosmic）是 Slint 自己按设计规范重绘的，与平台控件没有关系。好处是观感跨平台一致、可深度定制；代价是文本输入、无障碍、系统对话框质感都得自己实现，这也解释了后文要讲的那些能力缺口。

三条渲染路径的取舍在文档里写得直白。FemtoVG 最可移植，但 "Text and path rendering quality sometimes sub-optimal"，而且在 Windows 上 "`transparent windows with renderer-femtovg-wgpu need Direct3D, since most Vulkan drivers there only support opaque windows`"，要调 `BackendSelector` 的 `require_d3d()` 或设 `WGPU_BACKEND=dx12`。软件渲染器 "Runs anywhere"，限制也列得清楚："No support for rotations or scaling"、"No `Path` elements with line-by-line rendering"、"Text rendering currently limited to western scripts"。Skia 的能力最全，代价是 "Heavy disk-footprint"。Vello 走 GPU compute 管线，要求显卡支持 compute shader，"There's no software fallback"，并且永远不会被自动选中。

桌面平台测试矩阵是：Windows 10（x86-64）、Windows 11（x86-64、aarch64）、macOS 15 与 macOS 26（只列了 aarch64）；Linux 的条件是 "provided that they are using Wayland or X11, glibc, and D-Bus"，支持范围是发布时最新的 LTS 或更新的发行版。官方的口径是 "We aim to support every operating system version that its vendor still supports at the time of a Slint release"。1.18.0 的变更日志里有不少逐平台的渲染修复，说明这条多后端的路要持续付维护成本：Wayland 下软件渲染的花屏、小数缩放下窗口尺寸不对、macOS 原生标题栏空白、Android 动画跟随屏幕刷新率、Skia 在 WGPU 下的半绘帧。

Web 平台是同一个渲染器换了个落点：界面画进一个 HTML `<canvas>`，用 WebGL，"without using the DOM or CSS"。文档说这带来 "a consistent look across platforms"，同时列了三条代价——文本是自己排的、"Accessibility features (such as screen readers) are not available"、"The UI does not behave like a typical web application"——然后给出结论："running Slint in the browser is currently not recommended for building general-purpose web applications"，适合的是演示、以原生为主的应用的网页版、以及原生观感比网页集成更重要的工具面板。1.18.0 对 Web 做了一轮瘦身：图片改由浏览器解码（"significantly reducing the size of wasm binaries"）、去掉无词分隔脚本的换行字典、生成的 JS 胶水不再要求内容安全策略放行 `'unsafe-eval'`，FemtoVG 的 WGPU 渲染器也 "works on WebAssembly, using WebGPU with a WebGL fallback"。

字体方面，应用运行时自动使用系统字体，也可以在 `.slint` 里 `import "./my_custom_font.ttf"` 把 TrueType 或 OpenType 字体编进程序并全局可用；在 "embedded or bare-metal targets that use the software renderer and have no operating system" 上没有系统字体，必须把用到的每个字体都嵌进去，编译器会按 `.slint` 里用到的像素尺寸预先光栅化字形（`docs/astro/src/content/docs/guide/development/fonts.mdx`）。默认字号自 1.17 起在 Windows 与 Linux 上读系统设置。

## 状态管理与更新模型

Slint 的状态模型是属性加绑定。`.slint` 里声明 `in-out property <int> counter;` 与 `text: "Value: " + root.counter;`，后者就是一条绑定；它的求值方式文档写得很具体："Slint works out what properties are changed. It then finds all the expressions that depend on that value. These dependencies are then re-evaluated based on the new values and the UI will update."，"The re-evaluation happens lazily when the property is queried."，"When a property changes, the dependencies are notified and all dependent bindings are marked as dirty."（`docs/astro/src/content/docs/guide/language/concepts/reactivity.mdx`）。这是细粒度、按需的更新：没有虚拟 DOM，没有整棵树重建，组件 "aren't destroyed and recreated"，因此 "There is no equivalent of `useMemo()` and `useCallback()` as they are unnecessary"。

有两条规则容易踩。第一，赋值会切断绑定："A binding stays active only as long as the property keeps it: assigning a value in code (`foo.bar = 42;`) breaks the binding, and the property stops reacting."；要两处始终相等，用双向绑定 `text <=> root.title`（`docs/astro/src/content/docs/reference/language/two-way-bindings.mdx`）。第二，跨组件共享状态用 `global`，`global Logic { in-out property <int> count; }` 这类单例对整个应用可见；Rust 侧用 `global::<Logic>()` 拿到它，同样有生成的 `set_`、`get_`、`invoke_`、`on_` 方法。

语言层面的几个基本构件值得单独交代，因为它们决定了界面逻辑能写在哪。回调（`reference/language/callbacks.mdx`）："A *callback* is a member that carries an invocation from one place to another. It's declared with the `callback` keyword, invoked by calling it, and reacted to by a handler set with the `=>` arrow."，可以声明在组件、任意元素或全局单例上。函数（`reference/language/functions.mdx`）："A *function* names a block of Slint logic that takes parameters and returns a value."，同样可以挂在组件根、任意元素或全局单例上，但 "It cannot be declared at the top level of a file, inside a struct or enum, or nested inside another function; each is a compile error."。全局单例（`reference/language/globals.mdx`）："A *global* is a singleton declared at the top level of a `.slint` file with the `global` keyword. It holds properties, callbacks, and functions that are shared across the whole project"，并且 "It is never instantiated as an element; writing `Name { }` in an element tree is an error."。重复与条件元素（`reference/language/repetition-and-conditional-elements.mdx`）："A *repeated element* and a *conditional element* instantiate a single element, zero or more times, driven by a model or a boolean condition."，两者只能作为子元素出现，不能做组件的根。状态（`reference/language/states-and-transitions.mdx`）："A `states` block declares a set of named *states* on an element. Each state carries a condition and a set of property changes."，每个元素有自己的状态集合，再由 `transitions` 描述切换时的动画。模块系统只有具名导入："An import statement brings exported declarations from another file into the importing file's namespace."，"Every import statement is a named import."。求值的纯度规则也写进了语言参考（`reference/language/evaluation-and-purity.mdx`）："A binding is evaluated lazily: its expression runs when the property's value is queried, not when the binding is set."，"While a binding's expression is evaluated, every property it reads is registered as a dependency of that binding."，"A binding whose expression reads no properties is never marked dirty and is evaluated at most once."。这套规则把"什么会在什么时候重算"限定得非常死，也正是编译器能做优化的原因；代价是副作用必须走回调或函数，绑定表达式里不能偷偷改状态（后半句是我的理解）。

行为靠回调：`callback clicked;` 在组件内由 `handler` 实现，在 Rust 侧对应生成的 `on_clicked`；公开函数对应 `invoke_<name>`。重复内容靠 `for` 循环与模型，Rust 侧实现 `slint::Model` trait 或直接用 `VecModel`，`ListView` 内建视口复用；1.18 起语言里多了数组的 `push`、`remove`、`insert`，各语言绑定的 `Model` API 同步补齐。动画写在声明里：`animate x { duration: 100ms; }`，或用 `states` 与 `transitions` 描述状态切换；1.17 给 `animate` 加了 `enabled` 开关，1.18 加了物理驱动的 `spring` 缓动（"a physics-based animation that keeps its velocity when the target changes"）；1.19 起 "On Windows and Android, animations respect the system's reduced-motion setting"。

与报告里其它自绘框架相比，这套模型的定位很清楚：它不是 egui 那种每帧重跑的 immediate mode，也不是 GPUI 的实体模型，而是"声明式绑定 + 惰性求值"的 retained 模式，概念上最接近 Qt 的 QML 与 Flutter 的声明式写法（这句是我的类比，官方文档只与 React 做了对照）。代价是模型之外的逻辑都得落到宿主语言里：Rust 侧拿弱引用、在工作线程里算、再用 `invoke_from_event_loop` 回到 UI 线程，这套样板代码不会因为界面是声明式的而消失。

## 布局与样式系统

布局元素有三个基础容器：`VerticalLayout`、`HorizontalLayout`、`GridLayout`，对应的 widget 封装是 `VerticalBox`、`HorizontalBox`、`GridBox`。子元素的约束通过一组属性声明：`min-width`、`max-width`、`preferred-width`（高度同理）、`horizontal-stretch`、`vertical-stretch`、`layout-order`；文档对 stretch 的解释是 "Specify how much relative space these elements are stretching in a layout. When 0, this means that the elements won't be stretched unless all elements are 0."。近两个版本在布局上补得很快：1.17 加了 `cross-axis-alignment`，1.18 新增了会换行的 `FlexboxLayout`（源码注释："Use `FlexboxLayout` when the items should wrap: items that don't fit continue on the next line"）、每项的 `cross-axis-self-alignment` 与 `layout-order`，以及结构体字段的默认值（`struct Player { name: string = "unknown" }`）。1.19 的布局修复写明只对 "edition 1.19" 生效：`if` 与 `for` 创建的元素计入父容器的尺寸约束。

样式是 Slint 与多数 Rust GUI 框架拉开差距的地方：内置组件库 `std-widgets` 同一套组件有五个样式实现（`internal/compiler/widgets/` 下的 fluent、material、cupertino、cosmic、qt），用 `SLINT_STYLE` 环境变量或在构建时选择：

| 样式 | 说明（`reference/std-widgets/style.mdx`） |
|---|---|
| `fluent` | 基于 Fluent Design System；"If no style is selected, `fluent` is the default on all platforms." |
| `material` | 遵循 Material Design |
| `cupertino` | "emulate the style used by macOS" |
| `cosmic` | "emulate the style used by Cosmic Desktop" |
| `qt` | "uses Qt to render widgets. This style requires Qt to be installed on your system." |
| `native` | 别名：macOS 上是 `cupertino`，Windows 上是 `fluent`，Android 上是 `material`，Linux 上有 Qt 则 `qt`、否则 `fluent` |

两个全局单例 `Palette` 与 `StyleMetrics` 暴露当前样式的颜色与度量，自定义组件可以写 `border-radius: StyleMetrics.layout-padding; border-color: Palette.border;` 来跟随样式。样式的选择发生在编译期（"The widget style is determined at your project's compile time."）：Rust 设 `SLINT_STYLE` 或在 `slint_build` 的配置里选，CMake 用 `-DSLINT_STYLE="material"`，Node.js 在 `loadFile` 的选项里传 `style`，Python 在脚本开头设环境变量。文档另有一句省心的默认行为："By default, the styles automatically adapt to the system's dark or light color setting."，选 `-light` 或 `-dark` 变体可以强制其一。背景支持线性、圆锥与径向渐变（`@conic-gradient` 与 `@radial-gradient` 自 1.17 起可指定圆心与半径），文本支持 `@markdown()` 标记。另有独立的官方 Material Design 3 组件集（`ui-libraries/material`，自述 "These UI components adhere to Material Design 3 guidelines"，1.1 版要求 Slint 1.18 以上）。注意 `native` 在 Linux 上没有 GTK 的选项：没有 Qt 时回落到 Fluent，所以 GNOME 或 KDE 用户看到的并不是桌面自己的控件观感（我的判断：对 Linux 桌面产品这是一个要在设计阶段就想好的取舍）。

## 文本、输入法与无障碍

这三件事 Slint 都是"自己做"，文档与源码里能找到对应的机制。

**文本**：排版用 Parley，光栅化用 Skrifa，系统字体发现用 Fontique（见架构一节的 Cargo 特性）。软件渲染器有一条明确限制："Text rendering currently limited to western scripts"，也就是说 CJK 文本在 MCU 这类目标上不可用，在桌面与移动端走 GPU 渲染器时没有这条限制。变更日志显示文本这块修得勤：1.18 改善了长文本的排版性能、修了软件渲染器里字形间距不匀与混合脚本的点击定位，1.19 修了无障碍文本位置。

**输入法**：核心里有预编辑状态，`internal/core/window.rs` 的 `pub preedit_text: SharedString` 与 `preedit_offset`；`LineEdit` 与 `TextEdit` 提供输入法提示属性，文档说明是 "Hints for the platform's input method (such as a soft keyboard), for example to configure auto-capitalization. The input method may take these hints into account, but might also ignore them."。实际表现依赖各平台的窗口后端，变更日志里近两版的输入法条目很说明问题：1.17 "Android: Fixed IME keyboard not appearing on some devices"，1.18 "Windows: Fixed dead keys inserting their accent character immediately instead of composing" 与 "Fixed the IME not being updated when the position of a focused, editable `TextInput` changes"。Web 平台例外："Copy and paste and input method editors (IME) aren't supported yet."

**无障碍**：走 AccessKit。winit 后端的 README 写道："With the `accessibility` feature, it exposes the UI to screen readers and other assistive technologies through AccessKit. The `slint` crate enables it by default."；对应依赖是 `accesskit = "0.25"` 与带 `accesskit_unix` 特性的 `accesskit_winit = "0.34"`（`internal/backends/winit/Cargo.toml`）。语言层有一组 `accessible-*` 属性，文档的用法是 "Use the following `accessible-` properties to make your items interact well with software like screen readers, braille terminals and other software"，"`accessible-role` must be set in order to be able to set any other accessible property or callback"；最佳实践页建议自定义组件 "consider early on to declare accessibility properties. At least a role, possibly a label, as well as actions."。1.17 新增了 `accessible-orientation` 与 `accessible-live-region`，1.18 把文本输入的内容与选区暴露给辅助技术并允许辅助技术改选区，1.19 修了虚拟化列表的焦点。Web 平台同样例外：读屏不可用。

需要如实说明的是，文档里没有任何把无障碍标为 stable 或 alpha 的文字，仓库里也找不到 VoiceOver、Narrator、NVDA、Orca 这些具体读屏器的名字——Slint 不直接对接平台的无障碍接口，全部经 AccessKit 中转，各平台的实际表现取决于 AccessKit 的适配质量，本文没有做运行时验证。

## 组件与平台能力清单

组件库之下是语言的内置元素（`internal/compiler/builtin_elements.rs`），按用途归类如下：

| 类别 | 内置元素 |
|---|---|
| 基础图元 | `Rectangle`、`BorderRectangle`、`Image`、`Text`、`Path` |
| 输入与焦点 | `TouchArea`、`FocusScope`、`TextInput`、`KeyBinding` |
| 滚动与手势 | `Flickable`、`SwipeGestureHandler`、`ScaleRotateGestureHandler`、`DragArea`、`DropArea` |
| 窗口与菜单 | `Window`、`WindowMoveArea`、`MenuBar`、`MenuItem`、`ContextMenu`、`SystemTrayIcon` |
| 效果与合成 | `BoxShadow`、`BackdropBlur`、`Clip`、`Opacity`、`Layer`、`Transform` |
| 其他 | `TooltipArea`、`ComponentContainer`（实验）、Qt 样式专用的 `NativeButton` 等原生项 |

内置组件库 `std-widgets` 以 fluent 版的导出为准共 29 项：`AboutSlint`、`StandardButton`、`Button`、`CheckBox`、`ComboBox`、`GroupBox`、`LineEdit`、`RadioGroup`、`ListView`、`StandardListView`、`StandardTableView`、`ScrollView`、`ProgressIndicator`、`Slider`、`SpinBox`、`Spinner`、`Switch`、`TabWidget`、`TextEdit`、`TimePickerPopup`、`DatePickerPopup`、`VerticalBox`、`HorizontalBox`、`GridBox`，以及 `StyleMetrics` 与 `Palette` 两个全局单例（`internal/compiler/widgets/fluent/std-widgets.slint`）。界面之下的"应用外壳"能力则要逐项核对：

| 能力 | 是否自带 | 实现方式 |
|---|---|---|
| 窗口 | 自带 | `Window` 的 `set_position`、`set_size`、`set_fullscreen`、`set_maximized`、`is_minimized`；1.17 起有 `minimized`、`maximized` 属性与 `close()`、`hide()`；自定义标题栏用 `WindowMoveArea`（示例 `custom-titlebar`）；未见 always-on-top |
| 菜单 | 自带 | `MenuBar`、`MenuItem`（可带 `shortcut`）、`ContextMenu` |
| 系统托盘 | 自带 | `SystemTrayIcon` 元素（1.17 新增），feature `system-tray`（Linux 与 BSD 上拉入 `ksni`）；可见的托盘图标自己维持事件循环 |
| 对话框 | 不自带 | 没有原生文件对话框 API，文档也没有推荐具体 crate |
| 通知 | 不自带 | 文档与 API 中未找到 |
| 剪贴板 | 部分 | `LineEdit`、`TextEdit` 的剪切、复制、粘贴；`data-transfer` 值同时用于拖放与剪贴板 |
| 快捷键 | 部分 | 应用内的 `MenuItem.shortcut` 与 `KeyBinding` 元素；全局快捷键未找到 |
| 拖放 | 自带 | `DragArea`、`DropArea`（1.17 新增）；"On platforms that support it, a DropArea also accepts drops from other applications."；Qt 后端自 1.18 起可把数据拖给其他应用 |
| 登录启动、自动更新、单实例 | 不自带 | 仓库与文档中均无对应 API |
| 翻译 | 自带 | `@tr()` 加运行期 `gettext`，或把翻译打进可执行文件（`select_bundled_translation`）；`slint-tr-extractor` 提取字符串 |
| 日志 | 部分 | `.slint` 里的 `debug()`；启用 `log` 特性后转给 `log` crate |
| AI 代理驱动 | 自带（实验） | 测试后端内嵌 MCP 服务器；组织下另有 `ai-plugins` 仓库 |

翻译的流程文档写成了六步：给用户可见的字符串加 `@tr()` 标注，用 `slint-tr-extractor` 生成 `.pot`，用第三方工具译成 `.po`，运行期 `gettext` 方案再用 `msgfmt` 转 `.mo`，打包方案在构建时嵌进可执行文件，最后用 Slint 的 API 按用户区域设置选择翻译。两种方案的选择标准写得很直白："You can choose between runtime translations using `gettext` or bundling translations directly into your executable for platforms where `gettext` is unavailable or impractical."

### 图片查看、视频播放与音频

| 能力 | 是否自带 | 实现方式 |
|---|---|---|
| 图片显示 | 自带 | `Image` 元素；SVG 与 `image` crate 支持的格式，默认只启用 PNG、JPEG、SVG；`nine-slice`；1.19 起支持动图 |
| 看图控件（缩放/平移） | 不自带 | 无专用组件；`maps` 示例演示了瓦片地图的平移缩放 |
| 视频播放 | 不自带 | 官方给了 `ffmpeg` 与 `gstreamer-player` 两个外部集成示例 |
| 音频播放 | 不自带 | 无音频 API |
| WebView | 不自带 | `examples/servo` 以 Servo 引擎作实验性集成，"not ready for production use" |

**图片显示**：`Image` 元素是内置项，支持的格式文档列全了："Supported format are SVG, and formats supported by the `image` crate: AVIF, BMP, DDS, Farbfeld, GIF, HDR, ICO, JPEG, EXR, PNG, PNM, QOI, TGA, TIFF, WebP."，但 "By default, only PNG, JPEG, and SVG are supported."，其余要开 Cargo 特性。`nine-slice(...)` 接受一、二或四个数字指定边框尺寸；1.19.0 起 "`Image` plays animated GIF, PNG, and WebP images"；同一版还修了 SVG 放大的锐度（"SVG images magnified with `transform-scale` stay sharp in all renderers"）。没有现成的看图器组件。

**视频与音频**：核心与语言里没有视频、音频元素。官方的态度是给外部集成的示例并开放纹理互操作：`examples/gstreamer-player` 的 README 写明 "On Linux, this can take advantage of hardware accelerated rendering and transfer the video to Slint via EGL. On other platforms, the video gets transferred via CPU accessible buffers."；`examples/ffmpeg` 演示用 ffmpeg 播放视频。把外部内容画进 Slint 的入口是公开 API `BorrowedOpenGLTextureBuilder` 与 `wgpu_29`、`wgpu_30` 两个模块，配套示例有 `opengl_texture`、`opengl_underlay`、`wgpu_texture`。这些路线都要求应用自己处理解码、时钟与音画同步。

## 开发体验与工具链

前置要求随语言而异。Rust 侧最低版本是 1.95（工作区 `rust-version`），写法有两种：`slint! { ... }` 宏把界面内联在 Rust 源文件里，或者在 `build.rs` 里用 `slint-build` 编译 `.slint` 文件、再在代码里 `slint::include_modules!()`；生成的 Rust 文件路径经 `cargo:rustc-env=SLINT_INCLUDE_GENERATED=...` 注入（`api/rs/build/lib.rs`）。C++ 侧经 CMake 的 FetchContent 取得，1.19 的 release 附件里另有预编译的 C++ SDK（`Slint-cpp-1.19.1-Linux-x86_64.tar.gz`、`win64-MSVC-AMD64.exe` 等）；Node.js 包名 `slint-ui`，在代码里直接 `import { MainWindow } from "./ui/main.slint"`，由 `slint-ui` 的 esbuild 插件在打包时把 `.slint` 编译成 `loadFile()` 调用；Python 包名 `slint`，PyPI 上最新是 1.19.1b1，wheel 覆盖 macOS 11+、iOS、manylinux 等。

工具链是 Slint 的卖点之一（`README.md`）：LSP 服务器（"adds features like auto-complete and live preview of the .slint files to many editors"）、VS Code 扩展（"gives you syntax highlighting, completion, diagnostics, a live preview of the UI, and a command to create a new project from a template"）、`slint-viewer`（`--auto-reload` 参数便于边写边看）、在线编辑器 SlintPad、"Figma to Slint" 插件；组织下另有 `slint-updater`（迁移旧代码，最新 1.16.1）与支持 Zed、vim、tree-sitter 的编辑器集成。Live Preview 也能在应用内部跑："The **live preview** feature lets your running application watch `.slint` files on disk and reload them automatically when they change. Your business logic stays connected, so you can iterate on the UI without restarting."，文档同时提醒 "This feature is intended for development only. Don't ship release builds with live preview enabled."。

各平台的构建路径：

| 目标 | 路径与要求（官方文档） |
|---|---|
| Windows | `cargo build --release`；用 `#![windows_subsystem = "windows"]` 去掉控制台窗口 |
| macOS | 标准 `cargo build`；分发经 Xcode 工程（见下节） |
| Linux | Wayland 或 X11、glibc、D-Bus |
| Android | Rust 或 C++；最低 API 26（Android 8.0），经 `android-activity` crate 接入，`slint::android::init` 初始化 |
| iOS | Rust 或 C++；winit 后端加 Skia 渲染器，需要 macOS、Xcode 与 Xcodegen，用 Xcode 构建和上架 |
| Web | Rust 经 wasm-bindgen，winit 后端加 FemtoVG；C++ 经 Emscripten |
| 嵌入式 Linux | "a modern Linux userspace with working OpenGL ES 2.0 (or newer) or Vulkan drivers"；Yocto 用 `meta-slint`；Toradex 的 Torizon OS 6.0 及以上有现成的容器化演示 |
| MCU | 实现 `slint::platform` 抽象，自己喂输入事件、把渲染结果送进帧缓冲或行缓冲；`mcu-board-support` crate 提供 `entry` 与 `init` |

移动端两家的接法不同。Android 页写明 "Slint supports building Android applications in both Rust and C++"，Rust 侧以库 crate 的形式组织，入口是 `slint::android::init`，需要监听 Android 事件时换成 `init_with_event_listener`；C++ 侧是带 Gradle 包装的标准 CMake 工程，"The only Android-specific difference in CMake is building a shared library instead of an executable"。iOS 页写明 "Slint applications written in Rust or C++ can be cross-compiled to iOS and run on iPhones, iPads, and their respective simulators. This is implemented through the Winit backend and the Skia Renderer."，要装 Xcode 与 Xcodegen，工具链是 `rustup target add aarch64-apple-ios` 与 `aarch64-apple-ios-sim` 两条。

MCU 这一条有个容易忽略的细节：文档写明 "Since mcu-board-support is at the moment an internal crate not uploaded to crates.io, you must use the git version of slint, slint-build, and mcu-board-support"——也就是说走 MCU 路线的项目不能直接用 crates.io 上的稳定版，要跟着仓库走；文档给出了 ESP32-S3-Box-3 与 STM32H7 两块板子的完整命令。iOS 同样有一处需要跟着改的地方：1.18 起 "Applications adopt the UIScene lifecycle, which iOS 27 requires to launch. This requires changes to your `.plist`/`.yml` file."

交叉编译方面仓库带了一份 `Cross.toml`，为 aarch64、armv7、riscv64gc、x86_64 的 gnu 与 musl 六个 target 配了 cross-rs 的 Docker 镜像；文档另有 Skia 交叉编译的六个已知问题及解法（Yocto、Windows 路径长度、MSVC 版本等）。环境变量是运行期的开关：`SLINT_BACKEND`、`SLINT_STYLE`、`SLINT_ENABLE_EXPERIMENTAL_FEATURES`、`SLINT_EMIT_DEBUG_INFO`、`SLINT_MCP_PORT` 与 `SLINT_MCP_HOST`。

依赖面是选型时容易被忽略的一面。winit 后端不依赖任何桌面工具包，它的 README 写明自己是 "the default backend of Slint on desktop, iOS, and the web with WebAssembly"，"Built on winit, it opens and manages the app's windows, or a canvas element in the browser"；Linux 上的条件只有 Wayland 或 X11、glibc、D-Bus。Qt 是可选的，`docs/install_qt.md` 开门见山："Short answer: No. Only if you want to use the Qt backend used for the native style."，没装 Qt 时构建会提示一句，设 `SLINT_NO_QT=1` 可以关掉提示；同一页还写了一句方向性的话："In the future, we plan to have native backend using the native API, which will allow native widgets without using Qt."。另一面是内部 crate 的版本策略：`i-slint-*` 这些 crate 的 README 都带警告，"This library is an **internal** crate of the Slint project. This crate should **not be used directly** by applications using Slint."，"This crate does not follow the semver convention for versioning and can only be used with `version = "=x.y.z"` in Cargo.toml."——应用只应依赖 `slint` 这一个公开 crate；想直接碰到底层的 winit 窗口，要开 `unstable-winit-030` 特性走 `slint::winit_030` 模块。

## 测试体系

测试分两条路，一条要花钱。

商业路线叫 "Slint UI Testing"（`docs/astro/src/content/docs/guide/development/ui-testing.mdx`）："Use Slint UI Testing to write automated system tests for your application. It launches your application locally or on a remote machine over SSH."，"Whichever language your application uses, you write the tests in Python."；文档用提示框写明 "Slint UI Testing is available as an add-on to your Slint license. On the pricing page, it's listed as `GUI Test Framework`."

免费路线是 `i-slint-backend-testing` crate，自述 "This crate provides a preliminary API for UI testing of Slint apps. Use it to write automated UI tests that run headless in CI. Its built-in MCP server also lets AI agents inspect and drive a running Slint app."。它的测试后端 "simulates a windowing system without requiring one: No pixels are rendered and text is measured by a fixed font size."；API 形如 `init_integration_test_with_mock_time()` 加 `ElementHandle::find_by_accessible_label()`、`single_click()`，可配合 `mock_elapsed_time()` 驱动动画。内嵌的 MCP 服务器 "provides tools for exploring the UI tree, taking screenshots, clicking elements, dragging, typing, and more"，启用方式是 `SLINT_EMIT_DEBUG_INFO=1 SLINT_MCP_PORT=8080 cargo run --features slint/mcp`；无显示环境用 `SLINT_BACKEND=headless`。测试后端的 README 还列了三种初始化方式：`init_integration_test_with_system_time()`、`init_integration_test_with_mock_time()` 与 `init_no_event_loop()`；元素定位除了按无障碍标签，也可以用 `find_by_element_id()`（语言里 `accessible-id` 属性的说明是 "A unique identifier for the element, used to identify widgets for automation and testing purposes."）；无显示环境可以把后端设成 `headless-software` 或 `headless-skia` 来选光栅器。1.18 的变更日志里有一条 "Fixed the MCP server not starting on Android and with custom platforms"，说明这条 MCP 通道意在覆盖移动端与自定义平台。文档另有一个实验性的 `@testable` 标注，用于标出测试可以读回的属性。一处文档与现状不符：实验特性页提到 "the `slint-testing` crate"，crates.io 上并没有这个名字的包。

框架仓库自身的测试（`docs/testing.md`）：语法测试把断言写在 `.slint` 文件的注释里（`> <error`）；驱动测试用同一批 `.slint` 文件分别经 rust、cpp、interpreter、python、nodejs 五种前端跑一遍；截图测试放在 `tests/screenshots/`，CI 里有确定性的检查。`.github/workflows/` 下有 44 个工作流，主矩阵是 Windows 2025（Rust 1.95，即 MSRV）加 macOS 15（beta），另有 crater 生态检查、nightly 快照、wasm、Python 与 npm 发布等专门作业，以及 AI 辅助的分诊作业；README 底部写着 CI 由 Blacksmith 托管运行器驱动。

## 打包、分发与更新

打包没有统一命令，每个平台一篇指南（`docs/astro/src/content/docs/guide/platforms/desktop/packaging/`）。总则页对 Rust 的说明是："A release build, with `cargo build --release`, makes an optimized executable. It contains your compiled `.slint` files and the images and fonts they use, so it depends only on system libraries."；C++ 默认从构建机的路径加载图片和字体，要设 `SLINT_EMBED_RESOURCES embed-files` 才嵌进可执行文件，随包还要带上 Slint 的动态库；Node.js 走 single executable application，要求 Node.js 25.5 及以上，原生插件与 `.slint` 文件留在可执行文件旁边。

| 平台 | 指南的主路线 | 文档点名的替代方案 |
|---|---|---|
| Linux | Flatpak（"The easiest to get started with is Flatpak"，沙箱、跨发行版） | Snap、AppImage、发行版自己的包管理器 |
| macOS | 生成标准 Xcode 工程，支持 Mac App Store 与直接分发；直接分发需要 Apple Developer Program 成员资格 | 自签只能本机开发测试用 |
| Windows | MSIX，面向 Microsoft Store | WiX 等 MSI 工具、Inno Setup、NSIS、纯 zip（"outside the scope of this documentation"） |

没有应用内更新器，也没有单实例、登录启动的 API；这些要应用自己解决。签名、公证走各平台的标准工具（`codesign`、`notarytool`、`signtool`），文档里都有对应步骤。1.18 起生成的代码与打包的翻译是确定性的，便于可复现构建。

## 性能

Slint 仓库里没有任何已发布的基准数字。能引用的只有官网与 README 的宣称，以及设计层面的事实。

**官方宣称**（均无测试条件）：

| 指标 | 宣称 | 出处 |
|---|---|---|
| 运行时内存 | "The Slint runtime fits in less than 300KiB RAM, features a reactive property system, and is built with Rust." | slint.dev 首页 |
| 执行方式 | "Slint compiles your UI design to machine code."；"Slint uses the optimal graphics rendering method: GPU accelerated, DMA2D, Framebuffer, or Line-by-line rendering." | slint.dev 首页 |
| 资源目标 | "require minimal resources, in terms of memory and processing power" | `README.md` 设计目标 |

对"不到 300KiB"要打两个折扣。第一，它描述的是运行时本身在最小配置下（软件渲染器、裁剪掉的特性、预光栅化的字形）的体量，对应的是 MCU 场景；桌面应用用 Skia 渲染器时，官方自己都说 "Heavy disk-footprint"，二进制与内存不会在这个量级（我的判断）。第二，官网首页的社区数字停在 "20k" star、"195" 贡献者，而 API 当天给的是 24,823 与 313，说明首页文案不随数据更新，其性能口号同样应当作方向性描述而非可复现的测量。

设计层面可以确认的事实有四条：属性按依赖关系惰性求值，未变的属性不重算；组件的元素、项与属性放在同一块内存区域里，减少分配；编译器会内联并删除常量属性；局部绘制让被遮挡或不变的区域不重画（1.18 起 "Removing elements, such as an `if` that turns false, a shrinking repeater or a closing popup, now repaints only the region they occupied instead of the whole window"）。变更日志里的性能条目都是定性的：1.18 "Improved text layout and rendering performance, especially for long texts"、软件渲染器 "Improved performance by skipping what is covered by opaque elements"；1.19 "Faster startup: system fonts are discovered in the background"、"Smaller binaries for applications that don't use `TextInput`"、"Windows no longer redraw continuously while another window animates"。同一份变更日志里也修了不少性能缺陷——"Fixed checking the visibility of deeply nested elements taking exponential time"、"Fixed moving the focus being slow in a window with a very large number of elements"、"Fixed unbounded memory growth when loading many different SVG images"——这些条目的存在说明性能边界没有被基准守着，是靠用户报告发现的（我的判断）。

## 生态与社区

规模数据（2026-12-05）：GitHub 24,823 star、1,089 fork；crates.io 上 `slint` 累计 3,030,060 次下载、近 90 天 1,406,713 次，`slint-build` 2,890,266 次，`i-slint-backend-qt` 1,010,880 次（近 90 天只有 102,636 次，对比 `i-slint-backend-winit` 的近 90 天 1,366,311 次，Qt 后端的使用量远小于 winit，这是我的判断），`slint-interpreter` 117,971 次；npm 的 `slint-ui` 近 30 天下载 12,172。维护活跃度：默认分支近 52 周 5,621 次提交、近 4 周 368 次；开放的 issue 592 个、开放的 PR 236 个，已关闭的 PR 9,738 个。

官方周边：项目模板（Rust 342 star、C++ 82、Node.js 35、Python 10、MCU、Material 版）、`cargo-ui`（341 star，Cargo 的图形界面）、`document-features`（196 star）、`meta-slint`（Yocto 层）、`ai-plugins`（"Official Slint plugin and skills for AI coding agents"）、`madewithslint`（应用展示站）、`material-components`；组织下还有 winit、accesskit、skia、cosmic-text、femtovg 等依赖库的 fork。社区渠道是自建的 Mattermost（`chat.slint.dev`，README："We chat in our Mattermost instance where you are welcome to listen in or ask your questions."）加 GitHub Discussions，社交账号在 X、Mastodon、LinkedIn、Bluesky 与 YouTube 上，没有 Discord 或 Slack。文档共 251 个 md 与 mdx 文件（主站 147 个），全部英文，没有译本。仓库里有四十来个示例（7guis、gallery、maps、iot-dashboard、servo、ffmpeg、system-tray、custom-titlebar、mcu-viewer 等）与十个演示（home-automation、energy-monitor、printerdemo、weather-demo 等）。

商业面：官网首页列出的客户案例有 OTIV（轨道车辆）、WesAudio（音频工作站）、SK Signet（电动车充电桩，界面 "scales to both 15-inch and 32-inch" 显示屏）、Aava，以及 ST、Espressif、Raspberry Pi、Toradex、Yocto、QNX、Zephyr 等生态伙伴；公司是 Rust Foundation 的 Silver Member。定价页的档位是 Royalty-Free、Startup & Individual、Small Enterprise、Enterprise 与 GPLv3：嵌入式只能在付费档或 GPLv3 下使用，商业项目 "a one-time royalty fee from $1.00 per device applies, with discounts available for larger volumes"，另有买断选项；Small Enterprise 限 50 人以下且营业额或资产负债表 1000 万欧元以下的公司；席位按 "All individual users of Slint associated with the design, development, or testing of the application" 计；标准支持、高级支持与"永久回退许可"以附加项的形式提供，后者在连续订阅 12 个月后允许继续使用订阅期开始时的版本。

贡献者结构是理解这个项目的关键：两名核心维护者合计 14,657 次提交，占前 10 名的 77%，其后是 hunger（1,589 次）等长期协作者；公司雇员构成核心，外部贡献者集中在 C++、Python、Node.js 绑定与编辑器集成上（后半句是我的推断）。与前两篇的 Tauri 和 Wails 相比，Slint 的治理既不是基金会也不是个人，而是一家以商业许可为生的 GmbH，开源承诺写在贡献指南里。"公司易主或改了主意，许可证会不会被收回"这件事 FAQ 专门列了一问，标题是 "If Slint were to be taken over by a larger company or the current owners were to have a change of heart, can they revoke existing licenses?"，回答指向的正是那份承诺；商业侧的对应物是定价页上的"永久回退许可"——连续订阅满 12 个月后，可以继续使用订阅期开始时的那个版本。两者都是承诺而不是担保，评估长期项目时应当把它们与公司的经营状况放在一起看（我的判断）。

## 版本演进与 API 稳定性

大版本脉络（GitHub releases 与 `CHANGELOG.md`）：

| 版本 | 日期 | 要点 |
|---|---|---|
| v0.1.0 | 2021-06-30 | 首个 GitHub release |
| v0.2.0 | 2022-02-10 | 从 SixtyFPS 改名为 Slint；多处 API 不兼容改动，附迁移指南 |
| v1.0.0 | 2023-04-03 | 稳定 API 的起点；12 条 Breaking；最低 Rust 1.66 |
| v1.15.0 | 2026-02-04 | 软件渲染器作为独立 crate 上架；一条 breaking change（Android 安全区） |
| v1.16.1 | 2026-04-23 | 把 `KeyEvent` 与 `KeyboardModifiers` 标为 `#[non_exhaustive]`，注明 "We missed this in 1.16.0" |
| v1.17.0 | 2026-06-24 | `SystemTrayIcon`、`DragArea` 与 `DropArea`、`Tooltip`、`RadioGroup`；MSRV 提到 1.92 |
| v1.18.0 | 2026-09-16 | `FlexboxLayout`；实验性 Vello 渲染器；WebAssembly 瘦身 |
| v1.19.0 | 2026-11-16 | editions 机制、`slint-project.json`、动图、减少动效的系统设置；8 条 Breaking |
| v1.19.1 | 2026-11-24 | 最新稳定版，修复若干崩溃 |

稳定性是 Slint 最硬的一张牌，而且有可数的证据。CHANGELOG 从 1.0.0 到 1.18.1 之间明确标注 "breaking change" 的只有两条：1.15.0 的 Android 安全区行为调整，与 1.16.1 给两个枚举补 `#[non_exhaustive]`；其余带 "breaking" 字样的条目说的是换行字典、格式化器与第三方构建工具。1.0.0 自己的 12 条 Breaking 是一次清账：删除已弃用的函数与枚举、`PointerEventButton::None` 改名、更多函数返回 `Result`、`ModelPeer` 加生命周期参数、C++ API 里模型行号从 `int` 改成 `size_t` 等。

"稳定"不等于"不用动"。最低 Rust 版本从 1.0 时的 1.66 一路升到 1.17 的 1.92、当前的 1.95；以 `unstable-` 开头的 Cargo 特性随上游 wgpu 升级而改名（1.17 一次性把 `unstable-wgpu-27` 与 `unstable-wgpu-28` 换成 `unstable-wgpu-29`，要求用户迁移到 `slint::wgpu_29` 与 `BackendSelector::require_wgpu_29()`）；1.18 的 iOS 工程要为 iOS 27 改 `.plist` 与 `.yml`。这些都没有标成 Breaking，但老项目隔几个版本再升级时多半要改几行。

1.19.0 的 8 条 Breaking 值得逐条看，因为它们划出了"稳定"的边界：实验特性的启用方式改为在 `SLINT_ENABLE_EXPERIMENTAL_FEATURES` 里列名字、`SLINT_FEATURE_EXPERIMENTAL` 不再启用实验性语言特性、以 `slint` 开头的命名空间（如 `slint::ui`）被拒绝、Skia 在 Vulkan 上的 `render_to_texture` 要求 `COPY_SRC` 与 `COPY_DST`、Node.js 与 Python API 里 `rgb()` 与 `hsl()` 字符串不再被解析、Node.js 要求 22.18 以上且不再允许深层导入、解释器 `loadFile` 返回的枚举值保留连字符。也就是说，Rust 核心与稳定的 `.slint` 语言没有破坏性改动，变的是实验特性开关、Beta 状态的脚本语言绑定与一处 Skia 边角 API。

语言本身的演进靠 editions：1.19 起 "to opt into a release's language changes, set `edition` in `slint-project.json` or in your build settings"，不设 edition 时编译器只报一条信息；项目文件 `slint-project.json` 同时承载主文件、搜索路径与实验特性的配置，库可以保留自己的 edition（"A library path can name the library's project file, and the library keeps its own edition and paths"）。

安全记录干净：`gh api repos/slint-ui/slint/security-advisories` 共 3 条，全部中危，全部出在开发工具上——`slint-viewer --remote` 的远程预览通道最初不鉴权（CWE-306，通告写明 "An attacker on the same network could control what the viewer displays"，1.18.0 修复）、`slint-lsp` 完全信任远程预览端发来的消息（通告的缓解说明是 "If you never connected to a remote viewer, you're not affected."，1.18.0 修复）、固定配对码可被穷举（冷却时间上限 15 分钟，"That covers all 10,000 four-digit codes in about 35 days, and finds the code in about 17 days on average."，1.19.0 起接受 4 到 12 位配对码）。通告都写明 "Applications built with Slint" 不受影响。`SECURITY.md` 的承诺是 "We commit to publishing security updates for the last release of Slint"；仓库里没有第三方安全审计的声明。

## 与相关框架的对比

与报告内其它路线的对照（Slint、Fyne、Tauri 为 2026-12-05 数据；iced、egui、GPUI Kit 见各篇明细与总览，2026-11-25）：

| 维度 | Slint | Fyne | iced | egui | GPUI Kit | Tauri |
|---|---|---|---|---|---|---|
| 语言 | Rust 核心 + C++ / JS / Python 绑定 | Go | Rust | Rust | Rust | Rust 核心 + 任意前端 |
| 渲染 | 自绘：FemtoVG / Skia / 软件 / 实验 Vello | 自绘：OpenGL 2.1 / GLES 3.1，另有软件渲染器 | 自绘（wgpu 或 CPU 软渲染） | 自绘（epaint） | 基于 GPUI 自绘 | 系统 WebView |
| 界面描述 | `.slint` 声明式语言，编译期生成代码 | Go 代码组合控件与容器 | Elm 架构，Rust 写视图 | Rust 里即时模式 | 类 Tailwind 的 Rust API | HTML / CSS / JS |
| 更新模型 | 属性绑定，惰性细粒度 | 显式 `Refresh()` 加数据绑定 | Model / Update / View | 每帧重建 | Entity 加声明式 view | 前端框架自管 |
| 内置组件 | `std-widgets` 29 项，五套样式 | `widget` 包五十来个源文件，Material 风格单一观感 | 基础组件，无样式系统 | 控件最全，单一观感 | 产品级组件、表格、代码编辑器 | 无，靠前端生态 |
| 视频与音频 | 不自带，示例走 GStreamer / ffmpeg | 不自带，核心不支持播放 | 不自带 | 不自带 | 不自带 | WebView 的 HTML5 媒体 |
| 平台 | 桌面三平台、Android、iOS、Web、嵌入式 Linux、MCU | 桌面三平台与 BSD、Android、iOS、Web、嵌入式 | 桌面、Web | 桌面、Web、Android | 桌面、WebAssembly | 桌面、iOS、Android |
| 许可证 | 三选一（GPLv3 / Royalty-free / 商业） | BSD-3-Clause | MIT | MIT / Apache-2.0 | Apache-2.0 | MIT / Apache-2.0 |
| 稳定性 | 1.x 稳定，1.0 于 2023-04 | 2.8.3 稳定，v2.0 于 2021-01 | 0.14.0，自述 experimental | 0.37.0，每版有 breaking | v0.11.0 | 2.13.0 稳定，v3 alpha |
| Star / 最新版 | 24,823 / 1.19.1 | 28,874 / v2.8.3 | 32,121 / 0.14.0 | 32,474 / 0.37.0 | 21,322 / v0.11.0 | 113,555 / v2.13.0 |

文字分析。**与 iced、egui**：同属 Rust 自绘，差别在界面写在哪。iced 与 egui 都用 Rust 写界面，Slint 把界面挪进了一门独立的声明式语言，换来的是设计工具链（LSP、Live Preview、Figma 插件）与跨语言（同一份 `.slint` 可以配 C++、Python、JS）；代价是多学一门语言、多一层编译，以及模型之外的逻辑仍然要落到宿主语言里。egui 的即时模式对工具类界面最快上手，Slint 的保留式绑定更适合状态多、动画多的产品界面。**与 GPUI Kit**：GPUI Kit 出自商业客户端，强在桌面产品级组件与 Zed 生态；Slint 的覆盖面从桌面延伸到 MCU，并且有经过三年检验的 1.x 稳定 API，这是 GPUI 系还不具备的。**与 Tauri**：Tauri 用 Web 前端、系统 WebView，适合已有前端团队的桌面与移动应用；Slint 不需要 Web 技能、不依赖系统浏览器引擎、能跑在没有窗口系统的硬件上，但没有 Web 那样的生态与媒体能力。**与 Fyne**：两者都是不借助浏览器引擎的自绘方案，差别首先在语言与许可——Fyne 用 Go 写，BSD-3-Clause，没有任何署名或付费条件；Slint 的核心是 Rust，界面是独立的声明式语言，桌面应用免费但必须署名，嵌入式要在这两者之外另做选择。其次是覆盖面：Fyne 最低做到树莓派一类带 OpenGL ES 的 Linux 设备为止（官方 wiki 把 "Linux on Raspberry Pi (3+)" 列为完全支持），没有 MCU 路线，也没有声明式语言与配套的设计工具链，界面全靠 Go 代码拼装。再次是成熟度的分布不同：Fyne 的无障碍在 2.8 才起步，默认关闭（要加 `-tags accessibility`），角色只有按钮、容器、链接、文本四种，桌面端只有 macOS 与 Windows 两座桥；Slint 走 AccessKit，默认启用。两者都没有自己的输入法预编辑接口，这一点上谁也不比谁强。要 Go、要许可干净、要最低的上手成本，选 Fyne；要设计工具链、要 MCU、要多种宿主语言，选 Slint（我的判断）。

还有两个问题是官方对比页不会替你回答的。第一是**语言锁定**。界面写在一门由单一公司控制的 DSL 里，项目规模越大，迁走就越难；缓解因素有两个——`.slint` 只是界面层，业务逻辑留在宿主语言里，以及解释器与 C++、Python、JS 绑定让这门语言不绑定在 Rust 工具链上（我的判断）。第二是**路线选择**。如果团队以 Rust 为主、界面要覆盖桌面与嵌入式、并且愿意接受署名或付费，Slint 是目前 Rust 生态里少有的"1.x 稳定加多平台"的选项；如果只做桌面工具、追求最快出活，egui 或 iced 更轻；如果界面要交给前端团队或需要网页生态，Tauri 更合适。把许可当第一道筛子、把平台覆盖当第二道，通常能很快收敛（我的建议）。

## 风险、局限与适用建议

风险清单（按严重度）：

1. **许可证是一道真实的门槛。** 桌面、移动、网页应用可免费商用，但必须以 `AboutSlint` 组件或徽章的形式署名（"The Royalty-free License is free, as long as you disclose that you use Slint"）；Royalty-free 许可明确 "does not permit the use of the Software within Embedded Systems"，嵌入式只能在 GPLv3 或付费商业许可（含每台设备的版税）之间选。应用内不能对外暴露 Slint 的 API，也不能单独再分发 Slint 本身。
2. **"应用外壳"能力缺口大。** 没有原生文件对话框、通知、全局快捷键、自动更新、单实例、登录启动；视频、音频、WebView 都不内置。做桌面产品要自己补一圈，这是 Tauri、Wails 用一整层平台 API 解决掉的事情。
3. **没有已发布的性能数据。** 仓库里没有任何基准；"不到 300KiB RAM"是 MCU 配置下的方向性数字，桌面端用 Skia 的体量官方只承认"重"。选型时应当自己测。
4. **无障碍与 IME 没有稳定度承诺。** 走 AccessKit，默认启用，但文档不标 stable 或 alpha；软件渲染器只支持西方文字；Web 平台读屏与 IME 都不可用。对输入法与无障碍有硬指标的产品必须逐平台实测。
5. **没有 Go API。** JavaScript 与 Python 绑定还标着 Beta，1.19 的 Breaking 多数落在这两个绑定上。
6. **治理集中在公司手里。** 两名核心维护者占绝大多数提交，项目以商业许可为收入；开源承诺写进了贡献指南，但许可条款的修改权在公司。Royalty-free 许可的署名义务、对"嵌入式"的定义都可能影响具体产品的合规判断，拿不准时要走法律确认。
7. **官方定位里的保守信号。** Web 平台 "not recommended for building general-purpose web applications"；Slint SC "isn't released or certified yet"；Vello 渲染器 "never selected automatically"；测试 API 自述 "preliminary"；MCU 路线要跟着 git 版本走。

适合：Rust 或 C++ 团队做桌面、移动、嵌入式通吃的产线；设计者与开发者要并行迭代、需要设计工具链的项目；MCU 与低端嵌入式 Linux 上的人机界面（前提是接受商业许可或 GPLv3）；想要稳定 API、不打算每半年迁移一次的长期项目。不适合：以 Web 为主要交付形态的产品；需要视频会议、媒体播放、网页内嵌等富媒体能力的应用（选 Tauri 或自绘加外部集成）；Go 团队；预算与许可都不允许署名或付费的闭源嵌入式项目。选型建议：先用 `slint-viewer` 或 SlintPad 把现有的一屏界面用 `.slint` 写一遍，评估设计工具链是否顺手；再在目标平台上验证文本、输入法与无障碍三件事；嵌入式项目先谈许可再写代码；生产锁定确切的 minor 版本并启用对应的 `compat` 特性。

用一个具体的画像收束：一家做工业触摸屏的团队，产品线从带桌面的调试工具到没有窗口系统的车规控制器都有，界面由设计师出稿、工程师接逻辑，愿意为嵌入式付许可费——这正是 Slint 的主场，官网的客户案例（充电桩、轨道车辆、音频工作站）也都落在这个区间。反过来，一个人的桌面小工具、一个以网页为主要交付形态的产品、一个必须用 Go 的后端团队，都不该从这里起步（我的判断）。

## 参考资料与核实说明

数据采集时间：2026-12-05。本地材料（均只读使用，位于 `/tmp/gui-research-2026-12-05/`，为临时目录；未构建、未运行任何 Slint 程序）：

- 主仓浅克隆（master 分支，2026-12-05）：`README.md`、`FAQ.md`、`LICENSE.md`、`LICENSES/LicenseRef-Slint-Royalty-free-2.0.md`、`CONTRIBUTING.md`、`SECURITY.md`、`CHANGELOG.md`、`Cargo.toml`、`Cross.toml`、`internal/core/Cargo.toml`、`internal/core/api.rs`、`internal/core/window.rs`、`internal/compiler/widgets/fluent/std-widgets.slint`、`internal/backends/winit/{README.md,Cargo.toml}`、`internal/backends/testing/README.md`、`api/rs/slint/lib.rs`、`api/rs/build/lib.rs`、`api/slint-sc/lib.rs`、`ui-libraries/material/README.md`、`examples/{servo,ffmpeg,gstreamer-player}/README.md`、`docs/testing.md`、`.github/workflows/`。
- 文档源（`docs/`）：`astro/src/content/docs/` 下的 guide（backends-and-renderers、platforms 的 desktop / mobile / web / embedded 与 desktop/packaging、development 的 ui-testing、fonts、translations、best-practices、tooling 的 live-preview、vscode、ai-coding-assistants、language 的 concepts、experimental）、reference（std-widgets 的 style 与 views、property-types 的 images、language 的 animations 与 two-way-bindings、common、layouts）；`docs/safety/src/content/docs/index.mdx`。
- GitHub API JSON：`slint/{meta,languages,participation,branches,releases-all,contributors,org-repos,issues-*,prs-*,security-advisories}.json`。
- 注册表：crates.io API（14 个 crate 的版本、总下载、近 90 天下载）；npm downloads API 的 `slint-ui`；PyPI 的 `slint`；Go 模块代理（查询无果，证实无官方 Go 绑定）。
- 官网文本（经网页抓取工具抽取，2026-12-05）：slint.dev 首页、`/pricing`、`/eu-funding.html`。

未能核实 / 存疑事项：

- 仓库内没有任何性能基准，本文也未自行构建或运行任何示例；"不到 300KiB RAM"的测试条件官网没有给出。
- 定价页的具体金额由脚本动态加载，抓取不到；本文只记录了档位名称与每台设备 1 美元起的版税表述。
- 融资情况：仓库与官网均无投资方信息，只找到 ESF+ 资助说明；公司成立时间未核实。
- 无障碍在 Windows、macOS、Linux 上的实际表现，以及 Android 与 iOS 上 AccessKit 的覆盖情况，未做运行时验证；Qt 后端的无障碍实现未逐条核对。
- 官网首页的客户与伙伴名单未经第三方核实，按官方宣称记录。
- 对比表里 iced、egui、GPUI Kit、Tauri 的数据引自各篇明细与总览，本文未重新采集。
- `CHANGELOG.md` 的 Breaking 统计按条目里是否出现 "breaking" 字样计，未标注的隐性不兼容改动（如 MSRV 上移、`unstable-*` 特性改名）不在其中。
- 结构体字段的默认值：1.18 的变更日志写 "Struct fields can now declare a default value"，而语言参考页仍写着 "A field shall not declare a default value."，两处不一致，未核对是否与 edition 有关。
- Python 与 Node.js 绑定的 API 形态未逐项核对（文档源里对应目录内容很少），本文只记录了 README 标注的 Beta 状态、包名与版本号。
