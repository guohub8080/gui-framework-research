# Asuka 深度调研：自研 UI 语言、C 核心与各平台原生控件

> 数据采集于 2026-11-25。本文只依据本地克隆的仓库 `egoist/asuka`、GitHub API 返回的数据，以及文中注明出处的少量联网检索结果。行文中区分三种话：项目自述（"README 自述""`DESIGN.md` 写道"）、实测数据（注明出处、机器、日期、由谁测）、我的分析与推断（"我的判断是""据此推测"）。

## 一页看懂

Asuka 是 EGOIST（GitHub 用户名 egoist）的个人项目。它的定位不是"给某种现成语言用的 GUI 库"，而是一整套自己造的应用栈：应用用一门同名的静态类型语言 Asuka 编写，发布时由编译器生成 C，与一个小型 C 核心一起用各平台自己的编译器做 AOT 编译；界面上不自己画控件，而是创建并驱动平台原生控件——iOS 的 UIKit、Android 的 Android Views 与 Material 3、macOS 的 AppKit、Windows 的 Win32（画成 Windows 11 的样子）、Linux 的 GTK 4 与 libadwaita、Web 的 DOM。仓库描述原文是 "(experimental) Write an app once, it renders native UI widgets on macOS, Windows, Linux, iOS, Android and the Web"。`DESIGN.md` 开头写明移动优先："Mobile comes first: iOS and Android"。

它最独特的三件事：

1. **不做整棵树 diff 的更新模型。** 一个组件只运行一次，组件体里每个属性都是一个独立的绑定。状态变化时只重新执行读到它的那些绑定，每个绑定只把自己那一个属性发给原生控件。`AGENTS.md` 把这条规则浓缩成一句话："One flush, two crossings."——一次刷新只跨两次语言边界（属性批与帧批）。
2. **为界面专门造了一门语言，把响应式规则变成编译期检查。** 比如 `state draft = title` 会自动跟随 `title`，只想读一次必须显式写 `peek(title)`；effect 不允许写它自己跟随的状态；视图里的 `for` 遍历会变的数组必须带 `key`；`spawn { }` 里捕获 state 直接报编译错误。
3. **同一份字节码，两种执行方式。** 开发时 `asuka dev` 把应用编译成字节码，发给 C 核心里的 VM 运行，保存后原地换代码并保留状态；发布时由同一份字节码生成 C。两种后端执行的是同一组指令体，所以项目让每一个 VM 测试都在两种后端上各跑一遍。运行时没有垃圾回收器，也没有 Go。

成熟度必须说清楚：README 顶部挂着 Alpha 警告，明确表示没有 API 稳定性、没有向后兼容、也没有迁移指南。仓库 2026-10-29 才创建，到采集日只有 27 天；贡献者基本只有作者一人。本地数据里最新的 100 次提交全部来自 egoist，时间跨度不到两天（2026-11-19 至 2026-11-21）——迭代极快，这同时意味着断裂也极快。

**适合现在就试**：愿意跟着作者每天改 API 的独立开发者或小团队；以 iOS/Android 为先、希望控件外观与行为完全跟平台走的跨端应用；想观察"原生控件 + 细粒度信号 + 自研语言"这条路线的人。**不适合**：有交付期和长期维护承诺的商业项目；团队不愿学一门使用者极少的新语言；需要跨平台像素级统一品牌外观的应用（这是官方列出的非目标）；需要绕过商店做代码热更新的手机应用（官方目前不做）。

| 关键数据 | 值 |
| --- | --- |
| 应用语言 / 核心语言 | Asuka（自研）/ C17；编译器与 CLI 用 Go |
| 许可证 | MIT |
| 创建时间 | 2026-10-29 |
| 最新版本 | v0.2.12（2026-11-20） |
| Star / Fork / Watch | 320 / 17 / 3 |
| 支持平台 | iOS 16+、Android 13（API 33）+、macOS 11+、Windows 10+、Linux（GTK 4.14 与 libadwaita 1.5+）、现代浏览器 |
| 渲染方式 | 平台原生控件；布局由自研引擎统一计算；自绘只出现在 Canvas、Shape、shader、SVG 与富文本 |
| 数据截止 | 2026-11-25 |

## 项目档案

| 项目 | 内容 |
| --- | --- |
| 仓库 | `egoist/asuka`，默认分支 `main` |
| 作者 | EGOIST，个人项目，不属于任何组织 |
| 官网 | https://asuka.egoist.dev （`meta.json` 的 homepage 字段；撰写本文时访问超时，见末章） |
| 许可证 | MIT（`LICENSE` 文件，版权行 "Copyright (c) 2026 EGOIST"） |
| 创建时间 | 2026-10-29T17:21:52Z |
| 最近推送 | 2026-11-21T01:16:11Z |
| 语言构成（按字节） | C 42.0%、Go 31.0%、Swift 12.6%、Kotlin 7.1%、JavaScript 5.8%、TypeScript 1.0%；另有 CSS、Tree-sitter Query、Zig、Shell、Rust 等零头 |
| Star / Fork / Watch | 320 / 17 / 3（Watch 即订阅者数） |
| Open issue + PR | 20（`meta.json` 的 `open_issues_count`） |
| Release | 11 个；最新 v0.2.12（2026-11-20）；最早的版本发布是 v0.1.0（2026-11-13） |
| Tag | 20 个（v0.0.1 至 v0.2.12，外加一个 `plugin-sqlite`） |
| 贡献者 | egoist 1651 次提交、pseudoyu 30 次、frankyinternets 1 次、imgbot[bot] 1 次 |
| 是否单人项目 | 是。不算机器人，98.2% 的提交来自作者；pseudoyu 的 30 次集中在 2026-11-14 至 11-18 的缺陷修复 PR |
| Discussions / Wiki | 均未开启 |

关于语言构成，有两点是我的核对结果，读数字时应当知道：

- C 的 42% 里并不都是核心代码。按 `tree.json` 统计，`core/third_party/` 下收录的第三方 C（bearssl、crypt_blowfish、mbedtls、md4c、mimalloc、monocypher）有 8,665,810 字节、373 个文件；`core/src/` 本身是 3,841,629 字节。另外 `editors/tree-sitter-asuka/src/parser.c` 这一个生成文件就有 4,927,535 字节。
- Go 的 31% 全部是工具链，一行都不进应用。它们分布在哪些目录、各做什么，见第四章。

时间线（日期为 UTC）：

| 日期 | 事件 |
| --- | --- |
| 2026-10-29 | 仓库创建。此时的 Asuka 是一个 Go 框架：应用用 Go 写，核心也是 Go |
| 2026-10-31 | 第一个 PR（#1，macOS 与 iOS 的动画视图）与 imgbot 的 PR（#2） |
| 2026-11-08 | PR #4：Web 端，应用编译成 WebAssembly、视图是页面 DOM（仍是 Go 版） |
| 2026-11-13 | v0.1.0 发布，正文只有一句 "It begins here."；同日发布 `plugin-sqlite` 的预编译库；PR #8 让 `asuka dev` 的重载按源码里的名字保留状态 |
| 2026-11-14 | 写下 RFC 0001 至 0005；issue #16 建议做类似 Expo Updates 的热更新，当天关闭 |
| 2026-11-15 | RFC 0006（手机上的代码推送）创建，结论是暂不实现；PR #19 加入 iCloud |
| 2026-11-16 | RFC 0007（C 核心与 Asuka 语言）、RFC 0008（运行时不要 Go、Asuka 调 C）创建；PR #38 开启 |
| 2026-11-17 | v0.2.0 发布，标题为 "The C core and the Asuka language, with no Go at run time"；同日连发 v0.2.1、v0.2.2、v0.2.6；RFC 0009、0010 创建 |
| 2026-11-18 | v0.2.8（`cleanup { }`）、v0.2.9（乐观更新、分组加载）、v0.2.10（错误浮层、系统服务迁入 platform 包）；RFC 0011 至 0017 同日创建，全部标记为 Built |
| 2026-11-19 | v0.2.11：安装脚本改为拉取本机预编译库；语言补齐通用编程能力 |
| 2026-11-20 | v0.2.12 发布 |
| 2026-11-21 | 本地数据中的最后一次提交 |
| 2026-11-23 | 外部贡献者 shreeve 提交多个未合并 PR，其中 #83 提议用缩进定义代码块（RFC 0018 草案） |

## 背景与动机

### 作者是谁

以下信息来自 2026-11-25 的 `gh api users/egoist`：账号创建于 2014-09-15，简介写的是 "CEO of ChatWise.app"，公司 Umida Inc.，所在地 China，公开仓库 844 个，关注者 14,051。按 star 数排序的前几个自有仓库如下（`sort=stars` 参数返回的顺序并不是按 star 排的，所以我改为拉取全部 844 个仓库后在本地排序）：

| 仓库 | Star | 语言 | 说明（仓库自述） |
| --- | --- | --- | --- |
| egoist/tsup | 11,345 | TypeScript | The simplest and fastest way to bundle your TypeScript libraries. |
| egoist/mygo | 6,818 | Go | Develop desktop apps with native UI or web frontend in Go |
| egoist/poi | 5,152 | JavaScript | A zero-config bundler for JavaScript applications. |
| egoist/docute | 3,796 | JavaScript | Effortless documentation, done right. |
| egoist/devdocs-desktop | 3,100 | JavaScript | A full-featured desktop app for DevDocs.io. |
| egoist/waku | 1,620 | Rust | A native app for all your coding agents. |
| egoist/kero | 1,495 | Go | A cross-platform native terminal app optimized for agents |
| egoist/asuka | 320 | C | 即本文的对象 |

从这份列表看，作者长期做 JavaScript 工具链（tsup、poi、docute 都是这一类），近来的作品转向用 Go 和 Rust 写原生桌面应用。这是我从仓库清单得出的判断。MyGo 是他更成熟、关注度更高的项目，Asuka 与它同属一人，二者的分工见第十六章。

### 为什么做

`DESIGN.md` 给出的目标只有两条，按顺序是：

1. **Fast to build with**：一次保存几毫秒后就出现在设备上，状态与视图都保留；一门小而受检查的语言；一条命令覆盖所有平台。
2. **Best performance**：一次更新只碰它改变的原生控件，每批只跨一次原生边界，稳态下不分配内存；发布构建编译成 C。

非目标也写得很直白：不自己画控件（富文本是唯一例外）、不做 Web 视图（浏览器本身就是一个平台）、不追求跨平台像素一致的外观、1.0 之前不为大规模用户保证稳定。

项目为什么要从 Go 框架转向"C 核心 + 自研语言"？RFC 0007 的动机一节给了五条理由，逐条转述如下：

- **保留一切的重载。** RFC 0003 发现，Go 无法在没有 cgo 和 `plugin` 的情况下把新代码载入运行中的进程，而界面代码里最常见的闭包又没法打补丁。自己拥有 VM，就能换掉组件的代码，同时保住它的状态单元和原生视图。
- **代码推送。** 字节码可以下载，Go 的机器码不行。
- **体积与启动。** 手机上不再有 Go 运行时、垃圾回收器和 goroutine 调度器；Web 端是一个小的 `.wasm`，而不是几 MB 的 Go 运行时。
- **类型检查器看得见的错误。** Go 分不清"读了一次信号"和"被追踪的读取"，也分不清主线程上的写和 goroutine 里的写，原先只能靠 `asuka vet` 猜。新语言让组件体是声明，让后台代码块无法捕获状态，这两类问题都变成编译错误。
- **一个可嵌入的核心。** 带 C ABI 的 C 库，是 Swift、Kotlin、JavaScript（经 WebAssembly）和各家桌面工具链都能直接调用、而不必再带第二个运行时的形态。

RFC 0008 随后把桌面端也去掉了 Go。理由是桌面应用当时在 C 核心之外还背着 Go 运行时及其垃圾回收器，二进制多出 "about 10 MB"；而且包作者被迫用 Windows 和 Linux 的文档里都不讲的 Go 来写平台代码。它的原则一句话："Go is the toolchain's language, not the runtime's."

社区对这次转向并非没有疑问。issue #48（2026-11-17）的标题就是 "[question] Asuka language or Go ?"，发帖人说网站文档还写着可以用 Go 构建，运行 `asuka new` 得到的却是 `app.asuka`。作者回复："it's been updated, asuka 0.2 uses a new language designed for this framework"。到 2026-11-23 仍有人追问是否计划同时支持 Go 与 Asuka，该 issue 仍然开着。

### 硬性规则

`AGENTS.md` 是写给参与开发的人和编码智能体看的，其中的 "Hard rules" 可以当作设计约束清单来读（这里只转述其内容）：

- **运行时没有 Go**：任何随应用发布的东西都不是 Go。
- **任何地方都不用 cgo**：Go 代码一律 `CGO_ENABLED=0`，需要调 C 时走 purego 和 `syscall`。
- **核心不知道宿主是谁**：宿主只通过 `core/include/asuka.h` 与核心对话。
- **C 用 C17，`-Wall -Wextra -Werror`**：内部符号以 `ak_` 开头，ABI 以 `asuka_` 开头，测试在 ASan 与 UBSan 下运行。
- **主线程**：核心、每一次宿主调用、每一次状态写入都在平台主线程上；其它线程只能通过 `ak_post` 回到主线程。
- **热路径稳态不分配内存**：测试用 `ak_alloc_count` 计数。
- **所有者显式释放**：每个 effect 和 task 都有所有者，释放时停掉 effect、取消 task、运行清理函数。
- **每个诊断都有错误码**（RFC 0015）：错误码表同时生成文档页面与 `asuka guide` 的内容。

## 架构总览

### 分层

整个系统分四层：应用代码、编译器、C 核心、平台宿主。编译器用 Go 写，属于 `asuka` CLI 的一部分；运行时只有 C 核心与平台宿主，二者之间隔着一个很薄的 C ABI。下图按 `DESIGN.md` 的 Architecture 一节重画，并补上了各目录的实际内容：

```
+--------------------------------------------------------------------------+
| app code (Asuka language)                                                |
|   component / store / state / screen / shader / fn main                  |
+------------------------------------+-------------------------------------+
                                     |  lang/   (Go, part of the asuka CLI)
                                     v
           syntax -> check -> ir -> bytecode ----> cgen (bytecode -> C)
                                     |                     |
                     dev: bytecode module        release: the app's C code
                                     |                     |
+------------------------------------v---------------------v----------------+
| core/ (C17)                                                               |
|   vm/ rt/     bytecode interpreter, values, tasks, runtime library      |
|   signal/     signal graph, memos, effects, owners                      |
|   ui/         element behavior, the node tree, the flush                |
|   layout/     block, flexbox, grid                                       |
|   ops/        binary encoding of mount operations                        |
|   abi/        asuka_start / asuka_load / asuka_event / dev connection    |
+-------------------------------------+------------------------------------+
                                     |  core/include/asuka.h (the only contract)
        +-------------+--------------+--------------+-------------+---------+
        v             v                             v             v         v
  platform/ios  platform/android             platform/macos  platform/   platform/
  Swift+UIKit   Kotlin+Android Views          Swift+AppKit   windows     web
                                                     |          C17+Win32  JS+DOM
                                                     v             |      core=WASM
                                              platform/linux <-----+ (shared C)
                                              C17+GTK 4+libadwaita
  system widgets: UIKit / Views+Material 3 / AppKit / Win32 / GTK / DOM   |
  core/host/fake: the test host (records ops, measures text at 8 points) -+
```

### 目录与职责

| 目录 | 内容 | 体量（按 `tree.json` 统计） |
| --- | --- | --- |
| `core/` | C 核心：`src`（base、signal、layout、ops、ui、vm、rt、std、abi 等）、`host/fake`（测试宿主）、`test`、`third_party` | `src` 3.84 MB；`test` 5.75 MB；`third_party` 8.67 MB |
| `lang/` | 编译器：syntax、check、ir、bytecode、cgen、prelude、lsp、diag、cffi | Go 208 个文件 2.5 MB；测试用的 `.asuka` 375 个 |
| `ops/` | 线协议的 schema；`go generate` 由此生成 C、Swift、Kotlin、JavaScript 的编解码器 | Go 23 个文件 272 KB |
| `platform/` | 六个平台的宿主，加上 Windows 与 Linux 共享的 `desktop/` | macos 1.48 MB；desktop 1.34 MB；windows 1.23 MB；linux 1.10 MB；android 1.08 MB；web 873 KB；ios 795 KB |
| `std/` | 标准库包（`std/<name>`） | 35 个目录；`.asuka` 748 KB |
| `sdk/` | 平台 SDK 包（`platform/<name>`） | 60 个目录；C 1.04 MB、Swift 666 KB、Kotlin 569 KB、JavaScript 338 KB |
| `cmd/asuka/` | CLI | Go 127 个文件 1.1 MB |
| `internal/` | CLI 的内部零件：cbuild、ccache、nativegen、shader 编译器、各种表生成器 | Go 286 个文件 1.85 MB |
| `i18n/` | 语言、消息目录、CLDR 格式表 | Go 29 个文件 527 KB |
| `docs/` | 英文文档及其中文、日文版 | 516 个 `.md`，3.79 MB |
| `rfcs/` | 17 篇编号 RFC、1 篇宿主契约附录、README | 19 个 `.md` |
| `examples/` | 28 个示例应用 | `.asuka` 317 KB |
| `bench/`、`conformance/`、`e2e/`、`eval/` | 基准、渲染一致性、端到端测试、编码智能体评估 | 合计约 650 KB |

### 31% 的 Go 在做什么

答案很明确：Go 是工具链的语言，不是运行时的语言。RFC 0008 的原话是 "Go stays where nothing ships: the CLI, the compiler, code generators, and test tooling."。按目录拆开看（数字来自 `tree.json`）：

| 目录 | Go 的体量 | 用途 |
| --- | --- | --- |
| `lang/` | 208 个文件，2,502 KB | 编译器本体。其中 `check/` 是类型与响应式分析，`compile/` 主要是一批在 VM 和 C 两种后端上都要跑通的测试程序 |
| `internal/` | 286 个文件，1,851 KB | 构建与代码生成：cbuild（调用平台编译器编 C）、ccache（构建缓存）、nativegen（native package 的多语言胶水）、shader 与 shaderir（把 Asuka 里的 shader 翻成各平台的着色语言）、i18n 与 tz、UCD、mimalloc 等表生成器 |
| `cmd/asuka/` | 127 个文件，1,101 KB | CLI 的全部子命令 |
| `platform/` | 88 个文件，566 KB | 各宿主的 Go 测试驱动，例如在虚拟机里的 Windows 上驱动应用、在 Xvfb 下驱动 GTK 窗口 |
| `i18n/` | 29 个文件，527 KB | CLDR 格式表的生成与库 |
| `ops/` | 23 个文件，272 KB | 线协议 schema 及其生成器 |
| `e2e/`、`bench/`、`conformance/`、`eval/` | 45 个文件，约 267 KB | 测试与评估工具 |
| 其它 | 约 75 KB | `std/`、`webpush/`、`scripts/` 等处的零星 Go |

`go.mod` 声明的是 `go 1.26.0`，直接依赖只有三项：`purego v0.11.2`、`golang.org/x/sys v0.49.0`、`golang.org/x/text v0.43.0`。

### 编译链路

一个 `.asuka` 文件到屏幕之间要走完下面这条路，依据是 RFC 0007 里 "The compiler" 与 "Decisions" 两节：

1. **解析**（`lang/syntax`）：词法、语法、AST，以及给 `asuka fmt` 用的打印器。文件扩展名是 `.asuka`，语句和成员以换行结束，分号可把多条写在同一行。
2. **检查**（`lang/check`）：作用域、类型、响应式分析、诊断。所谓响应式分析，就是判定每个表达式读没读到会变的东西——这决定了它编译成一个一次性设置的常量，还是一条会跟着变的绑定。
3. **降低**（`lang/ir`）：一份带类型的、已降低的中间表示。
4. **字节码**（`lang/bytecode`）：操作码在这里定义，`go generate` 把它们写成核心的 `core/src/vm/opcodes_gen.h`。我数了该头文件，`AK_OP_… = n` 形式的操作码共 156 个，字节码格式版本号 `AK_BC_VERSION` 为 8。
5. **两条后端**：
   - 开发态，字节码模块直接交给核心里的 VM 解释执行；
   - 发布态，`lang/cgen` 从字节码生成 C。RFC 0007 强调 "The bytecode is the one contract"：生成的 C 调用的是解释器执行的同一批指令体（`core/src/vm/ops.h`），两个后端不可能各自漂移。同步函数生成普通的 C 函数，异步函数生成建立在 VM 协程帧上的可恢复 C 函数。

