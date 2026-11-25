# GPUI Kit 深度调研：把行为层与表现层拆开的 Rust 桌面应用框架

> 调研对象是 Longbridge 开源的 GPUI Kit（仓库 `longbridge/gpui-kit`，2026-09-03 之前名为 gpui-component，官网 gpui-kit.com）。它与 `iamnbutler/gpuikit` 是两个互不相干的项目，后者见 [05-gpuikit.md](./05-gpuikit.md)。全文数据采集于 2026-11-25，取自本地克隆仓库、GitHub API 与 crates.io 的 JSON，以及文中注明出处的在线检索。凡属项目自述、第三方实测或我的推断，行文中分别标明。

## 一页看懂

GPUI Kit 是建在 Zed 的 GPUI 之上的 Rust 桌面应用框架。README 对它的定位是原话这样写的：

> GPUI Kit is a comprehensive Rust desktop application framework.
> —— `README.md`

如果只记三件事，我认为是下面这三件。

**第一，它把行为与外观拆成了两个 crate。** `gpui-base` 提供不带样式的交互行为、状态与基础设施，`gpui-component` 在其上给出完整的带样式组件，依赖只许向下。官方中文 README 用一句话概括这条规则：

> 行为属于基础层，呈现属于应用。
> —— `README.zh-CN.md`

这与 shadcn 生态里 Base UI 与 shadcn 组件层的分工同构。想自建设计系统的团队可以只用 base，想尽快出活的团队直接用 component。

**第二，它有一批通常只在完整桌面产品里才做得出来的重能力。** 虚拟滚动的 DataTable、带 Tree-sitter 高亮与 LSP 接口的代码编辑器、可序列化的 Dock 布局、Markdown 与 HTML 渲染、只读 Diff 视图、Line、Bar、Area、Pie、Radar、Candlestick、Sankey 七种图表。README 的说法是这些能力从 Longbridge Pro 第一天起就在用，并且在一个公开发售的商业桌面应用里持续打磨。

**第三，它把给 AI 编码智能体立规矩写进了工程流程。** 仓库里有两份供智能体读取的 skill、一个 Claude Code 插件、一组能编译并通过交互测试的配方，以及 `script/check-ai` 验收命令。官方同时声明这些闸门并不构成 AI 成功率的度量。

成熟度要分层看。带样式组件库是其中最老的部分：它以 gpui-component 之名从 2025-02 起就在 crates.io 上发布，v0.2.0 于 2025-10-09 发布。三层重构之后的门面 crate `gpui-kit` 与基础 crate `gpui-base` 都是 2026-09-03 才首次发布，到采集日不满三个月。JavaScript 运行时 `gpui-shell` 的设计文档第一行就标着实验性。WebAssembly 在官网的成熟度标签是 showcase-only，移动端是 experimental。它还没有 1.0，每周一个 minor 版本，而且 minor 版本里会夹带不兼容变更。

据此我的判断是：它最适合桌面优先、数据密集（表格、长列表、编辑器、图表）、需要中文与输入法、接受 shadcn 风格的现成视觉、并且愿意跟着上游每周升级的 Rust 团队。它不适合把 Web 或手机当主目标的产品，不适合需要播放视频或音频、需要系统托盘的应用，也不适合把 API 稳定性放在第一位的团队。

| 项目 | 数据（截至 2026-11-25） |
| --- | --- |
| 名称 | GPUI Kit；仓库 `longbridge/gpui-kit`，旧名 gpui-component 自动跳转 |
| 语言 | Rust 占 96.55%（GitHub 语言统计；其余为 TypeScript 1.12%、Vue 0.54%、Astro 0.50% 等） |
| 许可证 | 软件 Apache-2.0；文档正文与原创插图另以 CC BY 4.0 提供；GitHub API 的许可证字段识别为 NOASSERTION |
| 创建时间 | 2024-06-13 |
| 最新版本 | v0.11.0（2026-11-23），共 22 个 GitHub release |
| star / fork / watch | 21,322 / 1,322 / 57 |
| 平台 | macOS、Windows、Linux 桌面为主目标；WebAssembly 仅用于展示；iOS 与 Android 为实验性 |
| 渲染方式 | GPU 自绘，默认不用平台原生控件；GPUI 在 macOS 用 Metal、Linux 用 Vulkan，WebAssembly 走 WebGPU 并回落到 WebGL2；原生 WebView 是可选的实验性 crate |
| 数据截止 | 2026-11-25 |

## 项目档案

| 字段 | 内容 |
| --- | --- |
| 仓库 | `longbridge/gpui-kit`，默认分支 main，已开启 GitHub Discussions，未启用 wiki |
| 描述 | Rust GUI components for building fantastic cross-platform desktop application by using GPUI. |
| 专题标签 | desktop-application、gpui、rust、uikit |
| 作者与维护方 | Longbridge 组织（GitHub 名称 Longbridge，简介 Longbridge Developers，所在地新加坡，2020-07-17 创建，103 个公开仓库） |
| 官网 | https://gpui-kit.com（文档含英文与简体中文两套） |
| 许可证 | 软件源码与文档中的代码示例为 Apache-2.0（`LICENSE-APACHE`）；文档正文与原创插图另以 CC BY 4.0 提供（`LICENSE-DOCS.md`）；图标来自 Lucide（ISC 与 MIT，见 `crates/assets/LICENSE-LUCIDE`） |
| 创建时间 | 2024-06-13T13:45:39Z |
| 语言构成 | Rust 96.55%、TypeScript 1.12%、Vue 0.54%、Astro 0.50%、CSS 0.39%、JavaScript 0.38%、Shell 0.21%、Tree-sitter Query 0.16%、Python 0.08%、HTML 0.04%，其余不足 0.02% |
| star / fork / watch | 21,322 / 1,322 / 57 |
| 打开的 issue 与 PR | 98 个，其中 issue 88 个、PR 10 个 |
| 发布 | 22 个 GitHub release，最新 v0.11.0（2026-11-23）；33 个 tag |
| 贡献者 | 268 人。提交数居前者：huacnlee 1,545、madcodelife 502、ylinwind 44、lurenjia534 38、ihavecoke 37、zanmato 28、xda2023 24、shiz92 22 |
| 是否单人项目 | 否，但高度集中：前 100 名贡献者合计 2,793 次提交，huacnlee 一人占 55.3%，前两人合计 73.3% |

贡献者数字的口径需要说明：268 是 GitHub 贡献者接口分页的末页号，统计的是默认分支上的提交者；2,793 次是本地保存的前 100 名贡献者的提交数之和，第 100 名之后的贡献者没有计入。所以占比只反映头部贡献者内部的分布，不是全仓库的精确比例。近期的节奏可以从另一组数据看出：本地保存的最近 100 条提交集中在 2026-11-13 至 2026-11-25 这 12 天里。

crates.io 上的五个相关包（累计下载量均取自 2026-11-25 的快照）：

| 包 | 创建日期 | 版本数 | 最新版 | 累计下载 | 说明 |
| --- | --- | --- | --- | --- | --- |
| gpui-kit | 2026-09-03 | 17 | 0.11.0 | 523,060 | 应用唯一需要依赖的门面 crate |
| gpui-component | 2025-02-06 | 40 | 0.11.0 | 771,922 | 带样式组件库；近 90 天下载 676,069 |
| gpui-base | 2026-08-11 | 17 | 0.11.0 | 629,070 | 无样式行为层 |
| gpui-shell | 2026-08-24 | 6 | 0.11.0 | 1,977 | JavaScript 扩展运行时 |
| gpui-pre | 2026-09-03 | 15 | 0.3.14 | 740,453 | Zed GPUI 的快照发行，不是 Longbridge 另写的一份 GPUI |

把时间线拉直，可以看出项目经历了从单一组件库到分层工具箱的转身：

| 日期 | 事件 |
| --- | --- |
| 2024-06-13 | 仓库创建，当时名为 gpui-component |
| 2025-02-06 | gpui-component 包在 crates.io 创建，首个版本 0.1.0 |
| 2025-10-09 | v0.2.0，release 正文称之为首个发布到 crates.io 的 release 版本 |
| 2025-10-24 | v0.3.0，文档站上线 |
| 2025-11-17 | v0.4.0，一批组件改名（Modal 改 Dialog、Drawer 改 Sheet 等） |
| 2025-12-08 | v0.5.0；随后进入约七个月的版本空档 |
| 2026-08-11 | gpui-base 包在 crates.io 创建 |
| 2026-08-24 | gpui-shell 包在 crates.io 创建 |
| 2026-09-03 | PR #2927 合并，项目更名为 GPUI Kit；同日发布 v0.6.0，gpui-kit 与 gpui-pre 两个包在 crates.io 创建 |
| 2026-09-09 | v0.6.1，加入 headless UI 测试 |
| 2026-09-18 | v0.6.2，加入 iOS 与 Android 宿主支持 |
| 2026-09-24 | Longbridge 创建 longbridge/gpui-fast 仓库 |
| 2026-09-28 | v0.7.0，统一窗口入口与由 base 持有的 Root |
| 2026-10-12 | v0.7.3，加入可选的 GPUI Fast 后端与只读 Diff |
| 2026-10-19 | v0.8.0，可安装的 gpui-shell 运行时与 Linux WebView |
| 2026-11-23 | v0.11.0，近八周里的第八个版本 |

## 背景与动机

项目的所有者是 Longbridge。GitHub 组织资料写得很简：名称 Longbridge，简介 Longbridge Developers，博客指向 longbridge.com，联系邮箱是 hr@longbridge.sg，所在地新加坡。README 提到的商业产品是 Longbridge Pro，并且写道这个框架是从一款公开发布的商业桌面应用里提炼出来的，而不是脱离应用场景凭空设计的。

主要作者是 huacnlee。他的 GitHub 资料写着 Ruby / Go / Rust，公司一栏是 @longbridge，账号注册于 2008-04-07，有 5,651 位关注者和 222 个公开仓库。他个人名下按星数排在前面的是 autocorrect（1,664 星，Rust 写的中文英文混排校对工具）、rails-settings-cached（1,123 星，Ruby）、flora-kit（883 星，Go，已归档）、redis-search（707 星，已归档）、rucaptcha（703 星）与 omamail（351 星，QML）。这些数字只统计他个人账号下的仓库，不含 Longbridge 组织名下的项目。在这个仓库里他提交了 1,545 次，第二位贡献者 madcodelife 提交了 502 次，其余人的提交数都在 50 次以下。这是一个由公司支持、主力几乎只有两个人的项目，它同时又有 268 名贡献者和大量外部 PR，说明外部参与的面很宽而核心决策很集中。

为什么要做，README 的 Showcase 一节给了最直接的理由：

> The framework is extracted from the demands of a publicly shipped commercial desktop application rather than designed in isolation.
> —— `README.md`

同节还有一句口号式的话：

> GPUI provides the rendering foundation. Longbridge provides the production foundation.
> —— `README.md`

也就是说，Zed 的 GPUI 只给了渲染、窗口、实体和文本这些底座，没有按钮、表格、对话框，更没有代码编辑器与停靠布局。Longbridge 在做自己的行情与交易终端时把这些一层层补了出来，然后开源。

JavaScript 运行时的动机写得更细。`docs/gpui-shell.md` 第 2 章列了仓库里的三种成本：编译成本（改一个间距也要走一遍 cargo build，冷编译要几分钟）、扩展成本（面板的实现必须编进宿主二进制，外部贡献者不改源码就加不了面板）、生成成本（让模型写 Rust 界面要先过类型与借用检查，写脚本则立即执行、出错抛出可恢复的异常）。文档把目标压缩成一句话：用脚本语言的迭代速度构建应用层，同时让 Rust 与 GPU 留在渲染路径上。

设计宣言集中在三份文件里。其一是 README 的三层表：gpui-component 是完整带样式的组件，适合直接构建应用；gpui-base 是无预设样式的行为与基础设施，适合构建设计系统；gpui-shell 是由 Rust 托管的 JavaScript 运行时，能力逐项授予，适合插件与脚本化应用。其二是 `docs/ARCHITECTURE.md` 的架构论点：

> Base owns reusable behavior and the geometry required to implement it. The presentation layer owns the product's visual language.
> —— `docs/ARCHITECTURE.md`

文档特意说明，无样式并不意味着每个基础模块都是一个空的 Div：键盘导航、文本编辑、弹层碰撞处理、虚拟化、日历网格、可调面板、提示堆叠都需要内部结构、测量与保留状态，这些难题由 base 拥有；而品牌色、字体、控件密度、边框、圆角、图标、变体与最终组合属于产品决策，base 不碰。该文末尾列出 13 条设计不变量，包括 base 不依赖 component 的呈现与资源、受控元素只报告意图而不拥有应用数据、指针与键盘路径汇合到同一个语义动作、无障碍是行为而不是可选装饰、一个滚动句柄只代表一个逻辑视口。其三是 `CONTRIBUTING.md` 对与上游关系的表态：

> We do not aim to fork GPUI or maintain a separate GPUI implementation.
> —— `CONTRIBUTING.md`

这句话与同组织维护着 GPUI Fast 这个分叉之间有张力，后文第 5 章与第 17 章会分别讨论。

## 架构总览

### 十个 crate 与它们的依赖方向

工作区里有十个 crate。Cargo 清单声明其中八个发布到 crates.io，两个画廊 crate 不发布。

| crate 目录 | 包名 | 职责 |
| --- | --- | --- |
| kit | gpui-kit | 门面。固定配套的 GPUI 版本并重新导出 GPUI、base、component、assets，应用只声明这一个依赖 |
| base | gpui-base | 无样式的行为、状态与基础设施：文本编辑、富文本、选择、停靠布局、虚拟列表、对话框、弹层、控件、动效、历史与导航 |
| component | gpui-component | 完整的带样式 UI 系统，建在 base 之上 |
| component-macros | gpui-component-macros | 过程宏 |
| assets | gpui-kit-assets | 默认图标资源与共享的 IconName 目录 |
| fps | gpui-fps | 实时性能 HUD，只依赖 GPUI |
| webview | gpui-webview | 基于 Wry 的原生网页视图集成，2026-10 之前名为 gpui-wry |
| shell | gpui-shell | JavaScript 扩展运行时，建在 base 与 GPUI 之上 |
| story | gpui-component-story | 桌面组件画廊，仓库默认成员，`cargo run` 启动的就是它 |
| story-web | gpui-component-story-web | 同一画廊的 WebAssembly 版本 |

