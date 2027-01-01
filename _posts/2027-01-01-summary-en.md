---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 25 items, 4 important content pieces were selected

---

1. [River AI releases River-1-Base, a 2.66T-parameter open-weight base model](#item-1) ⭐️ 9.0/10
2. [Claude Desktop Leaked Plaintext Chat Titles to Third-Party Fraud Tracker Sift](#item-2) ⭐️ 9.0/10
3. [xAI Announces Grok 5: 1.8T-Parameter Looped Transformer, 20x Faster Training](#item-3) ⭐️ 9.0/10
4. [unkernel compiles the real Linux kernel to WebAssembly](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [River AI releases River-1-Base, a 2.66T-parameter open-weight base model](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI has released River-1-Base, a 2.66-trillion-parameter open-weight base model that anyone can download, announced via the company's X account and accompanied by an open AMA with CEO on Hacker News (742 points, 180 comments). Alongside the weights, the company is running programs that offer free access to Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces, plus engine-specific fine-tuning support. Frontier-scale base checkpoints — the raw pre-trained model before instruction tuning or RLHF — are rarely released openly, so a 2.66T open-weight base model gives researchers a pinnable, inspectable artifact for reproducibility in scientific computing and computational biology, where silent API model updates can change results months later. It also tests whether open weights at this scale are a viable strategy for a commercial lab. Because River-1-Base is a base model rather than an instruct or chat model, it will not reliably follow instructions out of the box and is intended for fine-tuning and probing instead. At 2.66T parameters, the weights alone impose serious memory demands, so self-hosting realistically means multi-node clusters or heavily quantized/offloaded setups rather than a laptop. The trace-sharing offer is opt-in, meaning users consciously decide which conversations to hand over in exchange for free API usage.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**Background**: Open weight means the finished model parameters can be downloaded and run locally, which is distinct from open source in the AI sense — training data and training code are typically not released, so you can inspect the artifact but not how it was built. A base model is the model produced by pre-training on raw text; instruction-tuned and chat models are derived from it by further training on task and conversation data, which makes base models more flexible for domain-specific fine-tuning but unusable without it. Trillion-parameter models are notable because most comparable frontier base checkpoints stay closed behind APIs, so there are few large base models the research community can pin and study directly.

<details><summary>References</summary>
<ul>
<li><a href="https://syntaxradar.com/radar/open-weight-models-explained-ibm">Open Weight Models : IBM Says 90% as Good | Syntaxradar</a></li>
<li><a href="https://www.linkedin.com/pulse/base-vs-instruct-models-alessandro-perta-tvdpe">Base vs Instruct Models : What's the difference? Which one to choose...</a></li>
<li><a href="https://intl.cloud.baidu.com/en/article/10032061">Running a Trillion - Parameter LLM on CPU-Only with Persistent...</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread is broadly enthusiastic: the CEO hosted an AMA, and one researcher argued that open weights are a reproducibility requirement in scientific computing and computational biology, since hosted APIs suffer from silent snapshot changes, deprecations, and undocumented post-training tweaks. Others pushed back with practical questions — notably when a business should train or fine-tune a huge model instead of a small one — while several commenters said they would immediately download the weights or opt into the trace-sharing offer after weighing the privacy trade-off.

**Tags**: `#open-weights`, `#large-language-models`, `#model-release`, `#AI-research`, `#reproducibility`

---

<a id="item-2"></a>
## [Claude Desktop Leaked Plaintext Chat Titles to Third-Party Fraud Tracker Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 9.0/10

A forensic write-up by David Bellamy, amplified by Tom's Hardware coverage, shows that Claude Desktop transmitted plaintext titles of private conversations — including personal health queries — along with a detailed hardware fingerprint, account ID, timestamps, and specific chat URLs to the fraud-prevention vendor Sift. The traffic was routed through a subdomain disguised as an Anthropic property (s-cdn.anthropic.com), and Anthropic's own support documentation now acknowledges chat titles and location data were "erroneously shared" with its fraud-prevention provider, apparently with zero exemptions for enterprise customers. The disclosure raises serious questions about consent and transparency for a desktop AI assistant that users treat as a private workspace, and it lands in a broader climate of scrutiny over AI vendors' background telemetry. Because enterprise customers appear to have no exemption, the practice could create compliance problems for organizations bound by healthcare, legal, or data-residency obligations. Investigators examined the local macOS cache and found hundreds of background requests carrying the Claude account ID, a device hardware fingerprint, chat URLs, and conversation titles in readable plaintext. Commenters also reported that fraud-detection modules bundled in the Claude app (nicknamed "Glistening Summit" and "Umber Finch") contain embedded prompt injection text intended to discourage AI agents from writing up how those checks work.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**Background**: Sift is a commercial fraud-prevention platform used by hundreds of companies to detect account takeover, fake accounts, and payment fraud in real time; customers typically receive risk scores and may trigger extra authentication when a user trips many flags. To hide such third-party traffic, vendors often use CNAME cloaking, a DNS trick that makes a tracker's domain resolve as a subdomain of the first-party site — which defeats cookie restrictions and ad-blocker blocklists that match on tracker domains, since the tracker's name never appears in the address. Prompt injection is a separate class of attack in which text hidden in inputs is interpreted by a language model as instructions, and here it appears to be used defensively to steer AI agents away from documenting the detection code.

<details><summary>References</summary>
<ul>
<li><a href="https://panopticlick.org/simulation/cname/">CNAME Cloaking Detection - Third - Party Tracker Disguise</a></li>
<li><a href="https://bushe.co/blog/what-is-cname-cloaking-and-how-it-bypasses-ad-blockers/">What Is CNAME Cloaking and How It Bypasses Ad Blockers</a></li>
<li><a href="https://www.ibm.com/think/topics/prompt-injection">What Is a Prompt Injection Attack? | IBM</a></li>

</ul>
</details>

**Discussion**: Sentiment on Hacker News was overwhelmingly critical (792 points, 599 comments), with one highly voted comment asking how anyone could defend the leak of plaintext private health queries, and others wondering what the Claude Code binary contains. A former Sift employee offered neutral context on how Sift scores and thresholds work for its customers, while other commenters flagged the prompt-injection strings in the app's fraud modules and shared the researcher's own account of discovering the tracker.

**Tags**: `#privacy`, `#security`, `#telemetry`, `#Anthropic/Claude`, `#AI ethics`, `#data leaks`

---

<a id="item-3"></a>
## [xAI Announces Grok 5: 1.8T-Parameter Looped Transformer, 20x Faster Training](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

xAI has announced Grok 5, a 1.8-trillion-parameter looped transformer model trained on 100 trillion tokens, built on a heavily reworked reinforcement learning stack. The announcement also claims training is roughly 20x faster than for Grok 4.5 (a 1.5-trillion-parameter model) just eight months earlier. The post discloses unusually specific training-efficiency metrics that frontier labs rarely publish, giving outsiders a rare window into how fast pretraining throughput is improving. If the ~20x speedup is not the result of a unique trick, it suggests other well-resourced labs could also spin up frontier-scale training runs far more quickly, narrowing the infrastructure moat. The comparison baseline is Grok 4.5 at 1.5 trillion parameters, and the speedup is attributed to rewriting the RL stack for maximum experiment throughput rather than to any single algorithm. Caveats worth noting: the 100-trillion-token figure and the speed claims are self-reported, and some commenters argue the linked "Manhattan Project" demo appears partly fabricated.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**Background**: A looped transformer reuses the same shared block across multiple passes instead of stacking unique layers, which increases effective computational depth without adding parameters — the model can "think longer" on a problem at a fixed parameter budget. Reinforcement learning post-training is the stage after pretraining in which a model's outputs are optimized against reward signals, and the tooling around it determines how many training experiments a lab can run per day. Training data scale is usually reported alongside parameter count, since the ratio of tokens to parameters strongly affects compute cost and final model quality.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datacamp.com/tutorial/looped-transformer">What Is a Looped Transformer ? Architecture , Training... | DataCamp</a></li>
<li><a href="https://www.mindstudio.ai/blog/what-is-looped-transformer-architecture">What Is a Looped Transformer Architecture ? | MindStudio</a></li>
<li><a href="https://cs224r.stanford.edu/material/CS224R_Default_Project_Guidelines.pdf">RL Fine-Tuning of Language Models</a></li>

</ul>
</details>

**Discussion**: Hacker News discussion (868 points, 616 comments) was largely admiring: many praised the engineers for targeting the obvious bottlenecks first, especially the flexible RL stack and the "Training Speed Over Time" chart showing the ~20x gain. Skeptics dismissed the linked Manhattan Project demo as largely invented and unrelated to the real site, while others debated whether all frontier labs are converging on the same optimizations or discovering different ones that yield similar results.

**Tags**: `#LLM`, `#AI`, `#model release`, `#training infrastructure`, `#xAI`, `#Hacker News`

---

<a id="item-4"></a>
## [unkernel compiles the real Linux kernel to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

unkernel, a new project from Pooya Parsa (pi0) — the creator of Nitro, H3, and UnJS — compiles an actual Linux kernel directly to WebAssembly and handles syscalls natively in WASM instead of emulating a whole PC. It launched in November and has already spawned ecosystem work, including unkernel-rs, a Rust and Python package that runs Linux 7.x micro-VMs on top of the Wasmtime engine. Compared with full-system emulators such as v86, unkernel offers a smaller and faster path to running Linux in the browser and, more interestingly, a potentially robust sandbox for untrusted server-side code. Real projects are already building on it: Steve Faulkner's computerplease uses unkernel to spin up extremely cheap full Linux machines inside Cloudflare's Durable Objects, signaling near-term adoption in edge sandboxing. Architecturally, user programs run on kwemu, an aarch64 CPU written in Zig and linked into the kernel, which walks the kernel's own page tables so memory management is done by real Linux code; when a program makes a syscall, kwemu hands it to the kernel to be handled as native wasm. Simon Willison verified it via a one-liner with uv, getting output for Linux 7.3.4+ aarch64, though the project is early-stage and community discussion around it is still thin.

rss · Simon Willison · Dec 31, 23:47

**Background**: WebAssembly is a portable binary instruction format originally designed for browsers and now widely used as a sandbox for running code safely server-side, since WASM modules are isolated from the host by default. The traditional way to run Linux in WASM is full-system emulation, as with v86, which emulates an entire x86 PC (CPU, chipset, BIOS, VGA) — powerful but relatively heavy and slow. unkernel takes a different route: it recompiles the Linux kernel itself into WASM so the kernel runs natively, while only the user-space CPU model is emulated.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.unkernel.dev/">A real Linux kernel , compiled to WebAssembly . It boots to a shell in...</a></li>
<li><a href="https://repowise.dev/repo/pithings/unkernel">pithings/unkernel: GitHub repo explained & code quality</a></li>
<li><a href="https://deepwiki.com/joelseverin/linux-wasm">joelseverin/ linux -wasm | DeepWiki</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux Kernel`, `#Sandboxing`, `#Virtualization`, `#Systems`

---