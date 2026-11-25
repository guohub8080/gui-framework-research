# egui 深度调研：Rust 的 immediate mode GUI 库

> 本文是 GUI 框架系列调研的第 3 篇，数据采集于 2026-11-25。一手材料是 `emilk/egui` 仓库与官方 wiki 的本地克隆、GitHub API 返回的 JSON、crates.io 的 JSON；少量社区数据来自我用 `gh api` 亲自检索的 issue，以及抓取到的 docs.rs 0.37.0 文档页。文中"README 自述""发布说明写道"是项目自己的说法，"我的判断是"是我的分析，引用第三方测量时会注明是谁测的。

## 一页看懂

egui（读作 "e-gooey"，README 特意提醒不要写成 "EGUI"）是 Emil Ernerfeldt 从 2018 年底开始编写的 Rust GUI 库，采用 immediate mode：每一帧由应用代码重新描述整个界面，没有需要长期持有的控件对象，也没有点击回调。`README.md` 把它定位为一个简单、快速、高度可移植的 immediate mode GUI 库，可以跑在 Web、原生环境和游戏引擎里。

它最独特的三件事：

1. **纯 immediate mode、零回调。** 界面代码就是一个普通函数，例如 README 首页的 `if ui.button("Increment").clicked() { age += 1; }`。应用状态由你自己的 Rust 结构体保存，egui 不替你存滑块的值，因此也不存在"界面显示的数据过期了"这类不同步问题。
2. **"egui 是库，不是框架"的分层。** `egui` 本体只依赖 `emath` 与 `epaint`，不知道自己运行在哪个系统上；窗口、输入、渲染全部交给集成层（官方的 `eframe`、`egui-winit`、`egui-wgpu`、`egui_glow`，或第三方的 `bevy_egui` 等）。这套分层让它成为游戏引擎里最常见的 Rust 界面方案之一，官方 wiki 登记了 26 个第三方集成。
3. **渲染器无关，同一份代码跑 Web 与原生。** egui 的最终产出只是带纹理的三角形网格，任何能画三角形的后端都能把它显示出来。官方框架 `eframe` 从 0.34.0 起默认用 wgpu，Web 上优先 WebGPU、再退到 WebGL；glow（OpenGL）仍然是可选项。

成熟度：最新版 0.37.0（2026-10-15），crates.io 上 `egui` 累计下载 33,189,114 次、共 67 个版本，GitHub 32,474 star，开发非常活跃。但项目自己承认仍在 heavy development：`crates/egui/src/lib.rs` 开头写着每个新版本都有 breaking changes，`README.md` 也写着 "egui is still work in progress"。

最适合：Rust 写的工具类桌面程序、调试面板、可视化与数据查看器、游戏内界面、需要同时发布 Web 版的原生小工具、想给已有的 wgpu 或 OpenGL 项目快速加一层界面的场景。

最不适合：追求平台原生外观的产品；需要托盘、原生菜单、网页嵌入、视频音频播放这类系统能力的产品；对 API 稳定性敏感、不能跟着每两个月升级一次的项目；界面主体是超长列表又不肯做行级虚拟化的程序。

| 关键数据 | 内容 |
|---|---|
| 语言 | Rust（仓库语言构成 98.90%）；工作区 lint 设置了 `unsafe_code = "deny"` |
| 许可证 | MIT OR Apache-2.0 |
| 创建时间 | 2019-01-13（GitHub 仓库）；crates.io 首版 2020-05-30 |
| 最新版本 | 0.37.0（2026-10-15）；最低 Rust 版本 1.95，edition 2024 |
| star / fork / watch | 32,474 / 2,432 / 146 |
| 平台 | `eframe` 官方支持 Web（Wasm）、Linux、macOS、Windows、Android；iOS 只在 CI 里做编译检查 |
| 渲染方式 | GPU 自绘；`eframe` 默认 wgpu（Web 上 WebGPU 优先、回退 WebGL），可选 glow（OpenGL）；不使用任何原生控件 |
| 数据截止 | 2026-11-25 |

## 项目档案

| 项目 | 内容 |
|---|---|
| 仓库 | `emilk/egui`，默认分支 `main`；官网 <https://www.egui.rs/>（可在线运行 demo）；API 文档 <https://docs.rs/egui> |
| 作者 / 维护 | Emil Ernerfeldt（GitHub @emilk）。`RELEASES.md` 写明发布一般由 emilk 操作，rerun-io 组织（emilk 在那里是 CTO）拥有全部 crate 的发布权限 |
| 许可证 | MIT OR Apache-2.0（GitHub API 的自动识别只显示了 Apache-2.0，以工作区 `Cargo.toml` 与 crates.io 元数据为准） |
| 创建时间 | 2019-01-13 |
| 语言构成 | Rust 98.90%，Python 0.33%，Shell 0.27%，HTML 0.25%，WGSL 0.19%，GLSL 0.06% |
| star / fork / watch | 32,474 / 2,432 / 146 |
| open issue + PR | 1,178（搜索 API 的拆分是 969 个 issue 加 208 个 PR） |
| 发布 | GitHub Releases 46 个（其中 1 个是 0.26.0-alpha.1）；crates.io 上 `egui` 共 67 个版本，最新 0.37.0（2026-10-15） |
| 贡献者结构 | API 返回的前 100 名贡献者中，提交数居前的是 emilk 3127、lucasmerlin 228、rustbasic 61、YgorSouza 51、Wumpf 39、abey79 26 |
| 是否单人项目 | 不是，但高度集中：emilk 一人占这 100 人提交总量的 77.7%，前 5 名合计 87.1%；2026-10-05 到 2026-11-24 之间的最近 100 次提交里 emilk 34 次、lucasmerlin 13 次 |
| 工具链 | 最低 Rust 1.95（`rust-toolchain` 文件固定 1.95.0），edition 2024，resolver 2 |

贡献者数据来自 GitHub API 的第一页（100 人），所以百分比只描述这 100 人，不是全部贡献者。

**时间线**（日期来自 GitHub Releases 与各 crate 的 CHANGELOG）：

| 日期 | 事件 |
|---|---|
| 2018 年底 | `CONTRIBUTING.md` 自述 egui 是作者断断续续做的周末项目，起点是 2018 年末 |
| 2019-01-13 | GitHub 仓库创建 |
| 2020 年 | 项目由 Emigui 改名为 egui |
| 2020-05-30 | 首个 GitHub Release 与 crates.io 版本 0.1.0 |
| 2021-01-04 | `eframe` 首个版本 0.7.0；此前 `egui_web` 是独立的 Web 集成 crate |
| 2021-10-24 | 0.15.0：新增 `egui-winit` 与 `egui_glow` |
| 2022-02-22 | 0.17.0：默认绘制器由 WebGL 换成 glow；`egui_web` 在 0.17 与 0.18 之间并入 `eframe` |
| 2022-08-20 | 0.19.0：加入 wgpu 渲染后端 |
| 2022-12-08 | 0.20.0：集成 AccessKit |
| 2023-11-23 | 0.24.0：多窗口（viewport）支持 |
| 2024-02-05 | 0.26.0：Label 文本可选 |
| 2024-09-26 | 0.29.0：多 pass 布局（`Context::request_discard`）与 `UiBuilder` |
| 2024-12-16 | 0.30.0：Android 支持；`egui_kittest` 首次发布 |
| 2025-07-10 | 0.32.0：Atom、重写 Popup 与菜单、改进 SVG |
| 2025-10-09 | 0.33.0：`egui::Plugin` trait |
| 2026-03-26 | 0.34.0：字体后端换成 skrifa + vello_cpu；以 `Ui` 为主要入口；`eframe` 默认渲染器改为 wgpu |
| 2026-06-25 | 0.35.0：`egui_inspection` 检查协议与 `egui_mcp`；Classes |
| 2026-08-05 | 0.36.0：改进移动端键盘支持 |
| 2026-10-15 | 0.37.0：彩色 emoji 与系统字体回退、`CompletionPopup`、实验性主题插件 |

## 背景与动机

作者是 Emil Ernerfeldt。`CONTRIBUTING.md` 开头写得很直白：egui 是他自 2018 年底以来时断时续的周末项目，有时会因忙别的事回复很慢。开发现在由 Rerun 赞助——`README.md` 页脚称 Rerun 是构建多模态数据流可视化 SDK 的创业公司，并把 Rerun Viewer 列为用 egui 做出的专业级应用。这双重身份解释了其后几年的演进方向：Rerun 需要什么（多 pass 布局、快照测试、无障碍树、检查协议），egui 就长出什么。

做 egui 的动机来自 Dear ImGui。`README.md` 的 Inspiration 一节写道："That library revolutionized how I think about GUI code and turned GUI programming from something I hated to do to something I now enjoy." egui 把 ImGui 的 immediate mode 思路搬到了 Rust。README 在讲 ID 时特意做了一个对比：egui 里两个同名的按钮不会互相干扰，而 Dear ImGui 会。

`README.md` 的 Goals 一节列了 11 条目标，可以归成四组：

- **易用**：最易用的 GUI 库；难以写出错误，不应 panic。
- **可移植、易集成**：同一份代码跑 Web 与原生；只要能画带纹理的三角形就能用。
- **纯粹与可扩展**：纯 immediate mode、没有回调；容易写自己的控件（官方把 `crates/egui_demo_lib/src/demo/toggle_switch.rs` 当教程）；模块化。
- **克制**：没有 `unsafe` 代码；依赖最少；附带简单 2D 图形 API（`epaint`）。

紧跟着 Goals 的两句话是理解 egui 定位的关键。第一句在 `README.md` 中原文是："egui is *not* a framework. egui is a library you call into, not an environment you program for." 第二句是作者加的提醒：egui 并不声称已经达成了全部目标，它仍在开发中。

Non-goals 只有两行：不做最强大的 GUI 库；不做原生外观的界面。`README.md` 的 "Who is egui for?" 一节据此划出了三条边界——不用 Rust 的人、想要原生外观的人、想要升级时不被破坏的人（至少目前）都不适合 egui。

仓库里没有独立的设计宣言文档：`docs/` 只有 `accessibility.md`；根目录的 `ARCHITECTURE.md` 约 60 行、已落后于代码——"Crate overview" 只列 10 个 crate，缺 `ecolor`、`egui_kittest`、`egui_inspection`、`egui_system_font_provider`。真正反映当前设计意图的材料是 `crates/egui/src/lib.rs` 顶部的 crate 级文档（docs.rs 上 egui 的首页就是它），以及 `CHANGELOG.md` 每个大版本开头的 Migration guide。