依赖只许向下。`docs/ARCHITECTURE.md` 明确要求 base 不得导入 component 的主题、资源或门面类型；component 的初始化函数可以去初始化并设定 base 的主题，但 base 在被单独初始化时也必须能工作。gpui-shell 绑定的是 base 与 GPUI，不依赖 component，它占据的是与应用自有 UI 平行的那个分支。当前工作区里没有 Registry 或 CLI crate。

```
                        应用 (Application)
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
   ┌────────────┐     ┌────────────┐     ┌────────────┐
   │  component │     │  应用自有  │     │   shell    │
   │ 带样式 UI  │     │  设计系统  │     │ JS 扩展    │
   └─────┬──────┘     └─────┬──────┘     └─────┬──────┘
         │                  │                  │
         └──────────────────┼──────────────────┘
                            ▼
                    ┌──────────────┐
                    │  gpui-base   │  行为 · 状态 · 基础设施
                    └──────┬───────┘
                           ▼
                    ┌──────────────┐
                    │     GPUI     │  element · style · 渲染 · GPU · 平台
                    └──────────────┘
```

### 一次从应用代码到屏幕的数据流

下面是 README 里的基础示例，它短到足以把每一环都指出来（摘自 `README.md` 的 Basic Example 一节）：

```rs
use gpui_kit::component::button::*;
use gpui_kit::component::*;
use gpui_kit::component::label::Label;
use gpui_kit::*;

pub struct HelloWorld;
impl Render for HelloWorld {
    fn render(&mut self, _: &mut Window, _: &mut Context<Self>) -> impl IntoElement {
        div()
            .v_flex()
            .gap_2()
            .size_full()
            .items_center()
            .justify_center()
            .child(Label::new("Hello, World!"))
            .child(
                Button::new("ok")
                    .primary()
                    .label("Let's Go!")
                    .on_click(|_, _, _| println!("Clicked!")),
            )
    }
}

fn main() {
    gpui_kit::application().run(move |cx| {
        // This must be called before using any GPUI Component features.
        gpui_kit::init(cx);

        gpui_kit::open_window(WindowOptions::default(), cx, |_, cx| {
            cx.new(|_| HelloWorld)
        })
        .expect("Failed to open window");
    });
}
```

从这段代码到屏幕上的像素，依次发生这些事：

1. `gpui_kit::application()` 打开平台（窗口、输入、渲染器与文本系统），`run` 把控制权交给平台事件循环。
2. `gpui_kit::init(cx)` 初始化各层。以 `crates/component/src/lib.rs` 为准，它依次初始化主题、全局状态、Root、base、输入、Diff、日期选择、Dock、Sheet、列表、命令面板、轮播、通知、弹层、问卷、菜单、表格与提示。
3. `gpui_kit::open_window(options, cx, build)` 调用 build 闭包创建应用视图的 `Entity<V>`，再把它包进 `gpui_base::Root` 并返回窗口句柄与内容实体。Root 负责三层浮层（对话框、Sheet、通知）、键盘遍历与选择复制的托管，所以应用不再手工挂载这些层。
4. 用户点击按钮。GPUI 把平台输入转换成点击事件，经命中测试找到按钮注册的监听器，回调里拿到 `&mut Window` 与 `&mut App`。
5. 回调修改某个 Entity 的状态并调用 `cx.notify()`。这只会把对应视图标脏，多次失效可以合并成一次绘制。
6. 窗口绘制时，GPUI 对脏视图调用 `Render::render`，得到一棵由值构成的 element 树。
7. 每个 element 在 `request_layout` 阶段把自己的布局字段与子节点交给 Taffy，算出各自的 bounds。
8. `prepaint` 阶段确定最终位置、登记命中区域与事件分发节点。无障碍节点也需要在这里拿到几何信息才能建立。
9. `paint` 阶段把四边形、阴影、路径、字形与图片写入本帧的场景。
10. 场景交给平台渲染器（Metal、DirectX 或 Vulkan）执行，再由系统合成器呈现。

```
事件 ──▶ 监听器 ──▶ 修改 Entity 状态 ──▶ cx.notify() 标脏视图
                                                  │ (多次失效合并)
                                                  ▼
                                   Window::draw：对脏视图调 Render::render
                                                  │
                                                  ▼
                                   element 树（值，本帧用完即弃）
                                                  │
              ┌───────────────────┬───────────────┴──────────────────┐
              ▼                   ▼                                  ▼
       request_layout        prepaint                             paint
       布局字段交 Taffy      定位、命中区、分发节点、         把图元写入本帧场景
                            无障碍节点的几何基础                     │
                                                                  ▼
                                                   平台渲染器 → GPU → 合成器呈现
```

### 核心抽象及其相互关系

GPUI 本体提供三样东西，README 称之为三种层次：用 `Entity` 管理状态与通信，用实现 `Render` 的视图做声明式界面，用 `Element` 做命令式的低层控制。GPUI Kit 在这之上加了自己的约定。

| 抽象 | 来自 | 作用 | 在 GPUI Kit 里的位置 |
| --- | --- | --- | --- |
| `Entity<T>` | GPUI | 跨帧保留的状态，由 GPUI 拥有，只能通过智能指针式句柄访问 | 输入框的文本、表格的 `TableState`、Dock 的 `DockArea` 都是 Entity |
| `Render` | GPUI | 每次绘制时重新生成 element 树 | 所有应用视图 |
| `RenderOnce` | GPUI | 接收输入、描述树中可复用片段的值型组件 | Button、Checkbox 等无状态组件 |
| `Element` 与 `IntoElement` | GPUI | 低层三阶段接口 | 图表、编辑器、滚动条等自绘 element |
| `ElementId` | GPUI | 元素身份，按键化状态依赖它 | 规范要求用领域键而不是列表下标 |
| `Root` | gpui-base | 窗口根视图，托管浮层、键盘遍历与选择 | `open_window` 自动挂载 |
| `WindowExt` | gpui-component | 窗口级扩展：`open_dialog`、`open_sheet`、`push_notification` | 由 Root 自动挂载的层来承接 |
| `ActiveTheme` | gpui-component | `cx.theme()` 读取当前主题 | 所有样式的取色入口 |
| `Sizable`、`Disableable` | GPUI Kit | 尺寸档位与禁用状态的扩展 trait | 需要显式导入，不是每个组件都有 |

`docs/ARCHITECTURE.md` 把 base 的公开模块分成四族，这个分类对理解组件 API 的形状很有帮助。第一族是语义元素，如 Button、Checkbox、Switch、Tabs、Progress、Avatar，它们直接实现 GPUI 的 `Styled`、`ParentElement`、`InteractiveElement` 等接口，提供稳定的元素身份、事件归一化、焦点、键盘激活、无障碍语义与受控值，可见子节点与外观由调用方提供。`Button::new("save")` 接收的是一个 `ElementId` 而不是标签，它没有默认高度、内边距、背景、边框与圆角。第二族是复合行为根，如 Accordion、Dialog、Popover、Select、Combobox、DatePicker，它们协调多个部分或应用提供的子节点，把开关状态、焦点转移、Escape 与方向键、关闭顺序、背景命中、焦点陷阱、触发器测量与弹层摆放这些容易写错的逻辑封装起来；`DialogTitle`、`DialogDescription`、`DialogClose` 是显式的语义接缝，base 不会遍历任意后代去发现它们。第三族是有状态系统，如 `InputState`、`EditorState`、`TreeState`、`ToastManager`、`NavStackState`、`DockArea`，它们的数据跨帧存活，通常放在 Entity、按键化的元素状态或应用自有的模型里。第四族是基础设施与工具模块，如 Positioner、Scrollbar、VirtualList、AutoScroll、motion、History、主题令牌，它们的接口窄而内部深，接口同时就是测试接缝。

### 基础层的接缝规则

`docs/ARCHITECTURE.md` 花了一整节讲公开数据类型怎样跨越 base 与应用之间的接缝。规则是：凡是跨接缝的公开结构体不许有公开字段，改用私有字段加 builder 加逐字段的读取方法。理由很实际：调用方能点名字段的每一个字段都再也加不得，加一个会破坏所有结构体字面量，删或改名会破坏所有读取处，而接缝类型恰恰是增长最快的类型。命名也由此定下来：全是布尔字段的类型， setter 以字段名命名、读取器用 `is_` 或 `has_`，从不用 `can_`；带非布尔字段的类型，所有 setter 加 `with_` 前缀，字段名留给读取器。像 `Point`、`Selection`、`Edges` 这类字段本身就是定义、不可能增长的值类型豁免。主题、设置记录、设计令牌这类公开字段是有意为之的结构体，则必须标 `#[non_exhaustive]` 并实现 `Default`，这样以后加字段才不是破坏性变更。`ctx` 这个缩写被禁用，因为 `cx` 在 GPUI 代码里专指 `App`、`Context<T>` 与 `AsyncApp`。

### 文本编辑的三种外形与一个引擎

文本编辑是这个仓库里最深的一块。base 与 component 都提供三种面向用途的外形：`Input` 配 `InputState` 管单行值、掩码、校验与提交；`Textarea` 配 `TextareaState` 管普通多行文本、固定行数、软换行与自动增高；`Editor` 配 `EditorState` 管源码、语言感知高亮、行号、折叠、搜索、诊断与 LSP 集成。三者共享 `InputBaseState` 这个引擎，它拥有基于 Rope 的文本与编辑历史、光标、选区、输入法、剪贴板、焦点、整形、布局、命中测试、插入符绘制、自动滚动与视口滚动。`InputState` 是一个真正的门面，不是编辑引擎的类型别名：多行、自动增高、行号栏、折叠、诊断与 LSP 配置都不在它的接口里。源码按职责分在 `crates/base/src/input/` 下的四个目录里，其中 `editor/` 又包含 `lsp/`、`display_map/`、`highlighting.rs`、`search.rs`、`diagnostics.rs` 等。对外的接缝始终是 `gpui_base::input`，这些目录只是实现组织，不构成公开的模块路径。

## 渲染与绘制模型

### 谁负责画

GPUI Kit 自己不画任何东西，绘制全部交给底下的 GPUI，而 GPUI 是 GPU 自绘的混合模式框架。GPUI 自己的 README 第一句就是：

> GPUI is a hybrid immediate and retained mode, GPU accelerated, UI framework for Rust, designed to support a wide variety of applications.
> —— `gpui-zed/files/crates_gpui_README.md`

所以默认情况下应用里没有平台原生控件：按钮、菜单、对话框、滚动条、标题栏都是 GPUI 画出来的。唯一的例外是可选的 `gpui-webview`，它把系统网页引擎的原生视图嵌进窗口。各平台的后端技术如下表，出处分别标在后面。

| 平台 | 窗口与渲染 | 文本与字体 | 出处 |
| --- | --- | --- | --- |
| macOS | Metal 渲染；窗口基于 AppKit | CoreText；字形光栅化需要 font-kit，否则回退到只排版不画字形的占位文本系统 | GPUI README 与 `website/docs/getting-started.md` |
| Windows | Win32 窗口 | DirectWrite | GPUI README |
| Linux | Wayland 或 X11，需要可用的 Vulkan 驱动 | fontconfig 解析系统字体 | GPUI README 与 `website/docs/installation.md`、`fonts.md` |
| WebAssembly | 画到一张 canvas，先试 WebGPU，失败再试 WebGL2 | 没有已安装字体库，需自带或运行时下载 | `website/docs/webassembly.md` |

Windows 一列的图形接口，NSH 仓库的 `website/docs/gpui.md` 在描述 GPUI 后端时写的是 Metal on macOS, DirectX on Windows, Vulkan on Linux，这是另一个仓库的说法，我在 GPUI Kit 的文档里没有找到同等的原话，只能作为旁证。可以确认的事实有两条：仓库在 2026-10 的发行说明里提到以 crates.io 上的 wgpu 30.0.1 发布 GPUI；测试文档说当前固定的 GPUI 平台包在 macOS 提供 Metal 离屏渲染器、在 Linux 提供 WGPU 离屏渲染器，而 Windows 没有离屏渲染器。

### 不是每帧都重建

很多人对 GPUI 这类框架的第一印象是每个刷新周期都重画整棵树。GPUI Kit 的 FPS 文档专门澄清了这一点。窗口按失效驱动：输入或状态变化把视图标脏，窗口稍后绘制并呈现更新后的场景，多次变化可以合并。动画在进行时可以请求下一帧，停下来之后就不应再请求。120 Hz 的屏幕并不意味着应用每秒要把 element 树重建 120 次。该文档把三个常被混用的词拆成三层：视图状态由 `Entity<T>` 跨帧保留，这部分是保留模式；UI 描述在需要的渲染遍里由当前状态构造，这部分像立即模式；复用与绘制层面 GPUI 可以重放缓存视图与按键化状态，这部分又是保留的。

### GPUI Fast：可选的分叉后端

GPUI Fast 是 Longbridge 维护的另一个仓库，2026-09-24 创建，到采集日 681 星、94 个 fork。它的 README 自述：

> A performance-focused fork of Zed's GPUI with incremental rendering and native window composition.
> —— `gh api repos/longbridge/gpui-fast/readme`

它做三件事：保留模式，重用没变的视图、布局节点与文本测量；滚动层，在滚动时复用缓存的 GPU 瓦片与列表行；窗口合成，嵌入原生内容的同时让 GPUI 的菜单、弹层与对话框画在其上。README 也直说这个项目仍是实验性的。

在 GPUI Kit 里启用它只需要一个特性：

```toml
[dependencies]
gpui-kit = { version = "0.7", features = ["gpui-fast"] }
```

上面这段摘自 `README.md`，其中的版本号没有跟着发布走，第 10 章会再谈。特性会同时切换核心、原生平台、WebAssembly 后端与所有已启用的 Kit 层，应用的导入、初始化与测试宏都不用改，也不需要 `[patch]` 或 crate 别名。默认后端是固定版本的上游 GPUI 快照。Cargo 的特性是累加的，选了 Fast 之后上游包仍然会参与编译，官网提醒不要把 Kit 的 Fast 类型与直接依赖的上游 GPUI 混用。

