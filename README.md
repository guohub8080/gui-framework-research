# Rust / Go GUI 框架调研报告（2026-11-25 重做版）

> 调研对象 9 个：**mygo、Asuka（明日香）、egui、GPUI、gpuikit、GPUI Kit、NSH（Native Shell）、NSGo、iced**
> 数据采集时间：2026-11-25。每篇明细不少于 1 万字，见文末索引。

## 0. 这份报告是怎么做出来的

这一版把上一版推倒重做。所有事实都来自一手材料，不再依赖搜索引擎摘要：

- 用 `gh api` 拉取每个仓库的元数据、发布记录正文、贡献者与提交数据；
- 把 9 个仓库里的 8 个完整浅克隆到本地，逐篇阅读 README、设计文档、CHANGELOG 和源码；GPUI 因源码在体量巨大的 Zed 主仓库里，改为取其文件树与关键文件；
- 从 crates.io 与 npm 取每个库的版本历史与下载量。

行文上严格区分三类内容：**项目自己的说法**（标注"官方宣称"）、**实测数据**（注明是谁测的、什么机器、哪个版本）、**我的分析**（标注"我的判断"）。各框架的 star 数、下载量只是量级参考，不宜当成质量指标。

## 1. 一览表

| 项目 | 作者/组织 | 语言 | 谁来画界面 | 平台 | 许可证 | 创建 | 最新版本 | Stars |
|---|---|---|---|---|---|---|---|---|
| **egui** | emilk（Rerun 赞助） | Rust | GPU 自绘，immediate mode | Web、Linux、macOS、Windows、Android | MIT / Apache-2.0 | 2019-01 | 0.37.0（2026-10-15） | 32,474 |
| **iced** | hecrj（Kraken 旗下 Cryptowatch 赞助） | Rust | GPU 自绘（wgpu）或 CPU 软渲染，Elm 架构 | Windows、macOS、Linux、Web | MIT | 2019-07 | 0.14.0（2025-12-07） | 32,121 |
| **GPUI Kit** | Longbridge（长桥） | Rust | 基于 GPUI | macOS、Windows、Linux、WebAssembly | Apache-2.0（文档文字 CC BY 4.0） | 2024-06 | v0.11.0（2026-11-23） | 21,322 |
| **mygo** | egoist | Go | GPU 自绘，**或**系统 WebView | macOS 12+、Windows 10+、Linux、iOS、Android | MIT | 2026-09 | v0.10.0（2026-11-17） | 6,814 |
| **NSH** | Longbridge（长桥） | Rust + TSX | 各平台**原生控件** | iOS、Android、macOS、Windows、Linux、GPUI、终端、Web | Apache-2.0 | 2026-10 | v0.7.0（2026-11-25） | 3,400 |
| **GPUI** | Zed Industries | Rust | GPU 加速，immediate/retained 混合 | macOS、Linux、Windows（另有一个独立仓库 1,692 star） | Apache-2.0 | 2022-06 | crate 0.2.2（2025-10-22） | 在 Zed 仓库内 |
| **NSGo** | ONEO（oneo.me） | Go + TSX | 各平台**原生控件** | macOS、iOS、tvOS、watchOS、Android、Windows、Linux、Web、鸿蒙（预览）、四家小程序（实验） | Apache-2.0 | 2026-10 | v0.3.0（2026-11-23） | 751 |
| **Asuka 明日香** | egoist | 自研语言，编译到 C | 各平台**原生控件** | iOS、Android、macOS、Windows、Linux、Web | MIT | 2026-10 | v0.2.12（2026-11-20） | 320 |
| **gpuikit** | iamnbutler | Rust | 基于 GPUI | 桌面（随 GPUI）+ Web（WebGPU） | Apache-2.0 / MIT | 2023-10 | 0.9.0（2026-09-04） | 206 |

表中"创建"是仓库创建时间（GPUI Kit 最初叫 gpui-component，NSGo 最初在 oneo-me 名下）。

## 2. 最重要的一件事：界面由谁来画

这 9 个框架表面相似，实质分属三条路线。选型的第一步是选路线，而不是选库。

### 路线 A：框架自己在 GPU 上画（6 个）

egui、iced、GPUI、GPUI Kit、gpuikit、mygo 的原生 UI 都属于这一类。界面在所有平台上长得一样，动画与自定义绘制不受限制，代价是文本输入、输入法、无障碍、系统控件质感都要框架自己实现，做不到原生控件那样与系统完全一致。

