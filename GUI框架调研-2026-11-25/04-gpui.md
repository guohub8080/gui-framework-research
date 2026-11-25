# GPUI（Zed）深度调研

> 调研对象：GPUI——Zed 编辑器的 GPU 加速 UI 框架，源码位于 `zed-industries/zed` 主仓库的 `crates/gpui` 等目录。数据采集截止 2026-11-25，全部事实来自本地克隆材料、GitHub API（gh api）与 crates.io JSON，个别社区动态来自当天的 WebSearch，出处逐条标注于文中与第 18 章。

## 一页看懂

GPUI 是 Zed Industries 为其代码编辑器 Zed 开发的 Rust UI 框架。`crates/gpui/README.md` 开篇逐字写道："GPUI is a hybrid immediate and retained mode, GPU accelerated, UI framework for Rust, designed to support a wide variety of applications."（GPUI 是一个混合 immediate 与 retained 模式、GPU 加速的 Rust UI 框架，旨在支撑各种各样的应用。）它不是一个通用控件库，而是"Zed 编辑器抽出来的底层框架"：核心只提供十几个 element（`div`、`text`、`img`、`svg`、`list`、`uniform_list` 等），控件要靠生态组件库补齐。

它最独特的三件事：

1. **hybrid 渲染模型**。每一帧从根 view 的 `render()` 重新构建整棵 element tree（immediate 式的"重建"），但应用状态活在框架拥有的 `Entity` 里（retained 式的"持有"），element 生命周期固定为 `request_layout` → `prepaint` → `paint` 三段，直接产出 GPU 图元。这既不同于 egui 的纯 immediate，也不同于 iced 的 Elm 树 diff。
2. **为键盘优先的应用而生**。`crates/gpui/docs/key_dispatch.md` 第一句："GPUI is designed for keyboard-first interactivity."（GPUI 为键盘优先的交互而设计。）Action 宏 + key context + JSON keymap 构成完整的快捷键系统，这是同类框架里少有的一等公民设计。
3. **四个平台全 GPU 自绘**。macOS/iOS 用 Metal，Windows 用 Direct3D11 + DirectComposition，Linux/FreeBSD 用 wgpu（Vulkan/GLES），Web 用 wgpu 编译到 WebGL2/WebGPU——不走系统控件，也不嵌 WebView。

成熟度：框架本身在生产级编辑器 Zed 中日夜打磨，但**对外的 API 与分发尚不成熟**——官方自述"still pre-1.0. There will often be breaking changes between versions"；crates.io 官方 crate 停在 0.2.2（2025-10-22），独立仓库 `zed-industries/gpui` 截至 2026-11-23 只有一句"See you in a few weeks."。适合键盘优先的 Rust 桌面工具、编辑器与数据密集型界面；不适合需要视频/音频/WebView、需要稳定 API 或跨 iOS/Android 的项目。

| 关键数据 | 值（2026-11-25） |
| --- | --- |
| 语言 | Rust（workspace edition 2024） |
| 许可证 | Apache-2.0（`crates/gpui` 单个 crate） |
| 所在仓库 | zed-industries/zed（创建 2021-02-20） |
| 独立仓库 | zed-industries/gpui（创建 2022-06-20，2026-11-23 重启，仅 README） |
| 最新官方版本 | gpui 0.2.2（crates.io，2025-10-22） |
| star | zed 仓库 95,680；gpui 独立仓库 1,692 |
| 平台 | macOS、iOS、Linux、FreeBSD、Windows、Web（wasm32） |
| 渲染方式 | 全平台 GPU 自绘：Metal / Direct3D11 / wgpu(Vulkan、GLES、WebGL2/WebGPU) |

## 项目档案

| 身份项 | 内容 |
| --- | --- |
| 托管仓库 | github.com/zed-industries/zed（monorepo），框架代码在 `crates/gpui*` |
| 独立仓库 | github.com/zed-industries/gpui，homepage `https://gpui.rs/`，star 1,692、fork 17、watch 15、open issue 3、仓库体积 0 KB、未声明 license（本地 meta.json） |
| 组织 | Zed Industries（GitHub org zed-industries），README 自述团队为 Atom 与 Tree-sitter 的创作者 |
| 官网 | https://gpui.rs ；Zed 官网 https://zed.dev |
| 许可证 | `crates/gpui` 及 13 个 gpui_* crate 均为 Apache-2.0；注意 Zed 主程序（如 `crates/audio`）是 GPL-3.0，与 GPUI 无关 |
| 语言构成 | 独立仓库无代码；主仓库 Rust 为绝对主体（框架部分全部是 Rust，另有 `shaders.metal`/`shaders.hlsl`/`shaders.wgsl` 着色器） |
| star / fork / open issue+PR | zed 仓库：95,680 / 11,836 / 3,091（本地 meta.json，2026-11-25） |
| 贡献者 | zed 全仓库约 2,439 人（GitHub contributors API 分页统计，含匿名）；`crates/gpui` 最近 100 次提交（2026-09-28 至 2026-11-25）中 Anthony-Eid 35 次、Veykril 10 次、ptweezy 9 次——多人大项目，非单人项目 |
| 发布版本 | 官方 crate 共 7 个版本（4 个已 yanked），最新 0.2.2（2025-10-22）；crates.io 累计下载 561,726，近 90 天 327,086 |

时间线（全部可核实）：

- 2021-02-20：zed 仓库创建。
- 2022-06-20：zed-industries/gpui 仓库创建（创建后长期空置）；2022-06-23：gpui 0.1.0 首次发布到 crates.io（后被 yanked），此后沉寂三年。
- 2025-10-05 至 2025-10-22：官方重新发布 0.1.0-test、0.2.0-test.4（yanked）、0.2.0、0.2.1、0.2.2——这是至今最新的官方版本。
- 2026-04-03：社区发行版 gpui-unofficial 首次发布（iamnbutler / gpui-archipelago）。
- 2026-09-03：longbridge 的 gpui-pre 快照系列首次发布，与 Zed main 同步滚动更新。
- 2026-10-29：用户 bashirk 提 issue zed#66275《gpui: publish a new crates.io release (0.2.2 predates PinchEvent)》，指出 0.2.2 缺少 PinchEvent、ScrollEvent 与平台 crate 拆分等约一年的改动（已关闭）。
- 2026-11-20：gpui-unofficial 1.29.3 发布。
- 2026-11-23：zed-industries/gpui 收到唯一一次提交"Add README"，全文一句："See you in a few weeks."；gpui.rs 官网同期上线（WebFetch 抓取到 Astro v5.18.2 页面）。
- 2026-11-25：`crates/gpui` 当天仍有新提交（如 "gpui: Remove `.unwrap()` on every GPUI entity borrow"）。

## 背景与动机

作者是 Zed Industries，核心人物包括 Atom 与 Tree-sitter 的原创团队（主仓库描述逐字为"from the creators of Atom and Tree-sitter"）。动机写在 Zed 仓库描述与 README 里：他们要做"Code at the speed of thought"的高性能多人代码编辑器。至于"为什么不用现成框架"，仓库文档没有直接回答；我的判断是，当时（2021 年）Rust GUI 生态里没有一个方案能同时满足编辑器的需求清单——逐字符渲染、海量文本布局、120 Hz 顺滑滚动、键盘全操作——所以团队选择先自研框架，再在框架上盖编辑器（框架与编辑器同仓演进这一事实本身可证）。

`crates/gpui/README.md` 的"The Big Picture"一节就是它的设计宣言，把 API 分成三种"register"（语域）：

1. **State management and communication with `Entity`'s**——需要跨模块共享的应用状态放进实体，"Entities are owned by GPUI and are only accessible through an owned smart pointer similar to an `Rc`"；
2. **High level, declarative UI with views**——"All UI in GPUI starts with a view"，实现 `Render` trait 的 Entity 就是 view，"Views build a tree of `elements`, lay them out and style them with a tailwind-style API"；
3. **Low level, imperative UI with Elements**——element 拥有对自身与子元素渲染的完全控制，"can be used for making efficient views into large lists, implement custom layouting for a code editor"。

同一 README 还列出配套服务：Actions（把按键变成逻辑操作，如 cmd-q）、`App` 上的平台服务（quit、open a URL）、与平台事件循环集成的异步 executor、`[gpui::test]` 测试宏。它也坦承文档现状："Currently, the best way to learn about these APIs is to read the Zed source code or drop a question in the Zed Discord."——目前学 GPUI 最好的办法是读 Zed 源码或去 Discord 提问。

团队背景值得多说两句：Zed Industries 的创始人团队做过 Atom——历史上最著名的 Electron 编辑器之一——以及 Tree-sitter 这个被广泛采用的增量解析库。README 未明说做 GPUI 的原因，但主仓库描述把三者并列为身份标签；我的判断是，Atom 基于 Web 技术栈的内存与启动开销是这个团队转向全自研 GPU 渲染的直接动因，GPUI 就是"用 Rust 把编辑器从 Electron 的包袱里解放出来"的技术答案。这一点是推断，仓库文档未逐字背书。

GPUI 的分发形态经历了三个阶段，第 15 章有完整版本表，这里先给脉络：**第一阶段（2021–2025.9）**，框架只存在于 Zed monorepo，外部用户只能用 git 依赖引入 `crates/gpui`，crates.io 上那个 2022 年的 0.1.0 发布后被 yanked；**第二阶段（2025.10–2026.10）**，官方开始往 crates.io 发 0.2.x 系列，但只发到 0.2.2 就停了，形成"版本冻结、main 狂奔"的一年断层，社区被迫自建发行版（gpui-unofficial、gpui-pre）；**第三阶段（2026.11 起）**，官方创建独立仓库 zed-industries/gpui 与官网 gpui.rs，承诺独立化——README 一句"See you in a few weeks."，截至采集日代码未落地。三阶段意味着：今天读到的任何 GPUI 教程，都要先问一句"它基于哪条版本线"。

我的判断是：GPUI 的设计目标是"一个框架服务一个编辑器"，所以它把编辑器需要的东西（虚拟列表、自绘文本、快捷键、多窗口、headless 测试）做成一等公民，而把编辑器不需要的东西（控件目录、媒体播放、WebView）留给了生态。理解这一点，就能解释它与其他框架的一切差异。

## 架构总览

2026-11-25 时点，Zed 主仓库里有 13 个 gpui 相关 crate（`crates-gpui.txt`，附各自 HEAD sha）。核心 `crates/gpui` 之外是 2026 年完成的"平台 crate 拆分"（issue zed#66275 原文提到 platform crate split）：与平台相关的窗口、渲染、文本代码从巨型 `gpui` 中搬进了独立 crate。