## 架构总览

### crate 分层与依赖方向

`crates/` 下有 17 个目录，但真正发布的是 14 个 crate（`scripts/publish_crates.sh` 按依赖顺序逐个 `cargo publish`）。另外两个目录只是存根：`egui_plot` 只剩一行 README，说明它已迁到独立的 `emilk/egui_plot` 仓库；`egui_web` 的 README 说明它过去是独立 crate，在 0.17 与 0.18 之间被并入 `eframe`，目录里只留了一份历史 CHANGELOG。所以任务简报里提到的"新 crate `egui_web`"并不存在，它是一个遗留目录。

按职责可以分成五层：

| 层 | crate | 职责（依据各自的 Cargo.toml 与 README） | 依赖方向 |
|---|---|---|---|
| 数学 | `emath` | 最小 2D 数学库：`Vec2`、`Pos2`、`Rect`、`lerp`、`remap`、`TSTransform` 等 | 不依赖其他 egui crate |
| 颜色 | `ecolor` | `Color32`、`Rgba`、`hex_color!` 宏 | 只依赖 `emath` |
| 绘制 | `epaint`、`epaint_default_fonts` | 把 2D 图形与文字变成带纹理的三角形：`Shape`、`Mesh`、字体加载与排版、曲面细分；后者是 `include_bytes!` 进来的默认字体 | `epaint` 依赖 `emath` 与 `ecolor`，以及 harfrust、skrifa、vello_cpu 等文字库 |
| 界面核心 | `egui` | `Context`、`Ui`、控件、容器、布局、样式、内存、ID、无障碍树 | 只依赖 `emath` 与 `epaint`，外加 accesskit、ahash、bitflags 等九个小依赖 |
| 扩展 | `egui_extras` | 图片加载器、表格、`Strip` 布局、日期选择、语法高亮、SVG glyph——作者把它定义为"实验性功能，以及那些依赖太重、不该进 `egui` 的功能" | 依赖 `egui` |
| 集成：输入 | `egui-winit` | 把 winit 事件翻译成 egui 事件，处理粘贴板、光标、链接、IME、拖放文件 | 依赖 `egui` 与 winit |
| 集成：渲染 | `egui-wgpu`、`egui_glow` | 把 egui 输出的三角形网格画到屏幕上 | `egui-wgpu` 的必需依赖只有 `epaint`（`egui` 是可选的），`egui_glow` 依赖 `egui` 与 glow |
| 集成：框架 | `eframe` | 官方框架：事件循环、窗口创建、Web 适配、状态持久化、渲染器选择 | 依赖 `egui`、`egui-winit`，可选 `egui-wgpu`、`egui_glow`、`egui_system_font_provider`、`egui_inspection` |
| 辅助 | `egui_system_font_provider`、`egui_inspection`、`egui_kittest` | 系统字体回退；运行时检查协议；测试框架 | `egui_system_font_provider` 只依赖 `epaint`；后两者依赖 `egui` |
| 演示 | `egui_demo_lib`、`egui_demo_app` | demo 的界面代码；编译成网页或原生可执行文件的薄包装 | `egui_demo_lib` 刻意只用 `egui` 的公开 API |

这张表里有两个细节值得记住。第一，两个渲染后端都不需要完整的 `egui`：`egui-wgpu` 只依赖 `epaint`，说明渲染层消费的是"已经排版并曲面细分的三角形"，与控件无关。第二，`egui` 自己的默认特性是空的（`default = []`），从 0.37.0 起连默认字体都不再默认打包，由应用或集成层决定要不要 `default_fonts` 特性。`egui/Cargo.toml` 对此的注释是：只有应用才应该决定是否为打包字体付出体积代价。

"egui 是库不是框架"这句话落到代码上就是：`egui` 不知道什么是窗口、键盘或 GPU，它只接受一个 `RawInput`，吐出一个 `FullOutput`。`README.md` 写了一个集成每帧必须做的四件事：收集输入交给 egui、调用应用的界面代码、处理 egui 的输出（光标变化、粘贴、纹理分配）、渲染 egui 产出的三角形网格。窗口与事件循环是 `eframe` 这一层才有的概念。

### ASCII 架构图

```
+--------------------------------------------------------------------------+
| 你的应用：struct MyApp + impl eframe::App { fn ui(&mut self, ui, frame) } |
+----------------------------------+---------------------------------------+
                                   | eframe::run_native / eframe::WebRunner
+----------------------------------v---------------------------------------+
| eframe（官方框架）                                                          |
|   native/ : run.rs  glow_integration.rs  wgpu_integration.rs  file_storage |
|   web/    : web_runner.rs  events.rs  text_agent.rs  web_painter_*.rs     |
+--------------+---------------------------+-------------------------------+
               |                           |
     +---------v----------+       +--------v----------+   +----------------+
     |     egui-winit     |       | egui-wgpu（默认）  |   | egui_glow（可选）|
     | winit 事件 -> egui |       | wgpu / WebGPU /    |   | OpenGL / WebGL  |
     | 粘贴板、光标、IME、 |       | WebGL              |   |                |
     | 拖放文件            |       +--------+----------+   +-------+--------+
     +---------+----------+                | 只依赖 epaint           |
               |                           |                         |
               |                  +--------v-------------------------v-------+
               |                  | epaint：Shape -> Mesh，文字排版，曲面细分   |
               |                  | ecolor：Color32 / Rgba     emath：Vec2 / Rect |
               |                  +--------------------+--------------------+
               |                                       |
     +---------v---------------------------------------v---------------------+
     |                       egui（核心，无 unsafe）                            |
     | Context / Ui / Widget / Response / Id / Memory / Sense / Style / Painter |
     | widgets/  containers/  layout.rs  plugin.rs  viewport.rs  memory/         |
     +--------------------------------------------------------------------------+
```

### 一次"从应用代码到屏幕"的数据流

以原生 `eframe` + wgpu 为例，一帧的数据按下面的顺序流动：

1. winit 送来操作系统事件（鼠标、键盘、窗口尺寸、IME），`egui-winit` 把它们翻译成 `RawInput`：一串 `Event`、屏幕矩形、`pixels_per_point`、各 viewport 状态。
2. `eframe` 调用 `ctx.run_ui(raw_input, |ui| app.ui(ui, frame))`；`Context` 先 `begin_pass`（喂输入、跑交互判定），执行闭包，再 `end_pass` 得到 `FullOutput`。若这一遍有控件调用 `Context::request_discard` 且未到 `Options::max_passes`（默认 2），闭包立刻再跑一遍。
3. 每个控件做四件事：量尺寸、分配空间、检查交互、把 `Shape` 追加到当前图层。例如 `ui.button("Save file")` 排文字算大小、定位置、查悬停按下、挑颜色，加入矩形与文字图形，返回 `Response`。
4. `eframe` 处理 `platform_output`（光标、链接、复制文本）与 `viewport_output`（窗口命令），把 `shapes` 交给 `ctx.tessellate(shapes, pixels_per_point)` 得到 `Vec<ClippedPrimitive>`——带裁剪矩形的 `Mesh` 或 `PaintCallback`。
5. `egui-wgpu` 上传 `textures_delta`（字体图集与用户纹理增量），按图层绘制三角形；遇 `PaintCallback` 调用应用回调。
6. 呈现到屏幕。是否再来一帧取决于有无 `Context::request_repaint`；无输入无动画时不白白消耗 CPU。

`FullOutput` 的五个字段是这条链路的契约（`crates/egui/src/data/output.rs`）：`platform_output`、`textures_delta`、`shapes`、`pixels_per_point`、`viewport_output`。

### 核心抽象

| 抽象 | 作用 | 出处 |
|---|---|---|
| `Context` | 源码注释称它是"Your handle to egui"。实现是 `Context(Arc<RwLock<ContextImpl>>)`，保存 `InputState`、`Memory`、`PlatformOutput` 等；可以廉价 Clone，编译期断言 `Send + Sync`，所以能拿到别的线程去调用 `request_repaint` | `crates/egui/src/context.rs` |
| `Ui` | 放控件的一块区域：一个矩形加一种 `Layout`。源码里有 166 个公开方法，0.34 起还 `Deref` 到 `Context`，于是 `ui.ctx().input(…)` 可以直接写成 `ui.input(…)` | `crates/egui/src/ui.rs` |
| `Widget` | 一个只有一个方法的 trait：`fn ui(self, ui: &mut Ui) -> Response`。控件用 builder 模式构造，用完即弃 | `crates/egui/src/widgets/mod.rs` |
| `Response` | 一次交互的结果：`clicked`、`dragged`、`hovered`、`changed`、`has_focus`、`on_hover_text` 等，共 74 个公开方法 | `crates/egui/src/response.rs` |
| `Id` | 64 位标识，egui 靠它跨帧追踪控件（拖动中的滑块、窗口位置、折叠状态） | `crates/egui/src/id.rs` |
| `Memory` | egui 在帧与帧之间保留的全部数据 | `crates/egui/src/memory/mod.rs` |
| `Sense` | 控件对点击、拖动是否敏感 | `crates/egui/src/sense.rs` |
| `Style` | 全局样式：`text_styles`、`spacing`、`interaction`、`visuals`、`animation_time` 等 | `crates/egui/src/style.rs` |
| `Painter` | 在某个区域、某个图层上画 `Shape` 与文字 | `crates/egui/src/painter.rs` |
| `Plugin` | 钩子集合：`setup`、`on_begin_pass`、`on_end_pass`、`input_hook`、`output_hook`、`on_widget_under_pointer`、`on_exit` | `crates/egui/src/plugin.rs` |
| `RawInput` / `FullOutput` | 集成层与 egui 之间的输入输出契约 | `crates/egui/src/data/` |

这些抽象的关系：`Context` 是唯一的全局状态容器；每个 `Ui` 持有 `Context` 克隆、一块矩形和一套 `Style`；`Widget` 在 `Ui` 上申请空间返回 `Response`；跨帧记忆以 `Id` 为键存进 `Memory`；画出来的是 `epaint::Shape`。`Plugin` 把"每帧前后都要做的事"（标签文本选择、拖放负载、调试文字）从核心拆出去——`Context::default` 注册了 `CallbackPlugin`、`DebugTextPlugin`、`LabelSelectionState`、`DragAndDrop` 四个内置插件。

