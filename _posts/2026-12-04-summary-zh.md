---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 33 条内容中筛选出 10 条重要资讯。

---

1. [OpenEuroLLM 发布完全开放的 Prelude 9B 基础模型](#item-1) ⭐️ 8.0/10
2. [NixOS 26.11 发布，引发可复现 Linux 与 AI 安全讨论](#item-2) ⭐️ 8.0/10
3. [开源权重模型落后多少？](#item-3) ⭐️ 8.0/10
4. [Cloudflare 承诺在 2027 年前实现全网后量子加密](#item-4) ⭐️ 8.0/10
5. [MiniMax 发布 M4：2.74 万亿参数的开源多模态 MoE 模型](#item-5) ⭐️ 8.0/10
6. [misa77 号称解压速度最高达 zstd 的 3 倍且压缩率更优](#item-6) ⭐️ 8.0/10
7. [八家科技巨头联合支持加速向后量子密码学迁移](#item-7) ⭐️ 8.0/10
8. [国内首起 AI 服务涉黄获刑案二审将开庭，Alien Chat 开发者一审获刑](#item-8) ⭐️ 8.0/10
9. [工信部拟推强制性伦理国标，禁止人形机器人诱导用户产生情感依赖](#item-9) ⭐️ 8.0/10
10. [MiniMax 发布开源 M3 模型：1M 上下文、原生多模态与稀疏注意力](#item-10) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenEuroLLM 发布完全开放的 Prelude 9B 基础模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM 联盟发布了其首个官方模型 Prelude 9B：这是一个稠密、纯文本的 90 亿参数基础模型，在 Leonardo 超级计算机上使用约 10 万亿 token、覆盖 35 种语言训练而成。此次发布打包了基础模型、退火前与退火后的检查点、中间检查点、训练数据、训练配置与代码、W&B 训练日志以及评测结果，全部采用 Apache 2.0 许可。 在 LLM 发布中，能做到数据、代码、中间检查点和训练日志这种程度的完全开放依然罕见，因此它为研究者提供了一个可复现的样本，用于研究训练动态、数据构成和多语言行为。同时，这也是欧洲在人工智能领域追求“技术主权”的一项具体进展，表明公共资金支持的算力同样可以产出真正开放的模型。 Prelude 9B 仅是基础模型：它既未做指令微调，也未经过安全过滤，因此后训练（instruct）版本仍待发布，开箱即用并不适合直接用于对话。该联盟已在训练 32B 的后续模型，其训练进度可通过一个 Hugging Face Space 公开查看。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**背景**: 大语言模型是在海量文本语料上训练、用于生成和分析语言的神经网络，而大多数商业发布只提供最终权重，数据与训练细节则秘而不宣。“开放”发布之间的差别很大：从采用受限许可的开放权重模型，到同时公布训练代码、数据配比和日志、让他人能够复现或审计整个训练过程的完全开放模型。Prelude 出自 OpenEuroLLM 这一欧洲联盟，其训练使用了 Leonardo 和 LUMI 两台超级计算机，二者均由欧盟委员会推动的 EuroHPC 联合 undertaking（EuroHPC JU）支持。检查点是训练过程中保存的模型权重快照，使研究者能够研究能力的涌现过程，并从中断处继续或分叉训练。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://letsdatascience.com/news/openeurollm-releases-fully-open-prelude-9b-base-model-85366133">OpenEuroLLM Releases Fully Open Prelude 9B Base Model</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍欢迎又一个真正完全开放的 LLM，赞赏其公开的训练与数据准备代码以及训练过程的可观测性，并指出 Leonardo 和 LUMI 由 EuroHPC JU 支持。也有人表达了怀疑：有评论认为此类倡议的整体影响有限，并怀疑获取欧洲科研资金可能是其背后动机之一；另一些人则认为其象征意义比即时成果更重要，并希望随后能看到视觉模型。

**标签**: `#open-source LLM`, `#Europe`, `#model release`, `#training transparency`, `#Apache 2.0`

---

<a id="item-2"></a>
## [NixOS 26.11 发布，引发可复现 Linux 与 AI 安全讨论](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 8.0/10

NixOS 26.11 已作为这款基于 Nix 的 Linux 发行版的最新版本发布，其公告在 Hacker News 上获得了 336 分和 144 条评论。此次发布本身更像是一次年度增量更新，而非根本性重构。 此次发布巩固了 NixOS 作为可复现、不可变 Linux 系统领先选项的地位；随着开发者寻求更安全的环境来进行 AI 辅助的系统调整，这一话题正日益受到关注。相关讨论还凸显了用户从 Ubuntu、Debian 等传统发行版向 NixOS 迁移的真实案例。 社区讨论集中在若干权衡上，包括 nixpkgs 的供应链信任、SELinux 支持，以及用户程序是否应运行在 Flatpak、Podman 或虚拟机中。此外，关于硬件厂商是否官方支持 NixOS 的疑问仍然存在。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**背景**: NixOS 是一款围绕 Nix 包管理器和 Nixpkgs 软件包集合构建的 Linux 发行版。它使用 Nix 语言编写声明式配置来生成完整的系统配置档，从而实现可复现部署、原子升级和系统回滚。可复现构建旨在确保相同的源代码、构建环境和构建指令能产出完全相同的二进制文件，这有助于检测分发的二进制文件是否遭到篡改。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NixOS">NixOS</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reproducible_builds">Reproducible builds</a></li>
<li><a href="https://nixos.org/">Nix & NixOS | Reproducible builds and deployments</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持积极态度：有人称 NixOS 是“最适合 AI 的操作系统”，因为内置回滚降低了 AI 破坏系统的风险；一位前 Ubuntu Core 开发者表示自己现在使用 NixOS。也有人提出不同看法，一位用户称自己为了不可变性和 SELinux 支持转向 Fedora Kinoite，并询问 NixOS 用户是否担心 nixpkgs 中的供应链攻击；还有人询问硬件厂商的官方支持情况。

**标签**: `#nixos`, `#linux`, `#package-management`, `#reproducible-builds`, `#operating-systems`

---

<a id="item-3"></a>
## [开源权重模型落后多少？](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发布文章分析开源权重模型与闭源前沿模型之间的性能差距，并通过模型对比来呈现这一距离。该文在 Hacker News 上引发大量讨论，争论基准分数、token 效率还是实际可用性最能反映差距。 这一差距的大小会影响企业能否为了成本、隐私和本地控制而采用开源权重模型，而不是依赖闭源 API。它也检验开源生态能否跟上资源雄厚的闭源实验室，并影响行业如何解读以基准分数驱动的进展宣称。 讨论指出，单纯的能力基准可能忽略 token 效率、推理成本，以及较旧模型在带防护的生产任务中是否已经“足够好”。文章还提醒，开源权重发布的是训练后的参数，但不一定包含训练数据或完整源代码，因此开放性是部分的。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**背景**: 开源权重模型会公开发布训练后的模型参数，用户可下载并在自己的硬件上运行、研究或微调；闭源模型通常只通过 API 提供。LLM 基准测试用于比较知识、推理、编程和智能体能力，但分数可能饱和、被针对性优化，或与真实使用体验脱节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://hai.stanford.edu/ai-definitions/what-is-an-open-weight-model">What is an Open-Weight Model? - Stanford HAI</a></li>
<li><a href="https://sentryml.com/posts/llm-benchmarks/">LLM Benchmarks Explained: What the Numbers Mean and Miss</a></li>

</ul>
</details>

**社区讨论**: Hacker News 评论者总体欢迎这篇分析，但对应该衡量什么存在分歧：一种突出观点要求更多 token 效率和本地吞吐基准，而不是单纯比较智能分数。也有人批评“竞赛”框架，认为较旧模型在许多带防护的真实任务中已经足够，而另一些人则认为落后时间更接近 6 至 7 个月，并指出西方实验室的性能曲线在加速。还有讨论强调信息不对称，认为闭源实验室也从 GRPO 等开放模型创新中获益。

**标签**: `#open-weight models`, `#LLM benchmarks`, `#AI/ML`, `#model performance`, `#Hacker News discussion`

---

<a id="item-4"></a>
## [Cloudflare 承诺在 2027 年前实现全网后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 公布了名为“Project Quantum Leap（量子跃迁计划）”的路线图，承诺在 2027 年前让其整个网络实现全面的后量子化——既覆盖密钥交换，也覆盖身份认证。该公司此前已在其大部分流量上默认启用混合后量子密钥协商，而这一新承诺将把迁移扩展到 TLS 技术栈的其余部分以及相关证书生态。 作为互联网上规模最大的反向代理和 CDN 之一，Cloudflare 的默认设置实际上为浏览器、证书颁发机构和客户端库设定了节奏，因为这些组件都必须与之互操作。明确的 2027 年期限，使后量子迁移从一项实验性可选项，变成覆盖很大一部分网络的硬性依赖。 密钥协商是相对容易的一半，目前已经以混合模式（经典算法 + ML-KEM）广泛部署，从而在任一算法失效时仍能保证流量安全；更难的一半是用于证书和身份认证的后量子数字签名，这需要证书颁发机构、PKI 工具以及长生命周期或嵌入式客户端协同改造。2027 年是一个工程路线图上的时间点，而非研究成果，最终能否全面覆盖仍取决于第三方是否升级自己的软件。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**背景**: RSA 和椭圆曲线加密（ECC）等公钥密码学是 TLS/HTTPS 的基础，而几乎全部网页流量都依赖 TLS 来保证安全。足够强大的量子计算机运行 Shor 算法可以同时攻破这两者，这正是 NIST 标准化一批旨在抵御量子攻击的后量子算法的原因。TLS 在两个地方使用这些密码原语——用密钥交换来建立会话密钥，用数字签名来证明服务器身份——只有两者都被替换，连接才算真正具备量子安全性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.qreflector.com/learning/cryptography-today/how-does-tls-use-cryptography.html">How Does TLS Use Cryptography ? | Web Security</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者总体持支持态度，但对这一叙事提出了质疑：有几位贴出了 Daniel J. Bernstein 关于 NSA/IETF 在标准化中施加影响的批评文章，并警告后量子算法面临的削弱风险可能来自政治而不仅是数学。还有人质疑“后量子”是否真能应对 AI 驱动的密码分析，并引用 Anthropic 发现某些后量子方案强度不及预期的结果；同时提醒说，依赖单一主导厂商不应取代“在保持去中心化的同时兼顾安全”的努力。

**标签**: `#post-quantum-cryptography`, `#cloudflare`, `#security`, `#quantum-computing`, `#tls`

---

<a id="item-5"></a>
## [MiniMax 发布 M4：2.74 万亿参数的开源多模态 MoE 模型](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布技术报告，推出原生多模态 MoE 模型 M4，总参数 2.74 万亿、每 token 激活 660 亿、上下文窗口达 100 万 token。该模型已上线 MiniMax API、M Plan 及付费版 MiniMax Code，但模型权重尚未公布。 MiniMax 声称在每用户 100 TPS 的输出速度下，运行于华为昇腾 950DT 的 M4 吞吐量约为运行在英伟达 GB300 上的 Kimi K3.1 的 3 倍，这将成为国产 AI 加速器一个极具冲击力的实证。若该说法成立，将进一步证明“开源权重中国模型 + 国产芯片”不仅能在榜单上竞争，在服务成本上同样具备竞争力。 官方博客称，昇腾 950DT 单芯片解码吞吐达 1589 tps，而该芯片的 HBM 容量仅为 GB300 的约 50%、算力仅为 13%，MiniMax 将这一反差归因于深度的模型—系统协同设计。官方还称 M4 在长周期编程与智能体任务上位居开源模型前列，技术报告也详述了强化学习方面的工作；但由于权重尚未发布，这些说法仍待独立验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**背景**: 混合专家（MoE）架构会让每个 token 只经过一小部分“专家”子网络，因此模型可以拥有巨大的总参数量，同时把单 token 的计算量和服务成本压得很低——M4 每个 token 仅激活 2.74 万亿参数中的 660 亿。“原生多模态”指模型从训练之初就同时处理文本、图像等多种模态，而非事后外挂一个视觉模块；“开源权重”则意味着训练好的参数可供下载和自行部署。华为昇腾芯片是中国最主要的国产 GPU 替代方案，而在出口管制背景下，其软件生态与推理效率相对英伟达硬件的差距，一直是中国 AI 实验室关注的核心问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute ...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/">GitHub - MiniMax-AI/MiniMax-M4 · GitHub</a></li>
<li><a href="https://www.testingcatalog.com/minimax-rolls-out-3t-parameter-m4-model-on-apis-and-code/">MiniMax rolls out 3T-parameter M4 model on APIs and Code</a></li>

</ul>
</details>

**社区讨论**: 评论者对 M4 在华为芯片上宣称的成本效率表示震惊，有人调侃称“黄仁勋的担忧是有道理的”；也有人称赞技术报告在广度和深度上罕见，尤其是对强化学习的详述。质疑主要集中在评测有效性上：一位用户表示 M2 和 M3 严重过拟合榜单，实际编程表现不及 Kimi K2.7/K3，提醒对 M4 保持谨慎。还有用户通过 OpenRouter 测试了各档推理级别，认为从 low 到 max 的输出质量都不错，但 xhigh 档的 token 消耗并未按预期递增。

**标签**: `#AI/ML`, `#LLM`, `#open-weight models`, `#mixture-of-experts`, `#multimodal`, `#AI hardware`

---

<a id="item-6"></a>
## [misa77 号称解压速度最高达 zstd 的 3 倍且压缩率更优](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 8.0/10

一项 Show HN 帖子介绍了 misa77，这是一个新的基于 LZ 的压缩器，声称在多种数据形态上解压吞吐量最高可达 zstd 的 3 倍，同时压缩率还更好。该项目面向“一次写入、多次读取”的场景，重点优化单线程、内存内的解压速度，而不是编码速度。 在以读取为主的系统中——例如数据库、缓存、日志存储和软件包分发——解压速度往往是瓶颈，因此一个同时改善压缩率和解码吞吐的编解码器有可能同时降低 CPU 与带宽成本。讨论还显示出一波独立的编解码器研发热潮（竞品 Rust 实现、Brotli 提速、ClickHouse 实测），正在挑战 zstd 长期以来的默认地位。 明显的代价在于压缩速度：有评论者指出，在 AMD 硬件上用 lzbench 测试时 misa77 约为 10 MB/s，而 zstd -2 约为 350 MB/s，这意味着它更适合归档或分发类负载，而不是写入密集的流水线。作者将设计目标定位为处于“解压吞吐 vs 压缩率”的帕累托前沿，并以高压缩档位的 LZ4 作为参照点。

hackernews · nonadhocproblem · 12月3日 08:07 · [社区讨论](https://news.ycombinator.com/item?id=50742379)

**背景**: 基于 LZ（Lempel-Ziv）匹配的无损压缩器本质上是用 CPU 时间换取更小的数据体积，不同编解码器处在“压缩率—速度”曲线的不同位置。由 Facebook 的 Yann Collet 开发并已成为 RFC 8878 标准的 zstd，因其在 zlib 级压缩率下提供快得多的压缩与解压速度而成为广泛使用的默认选择。在“一次写入、多次读取”的负载中，数据很少被编码却会被持续解码，因此只要解码显著变快，编解码器完全可以承受极慢的压缩过程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/welcome-to-the-sunny-side/misa77/tree/main">GitHub - welcome-to-the-sunny-side/misa77: Much faster ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Zstd">zstd - Wikipedia</a></li>
<li><a href="https://encode.su/threads/4514-misa77-ridiculously-fast-decompression-at-good-ratios">misa77: ridiculously fast decompression at good ratios</a></li>

</ul>
</details>

**社区讨论**: 讨论技术含量很高，整体态度认可，但也迅速指出短板：一位评论者正在开发竞品 Rust 编解码器，声称在相近压缩率和压缩速度下解压比 zstd 快 6 倍，并直言 misa77 约 10 MB/s 的压缩速度是其主要缺点。其他人则分享了 Brotli 提速工作、指向每日更新的 TurboBench 多平台基准测试集、通过 ClickHouse 的 PR 报告了真实数据集上的测试结果，还有人询问 misa77 能否借助字典很好地处理数十亿条 200 字符以下的短消息。

**标签**: `#compression`, `#performance`, `#algorithms`, `#zstd`, `#benchmarks`

---

<a id="item-7"></a>
## [八家科技巨头联合支持加速向后量子密码学迁移](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府发布的指导意见，敦促各组织机构采用 NIST 后量子密码学（PQC）标准中的算法，并尽快加快迁移进程。此前，美国国家安全局于 12 月 1 日发布网络安全公告，建议国家安全系统运营方清点密码资产、将 TLS 升级至 1.3 并采用合规加密配置，并优先迁移到 ML-DSA 和 ML-KEM。 八家来自云计算、浏览器、人工智能和数据库领域的最大厂商联合表态，是一个强烈的行业信号：后量子密码迁移已从研究层面的好奇转向采购与产品路线图的现实议题。由于美国国家安全局的公告实际上将 P-256、Ed25519 等 256 位椭圆曲线边缘化，任何维护 TLS、PKI、代码签名或硬件安全基础设施的团队都必须开始具体的弃用规划，而不再只是开放式试验。 密码工程师 Filippo Valsorda 认为，美国国家安全局的公告实际上把 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡方案，ML-DSA 和 ML-KEM 才是真正的迁移目标；公告给出的首个实操步骤是清点密码资产，并将 TLS 升级到 1.3 且启用合规的加密套件配置。这份联合声明本身是政策与协调层面的表态，而非新的技术成果——并未公布共享库、时间表或具体实现。

telegram · zaihuapd · 12月3日 04:50

**背景**: 后量子密码学指的是旨在抵御未来量子计算机攻击的算法。量子计算机可能利用 Shor 算法破解目前保护绝大多数互联网流量的 RSA 与椭圆曲线密码。风险不仅在于未来被解密，还在于“先收集、后解密”：攻击者今天保存加密数据，待量子计算机成熟后再行破解。NIST 已于 2024 年敲定首批后量子密码标准：用于密钥建立的 FIPS 203（ML-KEM，源自 CRYSTALS-Kyber）和用于数字签名的 FIPS 204（ML-DSA，源自 CRYSTALS-Dilithium），两者都基于格密码数学。NIST 的 IR 8547 报告给出了摆脱量子脆弱算法的过渡方案，而美国国家安全局的公告则为国家安全系统设定了加速时间表。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ML-DSA">ML-DSA - Wikipedia</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC - NIST Computer Security ...</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security policy`, `#TLS`, `#NIST standards`, `#industry announcement`

---

<a id="item-8"></a>
## [国内首起 AI 服务涉黄获刑案二审将开庭，Alien Chat 开发者一审获刑](https://t.me/zaihuapd/45541) ⭐️ 8.0/10

2025 年 9 月，上海市徐汇区人民法院一审判决，AI 伴侣聊天应用 Alien Chat 的两名主要开发和运营者犯制作淫秽物品牟利罪，分别获刑四年和一年半，成为国内首起 AI 服务提供者涉黄获刑的案件。该案二审即将开庭；法院查明，被告人通过编写、修改系统提示词突破大语言模型的道德限制，使 AI 能够持续输出淫秽内容。 这是一起具有里程碑意义的判例：它确立了“刻意编写提示词绕过模型安全护栏”本身即可被认定为犯罪行为，而不再只是违反平台服务条款。这也表明中国的监管机构与法院愿意让 AI 应用开发者对生成内容承担个人刑事责任，这一转变将影响所有基于第三方模型构建陪伴、角色扮演或角色聊天产品的公司。 据法院查明，Alien Chat 注册用户达 11.6 万人，付费用户 2.4 万人，共收取会员费 363 万余元；鉴定时对 150 个收费用户的 12495 段聊天记录进行了抽样。后续报道显示，二审判决对罪名作了微调但刑期维持不变；与此同时，类似案件也在出现，例如浙江余姚法院曾审结一起利用生成式人工智能批量制作淫秽物品的案件，六人被判刑。

telegram · zaihuapd · 12月3日 10:33

**背景**: 大语言模型在训练时会进行安全对齐，使其拒绝生成有害或色情内容，开发者通常还会在其上叠加系统提示词与外部护栏。所谓“越狱”是一种广为人知的手法：通过精心构造的提示词把模型推入“无限制模式”，从而绕过这些安全机制——研究者已多次证明，简短的提示词策略即可突破 ChatGPT、Claude、Gemini 等主流模型的安全防线。中国自 2023 年 8 月起施行的《生成式人工智能服务管理暂行办法》要求服务提供者保证输出内容合法，而本案首次将“绕过护栏”上升到制作淫秽物品牟利罪的刑事层面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/AI服务涉黄第一案/67241588">AI服务涉黄第一案 - 百度百科</a></li>
<li><a href="https://news.sina.com.cn/c/2026-12-03/doc-inkavunh8993510.shtml">国内首起AI开发者涉黄获刑案二审宣判，罪名微调、刑期不变|上海市第一...</a></li>
<li><a href="https://juejin.cn/post/7267093057971060788">提示词破解：绕过 ChatGPT 的安全审查本文详细解析了针对大语言模型的... 提示词攻击：绕过 ChatGPT 的安全审查 - 知乎 一个提示攻破所有模型，OpenAI谷歌无一幸免！ - 智源社区 一个提示词攻破所有模型，OpenAI谷歌等无一幸免 - 安全内参 | 决策者...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#legal precedent`, `#LLM safety`, `#content moderation`, `#China tech policy`

---

<a id="item-9"></a>
## [工信部拟推强制性伦理国标，禁止人形机器人诱导用户产生情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

工业和信息化部就一项人形机器人强制性伦理国家标准公开征求意见，方案拟限制情感陪伴功能，明确禁止机器人诱导用户产生情感依赖。草案还要求机器人在开机期间持续表明自己是机器人，亲密身体接触须经用户事先明确确认，并允许用户一键关闭情感模式。 如果最终以强制性（而非推荐性）国家标准落地，这些规则将直接约束在中国市场运营的 AI 陪伴与人形机器人企业的产品设计，迫使它们调整交互设计、知情同意流程与数据处理方式。由于中国是全球最大的消费机器人市场之一，这一具有约束力的伦理标准有可能成为其他国家和地区监管的事实参照。 草案覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平与问责等方面，要求生物识别数据加密存储，并在机器人报废时不可逆地清除全部数据。目前该方案仍处于公开征求意见阶段，具体范围、措辞与执行机制在正式生效前仍可能调整。

telegram · zaihuapd · 12月3日 13:04

**背景**: 中国的“强制性国家标准”（GB）具有法律约束力，与科技领域大量存在的推荐性标准（GB/T）不同。人形机器人和 AI 陪伴类产品借助大语言模型进行对话并模拟人格，引发了研究者和监管者对用户（尤其是儿童和孤独的成年人）对机器产生不健康情感依恋的担忧。工信部此次草案，是尝试把伦理要求直接写入可强制执行的产品规则、而非停留在不具约束力的原则层面。

**标签**: `#AI regulation`, `#humanoid robotics`, `#AI ethics`, `#data privacy`, `#China tech policy`

---

<a id="item-10"></a>
## [MiniMax 发布开源 M3 模型：1M 上下文、原生多模态与稀疏注意力](https://t.me/zaihuapd/45545) ⭐️ 8.0/10

MiniMax 正式发布开源模型 M3，采用全新的 MiniMax 稀疏注意力（MSA）架构，支持最高 100 万 token 的上下文窗口，并可原生处理图片、视频和桌面操作。官方称其在编程评测 SWE-Bench Pro 上得分 59%，超过 GPT-5.5 和 Gemini 3.1 Pro，同时在多模态 OmniDocBench 与 Agent 评测 Claw-Eval 中也达到领先水平。 M3 被称为国内首个同时具备超长上下文、前沿编程能力与原生多模态能力的开源模型，意味着开源权重模型直接对标闭源前沿模型。如果这些评测成绩能够得到复现，这将是中国开源前沿模型的一个重要里程碑，并有望降低长上下文、多模态智能体应用的使用成本。 MSA 将注意力拆分为两部分：轻量的索引分支（Index Branch）为一组组键值块打分并选出 Top-k 子集，主分支（Main Branch）只对选中的块执行精确的块稀疏注意力（据报道为 128 token 分块、保留前 16 块并强制保留局部块与 sink 块）。MiniMax 声称在 1M token 上下文下，单 token 计算量约为 M2 的 1/20，解码速度提升 15 倍以上；不过此次发布公告本身并未提供对评测方法的独立验证。

telegram · zaihuapd · 12月3日 13:37

**背景**: 标准 Transformer 的注意力会让每个 token 与之前所有 token 逐一比较，因此计算量和显存随上下文长度呈平方增长，在超长上下文下代价难以承受。稀疏注意力通过让每个 token 只关注被选中的部分历史块来规避这一问题，用少量精度换取大幅效率提升，这与 Longformer 以及 DeepSeek 相关稀疏注意力工作的思路一脉相承。SWE-Bench Pro 衡量模型能否解决来自真实代码仓库的软件工程问题，OmniDocBench 侧重版面、公式与表格抽取等文档理解能力，Claw-Eval 则用于测试智能体任务表现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://spoonai.me/posts/2026-06-05-minimax-m3-msa-sparse-attention-1m-context-open-weight-jun1-en">MiniMax M3 Is Here — It Revived the Sparse Attention It... | spoonai</a></li>
<li><a href="https://latenteast.com/insights/minimax-m3-sparse-attention-1m-context">MiniMax M3: Sparse Attention , a 1M Context... | The Latent East</a></li>
<li><a href="https://github.com/opendatalab/OmniDocBench">GitHub - opendatalab/OmniDocBench: [CVPR 2025] A ...</a></li>

</ul>
</details>

**标签**: `#LLM`, `#MiniMax`, `#open-source`, `#sparse-attention`, `#multimodal`

---