| crate | 作用 | src 源码量（实测字节数） |
| --- | --- | --- |
| gpui | 核心：App/Entity/Context、element、Taffy 布局、样式、文本抽象、Scene | 3,608,460 B（98 个文件，约 3.4 MB） |
| gpui_platform | 入口分发器：`application()` 按目标平台挑选窗口/文本后端 | 7,959 B |
| gpui_apple | macOS 与 iOS 共享：Metal 渲染器、Core Text 文本 | 223,552 B |
| gpui_macos | macOS：AppKit 窗口、菜单、通知 | 450,193 B |
| gpui_ios | iOS：UIKit 窗口、文本输入（staticlib + rlib） | 136,766 B |
| gpui_linux | Linux/FreeBSD：Wayland 与 X11 窗口、剪贴板、IME | 641,412 B |
| gpui_wgpu | wgpu 渲染器 + cosmic-text 文本系统（Linux/Web 共用） | 295,002 B |
| gpui_windows | Windows：Win32 窗口、DirectWrite 文本、Direct3D11 渲染 | 511,391 B |
| gpui_web | Web：DOM 事件桥、IME 镜像、Canvas 字体回退 | 269,608 B |
| gpui_macros | 过程宏：`#[gpui::action]`、`actions!`、`#[gpui::test]` 等（publish=false，仅工作区内使用） | proc-macro |
| gpui_shared_string | SharedString（借用/拥有双态字符串，避免克隆） | 小工具 crate |
| gpui_tokio | tokio 桥：依赖 tokio 的 rt-multi-thread 特性，把 tokio 运行时接到 GPUI 的异步世界 | 小工具 crate |
| gpui_util | 通用工具函数 | 小工具 crate |

核心 crate 内部（`crates/gpui/src/gpui.rs` 的模块表，摘录）：`app`（App/Entity/Context/test_context/visual_test_context）、`window`（含 `a11y` 子模块 35 KB）、`element`、`elements`（13 个 element）、`taffy`、`style`、`styled`、`text_system`、`key_dispatch`、`keymap`、`scene`、`executor`、`platform`、`gestures`、`svg_renderer`、`profiler`（journal/hang）、`inspector`、`hot_reload`、`spring`、`path_builder`、`path_winding`。最大的几个文件：`window.rs` 435 KB、`elements/div.rs` 228 KB、`app.rs` 147 KB、`elements/list.rs` 143 KB、`platform.rs` 143 KB。

从应用代码到屏幕的完整数据流：

1. `gpui_platform::application().run(...)` 启动 App，回调拿到 `&mut App`；
2. `cx.open_window(options, |_, cx| cx.new(|_| RootView {...}))` 创建平台窗口并注册根 view；
3. 平台事件（鼠标/键盘/IME/定时器）进入主线程事件循环；
4. 事件或 `cx.notify()` 标记相关 Entity 为"待重绘"；
5. 下一帧：从根 view 开始沿 `Render::render` 递归构建 element tree（`IntoElement::into_element` 归一化，可类型擦除为 `AnyElement`）；
6. element tree 深度优先走三段生命周期：`request_layout`（向 `window.request_layout` 注册 Taffy 节点，返回 `LayoutId`）→ Taffy 解析出 `Bounds<Pixels>` → `prepaint`（整形文本、建 hitbox、准备几何）→ `paint`（向 Scene 提交图元并注册本帧输入监听）；
7. Scene（quad/shadow/path/glyph/image 等 primitive 列表）交给平台渲染器：macOS Metal、Windows Direct3D11、Linux/Web wgpu，经 atlas 管理纹理上传后呈现到窗口 surface。

ASCII 架构图：

```text
┌────────────────────────────────────────────────────────────┐
│ 应用代码：Entity 状态 + Render views + Actions + 异步 Task  │
└──────────────┬─────────────────────────────────────────────┘
               │ cx.notify / 事件
┌──────────────▼─────────────────────────────────────────────┐
│ crates/gpui（平台无关核心）                                 │
│  App/Entity/Context · element tree · styled(Tailwind 风格) │
│  Taffy(=0.15.0) 布局 · text_system 抽象 · keymap · Scene    │
└───────┬───────────────────────┬────────────────────────────┘
        │ Platform trait        │ AccessKit(0.24)
┌───────▼────────┐ ┌────────────▼──────┐ ┌──────────────────┐
│ gpui_macos     │ │ gpui_linux        │ │ gpui_windows     │
│ gpui_apple     │ │ gpui_wgpu         │ │ (Win32+D3D11+    │
│ (AppKit+Metal+ │ │ (Wayland/X11 +    │ │  DirectWrite+    │
│  Core Text)    │ │  Vulkan/GLES +    │ │  DirectComp)     │
│ gpui_ios(UIKit)│ │  cosmic-text)     │ │                  │
└───────┬────────┘ └────────┬──────────┘ └────────┬─────────┘
        └─────────────┬─────┴──────────┬──────────┘
             gpui_web（wasm32：wgpu→WebGL2/WebGPU，
                       DOM 事件桥 + Canvas 字体回退）
                      ▼
        Scene primitives → atlas → GPU 提交 → 窗口呈现
```

`gpui_platform` 是唯一入口：它按 `cfg(target_os)` 依赖上面各平台 crate，并把 `font-kit`、`wayland`、`x11`、`inspector`、`runtime_shaders`、`screen-capture` 等特性转发下去（`crates/gpui_platform/Cargo.toml`）。

贯穿全框架的另一条主线是 **context 参数体系**（`crates/gpui/docs/contexts.md` 全量类型）。GPUI 的服务调用几乎都要求传入一个 context 引用，四种 context 加一个非 context 的窗口类型，权限递减：

| 类型 | 形态 | 能做什么 |
| --- | --- | --- |
| `App` | `&mut App` 引用 | 根上下文：持有所有实体数据、开窗口、平台服务 |
| `Context<T>` | `&mut Context<T>` | 在 `App` 之上叠加实体专属能力：notify、observe、emit、`deref` 到 `App` |
| `AsyncApp` / `AsyncWindowContext` | 拥有所有权（`'static`） | 由 `to_async` 得到，可跨 `await` 持有；实体访问变为 fallible |
| `TestAppContext` | 测试专用 | 同异步 context，但访问不存在的 App/窗口会 panic，附带测试设施 |
| `Window` | 引用，**不是 context** | 单个窗口的状态与绘制；操作全局状态须再传 `&mut App` |

README 对这套设计的概括是："Each of these registers has one or more corresponding contexts that can be accessed from all GPUI services. This context is your main interface to GPUI."（每种语域都有一到多个对应 context……这个 context 是你使用 GPUI 的主要接口。）代价是函数签名普遍携带 `window: &mut Window, cx: &mut Context<T>` 两个参数——初学者的第一道坎，也是 GPUI 代码在社区里最常被讨论的风格特征。

## 渲染与绘制模型

**谁负责画：全 GPU 自绘。** GPUI 不使用系统控件绘制 UI（例外是 `native_view` 示例展示的原生视图嵌入能力，以及 macOS `native_view_appkit_field`），也不使用 WebView。框架自己维护一个"立即重建的 element tree + retained 的图元 Scene"：`crates/gpui/src/element.rs` 第 52 行起定义了完整生命周期：

```rust
pub trait Element: 'static + Sized {
    type RequestLayoutState: 'static;
    type PrepaintState: 'static;
    fn id(&self) -> Option<ElementId>;
    fn request_layout(/* ... */) -> LayoutId;   // 注册样式与子布局节点
    fn prepaint(/* ... */) -> PrepaintState;    // 拿到最终 Bounds，整形文本/建 hitbox
    fn paint(/* ... */);                        // 提交 quad/glyph/path/image，挂输入监听
}
```

配套的 `IntoElement`（字符串、Entity、组件都可 `.child()` 进来）与 `AnyElement`（类型擦除）构成类型层。GPUI Kit 的文档（`clone-gpui-kit/website/docs/element.md`）对边界的总结很准确：Taffy 在 `request_layout` 与 `prepaint` 之间解析 bounds；"GPUI drops the tree and its frame-local callbacks before the next frame, then builds a new tree"——树和本帧监听器每帧丢弃重建，`RequestLayoutState`/`PrepaintState` 只在同一帧内前传。文档还给了一个实用的边界判断法："Would this calculation change the element's requested size?"——影响自身请求尺寸的计算放 `request_layout`（或其测量闭包），只需要最终 bounds 的放 `prepaint`，只改像素或本帧监听器的放 `paint`；跨帧要活的模型与订阅不属于这三段，归 Entity。自定义 element 的最小样板可从 `elements/canvas.rs`（2.6 KB，全仓最小的 element 实现）读起：两个闭包分别在 prepaint/paint 执行，前者把解析好的 bounds 作为状态 `T` 传给后者。

**图元与绘制 API。** paint 阶段可用的原语是 quad（矩形+圆角+边框）、shadow、path、glyph、image（NSH 文档 `clone-nsh/website/docs/gpui.md` 对 GPUI 后端的描述："paints the whole view tree with GPUI's primitives: quads, shadows, paths, glyphs and images"）。核心 API：`window.paint_quad`、`window.paint_path`、`canvas` 元素的两段回调。自由路径用 `PathBuilder`（`path_builder.rs`/`path_winding.rs`，基于 lyon_path 1.0.19 做曲面细分），GPUI Kit 的 `paint.md` 给出真实用法并提醒 `path.build()` 可能细分失败要用 `if let Ok` 处理：

```rust
let mut path = PathBuilder::fill();
path.move_to(point(x + px(24.), y + px(24.)));
path.line_to(point(x + px(144.), y + px(24.)));
path.line_to(point(x + px(84.), y + px(128.)));
path.close();
if let Ok(path) = path.build() {
    window.paint_path(path, rgb(0x3b82f6));
}
```

**各平台图形后端（以各平台 crate 的文件树与 Cargo.toml 为准）：**

| 平台 | 窗口层 | 渲染后端 | 证据 |
| --- | --- | --- | --- |
| macOS | AppKit（`gpui_macos/src/window.rs` 168 KB） | Metal：`gpui_apple/src/metal_renderer.rs` 73 KB + `shaders.metal` 54 KB | gpui_apple Cargo.toml 依赖 objc2-metal；`runtime_shaders` 特性用 Xcode Metal Toolchain 预编译着色器，否则首启运行时编译（NSH gpui.md：首次"零点几秒"，之后被 macOS 缓存） |
| iOS | UIKit（`gpui_ios/src/ios/window.rs` 38 KB，CADisplayLink 驱动） | 复用 gpui_apple 的 Metal 渲染器 | gpui_ios Cargo.toml 依赖 gpui_apple（强制 font-kit） |
| Linux/FreeBSD | Wayland（`client.rs` 128 KB + `window.rs` 91 KB）或 X11（`client.rs` 122 KB + `window.rs` 71 KB），特性至少启用其一 | wgpu（Vulkan/GLES；`gpui_wgpu/src/wgpu_renderer.rs` 105 KB + `shaders.wgsl` 57 KB + WebGL 变体着色器） | gpui_linux Cargo.toml：wayland/x11 特性拉起 gpui_wgpu；wgpu 锁 git rev cddb2f5d |
| Windows | Win32（`platform.rs` 72 KB + `window.rs` 61 KB） | Direct3D11 + DirectComposition：`directx_renderer.rs` 64 KB + `shaders.hlsl` 51 KB，着色器用 D3DCompiler 编译 | gpui_windows Cargo.toml 的 Win32 特性列表含 Direct3D11、Direct3D_Fxc、DirectComposition、Dwm、DirectManipulation（触控板） |
| Web（wasm32） | DOM 事件桥（`gpui_web/src/events.rs` 60 KB） | wgpu 编译到 WebGL2（默认可用）或 WebGPU | gpui_wgpu wasm 依赖特性 "webgl"；示例画廊要求"WebGPU or WebGL2 support" |