## 渲染与绘制模型

### 谁负责画

egui 是完全的 GPU 自绘：按钮、文字、滚动条、窗口标题栏全部由 egui 排版、`epaint` 变三角形、渲染后端绘制，不用任何平台原生控件。Web 上也不是 WebView 或 DOM——`crates/eframe/README.md`：`eframe` 与 egui 编译成 Wasm，用 WebGPU（可用时）或 WebGL2 渲染，Web 技术栈其余部分几乎不用。唯一用到 DOM 的是输入辅助：一个不可见文本元素（text agent）接收键盘与 IME，README 自承移动端拉起软键盘"并不总能成功"。

### 两个渲染后端

| 后端 | 图形技术 | 覆盖平台 | 在 `eframe` 中的地位 |
|---|---|---|---|
| `egui-wgpu` | wgpu（工作区固定 30.0），着色器是 WGSL（`egui.wgsl`、`clear.wgsl`、`texture_copy.wgsl`） | 原生走 wgpu 的各后端；Web 上优先 WebGPU，0.34.1 起回退到 WebGL | 0.34.0 起的默认后端 |
| `egui_glow` | glow（工作区固定 0.17.0），着色器是 GLSL；原生窗口上下文由 glutin 提供 | 原生 OpenGL；Web 上是 WebGL | 可选：开启 `glow` 特性，并把 `NativeOptions::renderer` 设为 `Renderer::Glow` |

`crates/eframe/Cargo.toml` 写明取舍：一般没必要同时开 `wgpu` 和 `glow`，都开则用 `NativeOptions::renderer`/`WebOptions::renderer` 选择；从默认 wgpu 换 glow 能显著减小二进制（含 `.wasm`）体积。

### "0.34 换了默认渲染后端"的核实结论

这个说法成立，但要说准：0.34.0 换的是**默认值**，glow 并没有被移除。一手证据有三处，彼此吻合：

- `crates/eframe/CHANGELOG.md` 的 0.34.0 条目："Make `wgpu` the default renderer for `eframe` and egui.rs [#7615]"。对应的 PR #7615 由 emilk 在 2025-11-13 合并，说明里写着：想用 glow 就关掉 `eframe` 的默认特性再手动开启 `glow`；egui.rs 网站也随之改成 wgpu，有 WebGPU 就用 WebGPU，否则用 WebGL。
- crates.io 的元数据：`eframe` 0.33.3 的 `default` 特性列表里有 `glow`，没有 `wgpu`；0.34.0 的 `default` 列表里有 `wgpu`，没有 `glow`。两个版本之间只隔了 105 天。
- 改默认值的动机记录在 issue #5889（emilk，2025-04-08）：维护两个后端意味着重复的代码和维护负担，而 Rust 图形社区正在向 wgpu 收敛。作者担心的是编译时间与 wasm 体积，他给的快速测试是 demo 网页用 glow 构建 5.9 MiB、用 wgpu 构建 8.3 MiB。

需要提醒的是，0.34.0 的 GitHub Release 正文把亮点列为字体后端换 skrifa、`ScrollArea` 边缘渐隐、以 `Ui` 为入口这三件，并没有提渲染器换默认值——这件事只写在 `eframe` 自己的 CHANGELOG 里。仓库文档也有滞后：`README.md` 的 FAQ 仍然说在 `eframe` 下 `Shape::Callback` 拿到的是 glow 上下文，`crates/egui_glow/README.md` 仍然说 `eframe` 用 `egui_glow` 渲染。

### 从 Shape 到屏幕

`epaint::Shape` 在 main 分支有 14 个变体：`Noop`、`Vec`、`Circle`、`Ellipse`、`LineSegment`、`Path`、`Band`、`Rect`、`Text`、`Mesh`、`QuadraticBezier`、`CubicBezier`、`Callback`、`Clear`。`Context::tessellate` 把它们变成带裁剪矩形的 `ClippedPrimitive`，文字与图片最终都是带纹理的三角形（`Mesh`）。`TessellationOptions` 暴露整套开关：抗锯齿靠 `feathering`（沿法线外扩出渐变窄边），另有 `coarse_tessellation_culling`、`prerasterized_discs`、像素对齐选项、`bezier_tolerance`；开 `egui/rayon` 特性后曲面细分可并行。

颜色约定在 `crates/egui/src/lib.rs` 的 "Debugging your renderer"：颜色用预乘 alpha，混合函数必须是 `(ONE, ONE_MINUS_SRC_ALPHA)`；egui 偏好 gamma 空间混合，不要用 sRGB 纹理或 sRGB 帧缓冲。自写集成时文字发虚或窗口过暗，官方排查方向是 `pixels_per_point`、采样器半像素偏移与混合模式。

### 动画与合成

egui 没有独立的合成器或动画引擎。动画的实现方式是：控件用 `Context::animate_bool` 这类函数取一个 0 到 1 之间的插值，并在值还没到头时请求重绘；典型时长由 `Style::animation_time` 决定，0.35.0 把默认值从 0.1 秒放慢到 0.2 秒。是否出下一帧完全由重绘请求驱动（`request_repaint`、`request_repaint_after`），空闲时不出帧。0.35.0 起 `eframe` 把 wgpu 配置成默认低延迟，并允许在运行时调整垂直同步与帧延迟；0.36.2 修掉了一个等待重绘时占满一个 CPU 核心的问题。

把操作系统自己绘制的视图（网页、视频、地图）嵌进 egui 界面，已发布的 0.37.0 里没有官方机制；main 分支 2026-11-10 合并的 PR #8854 新增 `egui::EmbeddedView` 钩子，参考实现是 rerun-io/egui_crates 的 `egui_webview`（自述开发中、未发布）。细节见第 9 章 WebView 小节——这些都未进入正式版本。

### 没有软件渲染器

egui 自身不带 CPU 渲染器。issue #1129（2022-01-17 开启，至今未关闭）里 emilk 的诉求是把 egui 输出直接变成图片，用于回归测试、示例截图与无 GPU 环境兜底；社区第三方实现 `egui_software_backend` 的数据见第 13 章。

## 状态管理与更新模型

### immediate mode 的原理

docs.rs 的 "Understanding immediate mode" 与 `crates/egui/src/lib.rs` 的 crate 级文档是同一份文字。它用 `if ui.button("click me").clicked() { take_action() }` 举例：这行代码每帧执行一次，egui 每次都要排版按钮文字得到尺寸、决定屏幕位置、检查悬停点击、挑颜色、往待绘制列表加一个矩形和一个文字图形，返回带 `clicked` 的 `Response`。文档总结：并没有一个按钮被创建出来存放某处，这次调用的产出只是带颜色的图形和一个 `Response`。

滑块的例子更能说明状态归属：egui 读你的 `f32` 显示滑块、按拖动量修改它，但并不替你保存——状态持久化是使用者的责任，通常就是 `App` 结构体里的普通字段。

### 优点

`README.md` 列的好处全部来自"没有需要长期持有的界面对象"：不需要打断代码流程的回调；不担心回调引用已销毁的东西；界面代码放在普通函数里，不必为界面造对象；界面不存状态、展示的就是最新状态，也就没有不同步问题。作者概括：大量代码、复杂度和 bug 都消失了。

### 代价一：布局悖论与多 pass

README 的 "Why immediate mode" 一节把布局难题讲得很透：对话框居中要先知道大小，知道大小要先排版内容，而 immediate mode 的排版代码同时也在检测交互——必须在不知道窗口多大时就决定它放在哪。README 直言这是 immediate mode 的根本性短板，任何解法都自带副作用。

egui 实际用了三种手段：

- **用上一帧的尺寸。** 窗口和 `Grid` 都这么做，代价是首次显示会有一帧布局不对（README 说的 first-frame jitter）。
- **`Context::request_discard`。** 控件可请求丢弃本遍视觉输出立刻再跑一遍，用错的 pass 量尺寸、对的 pass 布局。`Options::max_passes` 默认 2，`Grid` 首显时就会调用，用户看不到猜错列宽的那帧。文档提醒要节制使用——多跑一遍界面代码，可能带来 CPU 占用与帧抖动。
- **原子控件不需要变通。** 按钮这类控件在显示之前尺寸就已知，所以居中按钮和标签不需要任何特殊处理。

这套机制是 0.29.0 引入的（当时叫 `UiBuilder::sizing_pass` 加 `Context::request_discard`），发布说明把它定位成"绕开 immediate mode 常见限制的工具"，第三方库可以据此做更复杂的布局。main 分支上还有一个 2026-11-25 新开的 issue #8942，报告当某个 pass 调用 `request_discard` 时未被消费的输入事件会被丢掉——说明多 pass 的边界情况仍在打磨。

### 代价二：CPU 占用

README 自己给出的量级是：多数情况下 egui 每帧占用 1 到 2 毫秒（作者自述，未附测试环境），且仍有很大优化空间。要小心滚动区域里塞进非常大的界面——内容每帧都要重新排版；作者建议避免巨大的滚动区域，或只排版可见部分，如此性能损失通常很小。反过来，高度交互场景（README 举的窗口缩放，浏览器重排会吃掉大量 CPU，egui 可在 60 FPS 下平滑完成）immediate mode 可能更快。空闲不出帧、重绘由请求驱动，细节见第 13 章。

### 代价三：ID

有些状态即使是在 immediate mode 里也希望由 GUI 库保留，例如窗口的位置大小、用户在某个区域滚动了多远。这时需要给 egui 一个在父级内唯一的标识种子。egui 默认拿窗口标题当 ID 来存窗口位置，所以两个同名窗口（或者标题会变的窗口）必须另外提供 ID。

`crates/egui/src/id.rs` 的类型注释解释了 ID 的三类用法：按钮、滑块这类没有记忆的控件可以用位置当标识，拖动期间位置不变就够用；窗口、折叠头这类需要在布局变化后仍然记得状态的控件，位置显然不够；标签这类既无状态也不参与交互的控件根本不需要标识。egui 用 ID 追踪"当前正在拖动哪个滑块"，而这里的 ID 是自动生成的，所以两个同名按钮并不冲突。