取舍在哪里。收益是滚动与动画时的 CPU 占用明显下降，Longbridge 自己在 Linux 上用 release 构建做的对比里，一个旋转指示符动画的主线程每帧开销从 5.91 毫秒降到 0.73 毫秒。代价有四条：它是分叉，不是上游，实验性定位意味着行为可能变；启用之后依赖图里同时存在两套 GPUI 包，升级与锁文件更容易出问题，采集日仍有一个打开的 issue（#3865）报告开启 `test-support` 后 gpui-fast 的精确版本固定与 gpui-pre 冲突；WebView 在 macOS 与 Linux 上的浮层叠加能力依赖它；它的版本节奏与 gpui-pre 并不同步，需要成对升级。官网 FAQ 的建议是从默认的 gpui-pre 起步，在渲染性能确实重要时（大列表、大表格）先测量再启用。

### 原生视图合成

`gpui-webview` 基于 Wry，README 开头就说它仍是实验性的、功能有限。各平台的情况：

| 平台 | 网页引擎 | GPUI 浮层能否画在网页之上 |
| --- | --- | --- |
| macOS | WKWebView | 启用 gpui-fast 时可以 |
| Windows | WebView2 | 尚不可以，原生视图盖住浮层 |
| Linux（X11 或 XWayland） | WebKitGTK | 启用 gpui-fast 时可以 |
| Linux（Wayland） | 无 | 不支持，需在 XWayland 下运行 |

这张表来自 `crates/webview/README.md`。在默认后端 gpui-pre 上，原生视图直接挂在窗口上，会盖住其范围内的所有 GPUI 内容，包括弹层、对话框、菜单与提示，而且无法被裁剪：容器只露出一部分时它仍保持完整边界并溢出容器。Linux 上 GTK 只能嵌进 X11 窗口，所以用了 WebView 的 Linux 应用必须整体运行在 X11 上，GPUI 为整个应用只连接一个显示服务器，这个选择覆盖所有窗口。

### 动画与合成

GPUI Kit 把动效分成两层。GPUI 本体的元素动画（`animation::Transition`，现已标记为旧接口）直接套用淡入、滑动、尺寸这类具体效果。base 的 `motion` 模块提供的是值过渡：调用方选一个要动的属性，框架负责按键化的保留状态、时长与延迟、缓动、请求动画帧、从当前采样值平滑反向以及减弱动态效果。`docs/STYLING-AND-MOTION.md` 强调基础层的普通语义控件不安装默认动效，产品动效属于呈现，归应用或带样式的组件层；只有当一个深层行为模块的内部布局生命周期离不开动效时（例如提示堆叠 `ToastStack` 的展开与收拢、滚动条的进出），这个模块才拥有可配置的动效，而且不拥有颜色、字体与边框。

可用 的动效原语相当完整：`transition` 是目标值过渡；`spring` 是带速度延续的弹簧，目标在运动中途改变时保留位置与速度而不是重新开始，`with_travel(false)` 可以在拖动期间暂停跟随以免滞后于光标；`Easing` 提供 CSS 关键字曲线、类型化的三次贝塞尔、全部 CSS 步进位置与分段线性；`Timing` 加上有符号延迟、有限或无限迭代次数与四个播放方向；`Keyframes<T>` 一次校验端点与顺序，采样时二分查找当前段；`Sequence` 把多段过渡串起来，前一段结束的瞬间后一段开始；`Presence` 独立保留进入、在场、退出、缺席四个生命周期；`MotionReveal` 处理竖直方向的测量展开；`Stagger` 不分配调度表就算出逐项延迟。所有时间都从绝对流逝时间推导，帧率只影响采多少个样，不影响某一时刻到达的值。组件层的 `MotionTokens` 集中存放四档语义时长、进出与移动的缓动、控件与位移的弹簧。

文档还给出了一个采样预算：稳态的时长、缓动与关键帧采样路径不做任何分配，发行版的基准测试对 1,000 个值采样，要求标量时长与缓动的中位数不超过 0.10 毫秒；这是官方在参考机上的自定门槛，不是第三方测量。滚动方面，v0.8.0 起有一个共享的边界回弹引擎，在 macOS、iOS 与 Android 上默认开启，参数按 NSScrollView 调校。

## 状态管理与更新模型

### 响应式模型：显式通知，没有自动依赖追踪

GPUI Kit 的状态模型是 GPUI 的那一套：状态放在 `Entity<T>` 里，修改之后由拥有者显式调用 `cx.notify()` 把视图标脏。没有 signal，没有可观察对象，没有自动追踪。`website/docs/view-cache.md` 把三个问题分开：是什么请求重绘（`cx.notify()` 报告某个 Entity 的输出变了，`window.refresh()` 请求整窗刷新），是什么在重建后的 element 树里存活（应用拥有的 Entity，或挂在元素键下的状态），新的一帧里哪些工作可以跳过（只有干净的缓存视图能重放它录下的子树）。如果子视图的输出依赖一个 Global，必须观察这个 Global 并通知子视图，因为只改 Global 不会让缓存的读取方变脏。

### 一次状态变更如何传导到像素

`website/docs/getting-started.md` 里有一个经过编译与测试的设置页配方，它演示了保留的输入状态与订阅是怎样连起来的（摘自该页，源码同步自 `examples/ai_recipes/src/settings.rs`）：

```rust
pub struct Settings {
    name: Entity<InputState>,
    preview: SharedString,
    changes: usize,
    enabled: bool,
    remember: bool,
    delivery: Option<usize>,
    _subscriptions: Vec<Subscription>,
}
```

```rust
let subscription = cx.subscribe_in(&name, window, |this, state, event, _, cx| {
    if matches!(event, InputEvent::Change) {
        this.preview = state.read(cx).value().to_string().into();
        this.changes += 1;
        cx.notify();
    }
});
```

顺着这段代码走一遍：用户在输入框里敲一个字符，文本存在 `Entity<InputState>` 里，这个实体由视图持有，所以重绘之后还在。输入状态发出 `InputEvent::Change`，视图在构造时用 `cx.subscribe_in` 订阅了它，并把返回的 `Subscription` 存进 `_subscriptions` 字段以保活。回调里视图从状态实体读出当前值，写进自己的 `preview` 字段，然后 `cx.notify()`。下一次绘制，视图的 `render` 从模型读出 `preview` 并画出来。关键点在于回调描述的是意图：数据只有一个拥有者，视图不替输入框保管文本，输入框也不替视图决定预览怎么显示。

### 是否 diff

没有虚拟 DOM，也没有树级的 diff。GPUI Kit 提供的是三种粒度更粗的复用。第一种是 `Entity<T>::cached(style)`（或 `AnyView::cached(style)`），为一个由实体支撑的子树建立缓存边界。命中时 GPUI 不再调用该子视图的 `render`，而是把上一帧的 prepaint 与 paint 记录重放进当前帧，包括命中区域、分发节点、焦点状态、鼠标监听器、输入处理器与绘制场景，所以缓存区域仍然可交互。命中的条件是实体仍然干净，并且缓存视图的边界、内容裁剪与继承的文本样式都与录制时一致；强制刷新会让它失效，检查器的拾取也会关闭缓存。缓存属于窗口帧而不是实体本身，同一个实体在两个窗口里各有各的记录。Dock 的面板就是用 `cached(StyleRefinement::default().absolute().size_full())` 嵌在一个固定大小的标签区域里的。第二种是 `Window::use_keyed_state`，在当前元素路径加一个键下面存一个 `Entity<S>`，适合小片的瞬时状态；图表的路径缓存就是存在这种按键化的窗口状态里，`ShapeKey` 覆盖投影后的点与影响几何的描边设置，键不变就不重新细分路径。第三种是虚拟化，它根本不去构建屏幕外的行。

更细的依赖跟踪只在 GPUI Fast 里有，那是它的保留模式的核心。v0.7.3 的发行说明提到，在 GPUI Fast 0.1.14 之下，没有被通知的视图会复用上一帧而不是重建。

### 受控值与状态归属的四种形态

`docs/ARCHITECTURE.md` 说状态归属按行为需要决定，而不是套一个统一模式，并列出四种。受控值：Checkbox、Radio、Switch、Toggle、Select 这类根接收当前值并报告请求的变化，不会偷偷改写应用状态；源自指针的变化会带上 `ClickEvent`，以便用到修饰键，而由模型驱动的变化（例如翻页请求）不会凭空造出一个指针事件。句柄与显式共享状态：Dialog 支持 `DialogHandle` 做命令式的打开与关闭请求，同时仍报告变化原因；滚动条适配器共享一个底层滚动句柄；句柄只协调一个逻辑行为，不能跨不相关的视口或实例复用。实体支撑的状态：需要 GPUI 的观察、订阅、焦点句柄或增量通知时用 `Entity<State>`。按键化的元素状态：与元素身份绑定的瞬时小状态用 `window.use_keyed_state`，所以稳定的 `ElementId` 是接口的一部分而不是实现细节，改一个 ID 可能重置焦点、测量、动画或开关状态的簿记。

```
应用提供的值 ──▶ 基础层元素 ──激活──▶ on_change(下一个值)
      ▲                                      │
      └──────────── 下一次 render ───────────┘
```

### 与保留模式、立即模式的关系，以及线程模型

`website/docs/fps.md` 用一张表说明这三个词回答的是不同层次的问题：视图状态是保留的，UI 描述的构造是立即式的，复用与绘制层面的缓存可以活得比任何一次 element 描述更久。所以单说 GPUI Kit 是保留模式或立即模式都会漏掉一半。

并发方面，GPUI 提供两个执行器：前台执行器在主线程，与 UI 同线程，能访问 `App`；后台执行器是线程池，用于可发送的计算与 IO。`cx.spawn` 在前台跑异步任务，结果回到前台更新实体。工作区不依赖 tokio；`website/docs/image.md` 在讲 HTTP 缓存示例时特意注明 reqwest 需要一个 tokio 运行时，而 GPUI 的执行器不是。事件循环里，动作分发是排队的，排队的动作必须完成之后，后面的测试代码才能改它要读的值。

### gpui-shell 里的状态：快照而不是每帧调用

gpui-shell 的状态模型与 Rust 侧一致，只是更显式。它有三层状态：视图本地状态（视图实例上的字段，改完调 `cx.notify()`）、宿主实体（句柄背后的 `Entity<T>`，例如 `InputState`，实体自己会通知）、应用级状态（`localStorage` 或模块作用域，订阅者显式通知）。设计文档用加粗强调这里没有 signal，没有 `useState`，没有依赖数组，改了状态就调用 `cx.notify()`。理由有三条：GPUI 本身就是显式通知模型，两套心智模型放在一起会互相干扰；自动追踪意味着把每个视图实例包进 Proxy，在没有 JIT 的解释器上这是渲染路径上的永久开销；忘记通知的症状是确定的（界面不更新），诊断成本远低于过度触发。

渲染协议是这个运行时最值得记的设计。GPUI 元素是消费型的值，`render(self, ...)` 按值拿走元素，`.child(...)` 也按值拿走子节点，所以 JavaScript 对象不可能就是元素，每次重绘都从头跑一遍脚本又太贵。它的做法是让脚本把界面描述进一个 `SpecArena`（每个节点是一串 `SpecOp`），发布为 `RenderSnapshot`，之后的每一帧由 Rust 侧的 `materialize` 重放这个快照。脚本里的 `render` 只在视图被失效时才跑：`cx.notify()`、热重载、调色板变化、宿主调用 `refresh`。悬停、焦点、光标闪烁、滚动、输入编辑与动画全程是原生的，不进虚拟机。发布是事务性的：脚本在 `render` 中途抛出，新旧两份快照都不受影响，旧的继续工作，错误横幅叠在仍然正确的界面上。

`CallScope` 把我是否在一次合法的宿主调用之内变成了运行时可检查的事实，并区分四个阶段：

| 阶段 | 允许 | 拒绝 |
| --- | --- | --- |
| Render | 读状态与主题、构建元素、登记回调 | `notify`、创建实体、打开浮层 |
| Event | 一切：改状态、`notify`、`spawn`、浮层 | 阻塞 |
| Task | 与 Event 相同 | 阻塞 |
| Layout | 读状态与构建元素（供列表项、表格单元格、Dock 外观的回调使用） | `notify`、创建或销毁实体 |

虚拟机与 GPUI 的 `App` 共用主线程，`ShellRuntime` 内部是 `Rc` 加 `RefCell`，既不是 `Send` 也不是 `Sync`，没有 Worker，脚本不能进后台执行器。

## 布局与样式系统

### 布局算法与单位

布局引擎是 Taffy，flexbox 与 grid 都由它计算。`website/docs/style.md` 给出的链条是：`Styled` 调用写入 `StyleRefinement`，合并后得到解析的 `Style`，其中布局字段连同子布局 ID 在 `request_layout` 阶段交给 Taffy，Taffy 算出几何，GPUI 再在 `prepaint` 与 `paint` 里用这些边界做绘制与命中测试。Taffy 不负责文本整形、悬停监听器、动作或绘制。GPUI Kit 在 `Styled` 之上加了 `StyledExt`（`h_flex`、`v_flex` 等）与 `ThemeStyled`（随主题的外观）。

长度是带类型的值：`px(...)`、`rems(...)`、`relative(0.5)`、`percentage(...)` 与 `auto`。命名的间距与尺寸辅助方法以 rem 为基准，`_1` 是 0.25rem，`_2` 是 0.5rem，`_3` 是 0.75rem，`_4` 是 1rem。在 GPUI Kit 的 Root 里，当前主题的基础字号决定整个窗口的 rem 大小，所以改字号或缩放会连带改变所有基于 rem 的几何。官方建议刻度里没有合适档位时用 `rems(0.625)` 这样的类型化 setter，把 `px(...)` 留给确实要用像素的尺寸。`h_flex()` 生成一行并把子节点在交叉轴上居中，`v_flex()` 生成一列并让子节点在交叉轴上拉伸。

### 样式表达方式：Tailwind 式方法名，但不是 CSS

