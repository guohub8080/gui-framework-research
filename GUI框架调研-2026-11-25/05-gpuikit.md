# gpuikit 深度调研：一个人维护、建在 GPUI 之上的组件工具包

> 本文所有数据采集于 2026-11-25。一手材料是本地的仓库克隆、GitHub API 的 JSON 与 crates.io 的 JSON；少数几项通过 `gh api` 和网页抓取补充，均在文末列出。文中严格区分三种话：项目自己的说法（"README 自述""作者在 X 中写道"）、作者自己测得的数字（会注明利益相关方）、以及我的分析与推断（"我的判断是""据此推测"）。
>
> 先提醒一件最容易出错的事：**gpuikit（作者 Nate Butler，仓库 `iamnbutler/gpuikit`）与 GPUI Kit（Longbridge 出品，仓库 `longbridge/gpui-kit`，crates.io 包名 `gpui-kit`）是两个毫无关系的项目**，名字只差连字符的位置。本文用"gpuikit"指前者，"GPUI Kit"指后者。

## 一页看懂

gpuikit 是一个 Rust 编写、建立在 GPUI 之上的 UI 组件工具包。README 自述它的目标是"A UI toolkit for gpui applications. Targeting a conceptual union of SwiftUI and web-style component libraries to make building modern gpui applications seamless."（`README.md`）。它自己不画像素：布局、文本整形、渲染、窗口与输入全部交给 GPUI，gpuikit 提供的是 44 个元素模块、一套文本输入底座、一个 Markdown 渲染器、一个可选的代码编辑器，以及主题与无障碍两套约定。

它最独特的三件事：

1. **面向 LLM 流式输出的 Markdown 管线。** `Markdown::append` 每次只追加增量，解析放到后台线程并合并连续的增量；可选的 `stitch` 特性在解析前补齐没写完的语法（`**bold`、`[label](htt`），避免"先显示星号、下一个增量才变粗体"的闪烁。
2. **把无障碍约定写成可执行的规则。** 元素实现 `Accessible` 返回一个 `A11y` 值，再用 `.announce()` 一次应用；对必须有名字或必须能获得键盘焦点的角色，漏写会触发 `debug_assert!`。
3. **开发过程高度依赖编码智能体，并用"守卫测试"约束自己。** 提交记录里反复出现 "Sweep: work the agent left uncommitted" 和署名 "Tasks Builder" 的提交；仓库里有 6 个只在测试时编译的模块，专门检查构建配置、发布工作流的 shell 注入风险和 wasm 兼容性。

成熟度要直说：这是 Pre-1.0 的单人项目，206 star，crates.io 累计下载 2,074 次，README 顶部写着 "Pre-1.0: expect breaking changes in every release. Pin your version."。它依赖的 GPUI 发行版 `gpui-unofficial` 也不是 Zed 官方维护的。

最适合的场景：你已经在用 GPUI，想要一套外观统一的桌面控件，而且产品形态是"聊天或文档阅读"这类以文本为主、需要渲染流式 Markdown 的界面，同时你有能力在 API 变动时自己改代码。最不适合的场景：需要长期稳定 API 的商业产品、需要视频/音频/WebView 的应用、需要中文等输入法输入代码的编辑器场景、Windows 为主要平台的产品，以及任何把"有人维护"当作硬条件的团队。

| 关键数据 | 值 |
|---|---|
| 语言 | Rust（GitHub Languages 统计 1,802,955 字节，占 99.5%）；Shell 8,448 字节 |
| 许可证 | `MIT OR Apache-2.0`（`Cargo.toml`） |
| 创建时间 | 2023-10-04（当时名为 vitesse） |
| 最新版本 | 0.9.0，2026-09-04 发布；`main` 分支此后仍有未发布的提交 |
| 关注度 | 206 star、7 fork、4 watch |
| 平台 | macOS（作者称主要平台）、Linux（有 CI）、Web（wasm32，需 nightly）；CI 刻意不含 Windows |
| 渲染方式 | 完全由 GPUI 做 GPU 渲染；gpuikit 只在少数控件里用 `paint_quad` 画光标、轨道等细节 |
| 源码规模 | `src/` 共 50,381 行 Rust；`src/elements/` 下 44 个公开模块 |
| 数据截止 | 2026-11-25 |

## 项目档案

| 项目 | 内容 |
|---|---|
| 仓库 | `iamnbutler/gpuikit`，默认分支 `main` |
| 作者 | Nate Butler（GitHub: iamnbutler） |
| 官网 | <https://nate.rip/gpuikit/>（在线 showcase，托管在 GitHub Pages） |
| crates.io | `gpuikit`，最新 0.9.0，共 9 个版本 |
| 许可证 | `MIT OR Apache-2.0`；GitHub API 把仓库识别为 Apache-2.0 |
| 创建时间 | 2023-10-04T17:00:28Z |
| 语言构成 | Rust 99.5%，Shell 0.5% |
| star / fork / watch | 206 / 7 / 4 |
| open issue + PR | 30（28 个 issue，2 个 PR） |
| 发布 | GitHub release 7 个，最新 v0.9.0（2026-09-04）；git tag 8 个（多一个 `history-2023-2024`） |
| 贡献者 | 2 个 GitHub 账号：iamnbutler 235 次提交，github-actions[bot] 4 次 |
| 是否单人项目 | 是。唯一的外部贡献是一个尚未合并的 PR（#272，Vanuan） |
| 仓库配置 | 无 Discussions、无 wiki、开启 GitHub Pages、topics 为 gpui / rust / rust-ui |

"贡献者只有 2 个"这个数字需要一点补充说明。GitHub 的贡献者统计按账号计算，而提交记录里有一批提交的作者署名是 "Tasks Builder"，对应的分支名形如 `build/build_f652f2a1aab64a41a8ac1f8c04d544cf`、`claude/sandbox-landing-page-e1a91e`、`tasks/gh-iamnbutler-gpuikit-issue-27--97c48c8b`。也就是说，人类维护者只有一个，但相当一部分代码是编码智能体写的。issue #202 的正文里作者自己写道："Four independent agents explored this repository today and reported three different answers about the same dependency"，落款是 "Filed by the Tasks orchestrator"。仓库当前的 19 个分支中，有 7 个以 `tasks/` 开头、2 个以 `claude/` 开头、3 个以 `build/` 开头。

从 issue 与 PR 的编号可以看出开发节奏：#1 和 #2 出现在 2024-01-28，#3（改名当天的 README 更新）在 2024-05-01，然后直到 2025-09-28 才有 #5 到 #7——中间空了约 13 个月。#21 到 #119 中的绝大多数集中在 2026-03-24 至 03-26 这三天创建。2026-08-17 到 09-09 是最密集的一段，0.5.1 到 0.9.0 五个版本都在这二十来天里发布。

时间线（来源见括号）：

| 日期 | 事件 |
|---|---|
| 2023-10-04 | 仓库创建，名为 vitesse（`why.md`） |
| 2024-01-28 | 最早的 PR：加载资源、以 Checkbox 示例引入状态 trait（PR #1、#2） |
| 2024-05-01 | 改名为 gpui-kit（`why.md`；PR #3） |
| 2025-09-28 | 恢复开发：hello world 示例与输入元素（PR #5–#7） |
| 2025-11-14 之前 | 去掉连字符，成为 gpuikit（`why.md`） |
| 2025-11-15 | crates.io 首发 0.1.0（crates.io） |
| 2025-12-15 | 0.2.0，"Initial public release with 40+ components"（`CHANGELOG.md`） |
| 2026-03-24 至 03-26 | 三天内创建数十个 issue 与 PR，大批组件落地（GitHub API） |
| 2026-04-02 | v0.3.0（GitHub release） |
| 2026-04-03 | `gpui-unofficial` 在 crates.io 首发同日，gpuikit v0.4.0 两天后改用它（crates.io、`CHANGELOG.md`） |
| 2026-06-27 | `gpui-archipelago` 组织创建，`gpui-unofficial` 仓库现归属该组织（GitHub API） |
| 2026-08-11 至 08-15 | 0.5.0、0.5.1、0.6.0、0.7.0 接连发布 |
| 2026-08-20 | issue #203 记录"gpuikit has no CI"；此前项目没有 CI |
| 2026-09-01 | 0.8.0：删除 Dropdown 与 InputGroup，新增 a11y 约定、Calendar、Table、Sidebar 等 |
| 2026-09-03 | Longbridge 的 gpui-component 改名 gpui-kit（`why.md`；crates.io 上 `gpui-kit` 首版同日）；showcase 开始部署到 GitHub Pages（PR #250） |
| 2026-09-04 | 0.9.0：文档版本，全部 doctest 可编译 |
| 2026-09-09 | `main` 分支最后一次提交（why.md 时间线、WebGL2 提示） |
| 2026-10-29 | 仓库最近一次推送，来自非 `main` 分支（`meta.json` 的 `pushed_at`） |

## 背景与动机

**作者是谁。** GitHub 公开资料（经 `gh api users/iamnbutler` 读取）显示：Nate Butler，个人网站 nate.rip，所在地 Toronto，简介 "Build software that lasts – designed, local-first, portable."，公司一栏写着 `@githubnext`，公开仓库 65 个，关注者 474，账号注册于 2012-05-07。公司一栏是否代表其现任雇主，我无法核实。从代码风格看，这位作者有很强的工程洁癖：几乎每个模块的文档注释都在论证"为什么这样设计、不这样做会出什么问题"，`Cargo.toml` 里连 `debug = "line-tables-only"` 都写了十几行注释解释来龙去脉。

**为什么做。** 仓库里没有 DESIGN.md、goals.md 这类目标文档，动机只能从零散材料拼出来。README 那句"SwiftUI 与 Web 风格组件库的概念并集"是唯一的正面陈述；`docs/component-triage.md` 里对取舍有更具体的说法——组件清单最初是照抄 shadcn/ui 的，作者（或代笔的智能体）后来评价道 "A roster is not a backlog."，并对 shadcn、Headless UI、Primer 三个来源做了比较，结论是"偏向更短的清单"。第二轮 triage 转向 SwiftUI 的词汇（`OutlineGroup`、`NavigationSplitView`、`.toolbar`、`.searchable`、`Stepper`、`SecureField`），理由是"桌面工具包的使用者会去够这套词汇，而第一轮 triage 从没问过它"。

**为什么依赖非官方的 GPUI 发行版。** GPUI 是 Zed 编辑器的 UI 框架，长期只以 git 依赖的形式存在。`gpui-archipelago` 组织的主页写道："Ideally, Zed would have published GPUI as a stable, versioned crate, but that didn't happen. Various people forked it instead"。gpuikit 在 0.4.0 从 Zed 仓库的 git 依赖切换到 crates.io 上的 `gpui-unofficial`（`CHANGELOG.md`）。这个发行版的机制是全自动的：GitHub Actions 每 6 小时检查一次 Zed 的新 release tag，对 crate 做改名与依赖改写后提 PR，合并后发布到 crates.io，版本号直接沿用 Zed 的版本号（`gpui-unofficial` 的 README，经 `gh api` 读取）。它的 README 同时声明 "This is an unofficial project not affiliated with Zed Industries."

**设计原则，以代码为准。** 这个项目没有宣言，但有三份写得很硬的"规则文档"，可以直接当作它的价值观来读：

- `src/element_id.rs`：元素的 id 必须在一帧内全局唯一且跨帧稳定。规则是从实体派生（`element_id::for_entity`）或挂在父 id 下（`element_id::scoped`），禁止写常量 id。理由写得很清楚——gpui 用 id 路径做元素状态和无障碍节点的键，重复的 id 在 debug 构建里是 `debug_assert!`，在 release 构建里则被静默丢弃。
- `src/a11y.rs`：一个元素如何说明自己是什么。六节文档分别回答"角色声明在哪""名字从哪来""状态怎么报告""键盘怎么到达""怎么测试""怎么推广"。
- `docs/component-triage.md`：每个组件只能是 Shipped、Issue、Rejected 三种裁决之一，刻意不设"Deferred"。

## 架构总览

gpuikit 是**单个 crate**，没有 workspace，没有子 crate。`Cargo.toml` 里只声明了一个 `[lib]`；8 个示例全部用 `required-features = ["examples"]` 挡在默认构建之外。GPUI 的系统讲解见 [04-gpui.md](04-gpui.md)，这里只概括一句：GPUI 自述是 "a hybrid immediate and retained mode, GPU accelerated, UI framework for Rust"，应用状态放在框架持有的 `Entity` 里，实现了 `Render` 的实体每帧被调用一次 `render`，返回一棵由 `div()` 等 element 组成的树，GPUI 负责布局（taffy）与绘制。

模块划分（`src/lib.rs`）：

| 模块 | 行数 | 职责 |
|---|---|---|
| `elements/` | 23,455 | 44 个公开元素模块与 1 个 crate 内部模块 `listbox` |
| `markdown/` | 5,515 | Markdown 解析、渲染、选择、流式补齐、代码高亮 |
| `editor/` | 5,502 | 代码编辑器：`GapBuffer`、`Editor`、`EditorElement`、`EditorView`、`SyntaxHighlighter`（`editor` 特性） |
| `input/` | 5,190 | `InputState`、键位、光标闪烁、IME 处理器、双向文本检测 |
| `theme/` | 1,965 | `Themeable` 契约、`Theme`、控件尺寸比例 |
| `a11y.rs` | 1,873 | 无障碍约定与决策记录 |
| 其余 | 约 6,800 | `icons.rs`（347 个图标）、`fs.rs`、`date.rs`、`selection.rs`、`keymap/`、`traits/`、`element_id.rs`、6 个测试守卫模块等 |

