---
layout: default
title: "Horizon Summary: 2026-12-19 (ZH)"
date: 2026-12-19
lang: zh
---

> 从 44 条内容中筛选出 9 条重要资讯。

---

1. [博客披露 Anthropic 经形式化验证的 Rattle 解析器存在三个缺陷](#item-1) ⭐️ 8.0/10
2. [Meta 发布 30B 开放权重视觉模型 Muse Glimmer 1.5](#item-2) ⭐️ 8.0/10
3. [Redis 确认 GitHub 遭入侵，包签名密钥被访问](#item-3) ⭐️ 8.0/10
4. [chonk.cpp 在单张 RTX 3090 上以 108 tok/s 运行 95B Mistral 5 Nano](#item-4) ⭐️ 8.0/10
5. [Cockroach Labs 宣布新版 CockroachDB 转为闭源](#item-5) ⭐️ 8.0/10
6. [Google 发布 Gemini Helium，主打高吞吐量与更低成本](#item-6) ⭐️ 8.0/10
7. [libjpeg-turbo 维护者发问：17 年的关键库维护是否值得资助](#item-7) ⭐️ 8.0/10
8. [英国税务部门 HMRC 遭黑客攻击，却从未告知 850 万受害者](#item-8) ⭐️ 8.0/10
9. [OpenAI 模型 28 小时从零写出 Etched 内核，达 roofline 峰值 97%](#item-9) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [博客披露 Anthropic 经形式化验证的 Rattle 解析器存在三个缺陷](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 8.0/10

modulovalue.com 的一篇博客记录了在 Anthropic 的 Rattle 解析器前端中发现的三处具体缺陷；Rattle 是一个开源的类 Rust 语言，其程序被设计为携带可机器校验的正确性证明。该文章在 Hacker News 上获得 366 分和 88 条评论，作者借此说明软件形式化验证比数学形式化验证要混乱得多。 这些发现推动了一场更广泛的讨论：当 AI 生成的代码附带了证明，它是否就值得信任？因为即使工具链经过验证，也只能保证实现符合其规范，而不能保证规范本身正确。随着越来越多项目采用 Lean 等证明助手来为 AI 编写的代码背书，工具链中“受信任”部分的缺陷就成了整套保证所依赖的薄弱环节。 值得注意的是，Rattle 自身的文档已经说明：由于表层语言目前没有定义语义，从前端将 Rattle 源码编译到 MIR 的过程被视为可信（trusted）；其威胁模型 README 中甚至专门设有“前端已知缺陷”一节。这意味着解析器从一开始就不在端到端正确性保证的覆盖范围内，因为证明是从 MIR 层面开始建立的。

hackernews · modulovalue · 12月18日 23:17 · [社区讨论](https://news.ycombinator.com/item?id=50958822)

**背景**: Rattle 是 Anthropic 开源的一款类 Rust 语言，其程序旨在被证明正确直至 x86 机器码层面，检查工作由证明助手完成，而不仅仅依赖测试。在这种模式下，程序会携带一份规范（即对“它应当做什么”的形式化陈述），工具链则证明实现满足该规范。Lean 是一款证明助手兼函数式编程语言，被广泛用于此类形式化工作，例如 AWS 对其 Cedar 授权语言所做的验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cellcog.ai/blog/anthropic-rattle-language/">Anthropic 's Rattle : A Language for Proven AI Code | CellCog</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=44138230">Whereas, formal verification only catches what... | Hacker News</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上认同文章的论点，但指出这些缺陷在一定程度上是可以预料到的：有人引用 Rattle 的 README，指出前端已被明确标记为受信任且可能不正确。多位评论者强调“验证”（verification）与“确认”（validation）的区别，认为让大模型根据待检查的代码或提示来生成规范，并不能证明它符合真实意图；还有人把这一趋势概括为“把问号向上移动了一层”。

**标签**: `#formal-verification`, `#parsers`, `#compilers`, `#Lean`, `#software-correctness`

---

<a id="item-2"></a>
## [Meta 发布 30B 开放权重视觉模型 Muse Glimmer 1.5](https://dev.meta.ai/models/muse-glimmer) ⭐️ 8.0/10

Meta 发布了 Muse Glimmer 1.5，这是一个 30B 稠密（dense）开放权重的视觉语言模型，权重已上传至 Hugging Face（meta-models/Muse-Glimmer-1.5-30B）。该版本重点提升了视觉能力，发布帖在 Hacker News 上获得了约 400 分和 121 条评论。 它为快速扩张的开放权重阵营再添一员，让开发者获得一个可在本地运行、且能胜任通常由闭源 API 主导的编程与屏幕/文档理解任务的模型。其基准测试表现与 Mistral 5 Nano 等近期发布接近，进一步说明开放模型的追赶速度之快。 由于它是稠密的 30B 模型，而非像 Mistral 5 Nano 那样仅激活约 7B 参数的混合专家（MoE）架构，在同等硬件上速度可能更慢；但用户指出它每个任务消耗的 token 少得多（约 75k，而 Qwen 4 35B A3 约为 275k）。一项独立的图像转 HTML 评测认为它相比 1.0 版本提升巨大，但在精确还原 UI 方面仍只能算“勉强可用”。

hackernews · giancarlostoro · 12月18日 21:24 · [社区讨论](https://news.ycombinator.com/item?id=50957517)

**背景**: “开放权重”指的是模型的训练参数被公开发布，任何人都可以下载并在本地运行，但训练数据、代码和训练流程通常不会公开，因此开放权重并不等同于开源 AI。视觉语言模型在文本 LLM 基础上增加了图像理解能力，可用于读取截图、文档和 UI 设计稿并将其转换为代码。基准测试是用于比较模型的标准化测评（覆盖编程、推理等能力），但无法反映推理速度或 token 效率等真实使用因素。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://hai.stanford.edu/ai-definitions/what-is-an-open-weight-model">What is an Open-Weight Model? - Stanford HAI</a></li>
<li><a href="https://www.ibm.com/think/topics/llm-benchmarks">What are LLM benchmarks? - IBM</a></li>

</ul>
</details>

**社区讨论**: 评论者总体热情较高：有人称在一个 Swift 编写的 HN 客户端编程提示中，该模型主动给出了自定义右键菜单的解决方案，而让 Qwen 4 35B 给出同样结果需要反复引导；也有人指出其基准表现与 Mistral 5 Nano 相当，视觉能力相比 1.0 大幅提升。质疑者担心稠密 30B 模型的速度，并认为图像转 HTML 的产出仍不够精细；但反方观点认为它每个任务消耗的 token 明显更少，整体上可能反而更快。

**标签**: `#LLM`, `#open-weights`, `#Meta`, `#model-release`, `#vision-language`, `#benchmarks`

---

<a id="item-3"></a>
## [Redis 确认 GitHub 遭入侵，包签名密钥被访问](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

根据一份正在安全社区引发广泛关注的报道，Redis 已确认发生 GitHub 入侵事件，被劫持的开发者账号被用于访问其包签名密钥。此次披露指向个人维护者账号被攻陷，而非 Redis 本身存在漏洞，同时也重新点燃了关于签名密钥为何能从 CI/CD 工作流触达的争论。 签名密钥是用户相信某个 Redis 包确实来自 Redis 的依据，因此攻击者一旦能够访问它，受威胁的就不只是单个代码仓库，而是整个分发渠道的完整性。该事件具体展示了当前供应链攻击的普遍模式：攻击入口往往是被攻陷的维护者身份，而不是软件本身的缺陷。 该报道并未说明这些开发者 GitHub 账号究竟是如何被攻陷的，评论者指出这是最关键却仍未回答的问题。报道也没有详细说明签名密钥是从仓库级密钥还是更广泛的 CI/CD 密钥存储中被取走的，因此密钥泄露的确切影响范围仍不清晰。

hackernews · MadrasThorn · 12月18日 20:56 · [社区讨论](https://news.ycombinator.com/item?id=50957204)

**背景**: 包签名的核心是公钥密码学：发布者用私钥为软件包生成数字签名，用户通过验证该签名来确认包的来源，以及它在发布之后是否被篡改。其安全价值并不只在于签名本身，而在于整条信任链——软件包、签名密钥、分发渠道和验证环节——必须彼此吻合，验证才有意义。在现代项目中，这类密钥常常以 CI/CD 密钥的形式保存，例如 GitHub Actions 中会被注入工作流的加密密钥，这使得流水线本身成为高价值攻击目标。近期的多起供应链攻击事件往往都是先接管维护者的 GitHub 账号，再滥用合法的 GitHub Actions 工作流来发布恶意软件包。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://supplychainsecurityhandbook.com/technology-options/signing-keys-credentials/">Signing, Keys, and Credentials - Supply Chain Security Handbook</a></li>
<li><a href="https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html">Secrets Management - OWASP Cheat Sheet Series</a></li>
<li><a href="https://github.com/features/actions">GitHub Actions · CI / CD and automations · Agentic Workflows...</a></li>

</ul>
</details>

**社区讨论**: 这条获得 214 分的讨论整体上对 CI/CD 密钥长期成为薄弱环节感到无奈，评论者主张应当把“密钥的第二因素”变成标准做法，凡涉及敏感读写权限的操作（例如发布软件包或部署基础设施）都应如此。另一些人则主张结构性解法：不要把 CI 和 CD 混在一起，建议为每个部署环境建立独立的 cd-{env}.yml 文件，并借助 cdlock.dev 这类工具检查流水线是否符合最佳实践。讨论中还有对官方未披露两个不同开发者账号如何被攻陷的不满，一位用户则报告说，由于获取 Redis 公钥的 URL 发生了变化，他的服务器构建脚本因此失败。

**标签**: `#security`, `#supply-chain`, `#redis`, `#github`, `#ci-cd`

---

<a id="item-4"></a>
## [chonk.cpp 在单张 RTX 3090 上以 108 tok/s 运行 95B Mistral 5 Nano](https://github.com/V3sr/chonk.cpp) ⭐️ 8.0/10

一篇 Show HN 帖子介绍了 chonk.cpp：这是一个自研推理引擎，能在单张消费级 RTX 3090 上以约 108 tokens/秒 的速度运行开放权重的 95B Mistral 5 Nano 混合专家模型。作者随后发布的 v1.1 更新称，在 32K 上下文下 prefill 从 412.51 提升到 1,625.37 tok/s，decode 从 67.63 提升到 79.33 tok/s，两次测试均使用 Q8_0 量化与 MTP-2。 在 24GB 显存的消费级硬件上把 95B 级 MoE 模型跑到超越阅读速度的交互式吞吐量，对本地大模型社区是一项实打实的进展——这一领域此前基本依赖 llama.cpp。它说明激活参数很少的新一代 MoE 架构，在爱好者已有的硬件上就能实用，而非必须依赖数据中心 GPU。 这些数字与上下文条件高度相关：作者的 32K 基准使用的提示词是重复一段文字和一个 Python 函数、仅改动记录编号，而另一次 Q6_K 测试在 4K 长度、循环 12 段混合散文的提示上达到 1,605 tok/s 的 prefill。其他注意点包括：该模型采用 Mistral 5 生态开放权重许可（基于 MIT 修改而来，若运营 Model-as-a-Service 业务或年营收超过 10 亿美元的组织需另行签约）；以及一位第三方用户在 RTX 4090 上初次运行仅得到 70 tok/s，仍需进一步调优。

hackernews · V3sr · 12月18日 19:57 · [社区讨论](https://news.ycombinator.com/item?id=50956530)

**背景**: Mistral 5 Nano 是一个开放权重的 95B 参数混合专家（MoE）模型，每 token 仅激活 6.7B 参数，由 Mistral 与 NVIDIA 通过 Nemotron Coalition 联合预训练、再由 Mistral 完成后训练，支持 100 万 token 上下文。由于 MoE 模型每个 token 只使用一小部分参数，其权重可以被量化（如 Q8_0、Q6_K）并部分卸载到系统内存，同时仍保持可用速度。llama.cpp 是本地模型最主流的 C/C++ 推理引擎，因此 chonk.cpp 的定位是压榨单卡吞吐的专用替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>
<li><a href="https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview">mistralai/NemoChonk-Nano-95B-A7B-Preview · Hugging Face</a></li>
<li><a href="https://plugsky.com/local-inference-benchmark">Local LLM Benchmark 2026: Ollama vs vLLM vs llama . cpp</a></li>

</ul>
</details>

**社区讨论**: 评论区整体积极，主要围绕复现结果：有人表示该模型让 Strix Halo 大放异彩，可承载超长上下文，prefill 约 2K、生成速度 70–140 tok/s，但多并发槽位下速度会急剧下降；另有用户在 RTX 4090 上跑出 70 tok/s，认为还需继续调优。一位用户询问在 24GB 显存预算下 Mistral 5 Nano 是否值得替换 Qwen3.8 和 Inkling-2-Mini，还有人惊讶于 NVIDIA 自己并未为这款联合预训练的模型推出类似的引擎。

**标签**: `#local-llm-inference`, `#gpu-optimization`, `#quantization`, `#moe-models`, `#llama-cpp-alternatives`

---

<a id="item-5"></a>
## [Cockroach Labs 宣布新版 CockroachDB 转为闭源](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

Cockroach Labs 发布了一篇题为“Source Code Protection”（源代码保护）的博客文章，宣布新版本的 CockroachDB 将不再以开源形式发布，从而终结了其从 Apache-2.0 到 Business Source License（BSL）的许可证演变路径。社区成员指出，v23.1.28 是最后一个以 Business Source 许可发布的版本，并已于 2026 年 4 月重新以 Apache-2.0 授权，因此它成为最后一条开源发布线。 CockroachDB 是被广泛部署的分布式 SQL 数据库，因此转为闭源会对大量基于它构建的公司和产品产生切实的下游影响，其中包括已经自行分叉代码的基础设施厂商。此举也为关于“源码可见（source-available）”许可证以及开源模式能否作为风投支持的基础设施公司长期基石的讨论，添了一个分量很重的案例。 官方给出的理由聚焦于在 AI 辅助代码分析的时代保护源代码；最后一个 Business Source 版本 v23.1.28 已于 2026 年 4 月重新以 Apache-2.0 授权，因此既有开源代码仍可在该许可证下继续使用。目前至少存在两个独立分叉：Oxide Computer 维护着基于 22.1 的分叉，Cloudflare 也在维护一个支撑 Durable Objects 等服务的 CockroachDB 分叉，并在招聘工程师参与开发。

hackernews · aghuang · 12月18日 20:50 · [社区讨论](https://news.ycombinator.com/item?id=50957123)

**背景**: CockroachDB 是一款面向云原生、为高可用与易扩展而设计的分布式 SQL 数据库，最初以 Apache-2.0 许可证发布。2019 年，Cockroach Labs 将其改以 Business Source License（BSL）授权——这是一种源码可见许可证，限制竞争者提供商业化服务，但会在约定期限后把每个版本转换为 Apache-2.0。这一模式保证了每个版本最终都会开源，而新的闭源政策则取消了这一保障；其他基础设施厂商类似的改许可证举动，此前也多次引发社区分叉。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/CockroachDB">CockroachDB - Wikipedia</a></li>
<li><a href="https://lwn.net/Articles/790307/">CockroachDB relicensed [LWN.net]</a></li>
<li><a href="https://github.com/cockroachdb/cockroach">GitHub - cockroachdb /cockroach: CockroachDB — the cloud native...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍质疑官方的安全说辞，认为闭源属于脆弱的“依托晦暗求安全（security through obscurity）”，而 AI 会进一步削弱其作用——因为大语言模型在逆向工程和漏洞发现上的能力，并不逊于其在源码中找 bug 的能力。另一些人更直白地认为，这一改动就是为了对公司业务更有利。还有讨论梳理了实际后果：哪些版本仍然开源、Oxide 与 Cloudflare 各自维护哪些分叉，以及时间点颇为微妙的 Cloudflare 分叉团队招聘帖。

**标签**: `#open-source`, `#databases`, `#licensing`, `#CockroachDB`, `#business-model`

---

<a id="item-6"></a>
## [Google 发布 Gemini Helium，主打高吞吐量与更低成本](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google 发布 Gemini Helium，作为 Gemini Hydrogen 的继任者，主打高吞吐量工作负载、并行子智能体与复杂多步骤任务。Google 表示，在默认思考设置下 Helium 可达到 Hydrogen 的最高智能水平，同时输出 token 减少逾 40%；内部实时编程测试中，中等思考模式的成本预计降低 20% 至 30%。 此次发布加剧了前沿实验室之间争夺开发者的价格与延迟竞赛，Helium 的定价比竞争对手模型低约 25%，并使部分编程工作成本下降 20% 至 30%。由于它首日即在 Gemini API、AI Studio、Antigravity、企业版 Gemini、Gemini 应用以及 Google 搜索中上线，因此同时覆盖开发者与消费级订阅用户。 Helium 定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元，支持 100 万 token 上下文窗口，可接收文本、图像、音频、PDF 与视频并输出文本，支持推理、函数调用、JSON Schema 输出和 Google 搜索接地。独立评测显示其不同思考档位差异很大——Artificial Analysis 智能指数给出 55（xhigh）、50（high）、40（medium）、25（low）和 21（minimal）——说明实际表现高度取决于所选的思考预算。

hackernews · _hmj · 12月18日 16:33 · [社区讨论](https://news.ycombinator.com/item?id=50953587)

**背景**: Gemini 是 Google DeepMind 的多模态大语言模型系列，于 2023 年 12 月首次公布，并用于驱动 Gemini 聊天机器人。在最新一代产品中，Google 放弃了版本号，改用化学元素命名模型——Argon、Carbon、Hydrogen 和 Neon 已接连发布，Helium 延续了这一命名方式。这些元素名称并不对应严格的“最强到最弱”排序，这也是用户在选择模型时反复感到困惑的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium: fast AI for high-volume workloads - The Keyword</a></li>
<li><a href="https://www.mindstudio.ai/blog/google-gemini-4-model-lineup">Google's Gemini 4 Lineup Explained: Argon, Carbon, Hydrogen ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/18/google-gemini-helium-ai-model.html">Google launches Gemini Helium AI model that can cut coding costs</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论（641 分、530 条评论）主要集中在批评 Google 晦涩的化学元素命名：评论者表示这些名字让人难以将 Gemini 模型与其他厂商的模型进行横向比较，并将其比作 2010 年代中期每周涌现新 JS 框架的情形。也有人认为这种品牌策略正在拖累一款本具竞争力的产品，因为普通用户的负面印象更多来自 Google 搜索和助手而非模型本身；Kradle.ai 的 vikrum 表示 Helium 在其 KradleBench 长时程多智能体 Minecraft 基准上是表现最好的 Google 模型，而 Simon Willison 则指出其 SVG 鹈鹕测试在不同思考档位间差异异常明显。

**标签**: `#AI/ML`, `#LLM`, `#Google Gemini`, `#model release`, `#model naming/branding`

---

<a id="item-7"></a>
## [libjpeg-turbo 维护者发问：17 年的关键库维护是否值得资助](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 8.0/10

libjpeg-turbo 的长期维护者在 GitHub 讨论区第 959 号帖中公开阐述了项目的未来，明确表示这是向那些依赖该库的数十亿美元级公司发出的呼吁：它们是否愿意为维护者 17 年积累的代码经验付钱，而目前的答案似乎是否定的。该帖获得约 270 个赞和 116 条评论，成为近期讨论度最高的开源可持续性话题之一。 libjpeg-turbo 是被浏览器、操作系统和无数图像处理流水线默默依赖的基础组件，因此维护者的困境暴露出软件供应链中的一个结构性风险：关键基础设施由无偿的个人维护。对于任何在产品中集成 JPEG 解码能力的组织而言，这类项目能否获得资助或最终被放弃，都会直接影响到自身的安全与稳定。 维护者指出，浏览器开发者身处安全最前线，他也十分重视他们提交的报告，但多年来自己再未收到过任何一份，这让他觉得可疑——有评论者则以 2024 年曾提交过报告为由对此提出异议。原帖还把前景归纳为若干选项，从继续获得资助到任由各个分支相互竞争，这一表态建立在项目官方申明的模式之上：依靠赞助与付费开发来保持独立性。

hackernews · Y-bar · 12月18日 14:18 · [社区讨论](https://news.ycombinator.com/item?id=50951802)

**背景**: libjpeg-turbo 源自 Miyasaka Masaru 所写的 libjpeg/SIMD，而后者又是对独立 JPEG 组织（IJG）参考实现 libjpeg v6b 的衍生版本；它利用 SIMD 指令可将 JPEG 图像的压缩和解压速度提升 2 至 6 倍，同时完整保持与 libjpeg v6b 的 API 和 ABI 向后兼容。该项目用 C 语言编写，以类似 BSD 的宽松许可证发布并要求署名。由于 JPEG 是网络上默认的图像格式，几乎所有解码图片的地方都暗中包含这个库，但它是一个独立项目，主要靠赞助和付费开发维持，而非由出货它的厂商出资。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Libjpeg-turbo">Libjpeg-turbo</a></li>
<li><a href="https://www.libjpeg-turbo.org/">libjpeg - turbo | Main / libjpeg - turbo</a></li>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg - turbo / libjpeg - turbo : Main libjpeg - turbo repository</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍表达同情，但对捐款能否真正规模化持怀疑态度，有人指出企业的组织官僚流程使得掏出 100 美元捐款远比签下一份 1 万美元的支持合同更难。提出的解决思路包括：实行「单向开源」，贡献者必须经过审核；效仿 SQLite 模式，代码免费而测试套件与基准测试付费、不接受外部 pull request；以及建议维护者在崩溃之前尽早让各个分支去竞争。同时也有工程师反驳了「浏览器厂商不再提交安全问题报告」的说法。

**标签**: `#open source sustainability`, `#maintainer burnout`, `#funding models`, `#libjpeg-turbo`, `#software supply chain`

---

<a id="item-8"></a>
## [英国税务部门 HMRC 遭黑客攻击，却从未告知 850 万受害者](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 8.0/10

英国税务海关总署（HMRC）发生了一起影响 850 万人的数据泄露事件，却从未通知受害者，英国信息专员办公室（ICO）据报已就其处理方式发出谴责。被盗数据包括来电者的姓名、地址以及他们联系该机构的日期和时间，而 HMRC 将这些信息视为低敏感度数据。 此案检验了政府机构可以在多大程度上扩展数据敏感度分类，以规避向个人告知的义务，同时 850 万人失去了防范针对性诈骗的机会。这起事件还加深了外界对 HMRC 安全与透明度记录的审视，并与英国公共部门数据泄露披露方面的更广泛担忧相互叠加。 争议的核心在于风险评估：HMRC 认定通知个人会给其造成“困扰”，而批评者认为这些联系元数据恰恰是让冒充 HMRC 的诈骗听起来可信的关键细节。此类信息通常包含姓名、地址，以及对一次真实联系的了解，足以让钓鱼电话显得可信。

hackernews · dp-hackernews · 12月18日 18:20 · [社区讨论](https://news.ycombinator.com/item?id=50955223)

**背景**: 根据英国 GDPR，发生个人数据泄露的机构必须在知悉后 72 小时内向 ICO 报告，并在泄露可能对个人权利与自由造成高风险时通知受影响个人。ICO 是英国的数据保护监管机构，可以发出谴责、执法通知，并处以最高 1750 万英镑或全球营业额 4% 的罚款。HMRC 有长期的高调数据丢失记录，最著名的是 2007 年丢失覆盖约 2500 万份儿童福利记录的磁盘。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://algopolis.eu/glossary/notification-violation-donnees">GDPR data breach notification : the 72 hours · AlgoPolis</a></li>
<li><a href="https://oneclickcomply.com/blog/how-to-report-a-data-breach-under-uk-gdpr">GDPR Data Breach Notification : 72-Hour… | OneClickComply</a></li>
<li><a href="https://blog.itsecurityexpert.co.uk/2007/11/hmrc-data-breach-update-im-vulnerable.html">HMRC Data Breach Update - I'm vulnerable!</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍不接受 HMRC 的“低敏感度”定性，认为这些通话元数据极适合用于冒充 HMRC 的诈骗，并指出该机构衡量的是数据对自身的价值，而非对诈骗者的价值，其中一位认为以“困扰”为由不通知受害者站不住脚。其他人则扩大了比较范围：有人指出 FCA 开发者门户已在“维护”状态下宕机数日却无人报道，有人称赞加拿大税务局在 2020 年泄露后采用了虽烦人但有效的登录安全措施（包括可选的双重双因素认证），还有人询问在哪里能找到完整谴责文本。

**标签**: `#cybersecurity`, `#privacy`, `#data breach`, `#government accountability`, `#HMRC`

---

<a id="item-9"></a>
## [OpenAI 模型 28 小时从零写出 Etched 内核，达 roofline 峰值 97%](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI 公布了与 AI 芯片初创公司 Etched 的合作成果：在仅提供架构与编程模型文档、模型此前从未接触过该芯片架构的情况下，它自主从零写出了数值正确的 Kimi-K3 Gated MLA 内核，并在 28 小时内将其优化到 roofline 的 97%。在后续测试中，模型又用 30 小时对已经调优过的 Kimi-K3 配置进行再优化，使单芯片 prefill 吞吐提升 14.2%（输出余弦相似度超过 0.999）；DeepSeek-V3.1 671B 在并发 1、16、256 下的解码吞吐分别提升 27%、49% 和 116%，Kimi KDA 解码内核在并发 8 时提升 21.25%。 为新型加速器手写高性能内核历来是一项耗时且高度依赖资深工程师的瓶颈工作，可能让一款芯片迟滞数月才能发挥价值；一个只靠文档就能完成这项工作的 AI 系统，意味着面向非 NVIDIA 芯片的软硬件协同设计有望走向自动化。如果该方法具有可推广性，将显著降低芯片初创公司的软件门槛，并让针对多种专用推理架构做适配在经济上变得可行。 Roofline 模型根据硬件的算力与内存带宽给出内核性能的理论上限，因此“达到 roofline 的 97%”是比单纯加速比更严格的内核质量指标。上述提升是在 Etched 这类加速器目标上取得的，并包含正确性校验（与参考输出的余弦相似度超过 0.999），但这些数字均来自 OpenAI 自身公布，且只针对所测试的 Kimi-K3、Kimi KDA 与 DeepSeek-V3.1 负载。

telegram · zaihuapd · 12月19日 04:18

**背景**: Etched 是一家美国半导体初创公司，专为 transformer 类 AI 负载设计定制 ASIC，其第一代芯片 Sohu 就是为 transformer 架构专门打造的，而非通用 GPU 计算。内核（kernel）是实现注意力、矩阵乘法等运算的底层 GPU 或加速器程序，要在新芯片上取得高效率，通常需要工程师深入理解其存储层级与指令集。月之暗面的 Kimi-K3 采用混合架构，将 Kimi Delta Attention（一种表达能力更强的线性注意力模块）与带门控的多头潜在注意力（Gated MLA）按 3:1 的层比例混合；DeepSeek-V3.1 则是 6710 亿参数的混合专家模型，两者都是对推理极为苛刻的负载，且 prefill 与 decode 阶段的性能特征差异很大。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Roofline_model">Roofline model - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Etched_(company)">Etched (company) - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2510.26692">[2510.26692] Kimi Linear: An Expressive, Efficient Attention ... Kimi K3: Open Frontier Intelligence - arXiv.org Kimi K3 · Gated MLA · OpenModelAtlas - atlas.klimoza.dev understanding kimi k3's attention - dhruvpendharkar.github.io kimi-k3-from-scratch/src/kimi_k3/attention/gated_mla.py at ... Kimi K3 Architecture Explained: KDA, Attention Residuals and ... From better models to faster inference with Etched | OpenAI</a></li>

</ul>
</details>

**标签**: `#AI-generated kernels`, `#OpenAI`, `#Etched`, `#LLM inference optimization`, `#hardware-software co-design`

---