**动画与合成。** 没有独立合成器进程——每个窗口一个 surface，框架在本进程内渲染并直接呈现。动画原语：`elements/animation.rs`（43 KB，`with_animation` 驱动每帧重绘）、`spring.rs`（弹簧动画）、macOS 端 `display_link.rs` 26 KB 对接 CADisplayLink；`svg_animation.rs` 示例演示 SVG 变换动画。缩放/位移这类"合成"效果以 quad 变换实现，`examples/opacity.rs` 演示整体透明度。纹理管理统一走 atlas（`etagere` 做矩形打包；`metal_atlas.rs`、`directx_atlas.rs`、`wgpu_atlas.rs` 各平台一份）。渲染管线在核心侧的出口是 `scene.rs`（50 KB）：paint 阶段把 quad/shadow/path/glyph/image 压进一个按绘制顺序排列的 primitive 列表，窗口换帧时整体替换；`gpui_wgpu` 侧还有 `shaders_storage.wgsl`、`shaders_subpixel.wgsl`（亚像素文本）、`shaders_webgl.wgsl`（WebGL 降级）等着色器变体，说明同一 Scene 在不同后端走不同编译路径。Windows 端的 DirectManipulation 特性（Cargo.toml 可证）用于精密触控板的捏合手势——这正是 0.2.2 缺失、issue #66275 抱怨的 PinchEvent 所依赖的底层通道。

**交互与命中测试（hitbox）**是渲染模型里容易忽略的半边。`prepaint` 阶段除了整形文本，还要把可交互区域登记进窗口的 hitbox 树（`bounds_tree.rs` 支撑），`paint` 阶段注册的监听器只在本帧有效——下一帧重建树时一并丢弃。这意味着"事件绑定"是声明在渲染过程中的：想给一块区域挂点击，就在它的 `paint` 里 `window.on_mouse_event(...)`。`div.rs` 的 228 KB 大头正是这套 `InteractiveElement`/`StatefulInteractiveElement` 能力：hover/active 状态、滚动（`overflow_hidden` + scroll handle）、拖放（`examples/drag_drop.rs`）、光标样式（`examples/input.rs` import 里可见 `CursorStyle`）、键盘焦点环（`examples/focus_visible.rs`）。`gestures.rs` 94 KB 在其上封装触摸板捏合等高级手势。NSH 文档对 GPUI 后端的观察可作旁证："Input comes from GPUI's mouse, scroll, key and input method events; hit testing, presses, the responder system, scrolling and text editing are the same logic"——即 GPUI 的事件派发是框架自己实现的一套，不依赖平台控件的事件模型。

## 状态管理与更新模型

GPUI 的响应式模型是"**retained 状态 + immediate 渲染**"。`crates/gpui/src/_ownership_and_data_flow.rs` 是官方的所有权与数据流教程，第一段逐字："In GPUI, every model or view in the application is actually owned by a single top-level object called the `App`."——所有实体的状态都由 App 持有，用户代码拿到的 `Entity<T>` 只是"惰性标识符 + 编译期类型标签 + 引用计数指针"。关键操作语义：

- `cx.new(|cx| State{...})` 创建实体；`read(cx)` 读；`update(cx, |state, cx| ...)` 写；克隆 Entity 句柄只加引用计数，不克隆数据（GPUI Kit `entity.md`："Cloning an Entity copies its handle, not the state inside it"）；
- `cx.observe(&other, ...)` 订阅另一个实体的 `notify`，返回 `Subscription`（`.detach()` 或保存以控制生命周期）；
- `EventEmitter` + `cx.subscribe`/`emit` 提供带类型的事件；
- `Global` trait 提供进程级全局状态（`hot_reload.rs` 里就有 `impl Global for HotReload` 与 `cx.has_global::<HotReload>()` 的真实用例）。

一次状态变更如何变成像素：

```text
Entity.update(cx, |s, cx| { s.count += 1; cx.notify(); })
  → notify 把该实体标记为待重绘（只影响依赖它的窗口/视图）
  → 平台事件循环在下一帧调用根 view 的 render()
  → render 返回新的 element tree（每帧全量重建，无树 diff）
  → request_layout(Taffy) → prepaint → paint 产出 Scene
  → 平台渲染器把 Scene 画上屏
```

`notify` 与窗口的关系有两个粒度，GPUI Kit 的 window.md 区分得很清楚："An Entity mutation followed by `cx.notify()` marks that Entity for rendering. `window.refresh()` marks the **whole window** dirty for its next draw; use it for window-local changes that lack an Entity notification."——实体级通知是常规路径，`window.refresh()` 整窗标脏留给没有实体归属的平台状态变化；两者都不该出现在无条件执行的 render 路径里。另有三个"下一帧"原语容易混淆：`window.on_next_frame`（下一平台帧tick执行回调）、`window.request_animation_frame`（捕获当前渲染中的 view，下帧通知它——gpui-pre 实现里在无当前 view 时会立即返回，故文档建议渲染路径外用前者）、`window.defer`（等当前正在更新的实体释放后再执行，专治"回调里改焦点/改树"的时序问题）。

**没有 virtual DOM 式 diff。** GPUI Kit `element.md` 明确：每帧丢掉上一棵树重建。框架的取舍是：布局用 Taffy 增量求解、文本整形有缓存、`list`/`uniform_list` 做虚拟化、`AssetCache`/`ImageCache` 缓存资产——热路径上的重复劳动被各子系统缓存吸收，而不是靠树 diff 省掉。需要跨帧保活的小型状态可以挂在 `ElementId` 上（GPUI Kit element.md："small element state that must survive frames can be associated with an ElementId"）。

与 retained/immediate 的关系：README 的"hybrid"指的是这个组合——实体与订阅是 retained 的（跨帧存活、框架拥有），渲染表达式是 immediate 的（每帧重算）。`render-once`（`RenderOnce` trait）则提供"值类型组件"：不创建 Entity、当帧消费。

并发与线程模型：UI 在主线程；`App::background_executor`/`PlatformDispatcher` 提供后台任务；`cx.spawn`/`cx.spawn_in` 返回 `Task`，异步块里拿 `WeakEntity` + `AsyncApp`/`AsyncWindowContext`，**跨 await 访问实体是 fallible 的**（`crates/gpui/docs/contexts.md`："the calls become fallible, because the context may outlive the window or even the app itself"）。同步回调里框架保证"同一实体不可重入 update"（GPUI Kit window.md 用 `window.defer`/`defer_in` 处理这类时序）。`gpui_tokio` crate 为需要 tokio 生态的代码提供桥接。`crates/gpui/examples/testing.rs` 里两个真实方法展示了"后台任务完成后回主线程改状态"的标准写法：

```rust
fn load(&self, cx: &mut Context<Self>) -> Task<()> {
    cx.spawn(async move |this, cx| {
        // 模拟从磁盘或网络加载数据
        this.update(cx, |counter, cx| {
            counter.count = 100;
            cx.notify();
        })
        .ok();   // 实体可能已释放，update 返回 Result
    })
}

fn reload(&self, cx: &mut Context<Self>) {
    cx.spawn(async move |this, cx| { /* ... */ }).detach(); // 不等待结果就放行
}
```

要点有三：`cx.spawn` 的闭包拿到的是 `this`（弱句柄）而不是 `self`，避免跨 await 持有借用；`this.update(...)` 的返回值是 `Result`，实体存活期不确定这一事实被类型化到了 API 里；`Task` 要么 `.detach()` 放手运行，要么保存下来等待/取消。这个"弱句柄 + fallible update"的模式贯穿所有异步 GPUI 代码，也是它与 iced `Command`、egui 直接 repaint 请求在心智模型上的分野。

**键盘与 Action 体系**（状态更新的另一半入口，也是 GPUI 最具辨识度的设计）：`crates/gpui/docs/key_dispatch.md` 开篇即定位——"GPUI is designed for keyboard-first interactivity. To expose functionality to the mouse, you render a button with a click handler. To expose functionality to the keyboard, you bind an _action_ in a _key context_."动作用 `#[gpui::action]` 或 `actions!(gpui, [MoveUp, MoveDown])` 声明（也支持带字段的复杂动作 `struct Move { direction: Direction, select: bool }`），用 `.key_context("menu")` 划定作用域、`.on_action(...)` 链式处理，keymap 用 JSON 把按键映射到完全限定名：

```json
{
  "context": "menu",
  "bindings": {
    "up": "menu::MoveUp",
    "shift-up": ["menu::Move", { "direction": "up", "select": true }]
  }
}
```

## 布局与样式系统

**布局算法：Taffy，精确锁定 `=0.15.0`**（根 `Cargo.toml` 第 933 行），启用的特性是 `std、taffy_tree、flexbox、grid、block_layout、float_layout、content_size`——即 flexbox、CSS Grid、block、float 四种布局引擎。`crates/gpui/src/taffy.rs`（58 KB）是包装层。`examples/grid_layout.rs` 演示 CSS-grid 风格布局。单位系统：`px()` 绝对像素、`rems()` 相对字号、`relative()` 相对父容器比例、`Length`/`DefiniteLength`/`RelativeLength` 类型（`geometry.rs` 122 KB）；高分屏用逻辑像素，`window.scale_factor()` 换算物理像素（GPUI Kit window.md 提醒别把布局尺寸乘 scale factor）。

**样式表达：styled.rs 的 Tailwind 风格链式 API。** `Styled` trait 提供几百个方法，README 称之为"a tailwind-style API"。从 `crates/gpui/src/styled.rs` 实测的方法名：布局类 `block()/flex()/grid()`、`flex_col()/flex_row()/flex_wrap()`、`flex_1()/flex_grow()/flex_shrink()`；溢出与文本 `overflow_hidden()`、`text_ellipsis()`、`text_align()`、`text_left/center/right()`；排版刻度 `text_xs()/text_sm()/text_base()/text_lg()/text_xl()/text_2xl()`；外观 `bg()/text_color()/border_1()/border_dashed()/rounded_md()/shadow_lg()`；尺寸 `size_full()/size_8()` 等。交互态用闭包细化：`.hover(|s| s.bg(rgb(0x45475a)))`（`examples/testing.rs` 真实用法）。官方 hello_world 示例（`crates/gpui/examples/hello_world.rs`）是典型风格：