依赖很轻。直接依赖只有 `gpui-unofficial` 1.18、`gpui-platform-gpui-unofficial` 1.18、`rust-embed`、`anyhow`、`serde`、`serde_json`、`log`、`unicode-bidi`、`unicode-segmentation`、`web-time` 与 `pulldown-cmark` 0.13.4；可选依赖是 `syntect` 5.3.0、`schemars` 0.8 与 `mdstitch` 0.1。`Cargo.lock` 锁定了 `gpui-unofficial` 1.18.0、`taffy` 0.13.0 与 `accesskit` 0.24.1。整个依赖图共 740 个 package，体积几乎全部来自 GPUI。

```
            你的应用 (main.rs)
   建立应用: Application::with_platform(gpui_platform::current_platform(false))
        .with_assets(gpuikit::assets())   rust-embed: 347 个 Radix 图标 + default-keymap.json
        .run(|cx| { gpuikit::init(cx); ... })
│
├── gpuikit::init(cx)   (src/lib.rs，顺序有讲究，见第六章)
│     theme::init             注册全局主题，默认 gruvbox_dark
│     element_manager::init   注册自增 id 计数器
│     a11y::bind_focus_keys   Tab / shift-tab
│     input::bind_input_keys  35 个输入 action
│     dialog / select / calendar / combobox / command 的键位
│     toast::init             注册全局 ToastManager
│     editor::bind_editor_keys（仅 editor 特性）
│
├── gpuikit 组件层
│     RenderOnce 构建器   Button, Card, Badge, TextField, Splitter, Table ...
│     Entity 控件         DialogState, SelectState<T>, Tabs, Slider, Calendar ...
│     文本底座            InputState (状态) + Input 元素 (布局/绘制/交互)
│     内容                markdown::Markdown, editor::Editor / EditorView
│     约定                theme::Themeable, a11y::A11y, traits::*, ControlSized
│
├── GPUI  (gpui-unofficial 1.18.0)
│     Entity / Render / Element / Interactivity / FocusHandle / actions
│     div() + Styled 链式样式, anchored(), deferred(), uniform_list, canvas
│     taffy 布局    文本整形    accesskit 无障碍树
│
└── 平台后端 (gpui-{macos,linux,windows,web,wgpu,apple}-gpui-unofficial)
      macOS: Metal    Web: WebGPU, 失败回退 WebGL2 (wgpu)
```

一次"从应用代码到屏幕"的完整过程，以点击一个 Button 为例：

```
用户按下鼠标
  → gpui 命中测试找到 Button.render() 返回的那个 div 的点击监听器
  → on_click 闭包执行，通常修改你自己的 Entity 状态并调用 cx.notify()
  → gpui 在下一帧调用该实体的 Render::render
  → render 返回新的元素树：div().child(button("save", "Save").large()) ...
  → request_layout：taffy 按 flexbox 规则算出每个元素的位置和大小
  → prepaint：登记命中区、处理滚动、anchored() 在这里拿到真实尺寸后定位浮层
  → paint：gpui 把矩形、阴影、字形批次交给平台渲染器
  → 平台渲染器提交 GPU 命令，一帧结束
```

三个抽象贯穿全部组件，理解它们就理解了 gpuikit 的写法。

**第一，两种组件形态。** 44 个公开元素模块里，29 个是 `#[derive(IntoElement)]` 的 `RenderOnce` 构建器：结构体只存配置，`render` 时把它翻译成 gpui 的 `div`，不跨帧保存任何东西。`Button` 是典型，字段只有 id、label、disabled、size、handler、tooltip、focus_handle、variant 八项。另外 15 个模块提供了实现 `Render` 的实体类型，因为它们需要跨帧记住状态：`DialogState`、`SelectState<T>`、`ComboboxState<T>`、`CommandState`、`AccordionState`、`Collapsible`、`Checkbox`、`Switch`、`Toggle`、`Slider`、`Tabs`、`RadioGroup<T>`、`ToggleGroup<T>`、`Calendar`、`ToastManager`。用法上，前者直接写在 `render` 里，后者要用 `cx.new(|cx| XState::new(...))` 创建并由你的视图持有 `Entity`。

**第二，状态与元素分离。** 文本输入是最好的例子：`InputState` 是实体，管内容、选区、光标、撤销栈、IME；`Input` 是手写的 `Element`，管布局、绘制和交互，通过 `&Entity<InputState>` 引用状态。`input()` 与 `text_area()` 两个函数只是带不同参数的构造器；`TextField` 和 `Textarea` 再在 `Input` 外面包一层带边框、带前后装饰的盒子。README 没有明说这是原则，但 `Splitter`、`Sidebar`、`Table` 的文档都写了同一句话的意思——元素不跨帧存东西，状态归调用者。

**第三，约定通过 trait 与全局对象落地。** `Themeable` 规定组件能向主题要哪些颜色；`ControlSized` 给出 `.small()` / `.medium()` / `.large()`；`Accessible` 规定元素如何报告无障碍信息。`theme::init` 把 `GlobalTheme` 放进 gpui 的全局存储，任何有 `&App` 的地方都能用 `cx.theme()` 取到当前主题。

## 渲染与绘制模型

**谁负责画：GPUI，不是 gpuikit。** gpuikit 没有自己的渲染器，也没有任何平台原生控件或 WebView。它把 gpui 的 `div`、`svg`、`img`、`canvas` 当画笔使用。我在 `src/` 里统计了直接绘制的调用：`paint_quad`、`canvas` 集中在三个文件——`elements/input.rs`（13 处，画光标、选区高亮、输入法组合文本的下划线）、`elements/slider.rs`（轨道与滑块）、`elements/splitter.rs`（分隔带）；`img` 只出现在 `elements/avatar.rs` 与 `markdown/elements/image.rs`；`svg` 只出现在 `icons.rs`。其余一切外观都是 `div` 加样式。

**各平台后端。** gpuikit 对此一无所知，全看 GPUI。按 GPUI 自己的 README：macOS 用 Metal 渲染，但字形光栅化需要 `font-kit` 特性（gpuikit 在依赖里默认打开了它）；Linux 与 FreeBSD 需要 `wayland` 或 `x11` 特性；Windows 不需要额外特性，窗口走 Win32，文本走 DirectWrite。gpuikit 的 CI 在 Linux 作业里安装了 `libvulkan1` 与 `vulkan-validationlayers`，据此推测 Linux 的渲染走 Vulkan。Windows 上 GPUI 用哪个图形 API，本地材料没有写明，我未能核实。Web 端 README 写的是 "WebGPU via wgpu"；`examples/showcase-web/index.html` 的注释补充了一个细节：gpui 的 web 平台先探测 WebGPU，失败后重试 WebGL2，只有两者都不支持的浏览器才无法运行。

**`runtime_shaders` 特性。** 这个特性只是把 gpui_platform 的同名特性转发出去，让 macOS 构建在运行时编译 Metal shader，从而不需要 Xcode 的 Metal 工具链。它不改变 gpuikit 的任何 API。

**动画。** 这是一个有教训的领域。仓库的生产代码里没有一处使用 GPUI 的 `Animation::new`、`.repeat()` 或 `with_animation`——不是巧合，而是被坑过。0.5.0 的 CHANGELOG 记录了删除 Skeleton 组件的原因：它的脉冲效果用 `Animation::new(1500ms).repeat()` 实现，而 gpui 的 `AnimationElement` 只要动画没结束就请求下一帧，重复动画永远不结束，于是一个骨架屏就把整个窗口钉在显示器的刷新率上，每帧重新布局、重绘所有元素。0.8.0 修复了同样的问题在 `LoadingIndicator` 上的版本：现在所有指示器共享一个时钟，按订阅者要求的帧边界的并集每秒唤醒 2 到 10 次，只通知真正显示指示器的视图。作者的数字是：showcase 的 Loading 页面七个变体同开，重绘从每秒约 120 次降到约 39 次；"a realistic app with one spinner goes from 120 to 8"（`CHANGELOG.md`，作者自测）。0.9.0 又把 `Star`、`Triangle`、`Braille`、`BrailleExtended` 四个变体从"打字符"改成"点亮阵"，因为 gpui 的 web 平台捆绑的两种字体里没有这些码位，浏览器里显示成空方框。

**不重排的焦点环。** `theme::focus_ring` 用向外扩散的 `BoxShadow` 而不是边框来画键盘焦点环（宽度 `FOCUS_RING_WIDTH` 为 2px）。理由写在源码里：边框会改变控件的盒子，焦点到达时控件尺寸变化并引发相邻元素重排；扩散阴影画在边界之外，什么都不动。它通过 gpui 的 `focus_visible` 应用，所以鼠标点击不会留下焦点环。

**浮层与合成。** 需要"浮在内容之上"的九个模块（dialog、select、combobox、command、listbox、context_menu、popover、sidebar、toast）都使用 gpui 的 `deferred()` 与 `anchored()`，没有自己写定位系统。0.8.0 删除了一个叫 `traits::portal` 的模块——486 行定位数学，零调用者；替代方案是 gpui 自带的 `anchored()`，它在 `prepaint` 阶段才计算位置，那时浮层的真实尺寸和视口尺寸都已经知道。

## 状态管理与更新模型

**模型：保留状态的实体，加每帧重建的元素树。** 这是 GPUI 的模型，gpuikit 完全沿用。状态住在 `Entity<T>` 里，由 gpui 拥有；你通过 `cx.notify()` 标记实体需要重绘，gpui 在下一帧调用它的 `render`。没有响应式依赖追踪，没有虚拟 DOM 式的 diff：每次 `render` 都从头构建一棵新的元素树，gpui 再按元素 id 把上一帧的状态（滚动位置、悬停、焦点等）接回来。所以它是"保留模式的状态 + 接近立即模式的视图"。

**一次状态变更如何传导。** 以对话框为例（`examples/dialog_example.rs`）：视图持有 `Entity<DialogState>`；点击按钮时调用 `dialog.open(window, cx)`；`DialogState` 在 `open` 里改变自身并通知；下一帧 `DialogState::render` 返回带遮罩的 `deferred()` 浮层；你的视图把 `self.simple_dialog.clone()` 当作子元素放进自己的 `render`，gpui 会调用它的 `render` 并把结果挂进树里。

**`gpuikit::init` 的顺序是有意安排的。** `src/lib.rs` 里的注释把这件事讲得很透。gpui 分发按键时，上下文深度相同则后注册的绑定胜出。所以：

- `a11y::bind_focus_keys` 必须排在 `input::bind_input_keys` 之前——两者都绑定 Tab，只有这样 Tab 才留在聚焦的文本输入里，而不是把焦点移走。
- `combobox` 和 `command` 的键位必须排在 `bind_input_keys` 之后——它们在 `"Combobox > Input"` 这样的上下文里绑定方向键，与输入自己的绑定深度相同、打成平手，后注册者赢；如果顺序反了，代码照样编译、照样运行，但方向键只会移动文本光标。

这种"顺序即正确性"的设计很脆弱，作者显然知道，所以把理由写进了注释，并让 issue #246 专门讨论特性开关的命名问题。

**并发与线程。** gpuikit 自己起的线程只有光标闪烁与 toast 自动消失这两个定时器，而且都走 gpui 的 `BackgroundExecutor::timer`，不直接用 `smol` 或 `async-io`。这同样是踩坑的结果：`src/undying_thread_guard.rs` 记录了 issue #190——`cargo test --lib` 大约每三次运行就有一次在所有测试通过之后的收尾阶段以 `SIGABRT` 崩溃，原因是 `smol::Timer` 会启动一个名为 `async-io` 的进程级线程，它的主循环没有退出路径，与进程收尾赛跑。修复方式是彻底去掉 `smol` 依赖，让"不创建无法 join 的线程"成为编译期约束，再用一个测试模块守住。

真正把工作放到后台线程的是 Markdown 解析，下一节细讲。

**状态归谁。** gpuikit 的组件大体遵循"元素不跨帧保存状态，状态归调用者"：`Splitter` 接收当前比例、发出新比例、自己不存；`Table` 接收已经排好序、筛好的行，把排序和选择请求回报给调用者；`Sidebar` 的宽度与展开状态由调用者持有。例外是上面列出的 15 个实体型控件，它们各自把状态封装在实体里。

**一个与规则相冲突的角落。** `src/utils/element_manager.rs` 提供一个全局自增 id 计数器，`switch_auto`、`slider_auto`、`toggle_auto` 三个便捷函数用它生成 id。`cx.next_id_named(...)` 每次调用都得到新 id；如果在 `render` 里每帧调用，控件每帧的 id 都不同。而 `src/element_id.rs` 自己的规则是 id 必须跨帧稳定，并解释说"assistive technology reads a changed node id as a different element"。我的判断是：这三个 `_auto` 函数与 crate 自己的 id 规则矛盾，在 `examples/` 里也没有任何使用点，应当避免使用。

## 布局与样式系统