0.37.0 对 ID 做了一轮清理（属该版 breaking changes）：`Id::new`、`AsId`、`From<&str> for Id` 弃用，新增 `Id::unique`、`IdSaltSet`、`IdSaltMap`，`Panel` 构造函数改收 `impl AsIdSalt`。调试构建下 ID 冲突会警告，demo 的 "ID Test" 页演示了两个同名折叠头同时展开的问题。

### egui 到底保留了哪些状态

答案是 `crates/egui/src/memory/mod.rs` 里的 `Memory`，它的类型注释是 "The data that egui persists between frames"。其中与使用者相关的主要字段如下：

| 字段 | 内容 | 是否随 `persistence` 特性序列化 |
|---|---|---|
| `options: Options` | 全局选项：主题偏好、缩放、`max_passes`、是否开启屏幕阅读器等 | 是 |
| `data: IdTypeMap` | 以 `Id` 为键的控件"浅层状态"：折叠头是否展开、`ScrollArea` 滚了多远、`TextEdit` 的光标在哪 | 是 |
| `caches: CacheStorage` | 帧间缓存，源码注释建议用于 1 到 100 毫秒量级的计算 | 否（`serde(skip)`） |
| `areas` | 每个 viewport 一份 `Areas`：自由浮动区域（窗口）的位置、大小、叠放顺序 | 是 |
| `interactions` | 每个 viewport 的交互状态：谁被悬停、谁被拖动、谁拥有拖放负载 | 否 |
| `focus` | 焦点信息 | 否 |
| `popups` | 当前打开的是哪个弹出层 | 否 |

也就是说，egui 保留的是两类与应用数据无关的东西："界面几何与交互状态"（窗口位置、滚动位置、正在拖动的控件）与可选的帧间缓存，业务数据从不进入 `Memory`。开 `persistence` 特性后 `Memory` 可用 serde 序列化；`eframe` 每 30 秒（`App::auto_save_interval` 默认值）及退出时调 `App::save`，原生写应用数据目录、Web 写 Local Storage。

### 状态变更如何传导到像素

这里没有响应式图，也没有 diff。链路是：某个值改变（用户输入、后台线程经 channel 送来数据），下一次运行界面代码时控件读到新值，重新生成 `Shape`，后端画出来。要点四个：

- **重绘需要被请求。** 输入触发的改变自带重绘；后台线程的改变要调用 `Context::request_repaint()`——`Context` 是 `Send + Sync` 的，可克隆给其他线程。
- **交互判定发生在帧首。** 交互逻辑在每帧开头基于上一帧输出运行，新出现的控件同一帧内无法被点击；事先知道 `Id` 时可用 `Context::read_response` 在画控件前知道它是否被交互。
- **重绘时机可精细控制。** `request_repaint_after(duration)` 做定时刷新；0.37.0 新增 `Context::set_repaint_observer` 观察谁在请求重绘。
- **窗口不可见时不出 pass。** 0.34 起 `eframe` 只在应用可见时调用 `App::ui`；另有 `App::logic` 在界面隐藏但仍需运转逻辑时被调用（内部走 `Context::run_logic`），不扰动控件状态。

### 多窗口：immediate、deferred、embedded

`crates/egui/src/viewport.rs` 把子窗口（viewport）分三种：`show_viewport_immediate` 接收 `FnOnce` 立即执行，通信最简单，但父子任何一方重绘另一方都得跟着，N 个窗口可能付出 N 倍 CPU；`show_viewport_deferred` 独立重绘、性能最好，代价是回调需 `Send + Sync`，状态包在 `Arc<RwLock<T>>`、通信用 channel；集成层不支持多窗口时（包括 Web）退化为嵌在 `egui::Window` 里的 embedded 模式。多窗口 0.24.0 加入，`eframe` 原生后端支持、Web 后端不支持。

### 并发与线程模型

界面代码在单个线程上运行，没有多线程布局。`Context` 的方法都是 `&self`，内部可变性由一把 `RwLock` 保护，访问方式是传闭包（如 `ctx.input(|i| i.key_down(Key::A))`）；README 解释这是短时间加锁的事务式访问，让使用者能并行运行各自的界面逻辑，同时避免重复加锁死锁。闭包内部不得再锁同一个 `Context`。自带 `egui::Mutex`（parking_lot 包装）从 0.32.2 起在调试构建下加锁超 30 秒会 panic，作简单死锁检测；0.33.0 迁移指南提醒长持锁处改用标准库或 parking_lot。

异步方面，README FAQ 建议不要在界面代码里 `.await`，用 `std::sync::mpsc` 的 `try_recv`、`Arc<Mutex<Value>>`、`poll_promise::Promise`、`tokio::sync::watch` 与并发任务通信。真正的并行只在两处：可选的并行曲面细分，与 `egui_extras` 图片加载器的后台线程。

### 插件

0.33.0 引入 `egui::Plugin` trait 取代 `Context::on_begin_pass`/`on_end_pass`；发布说明指出插件状态可直接放在插件结构体上，不必写进 memory，也更容易加新钩子。现有 `setup`、`on_begin_pass`、`on_end_pass`、`input_hook`、`output_hook`、`on_widget_under_pointer`、`on_exit` 七个钩子，`input_hook`/`output_hook` 可查看或修改 `RawInput` 与 `FullOutput`；`eframe::App` 对应有 `raw_input_hook` 与 `output_hook`。

## 布局与样式系统

### 布局算法

egui 的布局是自写的单遍、基于游标的算法，不是 flexbox、grid 或 Taffy。每个 `Ui` 持有一个 `Layout`，由四个参数描述：主方向（`LeftToRight`、`RightToLeft`、`TopDown`、`BottomUp`）、交叉轴对齐、是否换行、是否两端对齐；构造函数有 `left_to_right`、`top_down_justified`、`centered_and_justified` 等。控件按顺序放进 `Ui`、游标随之推进，擅长"一行控件""一列带间距的面板"这类工具型界面，不擅长需要来回协商尺寸的复杂排版。

在此之上有四个补充机制：

- **`Grid`**：简单网格，用上一帧记录的最大列宽来排布，首次显示时用 `request_discard` 遮掉抖动。
- **`Atom`**（0.32.0）：控件内部的最小布局单元，可以是 `WidgetText`、`Image` 或 `Custom`。`Button`、`Checkbox`、`RadioButton` 改用 `AtomLayout` 之后，可以直接写成 `ui.button((image, "Click me!"))`。0.37.0 又把 `AtomLayout` 拆成了 `WidgetAtom` 与 `ContainerAtom`。
- **`Panel`**（0.34.0）：统一的 `Panel` 取代了被弃用的 `SidePanel` 与 `TopBottomPanel`，支持拖动调整大小、拖动关闭（0.35.0）和拖动重新打开（0.36.0）。
- **`Scene`**（0.31.0）与 **`Aligned`**（0.37.0）：前者是可平移、可缩放、没有滚动条也没有边界的容器；后者用来把一组控件居中或靠边对齐。

发布说明把 Atom 称为迈向更强大布局引擎的第一步，并说后面还有更多。目前想要 flexbox、CSS block 或 grid 布局，要靠 wiki 登记的第三方 crate `egui_taffy`、`egui_flex`。

### 单位与坐标

坐标都是屏幕空间逻辑点，原点左上、X 向右 Y 向下，角度为弧度；逻辑点与物理像素由 `pixels_per_point` 换算（高 DPI 屏可能是 2.0）。`Context::set_zoom_factor` 整体缩放界面；0.24.0 起 `eframe` 支持 Cmd 加减号缩放。曲面细分阶段有多个把文字、线段、矩形对齐到物理像素的选项。

### 样式表达

样式集中在 `egui::Style` 一个结构体里，`Ui` 与 `Context` 都能改它：

| 字段组 | 内容 |
|---|---|
| 文字 | `text_styles: BTreeMap<TextStyle, FontId>`，其中 `TextStyle` 有 `Small`、`Body`、`Monospace`、`Button`、`Heading` 以及自定义的 `Name(Arc<str>)`；另有 `override_text_style`、`override_font_id`、`wrap_mode`、`number_formatter` |
| 间距 | `spacing: Spacing`（21 个公开字段）：按钮内边距、控件交互尺寸、`item_spacing` 等 |
| 交互 | `interaction: Interaction`：`interact_radius`、`resize_grab_radius_side`、`tooltip_delay`、`show_tooltips_only_when_still`、`selectable_labels`、`multi_widget_text_select` 等 8 个字段 |
| 颜色 | `visuals: Visuals`（36 个公开字段）：窗口底色、各级控件在非激活、悬停、激活三种状态下的颜色、选区颜色、暗色与亮色两套 |
| 其他 | `animation_time`、`scroll_animation`、`hover_highlight`、`compact_menu_style` 等 |

改法两种粒度：全局用 `ctx.set_global_style(...)` 或 `ctx.all_styles_mut(|style| ...)`（同时改暗亮两套）；局部用 `ui.scope(|ui| { ui.visuals_mut().override_text_color = Some(Color32::RED); … })`，作用域结束自动还原。0.34.0 为消除混淆把 `Context::style` 改名 `global_style`。

### 主题与暗色模式

`ThemePreference` 有 `Dark`、`Light`、`System` 三值，默认跟随系统；`eframe` 从 0.22.0 起跟随系统明暗切换，0.36.0 起连 OS 窗口装饰（标题栏）也随应用主题同步。内置预设只有暗亮两套，更多靠社区：wiki Theming 一节登记了 `catppuccin-egui`、`egui-theme`、`egui-stylist`、`egui-fontcfg`、`egui_colors`、`twill`、`modern-egui` 七项。

### Classes 与实验性主题插件

egui 没有 Tailwind 风格类名，也没有独立设计令牌文件，它分三步走自己的路：0.34.0 加入 per-widget style；0.35.0 给 `UiBuilder` 加 Classes——用 `ui.scope_builder(UiBuilder::new().with_class("my_container"), …)` 给容器标类名，控件里检查 `ui.stack().iter().any(|s| s.classes.has("my_container"))` 据此改变尺寸颜色；0.37.0 加入实验性主题插件——开 `experimental` 特性后实现 `StyleProvider` trait（如 `fn style(&mut self, args: &StyleArgs<'_>) -> ButtonStyle`），按类名定制内置控件样式，`ctx.add_widget_theme::<ButtonStyle>(MyTheme)` 注册，`examples/styling_engine` 演示可实时编辑的主题面板。