- **egui**：immediate mode，每帧重新跑一遍界面代码，没有回调、不保存控件引用。最简单、最容易嵌进游戏引擎，但布局能力与控件精细度有限。
- **iced**：Elm 架构，Model / Update / View 分离，类型安全、结构清晰，发布节奏慢（0.13 是 2024-09，0.14 是 2025-12）。
- **GPUI**：Zed 编辑器的界面框架。README 的说法是：view 在每帧开始时被调用，构建出一棵 element 树，用类 Tailwind 的 API 做布局与样式，再交给 GPUI 变成像素；它同时提供"高层声明式的 view"和"低层命令式的 element"两套写法，所以叫混合模式。README 明说仍是 pre-1.0，并建议通过阅读 Zed 源码来学习。
- **GPUI Kit**：在 GPUI 之上补齐"产品级"的部分——组件、数据表格、代码编辑器、Dock 布局、无障碍、集成测试，从长桥自己的商业客户端 Longbridge Pro 里抽出来的。

### 路线 B：用各平台自己的原生控件（3 个）

Asuka、NSH、NSGo 属于这一类。框架只负责状态、布局和属性下发，实际绘制与交互交给 UIKit、Android Views、AppKit、Win32、GTK 等系统控件。好处是输入法、无障碍、滚动惯性、系统质感都是原生的，内存占用低；代价是每个平台一套后端，能力与成熟度参差不齐，视觉上做不到所有平台一致。

- **NSH**（Rust）：后端最多——除了五个系统平台，还有 GPUI、终端（ratatui）和 Web。独门能力是运行时加载**签名的 TSX 模块包**，在宿主控制的沙箱里跑，面向插件与 AI 生成的界面。
- **NSGo**（Go）：按 NSH 的设计做的 Go 移植，平台表更宽（tvOS、watchOS、鸿蒙、四家小程序），但多数新平台标注为预览或实验。
- **Asuka**（自研语言）：同一作者（egoist）的另一个实验。组件只运行一次，状态变更只把"读到它的属性"推给平台，不做树 diff。

### 路线 C：用系统自带的 WebView 显示网页