**布局算法：只有 flexbox。** 布局引擎是 GPUI 依赖的 taffy 0.13.0。我在 `src/` 与 `examples/` 里搜索 `.grid()`、`grid_cols` 等 grid 布局 API，一处调用都没有。`Calendar` 的文档说自己是"six-by-seven month grid"，实际布局是嵌套的 flex 行：外层按周循环，内层按星期循环，每个单元格是一个居中的 flex 容器；"Grid"只是它报告给无障碍树的角色。`Table` 同样是"每行一个 flex 容器"，表头在滚动区之外固定。这带来一个已知限制：按列中最宽的单元格决定列宽，需要跨行测量，flex 做不到，gpui 的 grid 也表达不了，所以 `ColumnWidth` 只有 `Flex` 和 `Fixed` 两个变体，没有按内容自适应（`docs/component-triage.md`）。

**单位。** 尺寸基本都用 rems，随根字号缩放。`ControlSize` 给出三档：`Small`、`Medium`、`Large`，在 16px 根字号下分别是 16、20、24 像素高，`Medium` 是默认档。`ControlMetrics` 为每一档携带七个量：`height`、`padding_x`、`gap`、`radius`、`text_size`、`line_height`、`ink`（控件的图形填充其盒子的程度）。24 个元素模块实现了 `ControlSized`，调用方写 `.small()` / `.medium()` / `.large()` 即可，控件自己不写高度。这套比例是 0.8.0 才引入的，起因是 issue #141：`Button` 16px、`Toggle` 20px、`Switch` 与 `IconButton` 24px、`InputGroup` 36px，排在同一行对不齐。

**样式表达：gpui 的链式方法，没有类名系统。** 没有类 Tailwind 的类名，也没有设计令牌文件。所有样式都是 `Styled` trait 的方法调用，例如 `h_stack().gap_2().items_center().w(px(320.)).px_3().py_2().rounded_md()`（摘自 `examples/context_menu.rs`）。`src/layout.rs` 只提供四个辅助函数：`h_stack`、`v_stack`、`centered`、`justified_row`。

**主题系统。** 核心是 `Themeable` trait：5 个必需实现的原语（`fg`、`bg`、`surface`、`border`、`accent`），加 39 个带默认值的可选颜色方法，共 44 个颜色令牌。可选方法大多从原语推导，比如 `fg_muted` 默认是 `fg().opacity(0.7)`，`accent_bg` 默认是 `accent().opacity(0.15)`。内置六个主题：`gruvbox_dark`（默认）、`gruvbox_light`、`catppuccin_latte`、`catppuccin_frappe`、`catppuccin_macchiato`、`catppuccin_mocha`。具体的 `Theme` 结构体保存 5 个原语和 39 个 `Option<Hsla>` 覆盖值，数字正好对应 trait 的 5 加 39。

主题是全局的：`GlobalTheme(Arc<Theme>)` 放在 gpui 的全局存储里，`ActiveTheme` 扩展 trait 让 `cx.theme()` 在任何有 `&App` 的地方可用。换主题就是 `cx.set_global(GlobalTheme(Arc::new(theme)))`，随后需要触发重绘。

`main` 分支上未发布的两个扩展值得单独说。`ThemeExtension` 解决"建立在这个 crate 之上的 crate 不可避免地需要它从没听过的颜色"：一个扩展就是一个普通结构体，用 `derive` 以主题自身的令牌写出默认值，所以 `theme.extension::<DiffColors>()` 永远不会失败、也不需要 `Option`；值以 `TypeId` 为键，不会冲突。`Theme::from_themeable` 允许你为自己的主题类型实现 `Themeable`，然后把它解析成一个具体的 `Theme`；CHANGELOG 说有一个测试断言这次快照是无损的。

**暗色模式。** `ThemeVariant` 只有 `Dark` 和 `Light` 两个值，是主题上的一个标签。我在源码里没有找到自动跟随系统外观的代码；据我判断，切换明暗需要应用自己监听系统设置并替换全局主题。

**一个例外：编辑器不走主题。** `EditorConfig` 的默认值是硬编码的 `Rgba`：文字 `0xcccccc`、背景 `0x1e1e1e`、行号栏 `0x252525`，字体 "Monaco"，行高 20px、字号 14px、行号栏宽 50px。它不读取 `Themeable`，所以换主题时编辑器的外观不会跟着变。

## 文本、输入法与无障碍

**字体、整形、换行：全部由 GPUI 承担。** gpuikit 不加载任何字体，`assets/` 里只有图标和 `default-keymap.json`。它只决定字号、行高、字重和等宽字体名，其余交给 gpui 的文本系统（`Cargo.lock` 里能看到 GPUI 依赖的 cosmic-text 与 font-kit）。换行由 gpui 的 `WrappedLine` 完成，`InputState` 为每个逻辑行缓存 `Arc<WrappedLine>`。

**输入法。** 这是 gpuikit 做得最扎实的部分。`src/input/handler.rs` 定义了 `EntityInputHandler` trait 和实现 gpui `InputHandler` 的 `ElementInputHandler<V>`；`InputState` 实现了前者的全部八个方法，包括 `replace_and_mark_text_in_range`（输入法组合文字落点）、`marked_text_range`、`unmark_text` 与 `bounds_for_range`（输入法候选窗定位）。`Input` 元素在 `prepaint` 里调用 `window.handle_input(ElementInputHandler::new(bounds, self.input.clone()))` 把处理器挂上去，并用 2px 的下划线标出正在组合的文字。内部偏移用字节，输入法接口用 UTF-16，`InputState` 做两者换算并缓存 UTF-16 总长度。组合中的文字不进入撤销栈，只有落定的替换才记一条补丁。0.8.0 给 `InputState` 加了 `read_only`，它关闭所有用户输入路径但保留光标移动、选区和复制，并把 `replace_text_in_range` 自身作为最后一道闸门。

**编辑器没有输入法支持。** 这是读代码得出的结论：`EditorView` 通过 `on_key_down` 读 `event.keystroke.key_char` 来插入字符（`src/editor/view.rs`），整个 `src/editor/` 没有任何 `InputHandler` 的实现，也没有调用 `window.handle_input`。因此使用中文、日文等输入法在 `EditorView` 里输入是不可行的。需要输入法支持的文本编辑应当用 `Textarea`（它建立在 `InputState` 上）。

**双向文本。** `src/input/bidi.rs` 的 `detect_base_direction` 按双向算法的 P2/P3 规则，取第一个强方向字符决定段落方向（L 为 LTR，R 或 AL 为 RTL，否则默认 LTR）；`InputLineLayout` 为每一行记录方向。它只做段落级方向检测，不是完整的双向重排，重排仍由 gpui 的文本系统负责。

**emoji 与字素簇。** 输入框用 `unicode-segmentation` 处理字素边界。编辑器没有：`src/editor/tests/testing_todo.md` 是作者留下的一份测试待办，写明编辑器"currently treats each Unicode codepoint as separate"，不带表情修饰符、ZWJ 序列、组合附加符号的分组，并且列出"没有 undo/redo""没有 CRLF 行尾支持""没有 Unicode 规范化""全角字符定位可能有问题（待验证）"。这份文件没有日期，所以我回到代码核对：在 `src/editor/` 的非测试代码里搜索 undo、redo、grapheme、segmentation、CRLF，一处都没有。也就是说这几项至今仍未实现。对一个以中文为目标的编辑器来说，"全角字符定位可能有问题"这一条尤其需要自己验证。

**无障碍的实现方式。** 底层是 accesskit：gpui 从元素树构建 accesskit 节点，再由各平台适配器交给系统读屏。gpuikit 在上面加了一层约定（`src/a11y.rs`）：

- 元素实现 `traits::accessible::Accessible`，返回一个 `A11y` 值——角色、名字、描述、`toggled`、`selected`、`expanded`、取值（文本或带上下限和步长的数值）、方向、层级、集合中的位置与大小、`active_descendant`，以及对键盘焦点的决定。
- 用 `.announce(a11y)` 一次性应用。`Announce` 只为 gpui 的 `StatefulInteractiveElement` 提供 blanket 实现，而 `div` 只有调用过 `.id()` 才成为这种类型，所以"没有 id 就没有角色"由类型系统保证。
- 对 28 个角色，名字是必需的，缺了会 `debug_assert!`；对 17 个角色，必须对键盘焦点表态（接受、或带理由地拒绝），沉默同样是 `debug_assert!`。
- 键盘焦点由 `announce` 负责落实：它铸造 `FocusHandle`、把元素注册为 Tab 停靠点，并挂上 `FocusNext` / `FocusPrevious` 的监听器。角色与焦点在同一处决定，不会漂移。

Tab 键是一个容易漏掉的细节：gpui 自带 `Window::focus_next` 与 `focus_prev`，但没有绑定任何按键。gpuikit 的 `bind_focus_keys` 补上了 Tab 与 shift-tab，而且绑定不带键位上下文。

**推广进度。** 44 个公开元素模块里，只有 10 个声明了角色：button、calendar、combobox、command、dialog、field、form、select、sidebar、splitter。另外 34 个列在 `a11y::ELEMENTS_WITHOUT_A_ROLE` 里，每一条都写了它将来会报告什么、或还缺什么前提，一个测试双向检查这张表。尚未采用的有 checkbox、switch、toggle、input、textarea、table、tabs、list、context_menu、popover、toast 等常用控件。issue #229 记录了其中一部分"约定已经就绪，但它们仍然沉默"。

**gpui 侧的缺口。** 约定明确写了两种它无法表达的状态，原因都在 gpui：没有 `aria_disabled`，所以禁用的控件只能靠"不提供 Click 动作"来区分，并且被移出 Tab 顺序；没有 `aria_sort`，所以排序后的表头无法报告方向。这两项在文档里被称为"upstream asks"。

**测试方式。** 无障碍在测试里无法开启——`src/a11y.rs` 解释说 gpui 的无障碍只在平台适配器激活后才工作，而测试平台没有这一步。所以测试直接调用 gpui 自己会调用的两个 `Element` 方法（`a11y_role` 与 `write_a11y_info`），读回真实的 `accesskit::Node`。各平台（VoiceOver、NVDA、Orca）上的实际读屏效果，本地材料没有任何记录，我未能核实。

## 组件与平台能力清单

**元素模块（44 个公开模块）。** 下表按 showcase 的导航分区归类，"形态"一栏中"构建器"指 `RenderOnce`，"实体"指需要用 `cx.new` 创建并持有 `Entity`。