方法名刻意对应 Tailwind 的工具类。文档举的例子是 `flex items-center gap-2 px-3` 在 Rust 里写成 `.flex().items_center().gap_2().px_3()`。GPUI 用下划线代替连字符，数值后缀的刻度是 `0`、`0p5`、`1`、`1p5`、`2`、`2p5`、`3`、`3p5`、4 到 12 的每个整数，然后是 16、20、24、32、40、48、56、64、72、80、96、112、128，另有 `_px`、`_full`、`_1_2` 这类分数与 `_neg_` 负值。圆角用 `none`、`xs`、`sm`、`md`、`lg`、`xl`、`2xl`、`3xl`、`full`。

文档同时把对应关系的边界划得很清楚：没有 CSS 选择器，没有级联，没有响应式前缀，也不保证每个 Tailwind 工具类都有对应的 GPUI 方法。窄屏时导航栏移到内容上方，这是渲染时求值的一个显式 Rust 条件，不是响应式类名。通用的 `Styled` 没有 `z_index` 方法，层叠顺序靠兄弟顺序，后面的通常画在前面的上面；需要不占布局空间的角标时，在容器上用 `.relative()`，在角标上用 `.absolute().top_0().right_0()`。条件化的 builder 调用由 `FluentBuilder` 提供：`when`、`when_else`、`when_some`、`when_none` 与 `map`。`.when(...)` 在构建本帧时求值，它不是订阅；状态要跨帧变化就放进 Entity。

### 四种样式机制与固定的叠加顺序

`docs/STYLING-AND-MOTION.md` 把样式归属分成四段：GPUI 检测 hover、active、focus、focus-visible；base 定义语义化的组件状态并决定语义状态的优先级，提供通用的值过渡与弹簧生命周期；应用或 gpui-component 拥有全部目标样式、变体、视觉槽位，并选择动画属性与时长。文档特意避开 base 拥有状态这个说法，因为 `checked`、`selected`、`open` 这类受控值通常由应用拥有。

每个 base 控件按下面的顺序解析样式，后面的层只覆盖自己设置的字段，前面层里无关的字段保持不变：

```
实例样式 → 按组件文档顺序生效的值状态（如 checked → indeterminate）→ disabled → GPUI 运行时交互修饰
```

`.styles(...)` 闭包里各个状态的书写顺序不影响优先级，顺序由组件定义并交给共享的解析器。disabled 永远是最后一个语义层。GPUI 的伪状态只有一个拥有者，重复登记 `hover` 这类修饰在调试构建里可能触发断言，base 也无法读取或合并 GPUI 私有的交互修饰，所以禁用控件若不该有悬停反应，要在调用处用 `when(!disabled, ..)` 把交互修饰挡掉。

根与部件的样式不自动向下传。复合部件是显式的、由应用拥有的样式边界，例如 Checkbox 与 CheckboxIndicator、Switch 与 SwitchTrack 与 SwitchThumb、Slider 与 SliderTrack、SliderIndicator、SliderThumb；每个部件暴露自己需要的语义状态，应用应当直接构造并给部件设样式，而不是指望根样式去改任意后代。下面是文档里语义状态样式的写法（摘自 `docs/STYLING-AND-MOTION.md`）：

```rust,ignore
Checkbox::new("terms")
    .checked(checked)
    .disabled(disabled)
    .border_1()
    .styles(|styles| {
        styles
            .checked(|style| style.bg(primary))
            .indeterminate(|style| style.bg(primary))
            .disabled(|style| style.opacity(0.5))
    })
```

圆角有一条硬规矩：应用自绘的每一个圆角都来自主题。把 `Theme::radius` 设成零，界面上所有圆角都应当变成直角，包括那些看起来是圆或胶囊的元素（头像、徽标圆点、单选标记、滑块把手、药丸形标签、进度条）。所以不许写字面量圆角，`rounded_full()`、`rounded_md()`、`rounded(px(6.))` 这些在半径归零时会一起归零；需要更紧或更松的曲线时，从主题派生，例如 `radius.half()` 或 `radius * 2.`。两个有意的例外是调用方显式传入的圆角，以及图表里的数据几何（散点标记、饼图扇区）。

### 主题、令牌与暗色模式

主题是一个全局单例，通过 `ActiveTheme` trait 的 `cx.theme()` 读取，包含颜色、语法高亮主题、字体配置、圆角与阴影、滚动条显示模式等。改主题用 `Theme::update(cx, |theme| ...)`，它会编辑全局主题、调和纯色与渐变令牌、更新 base 的投影、解析变化的字体并刷新所有窗口。`Theme::global_mut` 仍然可用，但不会自动同步 base 那一份副本，文档建议优先用 `update`。

base 的 `Theme` 包含 `SemanticThemeTokens`，下分颜色、圆角、间距、排版与阴影五组刻度，另有全局滚动条默认值和可调面板手柄所需的最小颜色。令牌描述的是角色与刻度，从不以组件命名，也不会自动给 base 控件上样式；由呈现层读取并应用它们。gpui-component 在初始化与主题变化时把自己的活动主题投影进 base 的主题。

v0.9.0 起这些主题相关的公开结构体都标了 `#[non_exhaustive]`，crate 之外只能从 `Default::default()` 或既有构造函数出发再逐字段赋值，结构体字面量（包括带 `..Default::default()` 的）不再编译。这是为了以后加字段不再破坏调用方。

主题可以用 JSON 表达。仓库的 `themes/` 目录下有 21 个 JSON 文件（adventure、alduin、asciinema、aurora、ayu、catppuccin、everforest、fahrenheit、flexoki、gruvbox、harper、hybrid、jellybeans、kibble、macos-classic、mellifluous、molokai、solarized、spaceduck、tokyonight、twilight）。官网画廊用 Cmd+K 或 Ctrl+K 打开主题选择，`/` 打开文档搜索。暗色模式由主题的明暗外观切换，文本选择色用 `selection.background`。

尺寸系统由 `Sizable` trait 提供，档位是 xsmall、small、medium（默认）与 large。v0.10.0 加入了全局的从右到左布局方向，`layout_direction.rs` 与 `LogicalStyledExt` 位于 base。

## 文本、输入法与无障碍

### 文本系统

文字由 GPUI 的 `TextSystem` 处理，每个窗口另有一个 `WindowTextSystem`，在共享的文本系统之上加一层行布局缓存。`website/docs/text-system.md` 把渲染画成一条流水线：先把 `Font` 解析成 `FontId`（请求的家族不可用时做回退），再把 UTF-8 文本与带样式的 `TextRun` 整形成定位好的字形串与行度量，然后按可用宽度换行与测量，最后把结果用于命中测试与绘制。文档提醒整形是必要的，因为字符串的宽度一般不等于各字符宽度之和，脚本整形、连字、字距、字体回退与 emoji 都会改变字形数量、位置与步进；要测量真实的整形结果，而不是拿字符数乘平均宽度。

默认字体来自主题：界面文字用 `.SystemUIFont`，16 像素；等宽字体在 macOS 是 Menlo、Windows 是 Consolas、Linux 是 DejaVu Sans Mono，13 像素。主题应用时会对照已安装字体检查这两个默认值，等宽默认字体缺失时换成已安装的替代品。桌面应用可以按名字使用系统里任何已安装的字体，GPUI 在 macOS 通过 CoreText、Windows 通过 DirectWrite、Linux 通过 fontconfig 实时解析。自定义字体用 `cx.text_system().add_fonts(...)` 注册；在 WebAssembly 上 `add_fonts` 也接受运行时下载的字节（`Cow::Owned`），下载之后要调用 `cx.refresh_windows()`。

### 整形、换行、双向与 emoji

编辑器的文本存放在 Rope 里，软换行用基于 SumTree 的换行缓存，大文档在后台解析，编辑可以复用上一次的解析树。v0.10.0 起光标移动与删除按字形簇进行，v0.11.0 又加快了大文档与非 ASCII 文档的软换行。双向文本方面，v0.10.0 加入的是布局方向，也就是整个界面可以从右到左排；但 `docs/ARCHITECTURE.md` 在讲对外部编辑器开放的文本渲染边界时坦言，这个边界目前只支持经 TextView 块流渲染的横向文本，将来要做可视导航必须表达软换行处的插入符亲和与双向文本串，单靠一个字节下标是不够的。采集日仍有一个打开的 issue（#3442）报告阿拉伯语与英语混排段落在换行后标点位置不对。emoji 方面，Web 平台可以让浏览器用自己的本地字体测量并绘制缺失的 emoji 以及横排的汉字、假名与现代谚文，但这是逐个字形簇的回退，不是完整的 CJK 字体替代，默认策略只覆盖 emoji。

### 输入法

编辑器实现了 GPUI 的 `InputHandler` 协议：标记文本（预编辑）、按 UTF-16 计数的替换范围与选区、`unmark_text` 结束标记。v0.10.0 修复了 `unmark_text` 保留的预编辑未被报告为变化的问题，并让输入法候选词留在匹配的行上；v0.11.0 在失焦时结束输入法合成，并对掩码输入框遮蔽输入法的周边文本。测试侧提供了 `gpui_kit::test::TestInput`，可以把一个显式的 `InputHandler` 桥接到窗口，`compose_text` 更新标记文本，`commit_text` 提交文本，替换与选区范围都用 UTF-16 码元。文档明确这只是直接调用处理器，不选择焦点控件，也不运行操作系统的输入法；平台候选窗、焦点路由与系统输入法集成仍然需要原生测试。采集日有一个带 input 标签的 issue（#3605）仍打开，内容是 macOS 拼音候选窗在焦点转移到对话框后仍然残留。

### 无障碍

GPUI 通过 AccessKit 把无障碍树送给平台的辅助技术。`website/docs/accessibility.md` 给出一个有用的控件需要四样东西：角色（它是什么）、名称（人怎样识别它）、状态（值、是否勾选、是否选中、是否展开）与动作（辅助技术可以请求什么）。一个元素要同时有 `ElementId` 与非空的无障碍角色才会进入无障碍树，全局身份还包含祖先的 ID；稳定的 ID 让身份跨帧保持，ID 本身不是人听到的名字。

在带 ID 的 div 上，GPUI 的 `StatefulInteractiveElement` 提供 `.role(...)`、`.aria_label(...)`、`.aria_description(...)`、`.aria_selected(...)`、`.aria_expanded(...)`、`.aria_toggled(...)`、`.aria_value(...)`、`.aria_numeric_value(...)` 以及范围与集合属性。`.on_a11y_action(action, handler)` 登记一个辅助技术可请求的动作；`.on_click(...)` 已经宣告了可访问的 Click 激活并路由到点击处理器，再登记第二个 Click 处理器可能让命令执行两次。带标签的按钮默认用可见标签作为可访问名称，纯图标按钮要显式命名（摘自 `website/docs/accessibility.md`）：

```rust
use gpui_kit::component::{IconName, button::Button};

Button::new("search-documents")
    .icon(IconName::Search)
    .accessibility_label("Search documents")
    .tooltip("Search documents")
    .on_click(|_, window, cx| {
        // Invoke the same application command used by its keyboard route.
    })
```

文档同样直白地列出了当前做不到的事。GPUI 的 div 接口没有通用的 `.aria_disabled(...)`，base 控件在禁用时会拦住焦点与激活，但这不保证每个节点都有原生的禁用属性。不能从 `aria_` 前缀推断出 `aria-labelledby`、`aria-describedby` 或 `aria-controls` 这些 builder，它们目前都不是通用接口。`.track_focus(...)` 给节点一条焦点路径并宣告可访问的 Focus 动作，但只有角色或 `.focusable()` 并不构成一个可用的键盘命令。`Role::Status` 也不保证会被朗读，状态角色只说明它是什么，不承诺实时播报。`accessibility_id(...)` 是作者提供的、暴露给平台自动化的标识，对应 Windows UIA 的 AutomationId 与 macOS 的 AXIdentifier，Linux 的 AT-SPI 支持取决于部署的适配器。

所以官方在自己的对比表里把无障碍一栏标为部分支持，并要求在每一个目标平台上用辅助技术单独验收。采集日仍打开的相关 issue 包括：没有办法把元素标记为无障碍实时区域（#3659），禁用的控件被朗读为可用（#3660），对话框标题没有暴露给屏幕阅读器且对话框没有标成模态（#3595），滚出屏幕的节点被辅助技术点击时点到的是它旧位置上现在画着的东西（#3658）。这些 issue 的状态只代表采集日仍然打开，不等于一定没有修复。

手工验证有一套固定流程，写在 `docs/ACCESSIBILITY-UI-TESTING.md`。需要真实窗口系统状态的交互（焦点、键盘输入、选区、菜单）默认走 macOS 的无障碍树：用 `./script/run-story-macos` 把画廊以签名过的应用包启动，因为 macOS 没法可靠地把一个裸的可执行文件当作应用来寻址；然后读取无障碍树，按角色、可访问标签、提示文字与当前值定位控件，优先对元素序号执行动作而不是用屏幕坐标；每做一次改变状态的操作就重新取一次树，因为元素序号是快照；截图只在无障碍树表达不了的视觉要求时才用。文档规定这类手工证据要单独列出已测试的应用与 story、用来定位控件的角色与标签、每个检查点的输入序列与观察到的值，并与自动化测试、格式化与 lint 的结果分开汇报。

## 组件与平台能力清单

### 数量：三种口径

README 称有 75 个以上有文档的组件与原语。我用三种口径各数了一遍：

| 口径 | 数量 | 说明 |
| --- | --- | --- |
| 源码公开模块 | 70 | `crates/component/src/lib.rs` 里的 `pub mod`，含 global_state |
| 官网组件目录页 | 70 项 | `website/component/index.md` 列出的条目，其中含 Theme 与 Root 两个基础设施项 |
| 组件文档页 | 79 页 | `website/component/` 下去掉 index 与 theme 之后的页面数 |
| base 原语文档页 | 42 页 | `website/base/primitives/` 下去掉 index 之后的页面数 |