```rust
div()
    .flex()
    .flex_col()
    .gap_3()
    .bg(rgb(0x505050))
    .size(px(500.0))
    .justify_center()
    .items_center()
    .shadow_lg()
    .border_1()
    .border_color(rgb(0x0000ff))
    .text_xl()
    .text_color(rgb(0xffffff))
    .child(format!("Hello, {}!", self.text))
```

**主题与暗色模式**：核心不提供主题系统，只有 `colors.rs` 与 `Hsla`/`Rgba` 颜色类型。主题靠生态：gpui-component/gpui-kit 提供 semantic theme 与 light/dark 多尺寸（其 README："backed by semantic themes and multiple sizes"），gpuikit、Bezel、gpuicn 等各有主题方案。**设计令牌**同样在组件库层（如 gpui-kit 的 `themes/` 目录）。**响应式**：`elements/container_query.rs` 提供 container query 元素，容器尺寸变化时切换样式。**条件样式与动画过渡**：`Style` 可在 `hover`/`active` 等状态闭包中细化；`with_animation` 可对样式值做插值。`examples/gradient.rs`（10.4 KB）演示线性渐变与色彩空间，`examples/pattern.rs` 演示图案背景，`examples/shadow.rs`（28 KB）集中展示多层阴影能力。文本样式不走 CSS 而走 `TextStyleRefinement`（`styled.rs` 第 506 行可见 `fn text_style(&mut self) -> &mut TextStyleRefinement`），`text_bg`/`text_color`/`text_size` 是作用于文本运行（text run）的独立通道。

## 文本、输入法与无障碍

**字体加载**：字体通过 `text_system.rs` 的 `add_fonts` 注入字节（`include_bytes!` 或运行时下载）。macOS/iOS 上字形光栅化依赖 `font-kit` 特性——README 原文说不启用时 GPUI 回退到一个替身文本系统，"lays text out but renders no glyphs"（照常布局但不画出字形）。font-kit 用的是 Zed 自己的 fork（zed-font-kit 0.14.1-zed，git rev 94b0f28）。**动态字体加载**有完整示例：Web 画廊的 `/dynamic-fonts` 演示 `App::on_missing_glyphs`——缺字形时从 CDN 拉取 219 KB 的 Noto Sans Devanagari（SIL OFL 许可），`add_fonts` 后刷新窗口重新整形（`crates/gpui/examples/README.md`）。

**文本整形与换行**：`text_system.rs`（48 KB）+ `text_system/line_layout.rs`（整形结果）、`line.rs`（69 KB，`ShapedLine`/`WrappedLine`）、`line_wrapper.rs`（71 KB，测量与换行）。分段用 `icu_segmenter` 2.3.0（Unicode 官方 ICU4X 的分段器），换行/词边界用 `unicode-segmentation`，字体解析用 `ttf-parser` 0.25，OpenType 特性由 `text_system/font_features.rs` 管理。平台整形栈不同：macOS/iOS 走 Core Text（gpui_apple `text_system.rs` 39 KB）；Linux/Web 走 cosmic-text 0.19.0 + swash 0.2.6（`gpui_wgpu/src/cosmic_text_system.rs` 65 KB）；Windows 走 DirectWrite（`gpui_windows/src/direct_write.rs` 74 KB）。**双向文本**：cosmic-text 内置 unicode-bidi；Web 端 Canvas 回退（`canvas_fallback.rs` 15 KB）"renders each complete grapheme independently"处理 CJK 与 emoji，README 说明它不还原 CJK 上下文间距与任意 OpenType 特性。**emoji**：走字体回退链 `font_fallbacks.rs`；Web 端用浏览器字体画完整 grapheme（保持主字体基线与行距）。

**输入法（IME）**：GPUI 定义了 `EntityInputHandler`/`ElementInputHandler` 与 `UTF16Selection` 抽象（`examples/input.rs` 的 import 可证），聚焦实体通过 `FocusHandle` 接收 IME 编辑。平台实现：macOS AppKit IME、Windows IMM32/DirectWrite、Linux X11 用 xim、Wayland 用 text-input 协议（gpui_linux Cargo.toml 的 xim 依赖与 xkbcommon 0.8）；Web 端有专门的 `ime_mirror.rs`（27 KB）——用隐藏输入镜像 DOM CompositionEvent 来模拟 IME，`examples/input.rs` 里的 `ShowCharacterPalette` 动作则展示了对 macOS 输入法面板的手动调起。**键盘**：xkbcommon 处理按键映射；`examples/mouse_pressure.rs` 支持压感指针。整形管线的分工也值得记住：框架核心只定义 `PlatformTextSystem` trait（platform.rs 第 1638 行），具体的整形交给各平台后端——Core Text（Apple）、DirectWrite（Windows）、cosmic-text+swash（Linux/Web）。这意味着同一段文本在不同后端的断行与字形细节可能有差异，README 的 Web 一节就坦承 Canvas 回退"Contextual CJK spacing and arbitrary OpenType features are not reproduced"（不还原 CJK 上下文间距与任意 OpenType 特性），对中文排版敏感的应用要在目标平台上实测。

**无障碍**：集成 **AccessKit**（工作区锁 accesskit 0.24.0，macos 0.26 / unix 0.22 / windows 0.34）。`crates/gpui/src/window.rs` 在窗口初始化时构建 `accesskit::TreeUpdate`（`Role::Window` 根节点），`handle_a11y_action` 处理 `Click`/`Focus`/`Blur` 等 AT 请求；`src/window/a11y.rs`（35 KB）负责把 element tree 投影成 AccessKit 节点树，另带 `a11y/debug.rs`（11.5 KB）调试工具。平台桥：Linux 走 AT-SPI（accesskit_unix）、Windows 走 UIA、macOS 走 NSAccessibility。官方指南 `crates/gpui/src/_accessibility.rs` 把无障碍归纳为双向能力——"Exposing information about the current UI state to assistive technology"与"Responding to actions requested by assistive technology"（屏幕阅读器既要读到新出现的按钮，也要能替用户按下它），并解释了 `ElementId` 如何组合成 `GlobalElementId` 供 AT 稳定定位；`examples/a11y.rs`（10.7 KB）是最小示例。README 的"Additional Topics"也把 Accessibility 列为两大主题之一。与同类对比：iced 无内建无障碍桥，egui 靠社区 accesskit 集成，GPUI 是少数把 AccessKit 编进窗口生命周期的 Rust GUI 框架，GPUI Kit 更进一步宣布"AccessKit roles, names, states, relationships, and actions are built into the interaction layer and covered by tests"。

## 组件与平台能力清单

**核心自带的 element 只有 13 个**（`crates/gpui/src/elements/mod.rs` 全量清单）：`div`（万能容器，228 KB，最大单文件）、`text`、`img`、`svg`、`list`（可变高度虚拟列表）、`uniform_list`（等高虚拟列表）、`canvas`、`anchored`（锚定定位）、`deferred`（延迟绘制，浮层用）、`animation`、`image_cache`、`surface`、`container_query`。**没有按钮、输入框、复选框等任何成品控件**——`examples/input.rs`（30 KB）从零手写一个文本框：自己处理 MouseDown、`actions!` 声明 Backspace/Delete/Paste 等、实现 `EntityInputHandler` 接 IME。这正是 GPUI 与 iced（自带 40+ 控件）最大的体验差距。

**虚拟列表**：`list.rs` 143 KB 支持异构高度——列表向框架申报总条数，框架按需询问可见区间条目的高度（测量结果被缓存成前缀和，滚动时二分定位），只为可见行构建 element；`uniform_list.rs` 36 KB 面向等高行，行高固定后连测量都省掉，是 Zed 编辑器文件列表与项目面板的基础。`examples/uniform_list.rs`（2 KB）是最小用例，`examples/list_example.rs` 补充了底部对齐列表状态与滚动条行为；`examples/data_table.rs`（17 KB）把虚拟列表 + 表格行 + 自定义滚动条组合成完整数据表。**浮层**：`deferred` + `anchored` 组合实现 popover（`examples/popover.rs`）——deferred 让浮层在主树 paint 之后再绘制，anchored 负责跟随锚点定位，这是所有下拉/菜单/提示框的原语。**手势**：`gestures.rs` 94 KB（滚动、捏合 `PinchEvent`——issue #66275 提到 0.2.2 还没有它）。

平台能力（以 `Platform` trait 与各平台 crate 为准）：

| 能力 | 支持情况 |
| --- | --- |
| 窗口 | `App::open_window` + `WindowOptions`（bounds、window kind：normal/dialog/popup/floating、最小尺寸）；`examples/window.rs` 一次演示四类窗口 |
| 菜单 | `App::set_menus`（macOS 原生菜单；`examples/set_menus.rs`） |
| 通知 | 系统通知：macOS objc2-user-notifications、Windows UI_Notifications；`examples/system_notifications.rs` 演示发布/替换/关闭/响应 |
| 文件对话框 | `Platform::prompt_for_paths` / `prompt_for_new_path` |
| 剪贴板 | 平台 pasteboard（Windows `clipboard.rs` 13 KB、Linux 46 KB、macOS `pasteboard.rs` 18 KB），含图片项 |
| 屏幕捕获 | `screen-capture` 特性（scap crate；macOS 走 ScreenCaptureKit） |
| 钥匙串 | macOS/iOS `gpui_apple/src/keychain.rs` 10 KB |
| 电源/会话 | Win32 System_Power/RemoteDesktop 特性；macOS `power.rs` |
| 应用身份 | `cx.set_app_identity(id, name)`（GPUI Kit 文档引用的 gpui-pre API，用于通知身份） |
| Headless | `App::request_windowing` 可在 headless/窗口模式间切换（platform.rs），`PlatformHeadlessRenderer` 能无头产出真实渲染结果 |
| 屏幕捕获源 | `Platform::screen_capture_sources`（screen-capture 特性），三个桌面平台各有实现 |
| 移动端 | iOS 有官方 gpui_ios；Android 无官方支持（第三方 gpui-mobile、gpui-ohos 为社区项目） |

值得一提的平台行为细节：`Platform` trait 还声明了 `displays()`（显示器枚举）、`restart(binary_path, arguments)`（自重启）、`activate(ignoring_other_apps)`（抢焦点激活）等应用级操作；窗口层则有 `window_movable`、`window_shadow`、`window_positioning` 等示例覆盖边框拖动、阴影样式与多屏摆放。托盘（system tray）不在 trait 与示例中出现——需要托盘的应用要接第三方 crate（本材料未核实具体方案，未能核实）。这些"编辑器不需要"的能力缺席，再次印证第 3 章的设计判断。