终点写在 issue #3284（"CSS-like styling"，2023-08-28 开启）的行动计划：第一版 classes、插件系统选择 `WidgetStyle`、缓存输出、层级化 class 系统，最后做可单独成 crate、可选启用的 CSS 规则引擎；开头还希望样式放进单个文本文件并支持热加载。README FAQ 评价现状是自定义能力还不如 CSS；该 issue 至今未关闭，后两步未完成。

## 文本、输入法与无障碍

### 字体系统

0.34.0 换掉字体渲染后端：`ab_glyph` 改为 skrifa+vello_cpu，支持字体微调（hinting）与可变字体参数（variations）；0.35.0 改用 harfrust 做字形整形，改进字距与连字。当前 `epaint` 的文字依赖是 `font-types`、`harfrust`、`skrifa`、`vello_cpu` 加若干 Unicode 属性库。

字体分两级。第一级**预配置字体**：`FontDefinitions` 里 `font_data` 是名字到 `FontData` 的映射，`families` 是每个 `FontFamily`（`Proportional`、`Monospace`、`Name`）到字体名列表的映射，查字形按顺序回退。开 `default_fonts` 特性默认打包三款：等宽 Hack、比例字体 Ubuntu-Light、3.5 KB 图标子集 `egui-icons`；单色 emoji（NotoEmoji、emoji-icon-font）需单独开 `monochrome_emoji_fonts`，约增 1 MB。第二级**按需发现**：通过 `FontProvider` trait 缺字时询问，如系统字体。

安装自己的字体有两条路，`examples/custom_font/src/main.rs` 两条都演示了：

```rust
// 追加一个字体（节选自 examples/custom_font/src/main.rs）
ctx.add_font(FontInsert::new(
    "my_font",
    egui::FontData::from_static(include_bytes!(
        "../../../crates/epaint_default_fonts/fonts/Hack-Regular.ttf"
    )),
    vec![
        InsertFontFamily {
            family: egui::FontFamily::Proportional,
            priority: egui::epaint::text::FontPriority::Highest,
        },
        InsertFontFamily {
            family: egui::FontFamily::Monospace,
            priority: egui::epaint::text::FontPriority::Lowest,
        },
    ],
));
```

`FontPriority::Highest` 把它排在已有字体之前，`Lowest` 则作为最后的回退。

### CJK 与非拉丁文字

这是中文开发者最需要搞清楚的一点，而且官方材料之间存在时间差：

- **egui 本体的立场（至今未变）**：docs.rs 0.37.0 的 "Installing additional fonts" 一节与 `crates/egui/src/lib.rs` 的原文是："The default egui fonts only support latin and cryllic characters, and some emojis. To use egui with e.g. asian characters you need to install your own font (`.ttf` or `.otf`) using [`Context::set_fonts`]." README 的 FAQ 也是同样的回答。也就是说，在 `bevy_egui` 这类不走 `eframe` 的集成里，显示中文仍然要自己带字体。
- **`eframe` 0.37.0 的新默认**：新增 `system_fonts` 特性且默认开启，原生平台上由新 crate `egui_system_font_provider` 在缺字时向操作系统要字体。它的 README 写道，默认字体覆盖拉丁、希腊、西里尔，遇到日文、阿拉伯文或天城文时 egui 会画出 `◻`；这个 crate 通过 fontique 使用操作系统自己的字体回退（CoreText、DirectWrite、fontconfig 或 Android 的 `fonts.xml`），把字体文件以内存映射的方式装进 egui。想关掉可以设 `NativeOptions::system_font_fallback = false`。
- **Web 上**：`eframe` 用 `Context::add_glyph_rasterizer` 注册一个基于 Canvas 2D 的 `GlyphRasterizer`（源码在 `crates/eframe/src/web/canvas_glyphs.rs`），把 egui 不认识的字素簇交给浏览器画出来再放进字体图集。

对中文有两条具体的源码级细节值得知道。第一，汉字回退与系统区域设置有关：`egui_system_font_provider` 默认取系统 locale，并提供 `with_locale` 覆盖；源码注释说明 Han 的回退字体是按语言区分的，例如可能给一个缺少大量简体字的日文字体，所以当当前 locale 的字体画不出这个字时，会依次尝试 `zh-SG`、`zh-TW`、`ja`、`ko`。第二，egui 的折行规则考虑了 CJK：`crates/epaint/src/text/unicode.rs` 里的 `is_cjk_break_allowed` 列出了一串不允许出现在行首的字符（`）`、`」`、`』`、`。`、`、`、`，` 等），0.37.0 的修复列表里有一条就是不在 CJK 行首放全角闭合标点；另外 CJK 字形会跳过亚像素定位以节省图集空间。

两点保留意见。其一，`egui_system_font_provider` 的 README 仍写系统 emoji 字体被跳过（含位图或彩色字形，epaint 画不了），而 main 分支已在检查位图与 `COLR` 字形、epaint 新增 `color_fonts` 特性——0.37.0 头条就是彩色 emoji，这块变化很快，落地效果需在目标平台验证。其二，双向文本尚未实现：`text_layout.rs` 注释写明等 RTL/bidi 支持加入后再按文字体系切分；阿拉伯字母可借系统字体显示，正确的双向排序不能指望。

### 文本选择与编辑

Label 的文本可选是 0.26.0 加入的，内部实现是一个内置插件 `LabelSelectionState`。`TextEdit` 支持多行、复制粘贴、撤销与 emoji；0.37.0 加入双击拖动与三击拖动选择、`CompletionPopup` 自动补全，以及用类 CSS 的 classes 实现的 `AtomLayout::selectable`（0.35.0，需主动开启）。文本模型由 `TextBuffer` trait 抽象，编辑器类控件可以接入自己的缓冲区；`egui_extras` 提供 `syntect` 高亮和一个不依赖 syntect 的回退高亮器。

### 输入法

egui 用 `Event::Ime(ImeEvent)` 表达输入法事件，`ImeEvent` 有三个有效变体：`Preedit { text, active_range_chars }`（正在组词，空字符串表示输入法已退出）、`Commit(String)`（上屏）、`DeleteSurrounding { before_chars, after_chars }`（常见于东亚输入法的回删）；`Enabled` 与 `Disabled` 已被标记为不再使用。集成层通过 `ViewportCommand` 的 `IMEAllowed`、`IMEPurpose`、`IMERect` 三个命令告诉平台输入法的状态与候选窗位置。`egui-winit` 把 winit 的 `Ime::Preedit` 与 `Ime::Commit` 翻译成上述事件。

从 CHANGELOG 看这是持续修补的一条线：0.28.0 引入新 `Event::Ime` 并修中文输入法问题；0.29.1 暂禁 Linux 输入法修 Backspace 问题、0.31.0 重新启用；0.34.0 大幅改进；0.35.0 给组词加下划线与光标；0.36.0 让补全、纠错与输入法在移动端（eframe Web 版）正确工作。我的判断：桌面三大平台常见输入法已可用，移动端原生输入仍是短板——README 的 Web 限制一节也直言移动端文字编辑不如普通网页应用。

### 无障碍

egui 把控件树暴露给 AccessKit。README 的 FAQ 说 AccessKit 目前实现了 Windows 与 macOS 的原生无障碍 API，`eframe` 默认开启；docs/accessibility.md 的措辞更宽一些：在有适配器的原生平台上默认开启，直接基于 `egui` 的集成可以调用 `Context::enable_accesskit()` 主动打开。`Cargo.lock` 显示 `accesskit_winit` 0.34.2 同时依赖 `accesskit_windows`、`accesskit_macos`、`accesskit_unix`（即 Linux 的 AT-SPI）与 `accesskit_ios` 四个适配器，所以 README 的说法可能偏保守，Linux 上的实际效果我未能核实。

内置控件在显示时会登记自己的角色与名称，覆盖按钮、复选框、单选按钮、滑块、下拉框、文本框、链接、窗口、图片和进度条。有独立可见标签的输入控件要用 `.labelled_by(label.id)` 关联；自己画的控件要显式提供信息：

```rust
// 节选自 docs/accessibility.md
let (_rect, response) = ui.allocate_exact_size(size, Sense::click());
// Paint using ui.painter().
response.widget_info(|| {
    WidgetInfo::labeled(Role::Button, ui.is_enabled(), "Open color picker")
});
```

Web 上没有 AccessKit 后端，`eframe` 提供的是实验性的内置屏幕阅读器：开启默认启用的 `web_screen_reader` 特性后，还要设 `ctx.options_mut(|o| o.screen_reader = true)`。它的实现只有二十来行（`crates/eframe/src/web/screen_reader.rs`），调用浏览器的 `speechSynthesis` 把文字读出来。0.37.0 在无障碍上做了一批改进：`WidgetType` 被 `accesskit::Role`（以 `egui::Role` 再导出）取代，新增 `Response::accessible_name`、`Ui::label_inputs_by`、`Ui::name_inputs`、`Area::role`，不可见的控件不再出现在无障碍树里，弹出层、菜单、模态与面板的树结构也得到改善。

## 组件与平台能力清单

### 内置控件

`egui` 自带的控件数量不多。`crates/egui/src/widgets/mod.rs` 导出的 Widget 类型共 15 个：

| 类别 | 控件 |
|---|---|
| 按钮与链接 | `Button`、`Hyperlink`、`Link`、`reset_button` 辅助函数 |
| 选择与数值 | `Checkbox`、`RadioButton`、`Slider`、`RangeSlider`（0.37.0）、`DragValue` |
| 文本 | `Label`、`TextEdit`、`CompletionPopup`（0.37.0，给 `TextEdit` 加自动补全） |
| 展示 | `Image`、`ProgressBar`、`Spinner`、`Separator` |
| 另有模块 | `color_picker`（取色器）、`text_edit` |

GPUI Kit 官网对比页按 docs.rs 0.36.2 口径统计为 16 个 struct，数量级与此一致。

容器（`crates/egui/src/containers/`）承担了大部分"界面结构"：`Window`（可移动、缩放、最小化、关闭）、`Area`、`CentralPanel`、`Panel`、`Frame`、`ScrollArea`、`Resize`、`CollapsingHeader`、`ComboBox`、`Modal`（0.30.0）、`Popup`、`Tooltip`、`Scene`、`Aligned`、`Sides`，加上 `menu` 模块的 `MenuBar` 与 `Grid`。