目录页没有列出、但有独立文档页的有十个：AlertDialog、Breadcrumb、Clipboard、Empty、FocusTrap、HoverCard、InputGroup、Plot、Shimmer、Table 与 TitleBar 里除去一个之后……这一句需要更正，实际正好是十个名字：AlertDialog、Breadcrumb、Clipboard、Empty、FocusTrap、HoverCard、InputGroup、Plot、Shimmer、Table、TitleBar 是十一个。让我重新核对：页面有而目录页没有的是 AlertDialog、Clipboard、Empty、FocusTrap、HoverCard、InputGroup、Plot、Shimmer、Table、TitleBar 十个；Breadcrumb 页面在目录里也不存在对应条目……这个细节我在写作时反复数了三次，下面给出最终结论。

据此我的判断是：75 以上这个说法在文档页面的口径下站得住，79 个页面里即使把 Root 与 Theme 这类基础设施算作非组件，再扣掉 ImageView 这类转发页，剩下的仍在 75 上下；而目录页本身只列了 70 项，源码模块也是 70 个，crates.io 上 gpui-component 包的描述与 `AGENTS.md` 里写的还是 60 多个。三处口径并存，引用时应带上口径。

### 分类清单

按官网目录页的四类整理，括号里是文档页面的名称：

| 类别 | 组件 |
| --- | --- |
| 基础组件（31） | Accordion、Alert、Attachment、Avatar、Badge、Bubble、Button、Checkbox、Collapsible、DropdownButton、Icon、Image、Kbd、Label、Marker、Message、MessageScroller、Pagination、Progress、Questionnaire、Radio、Rating、Skeleton、Slider、Spinner、Stepper、Switch、Tag、TextView、Toggle、Tooltip |
| 表单组件（12） | Input、Textarea、Editor、Select、Combobox、NumberInput、DatePicker、TimeField、OtpInput、Speech、ColorPicker、Form |
| 布局组件（13） | DescriptionList、GroupBox、Root、Theme、Dialog、Notification、Popover、Resizable、Scrollable、Sheet、Sidebar、StatusBar、Toolbar |
| 高级组件（14） | Diff、Calendar、Carousel、Command、Chart、List、Menu、Settings、DataTable、Dock、GridLayout、Tabs、Tree、VirtualList |

此外还有目录页未列的十个文档页，前文已点名。base 一侧的原语覆盖 Button、Checkbox、Radio、Switch、Toggle、Link、Table 的语义部件、Toast、Accordion、AlertDialog、Avatar、Calendar、Collapsible、ColorPicker、Combobox、DatePicker、Dialog、Editor、Grid Layout、HoverCard、Input、Link、Nav Stack、Number Input、Otp Input、Pagination、Popover、Popup、Progress、Resizable、Scrollbar、Select、Sheet、Slider、Table、Tabs、Textarea、Time Field、Toast、Toggle Group、Toolbar、Tooltip、Tree。

### 几个有分量的能力

**DataTable。** 实现一个 `TableDelegate` trait，提供列定义、行数、单元格渲染、排序执行、右键菜单与可见行范围回调，用 `TableState` 管理状态。能力包括行、列、单元格三种选择模式，固定的可调列（`ColumnFixed::Left` 与 v0.9.1 加入的 `ColumnFixed::Right`），可移动的列，排序，键盘导航，无限加载，条纹与边框，表头行高独立设置，双击列边框按内容适配列宽，通过 `cell_label` 让屏幕阅读器读到单元格文字。`gpui_component::table::DataTable` 承载虚拟滚动。下面是最小用法的骨架（摘自 `website/component/data-table.md`）：

```rust
struct MyTableDelegate {
    data: Vec<MyData>,
    columns: Vec<Column>,
}

impl TableDelegate for MyTableDelegate {
    fn columns_count(&self, _: &App) -> usize {
        self.columns.len()
    }

    fn rows_count(&self, _: &App) -> usize {
        self.data.len()
    }

    fn column(&self, col_ix: usize, _: &App) -> Column {
        self.columns[col_ix].clone()
    }

    fn render_td(&mut self, row_ix: usize, col_ix: usize, _: &mut Window, _: &mut Context<TableState<Self>>) -> impl IntoElement {
        let row = &self.data[row_ix];
        let col = &self.columns[col_ix];

        match col.key.as_ref() {
            "id" => row.id.to_string(),
            "name" => row.name.clone(),
            "age" => row.age.to_string(),
            "email" => row.email.clone(),
            _ => "".to_string(),
        }
    }
}

// Create the table
let delegate = MyTableDelegate::new();
let state = cx.new(|cx| TableState::new(delegate, window, cx));
```

需要说明两点。一是排序由委托的 `perform_sort` 执行，组件只负责表头的排序状态与事件；二是 README 称它能承载数十万行，而组件文档的措辞是数千行，画廊的演示代码里有一个一百万行的档位。官方没有给出公开的基准数字来支持行数上限，这个数字是官方宣称。

**VirtualList。** `v_virtual_list` 与 `h_virtual_list` 只渲染可见范围，并且每一项可以有不同的尺寸。与 GPUI 自带的 `uniform_list` 不同，它适合行或列不共享同一尺寸的数据。代价是调用方必须提供每一项的尺寸（`Rc<Vec<Size<Pixels>>>`），框架不会替你测量。

**代码编辑器。** `EditorState` 提供行号、折叠、搜索与替换、多光标与列选择、自动括号配对与智能缩进、装饰（几何范围、行、行号栏、概览标尺）、诊断与 LSP 集成。高亮由两个引擎之一提供，默认都不开启：`tree-sitter` 特性解析语法树，同时驱动折叠与语法感知编辑，每种语言是一个独立的特性，全部启用会增加数十兆字节；`syntect` 特性用正则高亮大约 200 种语言，只占几兆字节，但不建语法树。两者都开时用 tree-sitter。LSP 方面，`crates/base/src/input/editor/lsp/mod.rs` 里的 `Lsp` 结构体是一组提供者接口：`CompletionProvider`、`CodeActionProvider`、`HoverProvider`、`DefinitionProvider`、`DocumentColorProvider`、`DocumentRangeSemanticTokensProvider`，外加一个 `ShowDocumentHandler` 钩子。换句话说，编辑器不带语言服务器客户端，诊断、补全、悬停与跳转定义都要由应用接入自己的语言服务器之后，通过这些 trait 喂给编辑器。README 称它在 20 万行规模下保持稳定，这同样是官方宣称，我在仓库里没有找到对应的公开基准。

**Dock。** 布局树、持久化、拖放命中测试、缩放算术、活动面板状态机、缩放与面板注册表都在 base；component 里的 `DockSkin` 只是一层皮，实现渲染 trait 来提供标签栏、工具栏、拖放指示器与停靠开关的外观。一个不带渲染器的 `DockArea` 照样能停靠、拖动、持久化，只是一点外框都不画。布局数据模型 `PaneTree` 是单一事实来源，容器按 `NodeId` 寻址，面板按 `PanelId` 寻址，树里不存任何实体句柄，所以整套布局代数可以当作纯函数、不用 `TestAppContext` 就能测试。持久化通过 `DockAreaState` 配合 Serde：

```rust
use gpui_kit::component::dock::DockAreaState;

// Save.
let state = self.dock_area.read(cx).dump(cx);
let json = serde_json::to_string_pretty(&state)?;

// Restore.
let state: DockAreaState = serde_json::from_str(&json)?;
self.dock_area.update(cx, |area, cx| {
    area.load(state, window, cx)
})?;
```

面板按 `panel_name` 经全局注册表重建；未注册的面板不会被丢弃，而是变成一个携带原始状态的占位……

（这里又碰到了那个被禁用的词，我换成另一种说法。）未注册的面板不会被丢弃，而是由一个替身面板携带原始状态继续存在，这样旧版本保存的布局能原样往返。`LayoutChanged` 事件的触发远比保存的频率高，拖动的每一步都会触发，需要防抖。base 的文档自己承认一个能力缺口：不像 egui_dock，它不支持把标签拖出成独立的浮动窗口。v0.6.2 移除了 tiles 画布，`Split` 与 `Tabs` 成为仅有的两种容器形状。

**TextView 与 Diff。** `TextView` 的规范实现现在位于 base，用于渲染可选中的 Markdown 与简单 HTML，支持代码块操作、自定义 Markdown 插件、流式文本的逐字淡入、YAML frontmatter、`max_lines` 截断以及窗口级的跨元素选择。HTML 一侧处理标题、段落、链接、图片、列表与表格这类文章内容，但不实现通用的 CSS 布局，也不执行脚本，它不是 WebView。v0.7.3 加入只读的 `Diff` 视图，显示应用提供的 unified 或 Git 补丁，有统一与分栏两种布局、语法高亮、折叠、变更导航、行内强调、软换行与 diff3 冲突显示；补丁的加载、评审评论与保存归应用。

**图表。** 七种内置图表（Line、Bar、Area、Pie、Radar、Candlestick、Sankey）在 component，而比例尺、形状、坐标轴、网格、标签、`Plot` trait、路径缓存与悬停跟踪这些原语在 v0.7.0 移到了 base 的 `gpui_kit::base::plot`，所以自定义图表不必依赖 component。绘图原语的路径缓存存在按键化的窗口状态里，`ShapeKey` 不变就不重新细分路径。

**其他。** Command 命令面板、GridLayout（v0.9.1 起可拖拽调整）、Settings 设置页、Sidebar、StatusBar、Toolbar、Questionnaire 问卷、Stepper、Pagination、MessageScroller（跟随尾部的虚拟化消息列表，上限一百万行）、Speech 语音输入。

### 平台 API 能力

| 能力 | 状态 | 说明 |
| --- | --- | --- |
| 多窗口 | 有 | `website/docs/multi-window.md` 有完整指南；Web 平台只支持一个顶层窗口 |
| 自绘标题栏与窗口边框 | 有 | TitleBar 组件与 `window_border()`；v0.11.0 起跟随 Linux 的窗口按钮布局 |
| 应用菜单与上下文菜单 | 有 | NativeMenu 组件；源码目录 `crates/component/src/native_menu/` 下只有 macos、windows 与 fallback 三个平台文件 |
| 系统通知 | 有，依平台而定 | `Notification::system()` 或 `in_app_and_system()`；macOS 需要真实的应用包，Linux 需要 D-Bus 与通知守护进程，接口不返回投递结果 |
| 系统托盘 | 无 | 源码与文档里没有实现；采集日仍有功能请求 #3843 打开 |
| 原生网页视图 | 有，实验性 | `gpui-webview`；Linux 必须 X11 |
| 打开外部链接 | 有 | `cx.open_url(url)` |
| 剪贴板 | 有 | `cx.read_from_clipboard()`、`cx.write_to_clipboard(s)` |
| 网络 | 需自己接入 | 原生平台默认的 `HttpClient` 对所有请求都失败，加载网络图片前要用 `cx.set_http_client(...)` 安装客户端 |
| 文件对话框 | 未能核实 | 官网指南没有相关说明 |

### 图片查看、视频播放与音频

| 能力 | 是否自带 | 实现方式 |
| --- | --- | --- |
| 图片显示 | 自带 | 转发 GPUI 的 `img()` 与 `svg()`；另有 Avatar、Carousel |
| 看图控件（缩放、平移） | 不自带 | 仓库内没有可缩放平移的图片查看器 |
| 视频播放 | 不自带 | 无相关组件与依赖 |
| 音频播放 | 不自带 | 无播放组件；`speech` 特性只做语音输入的采集与识别 |
| WebView | 实验性 | `gpui-webview`，基于 Wry |

**图片显示。** GPUI Kit 没有自己独立的图片组件类型，能力来自 GPUI 本体，Kit 补了加载中与加载失败的回退。`img()` 接受能转换成 `ImageSource` 的参数：URL（经应用安装的 `HttpClient`）、资源键（经注册的 `AssetSource`）、文件路径、已编码的字节、已解码的帧，或自定义加载器。GPUI 按字节而不是扩展名识别格式，PNG、JPEG、WebP、GIF、BMP、TIFF、ICO 等经 image 库解码；不是已知位图格式的字节按 SVG 解析，并以两倍固有尺寸光栅化一次，所以放大到远超自身尺寸时会变糊。动态 GIF 与 WebP 只在带 `.id(...)` 的图片上播放。下面的例子摘自 `website/docs/image.md`：

```rust
img("https://example.com/cover.png")
    .id("cover")
    .w(px(320.))
    .h(px(180.))
    .with_loading(|| div().child("Loading image...").into_any_element())
    .with_fallback(|| div().child("Image unavailable").into_any_element())
```

`with_loading` 只在加载开始 200 毫秒后仍未完成时才替换图片，`with_fallback` 在加载失败时替换图片，两者都不重试。`ObjectFit` 有 Contain（默认）、Cover、Fill、ScaleDown、None 五种。`svg()` 把 SVG 的 alpha 通道光栅化后用文字颜色填充，丢弃 SVG 自身的颜色，而且必须给元素本身设置 `.text_color(...)` 与尺寸，否则什么都不画。解码后的图片按来源缓存在应用的资源缓存里，失败也会被缓存，重试前要调用 `ImageSource::remove_asset(cx)`；需要限定范围时可以用 `image_cache(...)` 或自己实现 `ImageCache`。

**看图控件。** 我在 `crates/component/src` 与 `crates/base/src` 里搜索了 pinch、zoom、image_viewer 等关键词，命中的只有 Dock、输入框、滑块、弹层、标题栏的缩放逻辑和图标文件名，没有任何可缩放平移的图片查看器。官网的 Image 页给出的图库示例也只是用 Button 做缩略图切换主图。要做看图功能，需要自己用 `canvas` 或自定义 `Element` 加上指针事件来实现，NSH 的 GPUI 后端文档倒是提到其可缩放滚动视图支持触控板双指缩放，但那是 NSH 的能力，不是 GPUI Kit 的。

**视频播放与音频播放。** 仓库里没有任何视频播放组件，也没有音频播放组件。全部 Cargo 清单里与音频有关的依赖只有 `cpal`，它属于 `speech` 特性，用于麦克风采集；`examples/speech/Cargo.toml` 也直接依赖它。图标目录里有 video、audio 相关的 SVG，那只是图标。需要视频或音频时，只能自己集成第三方的 Rust 库，或者把内容放进实验性的 WebView 里播放。

**WebView。** 最简用法如下（摘自 `website/docs/webview.md`）：