编译器按包增量：一次保存只重编译改动的包和导入它的包（RFC 0007）。内置元素不在手写的运行时里，而是由 `lang/prelude` 的表生成：一份生成成 `elements.asuka`，让检查器像读普通源码一样读它们；一份生成成 `core/src/ui/elements_gen.h` 里的常量。

### C 核心内部

`core/src` 共 3.84 MB，按子目录看，体量最大的是标准库的原生实现，而不是 UI 本身：

| 子目录 | 文件数 / 体量 | 职责（据 RFC 0007 与 `DESIGN.md`） |
| --- | --- | --- |
| `std/` | 176 个 / 1,460 KB | 标准库的原生函数：时间、URL、正则、编码、加密、HTML、随机数、文件系统 |
| `ui/` | 39 个 / 846 KB | 节点树、刷新（flush）、内置元素的行为（列表、导航、文本输入、加载器） |
| `rt/` | 24 个 / 564 KB | 两个后端共用的运行时：字符串、数组、映射、格式化、时间、JSON、spawn 的线程池 |
| `vm/` | 20 个 / 242 KB | 字节码加载器与解释器、值、任务、按路径追踪、热重载时的状态保留 |
| `ops/` | 6 个 / 156 KB | 批的编码器，以及由 schema 生成的 `ops_gen.h` |
| `layout/` | 6 个 / 129 KB | block、flexbox、grid 三种布局算法 |
| `abi/` | 9 个 / 73 KB | `asuka_start`、`asuka_event` 等入口，以及 `dev.c`（与 `asuka dev` 的连接）和 `web.c` |
| `base/` | 8 个 / 68 KB | 分配（mimalloc）、arena、字符串、向量、哈希 |
| `signal/` | 6 个 / 54 KB | 响应式图与所有者 |

整个布局引擎只有 129 KB、信号图只有 54 KB，这是"核心很小"这句话的具体含义。`core/third_party/` 里收录的第三方库承担了与界面无关的脏活：bearssl 与 mbedtls（TLS）、monocypher（密码学原语）、crypt_blowfish（bcrypt 口令哈希）、md4c（Markdown 解析）、mimalloc（分配器）。

### C ABI 与线协议

`core/include/asuka.h` 是核心与宿主之间唯一的契约，总共 9 KB。宿主先通过 `asuka_start` 交回一组回调，之后在主线程上调用核心：

| 方向 | 主要函数或回调 | 作用 |
| --- | --- | --- |
| 宿主调核心 | `asuka_start`、`asuka_unload` | 启动与释放 |
| 宿主调核心 | `asuka_load(module)` | 载入字节码模块（开发态的播放器） |
| 宿主调核心 | `asuka_run(app_main)` | 运行编译进可执行文件的 C 代码（发布态） |
| 宿主调核心 | `asuka_event` | 一个编码后的事件（点击、输入、滚动） |
| 宿主调核心 | `asuka_list_count`、`asuka_list_bind`、`asuka_list_unbind` | 列表的虚拟化：宿主问有多少行，并按需绑定可见的单元格 |
| 宿主调核心 | `asuka_dev_connect`、`asuka_dev_reload`、`asuka_dev_restart` | 连接 `asuka dev`，换模块时保留或不保留状态 |
| 宿主调核心 | `asuka_program_main` | 无界面的命令行程序入口 |
| 核心调宿主 | `apply` | 交一批编码后的 ops，宿主据此创建、修改、删除原生控件 |
| 核心调宿主 | `measure` | 问一个叶子视图在给定约束下的大小 |
| 核心调宿主 | `post` | 请宿主尽快在主线程回调 `asuka_run_posted`（任何线程都可调用） |
| 核心调宿主 | `native_new`、`native_call`、`native_start` 等 | native package 的类型化模块调用 |

ops 的 schema 只写一次，在 `ops/schema.go` 里；属性在线上的类型只有八种：bool、int、float、string、color、edges、enum、bytes。schema 定义了 40 个 `AK_KIND_` 常量，其中一个是计数哨兵，即 39 种原生视图。`go generate ./ops` 由此产出 Go 常量、C 编码器、Swift 解码器（iOS 与 macOS 共用）、Kotlin 解码器和 JavaScript 解码器，四方对同一批黄金数据做往返测试。

一个小细节能说明这个仓库新旧交替之快：`asuka.h` 开头的注释仍写着宿主包括 "the desktop hosts in Go through purego"，而按 RFC 0008，桌面宿主早已改成 Swift 和 C，Go 只剩工具链。头文件注释落后于代码。

### 从应用代码到屏幕的数据流

把它串起来，一次完整的呈现与一次更新分别是这样的：

**启动与首次呈现。**

1. 平台启动应用（手机上由系统启动，桌面上由应用自己打开主窗口，Web 上由页面加载）。
2. 宿主调用 `asuka_start` 交回回调，再调用 `asuka_load` 或 `asuka_run`。核心运行应用的初始化代码，挂载 `app { }` 的根。
3. 组件体被求值成一堆声明：状态单元、派生值、绑定、元素。核心据此建立节点树，把"创建控件、设置属性"编码成第一批 ops。
4. 第一次 `apply`：宿主创建原生控件并设置属性。此时它们还没有位置。
5. 布局：核心计算每个节点的尺寸和位置，文本与控件的大小通过 `measure` 回调交给平台真实测量。
6. 核心把每一帧的位置编成第二批 ops，第二次 `apply`。界面出现。

**一次更新。** `docs/concepts.md` 的 Score 例子：

```asuka
component Score {
  state score = 0

  Column {
    Text("Score: {score}")          // updates when score changes
    Text("Keep going")              // sent once
    Button("Point") { on press { score += 1 } }
  }
}
```

```
user taps the native button
        |
        v
host encodes the event --> asuka_event()          [into the core]
        |
        v
core runs the handler: score += 1
        |   writes are batched until the handler returns (or awaits)
        v
flush
  (1) dirty bindings run again: the first Text emits one SetProp
  (2) apply(props batch) -----------------------> native views   [crossing 1]
  (3) layout dirty subtrees <--> measure()       (core asks, host answers)
  (4) apply(frames batch) ----------------------> native views   [crossing 2]
```

`docs/concepts.md` 对这个例子的描述是："The component doesn't run again, the second `Text` isn't touched, and there's no tree to compare: the change goes from the state to the one prop that reads it."。`DESIGN.md` 的 Flush 一节则规定了刷新的时机与步数：刷新发生在宿主分发的事件结束之时（同步进行，宿主在同一轮运行循环里就能看到结果），以及每次投递到主线程的工作之后；从不靠定时器。刷新的四个步骤是跑脏的 effect、应用属性批、布局脏子树、应用帧批，并总结道 "That is two crossings per flush, whatever changed."。

### 核心抽象及其关系

理解 Asuka 的运行时，抓住下面六个概念就够了：

- **信号图与所有者**（`core/src/signal`）。图本身不存值，只负责推脏标记和拉取值；它移植自 alien-signals 的算法，加上 Solid 的所有权模型。每个 effect 和 memo 都属于创建它时当前的所有者；释放所有者会释放它的子所有者、运行清理函数并退订。
- **单元与路径**（`core/src/vm/react.c`、`path.c`）。状态存在单元（cell）里；派生值是 memo；"跟随状态"是值可以被 memo 替换的单元（RFC 0012）。单元下面挂着一棵路径节点树，一条路径在被追踪的读取里第一次被读到时才创建，最后一个读者离开时释放（RFC 0013）。
- **元素与节点树**（`core/src/ui`）。元素是语言层面的 `Text`、`Button`、`List`；节点是运行时的对象。没有任何视觉、事件、无障碍属性的 `View`、`Row`、`Column` 不产生原生视图，子节点直接落到最近的那个真实祖先上。
- **布局节点**（`core/src/layout`）。每个节点缓存最终布局和若干次测量结果。
- **批**（`core/src/ops`）。一次刷新的产物，属性批与帧批各一。
- **加载器、任务与流**。`load` 对应加载器，`task` 对应有所有者的协程，`for await` 对应只能有一个读者的流。

这六者的关系可以概括成一句话：状态写在单元里，单元的变更沿信号图通知到绑定，绑定把差异写进批，批穿过 ABI 变成对原生控件的调用。组件、`if` 的每个分支、`for` 的每一行、每个屏幕、每个标签页、每张 sheet 都是所有者，形成一棵与视图树同构的所有者树，任何一处被移除时它所拥有的状态、绑定、effect 和 task 都随之释放。

## 渲染与绘制模型

### 谁负责画

常规控件 Asuka 一概不画，交给平台。`docs/README.md` 的表述是：Asuka 运行应用的组件、状态、布局和需要等待的工作，然后创建并更新各平台自己的视图，每帧只更新变化的部分。之所以这么做，`DESIGN.md` 在 "Retained or immediate" 一行给了理由："Native widgets are retained objects that own focus, selection, IME, scroll and accessibility state."——焦点、选区、输入法、滚动和无障碍状态都在原生控件手里，框架不去复制一份。

| 平台 | 宿主实现 | 核心怎样进入应用 | 明确不用什么（`DESIGN.md`、`AGENTS.md`） |
| --- | --- | --- | --- |
| iOS | Swift + UIKit | 作为静态库链接进可执行文件 | SwiftUI，理由是 "it is a second reconciler" |
| Android | Kotlin + Android Views（Material Components 3） | 作为共享库，经 JNI 调用 | Compose，理由是 "a second reconciler, measuring only in its own pass" |
| macOS | Swift + AppKit（`platform/macos`），解码器与 iOS 共用 | 静态链接 | SwiftUI |
| Windows | C17 + Win32、common controls v6、GDI+ 的 flat API、DWM、Direct3D 11、WebView2，WinRT 经 COM vtable 调用 | 宿主、核心和应用链接成一个 `.exe` | WinUI |
| Linux | C17 + GTK 4 + libadwaita，符号用 `dlopen`、`dlsym` 解析 | 同上，一个可执行文件 | GtkBuilder、Blueprint |
| Web | 纯 JavaScript 模块驱动 DOM，无构建步骤、无框架 | 核心编译成 WebAssembly | 任何前端框架 |

六端的代码规模如下（文件数为我的统计）：

| 宿主 | 主要文件 | 数量 | 最大的几个文件 |
| --- | --- | --- | --- |
| `platform/ios` | Swift | 72 | `Runtime.swift` 49 KB、`Navigation.swift` 46 KB、`RichText.swift` 38 KB |
| `platform/macos` | Swift | 91 | `Navigation.swift` 54 KB、`Lists.swift` 37 KB、`Windows.swift` 27 KB |
| `platform/android` | Kotlin | 79 | `Navigation.kt` 76 KB、`AsukaRuntime.kt` 60 KB、`Props.kt` 39 KB |
| `platform/windows/src` | C | 69 | `nav.c` 60 KB、`interaction.c` 54 KB、`notify.c` 47 KB、`a11y.c` 44 KB |
| `platform/linux/src` | C | 61 | `symbols_gen.c` 64 KB、`field.c` 51 KB、`notify.c` 48 KB |
| `platform/web/src` | JavaScript | 53 | `nav.js` 76 KB、`symbols.js` 64 KB、`host.js` 35 KB |
| `platform/desktop` | Windows 与 Linux 共享的 C | `src` 下 20 个 | `native.c`、`tls.c`、`webview2.c`、`fetch.c` |

### Windows：把 Win32 画成 Windows 11 的样子

这是六个平台里唯一需要"冒充"的一个，做法值得讲清楚。`platform/windows/src/controls.c` 的文件头注释把要点都写明了："the common controls drawn as Windows 11 draws its own (WinUI's Fluent styles) through custom draw, keeping their keyboard, focus and accessibility"。为什么不用 WinUI 3，`DESIGN.md` 给了两条理由：它要求应用旁边带上 Windows App SDK，而 XAML 是第二个协调器。拆开来说：

- **控件是真的 Win32 控件。** 按钮是 `BUTTON`，输入框是 `EDIT`，滑块是 trackbar；每个原生视图都是一个子窗口。`winctl.c` 的注释提到窗口的透明处理时顺带说明了这一点：所有视图都是子窗口，合成在不透明的顶层窗口表面之上。
- **外观靠 custom draw 重绘。** 宿主接管 `NM_CUSTOMDRAW`，在 `CDDS_PREPAINT` 阶段用 GDI+ 画出 Fluent 风格的圆角、填充与描边，然后以 `CDRF_SKIPDEFAULT` 跳过系统默认绘制。`wh_draw_button` 按 variant 选择配色；默认圆角是 4 个缩放单位，应用通过 `radius` 设了圆角，则取该值与宽、高一半三者的最小值。
- **颜色来自 `theme.c`。** `wh_palette` 内置了亮、暗两套 Windows 11 色板，并读取用户在"设置 → 个性化 → 颜色"里选的系统强调色及其色阶；应用在 `asuka.toml` 里设了 `accent` 则覆盖系统的。
- **平台没有的，宿主自己拼。** `Toggle` 是一个被画成拨动开关的复选框 `BUTTON`；`Segmented` 完全自绘，样式参照 Windows Community Toolkit 的同名控件；`Progress`、`ProgressRing` 按 Fluent 的样子画；`Text` 也是 Asuka 自己画的；`Scroll` 是 Asuka 自己的滚动逻辑，配 Fluent 风格的滚动条。
- **Win32 没有的，借别的技术。** `Video` 是 WebView2 里的一个 `<video>`；`WebView` 是 WebView2；shader 走 Direct3D 11（HLSL），没有 GPU 时落到系统的软件光栅器 WARP。
- **确实做不了的，就明说。** Lottie 在 Windows 和 Linux 上是一个空盒子；`material` 的模糊是宿主自己画的 Fluent 亚克力效果；Windows 的颜色对话框不支持透明度，所以 `ColorPicker` 的 `alpha` 在 Windows 上不起作用。

我的判断是，这条路线上 Windows 的维护成本最高：宿主等于在 Win32 上手工重做一遍 WinUI 的视觉层，而 Windows 每次更新视觉样式，它都得跟。README 里 "Win32 drawn as Windows 11's" 这半句话背后是 `platform/windows/src` 里 1.18 MB 的 C。

### Linux：GTK 4 + libadwaita

Linux 宿主是 C 写的，直接调用 GTK 4 和 libadwaita 的控件：`GtkLabel`、`GtkButton`、`GtkEntry`、`GtkSwitch`、`GtkScale`、`GtkDropDown`、`GtkScrolledWindow`、`GtkVideo`（GStreamer）、WebKitGTK 6.0 的 `WebKitWebView`。导航用 libadwaita 的一整套：窗口的 header bar、`AdwNavigationView`、`AdwViewStack` 配 view switcher、`AdwDialog`、`AdwAlertDialog`、GTK 的 popover 菜单。托盘图标走 StatusNotifierItem 和 dbusmenu，无障碍走 AT-SPI。

有一个工程上的取舍值得注意：宿主并不在编译时链接 GTK。它自己声明了用到的 GTK、GLib、libadwaita 函数子集（`asuka_linux.def`），启动时用 `dlopen` 打开库、用 `dlsym` 解析符号。RFC 0008 给的理由是 "It builds from any system with Zig (no GTK sysroot)"——在没有安装 GTK 开发包的 Mac 或 Windows 上也能交叉构建 Linux 应用。代价是运行环境必须自带 GTK 4.14 和 libadwaita 1.5 及以上版本，文档点名具备这些版本的发行版有 Ubuntu 24.04、Fedora 40、Debian 13。

### Web：DOM

Web 端的核心编译成 WebAssembly，由一组纯 JavaScript 模块驱动页面的 DOM。`docs/web.md` 的描述是：每个视图是一个元素，放在 Asuka 布局算出来的位置上；文本和控件由真实的元素测量；控件是浏览器自己的（`<button>`、`<input>`、`<select>`、`<progress>`、`<dialog>`），所以键盘处理、焦点、自动填充、拼写检查和无障碍都随控件而来。导航栈在页面顶部有一条 Asuka 自己画的 header bar，`Sheet` 是模态的 `<dialog>`，`List` 由 Asuka 自己做虚拟化。有 `Router` 时，页面地址就是当前屏幕，用 `pushState` 和 `replaceState` 而不是 `#` 片段，浏览器的前进后退因此能穿过应用的栈、标签页和 sheet。

`asuka build --platform web` 产出一个静态站点：`index.html`、Web 应用 manifest、优化并剥离过的 `asuka.<digest>.wasm`、按内容摘要命名的支撑文件、service worker（负责页面没打开时的通知与推送）、资源的 gzip 副本，以及给 Cloudflare 和 Netlify 用的 `_headers`。文档给的体积是：一个计数器应用约 300 KB WebAssembly，gzip 后 115 KB。

### Asuka 亲自动笔的地方

除了富文本这个被写进非目标里的例外，还有几类内容没有平台控件可用，只能自己画。它们走的都是"核心记录、平台回放"的路子，而不是 Asuka 自己写渲染器：

| 内容 | 各平台的绘制后端 |
| --- | --- |
| `Canvas` | 核心把绘制录成显示列表，只在变化时发送。iOS 与 macOS 用 Core Graphics，Android 用 `Canvas`，Windows 用 GDI+，Linux 用 GTK 的 GSK 快照，Web 用 2D `<canvas>` |
| `Shape`、`Path`、`std/svg` | 同上；Linux 上 SVG 走 Cairo |
| `std/chart` | 纯 Asuka 写成，最终由 `svg.Shape` 绘制，所以六个平台长得一样 |
| `shader` | iOS 与 macOS 是 Metal（`CAMetalLayer`），Android 13 起是 AGSL（`RuntimeShader`），Web 是 WebGL 2（GLSL ES 3.00），Windows 是 Direct3D 11（HLSL），Linux 是 OpenGL（`GtkGLArea`） |

shader 是个有意思的设计：它在 Asuka 源码里用自己的语法声明，随应用一起编译成每个平台的着色语言，设备上只编译自己那一种。Android 的 AGSL 限制最多（它是 GLSL ES 1.00 的语言，不支持无符号整数、位运算、导数），编译器会为所有平台一并报出 Android 跑不了的写法。

富文本（`RichText`）是非目标里唯一的例外，原因是平台标签表达不了逐行圆角的背景、行内视图这些东西（`DESIGN.md` 的 "Rich text" 一节）。即便如此，排版仍然交给平台：iOS 和 Android 上每一段由平台文本引擎（CoreText、StaticLayout）排版，并按内容和宽度缓存，流式追加时只重排变化的那一段；macOS 是只读的 `NSTextView`，Windows 是只读的 `RICHEDIT50W`，Linux 是带 Pango 属性的 `GtkLabel`。

### 动画与合成

动画同样尽量借用平台的机制。`docs/motion.md` 开头写道：iOS 用 UIView 动画，Android 用 animator，macOS 用 AppKit 的隐式动画与 Core Animation，浏览器用 Web Animations API；Windows 和 GTK 没有针对视图帧的动画，所以在这两个平台上 Asuka 自己逐帧步进，用相同的曲线。用法是把状态写入包在 `animate` 里，这次写入在屏幕上移动的东西就会动起来：布局只算一次，每一个变化了的帧各自动画到新位置，位置不需要应用自己算。

能动画的属性随平台不同，这是读文档时容易忽略的一张表：

| 变化 | iOS | Android | macOS | Windows | Linux | Web |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 帧（位置与尺寸） | 支持 | 支持 | 支持 | 支持 | 支持 | 支持 |
| `opacity` | 支持 | 支持 | 支持 | 不支持 | 支持 | 支持 |
| `transform` | 支持 | 支持 | 支持 | 支持 | 支持 | 支持 |
| `background` 颜色 | 支持 | 支持 | 不支持 | 不支持 | 不支持 | 支持 |
| `radius` | 支持 | 支持 | 支持 | 不支持 | 不支持 | 不支持 |

其它属性（边框色、阴影、渐变、文字颜色与字体）立即变化。需要逐帧计算的运动（物理、游戏）用 `frames()` 拿到每一帧的时间戳流，60 或 120 Hz。

合成完全交给平台，Asuka 没有自己的合成器；状态刷新也不靠定时器驱动，而是发生在事件结束和投递的工作之后（见第四章）。UI 运行时在发送帧之前会做一次像素对齐：边取最近的像素，被测量的叶子视图尺寸向上取整，理由是两端都取整可能让一个标签少一个像素宽，从而提前换行。

## 状态管理与更新模型