### 图片查看、视频播放与音频

按 MEDIA_FACTS.md 的五行小表先给出结论（"自带"指官方仓库/crate 内就有）：

| 能力 | GPUI 是否自带 | 说明 |
| --- | --- | --- |
| 图片显示 | **自带** | `img` 元素（`elements/img.rs` 32 KB）+ `svg` 元素（resvg/usvg 0.46 解码）+ `image_cache`；依赖 image 0.25.1 |
| 看图控件（缩放/平移） | **不自带** | examples 的 `gif_viewer`、`image_gallery` 都不是交互式缩放查看器 |
| 视频播放 | **不自带** | 仓库与 13 个 crate 均无视频解码/播放模块 |
| 音频播放 | **不自带** | 无任何音频库；Zed 的 `crates/audio` 是 GPL-3.0，属 Zed 不属 GPUI |
| WebView | **不自带** | 无 WebView 元素；GPUI Kit 另有基于 Wry 的实验性 `gpui-webview` crate |

图片显示细节：`img()` 接受 `ImageSource`（`img.rs` 第 38 行起的枚举，含 `Resource`——经 `AssetSource::load` 按 path/uri/Embedded 取字节、`File`、`Data` 等），资产系统由 `assets.rs` 的 `AssetSource` trait 提供（应用可以自定义从磁盘、网络或内嵌加载）。`RenderImage` 是解码后的 BGRA 帧，`SmallVec<[Frame; 1]>` 支持 GIF 多帧——`examples/gif_viewer.rs` 就是逐帧驱动。EXIF 方向、远程加载（`examples/image_gallery.rs`）、加载态（`image_loading.rs`）都有示例覆盖；解码在 `elements/image_cache.rs` 与 `AssetCache` 的缓存框架下进行，避免每帧重复解码（`image_gallery.rs` 的示例说明正是"image caching and loading remote images"）。SVG 是一等公民：`svg_renderer.rs` + usvg/resvg，单色着色（`svg().path(...)`），`svg_animation.rs` 演示变换动画。生态里 GPUI Kit 在此之上补了 `with_loading`/`with_fallback`/`object_fit` 与 `avatar`/`carousel`（其 `image.md` 原文确认这些是对 GPUI `img()`/`svg()` 的转发）。看图控件缺口靠第三方应用实现：awesome-gpui 收录的 Lumia（gpui-component 出品的跨平台看图器）、reveal（"with RAW support, zoom and pan"）证明可行，但都要自己写手势与缩放逻辑。

视频与音频的缺口很明显：Cargo.toml 与文件树里没有任何 ffmpeg/gstreamer/rodio/cpal 类依赖；macOS/iOS 的 `objc2-core-video`（CVPixelBuffer 特性）只是帧缓冲类型，供视频帧贴图用，不是播放器。补法：视频可参考第三方 gpui-video-player（cijiugechu，104 star）或 opencut（"with a GStreamer-backed player"）的做法——解码后把帧转成 `RenderImage` 逐帧上屏；25.5k star 的屏幕录制工具 Cap 也走此路（awesome-gpui 描述其"GPUI desktop app, built-in video editor"，视频编解码在其桌面应用里自建，不走框架）；音频则完全交给应用层（rodio/cpal 等，本材料未核实其版本，仅指出方向）。WebView 的缺口可由 GPUI Kit 的 `gpui-webview`（基于 Wry，`clone-gpui-kit/Cargo.toml` 第 59 行）补齐，但 README 将其归为实验性。

## 开发体验与工具链

前置要求（README"Dependencies"一节）：最新 stable Rust；macOS 需完整 Xcode（App Store 或开发者站下载）+ `xcode-select --install` + `sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer`，因为 Metal 工具链要编译着色器；Linux/FreeBSD 至少启用 wayland 或 x11 特性之一（它同时决定窗口、渲染与文本系统）；Windows 无需任何特性，Win32 + DirectWrite 即用。

**创建项目**：官方脚手架 create-gpui-app（awesome-gpui 收录，397 star）：

```sh
cargo install create-gpui-app
create-gpui-app --name my-app      # 生成 src/main.rs + Cargo.toml
create-gpui-app --workspace --name my-app   # 工作区布局
cd my-app
```

最小应用（`crates/gpui/examples/hello_world.rs` 与官网一致的结构）：

```rust
fn main() {
    gpui_platform::application().run(|cx: &mut App| {
        let bounds = Bounds::centered(None, size(px(500.), px(500.0)), cx);
        cx.open_window(WindowOptions { window_bounds: Some(WindowBounds::Windowed(bounds)), ..Default::default() },
            |_, cx| cx.new(|_| HelloWorld { text: "World".into() })).unwrap();
    });
}
```

**dev 循环与热重载**：常规 `cargo run`。框架内置可选 `hot-reload` 特性（Cargo.toml 里挂 dioxus-cli-config =0.7.10、dioxus-devtools-types、subsecond、async-tungstenite），`crates/gpui/src/hot_reload.rs` 的逻辑是连 Dioxus dev server——没找到时打日志："Launch the app with `dx serve --hot-patch` to enable hot reloading."；找到则按 `build_id` 注册 `subsecond::JumpTable` 热补丁跳板（源码 import 可证）。这是"借 Dioxus 的热补丁基础设施给 GPUI 用"的务实方案，官方 README 尚未宣传它，属于新近能力。**Web 开发**：`cd crates/gpui_web/examples/hello_web && trunk serve`，浏览器打开 http://localhost:8080 的画廊，7 个示例可选（hello-world/text/text-layout/text-wrapper/input/dynamic-fonts/prime-sieve），只加载被选示例的 WASM 模块；画廊"reloads at each path"、支持直达链接，导航返回画廊时上一示例的 worker 会被释放（examples/README.md 原文）。`multithreaded` 特性需要 nightly 工具链与跨源隔离页面，关闭后在 stable 上可构建。**调试工具**：`inspector` 特性（gpui_macros 同名特性联动，平台侧还有 inspector_render 基准）；第三方 gpui-devtools 提供元素选择器/布局信息/源码位置/样式详情，gpui-scan 提供 React-Scan 风格的重绘轮廓与 FPS 浮层，gpui-agent 提供 MCP 接口让 AI 智能体驱动 GPUI 应用（awesome-gpui Tooling 条目）。命令速查：

| 命令 | 用途 |
| --- | --- |
| `cargo install create-gpui-app && create-gpui-app --name x` | 建项目 |
| `cargo run -p gpui --example hello_world` | 跑内置示例（examples/README.md 规定从 Zed 仓库根执行） |
| `cargo test -p gpui --example testing --features test-support` | 跑测试示例 |
| `dx serve --hot-patch` | Dioxus dev server，配合 hot-reload 特性热补丁 |
| `cd crates/gpui_web/examples/hello_web && trunk serve` | Web 画廊 |
| `node crates/gpui_web/examples/hello_web/test_canvas_fallback.mjs` | Web 字体回退冒烟测试（需 Node 22+ 与 Chrome） |

配置文件方面，框架只消费 keymap JSON；窗口/主题等无统一配置格式（Zed 自己的 settings 体系不在 gpui 内）。

内置示例本身就是一份"活文档"：`examples/` 下有 52 个 `.rs` 文件（其中 `example_support/fonts.rs` 是公共支撑代码），Cargo.toml 显式注册 26 个入口（子目录示例需要显式 path），其余由 cargo 自动发现。`crates/gpui/examples/README.md` 把它们分成五类：布局与样式（grid_layout、opacity、pattern、shadow、text、text_layout、text_wrapper）、交互（anchor、data_table、drag_drop、focus_visible、mouse_pressure、popover、scrollable、tab_stop）、图像与绘制（animation、gif_viewer、gradient、image、image_gallery、image_loading、painting、svg）、窗口与应用行为（move_entity_between_windows、on_window_close_quit、set_menus、system_notifications、window、window_positioning、window_shadow）、专项示例（layer_shell、toggle_headless、list_example、ownership_post、paths_bench、tree）。其中 input（30 KB）与 view_example（四个文件组成的小编辑器，含 example_tests.rs 测试）体量最大，适合当教材通读；README 特别标注 hello_world、input、uniform_list、testing 四个为入门起点，并直言 specialized 区"may not be the best starting point for new applications"。

## 测试体系

GPUI 的测试是其亮点之一，README 将 `[gpui::test]` 列为四大服务之一。三份基础设施都在 `src/app/` 下：`test_context.rs`（52 KB，`TestAppContext`）、`visual_test_context.rs`（16 KB，`VisualTestContext`，带真实窗口渲染）、`headless_app_context.rs`（9.8 KB）。官方教学示例 `crates/gpui/examples/testing.rs` 展示了全部模式（运行 `cargo run -p gpui --example testing` 是交互计数器，测试用 `--features test-support`）：

```rust
#[gpui::test]
fn basic_testing(cx: &mut TestAppContext) { /* 建 Entity、update、read_with 断言 */ }

#[gpui::test]
fn test_counter_in_window(cx: &mut TestAppContext) {
    // 开真窗口，focus_handle.dispatch_action(&Increment, window, cx) 后断言
}

#[gpui::test(iterations = 10)]
fn test_counter_random_operations(cx: &mut TestAppContext, mut rng: StdRng) {
    // 随机操作序列：iterations 提供 rng，做性质测试
}

#[gpui::test]
fn test_app_sync(cx_a: &mut TestAppContext, cx_b: &mut TestAppContext) {
    // 两个独立 App context，模拟分布式多端同步
}
```

测试文件注释原文对这一模式有一句精辟说明："You can simulate distributed systems with multiple app contexts, simply by adding (arguments)"——多加几个参数就得到多端仿真，配合 executor 的时间控制可以复现"一端已更新、另一端副作用未落地"的竞态窗口（源码中 `b.read_with(cx_b, ...)` 与 `a.read_with(cx_a, ...)` 的断言对即演示此事）。

能力清单：宏自动建测试 App；`TestAppContext` 访问不存在窗口会 panic（contexts.md 原文）；异步测试可控制 executor 推进（testing.rs 里"Detached reload task shouldn't have run yet"→"run after parking"的两段断言演示了时间控制）；`VisualTestContext` 驱动真实窗口。`test-support` 特性还引入 proptest 与 futures-concurrency，为性质测试与并发断言供弹药（Cargo.toml 的 test-support 特性列表可证）。**泄漏检测**：`leak-detection` 特性 + 环境变量 `GPUI_LEAK_DETECTION`（build.rs 注释："Tracks every entity handle so tests can assert nothing leaked"）。**headless**：`examples/toggle_headless.rs`（10.9 KB）在 Linux 上不接显示器运行，stdin 命令 `ls/create/open/close/quit`，可在 headless 与 Wayland/X11 之间切换窗口；`PlatformHeadlessRenderer` trait（platform.rs 第 1555 行）甚至能"produce real rendered output"做无头渲染——GPUI Kit 的 UI 集成测试正是建立在"headless 窗口 + 真实渲染"之上（其 README："Render real components in headless windows, drive pointer and keyboard input, and assert state, focus, layout, and accessibility"）。单元测试在 `tests/`（action_macros 测宏展开、eq_hash 测相等性哈希一致性）；基准在 `benches/`（focus_cleanup）与 gpui_platform（atlas_upload、primitives、randomized_element_tree、inspector_render）、gpui_wgpu（layout_line）。对比 egui 的 kittest、iced 的 test crate，GPUI 的特点是测试上下文与生产代码同一套 API，且能模拟多 App 同步（分布式测试）。