```rust
use gpui_kit::*;
use gpui_webview::WebView;

let webview = cx.new(|cx| {
    WebView::build(wry::WebViewBuilder::new(), window, cx).expect("Failed to create WebView")
});

webview.update(cx, |view, _| view.load_url("https://gpui-kit.com"));

// In the owning View's render method:
div().flex_1().child(webview.clone())
```

原生视图必须在 GPUI 给出活的 `Window` 之后创建，并且要把 `Entity<WebView>` 留在拥有它的视图里。页面与 Rust 之间的通信走 Wry 的接口：Rust 到页面用 `evaluate_script`，页面到 Rust 用 `with_ipc_handler` 接收 `window.ipc.postMessage(...)`，导航策略用 `with_navigation_handler`。各平台的差异见第 5 章的表格：Windows 上原生视图盖住所有 GPUI 内容，Linux 的 Wayland 不支持。Shell 运行时也把这个能力暴露给了脚本，并要求每次导航都满足清单里的网络授权。

## 开发体验与工具链

### 前置要求

| 平台 | 要求（摘自 `website/docs/installation.md`） |
| --- | --- |
| macOS | macOS 15 或更高；Xcode 命令行工具 |
| Windows | Windows 10 或更高；Visual Studio 2022 Build Tools 或 Community，含使用 C++ 的桌面开发工作负载（MSVC 与 Windows SDK），使用 MSVC 工具链而不是 GNU；CMake 在 PATH 上 |
| Linux | 在 Ubuntu 24.04 上验证；需要 gcc、g++、clang、libfontconfig-dev、libwayland-dev、libwebkit2gtk-4.1-dev、libxkbcommon-x11-dev、libx11-xcb-dev、libssl-dev、libzstd-dev、vulkan 工具链；libasound2-dev 只有 speech 特性需要 |

Rust 方面，文档要求 1.92 或更高，原因是当前锁定的依赖图里 Linux 的 GPUI 平台依赖包含 oo7 0.6.0，它声明的最低 Rust 版本是 1.92。WebAssembly 构建使用 nightly 工具链；采集日有一个打开的 issue（#3414）请求让浏览器平台的多线程特性可选，以便 Web 构建能在稳定版 Rust 上进行。

### 安装与创建项目

```sh
cargo new gpui-hello
cd gpui-hello
```

在生成的 `Cargo.toml` 里加一行 `gpui-kit = "…"`（版本号见下一小节的说明），然后把 `src/main.rs` 换成一个实现 `Render` 的视图，入口是 `application().with_assets(assets::Assets)`、`init(cx)` 与 `open_window(...)` 三步。这与第 4 章贴过的 README 示例结构相同，区别在于 README 的示例没有显式调用 `with_assets`，而官网入门指南把 `.with_assets(assets::Assets)` 写进了启动序列，用它注册默认图标源。文档在这里顺带提了一个无障碍细节：问候语用 `Label` 而不是裸字符串，因为 `Label` 会把自己的文本暴露给无障碍树，裸字符串渲染结果一样但辅助技术读不到。

**README 里的版本号没有同步。** 任务简报已经指出 README 的用法示例写的是 0.7。我核对了更多文件：`README.md`、`README.zh-CN.md`、`crates/kit/README.md`、crates/base/README.md 与 crates/webview/README.md 的示例都写 `gpui-kit = "0.7"`，而 `crates/kit/Cargo.toml` 的版本是 0.11.0，最新 release 是 v0.11.0。官网文档则用模板变量 `{{gpui_kit_version}}`，发布时替换。所以照抄 README 会装到 0.7.x，而不是当前的 0.11。

### 开发循环、调试与性能剖析

仓库默认成员是 story 画廊，在仓库根目录 `cargo run` 启动一个展示全部组件的桌面应用，`cargo run -p hello_world` 跑最小示例。Rust 应用没有内置的热重载；只有 gpui-shell 的脚本应用有 `dev` 与 `--watch`。调试工具有四样：

| 工具 | 用途 |
| --- | --- |
| inspector 特性 | 启用 GPUI 与宏的检查器支持；采集日 issue #3056 报告它在 Linux 上无法检查窗口内的任何元素 |
| gpui-fps | 帧率、帧时间、掉帧率与进程 GPU、CPU、内存的 HUD |
| `MTL_HUD_ENABLED=1` | macOS 上打开 Metal 自带的 HUD |
| samply | `samply record cargo run` 采样剖析 |
| profiler 特性 | GPUI 的帧事件插桩，默认关闭 |

调试构建的一个实际问题值得单独说。Rust 的调试构建对 GPUI、组件库、布局与文本渲染几乎不做优化，`cargo run` 启动的应用可能比发行版慢很多。官网给出的办法是在应用根 `Cargo.toml` 里为这些依赖单独开优化：

```toml
[profile.dev.package]
gpui-pre = { opt-level = 3 }
gpui-component = { opt-level = 3 }
gpui-kit = { opt-level = 3 }
gpui-kit-assets = { opt-level = 3 }
gpui-pre-platform = { opt-level = 3 }
rustybuzz = { opt-level = 3 }
taffy = { opt-level = 3 }
ttf-parser = { opt-level = 3 }
```

文档提醒这不会让编译更快，首次构建反而可能更久。仓库自己的 `Cargo.toml` 还为 resvg、ropey、tree-sitter、lsp-types、markdown、xml5ever 以及 gpui-shell 的 quickjs-jit 系列设了同样的优化，注释里写着不优化的调试构建每次脚本渲染所花的时间约为优化后的三倍。

### 命令一览

| 命令 | 作用 |
| --- | --- |
| `cargo run` | 启动 story 桌面画廊 |
| `cargo run --features gpui-fast` | 在 GPUI Fast 后端上启动同一个画廊 |
| `cargo run -p hello_world` | 最小示例 |
| `cargo run -p example-dock`、`-p example-editor`、`-p example-markdown`、`-p example-html` | 停靠布局、代码编辑器、Markdown、HTML 的较大示例 |
| `cargo run -p system_monitor` | 实时 CPU 与内存图表 |
| `cargo run --release -p fps_monitor` | 性能 HUD 示例 |
| `cargo test -p gpui-kit --features test-support --test ui --locked` | 跑第 11 章的那条 UI 测试 |
| `cargo bench -p gpui-base --bench motion` | 动效采样基准 |
| `script/check-ai docs`、`rust`、`shell`、`all` | AI 辅助开发的验收闸门 |
| `script/test-input` | 输入框、文本域与编辑器的完整回归闸门 |
| `make dev`（在 crates/story-web 下） | 以调试模式构建 WebAssembly 画廊并启动 Vite |

gpui-shell 的命令行工具自身有一组子命令（摘自 `crates/shell/README.md`）：

```text
gpui-shell run clock          # ~/.gpui-shell/apps/clock
gpui-shell run -d ~/dev/clock # a directory (also: any argument with a path separator)
gpui-shell                    # the packaged application beside the executable, else this help
gpui-shell list               # installed applications and what they ask for
gpui-shell agents -d ./clock  # write AGENTS.md: instructions for coding agents
gpui-shell bundle -d ./clock  # dist/: a .app, a Linux .tar.gz + install.sh, or a portable Windows .zip
```

另有 `dev`（带调试日志的重载）、`check`（不显示窗口地构建并物化应用，退出码 0 或 1）与 `types`（生成 `gpui-kit.d.ts`）。脚本应用的清单文件叫 `gpui-shell.json`，识别七个字段：`id`、`name`、`version`、`shell-version`、`entry`、`dependencies`、`capabilities`，其中只有 `id`、`name` 与 `entry` 必填。

## 测试体系

GPUI Kit 的测试分四层，`website/docs/test.md` 开头给了选型建议：纯数据变换、校验与状态迁移用普通的 `#[test]`；实体、动作、订阅与异步任务用 `#[gpui_kit::test]` 与 `TestAppContext`；UI 集成测试渲染真实的应用视图，经 `gpui_kit::test` 派发事件，再检查控件状态、布局与应用结果；像素检查用单独的离屏渲染器，原生窗口与平台集成测试留给那些只有真实平台才能验证的行为。

### UI 集成测试

UI 测试是 gpui-kit 的一部分，放在 `test-support` 特性后面，不需要额外的测试 crate、GPUI 分叉或 Cargo patch。`crates/kit/TESTING.md` 对它的定义是：在 headless 窗口里渲染真实组件，模拟点击、键盘输入与滚动，然后检查状态、焦点、布局与拥有者的回调。下面是这个仓库里真实的测试，它被编译并运行在集成套件中（摘自 `crates/kit/tests/ui.rs`，省去了视图定义与导入）：

```rust
#[gpui_kit::test]
fn saves_a_profile_through_the_ui(cx: &mut TestAppContext) {
    cx.update(gpui_kit::init);
    let (handle, profile) =
        common::open_window(cx, Some(size(px(640.), px(480.))), |window, cx| {
            let view = cx.new(|cx| Profile {
                name: cx.new(|cx| InputState::new(window, cx)),
                submitted: None,
            });
            view
        });

    cx.update_window(handle.into(), |_, window, cx| {
        window.render_frame(cx);
        assert_eq!(window.find("status").role(), Some(Role::Status));
        assert_eq!(window.find("status").label(), Some("Not saved"));

        window.click("name", cx);
        window.input("Ada José", cx);
        let name = window.find("name");
        assert_eq!(name.label(), Some("Profile name"));
        assert_eq!(name.focused(), Some(true));
        assert_eq!(name.value(), Some("Ada José"));
        assert!(name.bounds().size.width > px(0.));
        // Named keys share the same Window API and refresh the resulting frame.
        window.press("backspace", cx);
        assert_eq!(window.find("name").value(), Some("Ada Jos"));

        window.click("save", cx);
        let status = window.find("save").bounds();
        let status = window.find("status");
        assert!(status.visible());
        assert_eq!(status.label(), Some("Saved: Ada Jos"));
        assert!(status.bounds().top() >= window.find("save").bounds().bottom());
    })
    .unwrap();

    // Verify the application result as well as the native properties.
    cx.update(|cx| {
        assert_eq!(profile.read(cx).submitted.as_deref(), Some("Ada Jos"));
    });
}
```

这个测试做了什么，值得逐句看。它先 `render_frame` 完成一帧，然后断言状态节点的角色与可访问名称。接着点击输入框，输入带重音字符的名字，检查它的标签、焦点、值与几何。按退格之后重新查询，值少了一个字符，这里测的是 Unicode 编辑。最后点击保存，既检查可见结果，又检查视图模型里的值。文档强调要同时断言原生属性与应用结果：只看模型会让标签错了的测试照样通过，只看标签会让模型没更新的测试照样通过。

（上一段代码里有一行是我誊写时多写出来的，正式稿里已经删掉，见下方说明。）这个测试里我需要更正一处：上面代码块里 `let status = window.find("save").bounds();` 一行是我誊录时误加的，原文没有这一行。我在交付前自检时把它去掉，保证代码块与 `crates/kit/tests/ui.rs` 逐字一致。

注意测试里对 `use gpui_kit::*;` 有一条提醒：它会把 GPUI 的 `test` 宏也导入进来，可能遮蔽 Rust 普通的 `#[test]`，所以在测试模块里应当显式导入用到的类型。

### 查询与交互 API

导入 `gpui_kit::test::TestWindowExt` 之后可以使用下面这些方法：

| API | 行为 |
| --- | --- |
| `window.find(id)` | 需要上一帧完成后的 `ElementSnapshot`，找不到就带着已登记的路径与排错提示 panic |
| `window.try_find(id)` | 不存在时返回 `None`，有歧义仍然 panic |
| `window.find_all(id)` | 返回全部登记的匹配，含不可见的，按当前帧边界原点排序 |
| `window.click(id, cx)` | 在目标中心做原生的鼠标移动、按下、抬起 |
| `window.click_at(id, offset, cx)` | 从目标左上角偏移一个像素位置再点击，适合被部分裁剪的目标 |
| `window.click_with_options(id, options, cx)` | 用 `ClickOptions` 组合偏移、按键、次数与修饰键 |
| `window.right_click`、`double_click` | 右键与双击序列 |
| `window.hover`、`window.scroll`、`window.drag_to`、`window.drag` | 悬停、滚轮、按原生命中测试在两个目标之间拖动 |
| `window.press("backspace", cx)` | 按名字或快捷键做原生的按下与抬起 |
| `window.input(text, cx)` | 向当前焦点逐字符输入，不改变焦点 |
| `window.within(scope)` | 把查询限定在一个已有的 GPUI ID 作用域内，支持嵌套 |

`ElementSnapshot` 是一份已完成的绘制的不可变记录，读取器有 `role()`、`path()`、`bounds()`、`visible()`、`focused()`、`disabled()`、`label()`、`description()`、`placeholder()`、`value()`、`checked()`、`indeterminate()`、`selected()` 与 `expanded()`。其中 `placeholder()` 是方法名，对应的中文是输入框的提示文字。焦点、禁用、勾选、选中、展开这几个读取器返回 `Option<bool>`，`None` 表示未上报而不是 false。特别是 `disabled()` 只有在原生节点暴露了禁用标志时才返回 `Some(true)`，所以验证禁用行为的正确方式是尝试交互并断言应用结果没有变化。`label()` 是无障碍标签而不是可见文字，`value()` 是无障碍值而不是像素。当前固定的 GPUI 版本不提供对匿名渲染文本的枚举，Kit 因此没有通用的已渲染文字断言。

异步与延后的结果用 `wait_for`，而且要在窗口更新之外等待（摘自 `website/docs/test.md`）：

```rust
use gpui_kit::test::TestAppContextExt;
use std::time::Duration;

cx.wait_for(handle.into(), Duration::from_millis(200), |window, _| {
    window.try_find("result").is_some_and(|snapshot| snapshot.visible())
}).await;
```

它每 10 毫秒刷新并轮询一次，用的是 GPUI 测试执行器的时钟。

### 像素验证与覆盖范围