| 分区 | 模块 | 主要公开类型 / 函数 | 用途 | 形态 |
|---|---|---|---|---|
| Input | `button` | `button(id, label)`、`Button`、`ButtonVariant` | 按钮；`Filled` 与 `Destructive` 两种变体 | 构建器 |
| Input | `icon_button` | `icon_button(id, icon)`、`IconButton` | 图标按钮；`.box_size()` 以 rems 指定盒子尺寸，可带内部选中状态 | 构建器 |
| Input | `toggle` | `toggle(id, enabled)`、`Toggle` | 按下/未按下的切换按钮，与 `Switch` 外观不同 | 实体 |
| Input | `switch` | `switch(id, on)`、`Switch` | 布尔开关，带滑块轨道 | 实体 |
| Input | `checkbox` | `checkbox(id, checked)`、`Checkbox`、`CheckState`、`checkbox_box()` | 复选框；`CheckState` 支持三态，`CheckboxBox` 是不带行与标签的单独方框 | 实体 |
| Input | `radio_group` | `radio_group(id, options)`、`RadioGroup<T>`、`RadioOption<T>` | 单选组 | 实体 |
| Input | `toggle_group` | `toggle_group(id, options)`、`ToggleGroup<T>`、`ToggleOption<T>` | 分段选择，有单选/多选两种模式 | 实体 |
| Input | `select` | `select(id, name, options)`、`Select<T>`、`SelectState<T>`、`bind_select_keys` | 下拉单选；弹出层是私有的 `Listbox`，有完整键盘模型 | 实体 |
| Input | `combobox` | `combobox(...)`、`Combobox<T>`、`ComboboxState<T>`、`bind_combobox_keys` | 可输入过滤的组合框 | 实体 |
| Input | `slider` | `slider(id, value, range)`、`Slider` | 单值滑块，支持步长与数值显示 | 实体 |
| Input | `calendar` | `Calendar`、`CalendarEvent`、`bind_calendar_keys` | 月历，6×7 共 42 天，单选 | 实体 |
| Input | `tabs` | `tabs(id)`、`tab(id, label)`、`Tabs`、`Tab` | 标签页 | 实体 |
| Input | `text_field` | `text_field(&state, cx)`、`TextField`、`Adornment` | 单行输入框，可带前缀/后缀装饰 | 构建器 |
| Input | `textarea` | `textarea(&state, cx)`、`Textarea` | 多行输入框 | 构建器 |
| Input | `input` | `input(&state, cx)`、`text_area(&state, cx)`、`Input` | 底层文本输入元素，`TextField` 与 `Textarea` 的内核 | 手写 Element |
| Input | `field` | `field(id)`、`Field`、`LabelPosition` | 表单字段：标签、描述、错误、必填标记 | 构建器 |
| Input | `form` | `Fieldset`、`FormContext`、`WithFormContext` | 表单分组与标签关联，不做表单状态管理 | 构建器 |
| Display | `avatar` | `avatar(src)`、`Avatar` | 圆形头像，基于 gpui 的 `img` | 构建器 |
| Display | `badge` | `badge(label)`、`Badge`、`BadgeVariant` | 徽标 | 构建器 |
| Display | `alert` | `alert(message)`、`Alert`、`AlertVariant` | 提示条：info / success / warning / destructive，可关闭 | 构建器 |
| Display | `loading_indicator` | `loading_indicator()`、`LoadingIndicator`、`LoadingIndicatorVariant` | 加载指示器，七个变体，`playing(false)` 时不产生重绘 | 构建器 |
| Display | `progress` | `progress(value)`、`Progress`、`ProgressVariant` | 进度条 | 构建器 |
| Display | `tooltip` | `tooltip(text)`、`Tooltip` | 工具提示 | 构建器 |
| Display | `card` | `card()`、`Card` | 带 header / body / footer 的卡片 | 构建器 |
| Display | `aspect_ratio` | `aspect_ratio(ratio)`、`AspectRatio`、`AspectRatioPreset`、`ObjectFit` | 固定宽高比的容器 | 构建器 |
| Display | `empty` | `empty()`、`Empty` | 空状态：图标、标题、描述、动作 | 构建器 |
| Layout | `sidebar` | `sidebar(id)`、`Sidebar`、`sidebar_trigger()`、`SidebarTrigger`、`SidebarState` | 停靠在左右边缘的面板，收起时变成图标栏，窄窗口下变成抽屉 | 构建器 |
| Layout | `splitter` | `splitter(id, name, ratio)`、`Splitter` | 两个窗格之间可拖动的分隔条，比例由调用者持有 | 构建器 |
| Layout | `collapsible` | `collapsible(id)`、`Collapsible` | 可展开/折叠的区域 | 实体 |
| Layout | `accordion` | `accordion(id)`、`accordion_item()`、`Accordion`、`AccordionState`、`AccordionMode` | 手风琴，单开或多开 | 实体 |
| Layout | `scroll_area` | `scroll_area(id)`、`ScrollArea`、`ScrollDirection` | 可滚动容器，纵向/横向/双向 | 构建器 |
| Layout | `list` | `list(id, entries)`、`List`、`ListEntry` | 基于 gpui `uniform_list` 的等高列表，条目可带点击与选中样式 | 构建器 |
| Layout | `breadcrumb` | `breadcrumb(id)`、`breadcrumb_item()`、`Breadcrumb`、`BreadcrumbItem` | 面包屑导航 | 构建器 |
| Layout | `separator` | `separator()`、`vertical_separator()`、`Separator` | 分隔线 | 构建器 |
| Overlay | `dialog` | `dialog(id)`、`Dialog`、`DialogState`、`bind_dialog_keys` | 模态对话框；`.confirm(question, consequence)` 是确认框模式 | 实体 |
| Overlay | `popover` | `popover(id)`、`Popover`、`PopoverState` | 点击触发、定位在触发器旁的浮层 | 实体 |
| Overlay | `context_menu` | `context_menu(id, trigger)`、`menu_item()`、`ContextMenu`、`MenuItem`、`MenuItems` | 右键菜单；条目可以挂 gpui action，快捷键从键位表读取 | 构建器 |
| Overlay | `command` | `CommandState`、`CommandItem`、`CommandEvent`、`bind_command_keys` | 命令面板：可过滤的动作列表 | 实体 |
| Overlay | `toast` | `Toast`、`ToastManager`、`ToastExt`、`set_toast_position` | 应用内通知，全局管理器 | 实体 |
| Data | `table` | `table(id)`、`column()`、`row()`、`Table<R>`、`Column<R>`、`SortDescriptor` | 表格：排序与行选择是可选开启的属性 | 构建器 |
| Content | `typography` | `h1`–`h4`、`p`、`text`、`lead`、`small`、`Heading`、`Paragraph`、`Text` | 排版组件 | 构建器 |
| Content | `kbd` | `kbd(key)`、`kbd_combo()`、`Kbd` | 键盘快捷键标记 | 构建器 |
| Content | `label` | `label(text)`、`Label` | 字段标签 | 构建器 |

被删除的组件同样说明设计取向：`Dropdown`（与 `Select` 是同一组件的两个名字）、`InputGroup`（用三个盒子拼出一个输入框，被 `TextField` 取代）、`Skeleton`（导致整窗重绘）、`Grain`（在 1200×800 的覆盖层上要画约 6 万个四边形）、`traits::portal`（无人使用的定位数学）。 issue #226 还指出 `Command` 的测试"断言的是代码的一份重新实现，且没有任何测试按下一个键"——作者对自己组件的测试质量并不留情。

**文本输入底座（`src/input/`）。**

| 公开项 | 说明 |
|---|---|
| `InputState` | 状态实体。构造：`new_singleline`、`new_multiline`、`new`。配置：`multiline`、`read_only`、`submit_on`、`cursor_blink`、`cursor_blink_interval`。内容：`content`、`set_content`、`set_content_silent`、`insert_text`、`delete_backward`。选区：`selected_range`、`set_selected_range`、`cursor_offset`、`selected_text_range_utf16`、`marked_range`。撤销：`undo_action`、`redo_action`、`can_undo`、`can_redo`、`set_group_interval`。滚动：`at_top`、`at_bottom`、`scroll_progress`、`distance_from_top`。方向：`line_direction`、`direction_at_offset` |
| `InputStateEvent` | `Focus`、`Blur`、`TextChanged`、`Undo`、`Redo`、`Submit` |
| `SubmitOn` | `Enter`（回车发送，shift-回车换行）或 `CmdEnter` |
| `InputBindings` | 35 个 `Option<KeyBinding>` 字段，每个对应一个输入 action；`Default` 按平台给出键位，`empty()`、`merged_with_defaults()`、`into_bindings()` |
| `bind_input_keys(cx, bindings)` | 向 gpui 注册输入键位；传 `None` 用平台默认 |
| `CursorBlink` | 光标闪烁，默认 500ms |
| `EntityInputHandler`、`ElementInputHandler<V>` | gpui `InputHandler` 的实现骨架，输入法接口 |
| `TextDirection`、`detect_base_direction` | 双向文本的段落方向检测 |

撤销采用补丁而非快照：`HistoryEntry` 只记录被改动的字节范围、旧文本、新文本长度和改动前的选区，最多保留 1000 条，间隔 300ms 以内的连续编辑合并为一条。处理一个按键要经过三层：`InputBindings` 把按键映射成 action，`Input` 元素把 34 个 action 注册到它的 `Interactivity` 上，`InputState` 的对应方法执行编辑。

**编辑器（`src/editor/`，需 `editor` 特性）。**

| 公开项 | 说明 |
|---|---|
| `TextBuffer`、`GapBuffer` | 缓冲区抽象与 gap buffer 实现：`insert`、`delete_backward`、`delete_forward`、`delete_range`、`to_lines`、`cursor_to_position`、`position_to_cursor` |
| `Editor` | 数据模型与编辑操作：光标、选区、`move_*`、`page_up`/`page_down`、`select_all`、`insert_char`、`backspace`、`delete`、滚动、`highlight_line` |
| `EditorConfig`、`CursorPosition` | 硬编码的外观配置；`row` + `col` 形式的光标位置 |
| `EditorElement` | 只负责绘制的元素，不处理输入 |
| `EditorView`、`EditorBindings`、`bind_editor_keys` | 可聚焦、可输入的视图；16 个 action 及其默认键位 |
| `SyntaxHighlighter` | 基于 syntect：`highlight_block`、`highlight_line`、`resolve_language`、`detect_language`、`set_theme`、`load_theme_from_file` |
| `Language` | 只有 `PlainText`、`Rust`、`Markdown` 三个值 |
| `MetaLine`、`Selection` | 状态行：光标位置、语言、选中字符数 |

三层分工在 `view.rs` 的文档里有一句话："it is the picture, not the typewriter"——`EditorElement` 是画面，`EditorView` 才是打字机。键位到 action 的映射由应用决定，`gpuikit::init` 会安装一份平台默认。

**Markdown（`src/markdown/`）。** 公开类型见下表，流式输出的实现放在后面单独讲。

| 公开项 | 说明 |
|---|---|
| `Markdown` | 文档实体。`new` 同步做第一次解析；`set_source` 替换全文并清除选区；`append` 追加增量并保留选区；`events`、`parsed_source`、`is_parsing`；`set_preprocess_partial`；`selection`、`selected_text` |
| `MarkdownElement`、`markdown(source, cx)` | 渲染元素；便捷函数 `markdown()` 每次调用都新建一个实体 |
| `MarkdownStyle`、`TextStyle` | 排版与配色；排版比例是小三度 1.2；`soft_break_as_hard_break` 把单个换行当作硬换行 |
| `MarkdownEvent` | pulldown-cmark 事件加源文本范围 |
| `MarkdownSelection`、`SelectionPosition` | 跨块的文档级选区，位置是（run 序号, 字节偏移） |
| `SelectableText`、`RunRole` | 可选中的文本 run 及其无障碍角色 |
| `InlineStyle`、`InlinePalette`、`RichText`、`TextSpan` | 行内样式与富文本片段 |
| `parse`、`parse_with_options`、`default_options`、`has_open_code_fence` | 解析工具；默认开启 GFM 的五个选项 |
| `normalize_language`、`init_code_highlighting`、`set_code_highlight_theme`、`code_highlight_themes`、`CodeHighlightTheme` | 代码块语法高亮（需 `editor` 特性） |
| `preprocessing_available` | 当前构建是否带 `stitch` |

**平台 API。** gpuikit 自己提供的平台能力很少，它只是把 gpui 的几个服务包了一层：

| 能力 | 是否提供 | 实现 |
|---|---|---|
| 文件读写 | 提供 | `gpuikit::fs::File`、`FileHandle`，含同步与异步方法 |
| 系统文件对话框 | 提供 | `fs::dialog::prompt_for_open`、`prompt_for_save`、`open_file`、`open_files`、`save_file` 等，封装 gpui 的 `cx.prompt_for_paths` / `cx.prompt_for_new_path` |
| 剪贴板 | 转发 gpui | 输入框、编辑器、Markdown 选区直接调用 `cx.write_to_clipboard` / `cx.read_from_clipboard` |
| 打开外部链接 | 转发 gpui | Markdown 链接调用 `cx.open_url`，在系统默认浏览器打开 |
| 窗口菜单、托盘、系统通知 | 不提供 | 只有应用内的 `Toast` |
| 网络 | 不提供 | 无 HTTP 封装 |
| 传感器、支付、相机、定位 | 不提供 | 仓库中没有相关代码 |

### 图片查看、视频播放与音频

先给结论，下表五行逐项说明。

| 能力 | 是否自带 | 实现方式 |
|---|---|---|
| 图片显示 | 部分自带 | 没有独立的图片组件；`Avatar` 与 Markdown 的图片直接转发 gpui 的 `img()` |
| 看图控件（缩放/平移） | 不自带 | 仓库中没有可缩放、平移的图片查看器 |
| 视频播放 | 不自带 | `main` 上没有视频代码与音视频依赖 |
| 音频播放 | 不自带 | 同上 |
| WebView | 不自带 | 没有网页视图组件 |

**图片显示。** gpuikit 没有名为 Image 的组件。能显示图片的地方只有两处，都直接使用 GPUI 的 `img` 元素。第一处是头像：

```rust
pub fn avatar(src: impl Into<ImageSource>) -> Avatar {
    Avatar::new(src)
}
```

（`src/elements/avatar.rs`，整个模块只有 43 行，公开方法只有 `.size()`。）第二处是 Markdown 里的图片：

```rust
pub fn image(src: impl Into<SharedString>, alt: Option<&str>, _cx: &App) -> impl IntoElement {
    let _ = alt;

    let src: SharedString = src.into();
    img(src).max_w(px(600.0)).rounded(px(4.0))
}
```

（`src/markdown/elements/image.rs`，已裁去源码中的两条注释。）这个函数把宽度限制在 600px、圆角 4px，被裁掉的那两条注释说明 alt 文本的无障碍、加载与失败状态都还没有做。想在应用里显示一张图片，直接用 gpui 的 `img("path.png")` 即可，gpuikit 没有可复用的封装。

各平台差异来自 GPUI：远程图片需要应用提供 HTTP 客户端。CHANGELOG 的 Unreleased 部分记录了一个相关的修复——`Application::with_platform` 安装的是空的 `HttpClient`，指向 URL 的 `img` 什么都加载不出来，所以托管在网上的 showcase 里头像一直是个空圆圈；修复方式是 web 构建改走 `gpui_platform::application()`，它安装浏览器的 Fetch 作为客户端。同一条记录接着说，在原生环境下这个构造函数（在当前版本的 gpui 里）也不安装客户端，所以窗口里仍然画出空圆圈。

**看图控件。** 不自带。`AspectRatio` 只负责保持宽高比并裁剪，`ObjectFit` 也只是决定填充方式；没有缩放、平移、双击放大的交互。

**视频播放。** 不自带。`Cargo.toml` 与 `Cargo.lock` 里没有任何音视频库。分支列表里有一个名为 `video` 的分支，已关闭的 PR #11 标题是 "Video"（2025-12-25），说明作者试验过，但没有任何成果进入 `main`。

**音频播放。** 不自带。GPUI 本身也不提供音频；Zed 仓库里的音频 crate 属于编辑器而不是 GPUI。

**WebView。** 不自带。要做带网页内容的界面，只能自己集成（例如以子窗口或单独进程的方式），gpuikit 没有预留任何接口。

