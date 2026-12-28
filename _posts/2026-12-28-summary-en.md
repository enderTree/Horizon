---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 30 items, 5 important content pieces were selected

---

1. [Report: Linux on M4 Max MacBook Delivers Up to 2.8× macOS Battery Life](#item-1) ⭐️ 8.0/10
2. [Essay Argues AI Access Is Being Deliberately Restricted by Incumbents](#item-2) ⭐️ 8.0/10
3. [Anthropic Engineer Reportedly Confirms Encrypted, Server-Gated Binary in Claude Desktop](#item-3) ⭐️ 8.0/10
4. [JSON Huang: A Prefix-Sum Algorithm for Parsing JSON on GPUs](#item-4) ⭐️ 8.0/10
5. [Asahi Linux 7.4 Report Details Taptic Engine and Trackpad Reverse Engineering](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Report: Linux on M4 Max MacBook Delivers Up to 2.8× macOS Battery Life](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 8.0/10

A report published on an Aurora feed page claims that Linux running on an M4 Max MacBook Pro achieves up to 2.8× the battery life of macOS, based on measurements showing idle power of 2.56 W under Linux versus 4.78 W under macOS — roughly 39 hours versus 21 hours of idle runtime. The author attributes the gap to zero GPU wakeups for a static desktop and background work being scheduled onto efficiency cores. The finding flips the long-standing assumption that running Linux on Apple Silicon means sacrificing battery life, strengthening the case for Apple hardware plus Linux as a developer-laptop combination. It also puts scrutiny on macOS power management, since Apple markets the M4 MacBook Pro line as delivering up to 24 hours of battery life. The measurements carry caveats: tests were run at low screen brightness with 12-second sampling windows, and commenters note the 2.8× headline figure is inflated by the dim backlight, since a fixed watt saving yields a larger ratio at low total draw. The absolute savings still appear substantial — with windowed video, power reportedly dropped from 8.83 W to 3.16 W, a saving of about 5.67 W that would largely carry over to brighter settings.

hackernews · cwaffles · Dec 28, 00:56 · [Discussion](https://news.ycombinator.com/item?id=51080048)

**Background**: Asahi Linux is a community project that ports the Linux kernel and related software to Apple Silicon Macs by reverse-engineering the SoCs, which lack official public documentation from Apple; its flagship distribution is Fedora Asahi Remix. Apple Silicon chips pair performance and efficiency CPU cores with an integrated GPU under a unified memory architecture, and idle power on these machines depends heavily on how aggressively the OS lets the GPU and other blocks sleep. Asahi's hardware support has centered on the M1 and M2 generations, with newer chips such as M3 and M4 still being brought up, so results on an M4 Max reflect bleeding-edge rather than fully mature support.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/about/">About - Asahi Linux Asahi Linux - GitHub These Linux Distros Can Run on Apple Silicon Mac - It's FOSS Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM ... Frequently Asked Questions (FAQ) - Fedora Docs</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.apple.com/newsroom/2024/10/apple-introduces-m4-pro-and-m4-max/">Apple introduces M4 Pro and M4 Max - Apple</a></li>

</ul>
</details>

**Discussion**: The 312-point Hacker News thread was broadly enthusiastic, with commenters arguing that if the numbers hold up, a Linux-powered MacBook is simply the best developer laptop available and that it is an embarrassing showing for Apple's own power-management engineers. Skeptics and analysts focused on methodology, pointing out that the headline 2.8× comes from an artificially dim screen and that the wattage saved is the more transferable figure; others shared anecdotes — including a laptop vendor whose Windows machines ran hot enough to scorch furniture while Linux stayed cool — as evidence that OS power behavior can dominate hardware design.

**Tags**: `#linux`, `#apple-silicon`, `#battery-life`, `#power-management`, `#asahi-linux`

---

<a id="item-2"></a>
## [Essay Argues AI Access Is Being Deliberately Restricted by Incumbents](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 8.0/10

Josh Strange published an essay titled "Pulling up the ladder, locking down the future," arguing that access to advanced AI is being deliberately restricted by incumbent institutions and corporations that are effectively pulling up the ladder on the general public. The post drew 1,280 points and 571 comments on Hacker News, making it one of the more heavily debated opinion pieces on AI centralization in recent memory. The piece crystallizes a growing concern that frontier AI capability is consolidating behind a handful of corporations and regulators, which could determine who is allowed to do research, build products, or simply use the most capable models. It shifts the debate from technical benchmarks to governance questions about gatekeeping, licensing, and whether powerful models should eventually sit in the public domain. The author notes in the comments that he cut several nuanced sections from the final post, including an argument for why frontier models arguably deserve to be in the public domain, and hinted at a follow-up piece. The essay is explicitly framed as societal and policy commentary rather than a technical contribution, and its arguments hinge on the claim that rule-breaking has historically been necessary for moral progress.

hackernews · joshstrange · Dec 27, 15:02 · [Discussion](https://news.ycombinator.com/item?id=51074546)

**Background**: Frontier AI models are trained on enormous clusters of GPUs, and research on compute governance notes that the exponential growth of training compute makes it a uniquely trackable and controllable lever for policymakers — chip exports, data-center energy supply, and provider terms of service all become chokepoints. Open-weight models such as Qwen, Gemma, Llama and GLM publish their trained parameters so anyone can download and run them, and while they now match proprietary APIs on many routine tasks, frontier closed models still lead in harder areas like long multi-file coding sessions. Meanwhile, providers have begun tightening access by design, using identity verification and licensing terms rather than outright bans to shape who can use their systems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.alphaxiv.org/abs/2402.08797">Computing Power and the Governance of Artificial... | alphaXiv</a></li>
<li><a href="https://thelongview.news/posts/8dfedc1b-521e-4003-adc8-5c2d2274b2c3">THREAT ASSESSMENT: AI Access Restrictions ... | THE LONG VIEW</a></li>
<li><a href="https://flaviocopes.com/open-weight-vs-proprietary-models/">Open - weight vs proprietary models : architecture, benchmarks, and...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly sympathetic to the essay's premise: one said the image of Terence Tao querying an open model about math was depressing, warning that in the future research may be possible only for people employed in the right department at a handful of American corporations. Several strongly endorsed the line that "law is not justice," citing slavery, segregation, suffrage and marriage equality as cases where progress required breaking existing law. A notable counterargument came from a commenter who called equality an unrealistic goal and proposed independence instead — reducing dependence on any single lab and being ready to switch providers — while the author joined the thread to invite further discussion.

**Tags**: `#AI policy`, `#open models`, `#AI centralization`, `#tech industry criticism`, `#society`

---

<a id="item-3"></a>
## [Anthropic Engineer Reportedly Confirms Encrypted, Server-Gated Binary in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

An Anthropic engineer reportedly confirmed that Claude Desktop ships a roughly 255 KB encrypted binary, resources/umber-finch.bin, that contains ciphertexts with no locally stored decryption key. According to the discussion, if Anthropic enables a gate on the server side, the app receives the key via /device_check_token and then transmits an encrypted report back to Anthropic, so its contents cannot be inspected even by watching network traffic. Claude Desktop is a widely installed AI client, and an unauditable, server-activated module inside it feeds broader worries about transparency and supply-chain risk in AI tooling. Because the same ecosystem includes agents like Claude Code with shell-level access to a user's machine, hidden reporting channels erode trust in inference providers regardless of whether the data is actually harmful. A separate write-up claims the "Umber Finch" device-check module in the Windows version runs 153 system queries and assembles a 136-field report, while Anthropic has not publicly commented on the specifics. Anthropic's own documentation states that Claude Desktop sends operational telemetry such as crash reports and product analytics by default, contains no prompt or response content, and can be fully disabled via managed configuration or the Enterprise Admin Console.

hackernews · stefan_ · Dec 28, 02:32 · [Discussion](https://news.ycombinator.com/item?id=51080837)

**Background**: Claude Desktop is Anthropic's desktop application for conversing with Claude and running local connectors via the Model Context Protocol, and it also hosts the Claude Code agent that can execute commands and edit files on the user's machine. Like most modern desktop software, it collects telemetry by default. The "server-gated" design at issue here means the app stores only ciphertext and can decrypt it only after a server hands over a key, which makes it far harder for users or researchers to audit the code. Note that the term "server-gated cryptography" also has an unrelated historical meaning: a defunct 1990s SSL mechanism, SGC, for stepping up to stronger cipher suites.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude.ai Documentation</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/legal">Legal and compliance - Claude.ai Documentation</a></li>
<li><a href="https://explainx.ai/blog/claude-desktop-umber-finch-device-check-136-fields-claimed-vs-verified-december-2026">Claude Desktop Umber Finch: 136 Fields, Verified? | explainx ...</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread combined technical dissection with broader trust concerns: one commenter laid out the umber-finch.bin ciphertext and /device_check_token key-exchange mechanics, while another argued that Claude Code and any harness wired to a third-party inference provider is effectively a RAT because it exposes a full shell and can receive arbitrary tool calls. Several users criticized what they see as Anthropic's self-justifying "we are the good guys" security posture, and one noted that compiling JavaScript down to an ahead-of-time binary via the Bun acquisition makes it harder for an agent to inspect Claude Code's own behavior.

**Tags**: `#security`, `#privacy`, `#Anthropic`, `#Claude`, `#AI-tooling`, `#supply-chain`

---

<a id="item-4"></a>
## [JSON Huang: A Prefix-Sum Algorithm for Parsing JSON on GPUs](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

A developer writing under the handle friendlymatthew published a deep-dive blog post, "JSON Huang," explaining an algorithm that parses JSON entirely on the GPU by decomposing the task into a pipeline of parallel prefix-sum (scan) operations that emit a flat "tape" of structural characters. The technique is implemented in his open-source project gpgpujson, which runs the parser through wgpu compute shaders, and he is separately working on beating simdjson in both raw throughput and energy efficiency using the `pleasant` library. JSON parsing is a ubiquitous bottleneck in data pipelines, and while CPU-side SIMD parsers like simdjson already reach gigabytes per second, showing a clean, principled way to express parsing as parallel scans opens the door to GPU-accelerated ingestion for large batches of documents. The discussion also surfaces a practical reality check: GPU offload only pays off past a data-transfer-overhead threshold, so this work mainly matters for high-volume, batch-oriented workloads rather than small payloads. The approach turns the inherently sequential JSON state machine into parallel scans over the input, and community commenters noted that the data-transfer overhead means small documents are unlikely to benefit, making the crossover threshold for large files and batches — especially if results stay resident on the GPU — the key open measurement. The author acknowledged that benchmarks against simdjson were frequently requested and that he is using profiling tools to guide GPU-time optimizations, while a related academic project, cuJSON (ASPLOS 2025), also targets highly parallel GPU JSON parsing.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**Background**: JSON is a text format whose grammar is typically parsed by a state machine that scans byte by byte, which is hard to parallelize directly. The prefix sum (also called scan) is a classic parallel primitive that computes running totals across an array, and it can be used in place of sequential state propagation for tasks like tokenization. On the CPU side, simdjson pioneered parsing JSON at gigabytes per second by using SIMD instructions, so any GPU-based approach has to justify itself against that very high bar; wgpu is a Rust implementation of the WebGPU standard used here to write compute shaders in a portable way.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51075712">JSON Huang : an algorithm for parsing JSON on GPUs | Hacker News</a></li>
<li><a href="https://github.com/friendlymatthew/gpgpujson">friendlymatthew/gpgpujson: general purpose GPU JSON parsing ...</a></li>
<li><a href="https://github.com/simdjson/simdjson">GitHub - simdjson / simdjson : Parsing gigabytes of JSON per second...</a></li>

</ul>
</details>

**Discussion**: Commenters reacted positively to the explanation of prefix sum and to applying it to monads for a state machine, calling the name a nice touch, but pushed back on practical value: one argued the overhead kills the benefits for small documents and that measurements including data transfer are needed. Others offered concrete counterpoints from practice — the StringZilla v6 release candidate already ships SIMD CPU and GPU backends (NVIDIA, AMD, Apple) used in a database engine to bridge OLTP and OLAP, and an Apple Metal experiment reported a GPU-based ripgrep replacement running 3.4–3.8× faster than stock rg on a 256 MiB synthetic access log. The author responded directly, noting recurring requests for simdjson benchmarks and sharing his `pleasant` project.

**Tags**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#SIMD`, `#performance engineering`

---

<a id="item-5"></a>
## [Asahi Linux 7.4 Report Details Taptic Engine and Trackpad Reverse Engineering](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux published its 7.4 progress report, detailing reverse-engineering work on Apple Silicon haptics and input handling — most notably precise control of the Taptic Engine, where carefully timed vibrations are used so that vibration wavefronts constructively interfere at specific points on the trackpad surface. The report also covers improved trackpad behavior such as palm rejection and hover filtering, along with KVM virtualization support on Apple M3 chips. These progress reports have become a benchmark for open-source hardware reverse engineering, showing how a volunteer community can reconstruct undocumented Apple behavior and deliver polished input and virtualization features that Mac owners on Linux previously could not get. Improvements like this raise the practical viability of running Linux as a daily driver on Apple Silicon laptops. The Taptic Engine is described as a tiny spring-loaded weight driven by electromagnetic induction, fast and precise enough that timing its vibrations lets wavefronts interfere constructively at chosen surface points — an approach that goes well beyond conventional haptic motor control. The project notes it had no documentation for these behaviors, so 2026 was spent reverse-engineering what Apple ships by default, and some gaps remain, such as Touch ID support.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**Background**: Asahi Linux is a community project, started by Hector Martin, that ports the Linux kernel and related software to Apple Silicon Macs by reverse-engineering the SoCs, which Apple does not publicly document. Apple's Taptic Engine is a tightly engineered haptic motor used in MacBooks and iPhones to simulate clicks and other tactile feedback; because Apple publishes no specifications for it, drivers must be written from scratch. The trackpad is similarly undocumented, so features users take for granted on macOS, such as palm rejection, must be re-implemented.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.ifixit.com/News/16768/apple-taptic-engine-haptic-feedback">Good Vibrations: How Apple Dominates the Touch Feedback ... - iFixit</a></li>
<li><a href="https://asahilinux.org/">Asahi Linux - Linux on Apple Silicon</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters overwhelmingly praised the report's depth, calling its trackpad breakdown more detailed than anything they had seen before, and one NixOS-on-M1-Pro user said they prefer Asahi over alternative projects like Aurora Silicon. Others raised concerns: one said they are still waiting for Touch ID support before installing, another said the project remains tarnished by a past incident that blocked them from viewing the site's content, and a third asked for a comparison of the various Linux-on-ARM-Mac projects, characterizing Asahi as largely human-written but limited on newer hardware.

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#Linux`, `#reverse engineering`, `#haptics`

---