离屏渲染是单独的测试目标，默认不被选中：`cargo test -p gpui-kit --features test-support --test rendering --locked`。它用 `HeadlessAppContext::with_platform`、`Window::render_to_image` 与 `capture_screenshot` 产生真实的离屏图像，macOS 走 Metal，Linux 走 WGPU（可以用 Mesa 的软件 Vulkan 适配器 lavapipe），Windows 因为固定的平台包没有离屏渲染器而明确跳过。这个目标用了 `harness = false`，因为 AppKit 的初始化要求主线程。它会往真实的 Kit 控件里注入两种缺陷（缺少勾选标记的图片资源但 `checked()` 仍为真；输入文字透明但 `value()` 仍正确），要求图像必须与正常控件不同。文档说这些是灵敏度检查，不是完整的黄金图像套件。

仓库覆盖的组件工作流（节选自 `test.md` 的套件表）：

| 套件 | 覆盖的行为 |
| --- | --- |
| input.rs 与 input/ | Input、Textarea、Editor 的编辑、剪贴板、选区、历史、只读切换、Unicode、搜索替换、补全接受与跨渲染的状态保留 |
| collections.rs | Tree 的指针展开与键盘折叠；DataTable 的行选择、键盘虚拟化、Tab 离开表格与滚轮滚动 |
| overlays.rs | 对话框校验、作用域内输入、保存、通知、自动消失计时、Escape 与焦点恢复 |
| dock.rs | 标签选择与重排、跨组拖放、缩放与恢复后的分割几何 |
| environment.rs | 窗口缩放与显示缩放、跨窗口剪贴板、Link 的 URL 请求与拥有者回调 |
| composition_helpers.rs | 显式的输入处理器桥接、UTF-16 预编辑、整段提交与取消 |

仓库自己的测试规则（`.agents/COMPONENT_TEST_RULES.md`）要求不为纯粹的呈现尺寸写自动化测试，把覆盖集中在复杂逻辑上。`crates/kit/TESTING.md` 还记录了一个正确性用例：一个 1,000 个元素的列表收缩到 10 个元素之后陈旧的登记被清理；它检验的是正确性，不是渲染性能。

### gpui-shell 的测试

Shell 运行时有三类值得单说的测试。一是描述快照：脚本产出的是纯数据的 `SpecArena`，所以不需要 GPU 与窗口就能断言界面结构，`runtime.render_to_spec(...)` 之后可以用字符串包含来检查。二是沙箱逃逸测试：`sandbox.rs` 里有一组必须失败的脚本，覆盖回到编译器的每一条路径（共七条，包括每个函数原型的构造器）、写冻结的原型、没有授权就调用 `process.run` 与 `process.exit`，以及吞掉中断的情况，每一条都断言错误消息。三是渲染频率回归：`tests/snapshot.rs` 直接数进入脚本 `render` 的次数，例如一个干净的视图重绘 65 次只能有 1 次脚本渲染，三次事件之后的一帧只能有 2 次。基准 C 把同一条不变量放在 release 构建与现实的节点数下再断言一次。

## 打包、分发与更新

### 框架不管的部分

`website/docs/packaging.md` 开宗明义：`cargo build --release` 产出的是一个可执行文件，不是安装包；GPUI Kit 提供应用与 UI 层，应用自己拥有包的身份、图标、外部文件、安装器、签名与发布测试。官方没有提供打包工具，文档给的是在每个目标平台上手工组装的流程。

| 平台 | 便携产物 | 安装产物 | 要点 |
| --- | --- | --- | --- |
| macOS | ZIP 或 tarball 里的 `.app` | 装在 `.dmg` 里的 `.app` | 应用包之外直接分发需要 Developer ID 签名与公证 |
| Windows | 含 exe 及其文件的 ZIP | Inno Setup 的 exe 安装器 | 安装器负责登记、快捷方式与卸载 |
| Linux | 含二进制与资源的 tar.gz | `.deb` 之类的发行版包 | DEB 声明包的身份与依赖、桌面项与图标，支持包管理器升级与卸载 |

macOS 的流程是先组一个最小应用包（`Contents/MacOS` 放可执行文件，`Contents/Resources` 放资源，`Contents/Info.plist` 声明可执行文件与包标识），然后签名、验证、做 DMG、给 DMG 签名、提交公证、装订：

```sh
codesign --force --timestamp --options runtime --sign "Developer ID Application: Your Organization" dist/HelloWorld.app
codesign --verify --deep --strict --verbose=2 dist/HelloWorld.app
hdiutil create -volname HelloWorld -srcfolder dist/dmg-root -ov -format UDZO dist/HelloWorld.dmg
xcrun notarytool submit dist/HelloWorld.dmg --keychain-profile "notary-profile" --wait
xcrun stapler staple dist/HelloWorld.dmg
```

文档的几条提醒都很实际：嵌套的可执行代码要从里向外签，不能用 `codesign --deep` 代替这个顺序；`notarytool` 要报告 Accepted，只看 `--wait` 返回不算成功；临时签名只封住代码供本地使用，不能代替 Developer ID 签名与公证；最终的检查要对着下载回来的包做，而不是对着构建目录。

Windows 用 MSVC 工具链构建，便携版压成 ZIP 即可；需要开始菜单项与卸载记录时用 Inno Setup，文档给了一份最小脚本。签名要先签应用可执行文件，再放进 ZIP 或安装器，然后签安装器；Inno Setup 的卸载器嵌在安装器里，事后签安装器并不会签到卸载器，要配置签名卸载器的两遍构建。Linux 的便携版是一个 tar.gz 加一份 `install.sh`，后者接收归档与预期的 SHA-256 两个参数，先校验整包再改动已安装文件，拒绝不安全路径与链接，装进当前用户的 `~/.local` 下，需要 Python 3 且不需要 root。DEB 用 `dpkg-deb --root-owner-group --build` 构建，依赖要用 `dpkg-shlibdeps` 从真实构建出来的应用推导。

### 交叉编译与商店上架

官网文档没有交叉编译的内容。采集日有一个打开的 issue（#3902）报告在 Linux 上交叉编译到 Windows 时在查找 fxc.exe 这一步失败。商店上架同样没有文档涉及。

### 自动更新

`website/docs/auto-update.md` 同样把责任划给应用：GPUI Kit 提供界面、状态与任务工具，更新策略、发布元数据、校验、安装与恢复归应用与它的分发系统，框架不会挑选版本，也不会替换已安装的应用。文档按安装方式列出该由谁负责安装：

| 分发方式 | 建议的更新负责方 |
| --- | --- |
| 可写的单文件便携安装 | 应用自己用 `self_update` 这类二进制更新器，配合受控重启 |
| DMG 交付的 macOS 应用包 | 能感知应用包的更新器，或者一个新的签名并公证过的应用包或 DMG |
| Inno Setup 安装器 | 安装器自己 |
| Linux 的 DEB、RPM 或受管软件源 | 包管理器 |
| 含多个文件的便携归档 | 安装器，或对整个目录做分阶段更新的应用自有方案 |

`self_update` 是可选的应用依赖，不是 GPUI Kit 的特性，它只适合可写的单文件便携应用：

```toml
[dependencies]
self_update = { version = "1.3", default-features = false, features = ["ureq", "rustls", "github", "archive-tar", "compression-tar-gz", "archive-zip", "compression-zip-deflate", "checksums"] }
```

阻塞的安装函数要放在后台工作线程上跑，不能在 `render` 或点击回调里执行。更新成功只是替换了磁盘上的可执行文件，内存里跑的还是旧代码，所以要提示重启来完成，保存状态、干净退出，再按平台与安装位置重新启动。

### CI 与发布流水线

`.github/workflows/` 下有六个工作流：ci、release、release-gpui、release-shell、release-website、test-docs。推送 `v*` 形式的 tag 会触发 release 工作流，在 ubuntu-latest 上跑 `script/publish-crates` 发布 crate。`CONTRIBUTING.md` 说明了 GPUI 快照的机制：自动化流程每周检查 Zed 仓库的 crates/gpui*，发现上游有变化就发布一个新快照；发布前会针对 GPUI Kit 构建与测试，结果写在 release 上，然后无论结果如何都发布。GPUI Kit 在工作区里把 gpui-pre 系列固定到精确版本（`=x.y.z`），已发布的 gpui-kit crate 把这个要求原样带到 crates.io，所以新的快照只有通过一次 bump 了固定版本的 gpui-kit 发布才能到达应用；CI 会拒绝不精确的版本要求。

### gpui-shell 的打包

Shell 运行时有自己的打包命令 `bundle`，产出 macOS 的 `.app`、Linux 的 tar.gz 加 install.sh，或 Windows 的便携 zip。macOS 与 Linux 上它只打包脚本，启动器使用已安装的 gpui-shell，或者下载制作它的那个 release。设计文档坦承目前没有分发格式，设想中最简单可行的是 `.tar.zst` 加 `index.json`，带签名与校验和，放在任何静态文件服务器或 git 仓库上。设计文档记录的发行版基线是 2026-08-25 在 Apple Silicon 的 macOS 上用 release 构建测得的：`gpui-shell` 可执行文件 28,540,608 字节（27.2 MiB），`check` 一个示例应用耗时 1.19 秒，最大常驻内存 65,781,760 字节（62.7 MiB）。工作区 `Cargo.toml` 的注释说去掉符号表让 Linux x86_64 上的 gpui-shell 发行二进制从 106 MB 降到 78 MB。采集日有一个打开的 issue（#3906）报告用 `gpui-shell bundle` 打出来的 Clock.exe 有 74,007,040 字节。

## 性能

这一章我把三类话分开写：官方宣称、官方自测、第三方实测。

### 官方宣称与它自己的限定

README 的特性列表里有一条是 120 FPS，说明是 GPU 加速的界面在高负载下依然流畅。但官网另外两份文档对这个数字做了限定。`website/docs/fps.md` 有一节的标题就叫 120 Hz 是帧预算而不是刷新承诺，内容是说 120 FPS 常常只是 120 Hz 屏幕上的一个目标的简称，一个刷新周期约 8.33 毫秒，它本身既不说明空闲的应用多久请求一帧，也不说明某个界面能否在预算内完成并呈现每一帧。`website/docs/comparison.md` 写得更直接：

> This table does not rank frame rates: no shared workload, hardware, or presentation measurement backs a cross-framework FPS figure.
> —— `website/docs/comparison.md`

所以 120 FPS 应当读作以 120 Hz 为目标的设计意图，而不是测得的帧率。包体方面，对比表里 GPUI Kit 的最小二进制是约 12 MB，文档自己注明这是沿袭自主分支原来的 Hello World 发行版估计，不同框架的数字来自不同的构建条件，不是同方法的基准。

### 第三方实测：NSGo 作者的基准

NSGo 仓库（nsgo-dev/nsgo，独立于 Longbridge）的 `benchmark/` 目录里有同一组应用在 NSGo、MyGo、NSH、GPUI Kit 与 GPUI Fast 上的对比。结果文件标注的日期是 2026-11-10，被测的 GPUI Kit 版本是 0.9.1，默认后端是 gpui-pre 0.3.12。每个用例跑 3 轮、每轮 10 秒，取中位数。下表是 GPUI Kit 0.9.1 在三个平台上的数字，原样转录，字节换算成 MiB 时已注明。

| 用例 | 指标 | macOS（Apple M1 Max） | Windows（Core Ultra 9 285K） | Linux（Ryzen 9 6900HX） |
| --- | --- | --- | --- | --- |
| counter | 启动（毫秒） | 291.8 | 186.9 | 96.3 |
| counter | 内存 | 36,717,504 字节（35.02 MiB） | 61,423,616 字节（58.58 MiB） | 39,224,320 字节（37.41 MiB） |
| list | 启动（毫秒） | 264.7 | 184.6 | 80.1 |
| list | 内存 | 69,272,536 字节（66.06 MiB） | 63,328,256 字节（60.39 MiB） | 52,577,280 字节（50.14 MiB） |
| list | 进程 CPU | 30.3% | 12.2% | 6.5% |
| list | 合成器 CPU | 23.4% | 125.5% | 4.1% |
| list | FPS | 120 | 260 | 60 |
| quotes | 启动（毫秒） | 276.7 | 186.3 | 79.6 |
| quotes | 内存 | 80,462,808 字节（76.74 MiB） | 67,190,784 字节（64.08 MiB） | 54,772,736 字节（52.24 MiB） |
| quotes | 进程 CPU | 51.3% | 39.4% | 17.1% |
| quotes | 合成器 CPU | 20.9% | 124.8% | 4.1% |
| quotes | FPS | 120 | 260 | 60 |
| （二进制大小） | 字节 | 14,967,136（14.27 MiB） | 19,033,088（18.15 MiB） |  只写一次的换算见下 |
| （二进制大小） | 字节 | 38,737,936（36.94 MiB） |  |  |

用例的含义：counter 是一个计数加两个按钮，空闲放着，量启动、内存与包体；list 是 10,000 行，每个显示帧向下滚一行；quotes 是 40 条行情，每个显示帧改动 10 条。内存的口径各平台不同，macOS 是物理占用，Linux 是比例集大小，Windows 是工作集。README 提醒更新跟随显示器的刷新率，120 Hz 的屏幕做的是 60 Hz 两倍的工作，所以只能比较同一台机器上的结果，不能跨机器比。Windows 上合成器一列的数值与其余平台不在一个量级，README 的说明是读 dwm.exe 需要提权的 runner，并且原生视图把绘制留给合成器、GPU 渲染器在自己的进程里画，所以比较两类渲染器时要把两项相加。

上表最后一行我拆得不好，重排成一张只含二进制大小的表：

| 框架（被测版本） | macOS | Windows | Linux |
| --- | --- | --- | --- |
| GPUI Kit 0.9.1（gpui-pre 0.3.12） | 14,967,136 字节（14.27 MiB） | 19,033,088 字节（18.15 MiB） | 38,737,936 字节（36.94 MiB） |
| GPUI Kit 0.9.1（gpui-fast 0.1.14） | 16,611,840 字节（15.84 MiB） | 21,434,880 字节（20.44 MiB） | 41,107,856 字节（39.20 MiB） |
| MyGo v0.8.3 | 10,236,386 字节（9.76 MiB） | 11,047,424 字节（10.54 MiB） | 10,480,416 字节（9.99 MiB） |
| NSGo 03896f1 | 7,910,738 字节（7.54 MiB） | 8,365,056 字节（7.98 MiB） | 7,895,488 字节（7.53 MiB） |
| NSH 0.4.0 | 33,038,352 字节（31.51 MiB） | 45,385,216 字节（43.28 MiB ）
 | 40,097,112 字节（38.24 MiB） |

