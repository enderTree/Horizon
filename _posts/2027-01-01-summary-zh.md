---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 25 条内容中筛选出 4 条重要资讯。

---

1. [River AI 发布 2.66 万亿参数开放权重基础模型 River-1-Base](#item-1) ⭐️ 9.0/10
2. [Claude Desktop 通过隐蔽子域名将明文聊天标题发送给第三方欺诈追踪商 Sift](#item-2) ⭐️ 9.0/10
3. [xAI 发布 Grok 5：1.8 万亿参数循环 Transformer，训练速度提升约 20 倍](#item-3) ⭐️ 9.0/10
4. [unkernel 将真实 Linux 内核编译为 WebAssembly](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [River AI 发布 2.66 万亿参数开放权重基础模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI 发布了 River-1-Base——一个 2.66 万亿参数的开放权重基础模型，任何人都可以下载；消息通过公司 X 账号公布，CEO 也在 Hacker News 上进行了公开问答（获 742 分、180 条评论）。除权重外，公司还推出了以共享模型调用轨迹（model traces）为代价免费使用 Kimi 3.1 Pro 与 DeepSeek V4.1 Flash 的计划，并提供针对特定推理引擎的微调支持。 前沿规模的基础模型检查点（即经过指令微调和 RLHF 之前的原始预训练模型）极少对外开放，因此 2.66 万亿参数的开放权重基础模型为科研人员和计算生物学研究者提供了一个可按 SHA 哈希固定、可检查内部激活的产物，用以保障可复现性——而托管 API 的静默快照更新可能在数月后改变下游结果。它也检验了在这一规模上开放权重对商业实验室是否是一条可行路径。 由于 River-1-Base 是基础模型而非指令微调或对话模型，它开箱即用时不能稳定遵循指令，其定位是供微调与模型探测研究使用。在 2.66 万亿参数规模下，仅权重本身就对内存提出严苛要求，因此实际自托管通常需要多节点集群，或采用大幅量化与卸载方案，而非普通笔记本。轨迹共享计划是自愿加入的，用户可自行决定交出哪些对话以换取免费 API 使用额度。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**背景**: 开放权重（open weight）指最终模型参数可以下载并在本地运行，这与 AI 语境下的“开源”不同——训练数据和训练代码通常并不公开，因此你能检查模型本身，却看不到它是如何构建的。基础模型（base model）是在原始文本上预训练得到的模型，指令微调模型和对话模型则是在其基础上用任务与对话数据继续训练而来，这使基础模型在领域微调上更灵活，但不微调就难以直接使用。万亿参数级别之所以值得关注，是因为规模可比的前沿基础模型检查点大多封闭在 API 之后，研究社区能够直接固定并研究的大型基础模型屈指可数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://syntaxradar.com/radar/open-weight-models-explained-ibm">Open Weight Models : IBM Says 90% as Good | Syntaxradar</a></li>
<li><a href="https://www.linkedin.com/pulse/base-vs-instruct-models-alessandro-perta-tvdpe">Base vs Instruct Models : What's the difference? Which one to choose...</a></li>
<li><a href="https://intl.cloud.baidu.com/en/article/10032061">Running a Trillion - Parameter LLM on CPU-Only with Persistent...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论总体热情：CEO 亲自参与问答，一位研究者指出开放权重在科学计算与计算生物学中是可复现性的必要条件，因为托管 API 存在静默快照变更、模型弃用和未公开的后训练调整等问题。也有人提出务实的质疑，特别是企业究竟何时应当训练或微调超大模型而非小模型；另有若干评论者表示会立刻下载权重，或在权衡隐私代价后接受轨迹共享方案。

**标签**: `#open-weights`, `#large-language-models`, `#model-release`, `#AI-research`, `#reproducibility`

---

<a id="item-2"></a>
## [Claude Desktop 通过隐蔽子域名将明文聊天标题发送给第三方欺诈追踪商 Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 9.0/10

David Bellamy 的一份取证分析（并由 Tom's Hardware 报道放大）显示，Claude Desktop 将私人对话的明文标题（其中包含个人健康类提问）、详细的硬件指纹、账户 ID、时间戳以及具体聊天 URL 一并发送给了反欺诈服务商 Sift。这些流量通过一个伪装成 Anthropic 自有域名的子域名（s-cdn.anthropic.com）转发，而 Anthropic 官方支持文档如今也承认聊天标题和位置数据被“错误地共享”给了其反欺诈服务商，且似乎对企业客户也没有设置任何豁免。 这一披露对一款被用户视为私人工作空间的桌面 AI 助手提出了关于知情同意与透明度的严肃质疑，而它恰好出现在外界对 AI 厂商后台遥测行为的审视日益加剧的背景下。由于企业客户似乎也没有获得豁免，这种做法可能给受医疗、法律或数据驻留义务约束的组织带来合规风险。 调查者检查了 macOS 本地缓存，发现数百次后台请求以可读的明文形式携带了 Claude 账户 ID、设备硬件指纹、聊天 URL 和对话标题。评论者还报告称，Claude 应用内捆绑的欺诈检测模块（被戏称为“Glistening Summit”和“Umber Finch”）中嵌入了提示注入文本，意图阻止 AI 智能体去撰写这些检查机制如何运作的分析。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**背景**: Sift 是一个商业反欺诈平台，被数百家公司用于实时检测账户接管、虚假账户和支付欺诈；客户通常会收到风险评分，并在用户触发多项风险标记时要求额外的身份验证。为了隐藏这类第三方流量，厂商常使用 CNAME 隐匿（CNAME cloaking）技术，通过 DNS 技巧让追踪方的域名解析为第一方网站的子域名——这能绕过 Cookie 限制以及按追踪域名匹配的广告拦截黑名单，因为追踪方的名字根本不会出现在地址里。提示注入（prompt injection）则是另一类攻击手法，即隐藏在输入中的文本被语言模型当作指令执行；而在本例中，它似乎被防御性地用来引导 AI 智能体不去记录这些检测代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://panopticlick.org/simulation/cname/">CNAME Cloaking Detection - Third - Party Tracker Disguise</a></li>
<li><a href="https://bushe.co/blog/what-is-cname-cloaking-and-how-it-bypasses-ad-blockers/">What Is CNAME Cloaking and How It Bypasses Ad Blockers</a></li>
<li><a href="https://www.ibm.com/think/topics/prompt-injection">What Is a Prompt Injection Attack? | IBM</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的整体情绪压倒性地偏向批判（792 分、599 条评论）：一条高赞评论质问怎么会有人能为泄露明文私人健康提问辩护，其他人则好奇 Claude Code 的二进制文件里究竟藏着什么。一位前 Sift 员工提供了中立背景，解释 Sift 对其客户如何评分和设定阈值；另一些评论者则指出了应用中欺诈检测模块里的提示注入字符串，并转述了研究者本人发现该追踪器的经过。

**标签**: `#privacy`, `#security`, `#telemetry`, `#Anthropic/Claude`, `#AI ethics`, `#data leaks`

---

<a id="item-3"></a>
## [xAI 发布 Grok 5：1.8 万亿参数循环 Transformer，训练速度提升约 20 倍](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

xAI 公布了 Grok 5，这是一款 1.8 万亿参数的循环 Transformer 模型，在 100 万亿 token 上完成训练，并采用了大幅重构的强化学习技术栈。公告还称其训练速度比仅 8 个月前的 Grok 4.5（1.5 万亿参数）快了约 20 倍。 这篇公告罕见地披露了前沿实验室通常不公开的训练效率数据，让外界得以窥见预训练吞吐量提升的速度。如果这约 20 倍的加速并非来自某种独门技巧，就意味着其他资源雄厚的实验室同样可以更快地启动前沿规模的训练，从而缩小基础设施层面的护城河。 对比基线是 1.5 万亿参数的 Grok 4.5，其加速被归功于为最大化实验吞吐量而重写的强化学习技术栈，而非某一项单一算法。需要注意的是：100 万亿 token 与加速倍数均为自报数据，且有评论者认为所链接的“曼哈顿计划”演示部分内容疑似虚构。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**背景**: 循环 Transformer（looped transformer）并不堆叠大量独立层，而是让同一组共享模块被多次重复调用，从而在不增加参数量的前提下提升有效计算深度，使模型在固定参数预算下能对问题进行更长时间的“思考”。强化学习后训练是预训练之后的阶段，模型输出会依据奖励信号进行优化，而围绕它的工具链决定了实验室每天能跑多少轮训练实验。训练数据规模通常与参数量一起公布，因为 token 与参数的比例会显著影响算力成本和模型的最终质量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.datacamp.com/tutorial/looped-transformer">What Is a Looped Transformer ? Architecture , Training... | DataCamp</a></li>
<li><a href="https://www.mindstudio.ai/blog/what-is-looped-transformer-architecture">What Is a Looped Transformer Architecture ? | MindStudio</a></li>
<li><a href="https://cs224r.stanford.edu/material/CS224R_Default_Project_Guidelines.pdf">RL Fine-Tuning of Language Models</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（868 分、616 条评论）整体偏赞赏：不少人称赞工程师优先攻克了最显而易见的瓶颈，尤其是灵活的强化学习技术栈，以及展示约 20 倍提升的“训练速度随时间变化”图表。质疑者则认为所链接的曼哈顿计划演示基本是凭空编造、与真实地点无关；也有人讨论各家前沿实验室究竟是在收敛到同一批优化方法，还是各自找到了不同但结果相近的优化。

**标签**: `#LLM`, `#AI`, `#model release`, `#training infrastructure`, `#xAI`, `#Hacker News`

---

<a id="item-4"></a>
## [unkernel 将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

由 Nitro、H3 和 UnJS 的作者 Pooya Parsa（pi0）推出的新项目 unkernel，将真实的 Linux 内核直接编译为 WebAssembly，并由内核本身以原生 WASM 方式处理系统调用，而非模拟整台 PC。该项目于 11 月发布，目前已催生生态周边，例如基于 Wasmtime 引擎运行 Linux 7.x 微型虚拟机的 Rust 与 Python 包 unkernel-rs。 与 v86 等全系统模拟器相比，unkernel 提供了更小、更快的在浏览器中运行 Linux 的途径，更重要的是它有望成为运行不受信任的服务端代码的健壮沙箱。已有真实项目在其上构建：Steve Faulkner 的 computerplease 利用 unkernel 在 Cloudflare Durable Objects 中极低成本地启动完整 Linux 机器，表明其在边缘沙箱场景中短期内就会被采用。 在架构上，用户程序运行于 kwemu 之上——这是一个用 Zig 编写并链接进内核的 aarch64 CPU 模拟层，它会遍历内核自身的页表，因此内存管理由真实的 Linux 代码完成；当程序发起系统调用时，kwemu 将其交给内核并以原生 wasm 处理。Simon Willison 用 uv 一行命令进行了验证，得到 Linux 7.3.4+ aarch64 的输出，不过该项目仍处于早期阶段，社区讨论尚不充分。

rss · Simon Willison · 12月31日 23:47

**背景**: WebAssembly 是一种可移植的二进制指令格式，最初为浏览器设计，如今因 WASM 模块默认与宿主隔离而被广泛用作在服务端安全运行代码的沙箱。在 WASM 中运行 Linux 的传统方式是全系统模拟，例如 v86，它会模拟整台 x86 PC（CPU、芯片组、BIOS、显卡），功能强大但相对笨重且缓慢。unkernel 走了另一条路：它把 Linux 内核本身重新编译成 WASM 使内核原生运行，只需模拟用户态的 CPU 模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.unkernel.dev/">A real Linux kernel , compiled to WebAssembly . It boots to a shell in...</a></li>
<li><a href="https://repowise.dev/repo/pithings/unkernel">pithings/unkernel: GitHub repo explained & code quality</a></li>
<li><a href="https://deepwiki.com/joelseverin/linux-wasm">joelseverin/ linux -wasm | DeepWiki</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux Kernel`, `#Sandboxing`, `#Virtualization`, `#Systems`

---