缺口怎么补：图片显示直接用 gpui 的 `img`/`svg`，足够应付常见需求；看图控件需要自己用 `canvas` 或变换实现缩放平移；视频与音频需要自行接入第三方 Rust 库，并自行解决与 gpui 事件循环、GPU 纹理上传的衔接——这部分没有任何官方指引。

## 开发体验与工具链

**前置要求。** 一张表说清：

| 项目 | 要求 | 来源 |
|---|---|---|
| Rust | 1.85；开启 `stitch` 则需 1.95。CI 实际固定在 1.98 | `README.md`、`.github/workflows/ci.yml` |
| GPUI | 应用必须自己依赖 `gpui-unofficial` 与 `gpui-platform-gpui-unofficial`，版本要与 gpuikit 匹配；gpuikit 不再导出它们 | `README.md` |
| macOS | Xcode 与命令行工具（Metal 渲染需要）；或开启 `runtime_shaders` 免除 Metal 工具链 | GPUI README、`README.md` |
| Linux | CI 安装的系统包：`clang`、`libfontconfig-dev`、`libwayland-dev`、`libxkbcommon-x11-dev`、`libx11-xcb-dev`、`libssl-dev`、`libzstd-dev`、`libvulkan1` | `.github/workflows/ci.yml` |
| Web | nightly-2026-08-30（含 `rust-src` 组件与 `wasm32-unknown-unknown` 目标）、trunk 0.21.14 | `scripts/showcase-web.sh`、`.github/workflows/pages.yml` |
| Windows | 未经 CI 验证；CI 注释写明 "nothing here targets Windows today" | `.github/workflows/ci.yml` |

**安装与创建项目。** README 的 Getting Started 如下（逐字摘自 `README.md`）：

```toml
[dependencies]
gpui = { package = "gpui-unofficial", version = "1.14" }
gpui_platform = { package = "gpui-platform-gpui-unofficial", version = "1.14", features = ["font-kit"] }
gpuikit = "0.9"
```

```rust
use gpui::Application;

fn main() {
    Application::with_platform(gpui_platform::current_platform(false))
        .with_assets(gpuikit::assets())
        .run(|cx| {
            gpuikit::init(cx);
            // ... your app
        });
}
```

这里有一处要注意的不一致：README 示例写的 GPUI 版本是 `1.14`，而 `Cargo.toml` 实际要求的是 `1.18`，`Cargo.lock` 锁定的是 `1.18.0`。示例是 0.9.0 发布时的内容，之后 `main` 分支把依赖升到了 1.18（提交 "Bump gpui to 1.18"）。三行依赖要一起改名是这个设计的一个麻烦：gpui 的包名在 crates.io 上叫 `gpui-unofficial`，所以要用 `package =` 重命名成代码里使用的 `gpui`。

一个能打开窗口的最小结构。下面是 `examples/dialog_example.rs` 的 `main` 里传给 `.run(...)` 的回调本体（已裁剪，外壳与上面的 README 示例相同）：

```rust
gpuikit::init(cx);

let bounds = Bounds::centered(None, size(px(800.), px(600.)), cx);
cx.open_window(
    WindowOptions {
        window_bounds: Some(WindowBounds::Windowed(bounds)),
        ..Default::default()
    },
    |window, cx| {
        let view = cx.new(|cx| DialogExample::new(window, cx));
        let focus_handle = view.read(cx).focus_handle.clone();
        window.focus(&focus_handle, cx);
        view
    },
)
.unwrap();

cx.activate(true);
```

这段代码做了四件事：初始化 gpuikit；算出一个居中的 800×600 窗口边界；用 `cx.open_window` 开窗，第二个闭包返回窗口的根视图；把焦点交给这个视图，否则第一次按 Tab 没有起点。

有状态的组件这样使用（同一个文件）：

```rust
let simple_dialog = cx.new(|_cx| {
    DialogState::new(
        dialog("simple-dialog")
            .title("Welcome!")
            .description("This is a simple dialog with a title and description. Press Escape or click the X button to close it. You can also click the backdrop to dismiss.")
    )
});

subscriptions.push(
    cx.subscribe(&simple_dialog, |_this, _, _event: &DialogOpened, _cx| {
        println!("Simple dialog opened");
    }),
);
```

右键菜单展示了"菜单包住已有元素"的写法，以及条目挂 gpui action 后快捷键自动从键位表读取（摘自 `examples/context_menu.rs`）：

```rust
context_menu(("row-menu", index), trigger).menu(move |menu, _window, _cx| {
    let name = name.clone();
    menu.header(name.clone())
        .item(
            menu_item("Duplicate")
                .icon(DefaultIcons::copy)
                // No .kbd() — the shortcut comes from the keymap.
                .action(Box::new(Duplicate)),
        )
        .item(menu_item("Pinned").toggled(pinned).on_click(/* ... */))
        .separator()
        .item(
            menu_item("Delete")
                .icon(DefaultIcons::trash)
                .destructive()
                .disabled(last_row)
                .on_click(/* ... */),
        )
})
```

**开发循环。** 没有热重载，也没有专门的开发服务器。查看组件的途径是 showcase：

```sh
cargo run --example showcase --features examples                     # every page, plain code fences
cargo run --example showcase --features examples,editor              # + highlighted fences, live editor buffer
cargo run --example markdown_streaming --features examples,stitch
```

（`examples/README.md`。）showcase 有 38 个页面，分成 8 个分区：Overview（Home）、Foundations（Theme、Theme Extension、Typography、Control Sizes）、Input（10 页）、Display（8 页）、Layout（7 页）、Overlay（5 页）、Data（1 页）、Content（Markdown、Editor）。每次向 `main` 推送，CI 都会把同一个二进制编译成 wasm 并部署到 <https://nate.rip/gpuikit/>，每个组件都可以用 `#table` 这样的锚点直接链接。

构建速度要有个心理准备。每个示例都是一次完整的 gpui 链接，所以它们被 `examples` 特性挡在默认构建之外；作者给出的数字是 `cargo check --all-targets --features examples,editor` "about 3 minutes cold on 4 cores"。作者还专门处理过链接器被系统杀掉的问题：8 个示例同时链接时，`ld` 持有的调试信息把内存吃光，内核杀掉其中一个，报错信息是 `ld terminated with signal 9 [Killed]`，看不出是哪个 crate。`examples/README.md` 记载"One week 里三次独立的排查都花在找一个根本不存在的类型错误上"。修复由三部分组成：`[profile.dev] debug = "line-tables-only"`、Linux 上 `-Csplit-debuginfo=unpacked`、以及示例全部加 `required-features`。

**调试与 DevTools。** 没有检查器、没有 DevTools。可用的手段是 gpui 的测试设施：`#[gpui::test]`、`TestAppContext`、`VisualTestContext`，可以在测试里开窗口、画一帧、模拟按键。0.9.0 之后，crate 里的文档示例有 37 个就是这样通过一个隐藏的 `Render` 实现真正渲染出来的。

**命令表。** gpuikit 没有 CLI 工具，没有代码生成，全部是 cargo 加少量脚本：

| 命令 | 作用 |
|---|---|
| `cargo run --example showcase --features examples` | 本地运行 showcase |
| `cargo run --example <name> --features examples` | 运行其他 7 个示例之一 |
| `scripts/showcase-web.sh serve` | 用 trunk 在 <http://127.0.0.1:8081> 起 web 版 showcase |
| `scripts/showcase-web.sh build --release` | 把 web 版构建到 `examples/showcase-web/dist/` |
| `cargo test --lib` | 运行单元测试与守卫测试（受限环境下的标准命令） |
| `scripts/run-tests.sh --lib --all-features --locked` | CI 用它，按测试框架的汇总行判断结果而不是退出码 |
| `cargo fmt --all -- --check` | 格式检查，风格版本固定为 2024 |
| `cargo check --all-targets --features examples` | 只做类型检查，不链接示例 |

**配置文件。** `Cargo.toml` 里有大量带注释的构建配置：release 开启 LTO、单 codegen unit；dev 本身 `opt-level = 0`，但 `[profile.dev.package."*"]` 设为 2，让依赖（主要是 gpui）只编译优化一次、之后只链接。`rustfmt.toml` 固定 `style_edition = "2024"`，避免改动 edition 时静默重排全部 `use`。`.cargo/config.toml` 放 Linux 的 split-debuginfo 与 wasm 的链接参数。`deny.toml` 是 cargo-deny 的规则文件。

**面向编码智能体。** 仓库没有 skills 包、没有 llms.txt、没有 AGENTS.md。唯一的智能体相关文件是 `.tasks/verify`——一个 47 行的 shell 脚本，内容只有一行 `exec cargo test --lib "$@"`，是供 "Builder supervisor" 运行的验证套件。它的注释解释了为什么不用 `--all-features`（会重新启用 `examples`，再次触发链接器内存不足）、为什么没有 clippy（当时 trunk 上有 30 个警告、0 个错误，开 `-D warnings` 会让每次构建都失败）。作为对照，GPUI Kit 提供了可以用 `npx skills add longbridge/gpui-kit` 安装的智能体技能包和 Claude Code 插件。

## 测试体系

**结构。** 仓库没有 `tests/` 目录，没有快照测试，没有端到端测试。所有测试都写在 `src/` 的各个模块里，统一用 `cargo test --lib` 运行。理由写在 `src/elements.rs` 里：集成测试意味着再多链接一次 gpui，而 `cargo test --lib` 是在受限环境下也能跑的那条命令。

我用 grep 统计 `src/` 里的测试属性：`#[test]` 与 `#[gpui::test]` 合计 751 个，其中 `#[gpui::test]` 311 个。按区域分布如下：

| 区域 | 测试属性数 | 其中 `#[gpui::test]` |
|---|---|---|
| `elements/` | 215 | 126 |
| `editor/`（需 `editor` 特性） | 138 | 3 |
| `input/` | 144 | 125 |
| `markdown/` | 115 | 55 |
| 6 个测试守卫模块 | 50 | 1 |
| `a11y.rs` | 20 | 1 |
| `theme/` | 20 | 0 |
| `selection.rs`、`date.rs`、`keymap/`、`fs.rs`、`element_id.rs`、`utils/` | 47 | 0 |

作者在 CHANGELOG 的 Unreleased 部分写道 "The crate and its 588 tests compile against it unchanged"，与我的统计口径不同（我没有运行 `cargo test`，751 包含默认不编译的编辑器测试）。请把两个数字都看作量级参考。

**测试 API。** 来自 gpui：`#[gpui::test]` 给测试函数传入 `TestAppContext`；`cx.add_empty_window()` 或 `cx.add_window_view(...)` 得到一个可以画帧的上下文；定时器走确定性的时钟，由测试手动推进。下面是 `src/elements/button.rs` 里读回无障碍节点的真实测试：

```rust
#[gpui::test]
fn a_button_announces_its_label(cx: &mut TestAppContext) {
    cx.update(crate::theme::init);
    let cx = cx.add_empty_window();

    let announced = cx.update(|window, cx| announced(button("save", "Save"), window, cx));

    assert_eq!(announced.role, Some(Role::Button));
    assert_eq!(announced.name(), Some("Save"));
}
```

三个输入框相关的测试能说明测试的细致程度（同样摘自 `button.rs`）：一个断言角色落在调用方命名的那个元素上；一个断言禁用的按钮不提供 `accesskit::Action::Click`；一个断言 `button("save", "Save").a11y().is_focusable()` 为真，而禁用后不仅 `is_focusable()` 为假，`focus_declined_because()` 还必须给出理由——"declining without a reason is how a decision becomes a way of silencing the assertion"。

**跨元素测试与覆盖率守卫。** 有些性质单个组件自己测不了，于是有两个放在 `src/elements.rs` 和 `src/elements/control_size_tests.rs` 里的测试模块。前者保证每个元素模块在 showcase 里都有一页：

```rust
#[test]
fn showcase_covers_every_element() {
    let modules = element_modules();
    let rows = coverage_rows();

    assert!(!modules.is_empty(), "no `pub mod` found in src/elements.rs");

    for module in &modules {
        assert!(
            rows.iter().any(|(name, _)| name == module),
            "`{module}` has no row in ELEMENT_COVERAGE: give it a showcase page and \
             name the page there, or record why it has none with \
             (\"{module}\", \"none: <reason>\")"
        );
    }
```

（已裁剪；后半段反向检查 `ELEMENT_COVERAGE` 不引用不存在的模块。）它在测试里读取自己的源码文件 `elements.rs` 与 `examples/showcase.rs`，所以新增一个组件却忘了写展示页会让构建失败。后者在测试窗口里画出一整行控件并逐个测量盒子高度，保证同一档的控件一样高。

**守卫测试。** 六个只在测试时编译的模块，用测试去约束那些"不是代码正确性"的事情：

| 模块 | 测试数 | 守护的规则 |
|---|---|---|
| `build_profile_guard.rs` | 9 | 三项防链接器内存不足的构建配置不被改回去；`examples/` 下没有未声明的示例文件 |
| `doctest_fence_guard.rs` | 2 | 文档示例不得使用 `ignore` 围栏；`no_run` 必须有登记的理由 |
| `undying_thread_guard.rs` | 3 | 不依赖 `smol`/`async-io`，两处定时器都走 gpui 的执行器 |
| `wasm_compat_guard.rs` | 1 | 运行时代码不在 wasm 上调用 `std::time::Instant`、`std::fs` 等"能编译但运行时出错"的 API，带逐文件的豁免清单 |
| `release_version_guard.rs` | 14 | 发布工作流计算的版本必须与 `CHANGELOG.md` 顶部的版本一致 |
| `release_input_validation.rs` | 20 | 工作流的 `run:` 脚本里不得出现 `${{ }}`，外部输入必须经 `env:` 传入并先行校验 |

