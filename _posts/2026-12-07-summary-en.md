---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 35 items, 8 important content pieces were selected

---

1. [Anonymous Lean-verified proof claims to solve resolution of singularities](#item-1) ⭐️ 9.0/10
2. [China's Tianwen-2 Completes First Sampling of Asteroid 2016 HO3](#item-2) ⭐️ 9.0/10
3. [DeepMind open-sources Formal Papers: Lean 4 formalizations of ~28,000 math and CS papers](#item-3) ⭐️ 9.0/10
4. [Tencent's open Hy4 and HyProver solve 65 of 140 open math problems](#item-4) ⭐️ 8.0/10
5. [NSA Weighs Security Clearance Rules for AI Cryptography Research](#item-5) ⭐️ 8.0/10
6. [Blog argues local open-weight models are now 'good enough,' sparking a 453-comment HN debate](#item-6) ⭐️ 8.0/10
7. [MiniMax M4 tops domestic model rankings with 2.74T params and 1M-token context](#item-7) ⭐️ 8.0/10
8. [pnpm Path Traversal Flaw Scores CVSS 10.0, Enables Git Hook Hijacking](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anonymous Lean-verified proof claims to solve resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 9.0/10

An anonymous author has posted a Lean-formally-verified proof claiming to resolve the resolution of singularities problem in algebraic geometry, hosted on a page at the Institute for Advanced Study's math site. The result, if valid, settles a question that has stayed open in full generality for roughly 60 years since Heisuke Hironaka's Fields Medal-winning work on the characteristic-zero case. Resolution of singularities is a foundational tool in algebraic geometry, so a full general proof would be a major breakthrough in its own right. What makes the story bigger is the provenance: a formally verified result produced anonymously, possibly outside major corporate or academic AI labs, would raise pointed questions about who now has the compute and capability to make such discoveries. The work is presented as a Lean formalization, meaning the proof has been machine-checked against Lean's kernel, though the underlying mathematical ideas and the correctness of the formal statements still need human review. Details of the author's identity, the exact statement proven, and how the formalization was produced have not been publicly confirmed.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**Background**: Resolution of singularities asks whether every algebraic variety — a geometric object defined by polynomial equations, which may have sharp corners, self-intersections or other bad points — can be replaced by a smooth variety via a well-behaved (proper birational) map. Heisuke Hironaka proved this in 1964 for varieties over fields of characteristic zero, earning a Fields Medal, but the positive-characteristic case has remained open. Lean is an open-source proof assistant in which theorems are stated in a formal language and checked step by step by a small trusted kernel, and it has become the standard interface for AI systems that generate mathematical proofs, including DeepMind's AlphaProof.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Resolution_of_singularities">Resolution of singularities - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://mathworld.wolfram.com/ResolutionofSingularities.html">Resolution of Singularities -- from Wolfram MathWorld</a></li>

</ul>
</details>

**Discussion**: Commenters treated the result as potentially groundbreaking, with one noting that Hironaka won a Fields Medal for only a restricted version of the problem and that it has stayed open for 60 years. Several focused on the anonymity, arguing that if the proof came from someone outside a major lab it may be the bigger story given the likely millions of dollars in inference cost, while others linked the Lean Zulip discussion thread and speculated about Satoshi-style implications and whether similar acceleration could be repeated in fields like medicine.

**Tags**: `#algebraic-geometry`, `#formal-verification`, `#Lean`, `#AI-for-math`, `#research-breakthrough`

---

<a id="item-2"></a>
## [China's Tianwen-2 Completes First Sampling of Asteroid 2016 HO3](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 9.0/10

On December 5, 2026, China's Tianwen-2 probe carried out its first sampling of asteroid 2016 HO3, autonomously aligning with the sampling zone from 30 meters above the surface, descending vertically, touching down at 11:59, and then lifting off successfully with samples. The China National Space Administration confirmed that asteroid material had been successfully acquired. 2016 HO3 is the smallest body ever targeted for sampling, so the success demonstrates China's capability in weak-gravity touch-and-go sampling, autonomous targeting and precise descent control — technologies that are essential for future asteroid resource assessment and planetary-defense missions. A successful sample return in 2027 would make China only the second country after Japan to bring asteroid material back to Earth. The target is an elongated object roughly 27.4 meters in diameter that rotates once every 28 minutes, making descent and contact timing extremely tight; Tianwen-2 has been gathering high-resolution imagery, spectra and thermal-radiation data since rendezvousing with it on July 1, 2026, and will attempt further sampling and science observations before departing in April 2027. The sample capsule is expected back on Earth around November 2027, after which the main spacecraft will continue on to the main-belt comet 311P.

telegram · zaihuapd · Dec 6, 07:39

**Background**: Asteroid 2016 HO3, formally numbered 469219 and named Kamoʻoalewa, was discovered in April 2016 by the Pan-STARRS 1 telescope in Hawaii and is regarded as the most stable quasi-satellite of Earth known — it orbits the Sun on a path that keeps it looping around our planet for decades. Tianwen-2, China's first asteroid sampling and return mission, was launched on May 29, 2025, and reached the asteroid in mid-2026. Unlike Japan's Hayabusa2, which used a projectile to blast material loose, this mission's sampling device is designed to work on a body with almost no gravity.

<details><summary>References</summary>
<ul>
<li><a href="https://zh.wikipedia.org/zh-hans/2016_HO3">振荡天星 - 维基百科，自由的百科全书</a></li>
<li><a href="https://en.wikipedia.org/wiki/469219_Kamoʻoalewa">469219 Kamoʻoalewa - Wikipedia</a></li>
<li><a href="https://www.ithome.com/1/037/487.htm">我国 天 问 二 号 探测器首次成功开展小行星 采 样 ，2027...</a></li>

</ul>
</details>

**Tags**: `#space exploration`, `#Tianwen-2`, `#asteroid sampling`, `#sample return`, `#China space program`

---

<a id="item-3"></a>
## [DeepMind open-sources Formal Papers: Lean 4 formalizations of ~28,000 math and CS papers](https://github.com/google-deepmind/formal-papers) ⭐️ 9.0/10

Google DeepMind released Formal Papers on GitHub, an open-source collection of AI-generated, Lean 4 kernel-checked formalizations of roughly 28,000 mathematics and computer science papers spread across 43 repositories, with an initial version built on the shared PaperLib library. Notably, 1,109 of those papers are flagged as having key claims that were potentially disproven, and DeepMind cautions that some of these flags are likely errors where the formal statement diverges from the original paper. This is one of the largest publicly released corpora of machine-checked mathematics, and if even a fraction of the flagged results hold up, it would show that AI-driven formalization can serve as an automated error-detection layer over the research literature. It also gives the Lean and AI-for-mathematics communities a large, reusable body of formal statements to build proof-automation research on. The formalizations sit on PaperLib, a shared library of reusable definitions and theorems layered on top of Mathlib, TauCeti, cslib and cslib-frontier, and the README explicitly states the content was AI-generated and warns readers to expect mistakes. It also documents the use of "megatheorems" — axioms whose statements are visible but which remain unproved because the necessary supporting theory is missing — so a kernel check of the surrounding development does not by itself guarantee the original claims are correct.

telegram · zaihuapd · Dec 7, 00:19

**Background**: Lean 4 is an open-source proof assistant and functional programming language based on dependent type theory (the calculus of constructions with inductive types), developed with support from the nonprofit Lean FRO; it is used both for formalizing mathematics and for software and hardware verification. Formal verification means encoding a statement and its proof in a form a machine can check step by step, so any accepted proof is guaranteed correct relative to the assumptions — unlike ordinary peer review, which is informal. Mathlib is Lean's large community-maintained library of mathematics, and projects like this one build on it to translate paper-level results into checkable code.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google-deepmind/formal-papers: Open collection of ...</a></li>
<li><a href="https://www.explainx.ai/blog/google-deepmind-formal-papers-paperlib-lean-december-2026">DeepMind formal-papers: Open Lean 4 Formalizations | explainx ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>

</ul>
</details>

**Tags**: `#Lean 4`, `#formal verification`, `#DeepMind`, `#AI for mathematics`, `#open source`

---

<a id="item-4"></a>
## [Tencent's open Hy4 and HyProver solve 65 of 140 open math problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent reported that its open-source Hy4 model (800B total parameters, 50B active) directly solved 52 of 140 open mathematical benchmark problems, and that pairing Hy4 with its multi-agent theorem-proving system HyProver raised the total to 65. Tencent says HyProver fully resolved several well-known open problems, including Shing-Tung Yau's circle action conjecture and the five-dimensional Petty equilateral point conjecture, with proofs checked by mathematicians. The result suggests that openly released models far smaller than the frontier systems they are compared against can still produce genuinely new mathematical output, which would broaden who can run AI-assisted research. It also fuels the debate over whether such progress reflects model reasoning or simply large token budgets driving Lean-based trial and error. The 65 figure is a combined total — 52 solved by the standalone Hy4 model and 13 more only when it is paired with HyProver — which caused some confusion in early discussion. Community testing also suggests Hy4-Flash is comparatively strong at Lean formalization, scoring 32% on a 74-question subset of the AutoFormBench benchmark, well behind Astra 6.2 at 74% but ahead of several other models tested.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**Background**: Lean is an interactive proof assistant whose dependent type system lets mathematicians write proofs that a machine can mechanically check, and its community library Mathlib is the largest collection of formally verified mathematics. Because a Lean proof is either accepted or rejected by the compiler, AI systems can use it as an automatic feedback signal, generating candidate proofs and retrying until one verifies. Benchmarks built from open (previously unsolved) problems are considered a harder test than contests like IMO, since there is no known answer to memorize and progress requires search, proof construction, and error correction.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50784883">Tencent solves 65 unsolved math problems with... | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://thehype.news/tencent-hyra-research-agent/">Tencent Hyra 2.0: The AI Research Agent That Builds Tools</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed that a model scoring only 35 on the Artificial Analysis Intelligence Index, and far smaller than the systems it is compared to, found interesting results, with some betting that the newest local Qwen models could do similar work given the right harness. Others were skeptical: one argued the real star is Lean, since the models essentially run a trial-and-error feedback loop limited mainly by time and tokens, and another questioned whether open-source models are capable enough to solve open math problems at all.

**Tags**: `#AI-for-mathematics`, `#open-source-LLMs`, `#theorem-proving`, `#Lean`, `#benchmarks`

---

<a id="item-5"></a>
## [NSA Weighs Security Clearance Rules for AI Cryptography Research](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

Reuters reported that the U.S. National Security Agency is weighing restrictions on AI-powered cryptography research, including requiring researchers to obtain security clearances and giving the NSA priority access to major code-breaking findings. Google, OpenAI, and Anthropic have reportedly paused such work at the NSA's request. This would put the U.S. government directly in the path of frontier AI labs' encryption research, potentially shaping which code-breaking results are published and who can work on them. Because strong encryption underpins privacy and digital security, the move could affect researchers, technology companies, and everyday users far beyond the labs involved. According to the report, a security-clearance requirement would be the tightest U.S. cryptography restriction since the 1990s, though no formal rule has been announced and the legal basis is unclear. OpenAI and Anthropic argued that slowing legitimate research would not prevent foreign adversaries from making similar discoveries.

hackernews · m-hodges · Dec 6, 20:29 · [Discussion](https://news.ycombinator.com/item?id=50787397)

**Background**: For decades, cryptography has been treated as a national-security matter: during the 1990s "Crypto Wars," U.S. export controls classified encryption products as munitions and restricted their overseas distribution. The NSA is the U.S. signals-intelligence agency, so advances in AI-assisted cryptanalysis—using machine learning to find weaknesses in ciphers—are directly relevant to its mission. Modern AI research can also help design or test encryption schemes, which is why frontier labs' work attracts government attention.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Crypto_Wars">Crypto Wars - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Export_of_cryptography_from_the_United_States">Export of cryptography from the United States - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Side-channel_attack">Side - channel attack - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters drew parallels to the 1990s encryption bans while questioning the NSA's legal authority to restrict domestic research, with several arguing the move reflects government overreach or an attempt to pick winners among powerful companies. Some speculated that the NSA may already know of serious classical weaknesses in widely used cryptography or is reacting to rapid AI progress, while one commenter said encryption may simply be nearing its end.

**Tags**: `#cryptography`, `#AI policy`, `#surveillance`, `#security`, `#privacy`

---

<a id="item-6"></a>
## [Blog argues local open-weight models are now 'good enough,' sparking a 453-comment HN debate](https://www.potluria.com/blog/local-models-are-good-enough-now) ⭐️ 8.0/10

A blog post on potluria.com titled "Local models are good enough now" argues that open-weight large language models running on local hardware have crossed the practical threshold for everyday use, pointing to models such as Qwen3.8-27B as the turning point. The post hit the front page of Hacker News with 573 points and 453 comments, where practitioners compared notes on which models actually qualify and how to measure that. The question of whether a locally hosted model is now sufficient directly affects build-vs-buy decisions for teams weighing cloud API costs, data-residency requirements, and vendor lock-in. Because the debate centers on how to define and verify "good enough" rather than on raw benchmark bragging rights, it offers practical guidance for anyone deciding whether to move workloads off proprietary frontier APIs. Commenters pushed back on the framing: one noted that Qwen3.8-27B is impressive for its size but in their experience only roughly trades blows with a small cloud model like Haiku, and warned that the author's experience is "not normal." Others suggested that the real answer is task-specific — build your own benchmark or integration test, and if a given harness plus model reliably passes it, that is a valid definition of good enough; several compared open-weight models against Opus 4.5 using Epoch AI's ECI (Epoch Capabilities Index) scores.

hackernews · potluri · Dec 6, 12:32 · [Discussion](https://news.ycombinator.com/item?id=50783316)

**Background**: Open-weight models are released as downloadable trained parameters (weights) that anyone can run or fine-tune, in contrast to fully open-source models that also ship code and often training data, and to proprietary models accessible only through an API. Running such a model locally typically means using inference tools like Ollama or LM Studio on consumer GPUs, so capability claims are tangled up with hardware requirements such as VRAM and memory bandwidth. Evaluating them is also awkward: public leaderboards rarely reflect a specific user's workload, which is why practitioners increasingly write their own evals or use aggregate indices like the ECI to compare models across capability tiers.

<details><summary>References</summary>
<ul>
<li><a href="https://promptengineering.org/llm-open-source-vs-open-weights-vs-restricted-weights/">Openness in Language Models : Open Source vs Open Weights vs ...</a></li>
<li><a href="https://github.com/kaushall13/local-llm-benchmark">GitHub - kaushall13/local-llm-benchmark: Efficient ...</a></li>
<li><a href="https://bpcs.com/blog/measuring-the-performance-of-local-models">Measuring the performance of local models - Blueprint ...</a></li>

</ul>
</details>

**Discussion**: Sentiment was skeptical but substantive: several commenters welcomed the progress while cautioning that individual success stories overstate typical results, and one pointed out the recurring nature of the narrative by linking a nearly identical "running local models is good now" thread from six months earlier that had crowned Gemma 4 26B A4B as the turning point. The strongest counterargument was economic — with GPU and RAM prices overheated, local deployment only pays back after substantial daily usage over years, making it primarily a privacy/control play rather than a cost-saving one.

**Tags**: `#local-llm`, `#open-weight-models`, `#llm-evaluation`, `#ai-infrastructure`, `#hackernews-discussion`

---

<a id="item-7"></a>
## [MiniMax M4 tops domestic model rankings with 2.74T params and 1M-token context](https://t.me/zaihuapd/45601) ⭐️ 8.0/10

On December 3, MiniMax published a technical report for M4, a natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters that activates 660 billion parameters per token and supports a 1-million-token context window. The company claims leading open-model performance on long-horizon coding and agent tasks, and reports 1,589 tokens-per-second single-chip decoding throughput (100 tps per user) on Huawei's Ascend 950DT, although the model weights have not yet been released. M4 pushes the scale of Chinese open-weight-class flagship models to a new level while staking a claim on long-context, agentic and coding workloads that are increasingly the main battleground for frontier LLMs. Its emphasis on strong Ascend inference numbers also matters as a data point for whether domestic AI chips can serve very large MoE models competitively against Nvidia hardware. The model is a sparse MoE design in which only about 66 billion of the 2.74 trillion parameters are active per token, which keeps inference cost far below what the raw parameter count suggests. Since the weights are not yet published, the benchmark and throughput claims cannot be independently verified, and the 1,589 tps figure refers to single-chip decoding rather than full-scale serving.

telegram · zaihuapd · Dec 6, 12:31

**Background**: Mixture-of-Experts (MoE) models split the network into many specialized sub-networks ('experts') and route each token through only a small subset, so total parameter count can grow enormously while per-token compute stays modest; DeepSeek and Qwen models popularized this approach. A context window counts how many tokens a model can read at once, so a 1-million-token window allows handling entire code repositories or long document sets. Huawei's Ascend 950DT is a China-designed AI chip aimed at inference, with features like self-developed HBM and native FP8/FP4 support, and it is widely seen as the main domestic alternative to Nvidia accelerators.

<details><summary>References</summary>
<ul>
<li><a href="https://ip.net.coffee/ai/news/20261204a.html">MiniMax M 4 技 术 报 告 ：2.74 万亿参数，每个 token 只调动 660 亿</a></li>
<li><a href="http://sh.people.com.cn/n2/2026/1204/c134768-41770350.html">国产大 模 型再迎新进展 MiniMax M 4 发布</a></li>
<li><a href="https://news.mydrivers.com/1/1170/1170433.htm">DeepSeek交出国产 芯 片 最需要的命脉！ 华 为 昇 腾 950 DT ... | 快科技</a></li>

</ul>
</details>

**Tags**: `#MiniMax M4`, `#MoE`, `#multimodal LLM`, `#long context`, `#Ascend`

---

<a id="item-8"></a>
## [pnpm Path Traversal Flaw Scores CVSS 10.0, Enables Git Hook Hijacking](https://www.rapid7.com/db/vulnerabilities/cve-2026-145650/) ⭐️ 8.0/10

Rapid7's vulnerability database added CVE-2026-145650 on December 6, disclosing a path traversal flaw in pnpm versions 12.0.0 through 12.9.x (fixed in 12.10.0) that carries a maximum CVSS score of 10.0. When enable-global-virtual-store is turned on, a malicious dependency can use a crafted version string to write files outside the virtual store directory and overwrite git hooks, achieving code execution. pnpm is one of the most widely used JavaScript package managers, so a maximum-severity flaw that turns an ordinary install into arbitrary file writes is a serious supply-chain risk for any project or CI pipeline pinned to an affected version. Because the payload arrives through a published package rather than a direct attack, developers may be compromised simply by running a routine install. Exploitation requires pnpm 12.10.0 or earlier running the Rust-based pnpm v12 install path with enable-global-virtual-store set to true, and the attack needs a fresh or resolving install that pulls in an attacker-published tarball or git dependency whose manifest version string is not validated when building the store directory path. Upgrading to pnpm 12.10.0 closes the issue; the CVE appeared alongside a public proof-of-concept, so patching promptly is advisable.

telegram · zaihuapd · Dec 7, 06:48

**Background**: pnpm stores dependencies in a content-addressable store and links them into a per-project node_modules; the newer global virtual store feature shares a single virtual store across projects so installs reuse the same resolved packages instead of duplicating them. A path traversal bug means a value controlled by an attacker (here, a package's version string) is concatenated into a filesystem path without sanitization, letting writes escape the intended directory. Git hooks are scripts Git runs automatically at events such as commit or checkout, so overwriting them gives an attacker code execution the next time a developer runs a normal git command in that repository.

<details><summary>References</summary>
<ul>
<li><a href="https://safeguard.sh/resources/blog/pnpm-cve-2026-145650-path-traversal-global-virtual-store">pnpm CVE-2026-145650: path traversal, exposure check and fix</a></li>
<li><a href="https://cve.now/CVE-2026-145650">CVE-2026-145650: pnpm path traversal in global virtual store</a></li>
<li><a href="https://securityonline.info/cve-2026-145650-pnpm-path-traversal-vulnerability/">CVE-2026-145650: pnpm Path Traversal PoC Exploit Released</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#pnpm`, `#supply-chain`, `#path-traversal`

---