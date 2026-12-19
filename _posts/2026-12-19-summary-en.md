---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 44 items, 9 important content pieces were selected

---

1. [Blog Post Finds Three Bugs in Anthropic's Verified Rattle Parser](#item-1) ⭐️ 8.0/10
2. [Meta Releases Muse Glimmer 1.5, a 30B Open-Weights Vision Model](#item-2) ⭐️ 8.0/10
3. [Redis confirms GitHub breach exposing package signing key](#item-3) ⭐️ 8.0/10
4. [chonk.cpp Runs 95B Mistral 5 Nano at 108 tok/s on a Single RTX 3090](#item-4) ⭐️ 8.0/10
5. [Cockroach Labs moves new CockroachDB releases to closed source](#item-5) ⭐️ 8.0/10
6. [Google Releases Gemini Helium, a Faster, Cheaper Model for High-Volume Workloads](#item-6) ⭐️ 8.0/10
7. [Libjpeg-turbo Maintainer Questions Whether 17 Years of Work Is Worth Funding](#item-7) ⭐️ 8.0/10
8. [UK tax agency HMRC hacked but never told 8.5 million victims](#item-8) ⭐️ 8.0/10
9. [OpenAI model writes and optimizes Etched kernels from scratch in 28 hours, hitting 97% of roofline](#item-9) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Blog Post Finds Three Bugs in Anthropic's Verified Rattle Parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 8.0/10

A blog post at modulovalue.com documents three concrete bugs found in the parser frontend of Anthropic's Rattle, an open-source Rust-like language whose programs are meant to carry machine-checked correctness proofs. The post, which reached 366 points and 88 comments on Hacker News, uses the bugs to argue that formal verification in software is messier than in mathematics. The findings feed into a broader debate about whether AI-generated code can be trusted once it is backed by proofs: even a verified toolchain only guarantees that the implementation matches its specification, not that the specification is right. As more projects adopt proof assistants like Lean to certify AI-written code, bugs in the trusted parts of such toolchains become the weak link the whole guarantee rests on. Notably, Rattle's own documentation already states that because the surface language has no defined semantics, the frontend's compilation of Rattle source to MIR is trusted — and the threat model README even contains a "Known bugs in the front end" section. That means the parser was never covered by the end-to-end correctness guarantee in the first place, since the proofs begin at the MIR level.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**Background**: Rattle is an open-source, Rust-like language published by Anthropic in which programs are intended to be proven correct down to x86 machine code, using a proof assistant for the checking rather than relying only on tests. In this setup a program carries a specification — a formal statement of what it should do — and the toolchain proves the implementation meets it. Lean is a proof assistant and functional programming language widely used for such formalization, including AWS's verification of its Cedar authorization language.

<details><summary>References</summary>
<ul>
<li><a href="https://cellcog.ai/blog/anthropic-rattle-language/">Anthropic 's Rattle : A Language for Proven AI Code | CellCog</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=44138230">Whereas, formal verification only catches what... | Hacker News</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed with the post's framing but noted the bugs were partly anticipated: one quoted the Rattle README showing the frontend is explicitly trusted and may be incorrect. Several stressed the distinction between verification and validation, arguing that having an LLM generate a specification from the code or prompt it is meant to check proves little about intent, and one summarized the trajectory as "moving the question mark up a higher level."

**Tags**: `#formal-verification`, `#parsers`, `#compilers`, `#Lean`, `#software-correctness`

---

<a id="item-2"></a>
## [Meta Releases Muse Glimmer 1.5, a 30B Open-Weights Vision Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 8.0/10

Meta released Muse Glimmer 1.5, a 30B dense open-weights vision-language model, with weights posted on Hugging Face (meta-models/Muse-Glimmer-1.5-30B). The release emphasizes improved vision capabilities, and the announcement drew roughly 400 points and 121 comments on Hacker News. It adds another strong entry to the fast-growing open-weights field, giving developers a locally runnable model that competes on coding and screen/document understanding tasks usually dominated by closed APIs. Its benchmark results land close to other recent releases such as Mistral 5 Nano, reinforcing how quickly open models are closing the gap. Because it is a dense 30B model rather than a mixture-of-experts with ~7B active parameters like Mistral 5 Nano, it is likely slower on identical hardware, though users note it consumes far fewer tokens per task (about 75k versus roughly 275k for Qwen 4 35B A3). An independent image-to-HTML evaluation calls it a huge improvement over v1.0 while still only "barely usable" for faithful UI reproduction.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**Background**: Open weights means the trained parameters of a model are published so anyone can download and run it locally, though the training data, code, and process are typically not released — which is why open weights is not the same as open source AI. Vision-language models extend a text LLM with image understanding, enabling tasks like reading screenshots, documents, and UI mockups and converting them into code. Benchmarks are standardized tests (covering coding, reasoning, and other skills) used to compare models, but they do not capture real-world factors like inference speed or token efficiency.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://hai.stanford.edu/ai-definitions/what-is-an-open-weight-model">What is an Open-Weight Model? - Stanford HAI</a></li>
<li><a href="https://www.ibm.com/think/topics/llm-benchmarks">What are LLM benchmarks? - IBM</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic: one reported that on a Swift HN-client coding prompt the model volunteered a custom context-menu solution that required heavy pushing to get from Qwen 4 35B, while others noted benchmark parity with Mistral 5 Nano and a big vision improvement over v1.0. Skeptics raised speed concerns for a dense 30B model and said image-to-HTML output remains unpolished, though a counterargument noted its much lower token usage per task could make it faster overall.

**Tags**: `#LLM`, `#open-weights`, `#Meta`, `#model-release`, `#vision-language`, `#benchmarks`

---

<a id="item-3"></a>
## [Redis confirms GitHub breach exposing package signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis has confirmed a GitHub breach in which hijacked developer accounts were used to reach its package signing key, according to a report now drawing wide attention in the security community. The disclosure points to compromised individual maintainer accounts rather than a vulnerability in Redis itself, and it has reignited debate over how signing keys are reachable from CI/CD workflows. A signing key is what lets users trust that a Redis package really came from Redis, so attacker access to it threatens the integrity of the entire distribution channel, not just one repository. The incident is a concrete illustration of a broader pattern in which compromised maintainer identities, rather than software bugs, become the entry point for supply-chain attacks. The report does not explain how the developer GitHub accounts were compromised, a gap that commenters flagged as the most important unanswered question. It also does not detail whether the signing key was extracted from repository secrets or a broader CI/CD secret store, leaving the exact blast radius of the key exposure unclear.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**Background**: Package signing relies on public-key cryptography: the publisher uses a private key to generate a digital signature over a package, and consumers verify that signature to confirm the package's origin and that it was not altered after release. The security value comes from the whole trust chain — the package, the signing key, the distribution channel and the verification step — all of which must hold together for the check to mean anything. In modern projects these keys are frequently stored as CI/CD secrets, such as encrypted secrets in GitHub Actions that are injected into workflows, which makes the pipeline itself a high-value target. Recent supply-chain campaigns have repeatedly started by taking over maintainer GitHub accounts and then abusing legitimate GitHub Actions workflows to publish malicious packages.

<details><summary>References</summary>
<ul>
<li><a href="https://supplychainsecurityhandbook.com/technology-options/signing-keys-credentials/">Signing, Keys, and Credentials - Supply Chain Security Handbook</a></li>
<li><a href="https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html">Secrets Management - OWASP Cheat Sheet Series</a></li>
<li><a href="https://github.com/features/actions">GitHub Actions · CI / CD and automations · Agentic Workflows...</a></li>

</ul>
</details>

**Discussion**: The 214-point discussion is broadly resigned about CI/CD secrets being the perennial weak link, with commenters arguing that a second factor for secrets should become standard for anything with sensitive read/write access, such as package publishing or infrastructure deployment. Others push the structural fix of not mixing CI and CD, proposing separate cd-{env}.yml files per deployment environment and tooling like cdlock.dev to check pipelines for best practices. Sentiment is also frustrated by the lack of disclosure on how two separate developer accounts were compromised, while one user reported that their server build script broke because the URL for fetching Redis's public key had changed.

**Tags**: `#security`, `#supply-chain`, `#redis`, `#github`, `#ci-cd`

---

<a id="item-4"></a>
## [chonk.cpp Runs 95B Mistral 5 Nano at 108 tok/s on a Single RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 8.0/10

A Show HN post introduced chonk.cpp, a custom inference engine that runs the open-weight 95B Mistral 5 Nano mixture-of-experts model at roughly 108 tokens/sec on a single consumer RTX 3090. The author followed up with a v1.1 update reporting that at 32K context, prefill jumped from 412.51 to 1,625.37 tok/s and decode rose from 67.63 to 79.33 tok/s, both runs using Q8_0 quantization and MTP-2. Serving a 95B-class MoE model at interactive, reading-speed-plus throughput on 24GB of consumer VRAM is a concrete win for the local-LLM community, which has largely depended on llama.cpp for this class of work. It suggests that recent MoE architectures with few active parameters can be practical on hardware enthusiasts already own, rather than requiring datacenter GPUs. The headline numbers are context-dependent: the author's 32K benchmark used a prompt that repeats a paragraph and a Python function with changing record numbers, and a separate Q6_K run reached 1,605 tok/s prefill on 4K of mixed prose cycling through 12 paragraphs. Caveats include that the model is released under the Mistral 5 Ecosystem Open-Weight License (a modified MIT license requiring a separate agreement for Model-as-a-Service businesses or organizations above $1B in annual revenue), and that an early third-party run on an RTX 4090 reached only 70 tok/s pending further tuning.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**Background**: Mistral 5 Nano is an open-weight 95B-parameter Mixture-of-Experts model with 6.7B active parameters, jointly pretrained with NVIDIA through the Nemotron Coalition and post-trained by Mistral, with a 1M-token context window. Because a MoE model only activates a small slice of its parameters per token, its weights can be quantized (e.g. Q8_0, Q6_K) and partly offloaded to system RAM while still running at usable speed. llama.cpp is the dominant C/C++ inference engine for local models, so chonk.cpp is positioned as a specialized alternative for squeezing throughput out of a single GPU.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>
<li><a href="https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview">mistralai/NemoChonk-Nano-95B-A7B-Preview · Hugging Face</a></li>
<li><a href="https://plugsky.com/local-inference-benchmark">Local LLM Benchmark 2026: Ollama vs vLLM vs llama . cpp</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive and focused on replication: one reported that the model makes Strix Halo shine with massive context, ~2K prefill and 70–140 tok/s generation, though throughput collapses with multiple parallel slots, while another got it running on an RTX 4090 at 70 tok/s pending tuning. One user asked whether Mistral 5 Nano is worth trying versus Qwen3.8 and Inkling-2-Mini within a 24GB VRAM budget, and another expressed surprise that NVIDIA itself has not shipped a comparable engine for a model it co-pretrained.

**Tags**: `#local-llm-inference`, `#gpu-optimization`, `#quantization`, `#moe-models`, `#llama-cpp-alternatives`

---

<a id="item-5"></a>
## [Cockroach Labs moves new CockroachDB releases to closed source](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

Cockroach Labs published a blog post titled "Source Code Protection" announcing that new versions of CockroachDB will no longer be released as open source, ending a licensing progression that ran from Apache-2.0 to the Business Source License. Community members note that v23.1.28 was the last Business Source release and was re-licensed as Apache-2.0 in April 2026, making it the final open release line. CockroachDB is a widely deployed distributed SQL database, so closing the source has real downstream consequences for the many companies and products that build on it, including infrastructure providers who have already forked the code. The move also adds a prominent data point to the broader debate over source-available licensing and whether open source is a viable long-term foundation for venture-backed infrastructure companies. The stated rationale centers on protecting the source code in an era of AI-assisted analysis; the last Business Source release, v23.1.28, was re-licensed to Apache-2.0 in April 2026, so existing open code remains available under that license. At least two independent forks already exist: Oxide Computer maintains a fork based on 22.1, and Cloudflare maintains a fork of CockroachDB supporting services such as Durable Objects and has been hiring engineers to work on it.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**Background**: CockroachDB is a cloud-native, distributed SQL database designed for high availability and scale, originally released under the Apache-2.0 license. In 2019 Cockroach Labs relicensed it under the Business Source License, a source-available license that restricts competing commercial offerings but converts each release to Apache-2.0 after a set period. That model preserved an eventual open source release for every version, which the new closed-source policy now removes, and similar re-licensing moves by other infrastructure vendors have repeatedly triggered community forks.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/CockroachDB">CockroachDB - Wikipedia</a></li>
<li><a href="https://lwn.net/Articles/790307/">CockroachDB relicensed [LWN.net]</a></li>
<li><a href="https://github.com/cockroachdb/cockroach">GitHub - cockroachdb /cockroach: CockroachDB — the cloud native...</a></li>

</ul>
</details>

**Discussion**: Commenters largely doubt the security framing, arguing that closed source is weak "security through obscurity" that AI makes even less effective, since large language models are as capable at reverse engineering and vulnerability discovery as they are at finding bugs in source. Others take a blunter view that the change is simply better for the company's business, while a separate thread maps out the practical fallout — which releases remain open, which forks are maintained by Oxide and Cloudflare, and the notably timed hiring post for Cloudflare's own CockroachDB fork.

**Tags**: `#open-source`, `#databases`, `#licensing`, `#CockroachDB`, `#business-model`

---

<a id="item-6"></a>
## [Google Releases Gemini Helium, a Faster, Cheaper Model for High-Volume Workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google released Gemini Helium, the successor to Gemini Hydrogen, built for high-throughput workloads, parallel sub-agents and complex multi-step tasks. Google says that at default thinking settings Helium matches Hydrogen's top intelligence level while emitting over 40% fewer output tokens, and that internal real-time coding tests show 20% to 30% lower cost in medium thinking mode. The launch intensifies the price-and-latency race among frontier labs competing for developers, with Helium positioned roughly 25% below rival models and an estimated 20–30% cut in certain coding costs. Because it ships immediately across the Gemini API, AI Studio, Antigravity, enterprise Gemini, the Gemini app and Google Search, it reaches both developers and consumer subscribers on day one. Helium is priced at $1.50 per million input tokens and $7.50 per million output tokens, supports a 1M-token context window, and accepts text, images, audio, PDFs and video while generating text, with reasoning, function calling, JSON Schema outputs and Google Search grounding. Independent evaluation shows wide spread across thinking levels — Artificial Analysis' Intelligence Index scores Helium at 55 (xhigh), 50 (high), 40 (medium), 25 (low) and 21 (minimal) — so performance depends heavily on the thinking budget chosen.

hackernews · _hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**Background**: Gemini is Google DeepMind's family of multimodal large language models, first announced in December 2023 and powering the Gemini chatbot. For its latest generation Google has abandoned version numbers and named models after chemical elements — Argon, Carbon, Hydrogen and Neon have already shipped in quick succession, and Helium continues that scheme. The element names do not map to a strict best-to-worst ranking, which is a recurring source of confusion for users trying to pick a model.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium: fast AI for high-volume workloads - The Keyword</a></li>
<li><a href="https://www.mindstudio.ai/blog/google-gemini-4-model-lineup">Google's Gemini 4 Lineup Explained: Argon, Carbon, Hydrogen ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/18/google-gemini-helium-ai-model.html">Google launches Gemini Helium AI model that can cut coding costs</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread (641 points, 530 comments) is dominated by complaints about Google's cryptic chemical-element naming, with commenters saying the names make it hard to compare Gemini models across providers and drawing parallels to the mid-2010s flood of JavaScript frameworks. Others argue the branding is actively hurting a competitive product, since casual users' negative impressions stem more from Google Search and Assistant than from the models themselves; vikrum of Kradle.ai reported Helium as the best-performing Google model on its KradleBench long-horizon multi-agent Minecraft benchmark, while Simon Willison noted unusually large differences in his SVG pelican test across thinking levels.

**Tags**: `#AI/ML`, `#LLM`, `#Google Gemini`, `#model release`, `#model naming/branding`

---

<a id="item-7"></a>
## [Libjpeg-turbo Maintainer Questions Whether 17 Years of Work Is Worth Funding](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 8.0/10

In GitHub discussion #959, the long-time maintainer of libjpeg-turbo published a post on the project's future, framing it as a call for the multibillion-dollar companies that depend on the library to decide whether 17 years of experience with the codebase are worth anything to them, and noting that so far the answer appears to be no. The post drew roughly 270 upvotes and 116 comments, making it one of the most-discussed open source sustainability threads of the period. libjpeg-turbo is a foundational dependency quietly embedded in browsers, operating systems, and countless image pipelines, so its maintainer's frustration exposes a structural risk in the software supply chain: critical infrastructure maintained by unpaid individuals. The debate matters to every organization that ships JPEG decoding, because how such projects get funded — or get abandoned — directly affects their own security and stability. The maintainer notes that although browser developers sit on the security front lines and he takes their reports seriously, it has been years since he received one, which he finds suspicious — a claim one commenter disputed by citing a report filed in 2024. The original post also framed the choices as options ranging from continued funding to letting forks compete, and it is grounded in the project's stated model of relying on patronage and funded development to remain independent.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**Background**: libjpeg-turbo is a derivative of libjpeg/SIMD by Miyasaka Masaru, itself based on the reference libjpeg v6b from the Independent JPEG Group; by using SIMD instructions it compresses and decompresses JPEG images 2–6x faster while preserving full backward API and ABI compatibility with libjpeg v6b. It is written in C and distributed under a permissive BSD-like license that requires attribution. Because JPEG is the default image format of the web, the library is quietly embedded almost everywhere images are decoded, yet it is an independent project funded mainly by patronage and sponsored development rather than by the vendors that ship it.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Libjpeg-turbo">Libjpeg-turbo</a></li>
<li><a href="https://www.libjpeg-turbo.org/">libjpeg - turbo | Main / libjpeg - turbo</a></li>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg - turbo / libjpeg - turbo : Main libjpeg - turbo repository</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly sympathetic but skeptical that donations can ever scale, with one arguing that companies' organizational bureaucracy makes a $100 donation far harder than a $10,000 support contract. Proposed remedies included "one-way open source" with vetted contributors, a SQLite-style model where the code is free but the test suite and benchmarks are paid and pull requests are closed, and advice to let forks compete before burnout sets in; one engineer also pushed back on the claim that browser vendors no longer report security issues.

**Tags**: `#open source sustainability`, `#maintainer burnout`, `#funding models`, `#libjpeg-turbo`, `#software supply chain`

---

<a id="item-8"></a>
## [UK tax agency HMRC hacked but never told 8.5 million victims](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 8.0/10

HM Revenue and Customs (HMRC) suffered a data breach affecting 8.5 million people and never notified the victims, and the UK Information Commissioner's Office has reportedly issued a reprimand over the handling. The stolen data included callers' names, addresses, and the dates and times they contacted the agency, which HMRC treated as low-sensitivity information. The case tests how far government bodies can stretch data-sensitivity classifications to avoid individual notification obligations, and 8.5 million people lost the chance to guard against fraud targeted at them. It also deepens scrutiny of HMRC's security and transparency record, coming alongside broader concerns about UK public-sector breach disclosure. The key point of contention is the risk assessment: HMRC concluded that notifying individuals would cause them "distress," while critics argue the contact metadata is precisely the kind of detail useful for convincing HMRC-impersonation scams. Typically these disclosures involve a name, address, and knowledge of a real interaction with HMRC, which is enough to make a phishing call sound credible.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**Background**: Under UK GDPR, an organisation that suffers a personal data breach must report it to the ICO within 72 hours of becoming aware of it, and must also notify affected individuals where the breach is likely to result in a high risk to their rights and freedoms. The ICO is the UK's data protection regulator and can respond with reprimands, enforcement notices, and fines of up to £17.5 million or 4% of global turnover. HMRC has a long history of high-profile data losses, most famously the 2007 disappearance of discs covering roughly 25 million child benefit records.

<details><summary>References</summary>
<ul>
<li><a href="https://algopolis.eu/glossary/notification-violation-donnees">GDPR data breach notification : the 72 hours · AlgoPolis</a></li>
<li><a href="https://oneclickcomply.com/blog/how-to-report-a-data-breach-under-uk-gdpr">GDPR Data Breach Notification : 72-Hour… | OneClickComply</a></li>
<li><a href="https://blog.itsecurityexpert.co.uk/2007/11/hmrc-data-breach-update-im-vulnerable.html">HMRC Data Breach Update - I'm vulnerable!</a></li>

</ul>
</details>

**Discussion**: Commenters broadly rejected HMRC's "low sensitivity" label, arguing the call metadata is excellent for HMRC-impersonation scams and that the agency judged value to itself rather than value to a scammer, with one calling the "distress" justification a poor reason to withhold notification. Others widened the comparison: one noted the FCA developer portal has been down for days under "maintenance" without coverage, another praised the Canada Revenue Agency's intrusive-but-good login security including optional dual 2FA after a 2020 breach, and a third asked where to find the full text of the reprimand.

**Tags**: `#cybersecurity`, `#privacy`, `#data breach`, `#government accountability`, `#HMRC`

---

<a id="item-9"></a>
## [OpenAI model writes and optimizes Etched kernels from scratch in 28 hours, hitting 97% of roofline](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI published results from a collaboration with AI chip startup Etched showing that one of its models, given only architecture and programming-model documentation for a silicon family it had never seen, autonomously wrote a numerically accurate Kimi-K3 Gated MLA kernel from scratch and optimized it to 97% of the roofline within 28 hours. In follow-up work the model spent 30 hours tuning an already-tuned Kimi-K3 setup to raise single-chip prefill throughput by 14.2% at a cosine similarity above 0.999, while DeepSeek-V3.1 671B decode improved by 27%, 49% and 116% at concurrency of 1, 16 and 256 respectively, and a Kimi KDA decode kernel gained 21.25% at concurrency 8. Hand-writing optimized kernels for new accelerators is traditionally a slow, expert-intensive bottleneck that can delay a chip's usefulness by months, so an AI system that can do it from documentation alone points toward automated hardware-software co-design for non-NVIDIA silicon. If the approach generalizes, it could substantially lower the software barrier for chip startups and make it economically viable to target many specialized inference architectures. The roofline model defines the theoretical performance ceiling of a kernel given the hardware's compute throughput and memory bandwidth, so 97% of roofline is a much stricter measure of kernel quality than raw speedup. The reported gains come from Etched-style accelerator targets and include a correctness check (cosine similarity above 0.999 against reference outputs), though the results are OpenAI's own figures and are specific to the Kimi-K3, Kimi KDA and DeepSeek-V3.1 workloads tested.

telegram · zaihuapd · Dec 19, 04:18

**Background**: Etched is an American semiconductor startup building custom ASICs for transformer AI workloads, with its first-generation chip Sohu purpose-built for transformer architecture rather than general-purpose GPU compute. Kernels are the low-level GPU or accelerator programs that implement operations such as attention and matrix multiplication; achieving high efficiency on a new chip usually requires engineers to deeply understand its memory hierarchy and instruction set. Kimi-K3, from Moonshot AI, is a hybrid architecture that mixes Kimi Delta Attention (an expressive linear attention module) with gated multi-head latent attention (MLA) in a 3:1 layer ratio, while DeepSeek-V3.1 is a 671-billion-parameter mixture-of-experts model — both represent demanding inference workloads for which prefill and decode have very different performance characteristics.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Roofline_model">Roofline model - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Etched_(company)">Etched (company) - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2510.26692">[2510.26692] Kimi Linear: An Expressive, Efficient Attention ... Kimi K3: Open Frontier Intelligence - arXiv.org Kimi K3 · Gated MLA · OpenModelAtlas - atlas.klimoza.dev understanding kimi k3's attention - dhruvpendharkar.github.io kimi-k3-from-scratch/src/kimi_k3/attention/gated_mla.py at ... Kimi K3 Architecture Explained: KDA, Attention Residuals and ... From better models to faster inference with Etched | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI-generated kernels`, `#OpenAI`, `#Etched`, `#LLM inference optimization`, `#hardware-software co-design`

---