发布相关的两个模块有具体的来历。0.8.0 发布时，`release.yml` 用两种方式计算版本号，结果不一致，跳过了一个版本——CHANGELOG 与 `release_version_guard.rs` 都记载了这件事：tag 里有 v0.5.1 和 v0.7.0，却没有 v0.6.0，尽管 crates.io 上存在 0.6.0。另一件事是安全方面：`release-deploy.yml` 把推送的 tag 名直接插进 shell，而那个作业持有 crates.io 的令牌（issue #186、#192）；修复后用 20 个测试守住"外部值不进脚本"这条规则，并且测试会读取 `docs` 之外的工作流目录，新增一个工作流文件而没有归类时构建会失败。

**文档示例。** 0.9.0 之前，`src/` 里有 56 个文档示例，其中 55 个标着 `ignore`，rustdoc 从不编译它们，CI 的 doctest 作业报告 "1 passed; 55 ignored" 并显示通过——而 docs.rs 上的首页 Quick Start 调用的 `Application::new()` 早已不存在。0.9.0 之后，47 个示例全部可编译，其中 42 个在真实的 gpui 应用里运行（作者数据）；为此 crate 升级到 edition 2024，因为从 2024 起 rustdoc 把一个 crate 的 doctest 合并成一个二进制，47 个示例只链接一次，CI 里耗时 2.3 秒。

**薄弱处。** 编辑器的测试是作者自己承认的短板：`src/editor/tests/testing_todo.md` 列出了断言被放宽的测试（只检查 `len > 0`、只检查 `contains('A')`）和没有实质断言的测试。issue #226 指出 `Command` 的测试验证的是代码的一份重新实现。此外没有任何测试覆盖真实的读屏软件、输入法或不同平台的实际渲染结果。

## 打包、分发与更新

**产物形态。** gpuikit 是一个库，以源码包的形式发布在 crates.io 上，没有可执行文件、没有安装包。0.9.0 的 `.crate` 包大小是 733,208 字节，其中大头是 347 个内嵌的 SVG 图标（0.7.0 时包只有 371,160 字节，0.8.0 起图标被编译进包里）。应用的二进制体积取决于 gpui 与你的代码，仓库里没有任何相关数据。

**打包、签名、公证、商店上架、自动更新：都不提供。** 仓库里没有打包脚本，没有签名或公证配置，没有商店相关材料，也没有自动更新机制。`cargo publish` 发布的只是这个库。GPUI 本身也不提供这些；分发桌面应用需要自己解决。

**交叉编译。** 仓库没有涉及。唯一的多目标构建是 Web：`scripts/showcase-web.sh` 把 nightly 固定为 2026-08-30，设置 `CARGO_UNSTABLE_BUILD_STD=std,panic_abort` 后调用 trunk；`.cargo/config.toml` 的 wasm 目标带有线程相关的链接参数（`+atomics,+bulk-memory,+mutable-globals`、`--shared-memory`、`--max-memory=1073741824` 即 1 GiB）。这些标志注释说明是"copied from gpui-unofficial's `hello_web`"。需要 nightly 的原因是 gpui 的 web 平台把后台执行器放在 web worker 上、共享一块 wasm 内存，std 必须带着原子操作重新编译；README 强调只有 Web 构建需要 nightly，原生应用用稳定版即可。

Web 版还要求跨源隔离：trunk 的本地服务发送 `Cross-Origin-Embedder-Policy: require-corp` 与 `Cross-Origin-Opener-Policy: same-origin`，这是 `SharedArrayBuffer` 与 WebGPU 的前提；GitHub Pages 发不了这些响应头，所以用 `coi-serviceworker.js` 通过 service worker 补上。

**CI。** `.github/workflows/ci.yml` 有 7 个作业加 1 个汇总门禁，工具链固定为 1.98：

| 作业 | 运行系统 | 内容 |
|---|---|---|
| style | ubuntu-latest | `cargo fmt --check`、拼写检查 typos |
| deny | ubuntu-latest | cargo-deny：公告、许可证、禁用项、来源 |
| macos | macos-latest | clippy（`--all-targets --all-features -- -D warnings`）、`scripts/run-tests.sh --lib --all-features --locked` |
| linux-checks | ubuntu-latest | clippy、`cargo hack check --each-feature`（每个特性单独编译）、`cargo doc` 且警告视为错误 |
| linux-tests | ubuntu-latest | 测试，外加 `cargo build --locked --features examples --examples` 确认每个示例都能链接 |
| doctests | ubuntu-latest | 单独运行文档示例 |
| wasm | ubuntu-latest | 用 nightly 对 crate 与 showcase 做 `cargo check`，只检查不链接 |

没有 Windows 作业，注释写得很直白："No Windows job on purpose: the hosted runners are slow enough to dominate every run, and nothing here targets Windows today." 文件开头还把 macOS 称为主要平台（"macOS is the primary platform; Linux proves consumers there build and pass"）。CI 是 2026-08-20 之后才建立的——issue #203 的标题是 "gpuikit has no CI, so GitHub reports every branch CLEAN for having no checks"。

**发布流程。** `release.yml` 由人工触发，输入是版本类型（patch / minor / major）或自定义版本号，支持空运行；它校验版本号、用 cargo-edit 改版本、打 tag、创建 release，然后调用 `release-deploy.yml` 执行 `cargo publish`。后一个工作流有三个入口（被调用、人工触发、推送匹配 `v*.*.*` 的 tag），所以两个工作流都带有版本一致性检查，`.github/scripts/verify-release-version.sh` 在发布前拒绝与 CHANGELOG 不一致的版本。作者推荐的做法是先在 PR 里准备好发布提交，再用 `custom_version` 触发。

## 性能

**没有基准数据。** 仓库里没有 benchmarks 目录，没有 criterion 依赖，CHANGELOG 与 release 说明里没有任何"每秒帧数""输入延迟""内存占用"之类的测量结果，官网也只有一个 showcase 而没有性能页面。我也没有运行任何代码，所以本文不给 gpuikit 的性能数字。

能引用的只有作者在修复问题时顺手记下的几个数字。它们都出自 `CHANGELOG.md`，由作者本人测得，没有注明测试机器，属于经验值而不是基准：

| 现象 | 修复前 | 修复后 | 说明 |
|---|---|---|---|
| showcase 的 Loading 页面重绘频率 | 约每秒 120 次 | 约每秒 39 次 | 七个指示器同开 |
| 只有一个指示器的应用（作者的估算） | 每秒 120 次 | 每秒 8 次 | 原文是 "goes from 120 to 8" |
| `Grain` 纹理覆盖层的绘制量 | 1200×800 区域约 6 万个四边形 | 组件被删除 | 只有在从不重绘的窗口上才负担得起 |
| 滑块在 32px rem 下的取值误差 | 按在轨道四分之三处得到 73.4 而不是 75 | 修正 | 滑块半径硬编码为 6px 所致 |
| doctest 的 CI 耗时 | 47 次链接 | 2.3 秒 | 升级到 edition 2024 后合并为一个二进制 |
| 冷启动类型检查（4 核） | — | 约 3 分钟 | `cargo check --all-targets --features examples,editor` |

**从架构看性能特征。** 以下是我的分析，不是测量结果。

有利的一面来自 GPUI：全部内容由 GPU 渲染，界面元素不是平台原生控件，所以不存在跨进程调用原生控件的开销；文本整形结果可以缓存；`List` 建立在 gpui 的 `uniform_list` 上，只渲染可见范围的行。gpuikit 自己也在两处做了明确的成本控制：`LoadingIndicator::playing(false)` 时订阅者数量归零，时钟完全停止；未闭合的代码块不做语法高亮。

需要留意的一面：

1. **Markdown 每帧重建整棵元素树。** `MarkdownElement::render` 先 `markdown.events.clone()`，再由 `MarkdownRenderer` 把全部事件翻译成元素（`src/markdown/mod.rs`）。没有虚拟化，也没有增量更新。据此推测，文档越长，每帧的构建成本越高，长对话界面需要把每条消息放在各自的 `Markdown` 实体里，或者外层做列表虚拟化。
2. **流式输出时的解析成本与整篇文档长度成正比。** `append` 追加文本后重新解析整篇源文本（在后台线程）。合并机制保证一次解析期间到达的多个增量只触发一次后续解析，所以快速流式输出不会排队大量解析；但单次解析的代价仍然随文档增长。
3. **`stitch` 的开销未知。** `mdstitch` 在每次解析前扫描整篇源文本以补齐未终止的语法，而它作为第三方 crate 没有给出性能数据；我的推测是它与解析同阶，但这没有经过验证。
4. **动画必须自己控制。** GPUI 的重复动画会让窗口以显示器刷新率持续重绘。gpuikit 为了规避这一点自己实现了一套时钟；应用自己写的 `Animation::new(...).repeat()` 同样会掉进这个坑。
5. **重复的 id 会让元素状态错乱。** gpui 以 id 路径存元素状态，两个同 id 的元素会共享同一个状态槽。这对性能的影响是间接的，但 `element_id.rs` 把它列为首要规则，原因是它会导致"悬停、滚动偏移、开关状态互相串"。

## 生态与社区

**官方内容。** 全部在同一个仓库里：44 个元素模块、输入底座、Markdown 渲染器、可选编辑器、347 个 Radix 图标、8 个示例、在线 showcase。没有第二方 crate，没有插件系统。

**第三方库与基于它构建的应用。** 我没有找到任何第三方库或公开产品声明使用了 gpuikit。作者自己的演示是 showcase 和 `gpuikit-demo`（后者只在 `src/lib.rs` 的一处注释里以链接形式出现，我未核实其内容）。crates.io 的下载分布也很说明问题：9 个版本累计 2,074 次，其中 0.9.0 一个版本占 1,784 次，其余 8 个版本合计 290 次。近 90 天下载 1,831 次。

**它所依托的 GPUI 社区。** gpuikit 依赖 `gpui-unofficial`，后者是 `gpui-archipelago` 这个社区组织的一部分。该组织的主页把 GPUI 的各个分支比作岛屿——"Every fork is an island. There's no mainland and no one's building one, so the islands have to find each other. Here they can."——并列出四个分支：`gpui-unofficial`（负责 crates.io 分发）、`gpui-ce`（社区版）、`Kael`、`WGPUI`（把渲染与窗口后端换成 wgpu 加 winit）。主页的状态一栏写着 "Still extremely alpha."。在 `gpui-unofficial` 这一项后面，主页原话是 "Currently needs a maintainer."；不过提交记录显示 Vanuan 有 80 次提交、iamnbutler 有 61 次、github-actions[bot] 有 31 次，实际仍有活跃的贡献者。这个 crate 累计下载 15,482 次、共 71 个版本，配套的 `gpui-platform-gpui-unofficial` 累计 12,034 次。

**文档与语言。** README、CHANGELOG、rustdoc、showcase 全部只有英文，没有中文文档。rustdoc 质量很高——多数公开项都有长篇论证性的文档注释，0.9.0 之后所有示例都可运行。docs.rs 的地址是 <https://docs.rs/gpuikit>。

**面向 AI 编码智能体的材料。** 没有 skills 包，没有 llms.txt，没有 AGENTS.md 或 CLAUDE.md。只有 `.tasks/verify` 这一个供自动化构建系统使用的验证脚本。

**社区渠道。** 仓库没有开启 Discussions，没有 wiki，README 里没有聊天群或论坛链接；issues 是唯一的交流场所，而且 30 个 open 条目里 29 个是作者自己提的，另一个是 Vanuan 的 PR。赞助信息未见。

**名称混淆。** 这是 gpuikit 在生态里最现实的问题。README 里专门加了一句 "Note, `gpuikit` is not `gpui-kit`"，并链接到 `why.md`。在 crates.io 上搜索 gpui，会同时出现 `gpui-kit`（Longbridge，累计 523,060 次下载）与 `gpuikit`（2,074 次），两者相差约 250 倍；而在 README、issue 标题和展示页的文本里，"gpuikit" 与 "gpui-kit" 的差别只是一个连字符。

## 版本演进与 API 稳定性

crates.io 上共 9 个版本。GitHub release 只有 7 个（0.1.0、0.2.0、0.6.0 没有 release，0.6.0 甚至没有 tag），所以下表把三个来源合并起来：