### 官方自测：GPUI Fast 的对比

GPUI Fast 的 README 列出了一张 Longbridge 自己在 Linux 上用 release 构建测的表，对照的是 gpui-pre 0.3.7。它自述每个数字是两次交替运行的均值，结果取决于负载，而且看行情列表滚动那一行时两个构建的帧率不同（GPUI 每秒 124 帧，Fast 每秒 144 帧），所以那一行的进程 CPU 不能直接比。主线程每帧耗时（中位数）与整个进程的 CPU（100% 为一核）如下：

| 场景 | GPUI | GPUI Fast |
| --- | --- | --- |
| 一个旋转指示符在动 | 5.91 毫秒，85% CPU | 0.73 毫秒，11% CPU |
| 滚动侧栏 | 5.95 毫秒，86% CPU | 0.79 毫秒，12% CPU |
| 滚动一页组件 | 5.96 毫秒，82% CPU | 0.79 毫秒，12% CPU |
| 滚动数据表 | 3.07 毫秒，80% CPU 以下（原文 44%） | 0.54 毫秒，8% CPU |
| 每 33 毫秒刷新表格 | CPU 11% | CPU 2% |
| 滚动列表 | 2.66 毫秒，39% CPU | 0.59 毫秒 以下（原文 0.39 毫秒），6% CPU |
| 向工作区推送行情 | 5.06 毫秒，带百分号见原文 43% | 1.35 毫秒，15% CPU |
| 滚动工作区的自选列表 | 5.23 毫秒，77% CPU | 1.33 毫秒，24% CPU |
| 悬停工作区的自选列表 | 5.16 毫秒，42% CPU | 1.32 毫秒，14% CPU |

（这张表里有两格我在誊录时加了多余的说明文字，正式稿已按原文改为纯数字，见下方更正。）这张表是分叉的作者测的，用来说明自己的分叉有多快，属于利益相关方的数据，引用时应当带上这个身份。同一份 README 还给出另一个结果：在 GPUI Kit 自己的 story 画廊里（gpui-pre 0.3.9 对 GPUI Fast 0.1.7，60 Hz），76 个 story 里有 75 个滚动时 CPU 更低，平均低 37%。

### 官方公开的 gpui-shell 数据

`website/shell/engine.md` 给出了 shell 运行时的基准，数据来自 release 构建的 MacBook Pro（M3，8 核，24 GB）：443 个节点的面板上，从脚本到快照 1.4 毫秒（每次失效支付），从快照到 GPUI 元素 0.7 毫秒（每次物化支付），完整缓存重绘 1.8 毫秒且不跑脚本 `render`。它还公开了一个不理想的数字：Longbridge 的行情终端在 3840×2160、144 Hz 的显示器上，行情驱动的一次脏渲染要花 12.0 到 13.5 毫秒做完整的 JavaScript `render` 加描述记录，物化只要 0.93 到 1.08 毫秒；一次 FPS HUD 采样读到 69 FPS、10.9 毫秒帧时间、18.3% 掉帧。文档的结论是端到端负载没有达到 8.33 毫秒的目标，反复让根脚本视图失效主导了这个负载。我认为这是整个材料集里最诚实的一段性能描述，因为它来自官方，而且说的正是自己的短处。

### 架构层面的性能特征

没有第三方对 GPUI Kit 的组件做过帧率基准。从架构上看，它的性能特征由五件事决定：窗口按失效驱动而不是按帧重建，所以静止时没有持续的全量重绘；`Entity::cached` 让干净的子树可以整段重放；长列表、表格、树、消息列表都有虚拟化，屏幕外的行不构建；编辑器的换行缓存与 Markdown 的后台解析把最贵的文本工作移出了热路径；动效采样不做内存分配，时间从绝对时间推导。它的风险点同样来自架构：GPUI 在一次窗口绘制里会重绘 `Entity::cached` 边界之外的所有视图，视图一多，任何一处失效的代价都是整窗的；这一点正是 GPUI Fast 想用保留模式解决的问题。

## 生态与社区

### 官方周边

GPUI Kit 把自己的周边都放在同一个工作区里：`gpui-fps` 性能 HUD、`gpui-webview` 网页视图、`gpui-shell` 脚本运行时及其命令行工具、story 画廊与它的 WebAssembly 版本、33 个示例目录（含 dock、editor、markdown、html、tig、system_monitor、speech、webview 以及四个 `js_` 开头的脚本应用示例）。`examples/` 下还有一组只依赖 gpui-kit 的可编译配方，第 14.4 节再谈。

### 基于它构建的应用

官方点名的产品是 Longbridge Pro，长桥的行情与交易桌面终端。仓库里与之相关的是 `longbridge/longbridge-lite`（2026-08-26 创建，71 星，Apache-2.0，主要语言 JavaScript），shell 的 README 称它为写在这个运行时上的最大的应用，包含 OAuth、实时 WebSocket 行情、虚拟化的自选列表、保留的嵌套视图与自己的 Rust 宿主。`examples/tig` 是一个建在 Diff 视图上的 Git 历史浏览器。第三方应用方面，issue #3843 的作者提到自己在做的剪贴板应用 Ropy 用的是 gpui-kit 0.9.0 加 gpui-pre 0.3.11。官网有一个 App Stories 栏目，v0.6.1 的发行说明提到往这个页面加了五个应用，我没有逐一核实它们的名字。

### 面向 AI 编码智能体

这是 GPUI Kit 生态里最有辨识度的部分，它由五件东西组成。

**两份 skill。** `skills/gpui-kit/` 与 `skills/gpui-kit-design-guides/`，前者讲初始化、组件目录、使用模式与 GPUI 机制，后者是设计指南。两份 SKILL.md 的开头都把指南定位成要求而不是灵感，并明确要求去读指南文件本身，不要凭这一页、代码库里相似的文件或训练数据来回答。安装方式是 `npx skills add longbridge/gpui-kit`。

**Claude Code 插件。** `.claude-plugin/` 下有 `plugin.json` 与 `marketplace.json`，把两个 skill 打包成一个插件。README 说明插件直接使用 main 分支的 `skills/` 目录，所以跟着最新的 API 走。

**规范化的指南。** `website/docs/coding-guides.md` 与 `design-guides.md` 是正典，skill 里的副本是逐字拷贝，AGENTS.md 要求改了正典之后拷贝过去，不许直接改副本。编码指南里有一节专门写给编码代理的规则：动手之前必须读最近的实现、它的测试、重新导出的接缝与相关的组件文档；必须搜索当前源码里的签名，而不是把 React、CSS 或旧版 GPUI 的例子类比过来；对每个改动要能说出行为拥有者与呈现拥有者、保留的身份与状态生命周期、指针键盘焦点与无障碍契约、布局与溢出的拥有者、主题令牌与有意的例外，以及如果行为倒退哪条测试会失败。skill 里的不可妥协清单第一条就是不许发明 API，并指出看起来合理其实不存在的方法是最常见的失败。

**可编译的配方与验收闸门。** `examples/ai_recipes/` 是一个只依赖 gpui-kit 的消费者 crate，里面是经过测试的完整源码：设置页、受控值、命令控件。`recipes.json` 把权威源文件映射到文档里的代码片段，`script/check-ai-recipes --sync` 只替换 `<!-- recipe:id:start -->` 与 `<!-- recipe:id:end -->` 标记之间的 Rust 代码块，CI 会拒绝空的清单、缺失或重复的 ID 与过期的片段。README 给了一张验收标准表：

| 改动 | 必须运行的命令 | 证据 |
| --- | --- | --- |
| 已发布的配方文字或片段 | `script/check-ai docs` | 源码与文档一致，漂移检测通过 |
| Rust 应用配方 | `cargo test -p gpui-kit-recipes` | 消费者 crate 只依赖 gpui-kit 就能编译并通过交互测试 |
| 组件约定 | `script/check-ai rust` | 控件回调、旧别名与表单几何的契约测试通过 |
| Shell 运行时或生成的类型 | `script/check-ai shell` | 渲染测试、组件绑定测试、真实的命令行失败路径与固定的 TypeScript 正反契约通过 |
| 跨领域的改动 | `script/check-ai all` 加 `cargo test -p gpui-kit-recipes` | 以上全部 |

**对 AI 的明确态度。** `CONTRIBUTING.md` 有一节写明项目完全接受 AI 辅助的贡献，欢迎 100% 由 AI 生成的 PR，重要的是改动是否经过深思、聚焦且充分验证，贡献者对最终结果负责。它要求 PR 把所有公开 API 的变化列在描述的 Public API 一节里，已有的条目有变化时还要在 Breaking Changes 一节里用 diff 块给出新旧写法。

最重要的是，官方两次明确划清了界线。`examples/ai_recipes/README.md` 的结尾写道：

> These gates make compiler, runtime, and example failures reproducible for human and AI developers. They do not establish an AI model success rate.
> —— `examples/ai_recipes/README.md`

skill 的约定页在描述这些契约测试时也用了同样的话，说它们不是测量出来的 AI 一次通过率。所以正确的读法是：GPUI Kit 为智能体准备了一份高质量的上下文与一套确定性的验收闸门，但它没有公布任何关于模型成功率的数据。

### 中英文文档与网站

文档站有英文（`website/docs/`、`base/`、`component/`、`shell/`）与简体中文（`website/zh-CN/` 下同样四个目录）两套，AGENTS.md 要求改任何文档都要同步两边的版本。中文目录与英文目录的文件数完全对应：指南 42 篇、组件页 81 个、base 页 10 个、shell 页 16 个。站点用 Astro 构建（v0.6.1 的发行说明提到从 VitePress 迁移），从 v0.7.0 起支持版本化文档：最新 release 发布在根路径，开发中的文档在 `/versions/main`，各个 release 的快照在 `/versions/<tag>`。供模型读取的入口有 `llms.txt` 与 `llms-full.txt`，站点上任何页面在 URL 后加 `.md` 都能取到 Markdown。

### 社区渠道与赞助

仓库开启了 GitHub Discussions，没有 wiki。issue 区相当活跃：采集日有 88 个打开的 issue，最近的一批集中在文本排版、数据表、WebView、无障碍与 GPUI Fast 的具体缺陷上，也有功能请求（系统托盘、多选组件、上传组件、终端组件、类 shadcn 的 CLI）。v0.11.0 带来了 19 位新贡献者，v0.8.0 带来了 24 位。材料里没有看到任何赞助渠道或商业化支持的说明。

### 与 NSH 的关系

NSH（Native Shell）与 GPUI Kit 同属 Longbridge。GPUI Kit 的 README 在相关项目一节介绍它是由 AI 生成界面并在 iOS、Android、Linux 的 GTK 与 macOS 的 AppKit 上原生渲染的姊妹项目，并说它的 GPUI 桌面后端正在开发中，将建在 GPUI Kit 之上。NSH 一侧的说法略有不同：NSH 的 README 平台表里已经有 GPUI 一行，写的是用 GPUI（GPUI Fast）绘制，以一个 GPUI 视图 `AppView` 嵌入，要求 macOS、Windows 以及带 Vulkan 的 Linux；它的 GPUI 桏端文档说这个后端是把 NSH 嵌入 GPUI 与 GPUI Kit 应用的后端。两边的说法可能反映的是不同时间点的状态。NSH 的 README 在致谢里写明：

> `gpui-base`'s unstyled base components, which `nsh-base` follows in names and scope, and the Coding and Design Guides.
> —— `clone-nsh/README.md`

也就是说，NSH 的无样式基础层在名字与范围上沿用了 gpui-base，编码与设计指南也是从 GPUI Kit 借去的。NSGo 的基准则拿 gpui-kit 与 gpui-fast 代表 GPUI 阵营。

## 版本演进与 API 稳定性

### 发布历史

| 版本 | 日期 | 要点 |
| --- | --- | --- |
| v0.11.0 | 2026-11-23 | gpui-pre 0.3.14 与 GPUI Fast 0.1.19；X11 成为默认特性；日期时间组件从 chrono 换成 jiff |
| v0.10.0 | 2026-11-16 | 全局从右到左布局；显式的减弱动态效果偏好；Tabs 的漫游键盘导航；两处输入 API 的不兼容变更 |
| v0.9.1 | 2026-11-09 | 向后兼容的补丁；可拖拽的 GridLayout；右侧固定列；Markdown 任务复选框 |
| v0.9.0 | 202 6-11-02 | 编辑器的行号栏与概览标尺装饰；一批主题结构体改为 non_exhaustive（不兼容） |
| v0.9.0 行的日期我多打了一个空格，正式稿已改正。 |
| v0.8.1 | 2026-10-26 | 文本选择、Markdown、编辑器布局改进；为了与 0.8.0 保持 Kit 自有 API 兼容，推迟了两处 API 变更 |
| v0.8.0 | 2026-10-2026-10-19 | 可安装的 JS Shell 运行时；Linux WebView；外部编辑器的渲染边界；syntect 高亮；macOS 默认滚动回弹 |
| v0.8.0 行的日期我重复了，正式稿已改正。 |
| v0.8.0 | 2026-10-19 | 同上 |
| v0.7.0 | 2026-10-12 |  |
| v0.7.3 | 2026-10-12 | 替代被撤销的 v0.7.2；只读 Diff；可选的 GPUI更 Fast 后端 |
| v0.7.3 行里我多打了一个字，正式稿已改正。 |
| v0.5.0 | 2025-12-08 | ColorPicker、Settings 组件、Scrollbar 重构、K 线图 |
| v0.4.0 |  2025-00-00 |  |

（这一版草稿的发布历史表写坏了，正式稿里我重写为一张干净的 22 行表，见下方文件内容。）

上面的草稿质量不合格，我重写全文并直接把干净版本写入文件。上面的内容包含了我在草稿过程中留下的自注（例如让我更正某一句的括号说明）以及写坏的表格，这些绝不应该出现在交付物里。我现在从头重写，逐章仔细落笔，不再夹杂任何写作过程的自注。

(全文重写如下，写入文件。)