`egui_extras` 补上了一批需要较重依赖的东西：`TableBuilder`（只渲染可见行、列宽可拖动）、`Strip` 布局、`DatePickerButton`、语法高亮、`SvgGlyph`，以及图片加载器。

### 平台 API 能力

egui 核心对平台的全部认知就是 `RawInput` 与 `ViewportCommand`。main 分支上 `ViewportCommand` 共 37 个变体，可以分成几组：

| 能力 | 对应的命令或特性 |
|---|---|
| 窗口生命周期与外观 | `Close`、`CancelClose`、`Title`、`Icon`、`Decorations`、`Transparent`、`Visible`、`WindowLevel`（置顶等）、`SetTheme` |
| 位置与尺寸 | `InnerSize`、`MinInnerSize`、`MaxInnerSize`、`OuterPosition`、`ResizeIncrements`、`StartDrag`、`BeginResize`、`Resizable`、`EnableButtons` |
| 最大化与全屏 | `Minimized`、`Maximized`、`Fullscreen`、`SetMonitor` |
| 输入法与鼠标 | `IMEAllowed`、`IMEPurpose`、`IMERect`、`CursorPosition`、`CursorGrab`、`CursorVisible`、`MousePassthrough` |
| 粘贴板与系统交互 | `RequestCut`、`RequestCopy`、`RequestPaste`、`RequestUserAttention`（让任务栏图标闪动提醒） |
| 其他 | `Focus`、`ContentProtected`、`Screenshot`、`RequestPaintWhileHidden` |

这张表同时说明 egui **没有**什么：系统托盘、原生菜单与右键菜单、全局快捷键、系统通知、网络/传感器/定位/支付等移动端 API 都没有，要么自己做要么靠第三方：文件对话框用 `rfd`（README FAQ 与 `examples/file_dialog`）；应用内通知用 `egui-notify` 或 `egui-toast`；Web 另有限制，`eframe` README 列了六条，含页面文字无法被浏览器搜索、不跟随浏览器颜色字体设置等（canvas 占大页面的问题 0.28.0 已大幅改善）。

`egui-winit` 负责粘贴板（arboard，Linux 配 smithay-clipboard，0.37.0 起支持 X11/Wayland 的 PRIMARY 选区）、浏览器打开链接、拖放文件、macOS 滚动惯性、安全区域（iOS 刘海与系统栏）；`eframe` 另提供窗口图标（默认黑底白字 e）、状态持久化、macOS 自定义标题栏（0.37.0 新增 `Frame::set_traffic_lights_position`）。

### 图片查看、视频播放与音频

| 能力 | 是否自带 | 实现方式 |
|---|---|---|
| 图片显示 | 自带 | `ui.image(…)` 与 `Image` 控件；解码与加载靠 `egui_extras` 的加载器 |
| 看图控件（缩放平移） | 不自带 | 没有现成的看图控件；可用 `Scene` 容器与 `Image` 自行组合 |
| 视频播放 | 不自带 | 官方无；wiki 登记了第三方 `lumina-video` |
| 音频播放 | 不自带 | 官方无；`eframe` README 把 `cpal` 列为配套 crate |
| WebView | 不自带 | 已发布版本无；main 分支有未发布的 `EmbeddedView` 与 `egui_webview` |

**图片显示。** `Image` 支持最大宽高、保持宽高比、三种适配方式（`ImageFit::Original`/`Fraction`/`Exact`）、UV 裁剪、旋转、着色、圆角、加载动画与替代文本。加载器装在 `egui_extras`，按需开启：`image`（配合 `image` crate 的格式特性）、`gif`、`webp`（动图）、`svg`（resvg）、`http`（ehttp）、`file`（`file://` URI）。`examples/images/src/main.rs` 是最小用法：

```rust
egui_extras::install_image_loaders(&cc.egui_ctx);
// ……
ui.image(egui::include_image!("cat.webp"))
    .on_hover_text_at_pointer("WebP");
ui.add(egui::Image::new(url).corner_radius(10))
    .on_hover_text_at_pointer(url);
```

**看图控件。** egui_demo_app 的 `ImageViewer` 只演示 UV、旋转、适配等选项，不是可缩放的看图器。我的判断是把 `Image` 放进 0.31.0 的 `Scene` 容器可拼出缩放平移，但仓库没有这样的示例，清晰度与大图内存需自行验证。

**视频播放。** 工作区内没有任何音视频模块或相关依赖。可行的集成路径是把解码后的每一帧写成 egui 纹理（`Context::load_texture` 或 `TextureHandle::set`，再用 `ui.image` 显示），或者走 `Shape::Callback`——这是我的推断，官方没有视频示例。wiki 登记的 `lumina-video` 自述是零拷贝、硬件加速的视频播放器，支持 Android、Linux、macOS 与 Web；它的成熟度我未能核实。

**音频播放。** 同样不自带。Rust 生态里常用的音频库 rodio 在 crates.io 上最新版是 0.23.0（2026-10-11），累计下载 14,716,942，可以与 egui 并列使用，但两者之间没有任何官方胶水。

**WebView。** GPUI Kit 对比页评价 egui 没有可比的、持续维护的原生 WebView（竞争方表述）；wiki 集成列表里的 `tauri-egui` 是把 egui 嵌进 Tauri，方向相反。真正的进展在 main 分支：2026-11-10 合并的 `egui::EmbeddedView` 为"由操作系统绘制和处理的界面"提供正式钩子（模块注释举的例子就是网页视图与视频），参考实现 rerun-io/egui_crates 的 `egui_webview` 提供 `WebView::new(id).url(…).show(ui)` 式的调用，自述开发中、未发布到 crates.io。

## 开发体验与工具链

前置要求只有一条主线：装 Rust（仓库 `rust-toolchain` 固定 1.95.0）。`eframe` 要求 edition 2024 或 `resolver = "2"`，Linux 先装 `libxcb-render0-dev`、`libxcb-shape0-dev`、`libxcb-xfixes0-dev`、`libxkbcommon-dev`、`libssl-dev`（均为 `crates/eframe/README.md` 原文）。官方起步路径是模板仓库 `emilk/eframe_template`（README 指向并附视频教程）；`examples/` 下另有 25 个示例，各为独立 crate。`examples/hello_world/src/main.rs` 展示应用骨架：

```rust
// 节选自 examples/hello_world/src/main.rs
fn main() -> eframe::Result {
    env_logger::init();
    let options = eframe::NativeOptions {
        viewport: egui::ViewportBuilder::default().with_inner_size([320.0, 240.0]),
        ..Default::default()
    };
    eframe::run_native(
        "My egui App",
        options,
        Box::new(|cc| {
            Ok(Box::<MyApp>::default())
        }),
    )
}
```

常用命令集中列一下：

| 命令 | 用途 |
|---|---|
| `cargo run -p hello_world` | 跑单个示例 |
| `cargo run -p egui_demo_app` | 跑完整 demo（`RELEASES.md` 发布测试清单第一条） |
| `scripts/build_demo_web.sh` + `scripts/start_server.sh` | 构建 egui.rs 的 Web demo 并在 localhost:8765 预览（`web_demo/README.md`） |
| `cargo clippy -p egui_demo_app --target wasm32-unknown-unknown` | wasm 目标检查（CI 的 check_wasm job，`.github/workflows/rust.yml`） |
| `cargo apk run -p hello_android --lib` | 构建并运行 Android 示例（见第 12 章） |

没有官方热重载，开发循环就是改代码、重编译运行；界面逻辑是普通函数，断点调试全部可用。egui 另有专用手段：`Style` debug 组的 `debug_on_hover` 与 `debug_on_hover_with_all_modifiers`（`crates/egui/src/context.rs`）——工作区 `Cargo.toml` 注释解释后者，按住全部修饰键悬停控件即反查其调用栈；`EFRAME_SCREENSHOT_TO` 环境变量让应用截图到指定路径后退出（eframe Cargo.toml 的 `__screenshot` 注释）；`EGUI_INSPECTION=1` 启动时在 5719 端口开检查服务，外部工具可读 AccessKit 树、注入输入、抓截图（0.35.0 发布说明）；剖析用 `examples/puffin_profiler`。

官方把 `crates/egui_demo_lib/src/demo/toggle_switch.rs` 当自定义控件教程，自述 "meant to be read as a tutorial"，把 iOS 风格开关拆成四步：

```rust
// 节选自 crates/egui_demo_lib/src/demo/toggle_switch.rs（有删节）
let desired_size = ui.spacing().interact_size.y * egui::vec2(2.0, 1.0);   // 1. 定尺寸
let (rect, mut response) =
    ui.allocate_exact_size(desired_size, egui::Sense::click());           // 2. 占空间
if response.clicked() { *on = !*on; response.mark_changed(); }            // 3. 处理交互
let how_on = ui.ctx().animate_bool_responsive(response.id, *on);          // 4. 取动画插值再绘制
```

包一层 `pub fn toggle(on: &mut bool) -> impl egui::Widget` 即可 `ui.add(toggle(&mut my_bool))`；例子顺带演示了 `response.widget_info(...)` 登记无障碍信息（`Role::CheckBox`）与用 `Response::id` 取 0–1 动画插值。

嵌自绘 3D 走 `Shape::Callback`：`examples/custom_3d_glow` 在 glow 后端把旋转三角形画进 egui 矩形（状态包进 `Arc<Mutex<…>>` 交给 `PaintCallback`，`renderer` 设为 `Renderer::Glow`）；wgpu 侧对应 `egui_wgpu::CallbackTrait`（`crates/egui-wgpu/src/renderer.rs`）。egui-wgpu 的 `CaptureState`（`capture.rs`）把一帧渲到中间纹理再拷回 CPU，窗口被遮挡或最小化也能截图——截图与快照的基础设施。

## 测试体系

官方测试方案是 `egui_kittest`，基于 rerun-io 的 kittest（由 AccessKit 无障碍树驱动的 UI 测试库）。测试不开真窗口：`Harness::new_ui` 接收普通界面闭包，跑若干帧后在无障碍树上查询断言（`crates/egui_kittest/README.md`）：

