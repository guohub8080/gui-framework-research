# iced 深度调研（2026-11-25）

> 数据采集与核实时间：2026-11-25。事实来源：iced-rs/iced 本地克隆（master，版本 0.15.0-dev）、GitHub API JSON（meta/releases/commits/contributors/languages）、crates.io JSON、`gh api` 现场检索。文中"仓库根目录"指本地克隆 `clone-iced`。

## 一页看懂

iced 是一个受 Elm 语言架构启发的 Rust 跨平台 GUI 库。README 第一句的自我定位是："A cross-platform GUI library for Rust focused on simplicity and type-safety. Inspired by Elm."（`README.md`）。同一份 README 也写明"Iced is currently experimental software"，顶层 `src/lib.rs` 的免责声明更进一步："If you expect the documentation to hold your hand as you learn the ropes, you are in for a frustrating experience."——它假设你已经精通所有权、生命周期、future 与 trait bounds。

它最独特的三件事：

1. **Elm 架构落地得最彻底**。State / Message / view / update 四件套是库的骨架而非可选项，副作用被收敛进 `Task` 与 `Subscription` 两个类型，`update` 返回什么，运行时就做什么，类型签名即文档。
2. **crate 生态按层拆分且 renderer-agnostic**。核心库不知道窗口、不知道 GPU：`iced_core` 定义 Widget 与 layout，`iced_winit` 提供窗口壳，`iced_wgpu` 与 `iced_vello_cpu` 是两个可替换的渲染器，第三方可以嵌入既有 wgpu 程序（`examples/integration`）。
3. **9 个被调研框架里唯一自带可缩放平移看图控件**。`image::Viewer` 开箱支持 0.25–10.0 倍缩放（步长 0.10）与拖拽平移（`widget/src/image/viewer.rs`）；但视频、音频、WebView 三样都不自带，这在媒体能力上是短板。

成熟度：工程可用但未到 1.0。32,121 star、crates.io 累计 3,494,179 次下载（近 90 天 889,964），COSMIC 桌面环境（pop-os/libcosmic）与 IRC 客户端 halloy（4,647 star）等真实项目在用；但最新发布 0.14.0（2025-12-07）距上一版 0.13.0（2024-09-18）约 14 个半月，且无障碍（accessibility）主线代码完全缺失。

最适合：状态逻辑复杂、需要确定性测试的桌面工具（聊天客户端、行情仪表盘、配置器）；需要 Rust 纯静态二进制、不依赖系统 WebView 的场景；需要大量自绘图形（canvas/shader）的应用。
最不适合：有屏幕阅读器合规要求的产品；需要开箱播放音视频或嵌入网页的应用；追求组件生态丰富度、表格虚拟化等"重型表格"能力的项目；对 1.0 稳定承诺敏感的长期团队。

| 关键数据 | 值 |
|---|---|
| 语言 / 许可证 | Rust 99.17%（另 WGSL 0.83%）/ MIT |
| 仓库创建 | 2019-07-15 |
| 最新发布 | 0.14.0（2025-12-07），共 18 个 release；master 为 0.15.0-dev |
| star / fork / watch | 32,121 / 1,756 / 220（2026-11-25） |
| open issue+PR | 537 |
| crates.io 下载（iced） | 累计 3,494,179；近 90 天 889,964 |
| 平台 | Windows、macOS、Linux（X11/Wayland）、Web（wasm32） |
| 渲染 | GPU 自绘（wgpu：Vulkan/Metal/DX12/OpenGL/WebGPU）+ CPU 自绘（vello_cpu；0.14 及之前为 tiny-skia） |
| 原生控件 | 否，全部自绘 |
| 媒体 | 图片/自带（含 Viewer）；视频/音频/WebView 不自带 |

## 项目档案

| 身份项 | 值（来源：`meta.json`、`languages.json`、`contributors.json`，采集于 2026-11-25） |
|---|---|
| 仓库 | iced-rs/iced，默认分支 master |
| 描述 | "A cross-platform GUI library for Rust, inspired by Elm" |
| 官网 / 主页 | https://iced.rs |
| 许可证 | MIT |
| 创建时间 | 2019-07-15T22:34:46Z |
| 语言构成 | Rust 2,742,657 字节（99.17%）；WGSL 23,053 字节（0.83%） |
| star / fork / watch | 32,121 / 1,756 / 220 |
| open issue+PR 合计 | 537 |
| 发布版本 | 18 个；最新 0.14.0（2025-12-07） |
| master 版本号 | 0.15.0-dev，`rust-version = "1.93"`，edition 2024 |
| 最近推送 | 2026-11-19T12:06:29Z |
| 赞助 | README 自述开发由 Kraken 旗下 Cryptowatch 团队赞助 |

作者与贡献者结构：创建者是 Héctor Ramón Jiménez（GitHub `hecrj`，巴塞罗那，2010-12-10 注册，124 个公开仓库，1,191 名关注者，`gh api users/hecrj` 现场核实）。这是典型的**强单一维护者项目**：GitHub 贡献者 API 返回的前 100 名中 hecrj 5,984 次提交，第二名 tarkah 仅 107 次，第三名 bungoboingo 93 次；最近 100 次提交（2026-09-30 至 2026-11-19）里 hecrj 独占 96 次，最新提交"Trim `raster` and `vector` caches in `vello_cpu`"（2026-11-19）正是他做 vello_cpu 渲染器的工作。巴士系数很低，这是选型时要正视的风险。

时间线（来源：CHANGELOG.md 与 releases.json）：

- 2019-05：核心在作者自己的 2D 游戏库 Coffee 中实现（hecrj/coffee#35，README"Implementation details"）；
- 2019-09-05：0.1.0-alpha，首个版本，renderer-agnostic，tour 示例跑在 ggez 游戏库上；
- 2019-11-25：0.1.0-beta，原 `iced` 改名 `iced_native`，新 `iced` 成为 batteries-included 库；
- 2020-04-02：0.1.0，Canvas、PaneGrid、Svg、订阅、可插拔 futures executor；
- 2022-05-03：0.4.0，stateless widgets、Component、WebGL 实验支持、树莓派；
- 2023-07-28：0.10.0，文本整形 + 字体回退 + iced_wgpu 大改，软件渲染器、增量渲染；
- 2024-02-15：0.12.0，多窗口、TextEditor、Shader、阴影、WebGPU 优先；
- 2024-09-18：0.13.0，Program/Task API、Daemon、markdown/rich_text、基于类的主题；
- 2025-12-07：0.14.0，响应式渲染、时间旅行调试、IME、热重载、E2E 测试、table/grid 控件；
- 2026-11-19（master）：CPU 渲染器切换到 vello_cpu（见第五章）。

## 背景与动机

作者做 iced 的动机在 README 的"Implementation details"里写得直白：它最初是把 Elm 与 The Elm Architecture 的简洁性带进 Coffee（作者自己维护的 2D 游戏库）的一次尝试，核心在 2019 年 5 月的 coffee#35 PR 中实现；首个 alpha 版本干脆做成"renderer-agnostic GUI library"，不给渲染器，tour 示例建立在 ggez 游戏库上。此后定位转变——README 原文："Since then, the focus has shifted towards providing a batteries-included, end-user-oriented GUI library, while keeping the ecosystem modular."（此后重心转向提供开箱即用、面向最终用户的 GUI 库，同时保持生态模块化。）

它要解决的问题，可以对照同代 Rust GUI 库读出来。顶层 `src/lib.rs` 的 Pocket Guide 强调"简单易用、自带电池"（`iced::run(update, view)` 三行起一个应用），features 列表强调类型安全的响应式编程模型；而赞助背景——Cryptowatch（Kraken 旗下的加密行情平台）——解释了它的气质：金融工具类桌面应用需要可预测的状态机、可测试的更新逻辑和纯 Rust 静态链接，不依赖系统 WebView。

设计宣言层面，iced 没有独立的 DESIGN.md 或 RFC 目录（仓库根目录只有 README、CHANGELOG、ROADMAP、DEPENDENCIES、CONTRIBUTING 与 docs/，本次已逐个确认）。纲领性表述分散在三处：其一，README 的 features 清单把"renderer-agnostic native runtime enabling integration with existing systems"列为头号模块化卖点；其二，`runtime/src/lib.rs` 开篇自称"A renderer-agnostic native GUI runtime"，并引用 docs/graphs/native.png 的生态分层图；其三，`futures/src/lib.rs` 自述"Asynchronous tasks for GUI programming, inspired by Elm"，把异步模型直接对齐 Elm 的 Command/Subscription 概念。ROADMAP.md 本身只有一句话，指向一张外部图形化路线图（whimsical.com），没有文字版承诺——这与它"experimental"的自我定位一致：目标以 issue 与 PR 推进，而不是以路线图文档推进。

值得注意的定位矛盾也要如实记录：README 的"Two built-in renderers leveraging `wgpu` and `tiny-skia`"与 master 现状已经不符（master 的 CPU 渲染器是 vello_cpu，见第五章），这说明文档（尤其 README）在 iced 更新节奏里经常滞后，引用其宣传口径时必须以代码为准。

## 架构总览