Asuka 的更新模型与它的语言是一体设计的：语言决定"什么会被追踪"，运行时只负责把被追踪的变更送到原生控件。所以这一章先把语言里与状态有关的特性逐项过一遍（每项下面的代码都原样摘自仓库文档），再讲一次变更怎样传导到控件，最后与其它框架对比。

### 静态类型与值语义

Asuka 是静态类型语言：`let` 的类型由初值推断，声明函数的参数和返回值必须写出类型。标量有 `int`（64 位）、`float`（64 位）、`bool`、`Duration`、`Color`、`Length`，另有定宽整数；字符串是 UTF-8 且不可变；数组、映射（保持插入顺序）、元组、struct、enum 都是值，按值语义复制、写时复制；可选类型写成 `T?`，空值写作 `none`。`docs/language-tour.md` 用一段代码把基本值类型过了一遍：

```asuka
fn values() -> string {
  let name = "Asuka"               // a constant: its type is inferred
  var visits = 0                   // a variable
  visits += 1
  let greeting = "Hello, {name}"   // {…} puts a value in a string
  let ratio: float = 2.5
  let level: u8 = 200              // sized integers: i8 … i32, u8 … u64 (int is 64 bits)
  let area = 2 ** 10               // a power: 1024
  let tags = ["new", "work"]       // an array: [string]
  let ages = ["ana": 31, "bo": 28] // a map: [string: int]
  let nickname: string? = none     // an optional: a string or none
  let shown = nickname ?? name     // none's fallback
  return "{greeting} {visits} {ratio} {level} {area} {tags.count()} {ages["ana"] ?? 0} {shown}"
}
```

和界面开发关系密切的几条规则：

- 数字类型之间不混用，`int(level) + visits` 要先转换；算术超出类型范围是错误，而不是回绕。RFC 0011 进一步规定 `int` 的加、减、乘溢出时抛出运行时错误，需要回绕语义时用 `&+`、`&-`、`&*`。
- 文件顶层的值不会变，除非它是 `state`；会变的只有函数和事件处理器里的局部 `var` 与 `state`。
- `if`、`match` 和代码块本身也是值。
- 接口是结构化的：一个类型拥有接口要求的方法和字段，就拥有这个接口。泛型可用 `Equatable`、`Comparable`、`Hashable` 作约束。

### 结构体、枚举与 match

```asuka
struct Message {
  subject: string
  read: bool = false

  fn preview() -> string = subject.slice(0, 40)
}

enum Filter {
  all
  unread
  from(sender: string)
}

fn label(f: Filter) -> string = match f {
  .all => "Everything"
  .unread => "Unread"
  .from(sender) => "From {sender}"
}
```

struct 是字段加方法；`mut fn` 修改它被调用到的那个值（必须是一个 `var` 或一个 state）；`extend` 给任何类型追加方法和常量，内置的 `string`、`Color` 也可以。enum 的 case 可以携带值，`match` 必须覆盖每一个 case，编译器会指出缺的是哪个。对界面开发来说这意味着：界面的状态常常是一个枚举（加载中、失败、就绪），穷尽匹配保证日后新增一个 case 时，所有 `match` 处都会报错，不会漏掉某个屏幕。

### 组件、prop 与 state

```asuka
component Counter(label: string) {
  prop step = 1
  event changed(count: int)
  state count = 0

  Row {
    gap: 12
    Text("{label}: {count}")
    Button("Add") {
      on press {
        count += step
        emit changed(count)
      }
    }
  }
}
```

组件的头部写位置参数，体内写 prop、event、state 和视图。头部参数不能写进块里，prop 也不能放进括号。`docs/concepts.md` 用一句话概括了组件体的性质：它是 "declarations, not code that runs once and is forgotten"。`Text("{label}: {count}")` 说的是这段文字现在和将来是什么，因此不存在"不小心只读了一次 `count`、界面永远停在旧值"这类错误。

### 绑定在读取处声明

Asuka 没有 `useMemo`、`computed`、`createMemo` 这类包装函数。凡是在视图或派生值里读到 state 的地方，那条语句本身就是绑定：

```asuka
state first = "Ada"
state last = "Lovelace"
let full = "{first} {last}"
let left = todos.count(t => !t.done)
```

`docs/concepts.md` 的说明是：派生的 `let` 在被读到时才计算，并且只在它读过的东西变化之后才再算一次，读两次只花一次的代价；它读了什么由代码本身决定——`todos.count(t => !t.done)` 读的是每一项的 `done` 和项数，所以重命名一项不会让 `left` 重算。`let` 不能写 state。

state 归谁，决定它的生命周期：组件里的 state 属于组件实例，每个实例各有一份；文件顶层的 state 属于整个应用，只有一份；store 把一组 state 和修改它们的函数打包，供多个视图共享。

### 跟随与只读一次：state 的初始化式

```asuka
component Edit(title: string) {
  state draft = title          // title until it's typed in; title again when it changes
  state first = peek(title)    // title once: a seed

  TextField { bind text: draft }
}
```

这是 RFC 0012 定下的规则。`state draft = title` 不是把 `title` 拷贝一次了事：在被写入之前它一直等于 `title`，`title` 变了它也跟着变。只想读一次、当作种子，必须写 `peek(title)`。`state x(a, b) = e` 只跟随 `a` 和 `b`。RFC 0012 记录了改动之前的情形：调用方把 `title` 从 `"a"` 改成 `"b"`，界面上的文字还停在 `"a"`，而且编译器没有任何提示。

### "no diffing"到底指什么

`docs/language-tour.md` 的原话是 "What reads state is updated when it changes, and only that: no diffing."。它说的是：没有一棵虚拟树拿来和新树比较，每个属性的绑定自己决定要不要重跑。追到多细，由 RFC 0013 的"按路径追踪"决定：

```asuka
store Inbox {
  pub state messages: [Message] = []
  pub state picked: Set<string> = Set<string>()
  pub let unread = messages.count(m => !m.read)     // follows each read flag and the length

  pub fn pick(id: string) {
    if !picked.remove(id) { picked.insert(id) }     // writes that member
  }
}

screen Messages {
  use inbox: Inbox
  for m in inbox.messages key m.id {                // follows the ids and the length
    MessageRow(m)                                   // m is inbox.messages[i]
  }
}
```

RFC 0013 对这段代码的解释：把一条消息标为已读，只会重跑 `unread` 和那一行里读了 `read` 的绑定，别的都不动；选中一条，只重跑那一行的 `if`，而不是一万行。一个绑定只跟随它读到的路径：`user.name` 只跟随 `name`，`todos[1].done = true` 只通知读了 `todos[1].done`、`todos[1]` 以及整体读取 `todos` 的那些绑定。相等值的写入不通知任何人；整体替换 `todos = fetched` 时逐条比较被追踪的路径，只通知值真的变了的路径。

据此，我的理解是 Asuka 仍然保留了两类局部的比对，"no diffing"指的是不做整树比对。其一是 `for … key` 的按键复用：一项变了只更新它那一行的绑定，新项产生一行，被移除的项释放它那一行，移动的行是被移动而不是重新创建。其二是 memo 与路径写入处的相等性截断。

### bind：双向绑定

```asuka
component Rating {
  prop value = 0
  event valueChange(value: int)

  Stepper {
    value: float(value)
    on change(v) { emit valueChange(int(v)) }
  }
}

component Review {
  state stars = 3

  Rating { bind value: stars }
}
```

`bind` 把一个 state 交给控件既读又写，例如 `Toggle { bind on: notify; title: "Notifications" }`。不写 `bind` 的控件只汇报变化。组件自己的 prop 也可以被绑定，条件是组件用 `event <prop>Change` 汇报它的变化；没被绑定时，组件可以把这个 prop 当自己的 state 来赋值。

### task { } 归属于启动它的组件

```asuka
enum LoadError: Error {
  offline
  server(code: int)
}

async fn fetchCount(online: bool) throws -> int {
  if !online { throw LoadError.offline }
  await sleep(1s)
  return 42
}

component Badge {
  state count = 0
  state problem = ""

  task {
    do {
      count = try await fetchCount(online: true)
    } catch LoadError.offline {
      problem = "You're offline"
    } catch e {
      problem = e.message
    }
  }

  Text(if problem.isEmpty() { "{count}" } else { problem })
}
```

`task { }` 在组件出现时启动，在组件消失时取消。`task(query)` 在括号里的值变化时重新启动，并取消上一次运行；括号里的表达式按值比较，所以 `task(user.id)` 只在 `id` 变化时重启，用户改名不会。被取消的 task 在它正等待的那个 `await` 处结束，一路执行 `defer`，不产生任何错误。

这段代码同时演示了错误处理：会失败的函数声明 `throws`，调用处必须 `try`，可以用 `do { } catch` 按错误的 case 分别捕获，`try?` 则把错误变成 `none`。没有任何捕获的错误会交给离组件最近的 `Boundary`：

```asuka
Boundary {
  Feed()
  on error(e) { Text("Something went wrong: {e.message}") }
}
```

异步函数必须 `await`；`all(a, b)` 并发等待全部，`race(a, b)` 取先完成的并取消其余。它们是结构化的：被取消的工作跑完 `defer` 之后，它们才返回或抛出。

### effect 与 cleanup

```asuka
effect(roomId) {
  let room = roomId
  chat.join(room)
  cleanup { chat.leave(room) }
}
```

`effect { }` 立即执行，并在它读过的东西变化时再执行；`effect(a, b) { }` 只跟随 `a` 和 `b`。effect 可以写 state，但不能写它跟随的 state——那样它会在自己的写入之后再跑一遍，晚一个回合；编译器直接报错，并给出应当改用的写法。把草稿存盘（`effect { storage.set("draft", draft) }`）是 effect 的典型用途。effect 里注册的东西用 `cleanup { }` 撤销：它在 effect 下一次运行之前、以及 effect 随组件消失时执行（RFC 0016）。清理函数里读到的 state 是运行时的当前值，所以要像上面那样先把本次的值存进一个 `let`，编译器会在你忘了的时候给出警告。

### load：把异步结果当作状态

```asuka
screen Profile(id: string) {
  let user = load api.user(id)   // runs again when id changes

  match user {
    .pending => Spinner()
    .failed(e) => ErrorView(e) { on retry { user.reload() } }
    .ready(u) => ProfileCard(u) { opacity: if user.loading { 0.6 } else { 1 } }
  }
}
```

`load` 把一次异步调用变成一个 `Loading<T>`：`.pending`、`.ready(value)`、`.failed(error)`。RFC 0014 规定 `.pending` 只出现在第一次得到答案之前；之后参数变了或调用 `.reload()`，它保持当前的状态直到新答案到来，所以 `ProfileCard` 连同它的内部状态和滚动位置都留在屏幕上，`.loading` 单独告诉界面"正在取"。RFC 0017 又加了三样：`x.optimistic(f)` 先把改动显示出来、失败时自动撤回；`reload f(args)` 让应用里所有调用 `f` 的 load 重新请求；`load (a(), b())` 把多次调用并成一个，答案一起显示。

### 语言内的 test 块

```asuka
component Counter {
  state count = 0
  Button("Add {count}") { on press { count += 1 } }
}

test "adding counts" {
  let app = mount(Counter())
  app.tap("Add 0")
  app.expect("Add 1")
}
```

测试是语言的一部分：`test "名字" { }` 写在源码旁边，`mount` 把组件挂到一个替代平台上，测试像用户一样点击并检查屏幕上显示的文字。完整能力见第十一章。

### @platform 条件编译与按平台后缀的文件名

同一份代码里的平台差异用 `@platform` 表达。它是编译期常量，条件不成立的分支不会进入那个平台的构建——既没有代码，也没有字符串和视图；但每个分支在为任何平台构建时都会被类型检查，所以 Linux 分支里的错误在为 iOS 构建时同样报出来（`docs/language/control-flow.md`）：

```asuka
import platform/device

let saveKey = if @platform == .macOS { "⌘S" } else { "Ctrl+S" }

component Toolbar {
  prop link: string

  Row {
    if @platform == .iOS || @platform == .android {
      Button("Share") { on press { device.share(link) } }
    }
    match @platform {
      .macOS | .windows | .linux => Text("Save with {saveKey}")
      _ => Text("Saved as you go")
    }
  }
}
```

同类的还有 `@debug`：在 `asuka dev`、`asuka run`、`asuka test` 下为真，在 `asuka build` 与 `asuka publish` 的产物里为假，调试菜单、预发服务器地址这类东西因此不会进入发布包。

平台专属的声明更适合放进按后缀命名的文件：`_ios`、`_android`、`_macos`、`_windows`、`_linux`、`_web`，以及一次覆盖多个平台的 `_desktop` 和 `_mobile`。`docs/language/packages.md` 的例子：

```asuka
// feedback_mobile.asuka: iOS and Android
import platform/device

pub fn confirm() { device.haptic(.success) }

// feedback_desktop.asuka: macOS, Windows and Linux
import platform/accessibility

pub fn confirm() { accessibility.announce("Done") }

// feedback_web.asuka
pub fn confirm() {}
```

每个平台上同一个名字只能声明一次；`asuka check` 会逐个平台检查，并在某个名字只有部分平台的文件声明时，在其它平台使用它的地方报错。

### stores：多个组件共享的状态

```asuka
pub store Mailbox {
  state messages: [Message] = []
  let unread = messages.count(m => !m.read)

  pub fn markRead(id: string) {
    if let i = messages.index(m => m.id == id) { messages[i].read = true }
  }

  pub async fn refresh() throws {
    messages = try await http.get("https://example.com/inbox").json()
  }
}

app {
  provide Mailbox()
  Stack { Inbox() }
}

screen Inbox {
  use mailbox: Mailbox
  …
}
```

store 像结构体一样被创建（`Mailbox()`），属于创建它的组件或 store。`provide` 把它提供给下面的所有视图，`use` 取用它；类型写成可选的 `use group: Group?`，则上面没人提供时得到 `none`。同一个包里的文件彼此可见声明，`pub` 才对其它包可见，`private` 把声明限制在单个文件里。

### 一次状态变更如何传导到控件

把上面的零件串起来，一次点击的完整路径是：

1. 原生控件把事件经 `asuka_event` 送进核心，核心找到对应的 handler 执行。
2. handler 里的写入只把读到它的绑定标脏，并合并到 handler 结束（或遇到 `await`）时一起生效——三次写入只触发一次更新。
3. 刷新开始：先跑脏的 effect，属性绑定把自己那一个属性写进属性批，`if`、`for`、`match` 写入创建、插入、移除、销毁操作。
4. 属性批经 `apply` 交给宿主。
5. 布局脏掉的子树，必要时回调宿主测量叶子。
6. 变化了的帧编成帧批，再 `apply` 一次。

关于"每帧一批"：`docs/README.md` 的说法是每帧只更新变化的部分；`DESIGN.md` 讲得更具体——刷新发生在宿主分发的事件结束时，以及每次投递到主线程的工作之后，从不靠定时器。按后一种表述，同一帧里若先后到达多个事件，就会有多次刷新；README 上的"每帧一次"是对"写入合并"的概括。这是我对两处文档的对照阅读，不是官方结论。

### 与 retained、immediate mode 的关系

Asuka 是 retained 模式：组件体只求值一次，之后界面是对状态变化的增量修补。它与 immediate mode 的区别不必多解释——后者每帧从头描述整个界面。更值得对照的是同样声明式、同样 retained 的几个框架：

| | Asuka | MyGo（原生 UI） | React / React Native | Flutter |
| :--- | :--- | :--- | :--- | :--- |
| 组件代码多久运行一次 | 一次，之后只有绑定重跑 | 视图是状态的函数，每帧从状态重建 | 组件函数每次渲染重跑 | 脏子树的 widget 随重建重跑 |
| 有没有树比对 | 没有整树比对，只有按键复用与相等性截断 | 按 `docs/mygo.md` 的描述是每帧重建 | 有，新元素树与旧树协调后得到最小变更 | 有，由 Element 层比对决定复用还是新建 |
| 变更的粒度 | 单个属性，直接送到原生控件 | 框架自绘 | 宿主视图 | 自有渲染管线 |
| 焦点、输入法、滚动状态的归属 | 平台原生控件 | MyGo | 宿主视图 | Flutter |

表里 MyGo 一列转述自 Asuka 自己的 `docs/mygo.md`（原话是 "A MyGo view is a function of the app's state, built again from it for every frame."），它的细节以同目录的 [01-mygo.md](01-mygo.md) 为准；React 与 Flutter 两列是通识性概括，并参照了王若风在掘金发表的对比文章（出处见第十八章）对 Fabric 流程与 Widget/Element/RenderObject 三棵树的描述。

`docs/mygo.md` 的结论是：Asuka 组件只运行一次，它创建视图并把视图绑定到状态上，一次变化只更新读到它的绑定，并在该帧里合成一批。

### 并发与线程模型

- **一切都在主线程上。** 组件、handler、effect、task 和每一次状态写入都运行在平台主线程：iOS 和 Android 的 UI 线程，macOS、Windows、Linux 进程的第一个线程，浏览器的页面线程（`docs/concepts.md`）。
- **`await` 让出主线程。** 等待网络、文件、定时器时主线程可以继续绘制和响应输入；`await` 之后的代码回到主线程执行，所以可以写 state。
- **`spawn { }` 上工作线程。** 耗时的纯计算（解析、图像处理）放进 `spawn`，它只能使用值——不能碰 state、store、视图、task 或持有它们的闭包，编译器会检查。Web 上 `spawn` 跑在页面的 Web Worker 里（最多四个，按需启动）。
- **`worker` 是常驻线程。** 需要在多次调用之间保留状态的东西（搜索索引、数据库连接）声明成一个 `worker` 类型，每个实例独占一个线程；它的 `pub fn` 从外部看是异步的，参数按值传入、结果按值返回，调用按发出顺序逐个执行（`docs/language/async.md`）。
- **取消是结构化的。** task 属于启动它的所有者；所有者消失时，task 在它正等待的 `await` 处结束并执行 `defer`，不报错误。
- **`extern` 调用运行在发起调用的线程上**，所以组件里一个耗时的 C 调用会卡住界面，应当包进 `spawn`（`docs/c.md`）。

内存方面没有垃圾回收器：值采用引用计数加写时复制，只有一个所有者的值原地修改；闭包按值捕获值、按引用捕获 state。状态单元、store 和 task 都属于某个所有者，所有者释放时它们随之释放，经过它们的引用环因此被打断；而值本身无法引用自身，所以不会成环（RFC 0007 的 Memory 一节）。`DESIGN.md` 给出的硬指标是稳态下每次写入零分配：信号图的边被复用并挂在空闲链表上。

## 布局与样式系统

### 自研的布局引擎

布局不借用 Yoga 或 Taffy 的现成实现，而是 `core/src/layout` 里自己写的一套，共 6 个文件、约 129 KB：`grid.c` 42 KB、`node.c` 29 KB、`flex.c` 31 KB、`block.c` 8 KB。`DESIGN.md` 的说法是实现 CSS 的 block、flexbox 和 grid 三种布局，"in the spirit of Taffy, not a port of it or of Yoga"，单位是点。自动最小尺寸、冻结循环、换行、基线这些 flexbox 细节按 CSS Flexible Box 规范第 9 节实现；grid 按 CSS Grid 规范第 8、12 节实现，包括配 `auto-fill`、`auto-fit` 的 `repeat`、`minmax`、`fr`、稀疏与密集自动放置、跨轨道的项目。默认值沿用 React Native：主轴方向为列，尺寸包含内边距与边框。

### 一套布局怎样驱动各平台的原生控件

关键在于"尺寸由平台量、位置由核心算"：

1. 文本和控件自己的大小，由宿主用平台的方式测量——iOS 上是 `sizeThatFits:`，Android 上是带 `MeasureSpec` 的 `View.measure`。核心通过 `measure` 回调提出"给定可用宽高，这个视图多大"的问题，宿主回答，结果按节点和约束缓存。
2. 有了叶子的大小，核心算出每个节点的帧，单位是点：iOS 和 macOS 的点、Android 的 dp、Windows 上 100% 缩放时的像素（1/96 英寸）、GTK 的逻辑像素、Web 的 CSS 像素。宿主把点换算成像素并设置原生控件的位置。
3. 布局是增量的：每个节点缓存最终布局和八次测量，一个被改动的节点才会让它和祖先的缓存失效；干净的节点被问到同样的约束时直接作答，所以改一个 `Text` 只测量它自己，并只重新放置通往根的那条路径上的盒子。
4. 布局报告哪些节点的帧变了，刷新只发送这些 `SetFrame`。