```rust
// 节选自 crates/egui_kittest/README.md
let mut harness = Harness::new_ui(|ui: &mut egui::Ui| {
    ui.checkbox(&mut checked, "Check me!");
});
let checkbox = harness.get_by_label("Check me!");
assert_eq!(checkbox.accesskit_node().toggled(), Some(Toggled::False));
checkbox.click();
harness.run();
```

能力分四层。**无窗口交互测试**：`get_by_label` 配合 `Queryable`/`NodeT` 查询无障碍树节点，`click()` 等合成输入，`harness.run()` 把界面推到稳定，`fit_contents()` 缩窗到内容最小尺寸。**无障碍检查**：每次 run 与每次快照前自动检查每个输入控件都有可访问名称，缺了 panic——没有名字的控件屏幕阅读器与查询都找不到；`with_accessibility_check(false)` 可关。**图像快照**：开 `wgpu` + `snapshot` 特性后 `harness.snapshot("name")` 存进 `tests/snapshots/`，workspace 根的 `kittest.toml` 配置容差（默认 `threshold = 0.6` 加权平方 YIQ 色距、`max_failed_pixels = 0`，可按平台覆盖）；更新用 `UPDATE_SNAPSHOTS=true`（只更新失败的测试）或 `=force`。README 建议能写普通 Rust 测试或 insta 快照就别用图像快照——慢、脆、占仓库，egui 自己的快照图用 git LFS 管理。**录像**：`recording` 特性下 `KITTEST_RECORD=1 cargo test` 录成编号 MP4（需要 ffmpeg）；`RecordingPlugin` 是个 `egui::Plugin`，可挂任意 `Context` 录任意 egui 应用。

配套的 kitdiff（0.33.0 发布说明）支持本地与 GitHub PR/产物链接的快照对比；发布说明提到 rerun 一个升级 egui 的 PR 改动了约 500 张快照，使用强度可见。egui 自身的无头测试在仓库根 `tests/` 目录（`egui_tests`、`test_background_logic` 等）。采用度侧面数据：crates.io 上 egui_kittest 仅 0.37.0 一个版本就下载了 275,220 次（`registries/egui_kittest.json`）。

## 打包、分发与更新

**产物形态。** 原生是普通可执行文件；Web 编译到 `wasm32-unknown-unknown`，产物是静态页面——egui.rs 的部署内容就是 `web_demo/` 下几个 HTML 文件，合并进 main 自动部署；Android 用 `cargo-apk`，`examples/hello_android/README.md` 给出完整步骤：装两个 Android 目标（armv7 与 aarch64）、SDK 组件与一个打了补丁的 cargo-apk fork（README 说明上游有 bug）。iOS 没有发布路径：CI ios job 只跑 `cargo check --features wgpu --target aarch64-apple-ios --no-default-features`（`.github/workflows/rust.yml`，注释说明禁用默认特性是因 glutin 编不过 iOS）。

**体积。** egui 仓库的 release profile 值得借鉴（根 `Cargo.toml` 注释口径）：`opt-level = 2`（作者注释认为 opt-level 3 "unnecessarily large wasm for no performance gain"，`'s'` 再小 10–20%）、`panic = "abort"`（更小体积，Wasm 默认）；dev 下依赖优化到 `opt-level = 2` 加快调试。渲染器对体积影响最大：demo 网页 glow 5.9 MiB 对 wgpu 8.3 MiB（issue #5889，emilk 自测，见第 5 章）。

**签名、公证、商店上架、自动更新**：官方材料里没有任何内置设施；eframe 只负责状态持久化（`persistence` 特性，ron 格式，每 30 秒及退出时写，原生进应用数据目录、Web 进 Local Storage，第 6 章已述）。这些环节按目标平台自行解决——材料未见相关能力，这是我的判断。

## 性能

egui 没有发布过权威基准。README 自述多数情况下每帧占用 1 到 2 毫秒（作者自述、未附测试环境，egui 作者本人是利益相关方，第 6 章已引），并承认优化空间很大。仓库内唯一基准 `crates/epaint/benches/benchmark.rs`（criterion 0.8.2、mimalloc）测虚线、路径等曲面细分，未公布毫秒数；材料范围内也没有可信的第三方基准。

架构上的成本模型（我的分析）：每帧成本近似 O(可见控件数)——全部控件重新量尺寸、重新排版文字、重新生成三角形。摊薄机制有文字整形与字体图集缓存、`CacheStorage` 帧间缓存（第 6 章）、rayon 并行曲面细分、`coarse_tessellation_culling` 与 `prerasterized_discs`（第 5 章）。空闲不出帧：无输入、无动画、无 `request_repaint` 就没有 CPU 消耗。

与 retained 的取舍（我的判断）：静态复杂界面下，保留控件树的框架可只更新变化部分，egui 每帧全量重建是净亏损；控件树频繁变化的高交互界面（调试面板、数据查看器）下，immediate mode 免去 diff 与同步，README 的窗口缩放例子（60 FPS 平滑重排）是典型受益者。第三方 `egui_software_backend` 存在（第 5 章），其性能数据未能核实。

## 生态与社区

官方周边已分出几个仓库：2D 绘图 `egui_plot`（工作区内只剩一行 README，实际在 `emilk/egui_plot`）、`egui_table` 与 `egui_tiles`（rerun-io 出品，`RELEASES.md` 发布清单要求每次发版同步更新）、测试库 kittest 与查看器 kitdiff、模板 eframe_template、开发中的 egui_webview。Rerun Viewer 是 README 点名的专业级应用，也是最重要的带头消费者。

wiki 登记的第三方规模：`3rd-party-egui-crates.md` 共 50 条、分七类——Widgets 18、Containers 6（dock、taffy/flex、虚拟列表）、预制窗口 5（文件对话框、日志面板、模态）、其他可见元素 6（通知、节点图、3D gizmo）、功能性 7、主题 7、聚合清单 1（hello_egui）；第 9 章提过的 lumina-video 与 egui-jxl 也在其中。`3rd-party-integrations.md` 共 26 条：游戏引擎与图形框架 9（bevy_egui、macroquad、miniquad、ggez、raylib、SDL2 两个、tetra2、notan），底层图形 API 11（ash、vulkano 两个、glutin、glium、GLFW、skia、speedy2d、screen-13、smithay），音频插件界面 2（RustAudio 生态的 baseview 与 nice-plug），嵌其他 GUI 工具包 4（fltk、GTK4、nannou、tauri）。第 1 章"游戏引擎里最常见的 Rust 界面方案之一"的说法由这张清单支撑。

对 AI 编码智能体是 2026 年的新方向：0.35.0 检查协议（`egui_inspection`）配上官方 MCP server `egui_mcp`（rerun-io/kittest_inspector），发布说明原文 "allows your agent to see and use egui apps"。文档面：docs.rs、egui.rs 在线 demo、GitHub wiki；未见官方中文文档与 llms.txt。社区渠道：egui Discord、Bluesky、r/rust（`RELEASES.md` 公告清单）；赞助方 Rerun。

## 版本演进与 API 稳定性

近一年六个 minor 版本（日期取自 releases.json，迁移点摘自 CHANGELOG 对应小节）：

| 版本 | 日期 | 主题 | 该版主要 breaking / 迁移点 |
|---|---|---|---|
| 0.33.0 | 2025-10-09 | `egui::Plugin` trait、字距改进、kitdiff | （无单独 breaking 小节） |
| 0.34.0 | 2026-03-26 | 字体后端换 skrifa+vello_cpu、以 `Ui` 为入口、`Panel` 统一、eframe 默认渲染器改 wgpu | `Context::run`→`run_ui`；`App::update` 拆成 `ui`/`logic`；`SidePanel`/`TopBottomPanel` 弃用为 `Panel` |
| 0.34.1–0.34.3 | 2026-03-27 / 05-04 / 05-27 | 修补：随机挂起、`ScrollArea`、wgpu Surface 生命周期 | — |
| 0.35.0 | 2026-06-25 | 检查协议与 egui_mcp、Classes、IME 组词改进 | 删除全部已弃用 API；移除主 crate 的 64 位原子；移除 `impl Into<f32>` 参数 |
| 0.36.0 | 2026-08-05 | 移动端键盘、拖动重开面板、`BoxedWidget`、窗口装饰随主题 | `Modifiers` 从 `RawInput` 改为 `Event`；移除 `clip_rect_margin` |
| 0.37.0 | 2026-10-15 | 彩色 emoji 与系统字体回退、`CompletionPopup`、实验性主题插件、Id 体系重构 | `default_fonts` 不再是默认特性；`Id::new` 等弃用、新增 `Id::unique`/`IdSalt*`；`Panel` 构造器改收 `impl AsIdSalt` |

发布政策在 `RELEASES.md`：无固定节奏但"通常约两个月一个大版本"，大版本后一两周内跟一两个 patch；`crates/` 全部 crate 锁步同版本号；MSRV 至少落后最新 Rust 两个 minor；只有 patch 分支跑 `cargo semver-checks`——minor 之间允许 breaking，与 `crates/egui/src/lib.rs` "每个新版本都有 breaking changes" 一致。近一年四个 minor 间隔为 168、91、41、71 天，最长是 0.33.0 到 0.34.0。已知缺口：双向文本仍是 `crates/epaint/src/text/unicode.rs` 里的作者待办注释；CSS 式样式引擎（issue #3284，2023 年开）未完成；`EmbeddedView` 未进正式版本；官方布局引擎升级（Atom 之后"还有更多"）未落地。

## 与相关框架的对比

同组 9 个框架分三个阵营：GPU 自绘的通用 Rust GUI 库（egui、iced、GPUI 系）、平台原生控件阵营（mygo、Asuka、NSH、NSGo），以及组件包（gpuikit）。egui 与 iced 是唯二的成熟通用库，细比如下：

