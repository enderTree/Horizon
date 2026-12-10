---
layout: default
title: "Horizon Summary: 2026-12-10 (EN)"
date: 2026-12-10
lang: en
---

> From 37 items, 11 important content pieces were selected

---

1. [SemiAnalysis VLSI 2026 Roundup: TSMC A16, Intel 18A-P, Samsung SF2P and Beyond](#item-1) ⭐️ 9.0/10
2. [Moonshot AI releases open weights for Kimi K3.1 Pro, a 2.8T-parameter multimodal agent model](#item-2) ⭐️ 9.0/10
3. [Cloudflare Forced to Pull 1.1.1.1 DNS Resolver Out of Belgium](#item-3) ⭐️ 8.0/10
4. [iDroid Boots Unmodified iOS 27 Inside an Ordinary Android App](#item-4) ⭐️ 8.0/10
5. [Fortinet confirms critical FortiManager auth bypass exploited in the wild](#item-5) ⭐️ 8.0/10
6. [NemesIIS: critical unauthenticated RCE in .NET Framework's ASP.NET pipeline](#item-6) ⭐️ 8.0/10
7. [Cisco Secure Email Gateway hit by actively exploited unauthenticated root RCE](#item-7) ⭐️ 8.0/10
8. [Datasette plugin runs local Qwen LLMs via llama.cpp for offline data analysis](#item-8) ⭐️ 8.0/10
9. [Researchers claim proof of symmetric q-stability conjecture for Boolean functions, verified in Lean 4](#item-9) ⭐️ 8.0/10
10. [DeepSeek reportedly targets ~$250B valuation in Shanghai STAR Market IPO](#item-10) ⭐️ 8.0/10
11. [US Bipartisan TRACE Act Would Impose KYC Checks on Open-Source AI Model Hosting](#item-11) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [SemiAnalysis VLSI 2026 Roundup: TSMC A16, Intel 18A-P, Samsung SF2P and Beyond](https://newsletter.semianalysis.com/p/vlsi2026) ⭐️ 9.0/10

SemiAnalysis published a VLSI 2026 conference roundup that compares the leading-edge foundry roadmaps of TSMC (A16), Intel (18A-P) and Samsung (SF2P) side by side, while also covering High-NA EUV stitching techniques, CFET transistor architectures, 1000-layer NAND, and 3D and Z-Angle DRAM designs. The piece aggregates the technical papers presented at the symposium into a single forward-looking comparison of what each vendor will ship in the next process generations. These are the process nodes and memory architectures that will define compute performance, power and cost for AI accelerators and high-performance chips later this decade, so the comparison gives chip designers and systems engineers an early read on which vendor roadmaps look credible. It also highlights that scaling now depends as much on packaging, lithography tricks and 3D stacking as on classic transistor shrinks. The analysis treats High-NA EUV stitching as a key enabler, since the 0.55 NA optics image a smaller field and therefore require patterns to be stitched together across exposure boundaries, forcing co-optimization of design and process. It also frames CFETs — stacked nMOS and pMOS devices — as the post-GAA architecture needed to keep shrinking standard cell height beyond 1nm-class nodes.

rss · Semianalysis · Dec 10, 02:40

**Background**: VLSI Symposium is one of the semiconductor industry's main venues for presenting early research on process technology and circuits, so its papers often preview what fabs will put into production years later. High-NA EUV is the next generation of EUV lithography, using a higher numerical aperture (0.55) to pattern features below 10nm. CFETs stack complementary transistor pairs vertically to save area once gate-all-around (GAA) devices run out of room, and Z-Angle Memory (ZAM) is an emerging 3D-stacked DRAM concept backed by Intel and SoftBank's Saimemory effort as a potential alternative to HBM for AI systems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.imec-int.com/en/articles/imec-puts-complementary-fet-cfet-logic-technology-roadmap">CFET ( complementary FET ) | imec</a></li>
<li><a href="https://semiengineering.com/tuning-design-and-process-for-high-na-euv-stitching/">Tuning Design And Process For High-NA EUV Stitching</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#TSMC`, `#Intel`, `#Samsung`, `#EUV`, `#memory`

---

<a id="item-2"></a>
## [Moonshot AI releases open weights for Kimi K3.1 Pro, a 2.8T-parameter multimodal agent model](https://t.me/zaihuapd/45691) ⭐️ 9.0/10

Moonshot AI (月之暗面) published open weights for Kimi K3.1 Pro on Hugging Face, a natively multimodal agentic model with 2.8T total parameters and 104B active parameters, around 1M tokens of context, and weights released in MXFP4 quantized form. The company simultaneously opened an API at platform.kimi.ai (model ID kimi-k3.1-pro) that is compatible with both OpenAI and Anthropic interfaces, and this is the first model in the K3.1 series. A frontier-scale model from a major Chinese lab being released as open weights significantly narrows the gap between closed and open ecosystems, letting labs and enterprises self-host a trillion-class multimodal agent model instead of renting one. The OpenAI/Anthropic-compatible API also lowers switching costs, so existing tooling and agent frameworks can move to Kimi with minimal code changes. The 2.8T/104B split indicates a Mixture-of-Experts architecture: compute per token tracks the 104B active parameters, but holding a full copy of the model still requires memory for all 2.8T parameters, which keeps self-hosting demanding even in MXFP4 form. MXFP4 is a 4-bit floating-point format that sharply cuts memory footprint, though tooling support has so far been validated mainly on a small set of models, so practical serving will depend on inference stacks adding support.

telegram · zaihuapd · Dec 10, 10:00

**Background**: Kimi is the flagship model family from Moonshot AI, and according to its Hugging Face model card, K3.1 Pro was post-trained from Kimi K3 using large-scale joint reinforcement learning across hundreds of downstream domains. Modern large models increasingly use Mixture-of-Experts (MoE) designs, where only a subset of parameters activates for each token — hence the distinction between total and active parameter counts, which determines serving hardware needs versus per-token compute. Quantization formats like MXFP4 compress weights into 4-bit floats so that very large models fit into far less GPU memory, at some potential cost in accuracy.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">moonshotai/Kimi-K3.1-Pro · Hugging Face</a></li>
<li><a href="https://huggingface.co/docs/transformers/quantization/mxfp4">MXFP4 · Hugging Face</a></li>
<li><a href="https://www.f22labs.com/blogs/active-vs-total-parameters-whats-the-difference/">Active vs Total Parameters: What’s the Difference?</a></li>

</ul>
</details>

**Tags**: `#open-weights`, `#LLM`, `#multimodal`, `#Moonshot AI`, `#model release`

---

<a id="item-3"></a>
## [Cloudflare Forced to Pull 1.1.1.1 DNS Resolver Out of Belgium](https://blog.cloudflare.com/1111-withdrawal-from-belgium/) ⭐️ 8.0/10

Cloudflare announced it was forced to withdraw its free 1.1.1.1 public DNS resolver from Belgium after a court order, rather than comply with the blocking demands it imposed. The withdrawal means Belgian users can no longer reach the service, which had been offered as a fast, privacy-focused alternative to ISP-provided DNS. The case sets a precedent that a neutral DNS resolver can be treated as an enforcement point for copyright-driven website blocking, raising the risk that other countries will demand similar filtering or drive global infrastructure providers out of their jurisdictions. For Belgian users it means falling back on ISP resolvers, which are themselves subject to the same blocking orders, with knock-on effects for privacy and DNS-based security protections. 1.1.1.1 is a recursive resolver that also supports DNS over HTTPS and DNS over TLS so queries can be encrypted, and Cloudflare separately runs a filtered variant called "1.1.1.1 for Families" (1.1.1.2), which commenters suggested could be used to satisfy the court instead of withdrawing. DNS-level blocking is also widely considered a leaky control, since users can switch resolvers, enable encrypted DNS, or use alternate resolution paths.

hackernews · janee · Dec 10, 10:10 · [Discussion](https://news.ycombinator.com/item?id=50836021)

**Background**: The Domain Name System is the internet's phonebook: a resolver translates a domain name like example.com into the IP address needed to reach it, so whoever controls resolution controls what users can find. Cloudflare launched 1.1.1.1 in 2018 in partnership with APNIC as a fast, privacy-oriented public resolver, and it quickly became one of the most widely used alternatives to ISP DNS. European courts have increasingly issued site-blocking injunctions—often pushed by sports rights holders and media companies—that require intermediaries such as ISPs and DNS providers to make pirate sites unreachable; this case extends that logic to a third-party resolver operating across borders.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/1.1.1.1">1.1.1.1 - Wikipedia</a></li>
<li><a href="https://www.cloudflare.com/learning/dns/what-is-1.1.1.1/">What is 1.1.1.1? - Cloudflare</a></li>
<li><a href="https://en.wikipedia.org/wiki/DNS_blocking">DNS blocking - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were largely critical of the outcome, framing it as European policymakers "shooting ourselves in the foot" and arguing that copyright terms of decades no longer make sense in a fast-moving world. Several pointed to illegal football streaming as the real driver behind aggressive enforcement and to heavy lobbying by streaming companies, while others proposed technical or legal workarounds—routing Belgian traffic to the filtered 1.1.1.1 for Families service, or serving Belgium from outside the country so local ISPs would have to block the resolver themselves.

**Tags**: `#Cloudflare`, `#DNS`, `#internet policy`, `#copyright enforcement`, `#censorship`

---

<a id="item-4"></a>
## [iDroid Boots Unmodified iOS 27 Inside an Ordinary Android App](https://github.com/tiann/iDroid) ⭐️ 8.0/10

A new open-source project called iDroid, published on GitHub by tiann, boots the user space of an unmodified iOS 27.2.1 firmware natively on arm64 Android devices from inside a regular app — no root and no flashing required. According to the project, it launches launchd plus roughly 200 daemons, backboardd and SpringBoard, starting in under a minute at native speed and up to 120 FPS. Running Apple's closed-source iOS user space as an app on a competing platform is a striking technical feat that blurs the line between emulation, virtualization and native execution, and it drew heavy Hacker News attention (372 points, 133 comments). For developers, it hints at a future where testing IPAs or verifying cross-platform app behavior might not require buying a Mac and an iPhone. The project is explicitly a demo rather than a usable product: early testers report broken swipe gestures (back navigation gets swallowed by Android), a non-working camera and Wi-Fi that fails to connect. It is also distinct from prior work in that it runs the unmodified iOS user space natively rather than emulating hardware, though it only covers user space and not the full system stack.

hackernews · jeswin · Dec 10, 04:39 · [Discussion](https://news.ycombinator.com/item?id=50833569)

**Background**: iOS is Apple's closed-source mobile operating system, and its kernel, XNU, is derived from open-source Darwin code — which is why hobbyists have long been able to boot pieces of Apple's stack on non-Apple hardware. Previous projects in this vein include porting the Apple TV system onto a Xiaomi TV box, watchOS onto a pre-iOS iPod Nano, and running macOS on various arm64 devices or in Linux user space (for example the xnulinux project). iDroid takes a different route: instead of virtualizing the whole machine, it loads the real iOS user space — the daemons and the SpringBoard UI layer — directly on top of Android's kernel and services.

<details><summary>References</summary>
<ul>
<li><a href="https://hackiosx.dev/">hackiosx: iOS on Android phones</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by the novelty but blunt about usability: one tester confirmed iOS does run but hit broken swipe gestures, camera and Wi-Fi, calling it "good for a demo but not exactly usable." Others supplied prior-art context (XNU-based Apple TV, watchOS and macOS ports, xnulinux) and practical hopes — running IPAs like Things 3 via something like iDroid instead of PlayCover, or confirming iOS builds without buying a Mac and iPhone.

**Tags**: `#iOS`, `#Android`, `#virtualization`, `#reverse-engineering`, `#mobile-development`

---

<a id="item-5"></a>
## [Fortinet confirms critical FortiManager auth bypass exploited in the wild](https://www.fortiguard.com/psirt/FG-IR-26-290) ⭐️ 8.0/10

Fortinet published security advisory FG-IR-26-290 confirming that a critical authentication bypass vulnerability in FortiManager, rated CVSS 9.6, is being actively exploited in the wild. The flaw lets an attacker get past the login/authentication process on affected management appliances, and Fortinet's confirmation of real-world exploitation elevates it from a theoretical patch-now item to an active incident response concern. FortiManager is the centralized management console for Fortinet security devices such as FortiGate firewalls, so compromising it can hand an attacker control over the security infrastructure that is supposed to protect the network. Because the flaw is an authentication bypass reachable over the network with no credentials required, any organization exposing the management interface to the internet or to untrusted segments should treat its estate as potentially compromised. A CVSS score of 9.6 falls in the Critical band, but the CVSS framework measures intrinsic severity rather than the actual risk to a specific deployment, which depends heavily on exposure. Community members noted that hardening guidance already calls for management planes like FortiManager to sit behind bastion hosts on segregated network segments, and questioned whether FortiAnalyzer is covered by the same assumptions.

hackernews · wondersky · Dec 10, 01:10 · [Discussion](https://news.ycombinator.com/item?id=50831882)

**Background**: An authentication bypass vulnerability is a weakness in the login or identity-verification process that lets an attacker skip authentication entirely and gain access, typically as an administrator, without valid credentials. CVSS (Common Vulnerability Scoring System) is the industry-standard framework for rating vulnerability severity from 0 to 10, with 9.0 and above classified as Critical. FortiManager is Fortinet's centralized appliance for managing, provisioning and monitoring FortiGate firewalls and other Fortinet Security Fabric products, which makes it a high-value target for attackers seeking to disable or repurpose perimeter defenses.

<details><summary>References</summary>
<ul>
<li><a href="https://www.strongdm.com/what-is/authentication-bypass-vulnerability">What Is an Authentication Bypass Vulnerability ? | StrongDM</a></li>
<li><a href="https://www.geotrust.com/resources/cvss-vulnerability-severity-levels-explained/">CVSS Severity Levels Explained: What Critical, High, Medium ...</a></li>
<li><a href="https://grokipedia.com/page/FortiManager">FortiManager</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion was split: some argued the CVSS 9.6 rating overstates real-world risk because best practice already requires FortiManager to be isolated behind bastion hosts, while others reported poor experiences with Fortinet software quality across FortiClient and macOS apps and asked whether the products should be reconsidered for upcoming deployments. A dissenting voice noted that FortiGate routers have worked reliably in their basic networks and asked for concrete reasons to avoid the platform.

**Tags**: `#cybersecurity`, `#vulnerability`, `#Fortinet`, `#auth-bypass`, `#infosec`

---

<a id="item-6"></a>
## [NemesIIS: critical unauthenticated RCE in .NET Framework's ASP.NET pipeline](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 8.0/10

A critical unauthenticated remote code execution flaw tracked as CVE-2026-142748 and nicknamed NemesIIS affects the ASP.NET runtime compilation pipeline in the legacy .NET Framework, and multiple security firms now report it is being actively exploited on IIS servers. The public advisory initially noted no confirmed exploitation as of December 8, but commenters note the UK NCSC has since said it is aware of active exploitation in the wild. Because the flaw is exploitable pre-authentication over the network, any internet-exposed IIS server that still hosts .NET Framework ASP.NET content can be compromised without credentials, and the same runtime compilation pipeline also underpins products such as Microsoft Exchange Server and SharePoint Server. That leaves a large population of organizations running legacy Framework applications — many of which cannot quickly migrate — directly in the blast radius. According to technical analyses, the root cause is improper control of code generation (CWE-94) in the ASP.NET dynamic compilation pipeline — a platform-level logic flaw, not memory corruption — where a request whose URL path contains specially crafted characters can lead to code execution. Crucially, .NET Core and .NET 5+ are not affected, but IIS's default website can leave the legacy framework enabled even on hosts whose own applications are all Core-based, and remediation depends on applying the December .NET Framework security updates (per-KB patching) plus hunting for exploit indicators.

hackernews · testemailfordg2 · Dec 9, 21:03 · [Discussion](https://news.ycombinator.com/item?id=50828804)

**Background**: The .NET Framework is Microsoft's original Windows-only runtime for ASP.NET applications, distinct from the cross-platform, open-source .NET Core / .NET 5+ line that succeeded it; a great many business applications were never ported and still run on Framework under IIS, Windows' web server. ASP.NET's "runtime compilation pipeline" is the mechanism that compiles pages and Razor views on demand when a request arrives, rather than only at build time — which is what makes a flaw in that pipeline remotely reachable by an ordinary HTTP request. IIS also ships a default website that can keep ASP.NET enabled independently of the applications an administrator believes they are running, an easy-to-miss source of exposure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wiz.io/blog/cve-2026-142748-asp-net-framework-remote-code-execution-vulnerability">CVE-2026-142748: ASP.NET Remote Code Execution Vulnerability ...</a></li>
<li><a href="https://kudelskisecurity.com/research/nemesiis">Microsoft .NET Framework ASP.NET Runtime Compilation Code ...</a></li>
<li><a href="https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet">Exploitation of NemesIIS (CVE-2026-142748) Targets IIS ...</a></li>

</ul>
</details>

**Discussion**: Commenters report real-world hits: one team was probed despite running only .NET Core apps, because IIS's default website had enabled the legacy framework, and another said a friend's company was compromised the same day. There is broad agreement that .NET Core/.NET 5+ are unaffected and that the patch burden falls on those still on Framework, with several developers saying managed WAFs and managed hosting now feel like table stakes rather than optional, while others point to Razor Pages and WCF lock-in as the main barrier to migrating off the old runtime.

**Tags**: `#.NET Framework`, `#security vulnerability`, `#remote code execution`, `#IIS/ASP.NET`, `#patch management`

---

<a id="item-7"></a>
## [Cisco Secure Email Gateway hit by actively exploited unauthenticated root RCE](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) ⭐️ 8.0/10

Cisco has disclosed and patched CVE-2026-131530, an actively exploited code-injection flaw in the Anti-Spam engine of AsyncOS for Cisco Secure Email Gateway that lets an unauthenticated remote attacker execute arbitrary commands with root privileges. The vulnerability affects both physical and virtual appliances regardless of device configuration. Secure email gateways sit directly in the enterprise mail path and are often internet-facing, so an unauthenticated root RCE under active exploitation is operationally urgent: attackers could fully compromise the appliance and intercept, alter, or block email. The incident also reinforces concerns about repeated root-level flaws in Cisco's email security products and shrinking maintenance investment. The flaw stems from insufficient protections in email header parsing logic, allowing an unauthenticated attacker to inject and execute arbitrary commands as root. Cisco's advisory states that both physical and virtual Secure Email Gateway deployments are affected regardless of configuration, so exposure should be assessed even when the appliance is not heavily customized.

hackernews · wondersky · Dec 10, 00:10 · [Discussion](https://news.ycombinator.com/item?id=50831338)

**Background**: A secure email gateway (SEG) is an inline appliance or virtual service that inspects incoming and outgoing email before it reaches users' mailboxes, filtering spam, malware, and other threats. Cisco Secure Email Gateway is the successor to the IronPort Email Security Appliance and runs Cisco's AsyncOS; many enterprises deploy it at the network edge to handle SMTP traffic. A root-level RCE in such a device is especially dangerous because the gateway sits in the mail path and can be used to intercept, alter, or block communications.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cisco.com/c/en/us/support/security/email-security-appliance/series.html">Cisco Secure Email Gateway</a></li>
<li><a href="https://www.cisco.com/site/us/en/products/security/secure-email/index.html">Cisco Secure Email Threat Defense Hackers Exploit Cisco Secure Email Gateway Flaw That Can ... Cisco Secure Email Gateway Vulnerability Exploited Cisco Secure Email Gateway SQL Injection Vulnerability Cisco Secure Email Gateway Code Injection Vulnerability Secure Email Licensing - Cisco</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html">Hackers Exploit Cisco Secure Email Gateway Flaw That Can ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters reacted with concern and cynicism, noting this is the fourth root-level flaw in Cisco's email products in under a year (citing CVE-2025-20393, CVE-2026-76461, and CVE-2026-76519). One commenter traced the decline from over a hundred IronPort developers before the Cisco acquisition to only two or three nominally assigned engineers years later, while another asked how researchers find such high-impact enterprise vulnerabilities—whether through broad scanning, fuzzing, or AI.

**Tags**: `#security`, `#vulnerability-disclosure`, `#cisco`, `#rce`, `#enterprise-software`

---

<a id="item-8"></a>
## [Datasette plugin runs local Qwen LLMs via llama.cpp for offline data analysis](https://simonwillison.net/2026/Dec/9/running-local-llms/) ⭐️ 8.0/10

Simon Willison released datasette-llama-server, a new Datasette plugin that spawns a llama-server subprocess from llama.cpp to serve local models that can be prompted through Datasette Agent. In a demo video he ran Qwen 3.5 4B (2.7 GB) and Qwen 4 35B-A3B (58.8 GB) to explore a SQLite database, answer questions about the data, and generate a custom dashboard with Datasette Apps — all entirely offline once the models are downloaded. This makes local, open-weights models a first-class option inside a widely used data exploration tool, so analysts can query sensitive datasets with an LLM without sending anything to a cloud API. It also shows how smaller 4B-class models are now capable enough for real agentic data work on a laptop, lowering cost and privacy barriers for AI-assisted analysis. The plugin ships a bundled llama-server binary (installed via the datasette-llama-server-mac package in the demo) and is launched with a single uvx command combining datasette-apps, datasette-llama-server and datasette-agent against a content.db database. Running a 58.8 GB model locally requires substantial RAM and disk, so the 2.7 GB 4B variant is the far more practical choice for typical laptops.

rss · Simon Willison · Dec 9, 23:56

**Background**: Datasette is Simon Willison's open-source tool for exploring and publishing data, typically SQLite databases, through a web interface and read-heavy SQL queries. llama.cpp is a C/C++ inference engine that runs large language models locally on consumer hardware with minimal setup, and it powers many other local LLM tools. Qwen is Alibaba Cloud's family of open-weights language models, released in many sizes from small to very large. Datasette Agent and Datasette Apps are the components that let a model issue tool calls against a database and render the results as an app or dashboard.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp">GitHub - ggml-org/ llama . cpp : LLM inference in C/C++ · GitHub</a></li>
<li><a href="https://en.wikipedia.org/wiki/Qwen">Qwen - Wikipedia</a></li>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi- tool for exploring ...</a></li>

</ul>
</details>

**Tags**: `#local LLMs`, `#Datasette`, `#llama.cpp`, `#data analysis`, `#AI tooling`

---

<a id="item-9"></a>
## [Researchers claim proof of symmetric q-stability conjecture for Boolean functions, verified in Lean 4](https://arxiv.org/abs/2612.11578) ⭐️ 8.0/10

Adel Javanmard, Vahab Mirrokni, and David P. Woodruff posted an arXiv paper claiming a proof of the symmetric q-stability conjecture for Boolean functions on q ∈ [1/2, 9] for all correlations ρ ∈ [−1, 1], with the proof formalized in Lean 4. If confirmed, this would settle a central extremal question in the analysis of Boolean functions and noise stability across a full parameter range. The Lean 4 formalization also provides a machine-checked artifact for a high-profile theoretical result. The paper claims the result holds for the entire correlation range ρ ∈ [−1, 1], characterizes the extremizers exactly, and states that the endpoints q = 1/2 and q = 9 are sharp and cannot be relaxed; the Lean 4 code is said to be in a google-research GitHub repository.

telegram · zaihuapd · Dec 10, 08:30

**Background**: Boolean functions map bit strings to 0 or 1 and are central objects in the analysis of Boolean functions, which studies their Fourier structure, influences, and noise stability. The symmetric q-stability conjecture concerns a q-parameterized stability measure and asserts that dictatorial functions maximize it among balanced Boolean functions. Lean 4 is an interactive theorem prover and programming language in which proofs can be checked mechanically, so a Lean 4 formalization is intended to reduce the risk of subtle errors in a long mathematical argument.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.11578">[2612.11578] A Proof of the Symmetric q-Stability Conjecture ...</a></li>
<li><a href="https://arxiv.org/pdf/2612.11578">A Proof of the Symmetric q-Stability Conjecture for Boolean ...</a></li>
<li><a href="https://mathdb.com/p/365291/symmetric-q-stability-conjecture">Symmetric q-stability conjecture | MathDB</a></li>

</ul>
</details>

**Tags**: `#Boolean functions`, `#q-stability`, `#Lean 4`, `#formal verification`, `#theoretical computer science`

---

<a id="item-10"></a>
## [DeepSeek reportedly targets ~$250B valuation in Shanghai STAR Market IPO](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/) ⭐️ 8.0/10

Reuters reported on December 10, 2026, citing people familiar with the matter, that DeepSeek plans to file for an IPO on Shanghai's STAR Market by February 6, 2027, with a target valuation of about $250 billion. The report said DeepSeek was valued at more than RMB 600 billion, roughly $90 billion, after an October 2026 funding round. If confirmed, the listing would be one of the largest tech IPOs in China's history and a major test of public-market appetite for a leading Chinese AI lab known for open-weight models. It would also set a high-profile valuation benchmark for China's AI sector and give DeepSeek a large new pool of capital to fund compute and model development. The report is based on unnamed sources, and both the filing timetable and the $250 billion target remain subject to change and regulatory approval. The target valuation would be roughly 2.8 times the ~$90 billion mark from October 2026, and the people said a listing could happen in mid-2027 if the review process speeds up.

telegram · zaihuapd · Dec 10, 12:15

**Background**: DeepSeek is a Hangzhou-based AI company founded in July 2023 by Liang Wenfeng and backed by the Chinese hedge fund High-Flyer; it is known for open-weight large language models such as DeepSeek-R1. Shanghai's STAR Market, officially the Science and Technology Innovation Board, was launched in 2019 as a venue for tech and innovation companies that may not meet the profitability rules of the main board. A STAR Market IPO would therefore let DeepSeek raise public capital while remaining a Chinese-listed company.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek_(Company)">DeepSeek (Company)</a></li>
<li><a href="https://grokipedia.com/page/Shanghai_Stock_Exchange_STAR_Market">Shanghai Stock Exchange STAR Market</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#IPO`, `#China AI`, `#STAR Market`, `#AI industry news`

---

<a id="item-11"></a>
## [US Bipartisan TRACE Act Would Impose KYC Checks on Open-Source AI Model Hosting](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools) ⭐️ 8.0/10

On December 9, bipartisan US lawmakers introduced the TRACE Act, which would require code and model hosting platforms such as GitHub and Hugging Face to perform Know Your Customer (KYC) identity verification and registration for users who upload or download certain AI models, agents, and hacking tools. The bill covers models and tools tied to "countries of concern" such as China, Iran, and North Korea, or that meet capability thresholds set by the US Commerce Department, with fines up to $50,000 for non-compliant platforms and up to $10,000 for violating individuals. If enacted, the bill would push financial-style identity compliance into the core infrastructure of open-source AI distribution, potentially changing how freely models and code circulate across borders and who can access them. It signals a broader policy shift toward treating frontier AI capability and open model distribution as security-sensitive, affecting platforms, developers, and researchers worldwide. The bill is only a proposal and is not yet law, and it leaves key definitions — notably the Commerce Department capability thresholds and the exact scope of "countries of concern" — to be determined later. Compliance obligations fall on hosting platforms rather than individual model authors, meaning platforms would need identity verification pipelines for both uploads and downloads of covered artifacts.

telegram · zaihuapd · Dec 10, 13:22

**Background**: KYC (Know Your Customer) is the identity-verification process that banks and fintechs use during customer onboarding to confirm who a user is and assess risk, typically as part of anti-money-laundering compliance. The TRACE Act would transplant that model from finance into software and AI hosting: GitHub is the dominant code repository where open-source projects live, and Hugging Face is the main hub where researchers and companies publish and download pretrained AI models and datasets. Today, both are largely open — anyone can create an account and download public models without identity checks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.okta.com/identity-101/kyc-verification/">The KYC Verification Process: 3 Steps to Compliance | Okta</a></li>
<li><a href="https://huggingface.co/">Hugging Face – The AI community building the future.</a></li>
<li><a href="https://aimec.io/ollama-vs-hugging-face-which-should-you-choose/">Ollama vs Hugging Face : Which Should You Choose? - AIMEC</a></li>

</ul>
</details>

**Discussion**: Some open-source community developers voiced concern on forums that the requirement would raise the barrier for individual developers and constrain the free flow of the open-source ecosystem. The proposal was also linked to Microsoft president Brad Smith's earlier speech advocating KYC-style verification for frontier compute, suggesting industry and policy are converging on identity gating.

**Tags**: `#AI regulation`, `#open source`, `#KYC`, `#TRACE Act`, `#tech policy`

---