第四章那张更新流程图里的第 (3) 步就是这里。`bench/ui/README.md` 记录了一次针对性的优化及其效果（作者自测，统计的是指令数而非时间）：给布局加上"重新布局的边界"之后，一千行的列里改一个标签，指令数从 2,552,968 降到 54,691，参与布局的节点从 11 个降到 5 个。

只有布局属性的容器不产生原生视图。`docs/layout.md` 的原话是 "A container with only layout props makes no native view"：它的子视图被放进最近的一个有原生视图的祖先里，所以嵌套 `Row` 和 `Column` 没有代价。

### 正确性以 Chrome 为准

`DESIGN.md` 把布局的正确性定义为"与 Chrome 的结果一致"：`core/test/testdata/css` 下是 Taffy 用 Chrome 生成的夹具，由 `gen_fixtures.go` 转给 C 引擎。我统计了 `layout_fixtures.txt`，共 1,935 条夹具（flex 690、grid 592、block 280，另有 Chrome 直接渲染的从左到右 185 条、从右到左 135 条等）；`known_failures.txt` 列出了 283 条尚未匹配的，文档说多数是这些尚未支持的特性：书写模式、浮动、具名的网格线与网格区域、作为宽度使用的关键字、`safe` 对齐。按条目数相除，约 85% 的夹具已与 Chrome 一致——这个百分比是我的计算，不是官方给出的。

### 单位与常用属性

长度 `Length` 有三种写法：数字（点）、百分比（父级同轴尺寸的百分比）、`.auto`（默认，内容的大小或 flexbox 给定的大小）。`padding` 和 `margin` 是 `Edges`：`16` 表示四边都是 16，`[8, 16]` 表示上下 8、左右 16，`[4, 8, 4, 8]` 依次是上右下左，也可以 `Edges(top: 24)` 按名设置。在从右到左的语言里，`Row` 从右开始，`start` 与 `end` 会镜像，而 `left`、`right` 保持字面意义。

`docs/layout.md` 里的一个典型布局：

```asuka
Row {
  align: .center; gap: 12
  Avatar()
  Column {
    grow: 1; gap: 2
    Text("Ada Lovelace") { font: .headline }
    Text("Notes on the Analytical Engine") { font: .subheadline; color: .secondaryLabel; lines: 1 }
  }
  Button("Follow") { shrink: 0 }
}
```

flexbox 的常用属性：

```asuka
// Two boxes sharing the width, one twice the other.
Row {
  gap: 8; height: 60
  View { grow: 2; background: .secondaryBackground }
  View { grow: 1; background: .secondaryBackground }
}

// A label and a value at either end.
Row {
  justify: .spaceBetween; align: .center
  Text("Total")
  Text("$42") { font: .title2 }
}

// Chips that wrap onto more lines.
Row {
  wrap: true; gap: 8
  Text("Asuka"); Text("iOS"); Text("Android")
}
```

grid：

```asuka
View {
  gap: 8
  grid: Grid(columns: [.repeat(3, [.fr(1)])])
  Avatar(); Avatar(); Avatar(); Avatar()
  View { gridColumn: .span(3); height: 20; background: .gray }
}
```

`environment()` 提供布局可能依赖的环境：宽高（点）、安全区四边、键盘遮挡高度、缩放比、字号缩放、是否深色、是否减少动态效果、尺寸等级（`widthClass`、`heightClass`，取 `.compact`、`.medium` 或 `.expanded`）。窗口默认 800×600 点，用户改变窗口大小时环境的宽高随之变化，布局自动重算。

### 样式：样式属性就是普通属性

Asuka 没有单独的样式表语言。所谓样式属性，就是每个元素都能接受的一组属性，写在元素块里自己的属性之后：布局类的（`width`、`padding`、`gap`、`grow`、`align`、`grid`……）和外观类的（`background`、`radius`、`border`、`shadow`、`color`、`font`……）。可复用的部分用 `style` 声明，用 `style:` 应用：

```asuka
style card {
  padding: 16; radius: 12; gap: 8
  background: .secondaryBackground
}

style chip(tint: Color) {
  padding: [4, 10]; radius: 999
  background: tint.opacity(0.15); color: tint
}

View { style: card; background: .accent }
Text("New") { style: chip(.green) }
Row { style: [card, if selected { chip(.accent) }] }
```

`style:` 接受一个样式或一个列表，后面的条目覆盖前面条目的同名属性，块里自己写的属性又覆盖整个列表。样式可以带参数，可以在体内用 `style:` 组合其它样式，列表里还可以放条件——`if selected { chip(.accent) }` 在条件成立时应用，不成立时把它设过的每个属性还原。以元素名命名的样式（`style Button { radius: 8 }`）是该包内所有同类元素的默认样式。无条件与带参数的样式由编译器在降低元素时内联展开；条件式的条目在核心里对应一层图层（layer），条件切换时不分配内存（RFC 0009）。

对同一个属性的覆盖顺序，从低到高是：平台默认值、所在包为该元素种类设的默认样式、`style:` 列表里的各条目、块里自己的属性、调用方传给组件的 `style:` 与属性、交互状态（`hovered`、`pressed`、`dragging`、`dragOver`）以及组件声明的变体（variant）。

### 覆盖还是保持原生外观

默认保持原生。不设置的样式属性沿用平台的默认值，`docs/layout.md` 列出了各平台的来源：iOS 是 UIKit 的，Android 是 Material 3 的，macOS 是 AppKit 的，Windows 是 Windows 11 的（WinUI 的 Fluent 外观，由 Asuka 画在 Win32 控件上），Linux 是 GNOME 的（GTK 4 与 libadwaita），Web 是浏览器自己的控件。

外观属性只在原生控件支持的地方生效。`docs/layout.md` 举的例子是：按钮把 `color` 当作自己的色调，而一个普通 `View` 会忽略 `font`。这意味着定制外观的上限由各平台控件决定——RFC 0010 的动机一节写道，`Toggle` 可以换色调但不能改形状，`Picker` 的菜单完全不能改样式。应用如果想要自己的设计语言，有两条路：

- **语义颜色与语义字体。** `.label`、`.secondaryBackground`、`.accent` 这类颜色由平台解析，自动跟随深色模式；`.body`、`.headline` 这类字体映射到各平台自己的字号阶梯并跟随用户的字号设置。`.body` 在 iOS 上是 17，Android 16，macOS 13，Windows 14，Web 16，Linux 上则是桌面界面字体的大小。强调色来自 `asuka.toml` 的 `accent`：iOS 上是色调，Android 上是 Material 3 配色方案的种子（可开 `dynamicColor` 取壁纸颜色），macOS、Windows、Linux 上替换系统强调色。
- **`std/base` 的无外观组件。** 这是 RFC 0010 的产物：一批只有行为、没有外观的组件，用 `View`、`Text` 和样式属性以 Asuka 写成，应用给它什么样式它就长什么样，六个平台表现一致。

深色模式同样默认跟随系统：语义颜色自己变，固定颜色若要分深浅，读 `environment().dark`。

### 没有 Tailwind 式类名，也没有运行时的样式值

Asuka 里没有 `className`，也没有工具类。样式名必须是编译器看得见的名字或带参数的调用，不能是函数返回的值、存在 prop 或 state 里的值。RFC 0009 把"样式作为值"留作以后的扩展，理由是每一种写法都需要运行时的样式表示，而把 `match` 写在列表里已经覆盖了按值选择样式的需求。设计令牌同样没有专门的机制：令牌就是 `let` 或文件级 `state`；需要局部不同的主题时，用一个 store 通过 `provide`、`use` 提供，样式里写 `use t: Theme` 来读。

## 文本、输入法与无障碍

### 文本

`Text` 就是平台的标签控件：iOS 的 `UILabel`、Android 的 `TextView`、macOS 上作为标签使用的 `NSTextField`、Linux 的 `GtkLabel`、Web 的页面文本；Windows 上由 Asuka 自己绘制。默认自动换行，`lines` 限制行数，多出的部分以省略号结尾。文本的测量交给平台（见第七章），所以换行位置与平台原生应用一致；只有 `asuka test` 的替代平台例外，它按每字符 8 个点、每行 20 个点来量（`docs/testing.md`）。

字体有两类。语义字体是平台的文本样式，`.largeTitle` 到 `.caption2` 共 11 级，各平台映射到自己的字号阶梯；`Font(size: 20)` 是系统字体的指定磅值，可以用 `.bold()`、`.semibold()` 等设字重。自定义字体把 `.ttf`、`.otf` 文件放进 `assets/fonts`，用 `Font(family: "Inter")` 或 `.body.family("Inter")` 选用；每个平台只为当前应用加载这些字体，不会安装给其它应用。用户调整字号时，iOS（Dynamic Type）、Android（字体缩放）、Windows、Linux、Web 上所有字体——语义的、固定磅值的、自定义的——都会跟着缩放，唯独 macOS 没有系统级的字号设置。

富文本 `RichText` 接受一个 `Span` 数组，每个 span 可以有自己的字体、斜体、等宽、下划线、删除线、颜色、逐行圆角的背景和链接；`inline` 可以把一个组件嵌进文本里，坐在基线上并随单词换行（`docs/components.md`）。排版由各平台的文本引擎完成（见第五章）。

Unicode 方面，`string.count()` 和 `chars()` 数的是码点，`graphemes()` 给出按字素簇切分的结果（UAX #29）；`docs/language/types.md` 举的例子是一个带组合重音的 `e`、一面国旗、一个家庭 emoji。终端宽度计算 `term.textWidth` 把中日韩文字、全角字符和大多数 emoji 算作两列，逐字素簇统计（`docs/programs.md`）。

### 输入法

Asuka 没有自己的输入法实现，因为它没有自己的文本输入控件。`TextField` 就是平台的输入框——`UITextField`、`EditText`、`NSTextField`、Win32 的 `EDIT`、`GtkEntry`、`<input>`——输入法的组合、候选、未上屏文本都由这些原生控件自己处理。第五章引过的那句话说的正是这件事：输入法状态是原生控件持有的。

语言层面能控制的是与输入法相关的属性：`keyboard` 选键盘类型（数字、小数、邮箱、URL、电话），`returnKey` 定回车键的文字，`contentType` 供系统自动填充（用户名、密码、一次性验证码等），`autocapitalize` 与 `autocorrect` 控制自动大写与自动纠错。这些属性在桌面端各自映射到对应机制：Linux 上变成 GTK 的输入用途与提示，浏览器里变成 `inputmode`、`enterkeyhint`、`autocomplete`、`autocapitalize`、`spellcheck`（`docs/components.md`）。`TextField` 还支持多行、去除边框和背景的 `plain: true`、挂在键盘上方的工具条 `accessory { }`，以及带格式的富文本编辑 `bind rich`。

需要说明的是，文档里没有专门讨论中日韩输入法组合输入行为的章节。issue 列表里与输入相关的已合并修复，我能找到的是 pseudoyu 在 2026-11-18 合入的"Android 上正在编辑的输入框消失时带走键盘"（PR #71）。中文输入法在真机上的实际体验，我未能核实。

### 双向文本

从右到左的语言不需要应用写代码：`Row` 从右开始，`justify` 与 `align` 随之镜像，文本从右起排，平台的视图（导航栏及其返回手势、标签栏、推入与弹出、滑块、列表的滑动操作）自动镜像，水平 `Scroll` 从右端开始（`docs/i18n.md`）。`docs/i18n.md` 说布局遵循 CSS 的 `direction`，并用 Chrome 的结果校验——布局夹具里那 135 条 `rtl_chrome` 就是这项校验。一行文字内部按 Unicode 双向算法排布；一条以拉丁字母开头的右到左语言消息，Asuka 会在开头补一个从右到左标记，让它仍然从右读起。应用可以手动放置：`left`、`right` 保持字面意义，`start`、`end` 才镜像；`layoutDirection: .leftToRight` 用于媒体控制条、电话号码这类任何语言都同向的内容。

### 无障碍

同一组无障碍属性，映射到各平台的无障碍 API（`docs/accessibility.md`）：

| 平台 | 无障碍 API | 屏幕阅读器 |
| --- | --- | --- |
| iOS | UIAccessibility | VoiceOver |
| Android | Android 的无障碍框架（`AccessibilityNodeInfo`） | TalkBack |
| macOS | NSAccessibility | VoiceOver |
| Windows | UI Automation | Narrator、NVDA |
| Linux | GTK 的无障碍，经 AT-SPI | Orca |
| Web | 页面元素上的 ARIA 角色与属性 | 浏览器所适配的各阅读器 |

不用写代码就有的东西：控件是平台的，读屏器照常读、照常操作；带 `on press` 的 `View` 自动成为一个按钮元素；所有字体跟随用户字号；语义颜色跟随深色模式与对比度设置；只有布局属性的容器不出现在无障碍树里；没有 `label` 的图片、符号和形状对读屏器不可见，也就是被当作装饰。

需要写的只有几个属性：`label` 是读屏器读出的内容，`hint` 说明怎么用，`role` 说明它是什么。RFC 0010 把角色从 7 个扩充到 35 个，新增了 `checkbox`、`switch`、`tab`、`slider`、`dialog`、`menu`、`listbox` 等，供 `std/base` 的组件使用；`a11yChecked`、`expanded`、`a11ySelected`、`a11yValue`、`a11yRange`、`a11yModal` 用来描述状态。

Wait: "RFC 0010 把角色从 7 个新增到 35 个" — original 7 + 28 new = 35. ✓. Fix typo "RFC 010" → "RFC 0010".

任何容器都可以设 `focusable: true` 接受键盘焦点，`trapFocus` 把 Tab 键限制在容器内；应用自己画焦点环时设 `hideFocusRing`，宿主就不再画系统的。读屏器的开关可以从 `environment().screenReader` 读到并跟随变化。`Canvas` 不被读屏器读取，外层的 `View` 要给它一个 `label`。

## 组件与平台能力清单

### 内置元素

语言的内建部分（prelude）声明了 51 个内置元素，定义在 `lang/prelude/elements.go` 的一张表里。按用途归类（归类是我的划分）：

| 类别 | 元素 |
| --- | --- |
| 容器与文本（7） | `View`、`Row`、`Column`、`SafeArea`、`Text`、`RichText`、`Selectable` |
| 控件（13） | `Button`、`TextField`、`Toggle`、`Slider`、`Stepper`、`Segmented`、`Picker`、`Wheel`、`ColorPicker`、`DatePicker`、`Progress`、`ProgressRing`、`Activity` |
| 媒体与绘制（7） | `Symbol`、`Image`、`Video`、`WebView`、`Canvas`、`Shape`、`Shader` |
| 滚动与列表（3） | `Scroll`、`List`、`PageControl` |
| 导航（14） | `Stack`、`Screen`、`Tabs`、`Tab`、`Sheet`、`Alert`、`Popover`、`Overlay`、`Menu`、`Split`、`Destination`、`Sidebar`、`Router`、`Route` |
| 窗口、菜单与其它（7） | `Window`、`MenuBar`、`MenuItem`、`MenuSeparator`、`WindowCloseGuard`、`WindowKeys`、`Boundary` |

### 各平台上这些元素分别是什么

`docs/components.md` 开头有一张"各平台的控件"总表，下面译出主要几行：

| 元素 | iOS | Android | macOS | Windows | Linux | Web |
| :--- | --- | --- | --- | --- | --- | --- |
| `Text` | `UILabel` | `TextView` | 作标签用的 `NSTextField` | Asuka 自绘 | `GtkLabel` | 页面文本 |
| `Button` | `UIButton` | `MaterialButton` | `NSButton` | `BUTTON`，画成 Fluent 样式 | `GtkButton` | `<button>` |
| `TextField` | `UITextField`，多行为 `UITextView` | `EditText` | `NSTextField`、`NSSecureTextField`，多行为 `NSTextView` | 外框自绘的 `EDIT` | `GtkEntry`、`GtkPasswordEntry`，多行为 `GtkTextView` | `<input>`，多行为 `<textarea>` |
| `Toggle` | `UISwitch` | `MaterialSwitch` | `NSSwitch` | 画成拨动开关的复选框 `BUTTON` | `GtkSwitch` | `<input type="checkbox" switch>` |
| `Slider` | `UISlider` | Material 的 `Slider` | `NSSlider` | trackbar | `GtkScale` | `<input type="range">` |
| `Segmented` | `UISegmentedControl` | Material 的分段按钮 | `NSSegmentedControl` | 自绘，仿 Windows Community Toolkit | 连成一组的 `GtkToggleButton` | 单选组里的一组按钮 |
| `Wheel` | `UIPickerView` | `NumberPicker` | `NSPopUpButton` | 下拉式 `COMBOBOX` | `GtkDropDown` | `<select>` |
| `Progress` | `UIProgressView` | `LinearProgressIndicator` | `NSProgressIndicator` | 画成 Fluent 样式 | `GtkProgressBar` | `<progress>` |
| `Image` | `UIImageView` | `ImageView` | `NSImageView` | GDI+ 绘制 | 取自 GDK 纹理 | `<img>` |
| `Symbol` | SF Symbols | Material Symbols | SF Symbols | Segoe Fluent Icons | 图标主题的符号图标，没有则用 Material Symbols | Material Symbols |
| `Video` | `AVPlayerViewController` | Media3 | `AVPlayerView` | WebView2 里的 `<video>` | `GtkVideo`（GStreamer） | `<video>` |
| `WebView` | `WKWebView` | Android 的 `WebView` | `WKWebView` | WebView2 | `WebKitWebView`（WebKitGTK 6.0） | `<iframe>` |
| `Scroll` | `UIScrollView` | `NestedScrollView` | `NSScrollView` | Asuka 自己实现，滚动条为 Fluent 样式 | `GtkScrolledWindow` | 可滚动元素 |
| `List` | `UICollectionView` | `RecyclerView` | `NSScrollView` 里由 Asuka 回收的行 | 由 Asuka 回收的行 | `GtkScrolledWindow` 里由 Asuka 回收的行 | 由 Asuka 回收的行 |

几个值得单独一提的映射：

- **`Picker`**：iOS 上是带弹出指示符的 `UIButton`，点开的菜单勾选当前项；Android 上是 `TextInputLayout` 包着不可输入的 `MaterialAutoCompleteTextView`；macOS 是 `NSPopUpButton`；Windows 上是自绘成 WinUI 3 `ComboBox` 样式的下拉列表框，列表在浮出面上即时自绘；Linux 是 `GtkDropDown` 加 `GtkStringList`；Web 是 `<select>`。
- **`List`**：手机上直接用平台的回收列表（`UICollectionView`、`RecyclerView`）；macOS、Windows、Linux 和 Web 没有能承载任意视图行的列表控件，由 Asuka 在平台的滚动视图里自己回收行。只为屏幕上的单元格建行，滚走的单元格复用给别的条目，只更新不同的属性。`examples/list10k` 是一万行的例子。
- **`Toggle { checkbox: true }`**：是复选框——Android 的 `MaterialCheckBox`，Mac 和 Windows 的复选框，`GtkCheckButton`，浏览器的复选框；iOS 没有复选框，就画一个圆圈、选中时打勾，样子仿系统的"提醒事项"。

### 导航