- **范式**：egui 是 immediate mode，界面是每帧执行的普通函数，状态全在应用侧；iced 是 Elm 架构，README 写明 "inspired by Elm"，期望把界面拆成 update 与 view、用 Message 传递变化（`clone-iced/README.md`）。前者学习曲线更平、写临时界面最快；后者状态可追踪、更适合大团队。GPUI Kit 对比页同样把 egui 归为 immediate mode、iced 归为状态/消息架构（`clone-gpui-kit/website/docs/comparison.md`）。
- **节奏与体量**：创建只差半年（2019-01-13 与 2019-07-15），star 几乎持平（32,474 对 32,121，各自 meta.json），活跃度差一个量级：GitHub Releases 46 对 18；最新版 0.37.0（2026-10-15）对 0.14.0（2025-12-07）——iced 的 0.13.1 到 0.14.0 隔了约 14 个半月，egui 常规两个月；crates.io 累计下载 33,189,114 对 3,494,179，近 90 天 10,855,456 对 889,964（各自 registries JSON）。赞助：Rerun 对 Kraken 的 Cryptowatch 团队（iced README）。
- **组件与媒体**：按 GPUI Kit 对比页引用的 docs.rs 口径，iced 0.14 widget 模块 35 个 struct，egui 0.36.2 widgets 模块 16 个——iced 内置更多（Markdown、富文本、pane_grid、QR 码）；egui 靠 wiki 50 条第三方清单补生态。媒体上 iced 赢一项：自带 `image::Viewer`（缩放 0.25–10 倍、步长 0.10、可平移，`widget/src/image/viewer.rs`），egui 没有现成看图控件（第 9 章）。
- **质量设施与渲染**：无障碍上 egui 默认 AccessKit、kittest 自动检查可访问名称，iced 的无障碍集成仍是官方未完成事项（iced issue #552，GPUI Kit 对比页口径）；测试上 egui_kittest 有图像快照，iced 是 iced_test harness（同上出处）。渲染上 iced 自述 renderer-agnostic、内置 wgpu 与 tiny-skia，主分支默认特性已是 `wgpu` + `vello-cpu`（README 可能滞后，以仓库为准）；egui 是 wgpu/glow 二选一，Web 支持更成熟（eframe 官方支持 Wasm；iced 移动端仍在讨论，同上对比页口径）。

九框架横表（数据出处：各框架 `meta.json`/`releases.json`/registries JSON 及本系列各篇；媒体能力出处见各篇第 9 章；GPUI 行取自 `zed-industries/gpui` 的 API 元数据）：

| 框架 | 语言 | 许可证 | star | 创建 | 最新版（日期） | 图片/视频/音频 | WebView | 一句话定位 |
|---|---|---|---|---|---|---|---|---|
| egui | Rust | MIT OR Apache-2.0 | 32,474 | 2019-01-13 | 0.37.0（2026-10-15） | 自带/无/无 | 无（开发中） | immediate mode 自绘 GUI 库 |
| iced | Rust | MIT | 32,121 | 2019-07-15 | 0.14.0（2025-12-07） | 自带（含缩放查看器）/无/无 | 无 | Elm 架构自绘 GUI 库 |
| mygo | Go | MIT | 6,814 | 2026-09-26 | v0.10.0（2026-11-17） | 自带/自带/自带 | 自带 | Go 跨平台 GUI，媒体能力齐全 |
| Asuka | 自研语言（编译到 C） | MIT | 320 | 2026-10-29 | v0.2.12（2026-11-20） | 自带/自带/自带 | 自带 | 一套自研语言与 C 核心，驱动平台原生控件 |
| GPUI | Rust | Apache-2.0 | 1,692 | 2022-06-20 | 无 GitHub release | 自带/无/无 | 无 | Zed 的 GPU 自绘 UI 框架 |
| gpuikit | Rust | Apache-2.0 | 206 | 2023-10-04 | v0.9.0（2026-09-04） | 仅图标类/无/无 | 无 | 个人维护的 GPUI 组件包 |
| GPUI Kit | Rust | Apache-2.0 | 21,322 | 2024-06-13 | v0.11.0（2026-11-23） | 转发 GPUI/无/仅语音输入 | 实验性（Wry） | Longbridge 的 GPUI 桌面应用框架 |
| NSH | Rust 核心 + TSX 界面 | 非标准标注 | 3,400 | 2026-10-14 | v0.7.0（2026-11-25） | 自带/自带/自带 | 自带 | Longbridge 的 Rust+TSX 跨端框架 |
| NSGo | Go | 非标准标注 | 751 | 2026-10-21 | v0.3.0（2026-11-23） | 自带/自带/自带 | 自带 | NSH 0.5.0 设计的 Go 移植 |

三点分析（我的判断）。第一，成熟度断层：egui 与 iced 七年、3 万+ star；GPUI Kit 一年半到 21,322 star 但整个阵营站在 GPUI 之上；mygo、Asuka、NSH、NSGo 全部创建于 2026 年，迭代极快（NSH 从 v0.6.1 到 v0.7.0 只用五天）。第二，媒体三件与"是否用平台原生控件"强相关：四个 2026 年新框架全是原生控件阵营，视频、音频、WebView 齐全；纯自绘阵营无一自带视频音频，iced 额外解决了看图缩放。第三，选型含义：要开箱能播视频、嵌网页选原生控件阵营；要跑 Web、嵌游戏引擎或挂进已有 wgpu 程序，egui 的分层与 26 条集成清单独一份；要内置组件多选 iced 或 GPUI Kit。Wails、Tauri、Flutter 属于 WebView 或自绘引擎的另一种路线，本系列未采集其数据，不参与上表对比（其余框架的深度篇见同目录系列文档）。

## 风险、局限与适用建议

风险与局限逐条列出，每条注明出处：

1. **每个 minor 版本都有 breaking changes**。`crates/egui/src/lib.rs` 开头原话；近一年实例见第 15 章表格。锁旧版错过修复，跟版持续迁移。
2. **项目自述仍在 heavy development**。README 写 "egui is still work in progress"；Non-goals 明写不做原生外观。
3. **维护高度集中**。emilk 占前 100 名贡献者提交量的 77.7%（第 2 章）；Rerun 赞助是稳定因素，也意味着演进方向与其产品需求绑定。
4. **移动端与 Web 文本编辑弱**。eframe README 自述软键盘"并不总能成功"、文字编辑"不如普通网页应用"；浏览器无法搜索页面文字。
5. **媒体能力缺位**。视频、音频、WebView 均不自带（第 9 章），补齐靠第三方并自行验证。
6. **非 eframe 集成的中文显示要自带字体**（第 8 章）：默认字体只有拉丁与西里尔，`bevy_egui` 等集成不含系统字体回退。
7. **文档滞后**。`ARCHITECTURE.md` 只列 10 个 crate；README FAQ 仍说 `Shape::Callback` 拿 glow 上下文；`EmbeddedView`、主题插件未进正式版本，不可依赖。
8. **性能依赖用法**。巨型 `ScrollArea` 不做行级虚拟化会明显退化（README 自述）；多 viewport 最坏付出 N 倍重绘（第 6 章）。

适合：Rust 工具类桌面程序、调试与检查面板、数据可视化与查看器（Rerun Viewer 是现成范例）、游戏内 UI、需要同时发 Web 版的原生小工具、给已有 wgpu/OpenGL 程序加界面；中文用户选 `eframe` 0.37.0（系统字体回退默认开启）。不适合：要求原生外观或托盘、原生菜单、系统通知等系统能力的产品；以媒体播放为主的程序；不能接受每两个月迁移一次 API 的团队；无障碍是硬性合规且须覆盖全部平台的项目（Linux 实际效果未核实）。替代品取舍见第 16 章横表：要媒体三件选原生控件阵营（mygo、NSH、NSGo），要稳定 API 与内置组件选 iced，桌面密集数据界面再看 GPUI Kit。

## 参考资料与核实说明

数据采集时间：2026-11-25。事实核对基于以下本地材料（相对路径以数据根 `C:\Users\zhc\AppData\Local\Temp\gui-research-data\` 为基准）：

| 材料 | 本文用途 |
|---|---|
| `clone-egui/`：README.md、ARCHITECTURE.md、CHANGELOG.md、RELEASES.md、Cargo.toml、rust-toolchain、CONTRIBUTING.md、docs/accessibility.md、crates/（17 个目录）、examples/（25 个）、web_demo/、scripts/、tests/、.github/workflows/rust.yml | 架构、API、示例代码、发布政策、CI、性能口径 |
| `clone-egui-wiki/3rd-party-egui-crates.md`、`3rd-party-integrations.md` | 生态清单（50 条、26 条） |
| `egui/meta.json`、`releases.json`（46 条正文）、`contributors.json`、`languages.json` | 仓库身份、版本正文、贡献者、语言构成 |
| `registries/` 的 egui、eframe、egui_extras、egui_kittest、accesskit、iced 各 JSON | crates.io 版本与下载数 |
| `clone-iced/README.md`、`clone-gpui-kit/website/docs/comparison.md`、`clone-nsh/website/docs/comparison.md` | 第 16 章（竞争方口径已注明） |
| mygo、asuka、gpui、gpuikit、gpui-kit、nsh、nsgo-dev、iced 各目录的 `meta.json` 与 `releases.json` | 第 16 章横表 |
| `C:\Users\zhc\AppData\Local\Temp\gui-research-scripts\MEDIA_FACTS.md` | 第 9 章媒体小节骨架与第 16 章媒体列 |
| 同目录系列文档 `01-mygo.md` 至 `09-iced.md` | 交叉引用 |

核对过的外部 URL：`https://github.com/emilk/egui`、`https://www.egui.rs/`、`https://docs.rs/egui`、`https://docs.rs/eframe`、`https://github.com/emilk/eframe_template`、`https://github.com/rerun-io/kitdiff`、`https://crates.io/crates/egui`。

**未能核实 / 存疑事项**：

- AccessKit 在 Linux（AT-SPI）上的实际效果：依赖链有 `accesskit_unix`，未实测。
- 第三方 `lumina-video`、`egui_software_backend` 的成熟度与性能：未运行，未见公开基准。
- `eframe` Web 端实验性屏幕阅读器（speechSynthesis）的实际效果；egui.rs 在线 demo 表现未实测。
- "0.34.1 起 Web 上 WebGPU 失败回退 WebGL"沿初稿核实记录；egui CHANGELOG 0.34.1 写 "Nothing new"，该行为应在 eframe 或 egui-wgpu 的修复中，本轮未逐行复核。
- "0.34 换默认后端"本轮复核两处：eframe Cargo.toml 的 default 特性确含 `wgpu`、不含 `glow`；releases.json 的 0.34.0 正文亮点确为 skrifa、ScrollArea 渐隐、以 `Ui` 为入口三件事，未提渲染器换默认。eframe CHANGELOG 的 PR #7615 条目与 issue #5889 的 5.9/8.3 MiB 数字沿初稿核对记录。