| 版本 | 日期 | 来源 | 要点 |
|---|---|---|---|
| 0.1.0 | 2025-11-15 | crates.io | 首发；包只有 48,734 字节 |
| 0.2.0 | 2025-12-15 | crates.io、`CHANGELOG.md` | "Initial public release with 40+ components"；引入 `Themeable`、语义颜色方法、`editor` 与 `schema` 特性 |
| 0.3.0 | 2026-04-02 | GitHub release | 跟进 gpui 的 `paint()` API 变化；此前还是 git 依赖 |
| 0.4.0 | 2026-04-05 | crates.io、`CHANGELOG.md` | 改用 crates.io 上的 `gpui-unofficial`（当时版本 0.230.2）；gpuikit 自己也发布到 crates.io |
| 0.5.0 | 2026-08-11 | 三处 | 升到 `gpui-unofficial` 1.14.2；删除 `Skeleton` 与 `Grain`。CHANGELOG 注明这一节是"Recorded retroactively" |
| 0.5.1 | 2026-08-12 | crates.io、GitHub release | `IconButton` 可配置盒子与图标尺寸 |
| 0.6.0 | 2026-08-14 | crates.io、`CHANGELOG.md` | 输入框的提交事件：`SubmitOn::Enter` / `CmdEnter`、`InputStateEvent::Submit`；修复暗色主题下输入文字不可见 |
| 0.7.0 | 2026-08-15 | 三处 | 右键菜单重写；Markdown 文本选择；`soft_break_as_hard_break` |
| 0.8.0 | 2026-09-01 | 三处 | 最大的一次：删除 `Dropdown`、`InputGroup`、`traits::portal`、`traits::visual_focus`、`KbdSize`；新增 a11y 约定、`Calendar`、`date` 模块、确认对话框、`Splitter`、`Sidebar`、`Table`、`TextField`、控件尺寸比例、`Markdown::append`、`stitch`、后台解析、代码块高亮 |
| 0.9.0 | 2026-09-04 | 三处 | 文档版本：edition 2024、全部 doctest 可编译、四个控件纳入尺寸比例、四个指示器变体改为绘制 |
| 未发布 | — | `CHANGELOG.md` | showcase 首页、`ThemeExtension`、`Theme::from_themeable`、`EditorView`、gpui 1.18 |

几处需要留意的细节：

- CHANGELOG 里 0.2.0 标注的日期是 2026-04-01，而 crates.io 的发布时间是 2025-12-15，两者不一致；CHANGELOG 也没有 0.3.0 的小节。
- 0.2.0 到 0.7.0 在 crates.io 上声明的 `rust-version` 是 1.75，0.8.0 起改为 1.85。`Cargo.toml` 的注释直言 "The declared 1.75 was never true"。
- 0.8.0 发布后作者才在 CHANGELOG 里补记了 0.5.0 的两个破坏性删除，因为它们"搭在一个不相关的 showcase PR 里就发布了"，从 0.4.x 升级的用户会遇到没有任何解释的 `unresolved import`。

**破坏性变更政策。** README 只有一句话："Pre-1.0: expect breaking changes in every release. Pin your version."。没有弃用期，没有迁移指南性质的文档——迁移信息散落在 CHANGELOG 各段里。0.8.0 的例子能说明幅度：`select()` 的签名从两个参数变成三个（多了无障碍名字），`InputGroup` 整个消失，`IconButton` 的尺寸 API 从像素改成 rems 并改名，`Theme` 结构体多了非可选字段 `controls`。

**路线图与已知缺口。** 没有正式的路线图。`docs/issues/` 下有 11 份针对 SwiftUI 词汇的提案，结构统一（它是什么、为何通过筛选、前人做法、要补的缺口、无障碍、尺寸、展示页、非目标）：TreeView、List 升级、Toolbar、SplitView、NavigationStack、Layout（`zstack()` 与 `spacer()`）、Searchable、Stepper、SecureField、ColorPicker、Gauge。它们都作为 issue #212 到 #222 开着，尚无进展。另有 2026-09-04 新开的 Date Picker（#162 之后就开着）。作者明确拒绝的 11 个组件是 HoverCard、Sheet、Drawer、Menubar、NavigationMenu、Native Select、Sonner、Carousel、Chart、Input OTP、Pagination，每条都带理由和"什么情况下重新考虑"。

仍然开着的缺陷与疑问：

| issue | 内容 |
|---|---|
| #261 | Web 构建在 macOS 浏览器上所有 cmd- 组合键失效：`wasm32-unknown-unknown` 的 `target_os` 是 `unknown`，键位在编译期按非 macOS 分支选择，影响 12 个组合键 |
| #200 | `Dialog` 不做焦点陷阱，Tab 会从模态框走到遮罩后面的页面里 |
| #202 | 依赖声明 `^1.x` 对一个"minor 版本会改 API 签名"的依赖是否合适；`Cargo.lock` 已入库，问题本身仍开着 |
| #244 | 裁剪 `docs/` 时三份文档失去了归宿、两个测试失去了守护对象 |
| #246 | 五个特性开关"四种不同性质的东西，两个以实现而非效果命名"；`schema` 特性目前什么也不派生 |
| #229 | checkbox、switch、toggle、slider 没有采用无障碍约定 |
| #225 | `Table` 的排序与选择只能用鼠标，元素不报告任何无障碍信息 |

## 与相关框架的对比

**gpuikit 与 GPUI Kit：名字相似，其余几乎都不同。**

| 维度 | gpuikit | GPUI Kit |
|---|---|---|
| 仓库 | `iamnbutler/gpuikit` | `longbridge/gpui-kit` |
| 作者 / 组织 | Nate Butler（个人） | Longbridge（公司产品团队） |
| 创建时间 | 2023-10-04 | 2024-06-13 |
| star / fork / watch | 206 / 7 / 4 | 21,322 / 1,322 / 57 |
| 贡献者 | 1 人（加大量智能体提交） | API 首页即列出 100 个账号；huacnlee 1,545 次提交、madcodelife 502 次 |
| crates.io 包 | `gpuikit`，最新 0.9.0 | `gpui-kit`、`gpui-component`、`gpui-base`，最新均为 0.11.0 |
| crates.io 累计下载 | 2,074 | `gpui-kit` 523,060；`gpui-component` 771,922；`gpui-base` 629,070 |
| 自我定位 | "A UI toolkit for gpui applications" | "a comprehensive Rust desktop application framework" |
| 结构 | 单一 crate | 三层：`gpui-kit` → `gpui-base`（无样式行为）+ `gpui-component`（样式组件）；另有 `gpui-shell` |
| 组件数量 | 44 个元素模块 | README 称 75+ |
| GPUI 来源 | `gpui-unofficial`：版本号沿用 Zed 的 release tag，每 6 小时自动检查并发布 | `gpui-pre-*`：对 Zed 某个提交的快照，由 GPUI Kit 团队固定版本；可选 `gpui-fast` |
| 图标 | Radix，347 个 | Lucide |
| 生产验证 | 无已知产品 | Longbridge Pro，README 称 "from day one" |
| 编辑器 | 可选的简单编辑器，无输入法、无撤销、三种语言 | README 称 20 万行稳定，Tree-sitter 高亮与 LSP |
| 数据表格 | 基础 `Table`，无虚拟化、无列宽调整 | README 称虚拟滚动、可调整列、数十万行 |
| 其他能力 | Markdown（含流式） | Dock 布局、HTML 渲染、图表、虚拟列表、JavaScript 扩展运行时、UI 集成测试 |
| 无障碍 | 约定已立，10/44 模块采用 | README 称 "built into the interaction layer and covered by tests" |
| 平台 | macOS、Linux、Web；Windows 未验证 | README 称 macOS、Windows、Linux 与 WebAssembly |
| 智能体技能包 | 无 | 有，可 `npx skills add` 安装 |
| 中文文档 | 无 | 有（`README.zh-CN.md`） |
| 许可证 | `MIT OR Apache-2.0` | 源码 Apache-2.0；文档另以 CC BY 4.0 提供 |

逐项说明几个关键差异。

**定位不同。** gpuikit 自称工具包（toolkit），实际上就是"一组组件加两个内容控件"；GPUI Kit 自称应用框架（framework），把行为层（`gpui-base`）与样式层（`gpui-component`）拆开，让应用可以只取行为、自建视觉系统，还附带 JavaScript 扩展运行时。两者的组件数量相差近一倍，而差距主要在"应用级"能力上：Dock、虚拟化表格、带 LSP 的编辑器、HTML 渲染、图表，这些 gpuikit 要么没有，要么明确拒绝（Chart 被列为"是渲染库，不是组件"）。

**依赖的 GPUI 发行版不同，风险形状也不同。** Longbridge 的 README 写道："`gpui-pre-*` crates are snapshots of it, published with Zed's license and notices intact"，并且 "`gpui-kit` pins the matching GPUI release"。也就是说，何时跟进上游由 Longbridge 决定。gpuikit 用的 `gpui-unofficial` 则是跟随 Zed 发布的自动化流水线，Zed 每发一个版本，它就多一个 minor 版本号；而 issue #202 的标题本身就是一个问题："Is `^1.14.2` the gpui requirement we want, for a dependency whose minor releases change API signatures?"。正文举了具体的例子：同一天四个智能体在同一份 `Cargo.toml` 下解析出了不同的版本，`#[derive(IntoElement)]` 的展开结果在 1.14 和 1.16.1 之间不同，`window.focus` 的参数个数也不一样。0.8.0 起 `Cargo.lock` 入库，CI 全部带 `--locked`，但那只是让"这个仓库自己的构建"可复现；作为库的使用者，你的 `Cargo.lock` 才决定你拿到哪个版本。

**设计取向不同。** gpuikit 的特色是"少而讲道理"：每个组件的文档都在论证为什么这样做，对无障碍、id 规则、键盘可达性有明确的约定，并且在流式 Markdown 这种细分场景上做得比 GPUI Kit 的 README 所描述的更具体。它的另一面是覆盖面窄、推广不完全（34 个模块没有无障碍角色）、编辑器只是"能显示、能输入"的程度。GPUI Kit 的特色是"全而面向产品"：从商业应用里提炼，重视大规模数据（虚拟列表、数据表格）和开发配套（集成测试、智能体技能包）。

**改名纠纷，一方说法。** 以下是 gpuikit 作者在 `why.md` 里的陈述，GPUI Kit 一方如何看待这件事，本地材料里没有记录。作者写道："I don't know why `gpui-component` decided to rename to one character difference from `gpuikit` on Sept 3rd, 2026 - `gpuikit` has been around since Oct 4, 2023"。他给出的时间线是：2023-10-04 以 vitesse 之名创建；2024-05-01 改名为 gpui-kit；2025-11-14 之前去掉连字符成为 gpuikit。结论是 "So by the time `gpui-component` reached for `gpui-kit` in Sept 2026, this project had already worn that exact name and moved on from it."。可以独立核实的事实有三点：gpuikit 仓库确实创建于 2023-10-04；crates.io 上 `gpuikit` 的首个版本发布于 2025-11-15，`gpui-kit` 的首个版本发布于 2026-09-03；`gpui-component` 这个 crates.io 包名仍然存在（最新 0.11.0），其仓库字段现在指向 `longbridge/gpui-kit`。至于改名动机，只有 gpuikit 作者一方的说法。

**与同组其他框架的横向对比。** 下表中 gpuikit 与 GPUI Kit 的数据来自本文的本地材料；iced 的数据引自本系列调研的统一采集；egui、mygo、Asuka、NSH、NSGo 的 star 数与创建时间来自各自的 `meta.json`，其余细节见各自篇章，本文未逐一核实。

| 框架 | 语言 | 渲染方式 | 原生控件 | star（2026-11-25） | 图片 | 看图控件 | 视频 | 音频 | WebView | 更新模型 |
|---|---|---|---|---|---|---|---|---|---|---|
| gpuikit | Rust | GPUI，GPU 自绘 | 否 | 206 | 转发 gpui `img` | 无 | 无 | 无 | 无 | 实体保留状态，每帧重建元素树 |
| GPUI Kit | Rust | GPUI，GPU 自绘 | 否 | 21,322 | 转发 gpui `img`，另有 avatar、carousel | 无 | 无 | 无（只有语音输入） | 实验性 | 同上 |
| GPUI | Rust | 自带渲染器，GPU | 否 | 1,692 | `img`、`svg` | 无 | 无 | 无 | 无 | 混合立即/保留模式 |
| iced | Rust | wgpu 或 tiny-skia | 否 | 32,121 | `image`、`svg` | `image::Viewer` | 无 | 无 | 无 | Elm 架构 |
| egui | Rust | glow 或 wgpu | 否 | 32,474 | 自带 | 无 | 无 | 无 | 无 | 立即模式 |
| mygo | Go | GPU 自绘 | 否 | 6,814 | 自带 | 未见 | 自带 | 自带 | 自带 | 见 [01-mygo.md](01-mygo.md) |
| Asuka | C | 平台原生控件 | 是 | 320 | 自带 | 未见 | 自带 | 自带 | 自带 | 见 [02-asuka.md](02-asuka.md) |
| NSH | Rust | 平台原生控件 | 是 | 3,400 | 自带 | 未见 | 自带 | 自带 | 自带 | 见 [07-nsh.md](07-nsh.md) |
| NSGo | Go | 引擎自带 | 见各自篇章 | 751 | 自带 | 未见 | 自带 | 自带 | 自带 | signal 与 memo |

几点说明：GPUI 的 star 数取自独立仓库 `zed-industries/gpui`（创建于 2022-06-20），GPUI 的详细情况见 [04-gpui.md](04-gpui.md)，GPUI Kit 见 [06-gpui-kit.md](06-gpui-kit.md)，Asuka 见 [02-asuka.md](02-asuka.md)，NSGo 见 [08-nsgo.md](08-nsgo.md)，egui 见 [03-egui.md](03-egui.md)。Asuka 与 NSH 的"原生控件"一栏依据它们的仓库描述（在各自平台上渲染原生控件），其渲染细节我没有核实；NSGo 的渲染后端我没有读到可靠材料。"看图控件"一栏的"未见"表示本系列调研未在对应仓库中找到交互式的缩放平移查看器，不排除存在。没有本地材料的方案（Wails、Tauri、Flutter 等）本文不做数据对比，仅从定位上说一句：它们面向的是 Web 前端或自有渲染引擎，与 gpuikit 这类"给 Rust 原生 GPU 框架补组件"的定位不同，其数据未核实。