## 打包、分发与更新

GPUI 本身只产出可执行文件，**不管安装与更新**。GPUI Kit 的 `packaging.md` 说得直白："cargo build --release produces an executable, not an installer... your application owns its package identity, icons, external files, installer, signing, and release tests."其产物形态表：macOS 是 .app（ZIP/DMG 分发，直发需 Developer ID 签名与公证）；Windows 是 .exe + Inno Setup 安装器；Linux 是 tar.gz 或 .deb/RPM。`auto-update.md` 给出按分发方式的更新责任表（便携单文件可用 self_update 类二进制自更新；macOS 必须整 bundle 替换并重新签名；DEB/RPM 交给包管理器）。

框架层面与分发相关的具体机制：

- **Windows 清单嵌入**：`windows-manifest` 特性（默认启用）经 embed-resource 3.0 把 `crates/gpui/resources/windows/gpui.manifest.xml` + `gpui.rc` 编进二进制（DPI 感知等）；
- **iOS 产物**：`gpui_ios` 的 crate-type 是 `staticlib + rlib`（其 Cargo.toml），即把 GPUI 应用编成静态库供 Xcode 工程链接，配套 `examples/ios.rs` 与 `tests/text_input.rs`（harness=false 的设备测试）；
- **Web 产物**：wasm32 目标 + Trunk 打包，画廊配置提供跨源隔离头；
- **应用身份**：`cx.set_app_identity("com.example.helloworld", "HelloWorld")` 用于通知等平台集成（GPUI Kit system-notification 文档引用）；
- **更新 UI**：框架提供 Task/网络能力，更新策略完全归应用。

各平台的安装形态（GPUI Kit `packaging.md` 的产物表转述）：

| 平台 | 便携产物 | 安装产物 | 关键差异 |
| --- | --- | --- | --- |
| macOS | ZIP/tarball 内的 `.app` | DMG 里的 `.app` | 直发需要 Developer ID 签名与公证；DMG 只是容器不是安装器 |
| Windows | 含 `.exe` 的 ZIP | Inno Setup `.exe` 安装器 | 安装器负责注册表、快捷方式与卸载记录 |
| Linux | `.tar.gz`（二进制+资源） | `.deb`/`.rpm` | 包管理器升级与桌面入口由包格式提供 |

需要注意的坑在文档里写得很明白：macOS 上"Updating only `Contents/MacOS/<binary>` changes the signed bundle. Replace and validate the complete `.app`."（只换二进制会破坏签名，必须整包替换校验）；Linux 上"Replacing its binary behind its back leaves its package database and dependencies inconsistent"（绕过包管理器自更新会弄脏包数据库）。

没有官方安装器生成器、签名工具或自动更新器；跨平台 CI 需在各自平台分别构建（GPUI Kit 明确"a successful x86-64 build does not establish an Arm build"）。awesome-gpui 的 Tooling 区有第三方 Rake（"packaging and updates, plus a CLI"）试图补齐这一段；NSH 工具链则示范了 GPUI 产物可以怎么被宿主承载——`nsh build my-app --release -o build` 产出 bundle，再用 GPUI 开发宿主加载：`dist/nsh/runtime/gpui/nsh-gpui-host --bundle build/bundle.nshc --window-size 390x844`（开发时 `nsh run App.tsx --target gpui` 默认开 1200×800 的 GPUI 窗口，出处 `clone-nsh/website/docs/gpui.md`）。体积数据可参考第 13 章引用的 NSGo 基准：gpui-pre 构建的最小应用在 macOS 约 14.3 MB（14,967,136 B）、Linux 约 36.9 MB（38,737,936 B）（未做激进裁剪）。对比 iced/egui 同样无官方打包器——这是 Rust GUI 的共性，不是 GPUI 特有短板；真正特有的是 Linux 运行时依赖（Vulkan 驱动、libxkbcommon）需要用户环境具备。

## 性能

**第三方基准（唯一可引用的跨框架数据）**：NSGo 仓库 `benchmark/results/` 下的 darwin/windows/linux.json，由 **NSGo 作者所测**（利益相关方：NSGo 是被测框架之一），日期 2026-11-10，每例 3 轮取中位数、每轮 10 秒。被测对象是"GPUI Kit 0.9.1 + gpui-pre 0.3.12"构建的三个标准应用（gpui-pre 即 Zed GPUI 的 crates.io 快照）。摘录 GPUI 相关行（原样转录，`fps` 为帧率，`cpu`/`compositor` 为百分比，`memory` 单位字节）：

| 用例（窗口尺寸） | 平台 | 机器 | GPUI（gpui-pre 0.3.12） | gpui-fast 0.1.14 | 说明 |
| --- | --- | --- | --- | --- | --- |
| counter 360×260（静置） | macOS | M1 Max | 启动 291.8 ms、内存 36,717,504 B、CPU 0 | 启动 309.1 ms、内存 37,127,104 B | 二进制：gpui 14,967,136 B、gpui-fast 16,611,840 B |
| quotes 560×860（每帧改 10 条） | macOS | M1 Max（120 Hz） | fps 120、cpu 51.3、合成器 20.9、内存 80,462,808 | fps 120、cpu 38.7 | mygo cpu 42.5、nsh cpu 39.8 |
| list 10,000 行每帧滚动 1 行 | macOS | M1 Max | fps 120、cpu 30.3、合成器 23.4 | fps 120、cpu 23.5 | 内存 gpui 69,272,536 B |
| quotes | Windows | Core Ultra 9 285K（260 Hz） | fps 260、cpu 39.4、合成器(dwm) 124.8 | fps 260、cpu 17.5 | 同机 mygo cpu 39.7、nsh cpu 33.7 |
| list | Windows | Core Ultra 9 285K | fps 260、cpu 12.2 | fps 260、cpu 10.8 | 同机 mygo cpu 30.5、nsh cpu 23.1 |

读法注意（runner README 原文口径）：合成器 CPU（WindowServer/dwm/Wayland compositor）单列，因为 GPU 渲染器（MyGo、GPUI）在自己进程里画，原生控件方案交给合成器画，比较时两者相加；"Compare results of one machine, not across machines"。同机对比下，GPUI（gpui-pre）在 120 Hz 与 260 Hz 显示器上都能顶满刷新率，CPU 占用与原生控件方案同量级，内存则明显高于原生方案（macOS counter：36.7 MB 对 nsh 21.3 MB）——这是自绘框架的固定成本。gpui-fast（longbridge 的优化分支）在动态场景 CPU 显著低于 gpui-pre（quotes 38.7 对 51.3、Windows 17.5 对 39.4）。

**官方声明**：README 无具体性能数字，但框架定位即性能；`gpui-kit` README 宣传其上可跑"120 FPS"。**架构上的性能特征**（我的分析）：全 GPU 自绘省掉系统控件跨进程合成，代价是解码、整形、布局、细分全部自己扛——这解释了为什么框架内建了四层缓存（文本整形、Taffy 布局树、atlas 纹理、AssetCache/ImageCache）；每帧重建 element tree 的表面开销被这些缓存与虚拟列表摊薄，热点路径（`div.rs` 的交互元素、`list.rs` 的行回收）就是为"每帧全走一遍"设计的。框架还自带性能基建：`profiler.rs`（81 KB）+ `profiler/journal.rs`（132 KB）记录帧级历史并可回放，hang 检测（`profiler/hang.rs` 76 KB）抓主线程卡顿；`bench-support`/`bench` 特性挂 criterion 与 `bench_metrics`；`inspector` 特性配合 randomized_element_tree 基准做大树回归。官方基准集（layout_line、atlas_upload、primitives、randomized_element_tree）存在但结果未随仓库公布，因此框架绝对性能数字**未能核实**，只有上述第三方横向数据。

## 生态与社区

awesome-gpui（由 zed-industries 维护，README 注明由 projects.json 生成）2026-11-25 快照共 **205 个条目**，分类统计（脚本逐行核对）：

| 分类 | 条目数 | 代表项目（star） |
| --- | --- | --- |
| Apps – Developer Tools | 83 | zed（95.6k）、Zeron（3.7k）、DBDelve（2.1k）、OxideTerm（2k）、tty7（1.5k） |
| Apps – Productivity | 40 | Loungy（1.7k，已归档）、rustyfiles（582）、Arke（816）、Markraft（92） |
| Apps – Media | 21 | Cap（25.5k）、Sonora（3k）、hummingbird（634）、Heronite（357）、Monocurl（323） |
| Apps – System Utilities | 16 | disktree（4.3k）、OpenLogi（26.1k）、omarchist（794）、ropy（217） |
| Apps – Demos & Examples | 3 | gpui-calculator、gpui-list、gpui-base64 |
| Libraries | 32 | gpui-component（21.3k）、GPUIX（3k）、adabraka-ui（497）、gpui-mobile（548） |
| Tooling | 8 | create-gpui-app（397）、gpui-devtools、gpui-agent、Rake（214） |
| Resources | 2 | gpui-book（289）、Duane Bester 的 Rust 视频教程列表 |

高星应用还包括 Waku 1.6k、zedis 2.2k、Navop 2.2k、NyaTerm 2.6k、Eleven 1k、GitComet 1.1k。可见社区应用集中在**开发者工具（终端、数据库客户端、API 客户端、AI 编码智能体工作台）**与 macOS 生产力工具；媒体类也成气候（音乐播放器就有 Cadence、kōan、rox、Pawse、vleer、Still 一整批），说明"GPUI 不能播音频"的缺口生态已在用外部方案填。

