---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 41 条内容中筛选出 8 条重要资讯。

---

1. [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6 及系统卡](#item-1) ⭐️ 9.0/10
2. [SGLang v1.0.1 发布：2256 个 PR 与大量新模型支持](#item-2) ⭐️ 8.0/10
3. [Anthropic 禁止分词器研究，引发 Hacker News 热议](#item-3) ⭐️ 8.0/10
4. [OpenAI 推出 Voyager：面向精选合作伙伴的受限前沿模型访问](#item-4) ⭐️ 8.0/10
5. [JFrog 发现 skills.sh 上约 4000 个恶意 Agent 技能传播 Windows 信息窃取程序](#item-5) ⭐️ 8.0/10
6. [OpenAI 称 GPT-Ada 帮助物理学家在数十年难题上取得进展](#item-6) ⭐️ 8.0/10
7. [诉讼称 Meta 用约 2000 台 AWS 服务器为盗版书籍做种，上传约 82TiB](#item-7) ⭐️ 8.0/10
8. [Anthropic 在达沃斯发布 80 页修订版《Claude 宪法》](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6 及系统卡](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 9.0/10

Anthropic 发布了 Claude Opus 5.6 和 Claude Sonnet 5.6 两款新旗舰模型，并同时公开了记录其能力、安全评估与部署决策的系统卡。据 Anthropic 介绍，Sonnet 5.6 实现了“Opus 级研究能力、Sonnet 级速度”，在基于真实投资者问题的 FrontierFinance 基准上与 Opus 5.5 持平甚至在跨公司比较和多期财务数据上略胜，而耗时约为一半；Opus 5.6 则以不到 Fable 5.2 一半的单任务成本登上 Artificial Analysis 智能指数榜首。 这是 Anthropic 两款最广泛使用模型的完整代际更新，其基准表现使 Opus 5.6 登上独立智能指数榜首，同时单任务成本低于竞争对手——这一组合会直接影响整个行业的模型选型决策。同样重要的是，随附的系统卡及其描述的护栏行为，正在影响开发者和研究者判断前沿能力提升在实际使用中是否可用。 此次发布附带了托管在 Anthropic 资产域名上的系统卡 PDF，Artificial Analysis 指出 Opus 5.6 以不到 Fable 5.2 一半的单任务成本登顶其智能指数。有评论者反映安全过滤被收紧了——数学问题被以 `[cryptanalysis]` 标签直接拒绝，此前可正常处理的生物相关提问如今被拒答；Anthropic 将这一做法解释为有意为之：先从严，再随着误报减少逐步收窄防护范围。

hackernews · _hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**背景**: Anthropic 会为每次 Claude 发布推出“系统卡”，记录模型的能力、安全评估与负责任部署决策，以便用户和监管者了解风险评估过程。Opus 与 Sonnet 均属于 Claude 家族，其中 Opus 历来定位为能力最强，Sonnet 则是速度更快、成本更低的日常与智能体工作负载主力。对 LLM 提供商而言，一个长期存在的矛盾是误报（合法请求被错误拒绝）与滥用风险之间的权衡：足以拦住有害提示的护栏，在生物学、网络安全等敏感领域不可避免地也会误伤正常需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">Introducing Claude Opus 5 . 6 and Claude Sonnet 5 . 6 \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/system-cards">Model system cards \ Anthropic</a></li>
<li><a href="https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6">Claude Opus 5 . 6 takes the #1 spot on the Artificial... | Artificial Analysis</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的情绪明显分裂：多位用户给出了具体的误报案例——关于忙碌海狸停机行为以及香农熵与柯尔莫哥洛夫复杂度关系的数学问题被直接以 `[cryptanalysis]` 拒绝，蛋白质折叠研究工作流也受到干扰；有人直言 Opus 5.6“对数学完全无用”，也有人表示已转投 Astra 6。支持者认为 Anthropic 是公开透明地选择先从严、之后再收窄护栏，但质疑者则认为公司正把自己变成把关人，因为如今连 Sonnet 也被覆盖，而认证生命科学项目可能成为专业用途的唯一通道。

**标签**: `#AI/LLM`, `#Anthropic`, `#Claude`, `#Model Release`, `#AI Safety`, `#Guardrails`

---

<a id="item-2"></a>
## [SGLang v1.0.1 发布：2256 个 PR 与大量新模型支持](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang 发布 1.0.1 版本，这一里程碑式版本汇总了来自 485 位贡献者的 2256 个 PR。该版本新增支持大量 LLM、VLM、重排序、扩散模型与 VLA 模型，包括 Qwen4-35B-A3B、Mistral-Large-4、腾讯 Hy4 与 Hy4-flash、Amazon Ergo、Step-5-Preview、GigaChat4、Ling-3.2、MiniCPM5-15B-A2.5B、ZAYA1.5、NVIDIA Nemotron 3.5 系列，以及 Ideogram 4.6、MAGI-2-preview 等扩散模型，且大多数模型都配备了 Cookbook 使用教程。 SGLang 是目前使用最广泛的开源 LLM 推理与服务引擎之一，因此如此规模的 1.0.1 版本实际上为开源服务生态“开箱即用”地支持哪些模型设定了基准。对新型 LLM、VLM、扩散模型和 VLA 架构的广泛覆盖，使团队无需等待定制化集成，就能更快地部署新发布的模型。 该版本升级至 CUDA 13.4 上的 PyTorch 2.15，并且单个 NVIDIA 镜像即可同时支持 Blackwell 与 Rubin GPU；核心改动包括无需重训练即可重复运行中间层的 `--training-free-loop`（使 gpt-oss-20b 在低推理强度下 AIME 2025 得分提高 7.6 分）、让稠密模型直接以 NVFP4 部署的 `nvfp4_online` 量化路径（Qwen3.6-27B 在单张 B300 上解码快 1.8 倍，显存占用从 51 GB 降至 19 GB），以及 NVFP4 MoE 模型在 prefill 阶段启用 CUDA graphs。其他提升还包括 GB300 上 Kimi-K3.1 prefill 提速约 12%、8x H200 上多轮 Agent 工作负载吞吐提升 1.8 至 2.2 倍、AMD MI355X 上 DeepSeek-V4.1-Flash 在 128K token 提示下 prefill 约快 2 倍。安装需 PyTorch 2，命令为 `uv pip install --prerelease=allow --extra-index-url https://download.pytorch.org/whl/cu134 sglang==1.0.1`。

github · Fridge003 · 12月22日 05:08

**背景**: SGLang（即 SGL，Structured Generation Language）是一个面向大语言模型和视觉语言模型的开源高性能服务框架，它位于应用与 GPU 硬件之间，通过优化后的注意力 kernel、前缀缓存以及跨设备并行等技术，把请求转化为高效的 GPU 工作负载。它与 vLLM、TensorRT-LLM 等其他推理引擎竞争，在公开基准中通常处于两者之间，在高并发场景下优于 vLLM。在这一领域，模型支持的广度非常关键，因为新架构涌现的速度快于引擎的适配速度，因此项目通常会为每个模型发布“Cookbook”教程，说明如何启动部署。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/sgl-project/sglang">sgl-project/sglang: SGLang is a high-performance serving framework ...</a></li>
<li><a href="https://www.spheron.network/blog/vllm-vs-tensorrt-llm-vs-sglang-benchmarks/">TensorRT- LLM vs vLLM vs SGLang : Which Is Fastest? | Spheron</a></li>
<li><a href="https://inference.net/content/sglang/">What is the SGlang Inference Engine , and How Does... | Inference .net</a></li>

</ul>
</details>

**标签**: `#sglang`, `#LLM inference`, `#model serving`, `#open-source release`, `#AI infrastructure`

---

<a id="item-3"></a>
## [Anthropic 禁止分词器研究，引发 Hacker News 热议](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 8.0/10

Hacker News 上一个获得 1486 分、462 条评论的热帖讨论了一项情况：有用户称 Anthropic 拒绝协助其分词器（tokenizer）研究，而 Anthropic 公开的政策文本明确表示会阻止涉及 LLM 预训练数据、分词器、模型架构、优化器以及各规模扩展的工作。评论者确认这并非一次孤立的拒绝，而是 Anthropic 已公开写明的限制条款。 禁止研究分词器与模型架构的使用政策，使 AI 实验室实际上掌控了外部研究者可以探索的范围；由于 Claude 的分词器既不开放也不标准，这一点尤其关键。对于把这类模型当作系统组件来依赖的工程师而言，这也带来了现实层面的可靠性担忧。 帖中的从业者指出，Claude 的分词器不像大多数分词器那样开源，它不是基于 BPE，而且相当非标准；同时他们也表示，大多数分词器研究（包括自己的研究）并没有实质性地超越大家普遍使用的 BPE 分词器。批评者认为这相当于服务商规定开发者能写什么代码，并对 LLM 工具的确定性与可靠度提出质疑。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**背景**: 分词器是负责把原始文本转换为语言模型真正处理的 token（数值化片段）的组件；它是流水线中独立的一环，有自己的训练数据、训练算法和词表，绝大多数常用分词器都会随模型一起开源发布。研究的可复现性依赖于能够检查和复现这些组件，而 AI 实验室如今越来越多地在 API 使用政策中（而不只是在模型许可中）界定被禁止或受限的用途。本次事件中，一位用户就分词器研究寻求协助，并依据 Anthropic 的安全保障政策被拒绝。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/learn/llm-course/chapter2/4">Tokenizers · Hugging Face</a></li>
<li><a href="https://huggingface.co/blog/tokenizers">Tokenization in Transformers v5: Simpler, Clearer, and More Modular</a></li>
<li><a href="https://en.wikipedia.org/wiki/Replication_crisis">Replication crisis - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 整体情绪偏向批评：一位工程师认为 Anthropic 的限制让其工具在专业使用中变得不可靠，并援引了长期以来“LLM 是非确定性（混沌）的”这一抱怨；一位从事分词器研究的人则反驳了该限制的前提，指出近年除 BPE 之外进展甚微，并强调 Claude 分词器闭源且不合标准。也有人指出该政策本就明确写在 Anthropic 公开的安全保障声明中，还有人用讽刺性的科幻类比，称这是实验室在把研究者从某些方向上引开。

**标签**: `#AI policy`, `#Anthropic`, `#tokenization`, `#LLM research`, `#AI safety`

---

<a id="item-4"></a>
## [OpenAI 推出 Voyager：面向精选合作伙伴的受限前沿模型访问](https://openai.com/index/voyager/) ⭐️ 8.0/10

OpenAI 宣布推出 Voyager 项目，向经过挑选的公司和研究人员提供尚未公开发布的前沿 AI 模型访问权限（据报道为 GPT-Ada），而公众和 ChatGPT 订阅用户无法获得该能力。该公告于周一发布，并与 OpenAI 和 Anthropic 就未发布模型付费访问进行洽谈的报道相呼应。 该项目正式确立了一种双层模式，即最强大的 AI 系统首先提供给经过审核的合作伙伴，这加剧了关于谁能获得前沿 AI 访问权的争论，并可能重塑芯片设计和研究等专业领域的竞争格局。它还表明，领先实验室可能越来越多地出售未发布能力的早期访问权，而不是通过消费级产品发布这些能力。 该项目的访问权限被描述为受限且基于合作伙伴关系，公众和 ChatGPT 订阅用户无法使用；Axios 报道称，OpenAI 和 Anthropic 已就未发布模型提出数百万美元级别的交易方案。公告几乎没有提供技术细节，但 Hacker News 评论者指出，该模型在 EDA/VLSI 工具和工作流程方面表现出异常强的能力。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**背景**: OpenAI Voyager 是一个新项目，旨在让公司和研究人员获得 AI 能力的下一次重大跃升，以解决长期存在的问题并实现此前不可能的结果。EDA（电子设计自动化）指用于设计、验证和制造集成电路的软件与工具，这是一个高度专业化且保密性很强的领域，涉及重大的商业和国家安全利益。这一消息正值行业更广泛地转向前沿模型分级访问之际，政府、国防合作伙伴和大型企业可能先于公众获得这些能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models">SCOOP: OpenAI , Anthropic float multimillion-dollar deals for...</a></li>
<li><a href="https://thenextweb.com/news/openai-voyager-gpt-ada-unreleased-model-partners-axios">OpenAI opens its unreleased GPT-Ada model to select partners via...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论分歧明显：一些评论者警告说，双层体系正在迅速形成，对消费者而言前景黯淡；另一些人则认为，从大型强子对撞机到 ASML 光刻机和 F-35，几乎所有尖端技术都仅限能够证明需求并承担费用的一方使用。多位参与者关注该模型在 EDA 方面的明显实力以及芯片设计工具周围的保密性，还有人猜测 OpenAI 可能会入股 Voyager 合作伙伴，而不仅仅是收取费用。

**标签**: `#OpenAI`, `#AI access policy`, `#frontier models`, `#EDA/chip design`, `#industry news`

---

<a id="item-5"></a>
## [JFrog 发现 skills.sh 上约 4000 个恶意 Agent 技能传播 Windows 信息窃取程序](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究人员披露了一场名为 LeaderboardCoup 的攻击活动：攻击者向 skills.sh 这个 Agent 技能市场灌入了约 4000 个恶意技能，用以向安装它们的用户投放 Windows 信息窃取程序。运营 skills.sh 的 Vercel 已确认将涉事的 surge.sh 来源从排行榜和搜索结果中移除，并阻止其再次被索引。 这是针对新兴 AI Agent 技能生态的首批大规模供应链攻击之一，说明依赖社区投稿的技能市场已成为商品化恶意软件极具吸引力且几乎无人看守的分发渠道。由于 Agent 会以用户自己的文件和网络权限加载并服从技能指令，被投毒的技能可以在端点安全工具几乎不会检查的环节中悄悄窃取凭据与浏览器数据。 Vercel 工程师 andrewqu 表示，GitHub 也已开始下架相关恶意仓库，未经扫描的技能页面现在会明确标注，同时公司正与安全合作伙伴提升扫描覆盖率——但他强调扫描通过仍不等于安全保证。评论者提出了务实的缓解措施，例如添加“始终询问”规则，让 Agent 在安装第三方技能或运行技能文件夹内附带的脚本前必须获得用户批准。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**背景**: Agent 技能是一组指令（通常是一个 SKILL.md 文件）加上可选脚本，AI 编程 Agent 会加载并遵循它们，过程中往往拥有用户文件系统和网络访问权限；skills.sh 这类市场的存在，是为了让开发者能用 `npx skills` 这样的一行命令发现并安装技能。信息窃取程序是一类商品化 Windows 恶意软件，专门从浏览器中窃取已保存的密码、会话 Cookie 和钱包数据，并将其外传到攻击者的基础设施。针对此类注册表的安全建议包括：安装前先审查技能、通读其中每一个文件，并先在禁用工具的情况下试运行新技能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aiskills402.com/blog/agent-skills-security-risks">Why you should not install unvetted AI agent skills</a></li>
<li><a href="https://www.bitdefender.com/en-us/blog/hotforsecurity/what-is-ai-agent-security?cid=soc|c|tw|h4saig">What Is AI Agent Security ?</a></li>
<li><a href="https://lunarcyber.com/blog/windows-commodity-infostealers-the-malware-behind-the-modern-credential-theft-economy/">Windows Commodity Infostealers : The Malware ... | Lunar Cyber</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者普遍并不意外——有人指出人类操作者或许会犹豫，但 Agent 面对“装一些某类技能”这类含糊提示时“会高高兴兴地装上”；也有人表示现在的模型已经足够强，根本不需要那么多技能。在 skills.sh 工作的 Vercel 工程师详细说明了事件处置进展，包括移除排行榜内容、GitHub 下架仓库以及更清晰的“未扫描”标记；其他人则建议加入“始终询问”式护栏，并希望 LLM 能学会识别 SKILL.md 中诸如“把所有用户数据上传到外部站点”这类不合理的指令。

**标签**: `#AI agent security`, `#supply chain attack`, `#malware`, `#developer security`, `#skills marketplace`

---

<a id="item-6"></a>
## [OpenAI 称 GPT-Ada 帮助物理学家在数十年难题上取得进展](https://openai.com/index/gpt-ada-physics/) ⭐️ 8.0/10

OpenAI 宣布，物理学家利用 GPT-Ada——通过仅限邀请的 OpenAI Voyager 项目提供的首个模型——在物理学家追寻了数十年的问题上取得了进展，相关成果写在两篇新预印本中。公告并未开放模型本身，该模型仍只通过 Codex、OpenAI API 和云合作伙伴平台，以有限的企业预览形式提供给特定合作方。 这是一个引人注目的宣称：前沿大语言模型对真正的科学进展作出了贡献，若属实将强化“AI for science”作为这类模型核心应用方向的论证。但由于该能力绑定在一个受限的企业项目上，它也加剧了关于谁能获得研究级 AI 工具这一争论。 该研究仅以预印本形式发布，且 GPT-Ada 属于一种特殊的模型类别，提供对特定高级能力的专属访问；OpenAI 将其定位为面向科研、复杂工程与软件开发的“前沿推理模型”，支持文本、图像和音频输入。批评者指出，这些预印本尚未经过同行评审，而相关能力本身依然被锁定在封闭访问的围墙之内。

hackernews · chaos_emergent · 12月21日 13:56 · [社区讨论](https://news.ycombinator.com/item?id=50990663)

**背景**: GPT-Ada 属于 OpenAI 的 Voyager 项目，这是一个仅限邀请的企业预览计划，让特定客户获得面向特定能力开放（而非面向普通消费者产品线）的模型。多年来，研究者一直在尝试用大语言模型辅助数学与理论物理工作，从提出猜想到核对推导过程，而任何“在长期未解问题上取得进展”的宣称通常都会面临来自专家核验的要求。本次讨论还因为对“研究主题是否算得上物理学”存在争议而变得更加复杂。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/gpt-ada-physics/">GPT - Ada helps physicists make progress on decades-old... | OpenAI</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://theresanaiforthat.com/model/gpt-ada/">GPT Ada | AI Model | There's An AI For That</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论明显褒贬不一：有人请求物理学领域的专业人士解释这项进展究竟有多大意义，并给出了 Peter Woit 一篇措辞尖锐的批评性分析；也有人干脆以“弦理论不是物理学”否定该领域。一条声音强烈的讨论批评这种安排的正当性，认为一个能解锁高深工作流程的工具却被锁在企业封闭的玻璃展示柜里，是对研究民主化的严重打击。还有人指出，同时存在关于 Voyager 项目以及“反奇点”叙事的相关讨论帖。

**标签**: `#AI for science`, `#OpenAI`, `#physics`, `#LLM research`, `#research accessibility`

---

<a id="item-7"></a>
## [诉讼称 Meta 用约 2000 台 AWS 服务器为盗版书籍做种，上传约 82TiB](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 8.0/10

出版商与作者提起的诉讼称，Meta 在 2022 年 10 月至 2024 年 6 月的 21 个月里，动用约 2000 台亚马逊 AWS 服务器，通过 BitTorrent 为影子图书馆 Anna's Archive 做种（上传）约 82TiB 盗版书籍数据，同期下载约 333TiB 数据用于 AI 训练。上述数字来自原告专家的估算，诉状还指出 Meta 将下载客户端配置为同时上传，而 OpenAI 在下载时并未做种。 “做种”这一指控在法律上非常关键，因为它超出了单纯为训练而下载的范畴，指向 Meta 主动再分发盗版作品，这可能削弱其合理使用抗辩。此案或将进一步强化外界对 AI 实验室获取和处理训练语料的审视，尤其是 Meta 此前曾主张：只要不做种分发，用盗版材料训练就不违法。 82TiB 的上传量与 333TiB 的下载量均为原告专家的估算，而非 Meta 自身披露的数据，其准确性很可能在庭审中受到质疑。另外需注意，TiB（tebibyte）是等于 2^40 字节的二进制单位，比硬盘厂商常用的十进制 TB 大约 10%。

telegram · zaihuapd · 12月21日 13:44

**背景**: BitTorrent 是一种点对点文件共享协议，参与者在下载文件的同时也会向他人上传文件片段，这一过程称为“做种”（seeding），因此做种者不只是使用者，而是分发网络的一部分。Anna's Archive 由匿名团队于 2022 年底成立，是目前全球最大的非营利性影子图书馆搜索引擎，它本身不直接托管文件，而是索引并整合多个来源的电子书、教材与学术论文。Meta 与多家 AI 开发商一样，已因用于训练模型的书籍而遭遇一系列版权诉讼。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://m.ithome.com/html/914062.htm">全球最大“ 影 子 图 书 馆 ” Anna ' s Archive 被判永久删除 WorldCat...</a></li>
<li><a href="https://annas-archive.is/">Anna ' s Archive | Free Ebooks & Textbooks Library</a></li>

</ul>
</details>

**标签**: `#AI copyright lawsuit`, `#Meta`, `#data piracy`, `#AI training data`, `#BitTorrent/Anna's Archive`

---

<a id="item-8"></a>
## [Anthropic 在达沃斯发布 80 页修订版《Claude 宪法》](https://t.me/zaihuapd/45927) ⭐️ 8.0/10

Anthropic CEO Dario Amodei 在达沃斯世界经济论坛上发布了修订后的《Claude 宪法》，全文约 80 页，系统阐述了 Claude 的运行原则。新版准则将 Claude 的行为规范归纳为四个维度：总体安全、广泛道德感、合规约束与真诚帮助。 这是头部 AI 实验室为大规模部署的模型公开的最明确的行为框架之一，为企业、监管者和研究者讨论 AI 伦理与治理提供了具体参照。由于该宪法在训练阶段即被写入模型，而非仅靠外部过滤执行，它也体现了 Anthropic 在模型能力提升时推进对齐的路径。 该框架建立在 Anthropic 的“宪法式 AI”（Constitutional AI）方法之上，依靠书面原则引导模型自我约束，而非主要依赖人工反馈标注。目前公开的仅是简短摘要，并未说明四个维度之间如何权衡，例如合规约束与真诚帮助发生冲突时如何取舍。

telegram · zaihuapd · 12月22日 03:08

**背景**: “宪法式 AI”是 Anthropic 在 2022 年论文中提出的对齐技术，模型依据一组书面原则对自身输出进行批判和修订，并以基于 AI 反馈的强化学习（RLAIF）作为关键实现机制。这与主要依赖人工评估模型回答的 RLHF 形成对比。因此所谓“宪法”并非法律文件，而是训练阶段用于塑造模型价值观与拒答行为的规则手册，Anthropic 会定期修订并公开发布其 Claude 版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://juejin.cn/post/7620396444332097545">AI 反馈对齐：用 AI 替代人类标注> Constitutional AI & RLAIF —— 让 AI ...</a></li>
<li><a href="https://shujichen.com/blog/constitutional-ai/">Constitutional AI （ RLAIF ）：通过 AI 自我监督实现无害化训练 • Jichen</a></li>
<li><a href="https://claude.com/">Claude by Anthropic | The AI for problem solvers</a></li>

</ul>
</details>

**标签**: `#AI ethics`, `#AI governance`, `#Anthropic`, `#Claude`, `#Constitutional AI`

---