crates.io 累计下载量可以作为一个大致的采用度参考（采集于 2026-11-25）：egui 33,189,114；iced 3,494,179；gpui-component 771,922；gpui-pre 740,453；gpui-kit 523,060；gpui-base 629,070；gpui-unofficial 15,482；gpuikit 2,074。gpuikit 比同一生态里的 gpui-component 低三个数量级。

没有跨框架的基准数据可放。GPUI Kit 的 README 宣称 "120 FPS"，但那是它自己的宣传语，没有附测试条件，本文不作为对比依据。

**怎么选。** 我的判断是：在 Rust 加 GPUI 这条路线上，对绝大多数团队，GPUI Kit 是更稳妥的默认选项——它在商业产品里用过，组件更全，有中文文档和智能体技能包，GPUI 版本由自己控制。gpuikit 值得考虑的情况是：你只需要一组轻量控件；你特别在意它的流式 Markdown（带语法补齐和跨块选择）；或者你愿意读源码、在自己 fork 上维护。它也适合当作学习材料——它的源码注释把 GPUI 的很多坑（键位优先级、元素 id、焦点与 Tab、动画重绘、wasm 上不能用哪些 std API）讲得比官方文档清楚。

## 风险、局限与适用建议

**风险清单，每条附证据。**

1. **单人维护，且高度依赖编码智能体。** 贡献者只有一个人类账号。0.8.0 的 release 说明里有 5 条 "Sweep: work the agent left uncommitted"，提交署名出现 "Tasks Builder"。`docs/component-triage.md` 自己写明，11 条拒绝裁决是 "one agent's reading of this crate, proposed and not ratified"，维护者一条都没有批准。这意味着仓库里的一部分"设计决定"并没有经过人的确认。
2. **采用度极低。** crates.io 累计下载 2,074 次，其中 0.9.0 之后的版本合计不到两千；没有任何已知的第三方库或产品。遇到问题时，能搜到的经验几乎只有仓库自身的 issue。
3. **Pre-1.0，每个版本都可能不兼容。** README 明确要求固定版本。0.8.0 一次就删除了四个公开模块并改了多个签名。
4. **依赖的 GPUI 发行版不在自己控制之下。** `gpui-unofficial` 的 minor 版本跟随 Zed 的发布，而 Zed 的 GPUI 本身是 pre-1.0、经常有破坏性变更（issue #202 记录了 API 签名在 minor 版本间变化的具体例子）。该发行版所属组织的主页写着 "Currently needs a maintainer." 和 "Still extremely alpha."。README 的依赖示例（1.14）与 `Cargo.toml`（1.18）已经不一致。
5. **名称只差一个字符。** 在 crates.io、GitHub、文档里，gpuikit 与 gpui-kit 极易混淆；搜索结果、智能体生成的代码都可能把它们搞混。
6. **文档与代码已经出现漂移。** `docs/component-triage.md` 声称由 `triage_coverage` 等三个测试模块守护，但这三个模块已随 PR #247 删除；它引用的 13 个 `docs/issues/*.md` 与 `docs/overlays.md`、`docs/menus-and-listboxes.md` 在仓库里都已不存在（issue #244）。表中标记为 Issue 的 Command 与 Combobox 其实早已发布。README 的依赖版本同样滞后。
7. **若干源码内部的不一致。** `src/keymap/extensions.rs` 导出的 `bindings!` 宏引用 `$crate::keymap_ext::bind`，而 crate 里只有 `keymap` 模块，没有 `keymap_ext`，仓库内也没有任何地方调用这个宏——据我读代码的判断，使用它会因路径不存在而无法编译（我没有编译验证）。三个 `_auto` 便捷函数使用每帧变化的自增 id，与 crate 自己的 id 规则冲突。`assets/default-keymap.json` 里 `"tab": "core:Next"` 是单冒号，与其余的 `core::` 不一致。
8. **编辑器能力很有限。** 没有输入法、没有撤销重做、没有字素簇分组、不支持 CRLF、只有三种语言、外观不走主题。`src/editor/tests/testing_todo.md` 还提示全角字符定位可能有问题。
9. **无障碍覆盖不完整，且没有实机验证。** 34/44 的模块没有角色；Dialog 没有焦点陷阱（#200）；没有任何读屏软件上的测试记录。
10. **Web 端是"能跑"而非"完善"。** 需要 nightly 与跨源隔离；macOS 浏览器上 12 个 cmd- 组合键失效（#261）；1 GiB 的 wasm 内存上限；不支持系统字体。
11. **Windows 没有验证。** CI 没有 Windows 作业，README 与 CHANGELOG 也没有任何 Windows 相关的说明。
12. **没有性能数据。** 所有性能相关的说法都是作者修 bug 时的经验值。

**适合的情况：**

- 你已经在用 GPUI，想给一个内部的、小型的、以文本为主的桌面工具配一套外观统一的控件。
- 产品是聊天客户端、文档阅读器或智能体面板，需要渲染流式到达的 Markdown，并且愿意接受"不支持数学公式、定义列表"的限制。
- 你能够把 gpuikit 的版本固定下来，并在它或 `gpui-unofficial` 变动时自己修改代码，或者干脆 fork。
- 主要平台是 macOS 或 Linux；Web 只是演示用途。
- 你把读它的源码当作学习 GPUI 的方式。

**不适合的情况：**

- 需要长期稳定、有支持承诺的商业产品。
- 需要视频、音频、WebView、图表、树形视图、虚拟化表格、Dock 布局。
- 需要代码编辑器具备输入法、撤销、多语言支持。
- 主要平台是 Windows，或者需要移动端。
- 无障碍是合规要求。
- 团队里没有人愿意维护 Rust 依赖。

**选型建议。** 先问自己是否已经选定 GPUI。如果没有，把 GPUI 的 pre-1.0 状态和文档匮乏一起算进成本里，并与 [03-egui.md](03-egui.md) 的 egui、[04-gpui.md](04-gpui.md) 之外的 iced 等成熟方案比较。如果已经选定 GPUI，那么在 gpuikit 与 GPUI Kit 之间，我的建议是以 GPUI Kit 为默认，除非你的需求恰好落在 gpuikit 做得更好的那几点上。如果决定采用 gpuikit：在 `Cargo.toml` 里把 `gpuikit`、`gpui-unofficial`、`gpui-platform-gpui-unofficial` 三个版本都固定并提交 `Cargo.lock`；只使用需要 id 参数的构造函数，不要用 `switch_auto`、`slider_auto`、`toggle_auto`；不要使用 `bindings!` 宏；文本编辑用 `Textarea` 而不是 `EditorView`；不要在 `render` 里调用 `markdown()` 便捷函数，而是持有 `Entity<Markdown>`；自己给 Dialog 补焦点陷阱，给常用控件补无障碍信息前先确认它是否已声明角色。

## 参考资料与核实说明

**数据采集时间：** 2026-11-25。

**本地材料（相对各自仓库根目录的路径）：**

- 仓库克隆 `clone-gpuikit`（`main` 分支，提交 03006cf）：`README.md`、`why.md`、`CHANGELOG.md`、`Cargo.toml`、`Cargo.lock`、`build.rs`、`rustfmt.toml`、`_typos.toml`、`.cargo/config.toml`、`.tasks/verify`、`.gitignore`；`docs/component-triage.md`、`docs/issues/` 下 11 个文件；`examples/README.md` 与 `examples/` 下的 `showcase.rs`、`markdown_streaming.rs`、`markdown_selection.rs`、`context_menu.rs`、`dialog_example.rs`、`popover_demo.rs`、`tasks.rs`、`input/sandbox.rs`、`showcase-web/{Trunk.toml,index.html,coi-serviceworker.js}`；`scripts/showcase-web.sh`、`scripts/run-tests.sh`；`.github/workflows/` 下 4 个工作流；`assets/default-keymap.json`、`assets/icons/radix/`；`src/` 下全部源码，重点读了 `lib.rs`、`a11y.rs`、`element_id.rs`、`selection.rs`、`keymap/`、`theme/`、`traits/`、`input/`、`editor/`、`markdown/`、`elements.rs` 与 `elements/` 各模块。
- GitHub API 数据 `gpuikit/`：`meta.json`、`releases.json`、`tags.json`、`commits.json`、`contributors.json`、`languages.json`、`tree.json`。
- crates.io 数据 `registries/`：`gpuikit.json`、`gpui-unofficial.json`、`gpui-platform-gpui-unofficial.json`、`gpui-pre.json`、`gpui-kit.json`、`gpui-component.json`、`gpui-base.json`、`gpui.json`。
- 对照材料：`clone-gpui-kit/README.md`；`gpui-zed/files/crates_gpui_README.md`；以及 mygo、asuka、egui、nsh、nsgo-dev、iced、gpui-kit 的 `meta.json` 与 releases 数据。
- 调研规范与媒体事实清单：`COMMON_BRIEF.md`、`MEDIA_FACTS.md`。

**通过 `gh api` 读取（2026-11-25）：** `users/iamnbutler`；`repos/iamnbutler/gpui-unofficial`（重定向到 `gpui-archipelago/gpui-unofficial`）及其 README；`orgs/gpui-archipelago`、该组织的仓库列表与 profile README；`gpui-unofficial` 的贡献者与 open issue；`gpuikit` 的 branches、全部 issue 与 PR（3 页共 274 条）、open issue 清单（30 条），以及 issue #59、#202、#246、#261 的正文。

**通过网页读取：** <https://nate.rip/gpuikit/>（只读到应用外壳）；<https://crates.io/api/v1/crates/mdstitch>。

**搜索（结果摘要，未逐条核实）：** 搜索结果摘要显示 gpuikit 被收录在 Context7（context7.com/iamnbutler/gpuikit）与 Trendshift（trendshift.io/repositories/141388）；摘要中另有一些说法与本地材料不符（例如称 gpuikit 要求 Rust 1.95 以上），本文未采用。来源链接：<https://github.com/iamnbutler/gpuikit>、<https://gpui.rs>、<https://context7.com/iamnbutler/gpuikit>、<https://trendshift.io/repositories/141388>、<https://github.com/gpui-archipelago>、<https://github.com/gpui-archipelago/gpui-unofficial>、<https://crates.io/crates/gpui-unofficial>。

**未能核实 / 存疑事项：**

1. **所有测试与构建数字都没有复现。** 按安全规则我没有在克隆目录里运行 cargo。751 个测试属性、50,381 行源码等都是 grep 与 `wc` 的结果；"588 tests""3 分钟""2.3 秒"等是作者的说法。
2. **测试数量口径不一。** 作者说 588，我的 grep 是 751（含默认不编译的编辑器测试 138 个）。两者差多少、为什么差，未能确认。
3. **mdstitch 的数据经网页抓取工具转述**，不是本地 JSON：crates.io 上最新 0.1.3（2026-09-18），`rust_version` 1.95.0，Apache-2.0，仓库 `df49b9cd/mdstitch`，发布者 login 为 `df49b9cd`。`Cargo.lock` 锁定的是 0.1.0。它不是 gpuikit 作者自己的 crate；我没有读它的源码，所以 `stitch` 具体补齐哪些语法、性能如何，本文没有依据。
4. **`bindings!` 宏是否真的无法编译**，是我根据路径不存在得出的推断。
5. **各平台实际表现**（Windows、Linux 桌面、真实浏览器、读屏软件、输入法）都没有实测。Linux 的图形后端为 Vulkan 是根据 CI 安装的包推测的；Windows 的图形后端未能核实。
6. **官网内容无法核实。** 页面是一个 WebGPU 应用的外壳，抓取工具只能读到 "Preparing the showcase…" 与三个链接。
7. **作者的职业背景**只能确认 GitHub 资料里的 `@githubnext` 字样。
8. **`0.9.0` 的下载量异常集中**（2,074 次里占 1,784 次）。原因未知，可能是自动化构建所致，我没有证据。
9. **`gpuikit-demo` 仓库**只在注释里出现，未核实。
10. **`testing_todo.md` 的日期未知。** 我核对了它列出的缺失功能（撤销、字素簇、CRLF、规范化）在当前代码里确实没有实现；它点名的若干测试在当前的 `tests/emoji.rs` 里已不存在。
11. **MEDIA_FACTS.md 的一处计数与我的统计不同**：它写 `src/elements/` 下有 49 个文件，实际是 46 个（44 个公开模块、1 个内部模块 `listbox`、1 个测试文件）。媒体能力的结论（无看图控件、无视频、无音频、无 WebView）与我的核实一致。
12. **简报与原始材料的出入**，已在上文相应位置说明，汇总如下：`gpui-unofficial` 现属 `gpui-archipelago` 组织而非个人账号，发布是全自动的，提交最多的是 Vanuan；README 示例的 GPUI 版本（1.14）与 `Cargo.toml`（1.18）不一致；"最近推送 2026-10-29"来自非 `main` 分支，`main` 的最后提交是 2026-09-09；crates.io 有 9 个版本而 GitHub release 只有 7 个、tag 有 8 个。