| 导航元素 | iOS | Android | macOS | Windows | Linux | Web |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Stack`（导航栈） | `UINavigationController` | 带转场和预测性返回的顶部应用栏 | 窗口工具栏（返回按钮、栏按钮、搜索框）与标题 | 屏幕上方的 header bar | `AdwNavigationView` | Asuka 自绘的 header bar |
| `Tabs` | `UITabBarController` | Material 底部导航栏 | `NSTabView` | 顶部标签栏，仿 WinUI 的 `NavigationView` | `AdwViewStack` 配 view switcher | 底部标签栏 |
| `Sheet` | 带 detent 的 sheet | `BottomSheetDialog` | 附着在当前窗口上的 sheet 窗口 | 禁用下层窗口的模态窗口 | `AdwDialog` | 模态 `<dialog>` |

导航相关的 API 很薄：`push(Screen(…))`、`pop()`、`depth()` 作用于离调用代码最近的那个栈；`screen Name(…) { }` 声明一个根是 `Screen` 的组件。`Router` 与 `Route` 给每个屏幕一个地址，支持 `:id`、`*rest`、重定向、守卫，并且状态可以从地址恢复——`asuka dev` 重载、浏览器刷新、桌面窗口下次启动都能回到原来的屏幕。

### 自己的外观：std/base

`std/base` 的组件只有行为没有外观：根零件持有状态，各零件是应用可以随意摆放和设样式的单个元素，状态以变体的形式暴露给调用方的样式（`checked { … }`、`open { … }`、`highlighted { … }`）。它们建立在核心与各宿主为 RFC 0010 新增的能力之上：任何视图可获焦、读屏器的角色与状态、`Overlay` 元素（内容放在窗口之上的图层里，由核心定位到锚点旁，放不下时翻转）。

| 组 | 组件 |
| --- | --- |
| 动作 | `Button`、`Toggle`、`ToggleGroup`、`Toolbar` |
| 选择 | `Checkbox`（及 `CheckboxGroup`）、`Switch`、`RadioGroup` 与 `Radio`、`Select`、`Listbox`、`Combobox` |
| 取值 | `Slider`、`NumberField`、`Progress`、`Meter` |
| 表单 | `Field`（含标签、说明与错误）、`Input`、`Fieldset`、`Form` |
| 展开 | `Collapsible`、`Accordion`、`Tabs` |
| 弹出 | `Dialog`、`AlertDialog`、`Popover`、`Tooltip`、`PreviewCard`、`Menu`、`ContextMenu`、`Menubar` |
| 其它 | `Avatar`、`ScrollArea`、`Separator`、toast（`Toasts`、`ToastViewport`） |

我数了 `std/base/*.asuka`，`pub component` 声明共 107 个（把零件都算在内，分布在 9 个源文件里）。`docs/components.md` 同时提醒：平台控件做得更多的场合仍然优先用平台控件，例如 iOS 日期选择器的滚轮、输入框的自动填充、分享面板；两套可以在同一屏混用。

### 标准库与平台 SDK

随 CLI 附带两套包，不需要 `asuka add`（`docs/stdlib.md`）。标准库 `std/…` 是语言自己的库，各平台相同，文档列了 38 个（其中 `std/json`、`std/math`、`std/embed` 属于编译器的一部分，`std/` 目录下是另外 35 个）。按用途归类（归类是我的划分）：

| 类别 | 包 |
| --- | --- |
| 数据格式与解析（8） | `std/json`、`std/toml`、`std/csv`、`std/regex`（RE2 语法，线性时间）、`std/semver`、`std/markdown`、`std/html`、`std/url` |
| 数值与计算（5） | `std/math`、`std/decimal`（精确十进制，用于金额）、`std/bigint`、`std/collections`（堆、有序映射、有序集合）、`std/random` |
| 系统与网络（7） | `std/fs`、`std/http`、`std/net`（TCP、UDP、TLS 1.2 与 1.3）、`std/websocket`、`std/os`、`std/command`、`std/watch` |
| 存储与状态（3） | `std/sqlite`、`std/store`、`std/storage` |
| 编码、压缩与加密（4） | `std/encoding`、`std/compress`、`std/archive`、`std/crypto` |
| 界面相关（4） | `std/base`、`std/svg`、`std/chart`、`std/lottie` |
| 其它（7） | `std/time`、`std/i18n`、`std/term`、`std/log`、`std/flag`、`std/template`（Jinja 语法的模板）、`std/embed` |

平台 SDK `platform/…` 封装设备、系统服务和商店，文档列了 60 个，`sdk/` 目录下也正好是 60 个子目录：

| 类别 | 包 |
| --- | --- |
| 设备与环境（15） | `device`、`camera`、`record`、`scan`、`vision`、`photos`、`imageedit`、`sensors`、`location`、`nfc`、`bluetooth`、`screen`、`power`、`network`、`maps` |
| 系统服务（36） | `notify`、`push`、`background`、`periodic`、`sharesheet`、`compose`、`contacts`、`calendar`、`library`、`preview`、`print`、`document`、`dialog`、`shell`、`apps`、`recent`、`login`、`dock`、`hotkey`、`tray`、`widget`、`liveactivity`、`splash`、`update`、`crash`、`webview`、`webauth`、`js`、`secure`、`biometric`、`appearance`、`accessibility`、`integrity`、`tracking`、`agerange`、`host` |
| 商店与账号（5） | `purchase`、`pay`、`appleauth`、`review`、`icloud` |
| 媒体（4） | `audio`、`nowplaying`、`speech`、`transcribe` |

### 设备与服务

`docs/device.md` 有 148 KB、45 个二级小节，逐一说明每个包的 API、它带来的权限，以及在每个平台上的行为。原则是"一套 API，到处一样"：iOS 和 Android 几乎拥有全部能力；macOS、Windows、Linux 上，Asuka 用桌面系统自己的服务来回应同一个包；浏览器里用 Web API。平台没有的东西，包以 `notAvailable` 之类的错误、一个指明缺什么的错误，或者一次什么也不做的调用来回答。覆盖面包括相机与录像、条码识别、图片内容识别、相册、剪贴板与分享、网页登录、文件预览、打印与从 HTML 生成 PDF、邮件与短信、定位（含后台更新与地理围栏）、通知与推送、声音与正在播放、网络状态、保存到媒体库、后台任务、接收其它应用的分享、离屏 JavaScript、Apple 登录、钱包支付、生物识别、录音、语音转文字、屏幕与启动画面、地图、后台刷新、商店相关的评价与完整性校验、传感器、图片编辑、语音合成、通讯录、日历、桌面小组件、实时活动（Live Activities）、快捷指令、触感反馈和崩溃报告。

### 内购、NFC、蓝牙、iCloud

- **内购**（`docs/purchases.md`，`platform/purchase`）：消耗型、非消耗型、自动续期与不续期的订阅。各平台走各自的商店：iOS 与 macOS 是 App Store 的 StoreKit 2，Android 是 Google Play 的 Play Billing Library 9，Windows 是 Microsoft Store 的 `Windows.Services.Store`，Web 是 Trusted Web Activity 里的 Digital Goods API；Linux 没有商店。
- **NFC**（`docs/nfc.md`，`platform/nfc`）：读写 NDEF 消息、标签 ID、原始指令。iOS 用 Core NFC 和系统的扫描面板，Android 用 reader mode，Web 是 Android 上 Chrome 的 Web NFC；桌面没有。
- **蓝牙**（`docs/bluetooth.md`，`platform/bluetooth`）：Bluetooth LE，既能做中心设备（扫描、连接、读写、订阅特征值），也能做外围设备（提供服务、广播）。底层是 Core Bluetooth、Android 的 `BluetoothLeScanner` 与 GATT、WinRT、BlueZ、Chromium 的 Web Bluetooth。
- **iCloud**（`docs/icloud.md`，`platform/icloud`）：键值存储（跟着用户走的小值）和 iCloud Drive 里的应用文档（列出、读写、下载、驱逐、解决冲突）。只有 iOS 和 macOS；不支持 CloudKit 数据库。

### 桌面、命令行程序、数据、国际化

- **桌面**（`docs/desktop.md`）：托盘图标与 Dock 菜单、挂在托盘图标上的浮出窗口、常驻后台、全局快捷键、面板与启动器、枚举已安装的应用、点击穿透窗口、文件对话框、在文件管理器中显示、单实例、退出前询问、最近文档、每个文档一个窗口并自动保存、开机启动、Now Playing、显示器与电源、任务栏图标上的进度。
- **命令行程序**（`docs/programs.md`）：声明了 `fn main()` 的包是一个程序，没有窗口，用同一种语言和同一个标准库，编译成 macOS、Windows、Linux 的原生可执行文件。配套的包有 `std/os`、`std/flag`（按结构体定义解析命令行）、`std/command`、`std/term`、`std/log`，以及文件、压缩包、JSON、TOML、CSV、模板、HTTP 服务端、TCP 与 TLS、加密。一个应用也可以自带程序。
- **数据**（`docs/data.md`）：小值用 `std/storage` 与 `std/store`（存在平台的偏好设置里：UserDefaults、SharedPreferences、`localStorage`、Windows 与 Linux 上的一个文件）；记录用 `std/sqlite`，SQLite 编译进应用，查询在主线程之外执行，`db.watch<T>(sql, args)` 是实时查询，只在它读到的表被写入之后重跑；机密用 `platform/secure`；跨设备的小值用 `platform/icloud`；文档用 `platform/document`。网络是 `std/http`、`std/websocket`，另有监视文件变化的 `std/watch`。
- **国际化**（`docs/i18n.md`）：每个语言一个 JSON 消息目录，ARB 格式，消息用 ICU 语法，由编译器读取并在编译期检查。

```json
{
  "unread": "{count, plural, =0 {No unread messages} one {# unread message} other {# unread messages}}"
}
```

```asuka
component Inbox {
  state count = 3

  Column {
    Text(tr.unread(count: count))   // "3 unread messages"; "3 ungelesene Nachrichten"
    Button(tr.markAllRead()) { on press { count = 0 } }
  }
}
```

写在绑定里的消息同时跟随它的参数和应用的语言：切换语言时，每条说了消息的绑定重说一遍，别的都不运行。数字与日期的格式来自核心内置的 CLDR 表。`asuka dev --lang en-XA`、`--lang ar-XB`、`--dir rtl` 提供伪语言环境，在任何翻译存在之前就能检验布局。

### 官方的 parity 自比

`docs/parity.md` 是项目自己做的一张能力对照表，拿 Asuka 与 SwiftUI、Expo（React Native）逐项比较，每行是应用常需要的一样东西。这是官方自比，表中的 ✓ 全部出自作者之手，没有第三方验证。符号的含义照原文是 "✓ has it · ◐ in part (what's missing is said) · ✗ not yet"。我数了全文（不含图例那一行）：170 行里有 167 个 ✓、4 个 ◐、1 个 ✗。

- 4 个 ◐：Lottie（Windows 与 Linux 上是空盒子）；语音转文字（Linux 与 Web 上没有）；GUI 测试（框架自己的示例能在模拟器上跑，但应用还没有可用的运行器）；应用的目录（只有一个 `fs.appDir()`，没有分开的配置、缓存、日志目录）。
- 1 个 ✗：空中更新（OTA）。

同一页还有两张桌面端的表，把 Asuka 与 Electron、Tauri、Wails、React Native for Windows/macOS，以及与 Electron、MyGo 作比。文末的 "Not yet" 一节按"应用最想念的程度"排了序：带参数与实体的 App Intents、用应用自己布局的小组件、空中更新、在模拟器与仿真器上运行的应用级 GUI 测试。

## 开发体验与工具链

### 前置要求

Asuka 不自带交叉编译器，发布构建用各平台自己的工具链，所以要为哪个平台构建，就得有那个平台的工具（`docs/getting-started.md`）：

| 目标平台 | 需要什么 |
| --- | --- |
| iOS | Apple 芯片的 Mac，Xcode 26 或更新，以及 iOS 模拟器或一台 iPhone。文档特别注明 Intel Mac 不是 Asuka 的开发环境 |
| Android | Mac、Windows 10/11 PC（x64 或 Arm）或 Linux，装有 Android Studio，并从其 SDK Manager 装一个 NDK；一台模拟器或开了 USB 调试的手机。Gradle 需要 17 到 24 之间的某个 JDK |
| macOS | Apple 芯片的 Mac，Xcode 26 或更新，或其命令行工具。构建出的应用运行在 macOS 11 及以上；加 `--arch amd64` 可为 Intel Mac 构建 |
| Windows | Windows 10/11 的 PC（x64 或 Arm），装有 LLVM 的 clang，或装 Zig 并设 `ASUKA_CC=zig`。`WebView` 与 `Video` 依赖 Edge WebView2 Runtime |
| Linux | 一个 C 编译器，GTK 4.14 与 libadwaita 1.5 或更新，运行在 Wayland 或 X11 上。`WebView` 另需 WebKitGTK 6.0，`Video` 与音频另需 GStreamer |
| Web | 一个浏览器，以及用来构建 WebAssembly 的 Zig |

装了 Zig 之后，`asuka build` 可以在任何系统上构建 Windows 与 Linux 应用；Mac 应用只能在 Mac 上构建。

### 安装与创建项目

README 的 Quick start：

```sh
curl -fsSL https://asuka.egoist.dev/install.sh | sh
# Windows, in PowerShell: irm https://asuka.egoist.dev/install.ps1 | iex
asuka new hello
cd hello
asuka dev --platform ios     # or android, web; on a Mac, PC or Linux, asuka dev alone runs it there
asuka test                   # its test blocks
```

安装脚本从 GitHub release 下载 CLI，对照校验和之后装到 `~/.asuka/bin`（Windows 上是 `%LOCALAPPDATA%\Programs\asuka\bin`），接着下载本机的预编译库，让第一次构建不必等待。`asuka upgrade` 升级 CLI 自身；CLI 每天在后台查一次新版本，只在命令结束时提示，`ASUKA_NO_UPDATE_CHECK=1` 可以关掉。RFC 0007 曾计划把 CLI 发布到 npm（`npm i -g @egoist/asuka`），当前文档给出的安装方式只有安装脚本，npm 包是否存在我未能核实。

`asuka new hello` 生成四样东西：`app.asuka`（一个组件、显示它的 `app` 块，以及一个 test）、`asuka.toml`、给编码智能体看的 `AGENTS.md`、`.gitignore`。`asuka new --lib` 建库，`--bin` 建命令行程序，`--lib --native` 建带各平台工程的 native package。

### dev 循环与热重载

`asuka dev` 把应用跑在一个"播放器"（player）里。播放器是应用的壳——名字、ID、图标、权限声明、native package 的平台代码——由 `asuka dev` 为目标平台构建一次、安装并启动，但不包含应用自己的代码。随后 CLI 把应用发给它；每次保存，CLI 重新编译并把新版本发过去，播放器原地加载并报告结果。`docs/development.md` 给出的终端输出示例是：

```
asuka: compiled in 3.1 ms
asuka: reloaded in 2.2 ms, 4 states kept
```

这是文档里的示例输出，不是基准测试。Web 端的示例是 `asuka: reloaded in 1.1 ms, 3 states kept`。

**它保留了什么。** `docs/development.md` 写得很具体：重载保留应用的每一个 `state`，不需要写任何代码。每个状态单元按"组件在视图树中的位置加名字"来识别（例如 `Inbox.query`），新模块里同位置同名的单元从旧值开始；值按字段名、case 名转换成新模块的类型，新增字段取默认值，删掉的字段丢弃；类型无法转换（`int` 变成了 `string`）的 state 从初始值重来。

**它不保留什么。** 你改了初始值的那个 state 从新初始值开始；改名或挪到别的组件的 state 重来；`let` 是重新算的，谈不上保留；task 和 effect 在新模块里重新开始，保存时正在跑的 task 会被取消。在终端按 `r` 可以让所有播放器丢掉状态重新开始。

文档之间有一处不一致需要指出。`docs/development.md` 说视图是由新模块重新创建的（原话 "The views are made again from the new module"），保留的是状态；而 README 写的是 "reloads it in the running app in milliseconds, its state kept"，`docs/language/README.md` 与 `docs/mygo.md` 则说状态和原生视图都保留。RFC 0007 的设计意图确实是保留原生视图。我的判断是以最具体的 `docs/development.md` 为准：状态确定保留；原生视图是否跨重载复用，当前文档没有给出可靠的结论。

**保存之后发生什么，取决于改的是哪类文件。** `.asuka` 文件：编译并原地重载。`asuka.toml`、`asuka.lock`、`assets/` 下的文件、语言目录、native package 的 Swift、Kotlin、JavaScript、`Info.plist` 与 entitlements：重新构建并启动播放器，应用从头开始。应用自己的 C 代码、头文件或 `extern` 声明的改动同样触发重建（`docs/c.md`）。

**与手机连接。** iPhone 插着线时经 USB（usbmuxd）连接，不需要在同一网络；拔线后播放器经网络连回 Mac，端口 8791。Android 经 adb。Web 端在 `http://localhost:8790/` 提供页面，`--lan` 可以让手机浏览器访问。

**错误浮层。** 从 v0.2.10 起，未捕获的错误和编译失败的错误都以浮层显示在应用之上，列出消息、出错的源码行和调用栈，提供 Dismiss 与 Reload。浮层用各平台自己的视图绘制，所以即使出问题的正是应用自己的视图，它也能显示。发布构建永不显示它。

**机制是什么。** 这里需要纠正一个容易产生的误会：热重载靠的不是"给运行中的进程打补丁"。RFC 0003 的标题虽然是 "In-process code patching and an interpreted app package"，它的状态却是 Rejected——那篇 RFC 记录的是作者否决了两条路：Subsecond、InjectionNext 那种就地修补函数的做法，以及用 Go 解释器跑应用的做法。否决前者的理由包括 Go 不用 cgo 和 `plugin` 就加载不了代码、界面里最常见的闭包没法修补、必须关闭内联优化才能让调用经过可修补的函数、类型变更无论如何都修补不了。RFC 0007 选的是第三条路：开发态运行字节码，由核心里自有的 VM 执行，换模块时按位置和名字保留状态单元。

### 调试与 DevTools

RFC 0005（Devtools，状态 Draft）描绘过一整套工具：错误浮层、基于 Delve 的调试器、可查看视图树与信号的检查器、走 Chrome DevTools 协议的网络与日志面板、pprof 性能剖析。这篇 RFC 是按旧的 Go 运行时写的，其中 Delve、pprof 等部分已随 Go 运行时的移除而失去前提；检查器、调试器、网络面板在当前文档里找不到对应的功能描述。已经落地并且有文档可查的是下面这些：

- **错误浮层**（v0.2.10，六端）。
- **语言服务器** `asuka lsp`：输入时的诊断、补全、悬停文档、跳转定义、引用、重命名、格式化、符号与语义高亮，走 LSP 3.17。
- **编辑器支持**：VS Code 扩展在 `editors/vscode`，需要自己用 vsce 打包安装；Zed 扩展在 `editors/zed`，作为开发扩展安装；另有 tree-sitter 语法 `editors/tree-sitter-asuka` 供其它编辑器做高亮。任何支持 LSP 的编辑器都能直接连 `asuka lsp`，文档给了 Neovim 与 Helix 的配置。
- **带错误码的诊断**：终端输出形如 `app.asuka:14:9: error[write-in-binding]: …`，附一行修复建议和文档链接；`asuka explain <code>` 离线打印该错误码的说明页；`asuka check --json`、`asuka test --json` 输出逐行 JSON。`docs/errors/` 下有 124 个 Markdown 文件，内容出自 `lang/diag` 的一张表，由它生成，带中文、日文版本。
- **运行时诊断**（仅开发构建）：核心在应用运行时报告 `effect-loop`、`load-waterfall`（一个 load 白等了另一个）、`long-hold`（加载超过两秒却没有任何地方读 `loading`）、`wide-fanout`（一次写入跑了超过一千个绑定）、`effect-in-effect-pass`。
- **快照与脚本**：桌面上设 `ASUKA_SNAPSHOT=out.png` 可在窗口显示后存成 PNG 再退出，`ASUKA_DUMP=1` 同时导出视图树，`ASUKA_SCRIPT="tap:Add;tap:Add"` 先执行操作；Linux 下配合 Xvfb 可在 CI 里运行。

### CLI 命令表

子命令列表取自 `cmd/asuka/main.go`，用法取自各篇文档：

| 命令 | 作用 |
| --- | --- |
| `asuka new <dir>` | 创建项目：默认是应用；`--lib` 是库，`--bin` 是命令行程序，`--lib --native` 是 native package |
| `asuka dev` | 运行应用并在保存时重载。`--platform ios|android|web`；手机上用 `--device`、`--team`；另有 `--lang`、`--dir rtl`、`--once`、`-v` |
| `asuka build` | 发布构建。`--platform`、`--arch`、`--sign`、`--notarize`、`--appstore`、`--simulator`、`--apk`、`--xcframework`、`--aar` |
| `asuka publish` | 构建并上传：TestFlight 与 App Review、Google Play 的轨道、桌面的签名更新 |
| `asuka test` | 运行 `test` 块。`--run`、`--platform`、`--fuzz`、`--bench`、`--cover`、`--json`、`--update` |
| `asuka run <file>` | 编译并运行单个文件：先跑它的 test，再显示应用画面 |
| `asuka check` | 为每个平台检查包，`--json` 输出机器可读的诊断 |
| `asuka fmt` | 格式化 `.asuka` 文件 |
| `asuka lsp` | 语言服务器 |
| `asuka doc <pkg>` | 把一个包的文档打印成 Markdown |
| `asuka explain <code>` | 打印一个错误码的说明页 |
| `asuka guide` | 把当前安装版本的语言与工作流打印成一页 |
| `asuka add`、`asuka remove`、`asuka install` | 依赖管理 |
| `asuka pkg publish` | 把包发布到 npm registry |
| `asuka native generate`、`check`、`add` | native package 的胶水代码 |
| `asuka i18n init`、`add`、`check` | 消息目录 |
| `asuka update keygen` | 生成给桌面更新签名的密钥对 |
| `asuka cache stats`、`clean` | 构建缓存 |
| `asuka upgrade` | 升级 CLI 自身 |

### 配置文件：asuka.toml

`asuka dev` 与 `asuka build` 读同一个 `asuka.toml`，所有键都是可选的。`docs/shipping.md` 的示例：

```toml
name = "Notes"
id = "com.example.notes"
version = "1.2"
build = 7
icon = "icon.png"

[ios]
team = "ABCDE12345"

[android]
keystore = "upload.jks"
keyAlias = "upload"
```

`id` 在 iOS 与 macOS 上是 bundle ID，在 Android 与 Linux 上是 application ID，在 Windows 上是 AppUserModelID。`version` 是用户看到的版本，`build` 是上传计数，`asuka publish` 会在商店最高构建号之上自动加一。其它顶层键管强调色、URL scheme 与应用链接、文件类型、分享目标、启动画面、小组件与快捷指令；`[c]` 管应用自己的 C 代码；`[updates]` 管桌面自动更新；`[bin]` 管应用自带的命令行程序。完整的键、类型、默认值与各平台含义见 `docs/asuka-toml.md`。

### 直接调用 C 与 native package

两套"逃生舱"让应用触达 Asuka 没有封装的东西。`docs/c.md` 讲的是直接调 C：用 `extern` 声明 C 函数，编译器生成做类型转换的胶水，没有 libffi，也没有序列化。

```asuka
extern fn zlibVersion() -> CString
extern fn crc32_of(data: bytes) -> UInt32

fn checksum(text: string) -> u32 = crc32_of(text.bytes())
```

应用的 C 源码随核心一起为每个目标编译（Web 上编进 WebAssembly 模块）。`[c]` 的子表按平台追加要链接的库和 framework，还可以指定按 SHA-256 校验的下载源码包，以及各目标的预编译静态库。

`docs/native.md` 讲的是 native package：在 Asuka 里声明一个模块或视图，各平台用自己的语言实现，由 `asuka native generate` 生成两侧的类型化胶水：

```asuka
/// The device's battery.
pub native interface Battery {
  /// The charge, from 0 to 1.
  fn level() -> float
  /// Calls changed as the level changes, until the task is cancelled.
  async fn watch(changed: fn(float))
}
```

一个 native package 是一个带 `asuka.toml` 的普通 Asuka 库，目录里各有各的平台工程：`Package.swift` 与 `swift/`（iOS、macOS）、`android/` 下的 Gradle 模块、`web/` 下的 ES 模块、`desktop/` 下的 C（Windows、Linux）。文档给出的分工是：有 C API 的库直接用 `extern`；只有平台自己的语言才够得着的东西（UIKit、Android 的 API、DOM、厂商的 Swift 或 Kotlin SDK）和视图，才写 native package。

### 包管理

包发布在 npm registry 上，但安装它们的是 `asuka` CLI，不需要 Node，也不会产生 `node_modules`。`asuka add @acme/charts` 把依赖写进 `asuka.toml` 的 `[dependencies]`，解析结果记在 `asuka.lock`。版本选择采用最小版本选择（Go 模块的做法）：每个包在整个应用里只有一个版本，一次构建不会因为别人发布了新版本而改变；两个不兼容的大版本是两个包。每个压缩包在使用前对照 `asuka.lock` 记录的 SHA-512 校验，安装时不执行任何脚本。也支持 `github:` 与 `file:` 形式的依赖。

### 面向编码智能体

这是这个项目很鲜明的一个方向。`asuka new` 会在每个新项目里写一份 `AGENTS.md`，告诉编码智能体如何检查、测试、查阅错误码，并先读 `asuka guide`——后者的内容在构建 CLI 时由文档生成，不会与编译器脱节。`eval/` 目录把这件事做成了可度量的实验：12 个小应用（计数器、待办、搜索、设置页、加载中的个人主页等），每个有提示词和检查行为的测试，让一个只拿到 `AGENTS.md` 的智能体从零项目开始写。`eval/README.md` 记录的第一次运行（2026-11-18，Claude Haiku 5.5 经 Claude Code）结果是 12 个任务全部通过，共 66 次编译往返，平均每个任务 5.5 次。这是作者自己的实验，样本只有一个模型、一次运行。

## 测试体系

### 应用层：语言内的 test 块

应用的测试是写在代码旁边的 `test` 块，`asuka test` 不需要设备、窗口或显示器就能运行它们。`docs/testing.md` 的例子：

```asuka
component Counter {
  state count = 0
  Column {
    Text("Count: {count}")
    Button("Add") { on press { count += 1 } }
  }
}

test "Add counts" {
  let app = mount(Counter())
  app.tap("Add")
  app.tap("Add")
  app.expect("Count: 2")
}
```

它的工作方式值得展开，因为这决定了测试能信到什么程度：

- **`mount` 把视图挂在一个替代平台上**，它保留应用创建的视图而不去创建平台的视图。其余一切都按应用真实运行的方式运行：状态、effect、task、Asuka 自己的布局、导航、列表绑定行、sheet 与 alert。
- **默认按 iPhone 的规格跑**（iOS，390 × 844 点）。`asuka test --platform android` 可以换成别的平台，测试会按那个平台编译，带上它专属的文件和 `@platform` 取值。
- **文字测量是个近似**：每字符 8 个点、每行 20 个点，不管字体是什么。所以视图之间的相对位置是可信的，精确到点的尺寸不可信。一个在 iPhone 上会换行的标签、一个只在德语下才溢出的布局，在这里发现不了。
- **时间只在没有别的事可做时才前进**：测试里的 `sleep(5s)`、task 里的定时器都不占时间；等待一个永远不来的东西会立刻失败。`time.now()` 从 2026-01-01T00:00:00Z 开始，时区是 UTC，每个测试有自己的空目录作为应用目录（`docs/stdlib.md`）。
- **测试按用户看到的文字找东西**：一段文本、按钮的标题、输入框的提示语、无障碍标签、屏幕标题、标签页、alert 的按钮。只有用户看得见的才算数：每个栈最上面的屏幕、选中的标签页、已经呈现的 sheet 与 alert、列表里放得下的行。
- **每个动作返回前都会稳定下来**：它改动的东西完成布局，列表完成绑定，应用的 task 投递的工作跑完。

一个完整的断言失败消息长这样（`docs/testing.md`），会把当时屏幕上的内容按视图列出来：

```
ok   Add counts
FAIL Remove empties the list (app.asuka:41)
     the screen doesn't show "No items"
     View 0,0 390x844
       Text 0,0 390x20 "Item 1"
asuka: 1 of 2 tests failed
```

除了普通的例子式测试，`asuka test` 还把几种测试做进了语言和工具：

| 能力 | 用法 | 要点 |
| --- | --- | --- |
| 属性测试 | `test "名字" (a: Span, b: Span) { … }` | 每个跑 100 组生成的输入；失败时自动收缩到最简单的反例并打印种子；`--seed random`、`--cases 1000` |
| 模糊测试 | `asuka test --fuzz` | 按覆盖率引导生成，每个属性测试默认 10 秒；反例存进 `testdata/fuzz/`，以后每次 `asuka test` 先跑保存的反例 |
| 快照 | `expectSnapshot(value)`、`expectInlineSnapshot(value)` | 第一次运行写入，之后比较；CI 里缺快照直接失败而不是写入；`--update` 更新 |
| 基准 | `bench "名字" { … measure { … } … }` | 按发布构建（编译成 C）计时，报告时间、分配，以及每次迭代到达宿主的工作量；`--compare` 对比两次结果 |
| 覆盖率 | `asuka test --cover`、`--cover-lcov`、`--cover-html` | 行覆盖与分支覆盖，可输出 lcov 格式 |

设备相关的包都有测试替身：`mount(Inbox(), provide: Mailbox.fake([sample]))`，以及 `location.fake()`、`purchase.fake(products)` 这类，由测试来推动设备的行为。没有替身的 native package，其调用在测试里像在没有这项服务的平台上一样抛 `unsupported`。测试文件可以放在任何源文件里，也可以单独放进以 `_test.asuka` 结尾的文件，这些文件只在跑测试时属于这个包。

### 仓库层：框架自己怎么测

`DESIGN.md` 的 Testing 一节描述了框架自身的测试，规模远大于一个四周大的项目给人的预期：

- **C 核心**：53 个 `*_test.c` 文件，全部在 ASan 与 UBSan 下运行。内容包括信号（无毛刺、惰性、释放、批处理）、布局（与 Chrome 的结果对比）、ops（与黄金批逐字节一致）、替代平台上的 UI 运行时（一次写入只产生一个 `SetProp`；一万项的列表只绑定看得见的；弹出屏幕会释放它创建的所有所有者；稳态刷新零分配，用 `ak_alloc_count` 计数）、VM 与发布后端（每个模块在两边都跑，结果必须一致）。
- **编译器**：解析器与打印器；检查器的诊断（测试数据里的 `// ERROR` 注释）；一批程序在 VM 上和编译成 C 后都要打印同样的输出。
- **各平台宿主**：macOS 宿主让每个测试的应用跑在 Mac 播放器上，经自动化接口驱动并读回视图树；Windows 宿主把应用用 Zig 构建成一个可执行文件，在 Windows 上（或在虚拟机里经计划任务）用 `ASUKA_SCRIPT` 驱动，检查导出的视图树和 PNG；Linux 宿主在 `xvfb-run -a dbus-run-session` 下于真实的 GTK 窗口里驱动应用。
- **线协议**：C 编码器与生成的 Swift、Kotlin、JavaScript 解码器对同一批黄金数据做往返。
- **端到端**（`e2e/`，构建标签 `e2e`）：示例应用在模拟器、仿真器、桌面和无头 Chrome 上经原生视图驱动；调试构建接受自动化命令（tap、type、submit、back、tab、rotate、dump），所以每个平台跑同一套测试。
- **渲染一致性**（`conformance/`）：每个宿主画同一张包含各种样式情形的测试页，运行器截屏后测量像素——边缘是否落在设备像素上、阴影的高斯 σ、颜色的混合——带容差，而不是和参考图比较，所以一套标准适用于任何缩放下的所有宿主。

贯穿全部测试的一条纪律是：测试从不因为墙上时钟的时间通过或失败，而是等待条件、统计工作量。

CI 在 `.github/workflows/ci.yml` 里，每次推送和 PR 触发，共 7 个任务：`go`（`CGO_ENABLED=0` 构建、vet、全部 Go 测试）、`core`（用 clang 跑核心与构建工具的测试）、`swift`（macOS 上测 iOS 解码器）、`android`、`linux`（Ubuntu 24.04）、`e2e-ios`（macOS）、`e2e-android`。

### 缺口

应用自己的界面测试目前只能停在替代平台上。框架的示例能在模拟器与仿真器上跑 GUI 测试，但应用还没有可用的运行器（`docs/parity.md` 的 Tooling 一表）。想在真实平台上看应用，靠的是 `asuka dev` 和桌面上的快照脚本。

## 打包、分发与更新

### 产物形态

`asuka build` 把应用提前编译并优化，用的是平台自己的编译器，发布的包里没有解释器，`@debug` 为假。`docs/shipping.md` 的总表：

| `--platform` | 产物 | 在哪里构建 | 怎么到用户手里 |
| --- | --- | --- | --- |
| `ios` | `<Name>.ipa`，为 App Store 签名 | 有 Xcode 的 Mac | TestFlight、App Store（`asuka publish`） |
| `android` | `<Name>.aab`，用上传密钥签名 | 任何有 JDK、Android SDK、NDK 的系统 | Google Play（`asuka publish`） |
| `mac` | `darwin-<arch>/`：`<Name>.app` 及其 `.zip`（Apple 芯片；`--arch amd64` 为 Intel）；或 `--appstore` 的 `.pkg` | 有 Xcode 命令行工具的 Mac | 直接下载（签名并公证）；Mac App Store |
| `windows` | `windows-<arch>/`：含 `.exe` 与资源的文件夹及其 `.zip` | Windows 上用 clang，或任何系统用 Zig | zip，或自己的安装包、MSIX |
| `linux` | `linux-<arch>/`：安装前缀、`.tar.gz`、Flatpak manifest | Linux 上用 C 编译器，或任何系统用 Zig | `.tar.gz`、Flatpak |
| `web` | `web/`：静态站点 | 任何有 Zig 的系统 | 任意 Web 服务器或 CDN |

桌面上，Windows 与 Linux 的应用是一个可执行文件——宿主、核心和应用链接在一起，可以跨死代码消除；macOS 是 `Name.app` 里的一个可执行文件。Linux 上 GTK 4 与 libadwaita 来自系统，除非应用显示了 `WebView`，否则不带 Web 视图。Android 的 `.aab` 覆盖 arm64-v8a、armeabi-v7a、x86_64 三个架构，Android 13 及以上；`--apk` 可以改为产出一个含全部架构的签名 APK。`asuka build --platform ios --xcframework` 和 `--platform android --aar` 能把应用嵌进已有的原生工程。

### 体积

| 东西 | 体积 | 出处 |
| --- | --- | --- |
| CLI（v0.2.12 的 release 资产） | `asuka-darwin-arm64.tar.gz` 14.06 MB；`asuka-linux-x64.tar.gz` 14.38 MB；`asuka-windows-x64.zip` 14.56 MB | `releases.json` |
| 预编译库（v0.2.12） | `ios-arm64` 28.06 MB；`darwin-arm64` 32.24 MB；`windows-x64` 21.68 MB；`linux-x64` 28.61 MB；`wasm32` 11.00 MB；`android-arm64-v8a` 12.14 MB | `releases.json` |
| 命令行 hello world 的可执行文件（含 mimalloc） | macOS arm64 803,680 字节；Linux arm64（glibc）986,344 字节；Windows amd64 956,928 字节 | `bench/compiled/README.md` |
| Web 端的计数器应用 | 约 300 KB WebAssembly，gzip 后 115 KB | `docs/web.md` |

最后一项之外，前两行是工具链而非应用。带界面的桌面应用包和一个 iOS `.ipa` 究竟多大，仓库里没有数据，我未能核实。RFC 0008 给过一个间接的参照：去掉 Go 运行时之前，桌面应用为此多带 "about 10 MB"。

### 签名与公证

- **macOS**：默认 ad hoc 签名，只在自己的 Mac 上能跑。对外分发要用 Developer ID 签名并送苹果公证：`asuka build --platform mac --sign "Developer ID Application: …" --notarize <钥匙串配置名>`，构建会等待公证结果、被拒时打印服务日志、通过后把票据装订到应用上。CI 里用 `--notarize env`，从 `ASUKA_APPLE_ID`、`ASUKA_APPLE_PASSWORD`、`ASUKA_TEAM_ID` 读取。推送、Apple 登录、App Attest、iCloud 需要供给描述文件授予的 entitlement，用 `--profile` 指定。
- **Windows**：设了 `ASUKA_WINDOWS_CERT` 才签名。构建用 SHA-256 签名并加盖 RFC 3161 时间戳，证书过期后签名依然有效；Windows 上用 SDK 的 `signtool`，别处用 `osslsigncode`。`.exe` 里链入了图标、版本信息，以及请求 common controls 6、每显示器 DPI 感知和 UTF-8 的清单。
- **Android**：用 `keytool` 生成上传密钥，口令经 `ASUKA_KEYSTORE_PASSWORD` 传入环境变量。
- **iOS**：Asuka 会根据二进制实际使用的 API 自动生成隐私清单；声明了 `shareTarget` 且接收文件时，还需要 App Group。

### 上架

`asuka publish` 先向商店查询有没有会阻断上传的问题（应用是否存在、密钥能否上传、TestFlight 组是否存在），确认无误才构建。每个构建号在商店最高号之上自动加一，不用手工递增。

- **App Store Connect**：需要一个 App Manager 角色的 API 密钥。`--groups` 指定 TestFlight 组，`--notes` 是测试说明，`--review` 创建或更新 App Store 版本并送审，`--release auto|manual` 决定过审后是否自动发布。首次提交所需的截图、隐私问答仍要在 App Store Connect 里填好。
- **Google Play**：需要一个启用了 Google Play Developer API 的服务账号密钥。`--track` 取 `internal`（默认）、`alpha`、`beta`、`production` 或自定义轨道名，`--rollout 0.1` 向十分之一的用户灰度。一个应用的第一个 `.aab` 只能在 Play Console 手工上传。
- **Mac App Store**：`asuka publish` 还不支持上传 Mac 构建，需要自己用 Transporter 上传 `.pkg`（`docs/shipping.md`）。

release 工作流由 `v*` 标签触发，在 macOS 15 和 Ubuntu 上为 13 个目标构建预编译库并打包 CLI，v0.2.12 的 release 共挂了 27 个资产。

### 更新

| 平台 | 更新方式 |
| --- | --- |
| macOS、Windows、Linux | 应用内自动更新：检查源、显示发布说明、下载（能打差量时只下变化的部分）、验证签名、安装并重启。`platform/update` 包提供现成的更新窗口和菜单项 |
| Web | 读取站点的 `version.json`，有新版本时重新加载页面 |
| iOS、Android | 只能经商店更新；没有空中更新 |

桌面自动更新的机制类似 Sparkle。`asuka update keygen` 生成一对 Ed25519 密钥，公钥编进应用，私钥留在你手里；每个更新包是经其 SHA-256 的 Ed25519 签名。更新源可以是 GitHub releases（按 `v1.2.0` 这样的标签）、S3 兼容的桶、任意 HTTPS 目录，或你自己的服务器（服务端只负责挑选清单，签名仍由构建产出）。支持差量更新（默认为之前 3 个版本生成 bsdiff 补丁）和渠道（如 `beta`）。`asuka publish --platform mac|windows|linux` 负责构建并上传，清单最后上传，应用不会读到文件还没到位的清单。

**手机上的空中更新是明确不做的。** RFC 0006 "Code push on phones" 的状态是 Rejected，`docs/parity.md` 的 Tooling 一表在 Over-the-air updates 一行打的是 ✗。起因是 issue #16：2026-11-14 有用户建议尽早支持类似 Expo Updates 的热更新。作者的答复和 RFC 0006 的论证是这样的：

- 两家商店都只允许下载解释执行的代码，不能下发新的原生代码。
- 把应用整体做成可下载的 WebAssembly 太慢。iOS 不允许 JIT，只能解释执行。作者在 Apple 芯片 Mac 上（Go 1.27.3）把 Go 的 WebAssembly 与运行时分开测过：Go 的 WebAssembly 即使在 V8 这样的 JIT 下也比原生慢 3 到 4.5 倍；最好的解释器（WAMR、wasm3）在此基础上再慢 10 到 15 倍。更新一千行中的一行，原生 0.16 ms，WAMR 6.6 ms；挂载一千行，原生 5.7 ms，WAMR 334 ms。
- 只把变化的部分放进 WebAssembly 也不行，因为核心的热路径要调用应用的闭包，每次调用都得跨边界复制数据。

RFC 0007 提到字节码可下载让代码推送"成为可能"，但到采集日没有任何已实现或已计划的文档证据。

## 性能

### 先说清楚数据是谁测的

这个仓库里的性能数字很多，但全部出自作者之手，属于利益相关方的自测，而且有几个需要一并读到的限定条件：

- **界面基准跑在模拟器和仿真器上**，不是真机。`bench/README.md` 自己也写道："A simulator and an emulator are not devices: the numbers compare the frameworks with each other on the same machine; they don't say how fast either is on a phone."。
- **计算类基准大多在满负荷的机器上采集**，所以作者改用 CPU 周期数和退休指令数而不是墙上时间，并在文档里注明了负载（如 "load averages of 80 to 600 on 10 cores"）。
- 没有任何第三方复测。

### 界面基准：Asuka 对 SwiftUI 与 Compose

`bench/` 让同一个应用按各框架官方文档推荐的方式各写一遍，在设定好的帧上执行同一套场景，用同一份计量代码测量。iOS 一侧是 iPhone 17 Pro 模拟器、iOS 27、Apple M5，2026-11-17，3 次运行的中位数（`bench/results/ios.md`）：

| 场景 | Asuka | SwiftUI |
| --- | --- | --- |
| 启动（进程启动到第一帧，ms） | 1394 | 1332 |
| 空闲内存（MB） | 16.6 | 18.5 |
| 挂载 1,000 行（主线程时间，ms） | 88.8 | 174 |
| 挂载后内存（MB） | 37.1 | 101 |
| 改一行，每帧均值（ms） | 1.84 | 4.61 |
| 改一行，第 95 百分位（ms） | 3.20 | 5.64 |
| 改一行，掉帧数 | 0 | 1 |
| 改全部行，每帧均值（ms） | 6.21 | 58.0 |
| 改全部行，掉帧数 | 1 | 120 |
| 滚动，每帧均值（ms） | 1.73 | 1.72 |
| 滚动，第 95 百分位（ms） | 7.16 | 11.8 |
| 滚动，掉帧数 | 6 | 0 |
| 列表滚动后内存（MB） | 28.4 | 33.7 |
| 列表滚动后的峰值内存（MB） | 45.5 | 160 |

Android 一侧是 `sdk_gphone16k_arm64` 仿真器，2026-11-17，同为 3 次运行的中位数，Asuka 对 Jetpack Compose（`bench/results/android.md`）：

| 场景 | Asuka | Compose |
| --- | --- | --- |
| 启动（ms） | 81.0 | 87.0 |
| 空闲内存（MB） | 41.8 | 34.4 |
| 挂载 1,000 行（主线程时间，ms） | 110 | 86.3 |
| 改一行，每帧均值（ms） | 0.72 | 14.2 |
| 改一行，掉帧数 | 3 | 30 |
| 改全部行，每帧均值（ms） | 5.78 | 29.4 |
| 改全部行，掉帧数 | 3 | 86 |
| 滚动，每帧均值（ms） | 11.2 | 14.9 |
| 滚动，掉帧数 | 24 | 35 |
| 列表滚动后内存（MB） | 57.7 | 64.1 |

读这两张表要注意几件事：

- **"改一行""改全部行"的大幅领先正是细粒度更新的预期收益**：1000 个视图都变时，SwiftUI 每帧 58 ms、Compose 29.4 ms，Asuka 是 6.21 与 5.78 ms。
- **Asuka 并非处处领先**。Android 上空闲内存比 Compose 高（41.8 对 34.4 MB），挂载 1000 行更慢（110 对 86.3 ms）；iOS 上滚动时 Asuka 掉了 6 帧而 SwiftUI 一帧未掉。
- **同一基准两次运行可以相差很远**。`bench/README.md` 里嵌的 Android 表是 2026-11-16 的另一次运行（Pixel 仿真器），启动是 465 ms 对 293 ms、挂载是 427 ms 对 377 ms，与次日 `results/android.md` 的 81 ms 和 110 ms 完全不是一个量级。README 在那张较早的表下写明启动与空闲内存落后、正在查找原因。仿真器上的绝对值不可引用，只能看同一次运行里两个框架的相对关系。
- **启动时间在 iOS 上不可比**：README 说明两者在这台模拟器上都超过一秒，大头是模拟器运行时本身。

### 计算基准：编译成 C 之后对 Go、Zig、Bun

`bench/compiled/` 让同样的程序分别用 Asuka（`asuka build`，编译成 C）、Go、Zig、Bun 运行，输出必须一致。最新一张表（2026-11-19，Apple M5，macOS 27，Go 1.27.3；机器有负载，取 5 次交错运行中最少的 CPU 周期数，单位百万）：

| 基准 | 做什么 | Asuka | Go | Asuka / Go |
| --- | --- | --- | --- | --- |
| fib | `fib(38)` 递归 | 422 | 446 | 0.95× |
| sieve | 5000 万以内的素数筛 | 604 | 614 | 0.98× |
| nbody | 500 万步的五体模拟 | 856 | 817 | 1.05× |
| trees | 深度 18 的二叉树，建立并遍历 | 2,548 | 6,605 | 0.39× |
| words | 200 万个单词拼接、拆分、计数 | 475 | 856 | 0.55× |
| json | 20 万个结构体与 JSON 互转五轮 | 2,236 | 3,494 | 0.64× |
| sort | 500 万个整数排序 | 172 | 1,389 | 0.12× |

同一组程序的峰值常驻内存（2026-11-20，单位 MB）：fib 2.9 对 4.6，sieve 52.9 对 55.4，nbody 2.8 对 4.6，trees 19.8 对 41.9，words 99.0 对 143.3，json 123.7 对 197.7，sort 44.4 对 108.0。

结论是纯计算上编译后的 Asuka 与 Go 在同一量级：调用密集和数值计算略慢或持平，分配密集、没有垃圾回收器负担的 `trees` 快 2.6 倍，排序快 8 倍。标准库的对比（`bench/std/README.md`，按 CPU 周期）则是互有胜负：正则匹配 Asuka 是 Go 的 0.09 倍，TOML 解析 0.17 倍，按闭包排序 0.18 倍；而惰性序列 `seq` 是 Go 的 47.85 倍，有序映射 2.73 倍，模板 2.43 倍，字符串拼接 2.52 倍。

### 开发态的 VM

`asuka dev`、`asuka test` 与播放器跑的是字节码 VM。`bench/results/vm.md`（2026-11-19）用退休指令数（十亿）把它和其它解释器放在一起：

| 基准 | Asuka 的 VM | CPython 3.14.8 | LuaJIT 2.1 解释器 | Bun 1.4.4（JIT） |
| --- | --- | --- | --- | --- |
| fib | 1.76 | 3.42 | 0.88 | 0.32 |
| loop | 1.29 | 19.15 | 2.45 | 0.46 |
| sieve | 5.43 | 27.68 | 7.93 | 0.99 |
| nbody | 4.10 | 18.41 | 4.76 | 0.61 |
| trees | 14.51 | 19.46 | 12.18 | 2.61 |

VM 的指令数在表里每一项都少于 CPython，与 LuaJIT 的解释器互有高低，与 JIT 的差距仍然很大。这无关发布性能，只说明开发态的体验不至于拖后腿。

### 没有数据的地方与架构上的性能特征

仓库里**没有**的数据：真机上的任何界面数字；一个真实应用（而非基准程序）的启动时间与内存；桌面 GUI 应用与 iOS 安装包的体积；重载耗时的统计分布——文档只给了几个示例输出。

从架构可以推出下面这些特征（以下是我的分析）：

- **更新成本正比于"读了变化之处的绑定数"，而不是界面大小。** 按路径追踪、相等性截断、每批两次跨越，三者合起来解释了"改一行"基准的结果。代价是一次写入的扇出如果很宽（例如一万行各自读同一个选中项），仍然要跑一万个绑定；RFC 0012 把这一点列为尚未处理的已知问题，运行时诊断 `wide-fanout` 会提醒。
- **布局增量、测量缓存、视图扁平化**把"改一个标签"的代价压到很小（见第七章的指令数对比）。
- **没有垃圾回收器**消除了停顿，但引用计数有它自己的代价：每次赋值都有引用计数操作，而且销毁工作是分散在各处的。`trees` 基准领先 Go、`fib` 略落后，与此相符。
- **发布构建是 AOT 的 C**，与平台代码之间没有脚本引擎那一层。
- **平台之间的成本并不相同。** Windows 上每个视图一个子窗口，视图很多时系统调用开销可能高于其它平台；Web 上每批数据要从 WebAssembly 内存解码到 DOM。
- **开发态跑在解释器上**，不能拿开发态的手感去推断发布性能；`asuka test --bench` 默认按编译成 C 来计时，也正是这个原因。

## 生态与社区

### 官方提供的东西

对一个四周大的项目来说，官方材料的体量大得反常：

- **文档**：英文、简体中文、日文各 172 个 Markdown 页面，结构一一对应。`docs/zh` 有自己的翻译说明 `TRANSLATING.md`，要求"写给中文读者，而不是逐句转写英文"。另有 `docs/errors/` 下每个错误码一页的说明，英文目录里是 122 个错误码页面，中文、日文各有一份对应的。
- **标准库与平台 SDK**：38 个标准库包、60 个平台 SDK 包，随 CLI 附带。
- **给模型和智能体读的文档**：官网把每页文档同时发布成 Markdown（`/docs/shipping.md`、`/zh/docs/shipping.md`），并生成 `/llms.txt`、`/llms-full.txt` 以及中文、日文版本（`website/llms.ts`）。
- **给编码智能体的引导**：每个新项目自带 `AGENTS.md`；`asuka guide` 随 CLI 发布。RFC 0015 明确没有为各个智能体产品单独做 `SKILL.md`，理由是各家读各自的位置，而 `AGENTS.md` 是它们共同读取的那一个。
- **示例**：`examples/` 下 28 个目录，从计数器、待办、导航，到富文本编辑器、Markdown、蓝牙、NFC、托盘、万行列表。
- **编辑器支持**：VS Code 扩展、Zed 扩展、tree-sitter 语法。

### 第三方生态

这是我未能核实的一块。包分发依托 npm registry，但我没有检索 npm 上第三方 Asuka 包的数量与质量，仓库里也没有任何社区包的清单。能确认的只有两点：README 没有展示区；仓库没有列出任何一个用 Asuka 构建的对外产品。作者自己的其它产品用的是什么技术栈，我从现有材料里看不出来。

下载量可以作为需求规模的一个粗略参照。v0.2.12 的 release 资产里，`SHA256SUMS` 被下载了 119 次，macOS arm64 的 CLI 压缩包 61 次，Linux x64 的 56 次，Windows x64 的 5 次，iOS arm64 的预编译库 51 次（`releases.json`，截至 2026-11-25）。也就是说，这个版本的实际安装次数在百量级。

### 社区

社区渠道只有 GitHub issue：Discussions 与 Wiki 都没有开启，README 里没有聊天群或论坛的链接。到采集日，仓库有 20 个未关闭的 issue 与 PR。从标题看，讨论集中在几类：

| 主题 | 例子 |
| --- | --- |
| 对语言转向的疑问 | #48 "Asuka language or Go ?" |
| 更低的系统版本 | #37 询问能否支持 Android 13 以下的版本，发帖人想在 Android 7 的设备上使用 |
| 方向性提议 | #28 探索用 Jetpack Compose 与 SwiftUI 作后端；#13 把播放器做成类似 Expo Go 的开发环境；#12 改进各平台的 CLI 构建与 GitHub Actions |
| 缺陷报告 | #29、#30 关于 WebView；#21 关于保留状态的两个测试 |
| 官网 | #27 希望官网提供浅色模式 |

外部贡献者在增多。pseudoyu 名下有 30 个已关闭的 PR，从 Linux 上重新能构建 CLI，到 iOS、Android 上键盘、输入框、WebView 的一批修复。shreeve 在 11 月 18 日至 23 日提交了 8 个尚未合并的 PR，内容从 macOS 上禁用按钮的文字颜色，到建议改用缩进定义代码块的 RFC 0018 草案。后者如果被接受，将是又一次全量的语法变更。

### 第三方讨论

我检索到的第三方文章很少，而且都停在 Go 版本。掘金上王若风 2026-11-14 的文章《同一行代码，百种渲染：Asuka、React Native 与 Flutter 跨平台渲染机制深度拆解》把 Asuka 描述为 Go 框架，概括其分工是 "Asuka 把布局留在 Go，把控件交给宿主"，并建议使用者固定版本、重点测试输入法与键盘行为。那时 v0.2.0 还没有发布，语言转向尚未发生；我没有找到针对 Asuka 语言版的第三方评测。Hacker News、Reddit、V2EX 上未检索到相关讨论；搜索摘要显示作者的发布渠道主要是 X，相关帖子的原文我未能直接核实。

### 赞助

Asuka 仓库里没有任何赞助信息。对照之下，MyGo 的 README 顶部有赞助商横幅并链接到自己的赞助页。Asuka 是否有独立的赞助渠道，我未能核实。

## 版本演进与 API 稳定性

### 发布历史

| 版本 | 日期 | 要点（据 release 正文） |
| --- | --- | --- |
| v0.1.0 | 2026-11-13 | 正文只有一句 "It begins here."。这是 Go 版的终点 |
| v0.2.0 | 2026-11-17 | C 核心与 Asuka 语言，运行时不再有 Go（PR #38）；组合样式（RFC 0009）；`@platform` 与按平台命名的文件；异步函数编译成可恢复的 C；`std/base` 无外观组件；iCloud |
| v0.2.1、v0.2.2、v0.2.6 | 2026-11-17 | 发布正文只有变更链接 |
| v0.2.8 | 2026-11-18 | `cleanup { }`（RFC 0016） |
| v0.2.9 | 2026-11-18 | 乐观更新、`reload f`、分组加载（RFC 0017）；另有 pseudoyu 的 12 个缺陷修复 PR |
| v0.2.10 | 2026-11-18 | 六端错误浮层；系统服务迁入 `platform/...` 包；可以没有主窗口的应用；CLI 压缩包从约 32 MB 降到约 11 MB |
| v0.2.11 | 2026-11-19 | 安装与升级时拉取本机的预编译库；语言补齐通用编程能力（集合、`json.Value`、`std/term`） |
| v0.2.12 | 2026-11-20 | 发布正文只有变更链接 |

另有 9 个 tag 没有对应的 release：v0.0.1 至 v0.0.4、v0.1.1、v0.2.3 至 v0.2.5、v0.2.7。从 v0.1.0 到 v0.2.12，8 天里发了 10 个带版本号的 release。

### 兼容性政策

没有政策，只有声明。README 的 Alpha 警告原文是 "Asuka is pre-1.0 and changes daily. There is no API stability, no backwards compatibility, and no migration guide yet."。实际发生过的破坏性变更包括：

- **v0.2.0**：从 Go 换成 Asuka 语言，应用代码全部重写。
- **v0.2.7**：`mut`、`extend`、`worker` 成为关键字，同名的标识符需要改名。
- **v0.2.9**：`reload` 成为关键字。
- **v0.2.10**：系统服务迁入包中，`share` 变成 `device.share`，`announce` 变成 `accessibility.announce`，`setColorScheme` 变成 `appearance.setColorScheme`，`mainWindow()` 变成 `window.main()`；发布说明写明 "Breaking: the old names no longer compile"。
- **RFC 0012**：state 的初始化式改为自动跟随，写其跟随状态的 effect 与不带 `key` 的响应式 `for` 变成编译错误。RFC 的原话是 "The language is unreleased, so there's no deprecation period: the behavior changes"。
- **RFC 0014**：所有 `load` 的行为改变——重新请求时不再回到 `.pending`，无需改源码，但界面的表现不同了。
- **RFC 0011**：`int` 溢出从回绕变为抛出错误，依赖回绕的代码要改用 `&+`。

早期版本里 `asuka/...` 形式的导入路径也已改名为 `platform/...`，编译器遇到旧路径会提示新名字（`docs/stdlib.md`）。

### RFC 一览

`rfcs/` 目录有 19 个 Markdown 文件：索引里的 17 篇编号 RFC、一篇未被索引收录的宿主契约附录、一个 README。状态以 `rfcs/README.md` 的索引为准：9 篇 Built，2 篇 Accepted，4 篇 Draft，2 篇 Rejected。

| 编号 | 标题 | 状态 | 问题、决策与理由 |
| --- | --- | --- | --- |
| 0001 | Keep the player's native views across reloads | Draft | 重载时播放器销毁全部原生视图再重建，滚动位置、焦点、视频播放都会丢。决策是让播放器的代理保留已有视图，按创建位置把新树的节点匹配到旧视图上，只创建、销毁、移动真正变化的部分。Go 进程必须重启，能保住的只有播放器那一侧的视图 |
| 0002 | Restore navigation across reloads | Draft | 重载后导航栈回到根屏幕，因为屏幕是闭包，存不下来。决策是记录并重放"只做了导航"的用户操作，遇到有副作用的处理器即止。后续的 URL 路由已另行实现 |
| 0003 | In-process code patching and an interpreted app package | Rejected | 一份否决记录。给 Go 进程打补丁需要 cgo 与 `plugin`，闭包无法修补；用 Go 解释器跑应用会有两套语义且热路径慢。当时一次增量构建加重启不到一秒，已够用 |
| 0004 | asuka test: the same UI tests on the platforms' real views | Draft | 替代平台按每字符 8 点量文字，发现不了真机上的换行溢出与平台自身的行为。决策是"双宿主"：影子宿主供查询，真实宿主负责测量、事件与截图，同一份测试在所有平台上跑 |
| 0005 | Devtools | Draft | 列出要补的工具：错误浮层、调试器、检查器、信号与刷新分析、网络日志、性能剖析。按旧的 Go 运行时设计，其中只有错误浮层已随 v0.2.10 落地 |
| 0006 | Code push on phones | Rejected | 商店只允许下载解释执行的代码；实测下载的 WebAssembly 在最好的解释器下也比原生慢约 50 倍；只修补部分函数又需要一个未在 iOS 与 Android 上验证过的 Go 解释器。结论是暂不做 |
| 0007 | A C core and the Asuka language | Accepted | 核心用 C17 重写，应用改用自研语言；开发态跑字节码 VM，发布态生成 C；编译器用 Go 写。理由是保留一切的重载、更小的体积与更快的启动、编译器能检查的响应式规则、一个可嵌入的核心 |
| 0008 | No Go at run time, and C FFI | Accepted | 桌面宿主也去掉 Go：macOS 用 Swift，Windows 与 Linux 用 C；Go 只留在 CLI、编译器、生成器与测试。Asuka 增加 `extern` 声明直接调 C。理由是桌面应用不必带第二套运行时，包作者应当写平台自己的语言 |
| 0009 | Composable styles | Built | 样式一次只能应用一个，不能组合、不能带参数和条件。决策是 `style:` 接受列表，条目可带参数与条件，样式可以组合，主题经 `use` 提供。条件条目在核心里实现为图层；"样式作为值"留待以后 |
| 0010 | Headless components | Built | 平台控件满足不了有自己设计语言的应用，也缺组合框、开关组这类控件。决策是 `std/base` 提供只有行为、没有外观的组件；为此核心与宿主补上任意视图可获焦、读屏角色与状态、`Overlay` 元素、组件可声明的变体 |
| 0010 附篇 | what each host implements | 索引未收录 | 上一篇的配套：逐项列出 RFC 0010 给线协议新增的属性、事件与命令，以及每个宿主要拿它做什么 |
| 0011 | The everyday language | Built | 语言的缺口出现在视图周围的模型与业务代码里。补上 `mut fn`、接口值的类型匹配、经 `?.` 写入、`extend`、接口默认方法、自定义迭代、带标签的循环、整数溢出报错、`std/decimal`、`worker`。不加类，不加共享可变引用，不加垃圾回收器 |
| 0012 | What the UI follows, said and checked | Built | 四处写法违背"组件体是声明"，却能编译并悄悄出错：state 的初始化式是快照，effect 跟随它碰到的一切，effect 可以写它跟随的状态，`for` 按位置保留行。决策是让 `state` 自动跟随、`peek` 显式只读一次、依赖按值比较，后两种错误改为编译错误 |
| 0013 | Per-path tracking | Built | 读 state 跟随整个 state，改一个字段会重跑所有读者。决策是读跟随它的路径、写通知它的路径；值仍然是值，不用代理。路径是编译器看得见的，所以能做出代理要到运行时才发现的事 |
| 0014 | Loads hold what they show | Built | `load` 每次重新请求都回到 `.pending`，把正在看的内容换成加载指示并丢掉它的状态。决策是 `.pending` 只在第一次答案前出现，之后保持原状，另给 `.loading` 表示请求进行中 |
| 0015 | Diagnostics with codes | Built | 编译错误只是句子，工具和智能体无法引用与查阅。决策是每个诊断一个稳定的错误码，出自一张同时生成文档的表；`asuka explain` 离线查阅；运行时也报告带码的诊断；`asuka new` 为每个项目写 `AGENTS.md` |
| 0016 | cleanup { } | Built | effect 注册的东西没有语句可以撤销，只能写一个永远挂起的 task 配合 `defer`。决策是增加 `cleanup { }` 语句。核心本来就有清理机制，缺的只是语法 |
| 0017 | Actions and grouped loads | Built | 乐观更新要手工维护副本并在失败时回滚；一个屏幕的保存不会让另一个屏幕的 load 重取；并行的 load 各自落地会错位。决策是 `optimistic(f)`、`reload f`、`load (a(), b())`。不引入转换与挂起，因为处理器的写入是普通代码 |

两篇 Accepted 的 RFC 各有一项里程碑未勾选：RFC 0007 的 N1（从 `native` 声明生成 native package，迁移 `sdk/`）与 RFC 0008 的 G2（宿主里的更新器、崩溃记录与状态文件，以及新宿主上的一致性与端到端测试）。从文档看，后者的多数内容已经落地，RFC 的清单落后于代码。

### 路线图与已知缺口

项目没有单独的路线图文件，缺口散落在几处：

- `docs/parity.md` 文末的 "Not yet"：带参数与实体的 App Intents、用应用自己布局的小组件、空中更新、在模拟器与仿真器上运行的应用级 GUI 测试；Windows 与 Linux 上的 Lottie；Linux 与 Web 上的语音转文字；桌面与 Web 上的 `zoomFrom`；用 `asuka publish` 上传 Mac App Store。
- `examples/STDLIB.md` 仍把桌面更新器和分享面板、推送改写列为"示例尚未用到"的事项，而 `docs/shipping.md` 已把桌面自动更新写成可用功能并配有端到端测试。两处文档之间存在时间差，我倾向于认为前者已过时。
- `DESIGN.md` 用一整节 "Desktop, later" 记录桌面端每个平台的后续事项，这一节有两千余行。

## 与相关框架的对比

### 它处在哪条路线上

做跨平台界面，第一个要问的问题是"谁来画"。同组调研的八个框架可以分成两派：一派是框架自己画——MyGo 的原生 UI、egui、GPUI、GPUUIKit、GPUI Kit；另一派是用平台原生控件——Asuka、NSH、NSGo，以及 React Native。Asuka 属于后者，并且在后者里走得更远：它连应用语言都自己造。egui、GPUI、GPUUIKit、GPUI Kit 的细节见同目录的 [03-egui.md](03-egui.md)、[04-gpui.md](04-gpui.md)、[05-gpuikit.md](05-gpuikit.md)、[06-gpui-kit.md](06-gpui-kit.md)，本文没有为它们取材。

```
            who draws the pixels?
                         |
        +----------------+------------------+
  framework draws                      platform widgets
        |                                   |
  MyGo native UI, egui,             +---------+----------+-----------+
  GPUI, GPUUIKit, GPUI Kit         |         |          |           |
                                   |         |          |           |
                              Asuka       NSH        NSGo    React Native
                            own lang + C  TSX/Rust   Go+TSX    JS/TS
```

### 对比表

Asuka 一列取自本文各章；MyGo、NSH、NSGo 三列取自各自仓库的 README 与 Asuka 的 `docs/mygo.md`；React Native / Expo 一列取自 `docs/parity.md`。

| 维度 | Asuka | MyGo | NSH | NSGo | React Native / Expo |
| --- | --- | --- | --- | --- | --- |
| 应用语言 | 自研的 Asuka；原生包用 Swift、Kotlin、JavaScript、C | Go；网页前端用任意 Web 技术 | TSX，或 TSX 加 Rust（nshm crate），或纯 Rust | Go，也可写 TSX | JavaScript / TypeScript |
| 谁来画 | 平台原生控件 | 系统 WebView 里的网页，或 MyGo 在 GPU 上自绘 | 平台原生视图；Web 上是 HTML；另有 GPUI 与终端后端 | 各平台原生 UI；Windows 上用 Direct2D 与 DirectWrite 绘制 | 宿主原生视图 |
| 默认外观 | 平台自己的样子 | MyGo 的主题，或网页 | 应用自有设计，`nsh/base` 提供无外观组件 | `base` 无外观，`ui` 提供一套外观 | 由组件库决定 |
| 平台 | iOS 16+、Android 13+、macOS 11+、Windows 10+、Linux（GTK 4.14+）、Web | macOS 12+、Windows 10/11、Linux；手机为 iOS 与 Android | iOS 15+、Android 8+、macOS 14+、Windows 10 1809+、GTK 4.14+，以及 GPUI、终端、Web | macOS、iOS、tvOS、watchOS、Android、Windows、Linux、Web；HarmonyOS 预览 | iOS、Android、Web；Windows 与 macOS 经微软的 RN |
| 运行时 | C 核心加 AOT 生成的 C，没有垃圾回收器 | 单个 Go 二进制 | Rust；TSX 模式下带 QuickJS | Go | JavaScript 引擎加 RN 运行时 |
| 更新模型 | 组件运行一次，绑定按路径推送单个属性 | 视图是状态的函数，每帧重建 | 信号 | 信号，组件运行一次 | 协调后提交给宿主视图 |
| 热更新与 OTA | 开发态毫秒级重载；没有 OTA | 桌面有签名自动更新 | TSX 热更新；运行时可加载签名的 TSX 包 | TSX 热更新 | EAS Update 提供 OTA |
| 许可证 | MIT | MIT | Apache-2.0 | Apache-2.0 | 本文未取材 |
| 成熟度 | Alpha，单人，仓库 27 天 | 同一作者的另一个项目，6,818 star | 见 [07-nsh.md](07-nsh.md) | 自述 "early"，API 不稳定 | 见 [08-nsgo.md](08-nsgo.md) 之外另行说明 |

表中最后一格需要说明：React Native 与 Expo 的成熟度评估不在本文取材范围内，`docs/parity.md` 里只有 Asuka 单方面的逐项对照。

### 与 MyGo：同一个作者的两条路

`docs/mygo.md` 是作者本人写的对比，要点如下，均属官方自述：

- **谁来画。** MyGo 的窗口显示两种东西之一。一是 MyGo 自己在 GPU 上画的界面（Mac 上用 Metal，Windows 上用 Direct3D 11，此外还有 OpenGL），外观由 MyGo 的主题决定，文字由系统的文本引擎渲染，并为它画的内容构建一棵无障碍树；二是系统 Web 视图里的网页，通过 MyGo 生成的 TypeScript 客户端调用 Go。Asuka 则显示平台原生控件。
- **由此带来的差别。** 外观上，不设样式的 Asuka 应用长得像各平台自己的应用，并且跟着系统更新而变；MyGo 的窗口在所有系统上长得一样。文本、输入与无障碍上，Asuka 的就是平台的，MyGo 的是自己建立在所绘内容之上的。没有控件可用的内容，MyGo 想画什么画什么；Asuka 用平台的绘图能力来画（`Canvas`、`Shape`、`std/chart`、`std/svg`、shader）。
- **离屏渲染。** MyGo 有软件渲染器，不需要窗口、显示器或 GPU 就能把视图渲染成图片，适合做比较像素的快照测试或在服务器上出图。Asuka 的控件由平台绘制，要得到它们的图像必须有平台在运行：桌面上的窗口（Linux 服务器上配合 Xvfb）、模拟器、仿真器或浏览器。
- **适用场景**（原文的清单）。应用现在就面向手机，或想用一套代码覆盖手机、桌面和 Web，并且希望外观和行为像各平台自己的应用，用 Asuka；应用用 Go 写，或面向桌面并带 Web 前端，想要统一的自有外观（编辑器、检查器、游戏），或需要把视图无头渲染成图片，用 MyGo。

**一处过时的说法。** `docs/mygo.md` 开头写 MyGo "makes desktop apps in Go, with phones coming soon"，对照表里手机一行也是 "coming soon"，`docs/README.md` 与中文版 `docs/zh/mygo.md` 同样如此。但 MyGo 自己的 README（2026-11-25 的克隆）已经写着 "Phones too: the same app on iOS and Android"，支持在模拟器、仿真器或设备上实时重载，并能构建 App Store 与 Google Play 的包；其文档目录下有完整的 "Phones and tablets" 章节。也就是说，Asuka 文档里"MyGo 的手机版即将推出"的说法已经落后于 MyGo 的现状。两者在手机上都有覆盖，真实的差别在于谁来画界面和用什么语言写。

### 与 NSH、NSGo：同样用原生控件

NSH（Rust）是理念上与 Asuka 最接近的一个：都用平台原生视图，都自带 flexbox 与 grid 布局，都建在细粒度信号之上，都提供一套无外观组件。差别有三处：

- **默认外观的取向相反。** NSH 的目标是"应用拥有自己的视觉设计"，无外观组件是主路；Asuka 以平台原生外观为默认，`std/base` 是可选的第二条路。RFC 0010 明确说，不设样式的应用必须保持原生。
- **语言。** NSH 用 TSX，需要时用 Rust 扩展，或整个用 Rust 写；Asuka 要求你学一门新语言。
- **覆盖面。** NSH 还有 GPUI 与终端两个后端，并支持在运行时加载签名、沙箱化的 TSX 模块；它在手机上的最低版本更低（iOS 15、Android 8），对 macOS 的要求却更高（14，Asuka 是 11）。

NSGo 是 NSH 设计的 Go 实现：应用逻辑、响应式图和布局跑在 Go 里，各平台用原生 UI 绘制。它的 README 同样写着组件只运行一次、信号只更新读到它们的地方。与 Asuka 相比，它多了 tvOS、watchOS、HarmonyOS（预览）和几个小程序平台；平台表里 Windows 一栏写的是 Direct2D 与 DirectWrite，即自己绘制而不是 Win32 控件。它给出了一个 Asuka 没有给出的数字：桌面上的计数器应用打包后约 8 MB（NSGo 作者自述）。

### 与 React Native / Expo

`docs/parity.md` 用 170 行把 Asuka 与 SwiftUI、Expo 逐项对照，结论是绝大多数行持平（见第九章）。这里补充三点表外的差别。其一是运行时：Asuka 的发布包里没有脚本引擎，React Native 的应用带着一个 JavaScript 引擎和 RN 运行时。其二是 OTA：Expo 有 EAS Update，Asuka 明确不做。其三是成熟度：Expo 背后有多年积累和庞大的第三方包生态，Asuka 的生态还无从谈起。王若风的文章从输入框与按钮出发对比了 Asuka 与 React Native 的渲染路径，结论是两者最终都落在宿主控件上，区别在于 Asuka 把布局留在自己的核心里。那篇文章写于 Go 版本，但这条结论在语言转向之后依然成立。

### 关于跨框架基准

没有。Asuka 的基准只与 SwiftUI、Jetpack Compose、Go、Zig、Bun 以及几个脚本解释器对比。NSGo 的 README 称其启动"在 NSGo 自己的基准里快过 NSH、MyGo 和 GPUI"，那是 NSGo 作者的自测，并且不包含 Asuka。任何关于 Asuka 与同组其它框架谁更快的说法，目前都没有数据支撑。

## 风险、局限与适用建议

### 风险

1. **单人项目。** 98.2% 的提交来自作者一人，没有组织，没有核心团队。项目的存续完全取决于个人的持续投入，而他同时维护着 MyGo、kero、waku 等多个项目。
2. **极高的变更频率。** 本地数据里最近 100 次提交不到两天；8 天里 10 个 release；7 篇 RFC 在同一天创建并全部标为 Built。仓库自己的基准记录里写着，测量时 "with other agents' builds and tests running"。据此我推测，大量代码是在编码智能体的并行参与下产出的。这对吞吐是好事，对一致性不是。
3. **没有兼容承诺，也没有迁移指南。** README 的 Alpha 警告不是客套：四个星期里应用语言整个换掉，之后又有两次关键字保留（共四个词）、一次系统服务的全局改名、多次不带弃用期的行为变更。
4. **文档体量大，但已出现漂移。** 三种语言各 172 页的文档在几天内写成，本文写作过程中就发现了若干处不一致：重载是否保留原生视图；`asuka.h` 的注释仍提到 Go 宿主；`examples/STDLIB.md` 与 `docs/shipping.md` 对桌面更新器的说法；`docs/mygo.md` 对 MyGo 手机版的描述；RFC 0004、0005 仍按 Go 运行时描述尚未实现的工具。读文档时需要带着这个意识。
5. **新语言的代价。** 招人和交接都更难；编辑器支持需要自己打包安装；调试器没有文档；编码智能体对这门语言没有先验知识。项目用 `AGENTS.md`、`asuka guide` 和带码的诊断来弥补，并在 `eval/` 里给出了一个 12 任务全过的初步结果，但那只是一个模型的一次运行。
6. **性能证据的局限。** 全部数字出自作者之手；界面基准跑在模拟器与仿真器上；同一基准两次运行能差一个量级；没有任何真机数据或第三方复测。
7. **平台能力不均。** Lottie 在 Windows 与 Linux 上是空盒子；语音转文字没有 Linux 与 Web 版；`opacity` 在 Windows 上不能动画，`background` 颜色只有三端能动画；`.fit` 的 sheet 目前只有 macOS 有；Windows 的颜色选择器不支持透明度；SVG 作为图片只在 Mac、Linux 与 Web 上可用。
8. **最低系统版本偏高。** Android 13、iOS 16、GTK 4.14 与 libadwaita 1.5。issue #37 就是在请求支持更老的 Android。
9. **工具链前置较重。** Xcode 26、NDK、Zig、clang、GTK 开发环境，缺一样就少一个平台。
10. **Windows 宿主的长期维护。** 在 Win32 上手工重做 Fluent 视觉层，Windows 每次调整外观都得跟。
11. **生态接近于零。** 没有可见的第三方包，没有展示区，v0.2.12 的安装次数在百量级。
12. **几个明确缺失的能力。** 没有 OTA；应用没有可在模拟器与仿真器上运行的 GUI 测试运行器；`asuka publish` 不能上传 Mac App Store。

### 适合

- 以 iOS 与 Android 为先、希望控件外观和行为完全跟平台走的跨端小应用，且团队愿意跟随快速变化的 API。
- 个人项目与技术验证：想亲眼看"原生控件 + 细粒度信号 + 自研语言 + 毫秒级重载"组合起来是什么手感。
- 对编码智能体友好的开发方式的实验：`AGENTS.md`、`asuka guide`、带错误码的诊断、无设备测试，这一整套是现成的。
- 需要同一份代码同时覆盖手机、桌面与 Web，又不想引入 Web 视图或自绘引擎的内部工具——前提是能接受 Alpha 的风险，并把它隔离在可替换的模块里。

### 不适合

- 有交付期、有 SLA、要维护数年的商业产品。
- 团队规模大到需要招聘和轮岗，而无法要求所有人学一门使用者极少的新语言。
- 需要跨平台像素一致的品牌外观——这是官方的非目标，`std/base` 也还在早期。
- 需要绕过商店审核做代码热更新的应用。
- 需要支持 Android 13 以下或 iOS 16 以下设备的应用。
- 高度依赖第三方界面组件库的项目，因为这里几乎没有生态。

### 如果要试，我的建议

这些是我的判断，不是项目文档的内容：

1. 固定 CLI 版本（`ASUKA_VERSION`），把 `asuka.lock` 提交进仓库，把升级当作一次有风险的依赖变更来对待。
2. 先在真机上验证三件事再决定是否继续：中文输入法的体验、长列表的滚动、深色模式与字号放大。框架自己的替代平台测试覆盖不了前两项。
3. 把平台相关的代码收进少数几个文件（按后缀命名的文件、native package），保留将来换掉底层的余地。
4. 尽量把业务逻辑写在不依赖界面构造的普通函数里，减少与这门语言特性绑定的代码量。
5. 关注 `docs/parity.md` 的 "Not yet" 与 `rfcs/README.md` 的状态表，它们是判断项目走向最可靠的两个信号。

## 参考资料与核实说明

### 数据采集时间

2026-11-25。GitHub 数据来自本地保存的 API 响应（采集于当日 11:21 前后）以及当日稍后的几次 `gh api` 查询。

### 使用的本地文件

仓库 `egoist/asuka`，路径相对仓库根目录：

- `README.md`、`LICENSE`、`go.mod`、`package.json`
- `DESIGN.md`（Decisions、Architecture、signal、Flush、layout、Repository layout、Testing、Milestones、Desktop later 各节）
- `AGENTS.md`
- `docs/README.md`、`docs/language-tour.md`、`docs/concepts.md`、`docs/c.md`
- `docs/layout.md`、`docs/components.md`、`docs/navigation.md`、`docs/motion.md`
- `docs/testing.md`、`docs/parity.md`、`docs/mygo.md`、`docs/getting-started.md`、`docs/development.md`
- `docs/native.md`、`docs/web.md`、`docs/desktop.md`、`docs/shipping.md`
- `docs/stdlib.md`、`docs/accessibility.md`、`docs/i18n.md`、`docs/data.md`
- `docs/device.md`（按小节扫描）、`docs/programs.md`、`docs/purchases.md`、`docs/nfc.md`、`docs/bluetooth.md`、`docs/icloud.md`、`docs/packages.md`
- `docs/language/` 下的 README、components、stores、control-flow、async、packages、tests、errors 各页
- `docs/zh/README.md`、`docs/zh/mygo.md`、`docs/zh/TRANSLATING.md`
- `rfcs/README.md` 与 `rfcs/` 目录下全部 18 篇 RFC 文件
- `core/include/asuka.h`
- `core/src/`、`core/third_party/`、`core/test/` 的目录清单；`core/src/vm/keep.c`、`core/src/vm/interp.c`、`core/src/abi/dev.c`、`core/src/ops/ops_gen.h` 的文件头
- `core/test/testdata/layout_fixtures.txt`、`core/test/testdata/css/known_failures.txt`
- `ops/schema.go`、`lang/prelude/elements.go`、`lang/bytecode/opcodes.go`
- `cmd/asuka/main.go`、`cmd/asuka/doc.go`
- `platform/` 下 ios、macos、android、windows、linux、web、desktop 各目录的文件清单；`platform/windows/src/` 下 controls、theme、winctl 三个文件的头部
- `std/base/` 下的 `.asuka` 文件（计数）；`examples/STDLIB.md`
- `bench/README.md`、`bench/results/ios.md`、`bench/results/android.md`、`bench/results/vm.md`
- `bench/compiled/README.md`、`bench/std/README.md`、`bench/ui/README.md`
- `eval/README.md`
- `.github/workflows/ci.yml`、`.github/workflows/release.yml`
- `website/llms.ts`、`artwork/README.md`

API 数据（目录 `gui-research-data/asuka/`）：`meta.json`、`languages.json`、`releases.json`、`tags.json`、`commits.json`、`contributors.json`、`tree.json`。

对照材料：`clone-mygo/README.md`、`clone-mygo/docs/README.md`、`clone-nsh/README.md`、`clone-nsgo/README.md`。

同组其它调研：[01-mygo.md](01-mygo.md)、[03-egui.md](03-egui.md)、[04-gpui.md](04-gpui.md)、[05-gpuikit.md](05-gpuikit.md)、[06-gpui-kit.md](06-gpui-kit.md)、[07-nsh.md](07-nsh.md)、[08-nsgo.md](08-nsgo.md)。

### 联网检索

- `gh api users/egoist`、`gh api users/egoist/repos`（9 页，共 844 个仓库）、`gh api repos/egoist/asuka/issues` 以及 issue #16、#37、#48 的正文与评论，均为 2026-11-25 的 GET 请求。
- 王若风：《同一行代码，百种渲染：Asuka、React Native 与 Flutter 跨平台渲染机制深度拆解从输入框和按钮出发》，掘金，2026-11-14，https://juejin.cn/post/7707823574878453796 。经 WebFetch 读取，内容针对 Go 版。
- 两次 WebSearch，用于了解第三方讨论的情况，结果见第十四章。

### 未能核实 / 存疑事项

1. **官网。** https://asuka.egoist.dev 在撰写时 WebFetch 连接超时，官网内容与仓库文档是否一致未核实。
2. **真机性能。** 所有界面基准都在模拟器或仿真器上，没有任何真机数据。
3. **重载是否保留原生视图。** 各文档说法不一，见第十章。
4. **中日韩输入法在真机上的组合输入体验。** 文档没有专门章节。
5. **带界面的桌面应用包与 iOS `.ipa` 的体积。** 仓库里只有命令行 hello world 与 Web 计数器的数字。
6. **npm 上的第三方 Asuka 包**，以及 CLI 的 npm 包 `@egoist/asuka` 是否已发布。未检索。
7. **是否有用 Asuka 构建的对外产品**，以及项目的赞助渠道。
8. **实际的安装基数。** 只有 release 资产的下载计数可作粗略参照。
9. **`bench/README.md` 的 Android 表与 `bench/results/android.md` 相差一个量级的原因。** 文档没有解释。
10. **桌面更新器的当前状态。** `examples/STDLIB.md` 与 `docs/shipping.md` 的说法有时间差。
11. **X 上关于 Asuka 的帖子。** 只见于搜索摘要，未读到原文。
12. **王若风个人博客上的另一篇 Asuka 文章。** 搜索摘要提到，但未取到具体网址。
13. **名称的来源。** 仓库没有说明项目为什么叫 Asuka。唯一相关的事实是 `artwork/README.md` 写道，部分图标建立在 ΛSUKΛ 字标的 Λ 和"明日香"的首字"明"之上，README 引用的图标文件是 `artwork/icons/atfield.svg`。除此之外我不做解读。
14. **"每帧一批"的准确含义。** README 的说法与 `DESIGN.md` 对刷新时机的描述不完全对应，见第六章。

