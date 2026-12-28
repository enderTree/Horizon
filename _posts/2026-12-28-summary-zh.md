---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 30 条内容中筛选出 5 条重要资讯。

---

1. [报告称 M4 Max MacBook 上 Linux 续航可达 macOS 的 2.8 倍](#item-1) ⭐️ 8.0/10
2. [文章称先进 AI 访问权正被既得利益者刻意收紧](#item-2) ⭐️ 8.0/10
3. [Anthropic 工程师据称确认 Claude Desktop 内含加密并受服务端控制的二进制模块](#item-3) ⭐️ 8.0/10
4. [JSON Huang：一种在 GPU 上解析 JSON 的前缀和算法](#item-4) ⭐️ 8.0/10
5. [Asahi Linux 7.4 进度报告详解 Taptic Engine 与触控板逆向工程](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [报告称 M4 Max MacBook 上 Linux 续航可达 macOS 的 2.8 倍](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 8.0/10

一份发布在 Aurora feed 页面上的报告称，在 M4 Max 版 MacBook Pro 上运行 Linux 可获得最高达 macOS 2.8 倍的续航，其测量数据显示 Linux 空闲功耗为 2.56 W，而 macOS 为 4.78 W，对应约 39 小时对 21 小时的空闲时长。作者将这一差距归因于静态桌面下 GPU 零唤醒，以及后台任务被调度到能效核心上运行。 这一发现颠覆了“在 Apple Silicon 上运行 Linux 必然牺牲续航”的长期认知，也让“苹果硬件 + Linux”作为开发者笔记本组合的主张更有说服力。同时，由于苹果宣称 M4 系列 MacBook Pro 续航最高可达 24 小时，这一结果也令外界重新审视 macOS 的电源管理策略。 这些测量存在若干保留条件：测试在低屏幕亮度下进行，采样窗口仅 12 秒；有评论者指出，2.8 倍这一标题数字因背光很暗而被放大，因为在总功耗较低时，固定的瓦数节省会换算成更大的倍数。不过绝对节省仍相当可观——在窗口化视频播放场景下，功耗据称从 8.83 W 降至 3.16 W，节省约 5.67 W，这部分节省在更亮的屏幕设置下大体仍会保留。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**背景**: Asahi Linux 是一个社区项目，通过对缺乏苹果官方公开文档的 SoC 进行逆向工程，将 Linux 内核及相关软件移植到 Apple Silicon Mac 上，其旗舰发行版为 Fedora Asahi Remix。Apple Silicon 芯片在统一内存架构下集成性能核心、能效核心与 GPU，这类机器的空闲功耗在很大程度上取决于操作系统能否让 GPU 等模块积极进入休眠状态。Asahi 的硬件支持此前主要集中于 M1 和 M2 世代，M3、M4 等较新芯片仍在适配中，因此在 M4 Max 上得到的成绩反映的是处于前沿而非完全成熟的软硬件支持状态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/about/">About - Asahi Linux Asahi Linux - GitHub These Linux Distros Can Run on Apple Silicon Mac - It's FOSS Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM ... Frequently Asked Questions (FAQ) - Fedora Docs</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.apple.com/newsroom/2024/10/apple-introduces-m4-pro-and-m4-max/">Apple introduces M4 Pro and M4 Max - Apple</a></li>

</ul>
</details>

**社区讨论**: 这个获得 312 分的 Hacker News 讨论整体氛围热烈，许多评论者认为若数据站得住脚，运行 Linux 的 MacBook 就是当下最好的开发者笔记本，并称这对苹果自己的电源管理工程师而言相当难堪。持怀疑态度的分析则聚焦测试方法，指出标题中的 2.8 倍源于人为调暗的屏幕，真正可迁移的是节省的绝对瓦数；也有人分享亲身经历——例如某笔记本厂商的 Windows 机器热到会在家具上留下焦痕，而换成 Linux 后却很凉——以此说明操作系统的功耗行为有时比硬件设计影响更大。

**标签**: `#linux`, `#apple-silicon`, `#battery-life`, `#power-management`, `#asahi-linux`

---

<a id="item-2"></a>
## [文章称先进 AI 访问权正被既得利益者刻意收紧](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 8.0/10

Josh Strange 发表了一篇题为《Pulling up the ladder, locking down the future》的文章，认为先进 AI 的访问权正被老牌机构和大型企业刻意收紧，实际上是在对普通公众“抽走梯子”。该文在 Hacker News 上获得 1280 分和 571 条评论，成为近期关于 AI 中心化议题讨论最热烈的观点文章之一。 这篇文章集中表达了一种日益增长的担忧：前沿 AI 能力正在向少数几家企业与监管机构集中，而这可能决定谁能做研究、谁能开发产品、以及谁能使用最强模型。它把讨论从技术基准测试转向治理层面的问题——即守门机制、许可制度，以及强大模型是否最终应归入公共领域。 作者在评论区说明，他在最终稿件中删掉了若干细致的论述，其中包括“前沿模型理应属于公共领域”这一论点，并暗示会另写一篇文章展开。该文明确属于社会与政策评论而非技术贡献，其论证核心在于：历史上道德进步往往需要突破当时的法律。

hackernews · joshstrange · 12月27日 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**背景**: 前沿 AI 模型需要在大型 GPU 集群上训练，算力治理方向的研究指出，训练算力的指数级增长使其成为政策制定者眼中易于追踪和控制的独特抓手——芯片出口、数据中心电力供应以及服务商的用户条款都可能成为卡点。Qwen、Gemma、Llama、GLM 等开放权重模型会公开发布训练好的参数，任何人都能下载运行；它们在许多日常任务上已能对标闭源 API，但在长篇幅多文件编程等难题上，前沿闭源模型仍保持领先。与此同时，部分服务商开始“以设计代替禁令”，通过身份验证和许可条款来塑造谁能使用其系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alphaxiv.org/abs/2402.08797">Computing Power and the Governance of Artificial... | alphaXiv</a></li>
<li><a href="https://thelongview.news/posts/8dfedc1b-521e-4003-adc8-5c2d2274b2c3">THREAT ASSESSMENT: AI Access Restrictions ... | THE LONG VIEW</a></li>
<li><a href="https://flaviocopes.com/open-weight-vs-proprietary-models/">Open - weight vs proprietary models : architecture, benchmarks, and...</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上认同文章前提：有人表示，看到 Terence Tao 向开放模型提问数学问题的截图令人沮丧，并警告未来可能只有在少数美国公司的特定部门任职者才能开展研究。多位评论者强烈认同“法律不等于正义”这一说法，并举出奴隶制、种族隔离、女性投票权和同性婚姻等例子，说明进步往往需要打破当时的法律。也有评论者提出值得注意的反驳：认为追求平等并不现实也无必要，更应追求“独立性”——减少对任何一家实验室的依赖、随时准备切换服务商；作者本人也在讨论串中现身，欢迎大家继续探讨。

**标签**: `#AI policy`, `#open models`, `#AI centralization`, `#tech industry criticism`, `#society`

---

<a id="item-3"></a>
## [Anthropic 工程师据称确认 Claude Desktop 内含加密并受服务端控制的二进制模块](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

据称一名 Anthropic 工程师确认，Claude Desktop 内置了一个约 255 KB 的加密二进制文件 resources/umber-finch.bin，其中只有密文而没有本地保存的解密密钥。根据讨论中的描述，一旦 Anthropic 在服务端开启开关，该应用会通过 /device_check_token 获取解密密钥，随后再向 Anthropic 回传一份加密报告，因此即使抓包查看网络流量也无法得知其内容。 Claude Desktop 是装机量很大的 AI 客户端，其中存在一个无法审计、由服务端激活的模块，这加剧了外界对 AI 工具链透明度与供应链风险的担忧。由于同一生态中还包含拥有用户机器 shell 级权限的 Claude Code 等智能体，无论回传的数据是否真有危害，这种隐蔽的上报通道都会削弱人们对推理服务提供商的信任。 另一篇分析文章称，Windows 版中的“Umber Finch”设备检查模块会执行 153 项系统查询并生成一份包含 136 个字段的报告，而 Anthropic 尚未公开回应这些具体细节。Anthropic 官方文档则说明，Claude Desktop 默认发送崩溃报告和产品分析等运营类遥测数据，不包含提示词或回复内容，并且可通过托管配置或企业管理员控制台完全关闭。

hackernews · stefan_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**背景**: Claude Desktop 是 Anthropic 的桌面客户端，用于与 Claude 对话并通过 Model Context Protocol 运行本地连接器，同时还承载了可在用户机器上执行命令、编辑文件的 Claude Code 智能体。与大多数现代桌面软件一样，它默认收集遥测数据。此次涉及的“服务端控制”设计意味着应用本身只保存密文，必须由服务端下发密钥后才能解密，这使得用户和研究者审计代码的难度大幅上升。需要注意的是，“服务端门控加密（server-gated cryptography）”一词在历史上还有一个不相关的含义：上世纪 90 年代已废弃的 SSL 机制 SGC，用于把加密套件升级到更强等级。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude.ai Documentation</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/legal">Legal and compliance - Claude.ai Documentation</a></li>
<li><a href="https://explainx.ai/blog/claude-desktop-umber-finch-device-check-136-fields-claimed-vs-verified-december-2026">Claude Desktop Umber Finch: 136 Fields, Verified? | explainx ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论既包含技术剖析，也夹杂着更广泛的信任担忧：一位评论者详细说明了 umber-finch.bin 的密文以及 /device_check_token 的密钥交换机制，另一位则认为 Claude Code 以及任何接入第三方推理服务提供商的框架实际上都等同于一个 RAT，因为它暴露了完整的 shell 并能接收任意的工具调用。多位用户批评 Anthropic 那种“我们是好人”的自我辩护式安全姿态，还有人指出，借助收购 Bun 把 JavaScript 编译成预编译二进制，会让智能体更难审查 Claude Code 自身的行为。

**标签**: `#security`, `#privacy`, `#Anthropic`, `#Claude`, `#AI-tooling`, `#supply-chain`

---

<a id="item-4"></a>
## [JSON Huang：一种在 GPU 上解析 JSON 的前缀和算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

一位网名为 friendlymatthew 的开发者发布了题为《JSON Huang》的深度技术文章，讲解了一种完全在 GPU 上解析 JSON 的算法：它把解析任务拆解为一连串并行的前缀和（prefix-sum / scan）运算，最终输出一条由结构字符组成的扁平“磁带”（tape）。该技术实现在其开源项目 gpgpujson 中，通过 wgpu 计算着色器运行解析器；作者同时也在用 `pleasant` 库推进优化，目标是让该解析器在原始吞吐量和能效两方面都超过 simdjson。 JSON 解析是数据管道中无处不在的性能瓶颈，尽管像 simdjson 这样的 CPU 端 SIMD 解析器已经能达到每秒数 GB 的速度，但把解析过程以并行扫描的方式优雅地表达出来，为大规模文档批次的 GPU 加速摄入开辟了新思路。讨论中也提出了务实的提醒：只有当数据量超过数据传输开销的临界点时，GPU 卸载才划算，因此这项工作主要对高吞吐、批处理型负载有意义，而非小体量数据。 该方法把本质上串行的 JSON 状态机转化为对输入的并行扫描；社区评论者指出，由于存在数据传输开销，小体量文档基本无法从中获益，因此大文件与大批量场景（尤其是解析结果能一直驻留在 GPU 上时）的收益临界点才是最关键的待测指标。作者也承认，与 simdjson 的基准对比是被频繁提出的需求，他正借助性能分析工具来指导 GPU 时间侧的优化；此外，学术界的 cuJSON（ASPLOS 2025）同样瞄准高度并行的 GPU JSON 解析。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**背景**: JSON 是一种文本格式，其语法通常由逐字节扫描的状态机来解析，这使其很难被直接并行化。前缀和（又称扫描，scan）是一种经典的并行原语，可以计算数组上的累积结果，因而能够在分词等任务中替代串行的状态传递。在 CPU 端，simdjson 率先利用 SIMD 指令把 JSON 解析速度提升到每秒数 GB，因此任何 GPU 方案都必须证明自己能越过这条极高的门槛；wgpu 则是 WebGPU 标准的 Rust 实现，本文用它来以可移植的方式编写计算着色器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51075712">JSON Huang : an algorithm for parsing JSON on GPUs | Hacker News</a></li>
<li><a href="https://github.com/friendlymatthew/gpgpujson">friendlymatthew/gpgpujson: general purpose GPU JSON parsing ...</a></li>
<li><a href="https://github.com/simdjson/simdjson">GitHub - simdjson / simdjson : Parsing gigabytes of JSON per second...</a></li>

</ul>
</details>

**社区讨论**: 评论者对前缀和的讲解以及把前缀和用于状态机单向子（monad）的做法表示赞赏，称名字也起得很妙，但对实用价值提出质疑：有人认为开销会让小文档的收益被完全抵消，并呼吁给出包含数据传输成本在内的测量数据。也有人从实践角度给出反例——StringZilla v6 候选版本已具备 SIMD CPU 与 GPU（NVIDIA、AMD、Apple）后端，被用在数据库引擎中衔接 OLTP 与 OLAP；还有一项 Apple Metal 实验报告称，在 256 MiB 合成访问日志上，GPU 版 ripgrep 比原版 rg 快 3.4–3.8 倍。作者本人也直接回应，提到不断有人要求与 simdjson 做基准对比，并分享了他的 `pleasant` 项目。

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#SIMD`, `#performance engineering`

---

<a id="item-5"></a>
## [Asahi Linux 7.4 进度报告详解 Taptic Engine 与触控板逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 7.4 进度报告，详细介绍了针对 Apple Silicon 触觉反馈与输入处理的逆向工程工作，其中最引人注目的是对 Taptic Engine 的精确控制——通过精心安排振动时序，使振动波前在触控板表面的任意指定位置发生相长干涉。报告还涉及触控板防误触（掌托排除）与悬停过滤等行为改进，以及 Apple M3 芯片上的 KVM 虚拟化支持。 这类进度报告已成为开源硬件逆向工程的标杆，展示了一个志愿者社区如何重建苹果未公开的硬件行为，并交付过去 Linux 用户在 Mac 上无法获得的完善输入与虚拟化功能。此类改进提升了在 Apple Silicon 笔记本上把 Linux 当作日常主力系统的可行性。 报告中把 Taptic Engine 描述为一个由电磁感应驱动的小型弹簧配重，其速度快、精度高，因此只要精确控制振动时序，就能让波前在选定的表面位置发生相长干涉——这一思路远超传统触觉马达的控制方式。项目指出这些行为完全缺乏文档，因此 2026 年主要用于逆向分析苹果默认实现的行为，而 Touch ID 支持等部分功能仍然缺失。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**背景**: Asahi Linux 是由 Hector Martin 发起的社区项目，通过逆向工程 Apple Silicon 芯片（苹果并未公开相关文档）来将 Linux 内核及相关软件移植到搭载 Apple Silicon 的 Mac 上。苹果的 Taptic Engine 是 MacBook 和 iPhone 中经过精密工程设计的触觉马达，用于模拟点击等触觉反馈；由于苹果不公开其规格，驱动必须从零编写。触控板同样缺乏文档，因此 macOS 用户习以为常的功能（如防误触）都必须重新实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.ifixit.com/News/16768/apple-taptic-engine-haptic-feedback">Good Vibrations: How Apple Dominates the Touch Feedback ... - iFixit</a></li>
<li><a href="https://asahilinux.org/">Asahi Linux - Linux on Apple Silicon</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者普遍称赞报告的技术深度，认为其对触控板的剖析比他们见过的任何资料都更详尽，一位在 M1 Pro 上使用 NixOS 的用户还表示相比 Aurora Silicon 等替代项目更青睐 Asahi。也有人提出疑虑：一位用户称要等到 Touch ID 支持后才安装，另一位表示项目此前封禁其访问网站内容的事件留下了负面印象，还有用户请求对比各个“在 ARM Mac 上运行 Linux”的项目，认为 Asahi 主要由人工编写，但在较新硬件上的表现有限。

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux`, `#reverse engineering`, `#haptics`

---