组件与库层：gpui-component（longbridge，现以 GPUI Kit 品牌运作，crates.io 显示 0.11.0、771,922 次下载，repository 字段指向 longbridge/gpui-kit）是事实标准组件库（75+ 组件、dock、代码编辑器、数据表格），其发布结构是三层：`gpui-kit`（应用唯一依赖，锁定匹配的 GPUI 版本并 re-export 全部内容）、`gpui-base`（无样式的行为与基础设施）、`gpui-component`（完整样式化 UI 系统），另有可选的 `gpui-shell`（JavaScript 扩展宿主，"lets a shipped Rust host load panels and business logic as scripts, with every capability granted explicitly"）与 `gpui-webview`。gpuikit（iamnbutler，0.9.0、2,074 下载）基于 gpui-unofficial；其余有 Bezel（205 star，SwiftUI 风格）、Ely GPUI Component（239）、gpuicn（shadcn 风格）、adabraka-ui（497）、Base GPUI（Base UI 无头 API 的移植）、gpui-flow（节点编辑器）、gpui-maps（矢量地图）、gpui-pdf（纯 Rust hayro 光栅化的分页 PDF）、gpui-video-player、GPUIX（React 绑定，3k star）等。工具链：create-gpui-app、gpui-devtools、gpui-agent、gpui-scan、Rake、Crepuscularity（一套代码多目标）、React Native GPUI（RN Fabric 架构的 out-of-tree 平台）。学习资源：gpui-book（289 star）、GPUI Kit 官方文档站（gpui-kit.com，44 篇，中文 README）、官方博客（README 说"will be publishing more guides to GPUI on our blog"）。社区渠道：Zed Discord（README 给出 zed.dev/community-links）；awesome-gpui 本身就是官方策展入口。面向 AI 编码智能体：gpui-agent（"CLI, MCP server and Rust crate for coding agents to inspect and drive instrumented GPUI apps"）与 GPUI Kit 仓库自带 skills 目录与 ai_recipes（其 README："See the executable application recipe and AI-assisted development acceptance checks"）。中文资料以 GPUI Kit 的 README.zh-CN.md 与 NSGo 的 README.zh-CN.md 为主；GPUI 本体无官方中文文档。赞助：未见 GPUI 专项赞助；Zed 公司商业化为主要资金来源（未能核实更多）。

## 版本演进与 API 稳定性

官方 crates.io 发布史（registries/gpui.json 全量 7 版）：

| 版本 | 日期 | 状态 |
| --- | --- | --- |
| 0.1.0 | 2022-06-23 | yanked |
| 0.1.0-test | 2025-10-05 | yanked |
| 0.2.0-test.4 | 2025-10-06 | yanked |
| 0.2.0 | 2025-10-09 | 有效 |
| 0.2.1 | 2025-10-14 | 有效 |
| 0.2.1-test3 | 2025-10-14 | yanked |
| 0.2.2 | 2025-10-22 | **最新，此后停更** |

**breaking change 政策**：没有稳定承诺。README 原文："GPUI is still in active development as we work on the Zed code editor, and is still pre-1.0. There will often be breaking changes between versions."配套的版本演进事实链：0.2.2 发布后约一年里 main 增加了 PinchEvent、ScrollEvent、平台 crate 拆分等大量变化（issue #66275 列举），官方 crate 不再跟进；该 issue 已关闭，随后 2026-11-23 出现的独立仓库与 gpui.rs 官网是官方给出的解决路径——README 一句"See you in a few weeks."承诺几周内交付，但截至 2026-11-25 仓库无代码、无 release、无 license 声明，**交付时间与形式未能核实**。

在这个真空期，社区形成三条并行的"事实版本线"，发布节奏都能从 crates.io JSON 核实：

| 版本线 | 首发日期 | 近期版本（日期） | 下载量 | 口径 |
| --- | --- | --- | --- | --- |
| gpui-pre（longbridge 快照） | 2026-09-03 | 0.3.9（10-12）、0.3.10（10-26）、0.3.11（11-02）、0.3.12（11-09）、0.3.13（11-16）、0.3.14（11-23） | 累计/近 90 天均 740,453 | 跟随 Zed main，约每周一版 |
| gpui-unofficial（gpui-archipelago） | 2026-04-03 | 1.27.0（11-04）、1.28.0-pre（11-05）、1.28.1（11-12）、1.29.1（11-18）、1.29.2（11-19）、1.29.3（11-20） | 累计 15,482 | 自动构建，版本号自定 1.x |
| gpui-fast（longbridge 优化分支） | — | 0.1.19（gpui-kit 工作区锁定值） | 未在本地 registries 中 | 二进制性能导向，NSGo 基准显示 CPU 更低 |

另有 gpui_ce_wgpu 0.3.0（社区 wgpu 后端，2026-08-28 首发，13,914 下载）。同一家族在 crates.io 上的"卫星"也能佐证生态热度：GPUI Kit 的 gpui-base（629,070 下载）与 gpui-kit（523,060）都在高速累积。

**路线图与已知缺口**：官方未发布路线图（未能核实）。已知缺口：crates.io 上只有 gpui 本体，README 引用的 `gpui_platform` 经 crates.io API 实查"does not exist"（2026-11-25），即 README 的安装指引当前只对未来的独立仓库成立；Android 无官方支持；组件与媒体能力依赖生态。从提交流看框架仍在快速演化：最近 100 次 `crates/gpui` 提交横跨 33 位作者、一个月窗口内就有实体借用机制重构（"Remove `.unwrap()` on every GPUI entity borrow"）这类全局改动——"remove .unwrap()"意味着所有 `entity.read(cx)`/`update` 的调用方都要跟着改，破坏面可想而知。另一个值得追踪的信号是 gpui-pre 与 Zed main 同步的每周快照节奏：它事实上成了框架的"滚动稳定版"，官方独立仓库若最终落地，大概率会接管这条节奏线。我的判断是：独立仓库落地前，把版本锚定在 gpui-pre 或 gpui-unofficial，比锚定官方 0.2.2 更实用。

## 与相关框架的对比

同组 9 个框架横向对比（数据出处与日期见各行括注；mygo/Asuka/NSH/NSGo 的媒体能力以 MEDIA_FACTS.md 为准）：

| 维度 | **GPUI** | iced | egui | GPUI Kit | gpuikit | mygo | Asuka | NSH | NSGo |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 语言 | Rust | Rust | Rust | Rust | Rust | Go | 自有语言 | Rust+TSX | Go |
| 渲染 | 全 GPU 自绘（Metal/D3D11/wgpu） | 自绘，renderer-agnostic（wgpu + tiny-skia，主分支默认 wgpu+vello_cpu） | 自绘 immediate（glow/wgpu） | 基于 GPUI（gpui-pre） | 基于 GPUI（gpui-unofficial） | 原生控件或 Web | 平台原生控件（UIKit/AppKit/Win32/GTK4/DOM） | 平台原生控件为主，另有 GPUI 后端 | 原生控件为主 |
| 原生控件 | 否（可嵌 native_view） | 否 | 否 | 否 | 否 | 是（或 Web） | 是 | 是（GPUI 后端除外） | 是 |
| 平台 | macOS/iOS/Linux/FreeBSD/Windows/Web | macOS/Windows/Linux/Web(wasm) | 全平台+游戏引擎 | macOS/Windows/Linux + wasm | 跟随 gpui | 桌面+移动+浏览器 | iOS/Android/macOS/Windows/Linux/Web | iOS/Android/macOS/Windows/Linux | 六端（含 web） |
| 更新模型 | hybrid：Entity retained + 每帧重建 element tree | Elm 架构（Model/Update/View） | immediate 每帧重绘 | 同 GPUI | 同 GPUI | 每帧重建视图 | 细粒度 signal | retained 视图 + signal | retained + signal |
| 图片/看图 | img/svg；**无看图控件** | image/svg；**自带 image::Viewer**（缩放平移） | ui.image + extras loaders；无 | 转发 img/svg + loading/fallback；无 | 无专门组件 | 自带 Image；无 | 自带 Image；无 | 自带 Image；无 | 自带 Image；无 |
| 视频 | 不自带 | 不自带 | 不自带（wiki 登记第三方） | 不自带 | 不自带 | **自带 ui.Video** | **自带 Video** | **自带 Video** | **自带 core.Video** |
| 音频 | 不自带 | 不自带 | 不自带 | 仅语音输入（speech） | 不自带 | **自带 audio 包** | **自带 platform/audio** | **自带 Sound/AudioPlayer** | **自带 audio 包** |
| WebView | 不自带 | 不自带 | 不自带 | 实验性 gpui-webview（Wry） | 不自带 | 自带 | 自带 | 自带 | 自带 |
| 成熟度 | 生产验证于 Zed；分发停滞 | 0.14.0（2025-12-07），32,121 star | 33.2M 累计下载，生态最广 | 0.11.0，商业应用 Longbridge Pro 在用 | 0.9.0，pre-1.0 | v0.8.3 | Alpha，"changes daily" | 0.4.0 | 快速演进 |

**与 iced 的对比（重点）**。两者同为 Rust 纯自绘，定位却几乎互补。**架构**：iced 是标准 Elm——`Model/Update/View` 三段，状态在应用手里，消息驱动（README："Inspired by Elm... Iced expects you to split user interfaces"）；GPUI 把状态所有权收归框架（App 持有 Entity），用 observe/notify 订阅链，写法是"render 返回元素树"的闭包风格。**更新模型**：iced 做视图 diff（renderer-agnostic 要求可替换渲染器，README 自述"A renderer-agnostic native runtime enabling integration with existing systems"），GPUI 每帧全量重建 element tree 但不 diff。**控件**：iced 自带 40+ 控件（`widget/src/` 下 button、canvas、grid、pane_grid、text_editor、qr_code 等）含 `image::Viewer`（可缩放平移，0.25–10 倍）——GPUI 连按钮都没有；反过来 GPUI 的虚拟列表、Action/keymap 体系、headless 测试是 iced 没有的深度。**发布节奏**：iced 0.13.0（2024-09-18）到 0.14.0（2025-12-07）隔了 15 个月，共 18 个 release；GPUI 官方 crate 干脆停更一年。**社区规模**：iced 32,121 star、1,756 fork、537 个 open issue+PR、MIT；iced crate 累计下载 3,494,179（近 90 天 889,964），第三方组件库 iced_aw 627,516；GPUI 官方 crate 561,726——iced 的分发健康度远好，但 GPUI 背后是 Zed 这个体量数倍的"吃自己狗粮"应用（Zed 95,680 star），框架的每一步改动都先在 Zed 的真实工作负载里被验证——main 分支当天提交当天进编辑器，这是 iced 社区项目没有的迭代闭环。**渲染栈**：iced README 自述两个内置渲染器基于 wgpu 与 tiny-skia，且主分支默认特性已是 `wgpu + vello_cpu`、工作区已有 `vello_cpu` 成员（仓库当前代码为准，README 可能滞后）；GPUI 是 Metal/D3D11/wgpu 分平台直写着色器，Apple/Windows 上不走 wgpu。**赞助模式**：iced README 称开发由 Kraken 旗下的 Cryptowatch 团队赞助；GPUI 由 Zed 公司自养。**选型直觉**（我的判断）：要"现在就能拼一个带控件的工具"选 iced 或 egui；要做"编辑器级、键盘优先、极致流畅的自绘界面"且能接受绑定社区分发版，选 GPUI。