iced 是一组按依赖层划分的 workspace crate。master 根 `Cargo.toml` 的 `[workspace] members`：beacon、core、debug、devtools、futures、graphics、highlighter、program、renderer、runtime、selector、test、tester、vello_cpu、wgpu、widget、winit、examples/*。依赖方向大致如下（依据各 crate 文档头与 workspace dependencies 表画出）：

```text
        应用代码：State / Message / update / view
                 │  iced::run / iced::application / iced::daemon
┌────────────────▼───────────────────────────────────────────────┐
│ iced（顶层 crate，再导出一切）                                    │
│   program    Program trait（State/Message/Theme/Renderer/Executor）│
│   widget     45 个控件模块（button/text_editor/canvas/pane_grid…） │
│   runtime    UserInterface / Task / Action（原生运行时）            │
│   futures    Executor（thread-pool/tokio/smol/wasm）/ Subscription │
│   debug      调试 API（指标、span、时间旅行钩子、热重载钩子）        │
│   devtools   F12 调试浮层 + TimeMachine + comet 启动器              │
├────────────────────────────────────────────────────────────────┤
│   winit      窗口壳：winit 事件循环、多窗口、IME、剪贴板（arboard）  │
│   renderer   渲染器选择与类型驱动回退                                 │
│      ├─ wgpu（iced_wgpu）：Vulkan/Metal/DX12/OpenGL/WebGPU        │
│      └─ vello_cpu（iced_vello_cpu）：CPU 栅格化 + softbuffer        │
├──────────────────────────────────────────────────────────────┤
│   graphics  图像/SVG/文本缓存与 compositor 抽象                      │
│   core      Element/Widget trait、layout、theme、text、input_method │
└──────────────────────────────────────────────────────────────┘
  beacon：comet 调试器的 TCP 协议客户端（tokio）   test/tester：无窗口测试/E2E 录制
```

一次"从应用代码到屏幕"的完整数据流（依据 `winit/src/lib.rs` 的 `run`、`runtime/src/user_interface.rs` 与 README 描述）：

```text
OS 事件(winit) ─► iced_winit 转换 ─► UserInterface.update
       │                                   │ 控件命中测试/交互
       │                                   ▼
       │                          产生 Message ─► Program.update(state, msg)
       │                                   │            │ 返回 Task（副作用）
       │                                   ▼            ▼
  view(state) ─► Element 树 ─► 布局(core/layout) ─► draw ─► 图元(Primitive)
        Executor(thread-pool/tokio/smol) 执行 Task，完成后把新 Message 送回队列
                                     │
                          renderer（wgpu 或 vello_cpu）把图元提交到窗口表面
```

四个关键抽象的关系：**Widget trait**（core）是控件契约，控件无内部应用状态，交互只产出 Message；**Element** 是装了 Widget 的盒子，view 函数返回它；**UserInterface**（runtime）持有上一帧的控件树以便复用布局与状态（0.2.0 起利用 Elm 架构的数据依赖把控件树留在两次迭代之间避免无谓重建，CHANGELOG #597）；**Task/Subscription**（futures、runtime）是仅有的两条副作用通道。顶层 `iced::Action` 枚举（`runtime/src/lib.rs`）把运行时能做的事穷举为 Output/Widget/Clipboard/Window/System/Font/Image/Backend/Event/Tick/Reload/Exit 十二种——副作用空间是封闭的，这是 Elm 式类型安全的落点。

模块化带来的两个实用形态：`examples/integration` 演示把 iced 嵌进既有 wgpu 程序；`program/src/lib.rs` 的 `Program` trait（boot/update/view/title/settings/window）则是 daemon（多窗口应用，0.13 #2469 引入）与单窗口应用的统一底座。

分层取向值得点透：core 不依赖 futures，graphics 不依赖 winit，渲染器只在 renderer 一层汇合——"GUI 状态机"（core+runtime+futures）因此可以脱离窗口独立运行，test crate 的 Emulator 正是这样跑无窗口应用的；反过来，把 iced 控件树嵌进别人的 wgpu 程序只需要 renderer 与 widget 两层（integration 示例的路径）。代价是特性剪裁负担：顶层 `iced` 的每个能力都要跨层透传（根 Cargo.toml 的 features 表从 `wgpu-bare` 到 `wayland-decorations` 共 30 余条），按需关闭 image/svg/canvas/qr_code/markdown 等重特性能明显裁剪编译产物。

控件契约本身值得细看（`core/src/widget.rs` 的 `Widget` trait）。trait 的方法里只有 `size`、`layout`、`draw` 三个没有默认实现，其余都带默认：`tag`、`state`、`diff` 管控件在 `Tree` 里保存的状态（默认无状态），`operate` 响应跨控件的 `Operation`，`overlay` 产出浮层，`mouse_interaction` 给鼠标形态；连处理事件的 `update` 也有默认实现，文档注释是 "Processes a runtime [`Event`]." 加一句 "By default, it does nothing."——所以一个最小的自定义控件只需实现三个方法，交互是可选项。`_map` 与 `_boxed` 两个带下划线前缀的方法分别做消息映射与装箱，`iced_widget` 的扩展 trait 在 `map` 与 `boxed` 里转调它们（下划线表示不打算让应用直接调用，这是我的判断）。应用侧的契约是 `program/src/lib.rs` 的 `Program` trait：关联类型五个（State、Message、Theme、Renderer、Executor），必需方法六个（`name`、`settings`、`window`、`boot`、`update`、`view`），`view` 与 `title`、`theme`、`scale_factor` 都按 `window::Id` 分窗；可选方法里有一样少见的 `presets`，返回一组 `Preset`，文档注释是 "A specific boot strategy for a [`Program`]."——带名字的启动策略（初始状态加启动任务），默认是空切片。默认标题由程序名按下划线拆词、逐词首字母大写（a、an、of、in、and 这几个虚词除外）后用空格拼出，再加后缀 ` - Iced`。

## 渲染与绘制模型

iced 是纯自绘库：不使用任何平台原生控件，所有像素由自己的渲染器产出。渲染器可替换是核心承诺，内置两条路径：

**GPU 路径 iced_wgpu**（`wgpu/`）：README 声称支持 Vulkan、Metal、DX12（0.14 起还含 OpenGL 与 WebGPU，见根 Cargo.toml 对 wgpu 特性的注释）。内部按图元类型分管线：圆角矩形走单 SDF 的 quad shader（0.14 改进，CHANGELOG #2967）、三角形网格（lyon 细分）、文字（glyph 管线）、图像图集（guillotiere 打包），另有 `shader` 控件允许应用提交自定义 wgpu 管线。master 的 wgpu 版本为 30（根 Cargo.toml），0.14 期间从 22 一路升到 27（CHANGELOG 五条升级记录）。默认 `PowerPreference::HighPerformance`（#2813），窗口设置含 `vsync` 字段（#2837），可用 `ICED_PRESENT_MODE` 环境变量换呈现模式（0.13 CHANGELOG）。

**CPU 路径（重点：正在换血）**。README 与 0.14 文档口径仍是 tiny-skia：README 写"Two built-in renderers leveraging `wgpu` and `tiny-skia`"并列出 `iced_tiny_skia`，CHANGELOG 0.14 仍有多条 tiny-skia 修复（如 #2964 文本 damage、#3043 关闭 png-format）。但 master 已切换：根 Cargo.toml 默认特性是 `default = ["wgpu", "vello-cpu", ...]`，workspace 成员包含 `vello_cpu/`，其依赖为 `vello_cpu = { version = "0.4", ... features = ["std", "u8_pipeline"] }`（Linebender 的 CPU 栅格化器），最近的提交全部围绕它（SubpixelMask 文本处理、像素网格对齐、raster/vector 缓存修剪，2026-11-19）。克隆根目录已无 tiny_skia 目录，而 README 里 `iced_tiny_skia` 链接指向的 `tiny_skia/` 路径已不存在——**README 落后于代码**。这是本次调研在引用官方宣传口径时最需要注明的一处。

**Web**：wasm32 目标下走 wgpu 的 WebGL/WebGPU 后端（0.12 起 WebGPU 默认替代 WebGL，CHANGELOG #2068），0.14 修复了 WebGPU 在 Chromium 的启动（#2686）与 WebGL 绑定对齐崩溃（#2883）；`fira-sans` 特性可把字体嵌进产物以适配 wasm。

**动画与合成**：0.14 引入面向应用代码的 `Animation` API（#2757）与 lilt 插值库（workspace 依赖）；渲染层面 0.14 的"Reactive rendering"（#2662）改为按控件请求重绘，配合 `column`/`row` 的图元剔除（#2611）、`graphics::layer::Stack` 的层合并（#3033）；CPU 渲染器自 0.10 起做增量渲染与 damage 跟踪（#1811、#2651）。`crisp` 默认特性把矩形贴齐像素网格以获得锐利边缘（#2969），代价是可能抖动（Cargo.toml 注释原文"can cause jitter!"）。文本渲染由 cosmic-text 承担——用的是作者自己的 fork（根 Cargo.toml 指向 `hecrj/cosmic-text.git` 固定 rev），另有一个 iced-rs 组织维护的 cryoglyph fork 用于 glyph 图集。

## 状态管理与更新模型

响应式模型是教科书式的 Elm 架构（The Elm Architecture），README 用一个计数器完整展示：State 是普通结构体；Message 是枚举交互；`view(&self)` 把状态投影为控件树并声明每个控件按下时发什么 Message；`update(&mut self, message)` 用 `match` 处理消息改状态。入口三种（`src/lib.rs`）：

```rust
// 最简：State: Default，update/view 为普通函数（src/lib.rs Pocket Guide）
pub fn main() -> iced::Result {
    iced::run(update, view)
}
// 完整 builder：examples/tour/src/main.rs
iced::application(Tour::default, Tour::update, Tour::view)
    .title(Tour::title)
    .centered()
    .run()
// 多窗口守护进程：0.13 引入的 Daemon API（CHANGELOG #2469）
```

一次状态变更的传导路径：Message 到达 → `update` 同步修改 State（单线程、独占借用）→ 运行时调用 `view` 得到新 Element 树 → 与 UserInterface 里保留的旧控件树按位置对应复用控件状态（树结构、按键 tag），重新布局并重绘受影响区域。iced 不做控件级 DOM 式 diff：view 每次全量重建控件描述对象（这正是它与 egui 的 immediate 模式共享的"每次重建描述"成本），但布局缓存与 GPU 资源缓存跨帧保留；0.14 的响应式渲染把"要不要重绘"的决定权交给控件（#2662），`lazy` 控件允许按数据指纹跳过子树重建，`UnconditionalRendering` 特性则可退回每事件必绘。从范式上看它是 retained 模式（控件树、布局、缓存都在帧间存活）与"全量 view 重建"的混合体。

并发与线程模型：`update` 本身是同步的，副作用全走两条异步通道。**Task**（0.13 取代旧 Command，`runtime/src/task.rs`）是"一组并发动作"的流式抽象，`#[must_use]` 标注强制把它交还运行时；典型用法 `Task::perform(async_fn, Message::from)`，支持 batch/chain/abort（0.13 可中止 Task，#2496）、`stream` 支持（0.12 #2150）。**Subscription**（`futures/src/subscription.rs`）声明长生命周期事件流，运行时按订阅标识去重执行；内置 `keyboard::listen`、`time::every`/`time::repeat`、`window::resize_events` 等，`Subscription::filter_map`（#2981）等组合子齐全。内置订阅按源码位置可数：`futures/src/event.rs` 的 `listen`、`listen_with`、`listen_raw` 与 `listen_url`，`futures/src/keyboard.rs` 的 `listen`，各执行器后端各自实现的 `time::every`，`runtime/src/window.rs` 的 `open_events`、`close_events`、`close_requests`、`resize_events`、`frames`，以及 `runtime/src/system.rs` 的 `theme_changes`。任务侧的清单同样能从 `runtime/src/` 数出来：`window.rs` 有 41 个公开函数（2026-12-05 清点；开窗关窗、`resize`、`maximize`/`minimize`、`move_to`、`set_mode`、`toggle_decorations`、`request_user_attention`、`gain_focus`、`set_level`、`show_system_menu`、`set_icon`、`screenshot`、`enable_mouse_passthrough`/`disable_mouse_passthrough`、`monitor_size`、取窗口系统唯一标识的 `raw_id` 等），`clipboard.rs` 的 `read_text`、`read_html`、`read_files`、`read_image` 与 `write`，`font.rs` 的 `load`、`list`、`set_defaults`，`system.rs` 的 `information`，`image.rs` 的 `allocate`（分配光栅位图内存）。窗口自身的 `window::Settings`（`core/src/window/settings.rs`）有 17 个公开字段：size、maximized、fullscreen、position、min_size、max_size、visible、resizable、closeable、minimizable、decorations、transparent、blur、level、icon、platform_specific、exit_on_close_request。执行器可插拔：默认 `thread-pool`（原生平台），可选 `tokio`、`smol`，wasm 上是 `wasm-bindgen-futures`。多窗口由 `window::Id` 区分（0.12 #1964），daemon 模式下每个窗口独立 view/update 管线。

值得单说的还有 `component` 控件（`widget/src/component.rs`）：它允许"把一个 iced 应用当控件嵌入"，自带 State/Event/update/view/listen，形成 Elm 架构的局部封装——文档原话是 "In other words, a [`Component`] allows you to turn `iced` applications into custom widgets and embed them without cumbersome wiring."。这是大应用拆分状态的最接近官方方案；再往上是 0.13 引入的基于类的主题与函数式样式（见下章）。

## 布局与样式系统

布局是 iced 自带的单遍算法（`core/src/layout.rs`，加上 column/row 等控件的分布逻辑），**不是 flexbox 引擎的移植**：workspace 依赖里没有 Taffy（已核查根 Cargo.toml）。尺寸用 `Length` 表达（Fill 撑满 / Fit 收缩 / 定值），0.12 起泛化为任意像素单位（#1711），0.14 增加了 `Size::ratio`（#2861）。容器类控件：column（可 wrap，#2884）、row、grid（0.14 #2885，带 `grid!` 宏）、stack 叠放、container 对齐与 padding、scrollable 滚动、responsive 感知自身尺寸、pane_grid 动态分格。对齐语义在 0.14 有一次行为修正：布局优先级改为 Shrink 优先于 Fill（#3045），说明布局细节仍在校准期。

样式表达有三层。第一层是内联 builder（`button("+").on_press(...)`、`.width(Fill)`、`.style(|theme| ...)`）；第二层是主题系统：`core/src/theme.rs` 的 `Theme` 枚举内置 22 个命名变体（Light/Dark、Dracula、Nord、Solarized Light/Dark、Gruvbox Light/Dark、Catppuccin 四口味、Tokyo Night 三口味、Kanagawa 三口味、Ferra、Moonfly、Nightfly、Oxocarbon；2026-12-05 逐一清点，另有 `Custom`；docs.rs 0.14 文档口径也是 22 个变体加 Custom，见 GPUI Kit 对比文档引用）；每个控件族实现 `Catalog` trait 决定外观（0.13 的"Class-based Theming" #2350），支持闭包式与函数式样式（#2312、#2326），第三方主题可经 `theme::Custom::with_fn` 完全自定义（0.12 #2067）。`Palette` 配色生成在 0.14 重写为 Oklch 色彩空间（#3028）。

第三层是系统主题联动：`auto-detect-theme` 特性（0.13 #2343）、`linux-theme-detection` 特性（底层是 mundy 0.2 的 color-scheme 查询，`winit/Cargo.toml`）、0.14 的 SystemThemeChanged 订阅事件（`futures/src/subscription.rs` 的 `Event::SystemThemeChanged(theme::Mode)`）与"System theme reactions"（#3051）；`themer` 控件（0.12 #2209）可以只给子树换主题。没有暗色/亮色以外的"设计令牌"体系，也没有 Tailwind 式类名——样式的表达单位是 Rust 类型与闭包。

## 文本、输入法与无障碍

**文本管线**：整形、断行、字体回退、双向文本全部交给 cosmic-text（作者的 fork，固定 rev 6adc236…，根 Cargo.toml），0.14 期间从 0.13 升到 0.15。`core/src/text.rs` 的 `Shaping` 枚举三档：Auto（ASCII 用 Basic，其余用 Advanced，默认）、Basic（无整形无回退，最便宜）、Advanced（完整整形与字体回退），另有 `text::Wrapping` 换行策略（0.13 #2279）与可配置行高（0.10 #1828）。emoji 与复杂文字依赖所装字体；默认整形是 Basic 还是 Auto 由 `basic-shaping`/`advanced-shaping` 特性控制。字体加载走运行时任务（`runtime/src/font`），`fira-sans` 特性可直接嵌入 Fira Sans。代码高亮由 `highlighter` 特性提供（iced_highlighter，基于 syntect，0.14 改用 fancy-regex 后端，#2932），`text_editor` 控件集成高亮且修复了换主题/粘贴后的缓存失效（#2818、#2947）。

**IME（输入法）**：这是 0.14 的头等特性——"Input method support"（#2777）。`core/src/input_method.rs` 定义 `InputMethod::{Disabled, Enabled { cursor, purpose, preedit }}` 与 `Preedit { content, selection, text_size }`：控件声明光标区域与用途，预编辑文本由运行时以覆盖层绘制（文档自述这是"Over-the-spot IME"的折衷）。0.14 随附一批 IME 修复：候选窗初始位置（#2793）、预编辑在滚动内容上的偏移（#2798）、光标尺寸感知（#2918）、按字号缩放预编辑窗（#2790）。`input_method` 模块在 0.14 转为公开（#2897）。对中文开发者这是实际可用的信号，但成熟度要看 issue 跟踪。

**无障碍（accessibility）**：如实报告——**主线没有**。对本地克隆全库 grep `accesskit`、`a11y`、`accessibility`（*.rs 与 *.toml，排除 target），core/widget/runtime 等源码零命中；顶层 Cargo.toml 没有 a11y 特性。GitHub issue 检索（`search/issues?q=repo:iced-rs/iced+accessibility+in:title`，共 7 条）显示：#1849 "WIP: Iced accessibility"（open）、#552 "Implement accessibility support"（open）、#282 与 #809（open）长期挂起，#3281 已关闭。第三方 GPUI Kit 的对比文档（立场为 GPUI Kit 方，见第十六章）也写"Iced's accessibility integration is still tracked as open work (issue #552)"。唯一的例外在生态侧：pop-os/libcosmic 的 Cargo.toml 暴露 `a11y = ["iced/a11y", "iced_accessibility"]`，而它对 iced 的依赖是 `path = "./iced"` 的 git 子模块——即 COSMIC 维护着自己的 iced 分支补了无障碍层，但这不是主线能力。对比项：accesskit 生态本身很成熟（crates.io 累计 38,069,110 下载，`registries/accesskit.json`），缺的是 iced 的接入。

## 组件与平台能力清单

控件规模：`widget/src/*.rs` 共 47 个文件，扣除 lib.rs 与 helpers.rs 为 **45 个控件模块**（canvas、image、keyed、overlay、pane_grid、shader、text 等同时带同名实现目录）。作为对照口径，GPUI Kit 对比文档统计 docs.rs iced 0.14 的 widget 模块列出 35 个 struct、egui 为 16 个。分类如下（括号为源码路径）：

| 类别 | 控件 |
|---|---|
| 基础布局 | column、row、grid、stack、container、space、rule、responsive |
| 文本 | text、text_input、text_editor、rich_text（0.13）、markdown、svg |
| 交互 | button、checkbox、toggler、radio、slider、vertical_slider、progress_bar、pick_list、combo_box、tooltip、popover、mouse_area、hover、sensor、float、pin、sticky、transition |
| 容器/复合 | scrollable（0.14 智能滚动条 #2922）、pane_grid、table（0.14）、keyed、lazy、component、overlay、opaque、themer |
| 图形/媒体 | canvas、shader、image（含 image::Viewer）、qr_code |
| 其他 | action（控件动作抽象，master 新增） |

重点控件细读：

- **image::Viewer**（`widget/src/image/viewer.rs`）：构造默认 `min_scale: 0.25, max_scale: 10.0, scale_step: 0.10`，builder 暴露 `max_scale`、`min_scale`、`scale_step`、`filter_method`、`content_fit`、`padding`；State 记录缩放与平移，鼠标滚轮缩放、拖拽平移。0.14 期间修复了外部滚轮误触发（0.10 #1998）与抓取越界（0.13 #2420），配合并发图像解码上传（#3092）与 `scale`（#2755）、浮动图像（#2903）。
- **text_editor**（`widget/src/text_editor.rs`）：多行编辑器，`Content` + `Action` 模型（示例代码 `state.content.perform(action)`），支持空值提示文本、行高/字号、`LineEnding`（#2759）、Ctrl+A 全选（0.13 #2321）、自定义键绑定（#2522）、语法高亮。
- **canvas**（`widget/src/canvas.rs`）：`canvas::Program` trait 的 `draw`/`update`，Frame 几何由 lyon 支持，支持矢量文本（0.12 #2204）、线性渐变（0.5 #1448）、触摸（0.3、0.5 #1305）、图元缓存 `Cache`（0.13 支持分组 #2415），0.13 起可在 canvas 内画 image/svg（#2537）。
- **shader**（`widget/src/shader.rs`）：自述"A widget which can render custom shaders with Iced's wgpu backend"，围绕 `Program`（产出 Primitive/Storage）与 `shader::Pipeline` trait（#2876 简化 wgpu 资源管理）。
- **pane_grid**（`widget/src/pane_grid.rs`）：文档列举能力为垂直/水平分割、跟踪活动窗格、鼠标缩放、拖拽重排、热键、可配置修饰键与编程式 State API（split/swap/resize），0.14 补 `min_size`（#2911）。
- **markdown**（`widget/src/markdown.rs`）：解析为 `Item` 列表再渲染，0.14 增量解析（#2776）、可定制渲染与图像支持（#2786）、引用块（#3005）、任务列表（#3022）；明确只支持 `Item` 的变体，不支持内联 HTML（与 GPUI Kit 对比口径一致）。
- **table**（`widget/src/table.rs`，0.14 新增）：`table(columns, rows)`，列由 `table::column(header, view_fn)` 声明；起步级 API，无列宽拖拽、无内置虚拟化（GPUI Kit 对比文档结论）。
- **component**：见第六章。**sensor**：内容进出视野时发消息（源码头注释，可提前预告距离）。

再补一批控件的文档自述，它们多数没有独立章节，但从自述能看出设计取舍：

- **keyed**（`widget/src/keyed.rs`）：这份文档把 Elm 架构的取舍讲得很直白。"Continuity is the feeling of persistence of state."，而在 iced 与 Elm 架构里连续性很棘手，因为每次 `view` 调用都会重建整棵控件树；列表顶部插入一个元素，可能让列表里每个元素都丢失连续性。常规做法靠控件树的静态结构保证连续性，iced 已经这么做了；对结构多变的局部，`keyed` 让应用给出身份提示，"so that they can be compared directly without going deeper"，免去深层比较与回溯。
- **lazy**：自述是 "A widget that only rebuilds its contents when necessary."，与 keyed 解决的不是同一个问题：lazy 省的是重建，keyed 保的是状态连续。
- **popover 与 tooltip**：popover 不靠悬停出现、也不自管可见性，`popover` 参数是 `Option`，`Some` 即打开、`None` 即关闭，点击弹层之外经 `on_close` 通知应用；tooltip 默认立即显示，可用 `Tooltip::delay` 调延迟。popover 的辅助函数会自动套一层 `opaque()`。
- **opaque**：捕获控件范围内的鼠标按键按下，避免事件穿透到下层（主要给 `Stack` 与浮层用），默认只捕获按键，`capture_scroll` 可连滚轮一起捕获。
- **sticky、pin、float、hover**：粘性停靠（内容滚出可见范围时移进浮层留在视口边缘，到达父容器边缘则停在原位并被裁剪）、按固定坐标钉放、浮动、悬停时在另一个控件之上显示内容。
- **其余**：`combo_box` 是可搜索的下拉（"Combo boxes display a dropdown list of searchable and selectable options."），`pick_list` 的自述是 "Pick lists display a dropdown list of selectable options."，没有 searchable 字样；`scrollable` 自述 "Scrollables let users navigate an endless amount of content with a scrollbar."；`transition` 是做动画视图的控件（"A widget to make animated views."）；`mouse_area` 只是 "A container for capturing mouse events."；`rule` 画分隔线，`space` 加显式间距。

平台能力：窗口设置丰富——`window::Settings` 含 transparent（#2728）、closeable/minimizable（#2735）、maximized/fullscreen（#2627）、vsync（#2837）、Windows 的 skip_taskbar（0.12）、undecorated_shadow（0.13）、CornerPreference（#3128）、任务式拖拽缩放（#2642）；窗口任务可取尺寸/位置/显示器、请求用户注意、开系统菜单、拖动窗口。剪贴板用 arboard（含主剪贴板与图像剪贴板，`image` 特性）。文件对话框依赖 rfd（workspace 依赖表）。macOS URL 打开事件有订阅（`subscription::Event::PlatformSpecific(MacOS::ReceivedUrl)`）。**仓库内未见菜单栏、系统托盘、通知 API**（已核查 widget 与 runtime 模块清单）；系统信息查询走 `sysinfo` 特性（`system_information` 示例）。wasm 目标要求挂载到 `#iced` 容器（0.13 #2342）。

### 图片查看、视频播放与音频

以 `MEDIA_FACTS.md`（主调研者 2026-11-25 核实）为骨架，回源码核对后的五行结论：

| 能力 | 是否自带 | 实现与出处 |
|---|---|---|
| 图片显示 | 自带 | `image` 控件（image crate 0.25 解码，格式由特性裁剪）、`svg` 控件（resvg 0.48）；`widget/src/image.rs`、`widget/src/svg.rs` |
| 看图控件（缩放/平移） | **自带** | `image::Viewer`，缩放 0.25–10.0 倍、步长 0.10、可平移（`widget/src/image/viewer.rs` 构造函数默认值） |
| 视频播放 | **不自带** | 全库（Cargo.toml 与源码）无任何音视频依赖，已 grep 核实 |
| 音频播放 | **不自带** | 同上 |
| WebView | **不自带** | 同上；第三方 iced_webview 针对 0.13（GPUI Kit 对比文档口径，未在本地核实其代码） |

图片显示的细节值得展开：`image` 控件接受 `Handle`（文件路径或内存字节），`image` 特性默认启用 image crate 的全部编解码器，`image-without-codecs` 可裁剪体积；解码与上传在 0.14 改为并发（#3092）；`content_fit` 控制适配模式，`filter_method` 控制采样，0.13 起支持旋转（#2334）与动态透明度（#2424）。`svg` 控件用 resvg 栅格化，0.14 修复了 problematic svg 的 panic（#3123）。`image::Viewer` 是本组 9 个框架中唯一的交互式看图控件（MEDIA_FACTS 总览矩阵结论一致），做相册、行情 K 线截图、文档预览这类"看图"需求是直接可用的。

视频、音频、WebView 三项的缺口怎么补：仓库内没有官方答案，只能用通用 Rust 生态自行集成——音频一条经过本地数据核实的路是 rodio（`registries/rodio.json`：0.23.0，2026-10-11 发布，累计 14,716,942 下载）；视频与设备层方案（GStreamer/ffmpeg 管线、cpal 之类）属于通用 Rust 生态常识而非 iced 官方说法，集成效果未在本仓库核实，且没有现成 iced 控件；网页内容只能开独立窗口或走系统方案。对比参照：mygo、Asuka、NSH、NSGo 四个框架这三项都自带（系统播放器方案），egui 与 GPUI 系框架同样不自带。选型时若媒体三件套是硬需求，iced 只解决了"看图"这一项。

## 开发体验与工具链

前置要求：Rust 工具链（master 要求 1.93，edition 2024）；Linux 需要系统库——`DEPENDENCIES.md` 给出 NixOS 的 shell.nix 模板，列出 libxkbcommon、vulkan-loader（GPU 后端）、wayland（或 xorg 的 X11 各库），Wayland 动态加载由 `wayland-dlopen` 特性控制。Windows/macOS 无额外系统依赖说明。

创建项目与入口：`cargo new` 后加依赖即可。三种入口形态见第六章代码；Pocket Guide（`src/lib.rs`）示范了从 `iced::run(update, view)` 三行起步到自定义 State 的渐进路径。`run` 的真实签名（`src/lib.rs` 712 行）接受 `UpdateFn` 与 `ViewFn`，要求 `State: Default`、`Message: Send + MaybeDebug + MaybeClone`。

三种入口的模块注释各说各的定位：`run` 是一步到位的极简入口，`application` 的注释是 "Create and run iced applications step by step."（逐步配置的 builder），`daemon` 是 "Create and run daemons that run in the background."（不依附某个固定窗口的多窗口程序）。`hot` 模块的注释是 "Decorates a [`Program`] with hot reloading support."，并注明只在开启 `hot` 特性时存在。

根 `Cargo.toml` 的特性表是 `default` 加 35 个具名特性（2026-12-05 清点）。按控件开关的 image、svg、canvas、qr_code、markdown 之外，几条值得注意：`wgpu-bare` 的注释是 "Enables the `wgpu` GPU-accelerated renderer with the minimum required features (no backends!)"，括号里强调不带后端；`vello-cpu-multithreading` 给软件渲染器开多线程；`image-without-codecs` 保留 image 控件但不带任何编解码器；`strict-assertions` 用性能换严格断言；`unconditional-rendering` 退回每个运行时事件都重绘；`advanced` 开放 `iced::advanced` 模块（模块注释是 "Leverage advanced concepts like custom widgets."），写自定义控件要用；`sipper` 是对同名第三方库的支持；thread-pool、tokio、smol 三个执行器特性分别把对应的执行器设为原生平台上的 `executor::Default`。

`debug` crate 对外的度量名能看出它量什么：按生命周期分的 boot、update、view、layout、interact、draw，再细到一帧里的 prepare、render、present，另有 tasks_spawned、subscriptions_tracked、layers_rendered 几个计数；`Metadata` 带程序名、主题种子与能否时间旅行，comet 的 `Command` 只有 `RewindTo { message }` 与 `GoLive` 两种。`benches/cpu.rs` 用软件渲染器在 512 × 512、缩放 2.0 的视口上画两段界面（一段纯 ipsum 文本、一段模拟应用的组合控件）。

dev 循环与热重载：0.14 引入热重载（#3000，自述"very experimental"），特性名 `hot`，底层依赖 `cargo-hot-protocol`（根 Cargo.toml；`debug/src/lib.rs` 中 `cargo_hot::subsecond::register_handler(...)` 注册替换函数）——即 Dioxus 系的 cargo hot 机制。另有 `debug` 特性在原生平台按 **F12** 呼出调试浮层（`devtools/src/lib.rs` 的 UI 文本"Press F12 to open debug metrics"，键盘绑定 Named::F12），内含性能指标；`time-travel` 特性（#2910）配合 `devtools/src/time_machine.rs` 的 TimeMachine：记录 Message 序列，`rewind` 时从 `program.boot()` 重放前 N 条消息重建状态；`comet` 是独立调试器程序（`cargo install iced_comet`），devtools 启动时会校验 comet 版本 rev 必须等于 `6f5ba89410d407f5c7b5f5d915804594ba24a92d`（`devtools/src/comet.rs` 的 `COMPATIBLE_REVISION` 常量），beacon crate 是它与应用之间的 TCP 客户端（tokio，命令 `RewindTo`/`GoLive`，`beacon/src/lib.rs`）。

常用配置与环境变量速查：

| 事项 | 命令/配置 | 出处 |
|---|---|---|
| 跑示例 | `cargo run --package tour` | `examples/README.md` |
| Web 构建 | wasm32 目标 + webgl/webgpu 特性 | 根 Cargo.toml、CHANGELOG #2068 |
| 呈现模式 | 环境变量 `ICED_PRESENT_MODE` | CHANGELOG 0.13 |
| 后端选择 | wgpu 的 `WGPU_BACKEND` | CHANGELOG 0.3 |
| 无窗口测试 | `iced_test` crate（特性 `tester` 另见第十一章） | `test/src/lib.rs` |
| 交叉编译 | `cross` + `Cross.toml`（ghcr.io/iced-rs 的 aarch64/armv7 镜像） | `Cross.toml` |
| 发布优化 | `[profile.release-opt]`：lto、codegen-units=1、strip debuginfo | 根 Cargo.toml |

文档与学习曲线：官方书在 book.iced.rs（0.13 起才有导论章节，CHANGELOG），docs.rs API 参考带"Pocket Guide"；`src/lib.rs` 免责声明明确说文档"不会手把手教你"，并把"等书写完"作为对受挫者的建议。对新手不算友好，但对熟 Rust 的人，类型签名驱动开发体验良好（同一段免责声明的后半句）。示例即教程：`examples/` 下有 **55 个示例目录**（本地清点），tour/todos/game_of_life/pokedex 等大示例自带图文说明。示例目录本身就是一份能力清单，从名字能对上本文各章说到的点：`integration`、`custom_widget`、`custom_shader`、`custom_quad`、`multi_window`、`screenshot`、`url_handler`、`websocket`、`exit`、`system_information`、`lazy`、`component`、`table`、`pane_grid`、`markdown`、`svg`、`qr_code`、`toast`、`modal`、`multitouch`、`vectorial_text` 等。

## 测试体系

测试是 0.14 的重点投资，官方 CHANGELOG 列了两条："Headless mode testing"（#2698）与"First-class end-to-end testing"（#3059），对应两个独立 crate：

**iced_test（`test/`）**：无窗口模拟器。`test/src/lib.rs` 的文档示例展示了完整用法——用 `simulator(counter.view())` 包住一个 view，`ui.click("+")` 用选择器命中控件（`&str` 选择器按"控件包含的文本"查找），再 `ui.into_messages()` 把交互产生的消息喂回 `update`，最后断言状态。底层 `test/src/emulator.rs` 的 `Emulator` 是"跑在无头运行时中的应用"（源码头注释），能执行指令序列；`selector` crate（workspace 成员）提供 `find`/`find_all` 操作与 `is_focused` 选择器（0.14 #2664）。这个测试模型与 Elm 架构天然契合：view 是纯函数，update 是纯状态迁移，模拟器不需要真开窗口。

```rust
// 摘自 test/src/lib.rs 文档（裁剪）
let mut counter = Counter { value: 0 };
let mut ui = simulator(counter.view());
let _ = ui.click("+");
let _ = ui.click("+");
let _ = ui.click("-");
for message in ui.into_messages() {
    counter.update(message);
}
// 断言 counter.value == 1
```

**iced_tester（`tester/`）**：面向应用的端到端工具。自述"Record, edit, and run end-to-end tests for your iced applications"（`tester/src/lib.rs` 首行）；`tester::attach(program)` 把一个带录制浮层的 Program 包起来（源码可见 recorder.rs、icon.rs、combo_box/pick_list 等录制 UI 依赖），开发者按 F12 打开 tester 覆盖层，手工操作应用，工具把交互记录成可回放的指令。

这里要更正初稿的一处错误：初稿写"没有官方快照测试设施"，实际上 `iced_test` 自带快照测试，而且发布版 0.14.0 的源码里就已经有了（2026-12-05 按 `0.14.0` 标签取 `test/src/simulator.rs` 核对，`snapshot`、`matches_image`、`matches_hash` 三个函数俱在）。机制是：`Simulator::snapshot` 先按给定主题绘制，再以固定的 2.0 缩放因子调用渲染器的 `screenshot` 得到一帧位图；`Snapshot::matches_image` 把位图与磁盘上的 PNG 解码结果逐字节比较，`matches_hash` 与 SHA-256 哈希文件比较，基线文件不存在时会自动生成并判为通过，文档注释的原话是 "If the PNG image does not exist, it will be created by the [`Snapshot`] for future testing and `true` will be returned."；基线文件名带渲染器后缀（名称加渲染器名），不同渲染器各存各的。`test/src/lib.rs` 的文档在列举 `tap_key`、`typewrite` 之后也写了 "and even perform [_snapshot testing_](Simulator::snapshot)!"。

`Simulator` 的公开方法除 `click` 外还有 `find`、`point_at`、`operate`、`rebuild`（用新的 Element 重建界面并保留 id 不变的控件状态）、`resize`、`tap_key`、`typewrite`、`scroll`、`simulate`（送入一段原始事件序列）、`draw`、`snapshot`、`into_messages` 与 `drain`。选择器除了 `&str`，`selector` crate 还为 `String`、`widget::Id`、`Point` 与闭包实现了 `Selector` trait，匹配结果 `Target` 分 Container、Focusable、Scrollable、TextInput、Text、Custom 六种。另一个容易混淆的类型是 `Emulator`：`Simulator` 只包住一个 view，没有副作用；`Emulator` 跑的是完整程序，文档说它 "runs its program as faithfully as possible to the real thing"，会按 `Program` 的执行器跑订阅与任务，并提醒 "If you want to run a simulation without side effects, use a [`Simulator`](crate::Simulator) instead."。端到端指令 `Instruction` 有文本形态（`parse` 与 `Display` 互逆；断言写作 expect 加带引号的文本，控件 id 写作井号前缀），录制时相邻的移动、按下、抬起可以合并成一次点击，文档提醒合并是有损的。其余事实不变：`iced_wgpu` 等 crate 自带少量模块测试，`benches/wgpu.rs` 与 `benches/cpu.rs` 是 criterion 基准，两者都要求开启 `canvas` 特性（根 Cargo.toml 的 `[[bench]]`）。与对照框架比：egui 有 egui_kittest（基于 AccessKit 的快照/无头测试），GPUI Kit 文档两者都标"Yes"；iced 这边快照测试与录制 E2E 都有官方设施；与 egui_kittest 的差别主要在无障碍这条路径（iced 主线没有无障碍树，见第八章），这是我的判断。

## 打包、分发与更新

产物形态是普通 Rust 二进制（各平台静态链接），Web 产物是 wasm 模块。**仓库不提供打包、签名、公证、商店上架或自动更新的任何设施**——已核查：workspace 成员中没有 bundler/updater 性质的 crate，CHANGELOG 与 README 均未涉及。这部分完全留给开发者：桌面分发用 cargo-bundle/自建脚本，更新走自建通道。这与 Tauri/Electron 类"全家桶"框架是结构性差异，选型时要预留工程量。

交叉编译是官方投入过的点：`Cross.toml` 配置了 `aarch64-unknown-linux-gnu` 与 `armv7-unknown-linux-gnueabihf` 两个目标，镜像为 ghcr.io/iced-rs/aarch64 与 ghcr.io/armv7；更早的 0.4.0 CHANGELOG 记录了为树莓派优化的 OpenGL 兼容（OpenGL 3.0+/GLES 2.0+）与官方 aarch64/armv7 Docker 镜像。体积方面没有官方数字，唯一可比口径来自 GPUI Kit 对比文档（该方立场见第十六章）：iced Hello World 约 **~11 MB**，egui 约 ~5 MB，Qt 约 ~20 MB（文档自注"来自不同构建条件的近似参考，非验证过的最小值"）。发布构建建议用仓库自带的 `release-opt` profile（lto + 单 codegen-unit + strip）。CI 方面仓库用 GitHub Actions（README 的 test 状态徽章指向 test.yml workflow）。Web 分发按 0.13 约定挂到 `#iced` 容器（#2342）。`Cross.toml` 全文只有两个目标段，各指定一个 ghcr.io/iced-rs 镜像并设 `xargo = false`；`[[bench]]` 两个条目都 `harness = false` 且 `required-features = ["canvas"]`。文档滞后不止 README 一处：`examples/README.md` 末尾的链接定义仍指向 `../native` 与一个独立的 iced_web 仓库，而克隆里没有 `native/` 目录。

## 性能

仓库与文档**没有发布跨框架基准数据**——本次在 README、CHANGELOG、docs/ 目录中均未找到任何帧率/延迟/内存数字（已核查）。能核实的事实只有架构层面的性能设计与间接证据：

- 渲染管线按图元类型批量提交：0.14 把 quad shader 改为单 SDF（#2967）、三角形同色合批（0.6 #1538）、mesh 绘制加 draw_mesh_cache（#3070）、StagingBelt 缓冲上传（0.13 #2357）；
- 增量渲染与脏区：CPU 渲染器增量渲染自 0.10（#1811），damage 跟踪修复持续到 0.14（#2651）；
- 响应式渲染（0.14 #2662）：只有控件请求才重绘，另有 `unconditional-rendering` 特性可退回旧模式；column/row 图元剔除（#2611）；
- 文本与图像缓存：glyphon 管线复用（0.13 #2430）、图像图集驱逐策略放宽（0.13 #2403）、并发图像解码上传（0.14 #3092）、subpixel glyph 定位（0.10 #1921）；
- 默认功耗偏好 HighPerformance（0.14 #2813）与 `vsync` 开关（#2837）。

仓库自带的 criterion 基准只量渲染器本身：`benches/wgpu.rs` 向 wgpu 请求高性能偏好、不绑定任何表面的适配器，跑四组场景各分轻重两档（canvas 画 10 个与 1,000 个对象、layered text、dynamic text、advanced shaping）；`benches/cpu.rs` 用软件渲染器量文本与组合界面的绘制。仓库里没有这些基准的读数（本次未在 README、CHANGELOG、docs 中找到），要用得自己在目标机器上跑。

第三方唯一可比口径仍是 GPUI Kit 对比文档：它明确拒绝给帧率排名（"no shared workload, hardware, or presentation measurement backs a cross-framework FPS figure"）。我的判断是：iced 的性能特征与 egui 同属 wgpu 自绘阵营，架构上的增量渲染、图元缓存与并发解码都是成熟设计；但"响应式渲染"是 0.14 才落地的新机制，缺少公开数据佐证收益，选型时建议对自己的工作负载实测（仓库 criterion 基准 benches/ 可作起点）。

## 生态与社区

官方周边：文档站 iced.rs、书 book.iced.rs、docs.rs API、examples（55 个）；社区渠道为 Zulip（iced.zulipchat.com）与 Discord（README 徽章）；开发赞助方是 Kraken 旗下 Cryptowatch 团队（README "Sponsors" 原文）。官方没有 llms.txt 或 AI 编码智能体技能包（iced.rs 站点在本次采集环境不可达，未能核实该站是否新增，已列入"存疑"）。

第三方库与应用（均为本次核实过的数据）：

| 项目 | 数据 | 说明 |
|---|---|---|
| iced_aw | 0.14.1；累计 627,516 / 近 90 天 125,433 下载 | "Additional widgets for the Iced GUI library"，最活跃的第三方控件集 |
| iced_layershell | 0.19.1；累计 93,256 / 近 90 天 20,125 | "layershell binding for iced"，Wayland layer-shell 场景（面板/启动器） |
| pop-os/libcosmic | 974 star | "GUI platform toolkit for developing COSMIC applications and applets"；依赖 iced（`path = "./iced"` 子模块分支），暴露 iced 的 wgpu/wayland/markdown 等特性 |
| pop-os/cosmic-epoch | 7,064 star | COSMIC 桌面环境元仓库，全套应用（cosmic-files 318 star 等）经 libcosmic 跑在 iced 上——**已用 gh api 核实其依赖** |
| squidowl/halloy | 4,647 star | IRC 客户端，依赖 `iced = "0.15.0-dev"`，是 README showcase 首图 |
| hecrj/icebreaker | README showcase 第二图 | 作者本人的示例应用 |
| iced_webview | 未本地核实 | GPUI Kit 对比文档提及，针对 iced 0.13，"no verified integration here for current Iced 0.14" |

生态判断：COSMIC 是最重的生产背书（整个桌面环境的面板、文件管理器、设置等都基于 libcosmic/iced），halloy 是轻量工具的样板。但与 egui 的第三方生态（wiki 登记的 dock、plot、commonmark 等系列 crate）相比，iced 的第三方层明显更薄，控件缺口（菜单、托盘、表格虚拟化）经常要应用自己补。中文资料：官方无中文文档；社区博客散见，本次未采集到成体系的中文教程（未核实项）。

## 版本演进与 API 稳定性

发布历史（releases.json 与 CHANGELOG 整理；注意 **0.11.0 从未发布**，从 0.10.0 直接跳到 0.12.0）：

| 版本 | 日期 | 里程碑 |
|---|---|---|
| 0.1.0-alpha | 2019-09-05 | 首发，renderer-agnostic，示例跑在 ggez |
| 0.1.0-beta | 2019-11-25 | 拆分 native/batteries-included 双 crate |
| 0.1.0 | 2020-04-02 | Canvas、PaneGrid、Svg、订阅、可插拔执行器 |
| 0.2.0 | 2020-11-26 | OpenGL 渲染器、overlay、PickList、QRCode |
| 0.3.0 | 2021-03-31 | 触摸、image::Viewer、Tooltip、smol |
| 0.4.0 | 2022-05-03 | stateless widgets、Component、WebGL 实验 |
| 0.5.0 | 2022-11-10 | stateless 稳定化、一等主题、操作（operations）、Lazy |
| 0.6.0 | 2022-12-07 | 小版本，非均匀圆角等 |
| 0.7.0 | 2023-01-14 | 控件驱动动画、垂直滑块、chrome-trace 剖析 |
| 0.8.0 | 2023-02-18 | 泛化像素单位、Group overlay |
| 0.9.0 | 2023-04-13 | MouseArea、channel 订阅、平台专属窗口设置 |
| 0.10.0 | 2023-07-28 | 文本整形/字体回退/wgpu 大改、软件渲染器、增量渲染 |
| 0.12.0 | 2024-02-15 | 多窗口、TextEditor、Shader、阴影、WebGPU 优先 |
| 0.13.0 | 2024-09-18 | Program/Task/Daemon API、markdown、类主题 |
| 0.13.1 | 2024-09-19 | 修补 |
| 0.14.0 | 2025-12-07 | 响应式渲染、时间旅行、IME、热重载、E2E、table/grid |
| （master） | 0.15.0-dev | vello_cpu CPU 渲染器、wgpu 30 |

API 稳定性政策： adhere to Semantic Versioning（CHANGELOG 头部声明），但在 0.x 时代每个 minor 都是破坏性边界；`examples/README.md` 开头警告"Iced moves fast and the `master` branch can contain breaking changes!"并维护 `latest` 分支供跟随发布版。典型破坏规模可从版本史读出：0.5 完全替换旧控件 API、0.13 换掉 Command→Task 与 Application trait、0.14 改变 `Widget::update` 签名（#2781）并引入可变控件方法（#3038）。1.0 没有 ETA：ROADMAP.md 只指向外部图形路线图，README 与 lib.rs 双重声明 experimental。CHANGELOG 的政策也说明主干变化不会及时落到文件里，头部一句是 "This file does not track [unreleased changes][Unreleased]."——所以 0.14.0 之后主干上的改动（比如 CPU 渲染器换成了 vello_cpu）要读源码与提交记录才能知道。对使用者的现实含义：锁小版本、跟着 `latest` 分支迁移，或用 libcosmic 这类稳定封装层。

## 与相关框架的对比

本组 9 个框架的定位光谱（数据来源标注在各列；iced 数据全部来自本地克隆与 API JSON；未本地核实的以"未核实"注明）：

| 维度 | iced | egui | GPUI（Zed） | GPUI Kit | gpuikit | NSH | NSGo | mygo | Asuka |
|---|---|---|---|---|---|---|---|---|---|
| 语言 | Rust | Rust | Rust | Rust | Rust | Rust+TSX | Go | Go | Asuka 语言 |
| 范式 | Elm 架构（retained） | immediate mode | retained + 声明式 | 声明式 + 组件库 | SwiftUI 风格组件 | 组件/信号 | Elm 式 | 声明式 | 细粒度信号 |
| 渲染 | wgpu + vello_cpu 自绘 | eframe glow/wgpu 自绘 | GPUI 自绘（Zed） | 同 GPUI | 同 GPUI | 平台原生 + GPUI/HTML | 平台原生 | 平台原生/网页 | 平台原生控件 |
| 原生控件 | 否 | 否 | 否 | 否 | 否 | 是（每平台） | 是 | 是 | 是 |
| 平台 | Win/mac/Linux/Web | Win/mac/Linux/Web(+引擎) | 桌面为主 | 桌面+实验移动/Wasm | 桌面 | 6 平台 | 6 平台 | 6 平台+浏览器 | 6 平台+浏览器 |
| 图片 | 自带+Viewer | 自带显示 | img/svg | img/svg+加载/失败替代视图 | 无专门 | Image | Image | ui.Image | Image |
| 视频/音频/WebView | 均不自带 | 均不自带 | 均不自带 | 实验性 WebView（Wry）、语音输入 | 均不自带 | 三项自带 | 三项自带 | 三项自带 | 三项自带 |
| 更新模型 | Message→update→view | 每帧 immediate | Entity/状态驱动 | 组件状态 | 组件状态 | 信号/组件 | Message | 消息 | signal 细粒度 |
| 无障碍 | 主线无（#552 open） | AccessKit + kittest | 未见材料 | partial（自评） | 未核实 | 未核实 | 未核实 | 未核实 | 未核实 |
| 累计下载 | 3,494,179 | 33,189,114 | 561,726 | 523,060 | 2,074 | nsh crate 非此项目（勿混用） | 未核实 | 未核实 | 未核实 |
| 最新版本节奏 | 0.14.0（2025-12-07，距上版 14.5 个月） | 0.37.0（2026-10-15，高频） | gpui 0.2.2 | gpui-kit 0.11.0 | 0.9.0（pre-1.0） | 未核实 | 未核实 | 未核实 | alpha 自述 |
| 成熟度 | experimental 自述 | 最广泛的 Rust GUI 生态 | Zed 生产使用 | Apache-2.0 组件库 | pre-1.0 自述 | 未核实 | 未核实 | 未核实 | alpha 自述 |

（表格中 egui 下载与版本来自 `registries/egui.json`；GPUI 系来自 registries 对应文件；GPUI Kit 行的部分能力判断引用其 `website/docs/comparison.md`——**该文档由 GPUI Kit 项目撰写，立场偏自家**，其中"~11 MB / ~5 MB"的体积与组件计数 35/16 采用了它对 docs.rs 的统计口径，已注明。NSH/NSGo/mygo/Asuka 四列的媒体能力来自 MEDIA_FACTS.md 的逐仓库核实，其余列因无本地材料标"未核实"。）

**与 egui 对比（最细）**。范式是根本分歧：egui 是 immediate mode——每帧用 `ui.button("...")` 直接画出并即时交互（`clone-egui/README.md` 示例），状态由框架暂存（如 text edit 的内容），心智是"每帧重画一切"；iced 是 Elm 架构——view 产出控件树但状态归应用所有，事件变成 Message 排队，update 串行处理，副作用类型化。同一计数器的两种写法，可以并排感受范式差异：

```rust
// egui（clone-egui/README.md，每帧执行）
ui.horizontal(|ui| {
    ui.label("Your name: ");
    ui.text_edit_singleline(&mut name);
});
if ui.button("Increment").clicked() { age += 1; }

// iced（README.md，事件驱动）
fn update(counter: &mut Counter, message: Message) {
    match message {
        Message::Increment => counter.value += 1,
        Message::Decrement => counter.value -= 1,
    }
}
fn view(counter: &Counter) -> impl Widget<Message> {
    button("+").on_press(Message::Increment)   // 按下只是发消息
}
```

后果各异：egui 写起来最快（其 README 自称"aims to be the easiest-to-use Rust GUI library"），即时反馈直观，但应用状态与 UI 代码耦合深，复杂界面靠立即模式惯用法维护；iced 前期仪式重（State/Message/update/view 四件套、lib.rs 免责声明明示需要熟 Rust），但状态机显式、消息可录制可重放（test/tester 正是建立在这一点上），大型应用的逻辑可测试性更强。控件完备度：egui widgets 模块 16 个 struct（docs.rs 0.36 口径，GPUI Kit 文档统计），表格虚拟化/列宽靠 egui_extras、图表靠 egui_plot、markdown 靠第三方——官方核心小、第三方补全成熟；iced 官方 45 个模块自带 table/grid/pane_grid/markdown/rich_text，但表格无虚拟化无列宽拖拽，第三方层薄。节奏与体量：egui 累计下载是 iced 的 9.5 倍（33,189,114 对 3,494,179），近 90 天下载 3 倍多（10,855,456 对 889,964），发布高频；iced 单维护者、14.5 个月一个大版本。无障碍是 egui 的硬优势（AccessKit 集成 + egui_kittest；GPUI Kit 对比文档亦如此标注）；iced 主线为零。媒体能力两者相同：都只解决图片显示。Web 支持：两者都有 wasm 路径（iced tour 示例跑 web；egui 有在线 web demo），都非 HTML 应用。学习曲线：egui 起步成本最低，iced 对 Rust 类型系统要求最高（its own words："very unforgiving"，但"easy to learn for advanced Rust programmers"）。场景结论：工具原型、调试器、嵌入式面板选 egui 更快；需要确定性状态机、录制测试、canvas/shader 自绘、或想被 COSMIC 生态收编时选 iced。

**与 GPUI 系对比**。GPUI 是 Zed 的私有出身框架（`registries/gpui.json`："Zed's GPU-accelerated UI framework"，0.2.2），性能与编辑器场景验证充分，但生态与文档服务 Zed 自身；GPUI Kit（Longbridge，Apache-2.0，523,060 下载）与 gpuikit（pre-1.0，2,074 下载）都是其组件层。GPUI Kit 的对比文档给了公允度尚可的能力矩阵：GPUI Kit 组件 75+、带编辑器/DataTable/VirtualList/Dock 这些 iced 没有的重型组件，也提供实验性 Wry WebView 与语音输入；iced 的优势维度是 Web（Yes 对 partial）、MIT 许可（对 Apache-2.0 的偏好因团队而异）与 Elm 架构的简单性。若目标是"Zed 风格的密集桌面工具"，GPUI Kit 覆盖更广；若要 Web 目标与更保守的许可，iced 占优。

**与原生控件四件套（NSH/NSGo/mygo/Asuka）对比**。这四个框架的本质优势是平台一致性（菜单、输入法、无障碍、媒体播放都由系统控件承担）与媒体三件套自带；代价是多语言栈（Go/Asuka/TSX）或平台后端各自维护。iced 的相对优势在纯 Rust 单一二进制、Web 目标（NSGo/NSH 的 web 端是 HTML 桥，iced 是 wasm 自绘）与状态模型的函数式纯度；相对劣势正是无障碍（系统控件路线天然继承平台无障碍）与媒体。对 Wails/Tauri/Flutter/Slint/Qt 等无本地材料的方案，仅作定位对比（web 容器 vs 自绘原生 vs 跨端引擎），不引用其数据（未核实）。

## 风险、局限与适用建议

风险清单（按严重度）：

1. **无障碍缺失是合规级风险**。主线源码零 accesskit 引用，#552 等问题常年 open；屏幕阅读器支持完全依赖 COSMIC 分支（libcosmic 的 `path = "./iced"` 子模块）这种非主线方案。有 ADA/EN 301 549 类合规要求的产品当前不应选 iced。
2. **单维护者 + 慢节奏**。最近 100 次提交 96 次出自 hecrj；0.13→0.14 隔了 14 个半月。上游健康状况依赖一个自然人，Cryptowatch 的赞助（README）是现实缓解但不构成承诺。
3. **experimental 自述 + 文档滞后**。README 的 tiny-skia 渲染器描述已与 master 不符；lib.rs 明言文档不手把手；书未完成。新人上手成本高，issue 检索是日常。
4. **媒体缺口**。视频、音频、WebView 三不自带（第 9 章详证），需要自建管线或改选他框架。
5. **重型表格/虚拟化缺口**。table 控件是起步级：无列宽拖拽、无官方虚拟化承诺（GPUI Kit 对比文档与本地 `widget/src/table.rs` 一致）。
6. **0.x 破坏性变更常态化**。0.5/0.13/0.14 三次大规模 API 置换；master 直接追新的项目（如 halloy 用 0.15.0-dev）要有跟随迁移的工程预算。
7. **Linux 系统依赖与 wasm 限制**。Wayland/X11 库、vulkan-loader 要自行装配（DEPENDENCIES.md）；Web 端依赖 WebGL/WebGPU 可用性。

适合：Rust 技术栈的桌面工具与仪表盘（行情、IRC、开发者工具）；状态复杂、需要确定性测试与消息重放的应用；大量自绘图形（canvas/shader）且不需要系统控件保真度的产品；想进 COSMIC/Linux 桌面生态的团队；需要 Web(wasm) 目标的原生风格应用。
不适合：屏幕阅读器合规场景；视频/音频/网页嵌入为核心功能的应用；需要菜单栏、系统托盘、通知中心集成的传统桌面形态（无内置 API，需自建）；期望 1.0 稳定承诺与商业支持的大型团队；快速原型验证（egui 起步更快）。
选型建议（我的判断）：把它当作"Rust 界的 Elm/Redux + 自绘渲染器"来评估——如果团队的架构收益来自显式状态机与可测试性，14.5 个月的版本间隔和无障碍缺口可以绕（锁版本、不依赖屏幕阅读器）；如果收益来自生态和开箱能力，egui 或原生控件系框架更合适。用 libcosmic 做封装可以继承 COSMIC 的工程实践（含其分支的 a11y），但意味着绑定 pop-os 的维护节奏，需要自行评估。

## 参考资料与核实说明

**数据采集时间**：2026-11-25（除特别注明）。

本地文件（相对仓库根目录）：

- `README.md`、`CHANGELOG.md`、`ROADMAP.md`、`Cargo.toml`、`Cross.toml`、`DEPENDENCIES.md`、`src/lib.rs`（Pocket Guide 与 run 签名）
- `core/src/lib.rs`、`core/src/text.rs`（Shaping）、`core/src/theme.rs`（主题变体）、`core/src/input_method.rs`（IME）
- `widget/src/image/viewer.rs`（Viewer 默认 0.25/10.0/0.10）、`widget/src/table.rs`、`widget/src/component.rs`、`widget/src/text_editor.rs`、`widget/src/canvas.rs`、`widget/src/shader.rs`、`widget/src/pane_grid.rs`、`widget/src/markdown.rs`、`widget/src/qr_code.rs`、`widget/src/sensor.rs`
- `runtime/src/lib.rs`（Action 枚举）、`runtime/src/task.rs`（Task）、`futures/src/subscription.rs`（订阅事件）、`program/src/lib.rs`（Program trait）、`winit/src/lib.rs`、`winit/Cargo.toml`（mundy 主题检测）
- `debug/src/lib.rs`（cargo-hot 钩子）、`devtools/src/lib.rs`（F12）、`devtools/src/comet.rs`（COMPATIBLE_REVISION）、`devtools/src/time_machine.rs`、`beacon/src/lib.rs`、`test/src/lib.rs`、`test/src/emulator.rs`、`tester/src/lib.rs`、`vello_cpu/`（master CPU 渲染器）
- `examples/README.md`、`examples/tour/src/main.rs`
- API JSON：`meta.json`（创建时间/star/fork/watch/open issues/语言推送时间）、`releases.json`（18 个）、`commits.json`（最近 100 条，2026-09-30→2026-11-19）、`contributors.json`（前 100 名）、`languages.json`
- crates.io：`registries/iced.json`、`iced_core.json`、`iced_widget.json`、`iced_wgpu.json`、`iced_runtime.json`、`iced_graphics.json`、`iced_renderer.json`、`iced_winit.json`、`iced_aw.json`、`iced_layershell.json`、`vello_cpu.json`、`rodio.json`、`egui.json`、`gpui.json`、`gpuikit.json`、`gpui-kit.json`、`accesskit.json`
- 对照：`clone-egui/README.md`、`clone-gpui-kit/website/docs/comparison.md`（GPUI Kit 立场）、`clone-mygo/README.md`、`clone-asuka/README.md`、`clone-nsh/README.md`、`clone-nsgo/README.md`、`clone-gpuikit/README.md`、`MEDIA_FACTS.md`
- `gh api` 现场核实：`users/hecrj`；`repos/pop-os/libcosmic/contents/Cargo.toml`（iced 子模块依赖与 a11y 特性）；`repos/pop-os/cosmic-epoch`（元仓库）；`repos/squidowl/halloy/contents/Cargo.toml`（iced 0.15.0-dev 依赖）与仓库元数据；`search/issues?q=repo:iced-rs/iced+accessibility+in:title`（7 条）

外部 URL（正文中已引用的）：https://iced.rs、https://book.iced.rs、https://iced.zulipchat.com、whimsical.com 路线图链接（`ROADMAP.md` 内）、hecrj/coffee#35（README 链接）。

**未能核实 / 存疑事项**：

1. iced.rs 站点在本次采集环境超时不可达，无法核实官网是否提供 llms.txt 或 AI 技能包；iced_webview crate 的现状（GPUI Kit 文档称针对 0.13）未能在本地核实代码。
2. vel­lo_cpu 切换的确切提交区间：CHANGELOG 尚无 0.15 条目，切换证据来自 Cargo.toml 默认特性、workspace 成员、目录结构与 2026-11-19 的提交消息，发布版 0.14.0 本身仍是 tiny-skia——"master 已切、release 未切"是稳妥表述。
3. 内置主题变体总数：初稿只读到 17 个命名变体、按 docs.rs 0.14 的口径写"约 22 个"；2026-12-05 在 `core/src/theme.rs` 的 `Theme` 枚举逐一清点，恰为 22 个命名变体加 `Custom`，正文已改为确定数。
4. mygo/Asuka/NSH/NSGo 的 star 数、版本节奏等元数据无本地 API 数据，正文对比表中相关单元格标"未核实"；`registries/nsh.json` 是同名命令行 shell crate，与 Native Shell 无关，已避免误用。
5. 二进制体积 ~11 MB 等数字来自 GPUI Kit 对比文档的第三方转述（其自注为近似参考值），非实测。

**2026-12-05 增补**：本篇初稿按纯汉字计不足 1 万，2026-12-05 补写了 `Widget` 与 `Program` 两个 trait 的契约、内置订阅与任务清单、窗口设置字段、三种入口与特性表、十余个控件的文档自述、`Simulator`/`Emulator`/选择器与端到端指令格式、调试度量、`Cross.toml` 与基准声明、CHANGELOG 的政策（其余内容仍是 2026-11-25 的调研，头条数字没有重新采集）。补写内容回源到 2026-11-25 之前 master 的最后一个提交（`98bd48fe011efc0ec5819fee0fa7673a7169ff11`，2026-11-19 12:06 UTC，与初稿记录的最近推送一致）的仓库归档，逐字引文经脚本核对；新增出处在 `core/src/widget.rs`、`core/src/window/settings.rs`、`program/src/lib.rs` 与 `program/src/preset.rs`、`runtime/src/` 各模块、`futures/src/event.rs` 与 `keyboard.rs`、`selector/src/`、`test/src/`、`widget/src/` 各控件、`debug/src/lib.rs`、`benches/cpu.rs` 与 `benches/wgpu.rs`、`src/` 各入口模块、根 `Cargo.toml` 的特性表、`Cross.toml`、`CHANGELOG.md`、`examples/README.md`。补写时订正两处：其一，初稿称 iced 没有官方快照测试设施，实际 `iced_test` 自带，且发布版 0.14.0 已有（按标签取源码核对）；其二，`component` 控件文档的一句引语初稿是转述，已改回原文。另把内置主题数从"约 22"改为逐一清点的确定数。