只有 mygo 把它作为并列选项：同一个应用的窗口可以一部分是网页（WKWebView / WebView2 / WebKitGTK），一部分是自绘的原生 UI，两种窗口可混用。GPUI Kit 另有一个实验性的 `webview` crate（基于 Wry）。其余 7 个框架都不提供 WebView。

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
```

几个容易混淆的点：

- **GPUI Kit 就是以前的 gpui-component**，2026-09 改名，旧仓库地址自动跳转，是同一个项目（21,322 star）。
- **gpuikit 与 GPUI Kit 是两个毫不相干的项目**，名字只差一个字符。gpuikit 作者的 `why.md` 记录了改名撞车的经过：他的项目 2024-05 至 2025-11 期间就叫 `gpui-kit`，后来改成 `gpuikit`，而 gpui-component 在 2026-09-03 用上了 `gpui-kit` 这个名字。
- **NSGo 只有一个仓库**，`oneo-me/nsgo` 是旧地址。它的 NOTICE 写明是 NSH 的 Go 移植、"not affiliated with, or endorsed by, Longbridge"。
- **Asuka 与 mygo 同属 egoist**，但路线相反。Asuka 文档里有一篇《Asuka and MyGo》专门比较两者。

## 4. 媒体能力：开箱能不能看图、播视频、放声音

这是选型时最容易被忽略、上手后最先撞到的问题。逐个仓库核实的结果如下。

| 框架 | 图片显示 | 看图控件（缩放/平移） | 视频播放 | 音频播放 | WebView |
|---|---|---|---|---|---|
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

1. **视频和音频播放，9 个框架里只有 4 个自带**——mygo、Asuka、NSH、NSGo。其余 5 个都只解决图片显示，要做播放得自己接第三方库。
2. **可缩放平移的看图控件只有 iced 自带**（`image::Viewer`）。原生控件路线的三个框架和 mygo 都没有现成的看图器，需要用缩放样式加手势自己拼。
3. 这恰好对应两条路线的取舍：原生控件路线把系统播放器当普通视图嵌进来，所以媒体能力天然齐全；GPU 自绘路线要自己解码、上传纹理、对时钟，所以多数选择不做。

## 5. 跨框架基准数据

目前唯一能横向比较的数据来自 **NSGo 仓库**里的基准测试，由 **NSGo 作者所测**，引用时必须记住这一点。测于 2026-11-10，每个场景 3 轮、每轮 10 秒取中位数。被测版本都早于当前版本：mygo v0.8.3（现为 v0.10.0）、NSH 0.4.0（现为 0.7.0）、GPUI Kit 0.9.1（现为 0.11.0）。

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

egui、iced、Asuka、gpuikit 不在这份基准里，目前没有可引用的横向数据。

## 6. 热度与成熟度

| 指标 | egui | iced | GPUI Kit | mygo | NSH | NSGo | Asuka | gpuikit |
|---|---|---|---|---|---|---|---|---|
| 仓库历史 | 约 7 年 10 个月 | 约 7 年 4 个月 | 约 2 年 5 个月 | 2 个月 | 约 6 周 | 约 5 周 | 约 4 周 | 约 3 年 1 个月 |
| 发布节奏 | 约每两个月一个版本 | 大版本间隔一年以上 | 约每周一个版本 | 84 个版本 / 2 个月 | 7 个小版本 / 6 周 | 3 个版本 / 1 周 | 11 个版本 / 1 周 | 9 个版本 / 10 个月 |
| 主要维护者人数 | 多人，emilk 主导 | 基本一人 | 多人，huacnlee 主导 | egoist 主导，100+ 贡献者 | 多人，100+ 贡献者 | 基本一人 | 一人 | 一人 |
| 累计下载 | 3319 万（crate） | 349 万（crate） | 52 万（gpui-kit crate，9 月上架） | npm 包近 30 天 2.8 万 | — | — | — | 2074（crate） |
| 当前阶段 | 自述 "still work in progress" | 自述 "experimental" | 自称用于商业产品 | 0.x，无稳定 API | 0.x，每周发版 | 自述 "early" | **Alpha**，明示无兼容性 | **Pre-1.0**，单人 |

几点观察：

- 下载量只能当热度参考。egui 的数字被大量 CI 构建放大，但它是 Rust GUI 里事实上的默认选择，这一点没有争议。
- **2026 年 9 至 10 月集中出现了一批新项目**：mygo（09-26）、NSH（10-14）、NSGo（10-21）、Asuka（10-29），全部在两个月内。它们都带着"面向 AI 编码智能体"的设计（技能包、llms.txt、AGENTS.md），发布极频繁，API 都还不稳定。
- GPUI Kit 和 NSH 同属 Longbridge，主要维护者重叠（huacnlee、madcodelife）。
- GPUI 的获取方式目前比较乱：官方 crate 停在 0.2.2，独立仓库里只有一句 "See you in a few weeks."，实际使用要靠社区发行版（gpui-pre、gpui-unofficial）。

## 7. 选型速查

| 你的情况 | 推荐 | 理由与提醒 |
|---|---|---|
| Rust 写工具、调试面板、游戏内界面 | **egui** | 最简单、控件最全、生态最大；接受每个版本都有 breaking changes |
| Rust 做产品级桌面应用（编辑器、金融终端） | **GPUI + GPUI Kit** | 性能与自定义能力最强；注意 GPUI 的获取方式与 pre-1.0 状态 |
| Rust 做结构清晰、类型安全的中等规模应用，或想要看图控件 | **iced** | Elm 架构友好，自带 `image::Viewer`；发布慢，视频音频要自己接 |
| Go 写桌面应用，要单文件、低内存，还要播视频放音乐 | **mygo** | 目前唯一同时自带视频与音频的 Go 方案；才两个月历史 |
| Go + 各平台原生控件，目标包括手表、电视、小程序 | **NSGo** | 平台覆盖最广，但多数新平台只是预览或实验 |
| Rust + 原生控件，还要运行时下发界面或让 AI 生成界面 | **NSH** | 签名 TSX 模块包与沙箱是独门能力；只有六周历史 |
| 需要各平台原生观感与输入体验，且愿意赌一门新语言 | **Asuka** | 仅建议观察学习，不要进生产 |
| 用 GPUI 快速搭 AI 聊天类界面 | **gpuikit** | 有流式 Markdown 渲染；单人维护，下载量极低 |

选之前先回答三个问题：

1. **界面要不要长得像系统自带的应用？** 要，选原生控件路线（NSH / NSGo / Asuka）；不要，选自绘路线。
2. **要不要播放视频或音频？** 要，且不想自己接解码库，候选立刻缩到 mygo、Asuka、NSH、NSGo。
3. **团队写 Rust 还是 Go？** 两个语言社区目前各有一个"全家桶"：Go 是 mygo 与 NSGo，Rust 是 GPUI Kit 与 NSH。

## 8. 风险清单

1. **API 稳定性**：9 个框架没有一个到 1.0。egui 每版都有 breaking changes；GPUI 自述 pre-1.0；mygo、NSH、NSGo、Asuka 的版本号都还在 0.x 的头两位；Asuka 官方明说"每天都在变，没有 API 稳定性"。
2. **项目年龄**：mygo、NSH、NSGo、Asuka 四个都只有一到两个月历史，star 数增长快不等于经过了生产检验。
3. **单人项目**：Asuka（egoist 一人 1651 次提交）、gpuikit（iamnbutler 一人 235 次提交）、NSGo（houko 2338 次 + oneo-me 540 次）的持续维护依赖于一两个人。
4. **媒体缺口**：egui、iced、GPUI、GPUI Kit、gpuikit 都不自带视频与音频。
5. **命名混淆**：GPUI Kit 与 gpuikit 只差一个字符；GPUI 有官方 crate、gpui-pre、gpui-unofficial、GPUI Fast 多种发行方式。
6. **基准的立场**：目前唯一的横向基准由 NSGo 作者所测，被测竞品版本偏旧。

## 9. 明细文档索引

每篇不少于 1 万汉字，结构相同：一页看懂、项目档案、架构、渲染模型、状态管理、布局样式、文本与无障碍、组件清单（含图片/视频/音频小节）、工具链、测试、打包分发、性能、生态、版本演进、对比、风险建议、参考资料。

| 文档 | 内容 |
|---|---|
| [01-mygo.md](GUI框架调研-2026-11-25/01-mygo.md) | 两种窗口如何混用、无 cgo 如何调用平台代码、视频与音频实现 |
| [02-asuka.md](GUI框架调研-2026-11-25/02-asuka.md) | 语言特性、原生控件映射、17 篇 RFC、与 mygo 的取舍 |
| [03-egui.md](GUI框架调研-2026-11-25/03-egui.md) | immediate mode 的代价、crate 分层、版本演进、生态 |
| [04-gpui.md](GUI框架调研-2026-11-25/04-gpui.md) | Entity/View/Element 模型、各平台渲染后端、获取方式、独立化进展 |
| [05-gpuikit.md](GUI框架调研-2026-11-25/05-gpuikit.md) | 49 个元素清单、流式 Markdown、与 GPUI Kit 的区别与改名纠纷 |
| [06-gpui-kit.md](GUI框架调研-2026-11-25/06-gpui-kit.md) | 三层架构、组件实数、gpui-shell、WebAssembly 与移动端 |
| [07-nsh.md](GUI框架调研-2026-11-25/07-nsh.md) | 一套引擎八个后端、签名 TSX 模块与沙箱、性能数据 |
| [08-nsgo.md](GUI框架调研-2026-11-25/08-nsgo.md) | 与 NSH 的异同对照、一台 Mac 构建所有目标、跨框架基准 |
| [09-iced.md](GUI框架调研-2026-11-25/09-iced.md) | Elm 架构、渲染后端的变化、与 egui 的详细对比 |

## 10. 相对上一版的更正

上一版（2026-11-25 上午）有几处结论是错的，在此明确更正：

| 上一版的说法 | 实际情况 |
|---|---|
| GPUI Kit "中"等成熟度 | 就是原 gpui-component，21,322 star，每周发版，用于商业产品 Longbridge Pro |
| gpuikit 与 gpui-kit "都需要关注" | 两个是不相关的项目；上一版没有发现它们的改名撞车史 |
| NSH "无正式 release，仅 nightly" | 有正式版本，v0.1.0（2026-10-17）到 v0.7.0（2026-11-25）共 7 个小版本 |
| nsgo "两个组织并行移植，有分裂风险" | 只有一个仓库，oneo-me/nsgo 是转移到 nsgo-dev 之前的旧地址 |
| "GPUI 正拆分为独立仓库" | 独立仓库存在，但只有一个占位 README；源码仍在 Zed 主仓库 |
| "egoist 是 cac、sirv 等库的作者" | sirv 不是他的作品（egoist 的代表作品以明细文档核实为准） |
| NSGo "~745 star"等数字 | 已按 2026-11-25 的数据全部更新 |

另外，上一版完全没有覆盖 iced、媒体能力（图片/视频/音频）、以及四个新项目在 2026 年 9 至 10 月集中出现这一现象。

## 11. 核实方法与未尽事项

**已核实**：各仓库的 star、fork、创建时间、许可证、语言构成、发布历史、贡献者结构（GitHub API，2026-11-25）；crates.io 与 npm 的版本与下载量；媒体能力（逐个读文档与源码）；跨框架基准（直接读 `benchmark/results/*.json`）。

**未能核实或需要留意**：

- GPUI 的 iOS 与 Web 平台 crate（`gpui_ios`、`gpui_web`）成熟度不详，文件树显示它们体量很小。
- NSGo、Asuka 的 Go 模块下载数据没有取到（Go 模块代理在本机不可达）。
- 各框架官网上的宣传性数字（如 GPUI Kit 的 "120 FPS"）没有独立验证。
- HN、Reddit 等社区评价没有系统采集，各明细文档里的社区观点以其列出的实际检索来源为准。
- 所有数据是 2026-11-25 的快照。这一批项目迭代极快，一个月后的数字很可能已经不同。