**与 egui**：egui 是纯 immediate mode（README："Pure immediate mode: no callbacks"、"egui is not a framework. egui is a library you call into, not an environment you program for"），每帧全量重绘全部控件，累计下载 33,189,114 是 Rust GUI 之最；工具最全（kittest 无头测试、大量第三方 crate），且 egui/wgpu、eframe、egui_extras 等全家桶在 crates.io 上自成体系。GPUI 相比之下多了 retained 实体与订阅、正经的键盘 Action 系统、平台级文本栈与真正的多窗口/移动端故事；但 egui 的"五分钟上手"与零依赖心智负担 GPUI 给不了——egui 连所有权系统都是可选的，GPUI 则要求从一开始就按 Entity/Context 的世界观写。性能上两者同为全自绘 GPU 路线（egui 经 epaint/glow 或 wgpu），NSGo 基准未测 egui，无法给出跨框架数字。两者都不带媒体能力（egui wiki 登记第三方 lumina-video；GPUI 连登记都没有）。

**与 GPUI Kit / gpuikit**：二者都是给 GPUI 补控件层的库，选择即站队。GPUI Kit（longbridge）锁 gpui-pre `=0.3.14`，75+ 组件、dock、代码编辑器、WebAssembly 支持、UI 集成测试与 AccessKit 覆盖，且有商业应用背书（"Used to build Longbridge Pro from day one"）；gpuikit（iamnbutler）锁 gpui-unofficial 1.x，自述"Targeting a conceptual union of SwiftUI and web-style component libraries"，`src/elements/` 下 49 个文件（accordion 到 typography），配在线 showcase，README 还特别澄清"gpuikit is not gpui-kit"。两家的 API 风格都源自 GPUI 的链式样式，但组件命名、主题体系、测试基建互不兼容——应用一旦选定，迁移成本近似换框架。**与 mygo/Asuka/NSH/NSGo**：这四个走"平台原生控件"路线，自带视频/音频/WebView，媒体能力碾压 GPUI；但它们把像素交给系统，做不了 GPUI/Zed 那种全自绘 120 fps 编辑器界面。NSH 特殊——它有 GPUI（GPUI Fast）后端，`clone-nsh/website/docs/gpui.md` 明确该后端"draws NSH apps with GPUI (GPUI Fast)... an `AppView` is a GPUI view"，可整体嵌入 GPUI 应用；同一文档也记录了 GPUI 后端的代价：音频不可用（"The GPUI backend reports `Environment::audio` off"，出自 `docs/dev/audio-design.md`）。对 Wails/Tauri/Flutter 等无本地材料的方案，仅做定位对比：它们以 Web 前端/自研渲染为主，与本组不在同一抽象层（未核实其数据）。

## 风险、局限与适用建议

风险清单（按严重度）：

1. **分发不确定性（最高风险）**。官方 crate 0.2.2 停更于 2025-10-22，README 的 `gpui_platform` 安装指引在 crates.io 上不存在（实查 404）；独立仓库只有一句"See you in a few weeks."（2026-11-23），承诺未兑现。现在入场的项目实际绑定的是第三方发行版（gpui-pre/gpui-unofficial），这引入了独立的维护风险。
2. **API 不稳定**。官方自述 pre-1.0、版本间常有 breaking changes；main 分支每天有结构性提交（如 2026-11-25 的实体借用改写）。GPUI Kit 用精确锁版（`=0.3.14`）自保，应用项目也应如此。
3. **文档与学习曲线**。核心 crate 只有 contexts.md（2.2 KB）与 key_dispatch.md（2.5 KB）两篇文档；README 直言最好去读 Zed 源码。hybrid 模型 + context 参数风格 + 三种 register，上手成本明显高于 egui/iced。
4. **无成品控件**。13 个 element，按钮/输入框都要手写或引入组件库；组件库又强绑定发行版。
5. **媒体与 WebView 缺口**。图片能显示，看图、视频、音频、WebView 全要外补（第 9 章已详列）。
6. **平台缺口**。iOS 有官方 crate 但无 Android；Web 可用但要求 WebGL2/WebGPU 与（多线程时）nightly。
7. **Linux 运行时依赖**。需要 Vulkan 驱动与 wayland/x11 环境库，裸容器或老旧显卡是坑。

缓解手段逐条对应：第 1、2 条用"锁版 + 门面模块"对冲（第 17 章末尾的迁移策略）；第 3 条用 gpui-kit 的 44 篇文档站与 gpui-book 补课，遇到文档空白直接读 `crates/gpui/src/_ownership_and_data_flow.rs`、`_accessibility.rs` 这两个官方内嵌教程；第 4 条优先选 gpui-component 系（组件最多、商业背书），并接受"组件库锁发行版"的现实；第 5 条在立项时就把媒体需求列为否决项评估；第 6 条按目标市场裁剪平台承诺；第 7 条在 CI 与用户文档里写清驱动要求。另有一个横向风险值得写进决策记录：GPUI 社区的热度高度集中在"AI 编码智能体工作台"这一个应用品类（awesome-gpui Developer Tools 83 条里过半与 Claude Code/Codex 类智能体相关），这个品类的潮起潮落会直接影响生态库的维护投入——把工具链押在它上面之前，值得把这条相关性当成变量而非背景。

适合：键盘优先的开发者工具（编辑器、终端、数据库/API 客户端——awesome-gpui 163 个应用印证了这一生态位）；需要 120 fps+ 流畅度的数据密集界面；已有 Rust 团队、想要编辑器级自绘能力、能接受锁版的项目；想在 macOS/Windows/Linux 出高质量一致 UI 且排斥 Electron 的产品。不适合：需要嵌网页/播视频/放音频的多媒体应用（选 mygo/Asuka/NSH/NSGo 或 Tauri 类，后者未核实数据）；需要稳定 API 与长期维护承诺的企业项目；需要 Android/iOS 双移动端的跨端产品；想快速拼 MVP 的小团队（egui/iced 更快）。

选型建议（我的判断）：2026-11 时点采用 GPUI 的正确姿势是——以 gpui-pre 或 gpui-unofficial 为版本锚，配 gpui-component/gpui-kit 或 gpuikit 补控件，用 `#[gpui::test]` 从第一天建立测试，紧盯 zed-industries/gpui 仓库兑现"few weeks"承诺后迁移。迁移路径可以提前设计：应用代码只 import 一个门面模块（gpui-kit 的做法是 `gpui-kit` 一个依赖 re-export 全部），把 `gpui::` 引用收拢在少数文件里，独立仓库落地后改一行依赖即可切换；反之，若现在就深度依赖官方 0.2.2 的旧 API，将来要与 main 派生的生态对接时反而要付两次学习成本。另外建议把"每季度重新评估一次"写进选型结论：这个框架的分发形态一年内变了三次，任何长期承诺都要留出退出余地。若项目对媒体能力或 Android 有硬需求，直接换组内其他框架（mygo/NSH/NSGo 的 Go 框架自带媒体；Rust 里则要 egui/iced 加第三方库拼装）。

## 参考资料与核实说明

**数据采集时间**：2026-11-25。所有 star/下载/版本/提交数为当日快照，会漂移。

**本地材料路径清单**（缓存于 `C:\Users\zhc\AppData\Local\Temp\gui-research-data\`）：

- `gpui-zed/files/`：crates_gpui_README.md、crates_gpui_Cargo.toml、crates_gpui_docs_contexts.md、crates_gpui_docs_key_dispatch.md、crates_gpui_examples_README.md、13 个 crate 的 Cargo.toml 快照、Zed 根 Cargo.toml；
- `gpui-zed/`：gpui-tree.json、tree-gpui_*.json（9 个 crate 文件树）、meta.json（zed 与 gpui 独立仓库身份）、crates-gpui.txt；
- `registries/`：gpui.json、gpui-unofficial.json、gpui-pre.json、gpui_ce_wgpu.json、gpui-component.json、gpui-kit.json、gpuikit.json 等；
- `awesome-gpui/README.md`；`clone-gpui/README.md`（独立仓库）；`clone-gpui-kit/`（README、website/docs/entity|element|window|paint|packaging|auto-update.md）；`clone-gpuikit/README.md`；`clone-nsh/website/docs/gpui.md`、`clone-nsh/docs/dev/audio-design.md`；`clone-nsgo/benchmark/README.md` 与 `results/darwin|windows|linux.json`；`clone-iced/README.md`、`iced/meta.json`；`clone-egui/README.md`；`clone-asuka/README.md`、`clone-mygo/README.md`。

**GitHub 实时 API（gh api，2026-11-25）**：`repos/zed-industries/zed/contents/crates/gpui/src/element.rs`、`.../src/_ownership_and_data_flow.rs`、`.../src/_accessibility.rs`、`.../src/window.rs`、`.../src/styled.rs`、`.../src/elements/mod.rs`、`.../src/assets.rs`、`.../src/hot_reload.rs`、`.../examples/hello_world.rs`、`.../examples/testing.rs`、`.../examples/input.rs`；`repos/zed-industries/zed/commits?path=crates/gpui`；`repos/zed-industries/zed/contributors`；`repos/zed-industries/gpui`；`repos/zed-industries/create-gpui-app/contents/README.md`；`repos/zed-industries/zed/issues/66275`；crates.io API 实查 `gpui-platform`（返回 does not exist）。

**Web 来源（2026-11-25 实检索）**：gpui.rs 官网（webReader 抓取，描述句与示例代码）；crates.io API `gpui-platform` 查询；WebSearch 结果：[zed-industries/gpui 独立仓库新闻汇总（bitdoze 2026-11-24）](https://www.bitdoze.com/news/2026-11-24)、[HN 讨论 Discord 弃用 Electron 中提及 gpui.rs 与社区顾虑](https://news.ycombinator.com/item?id=50378625)、[docs.rs gpui 页（0.2.2 停更描述）](https://docs.rs/crate/gpui/latest)、[zed issue #66275](https://github.com/zed-industries/zed/issues/66275)。

**未能核实 / 存疑事项**：

1. zed-industries/gpui 独立仓库的交付时间、代码形态、是否替代 monorepo 内 crate——仓库只有 README，无任何路线图；"few weeks"之后的一切均未核实。
2. GPUI 框架的官方绝对性能数字（Zed 团队曾发布编辑器基准但不在本次材料内）——只有 NSGo 作者的第三方横向数据。
3. README 安装指引中的 `gpui_platform = { version = "*" }` 是否随独立仓库一并发布——crates.io 当前不存在该名 crate。
4. `cx.set_app_identity` API 出处为 GPUI Kit 文档（构建于 gpui-pre），Zed main 分支上的对应 API 签名未逐一核对。
5. 本地 meta.json 记录独立仓库 star 1,692；调研过程中一次实时查询显示 1,757（同日增长），文中取本地快照值。
6. awesome-gpui 条目计数（205）为脚本统计表格行所得，个别 N/A 行的归属可能有出入。
