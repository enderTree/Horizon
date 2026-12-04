---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 33 items, 10 important content pieces were selected

---

1. [OpenEuroLLM releases fully open Prelude 9B base model](#item-1) ⭐️ 8.0/10
2. [NixOS 26.11 Released, Sparking Debate on Reproducible Linux and AI Safety](#item-2) ⭐️ 8.0/10
3. [How Far Behind Are Open-Weight Models?](#item-3) ⭐️ 8.0/10
4. [Cloudflare Pledges a Fully Post-Quantum Network by 2027](#item-4) ⭐️ 8.0/10
5. [MiniMax releases M4: a 2.74T-parameter open-weight multimodal MoE model](#item-5) ⭐️ 8.0/10
6. [misa77 claims up to 3x faster decompression than zstd with better ratios](#item-6) ⭐️ 8.0/10
7. [Eight Tech Giants Back Accelerated Move to Post-Quantum Cryptography](#item-7) ⭐️ 8.0/10
8. [China's First AI Obscenity Conviction: Alien Chat Developers Face Appeal Trial](#item-8) ⭐️ 8.0/10
9. [China's MIIT drafts mandatory ethics standard banning humanoid robots from inducing emotional dependency](#item-9) ⭐️ 8.0/10
10. [MiniMax Releases Open-Source M3: 1M Context, Native Multimodal, Sparse Attention](#item-10) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenEuroLLM releases fully open Prelude 9B base model](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

The OpenEuroLLM consortium released Prelude 9B, its first official model: a dense, text-only 9B base model trained on roughly 10 trillion tokens across 35 languages on the Leonardo supercomputer. The release bundles the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, the training data, training configuration and code, W&B training logs, and evaluation results — all under Apache 2.0. Full openness at this level — data, code, intermediate checkpoints and training logs — is still rare among LLM releases, so it gives researchers a reproducible artifact for studying training dynamics, data composition and multilingual behavior. It also marks a concrete step for European "technological sovereignty" efforts in AI, signaling that publicly funded compute can produce genuinely open models. Prelude 9B is a base model only: it is not instruction-tuned and not safety-filtered, so a post-trained/instruct variant is still pending and it is not meant for direct chat use out of the box. The consortium is already training a 32B successor, and its training progress is publicly observable through a Hugging Face Space.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**Background**: Large language models are neural networks trained on huge text corpora to generate and analyze language, and most commercial releases ship only final weights, keeping data and training details secret. "Open" releases vary widely, from open-weight models with restricted licenses to fully open ones that also publish training code, data mixtures and logs so others can reproduce or audit the run. Prelude comes from OpenEuroLLM, a European consortium whose training runs used the Leonardo and LUMI supercomputers, both backed by the EuroHPC Joint Undertaking, an initiative driven by the European Commission. Checkpoints are saved snapshots of a model's weights at points during training, which let researchers study how capabilities emerge and resume or branch training.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://letsdatascience.com/news/openeurollm-releases-fully-open-prelude-9b-base-model-85366133">OpenEuroLLM Releases Fully Open Prelude 9B Base Model</a></li>

</ul>
</details>

**Discussion**: Commenters broadly welcomed another genuinely fully open LLM, praising the open training and data-prep code and the public observability of training runs, and noting that EuroHPC JU backs the Leonardo and LUMI machines. Skepticism was also voiced: one commenter argued such initiatives have limited overall impact and suspected that access to European funding may be a motivating factor, while others said the symbolic signal matters more than the immediate results and hoped vision models would follow.

**Tags**: `#open-source LLM`, `#Europe`, `#model release`, `#training transparency`, `#Apache 2.0`

---

<a id="item-2"></a>
## [NixOS 26.11 Released, Sparking Debate on Reproducible Linux and AI Safety](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 8.0/10

NixOS 26.11 has been released as the latest version of the Nix-based Linux distribution, and the announcement drew 336 points and 144 comments on Hacker News. The release itself appears to be an incremental yearly version rather than a fundamental redesign. The release reinforces NixOS's position as a leading option for reproducible, immutable Linux systems, a topic of growing interest as developers seek safer environments for AI-assisted tinkering. The discussion also highlights real migrations from traditional distributions such as Ubuntu and Debian toward NixOS. Community discussion focuses on trade-offs including supply-chain trust in nixpkgs, SELinux support, and whether user applications should run inside Flatpak, Podman, or virtual machines. Questions also remain about official hardware-vendor support for NixOS.

hackernews · lostmsu · Dec 3, 19:24 · [Discussion](https://news.ycombinator.com/item?id=50751083)

**Background**: NixOS is a Linux distribution built around the Nix package manager and the Nixpkgs package collection. It uses declarative configuration written in the Nix language to generate complete system profiles, enabling reproducible deployments, atomic upgrades, and system rollbacks. Reproducible builds aim to ensure that the same source code, build environment, and instructions produce identical binaries, which can help detect tampering in distributed binaries.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NixOS">NixOS</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reproducible_builds">Reproducible builds</a></li>
<li><a href="https://nixos.org/">Nix & NixOS | Reproducible builds and deployments</a></li>

</ul>
</details>

**Discussion**: Commenters were largely positive: one called NixOS "the most AI-ready operating system" because built-in rollbacks reduce the risk of AI breaking a system, and a former Ubuntu Core developer said they now use NixOS. Others pushed back, with one user saying they moved to Fedora Kinoite for immutability and SELinux and asking whether NixOS users worry about supply-chain attacks in nixpkgs; another asked about official hardware-vendor support.

**Tags**: `#nixos`, `#linux`, `#package-management`, `#reproducible-builds`, `#operating-systems`

---

<a id="item-3"></a>
## [How Far Behind Are Open-Weight Models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published a blog analysis asking how far open-weight models lag behind closed frontier models, using model comparisons to frame the gap. The piece prompted a large Hacker News discussion about whether benchmark scores, token efficiency, or real-world adequacy best capture that distance. The size of the gap shapes decisions about whether organizations can adopt open-weight models for cost, privacy, and local control instead of relying on closed APIs. It also tests whether open ecosystems can keep pace with well-resourced closed labs and influences how the industry interprets benchmark-driven claims of progress. The debate highlights that raw capability benchmarks can miss token efficiency, inference cost, and whether older models are 'good enough' for guarded production tasks. It also notes that open-weight releases expose learned parameters but not necessarily training data or full source code, so openness is partial.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**Background**: Open-weight models publish their trained parameters so users can download, run, study, or fine-tune them on their own hardware, whereas closed models are typically available only through APIs. LLM benchmarks are used to compare knowledge, reasoning, coding, and agentic capabilities, but scores can saturate, be optimized for, or diverge from real-world user experience.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://hai.stanford.edu/ai-definitions/what-is-an-open-weight-model">What is an Open-Weight Model? - Stanford HAI</a></li>
<li><a href="https://sentryml.com/posts/llm-benchmarks/">LLM Benchmarks Explained: What the Numbers Mean and Miss</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters broadly welcomed the analysis but split on what should be measured: one prominent view asks for more token-efficiency and local-throughput benchmarks rather than raw intelligence scores. Others criticized the 'race' framing, arguing that older models are already adequate for many guarded real-world tasks, while some disputed the lag estimate as closer to 6–7 months and noted Western labs' accelerating performance curves. A further thread emphasized asymmetric information and argued closed labs have also benefited from open-model innovations such as GRPO.

**Tags**: `#open-weight models`, `#LLM benchmarks`, `#AI/ML`, `#model performance`, `#Hacker News discussion`

---

<a id="item-4"></a>
## [Cloudflare Pledges a Fully Post-Quantum Network by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced "Project Quantum Leap," a roadmap committing the company to making its entire network fully post-quantum — covering key exchange and authentication — by 2027. The company already defaults to hybrid post-quantum key agreement on much of its traffic, and the new pledge extends the migration to the remaining pieces of the TLS stack and its certificate ecosystem. As one of the largest reverse proxies and CDNs on the internet, Cloudflare's defaults effectively set the pace for browsers, certificate authorities, and client libraries that must interoperate with it. A firm 2027 deadline turns post-quantum migration from an experimental option into a hard dependency for a large slice of the web. Key agreement is the easier half and is already widely deployed as a hybrid (classical + ML-KEM) so that traffic stays safe if either algorithm falls; the harder half is post-quantum digital signatures for certificates and authentication, which requires coordinated changes across CAs, PKI tooling, and long-lived or embedded clients. The 2027 date is an engineering roadmap rather than a research result, and full coverage ultimately depends on third parties upgrading their own software.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**Background**: Public-key cryptography such as RSA and elliptic-curve cryptography (ECC) underpins TLS/HTTPS, which secures essentially all web traffic. A sufficiently large quantum computer running Shor's algorithm could break both, which is why NIST has standardized a set of post-quantum algorithms designed to resist quantum attacks. TLS uses these primitives in two places — key exchange to establish a session key, and digital signatures to prove a server's identity — and both must be replaced for a connection to be truly quantum-safe.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.qreflector.com/learning/cryptography-today/how-does-tls-use-cryptography.html">How Does TLS Use Cryptography ? | Web Security</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly supportive but pushed back on the framing: several linked Daniel J. Bernstein's critique of NSA/IETF standardization influence and warned that post-quantum algorithms could be weakened by politics as much as by mathematics. Others questioned whether "post-quantum" addresses AI-driven cryptanalysis at all, cited Anthropic findings that some PQC schemes are weaker than assumed, and cautioned that relying on one dominant provider should not become a substitute for keeping decentralization compatible with security.

**Tags**: `#post-quantum-cryptography`, `#cloudflare`, `#security`, `#quantum-computing`, `#tls`

---

<a id="item-5"></a>
## [MiniMax releases M4: a 2.74T-parameter open-weight multimodal MoE model](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax published the technical report for MiniMax-M4 on December 3, an open-weight, natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window. The model is already usable through MiniMax's API, M Plan and paid MiniMax Code plans, but the actual model weights have not yet been published. MiniMax claims that M4 served on Huawei's Ascend 950DT delivers roughly 3x the throughput of Kimi K3.1 running on NVIDIA's GB300 at 100 TPS output per user, which would be a striking proof point for domestic Chinese AI accelerators. If the claim holds up, it strengthens the case that open-weight Chinese models plus domestic silicon can compete on serving cost, not just benchmark scores. The blog reports 1589 tokens-per-second single-chip decode throughput on the Ascend 950DT even though that chip has only about 50% of the GB300's HBM capacity and 13% of its compute, attributing the gap to deep model–system co-design. MiniMax also positions M4 at the front of open models on long-horizon coding and agentic tasks, and says the report details its reinforcement learning work, though independent verification is still pending given that weights are unreleased.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**Background**: Mixture-of-Experts (MoE) is an architecture that routes each token through only a small subset of "expert" subnetworks, so a model can have a huge total parameter count while keeping per-token compute — and serving cost — far lower; M4 activates just 66B of its 2.74T parameters per token. "Natively multimodal" means the model was trained on multiple modalities such as text and images from the start rather than having a vision module bolted on afterward, and "open-weight" means the trained parameters are meant to be downloadable and self-hostable. Huawei's Ascend chips are China's leading domestic alternative to NVIDIA GPUs, and their software and serving efficiency relative to NVIDIA hardware has been a central question for Chinese AI labs facing export restrictions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute ...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/">GitHub - MiniMax-AI/MiniMax-M4 · GitHub</a></li>
<li><a href="https://www.testingcatalog.com/minimax-rolls-out-3t-parameter-m4-model-on-apis-and-code/">MiniMax rolls out 3T-parameter M4 model on APIs and Code</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by the claimed cost efficiency on Huawei chips, with one joking that "Jensen's fears were warranted," while others praised the technical report's breadth and depth, especially its reinforcement-learning coverage. Skepticism centered on benchmark validity: one user said M2 and M3 were heavily overfit to benchmarks and underperformed in real-world coding compared with Kimi K2.7/K3, urging caution. Another user tested the model's reasoning levels via OpenRouter and found outputs good across low through max settings, though token usage did not scale as expected at the xhigh level.

**Tags**: `#AI/ML`, `#LLM`, `#open-weight models`, `#mixture-of-experts`, `#multimodal`, `#AI hardware`

---

<a id="item-6"></a>
## [misa77 claims up to 3x faster decompression than zstd with better ratios](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 8.0/10

A Show HN post introduced misa77, a new LZ-based compressor that claims decompression throughput up to 3x faster than zstd while also achieving better compression ratios on many data shapes. The project targets the write-once, read-many niche, optimizing heavily for single-threaded, in-memory decompression speed rather than for fast encoding. Decompression speed is often the bottleneck in read-heavy systems such as databases, caches, log storage and package distribution, so a codec that improves both ratio and decode throughput could reduce CPU and bandwidth costs at the same time. The discussion also shows a healthy wave of independent codec work (competing Rust implementations, Brotli speedups, ClickHouse testing) pushing back against zstd's long-standing default position. The clear trade-off is compression speed: commenters cite misa77 running at roughly 10 MB/s while zstd -2 compresses around 350 MB/s on lzbench on AMD hardware, meaning it suits archival or distribution workloads far better than write-heavy pipelines. The author frames the design goal as sitting on the Pareto frontier of decompression throughput versus compression ratio, with LZ4 at high effort levels as a reference point.

hackernews · nonadhocproblem · Dec 3, 08:07 · [Discussion](https://news.ycombinator.com/item?id=50742379)

**Background**: Lossless compressors built on LZ (Lempel-Ziv) matching trade CPU time for smaller data, and different codecs sit at different points on the ratio-versus-speed curve. zstd, developed by Yann Collet at Facebook and standardized as RFC 8878, became a widely used default because it offers zlib-level ratios with much faster compression and decompression. In write-once, read-many workloads the data is encoded rarely but decoded constantly, so a codec can afford very slow compression if decoding becomes dramatically faster.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/welcome-to-the-sunny-side/misa77/tree/main">GitHub - welcome-to-the-sunny-side/misa77: Much faster ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Zstd">zstd - Wikipedia</a></li>
<li><a href="https://encode.su/threads/4514-misa77-ridiculously-fast-decompression-at-good-ratios">misa77: ridiculously fast decompression at good ratios</a></li>

</ul>
</details>

**Discussion**: The thread is technically substantive and largely appreciative but quick to probe weaknesses: one commenter is building a competing Rust codec claiming 6x faster decompression than zstd at similar ratio and compression speed, and points squarely at misa77's ~10 MB/s compression as its main drawback. Others share Brotli speedup work, point to the daily TurboBench multiplatform benchmark suite, report real-dataset testing through a ClickHouse pull request, and ask whether misa77 handles billions of sub-200-character messages well using a dictionary.

**Tags**: `#compression`, `#performance`, `#algorithms`, `#zstd`, `#benchmarks`

---

<a id="item-7"></a>
## [Eight Tech Giants Back Accelerated Move to Post-Quantum Cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement strongly supporting U.S. government guidance that urges organizations to adopt the algorithms in NIST's post-quantum cryptography (PQC) standards and to speed up migration as quickly as possible. The statement follows a December 1 NSA cybersecurity advisory telling National Security System operators to inventory cryptographic assets, move to TLS 1.3 with compliant configurations, and prioritize ML-DSA and ML-KEM. A coordinated endorsement from eight of the largest cloud, browser, AI and database vendors is a strong industry-wide signal that PQC migration is moving from research curiosity to procurement and roadmap reality. Because the NSA guidance effectively sidelines 256-bit elliptic curves such as P-256 and Ed25519, anyone maintaining TLS, PKI, code-signing or hardware-security infrastructure now faces concrete deprecation planning rather than open-ended experimentation. Cryptography engineer Filippo Valsorda read the NSA advisory as excluding 256-bit elliptic curves (P-256, Ed25519) entirely, leaving RSA 3072 and P-384 as transitional-only options while ML-DSA and ML-KEM become the actual migration targets; the advisory's first practical step is a cryptographic asset inventory plus TLS 1.3 with compliant cipher configuration. The joint statement itself is a policy and coordination gesture rather than a new technical artifact — no shared library, timeline or implementation was announced.

telegram · zaihuapd · Dec 3, 04:50

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, which could use Shor's algorithm to break the RSA and elliptic-curve cryptography that secures most of today's internet traffic. The concern is not only future decryption but 'harvest now, decrypt later' collection, where encrypted data is stored today to be cracked once a quantum machine exists. NIST finalized its first PQC standards in 2024: FIPS 203 (ML-KEM, derived from CRYSTALS-Kyber) for key establishment and FIPS 204 (ML-DSA, derived from CRYSTALS-Dilithium) for digital signatures, both built on lattice-based mathematics. NIST's IR 8547 lays out the transition away from quantum-vulnerable algorithms, and the NSA's guidance sets an accelerated schedule for national security systems.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ML-DSA">ML-DSA - Wikipedia</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC - NIST Computer Security ...</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#security policy`, `#TLS`, `#NIST standards`, `#industry announcement`

---

<a id="item-8"></a>
## [China's First AI Obscenity Conviction: Alien Chat Developers Face Appeal Trial](https://t.me/zaihuapd/45541) ⭐️ 8.0/10

In September 2025, the Xuhui District People's Court in Shanghai convicted the two main developers and operators of the AI companion chat app Alien Chat of producing obscene materials for profit, handing down sentences of four years and 18 months respectively — the first criminal conviction of AI service providers for obscene content in China. The case is now headed to a second-instance trial, with the court having found that the defendants wrote and modified system prompts to break through the LLM's moral restrictions so the AI could continuously output obscene content. This is a landmark precedent: it establishes that deliberately engineering prompts to bypass a model's safety guardrails can itself be treated as a criminal act, not merely a terms-of-service violation. It signals that Chinese regulators and courts are willing to hold AI application developers personally liable for generated content, a shift that will affect every company building companion, role-play, or character-chat products on top of third-party models. According to the court, Alien Chat had 116,000 registered users and 24,000 paying users, and collected more than 3.63 million yuan in membership fees; sampling of 12,495 chat segments from 150 paying users was used to appraise the obscene content. Subsequent reporting indicates the second-instance ruling slightly adjusted the charge while leaving the prison terms unchanged, and the case sits alongside other prosecutions, such as a Zhejiang court convicting six people for using generative AI to mass-produce obscene images.

telegram · zaihuapd · Dec 3, 10:33

**Background**: Large language models are trained with safety alignment so they refuse requests for harmful or explicit content, and developers typically add system prompts and external guardrails on top of that. "Jailbreaking" is a well-known technique in which carefully crafted prompts push a model into an unrestricted mode and defeat those safeguards — researchers have repeatedly shown that short prompt strategies can bypass the safety mechanisms of mainstream models such as ChatGPT, Claude and Gemini. China's Interim Measures for the Management of Generative AI Services, in force since August 2023, require providers to ensure lawful outputs, but this case is the first to escalate a guardrail bypass into a criminal matter under the offence of producing obscene materials for profit.

<details><summary>References</summary>
<ul>
<li><a href="https://baike.baidu.com/item/AI服务涉黄第一案/67241588">AI服务涉黄第一案 - 百度百科</a></li>
<li><a href="https://news.sina.com.cn/c/2026-12-03/doc-inkavunh8993510.shtml">国内首起AI开发者涉黄获刑案二审宣判，罪名微调、刑期不变|上海市第一...</a></li>
<li><a href="https://juejin.cn/post/7267093057971060788">提示词破解：绕过 ChatGPT 的安全审查本文详细解析了针对大语言模型的... 提示词攻击：绕过 ChatGPT 的安全审查 - 知乎 一个提示攻破所有模型，OpenAI谷歌无一幸免！ - 智源社区 一个提示词攻破所有模型，OpenAI谷歌等无一幸免 - 安全内参 | 决策者...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#legal precedent`, `#LLM safety`, `#content moderation`, `#China tech policy`

---

<a id="item-9"></a>
## [China's MIIT drafts mandatory ethics standard banning humanoid robots from inducing emotional dependency](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

China's Ministry of Industry and Information Technology (MIIT) is soliciting public comment on a draft mandatory national ethics standard for humanoid robots that would prohibit robots from inducing emotional dependency in users and restrict emotional-companionship features. The draft would also require robots to continuously identify themselves as machines while powered on, mandate prior explicit user consent for intimate physical contact, and give users a one-click switch to turn off emotional mode. If finalized as a mandatory (rather than recommended) national standard, these rules would directly constrain product design for AI companion and humanoid robot makers operating in China, forcing changes to interaction design, consent flows and data handling. Because China is one of the largest markets for consumer robots, a binding ethics standard there could become a de facto reference point for regulators elsewhere. The draft spans the full robot lifecycle and covers data privacy, algorithms, human-robot interaction, social equity and accountability, requiring biometric data to be stored encrypted and all data to be irreversibly destroyed when a robot is scrapped. It is still at the public-comment stage, so scope, wording and enforcement mechanisms could change before it takes effect.

telegram · zaihuapd · Dec 3, 13:04

**Background**: A Chinese "mandatory national standard" (强制性国家标准, coded GB) is legally binding, unlike the largely voluntary recommended standards (GB/T) that dominate much of the country's tech sector. Humanoid robots and AI companion products — which use large language models to hold conversations and simulate personality — have raised concerns among researchers and regulators about users, especially children and isolated adults, forming unhealthy emotional attachments to machines. The MIIT draft is an early attempt to write ethics requirements directly into enforceable product rules rather than into non-binding principles.

**Tags**: `#AI regulation`, `#humanoid robotics`, `#AI ethics`, `#data privacy`, `#China tech policy`

---

<a id="item-10"></a>
## [MiniMax Releases Open-Source M3: 1M Context, Native Multimodal, Sparse Attention](https://t.me/zaihuapd/45545) ⭐️ 8.0/10

MiniMax has officially released M3, an open-source model built on a new MiniMax Sparse Attention (MSA) architecture that supports up to a 1M-token context window and natively handles images, video, and desktop operations. The company reports a 59% score on SWE-Bench Pro — above GPT-5.5 and Gemini 3.1 Pro — plus leading results on the multimodal OmniDocBench and the agent benchmark Claw-Eval. M3 is described as China's first open-source model to combine ultra-long context, frontier-level coding, and native multimodality in a single release, which puts an open-weights option directly against closed frontier models. If the benchmark numbers hold up, it would mark a meaningful milestone for Chinese open-source frontier models and lower the cost of long-context, multimodal agent workloads. MSA splits attention into a lightweight Index Branch that scores key-value blocks and selects a Top-k subset, and a Main Branch that runs exact block-sparse attention only over the selected blocks (reportedly 128-token blocks, keeping the top 16 plus forced local and sink blocks). MiniMax claims that at 1M-token context this cuts per-token compute to roughly 1/20 of M2 and speeds decoding by more than 15x, though the release announcement itself offers no independent verification of the benchmark methodology.

telegram · zaihuapd · Dec 3, 13:37

**Background**: Standard transformer attention compares every token against every earlier token, so compute and memory grow quadratically and become prohibitive at very long context. Sparse attention sidesteps this by having each token attend only to a selected subset of previous blocks, trading a small amount of accuracy for large efficiency gains — the same broad idea behind earlier systems like Longformer and DeepSeek's sparse attention work. SWE-Bench Pro measures whether a model can resolve real software engineering issues drawn from repositories, while OmniDocBench targets document understanding such as layout, formula, and table extraction and Claw-Eval tests agentic task performance.

<details><summary>References</summary>
<ul>
<li><a href="https://spoonai.me/posts/2026-06-05-minimax-m3-msa-sparse-attention-1m-context-open-weight-jun1-en">MiniMax M3 Is Here — It Revived the Sparse Attention It... | spoonai</a></li>
<li><a href="https://latenteast.com/insights/minimax-m3-sparse-attention-1m-context">MiniMax M3: Sparse Attention , a 1M Context... | The Latent East</a></li>
<li><a href="https://github.com/opendatalab/OmniDocBench">GitHub - opendatalab/OmniDocBench: [CVPR 2025] A ...</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#MiniMax`, `#open-source`, `#sparse-attention`, `#multimodal`

---