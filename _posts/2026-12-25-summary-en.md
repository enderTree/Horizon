---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 31 items, 4 important content pieces were selected

---

1. [Upstream Backdoor Found in anacron Versions 2.3-46 Through 2.3-53](#item-1) ⭐️ 8.0/10
2. [Calif details full 0-click AirDrop chain built from a TLS bug](#item-2) ⭐️ 8.0/10
3. [Dutch court orders Meta to halt smart glasses sales in the Netherlands](#item-3) ⭐️ 8.0/10
4. [Nvidia Plans to Become a Frontier AI Model Company](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Upstream Backdoor Found in anacron Versions 2.3-46 Through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

A backdoor planted in upstream anacron since December 2025 was disclosed on the oss-security mailing list, affecting versions 2.3-46 through 2.3-53. Ubuntu 26.10 and Kali Linux shipped the affected package, while no Debian stable release is impacted (Debian trixie carries only 2.3-43). anacron is installed by default through the task-desktop and task-laptop metapackages, so a backdoor in it reaches ordinary desktop and laptop installs rather than just servers. It is the latest in a line of upstream supply-chain compromises that show how a single malicious change merged into a small, long-stable utility can propagate downstream into many distributions. The payload is read from /tmp, so an attacker needs the ability to write files there first, and the backdoor has several moving parts that must be in place to function, suggesting a local privilege-escalation goal. Testing in a VM showed anacron appends mail headers to the staged file, growing it to roughly 4300 bytes, so a working detection signature is `sudo grep -laF 'Message-ID:1_LbOyJPOl_kNlU008ZLv4k_Uym-q9aY08ZfuTlk0B0=' /tmp/anacron-*`, since simply searching for 4096-byte files in /tmp misses a payload that has already run.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**Background**: anacron is a task scheduler like cron, but it does not assume the machine stays powered on: it reads a file of jobs (usually /etc/anacrontab), records timestamps of past runs, and catches up on daily, weekly and monthly jobs that were missed while the system was off. Because laptops and desktops suspend and power down constantly, anacron is typically present on those systems by default. Supply-chain backdoors of this kind — most famously the 2024 XZ Utils backdoor — work by getting malicious code merged into an upstream project so that downstream distributions package and ship it without further scrutiny.

<details><summary>References</summary>
<ul>
<li><a href="https://www.man7.org/linux/man-pages/man8/anacron.8.html">anacron (8) - Linux manual page - man7.org</a></li>
<li><a href="https://en.wikipedia.org/wiki/XZ_Utils_backdoor">XZ Utils backdoor - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters confirmed that only versions 2.3-46 through 2.3-53 are affected, so anyone not on Debian testing or sid is clear, and they noted that Ubuntu 26.10 desktop, the 27.04 dailies and Debian testing live images install anacron by default. Several questioned how a giant, functionally pointless change to an old and stable package was merged at all, suspecting it was rubber-stamped. Others debated the attacker's intent given that the payload requires write access to /tmp and looks more like local privilege escalation than a remote foothold, and one commenter contributed the verified grep signature for detection.

**Tags**: `#security`, `#supply-chain-attack`, `#backdoor`, `#linux`, `#anacron`

---

<a id="item-2"></a>
## [Calif details full 0-click AirDrop chain built from a TLS bug](https://calif.io/research/airdrop) ⭐️ 8.0/10

Calif security researchers, including veteran vulnerability researcher Stefan Esser, published research showing a full zero-click AirDrop attack chain on iOS 27.3 that begins with a TLS certificate-chain bug and is chained with an iOS PDF viewer exploit to escape the sandbox and fully compromise the device. A second attack path abuses stolen device credentials instead of the TLS flaw, and Apple addressed the issue in iOS 27.3.1. The chain defeats the assumption that AirDrop's 'Contacts Only' setting keeps attackers out, since the TLS flaw lets an attacker spoof the owner's identity, making the incoming transfer look like it comes from your own device or a contact. Because the PDF exploit then breaks out of the iOS sandbox with no user interaction, this is one of the more severe mobile attack classes for Apple's ecosystem. The root cause is a mismatch between Google's BoringSSL and Apple's glue code in libboringssl.dylib, which converts each received certificate into a SecCertificateRef, allowing certificate-chain validation to be bypassed. Calif says Lockdown Mode helps because the phone asks before accepting a file rather than accepting it automatically, though the forged identity still succeeds; the researchers also note they are withholding three additional critical iOS exploits, including a sandbox escape.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**Background**: AirDrop is Apple's file-sharing feature on iOS, macOS, iPadOS and visionOS that works over a wireless ad hoc network, so incoming transfers typically arrive before any app is opened. TLS certificate chains are the mechanism devices use to prove identity during the handshake, and BoringSSL is Google's fork of OpenSSL that Apple ships in a modified form. A "zero-click" attack means the victim does nothing at all — no tap, no link — which is why chaining a network-protocol flaw with a document-parser flaw for a sandbox escape is considered the most dangerous combination in mobile security, and why Apple's Lockdown Mode exists as an optional hardening setting.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can | Calif</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-25-airdrop-zero-click-tls-chain/">How a TLS Flaw Unlocked a Zero-Click iOS AirDrop Attack Chain</a></li>
<li><a href="https://onejailbreak.com/blog/calif-research-details-0-click-airdrop-chain-on-ios-27-3/">Calif Research Details 0-Click AirDrop Chain on iOS 27.3</a></li>

</ul>
</details>

**Discussion**: Commenters were struck by the team's pedigree, noting Stefan Esser's PHP security reputation alongside names like lcamtuf, Parisa Tabriz and Tavis Ormandy; others questioned why iOS's PDF viewer is so repeatedly exploitable and whether it should be better sandboxed. A recurring concern was whether the three withheld critical iOS exploits were reported to Apple, and several readers highlighted Lockdown Mode as a practical mitigation while noting the forged-identity aspect still works.

**Tags**: `#security`, `#iOS`, `#AirDrop`, `#TLS`, `#exploit`

---

<a id="item-3"></a>
## [Dutch court orders Meta to halt smart glasses sales in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

A Dutch court in summary proceedings (kort geding) ruled on December 24, 2026 that Meta must stop selling its camera-equipped smart glasses in the Netherlands, in a case brought by consumer association Consumentenbond along with advocacy groups Offlimits and The Firewall. The court reasoned that ordinary-looking glasses force bystanders to guess whether they are being filmed and to inspect for a tiny LED indicator, placing an unreasonable burden on the public. The ruling is one of the first to force a major AI wearable off a national market on bystander-privacy grounds, and it could set a precedent that shapes product design, LED signaling requirements, and market access for camera-equipped wearables across Europe. Because the reasoning targets the difficulty of distinguishing recording glasses from ordinary eyewear, it may push regulators and manufacturers toward stricter, more legible recording indicators. The order came from an expedited kort geding — a Dutch civil procedure for provisional measures where delay would cause irreparable harm — rather than a full trial, and the case also named Meta's eyewear partner EssilorLuxottica, owner of the Ray-Ban brand. The decision follows Meta's 2026 moves to tighten bystander privacy, including a feature that disables the camera if users tamper with the LED recording light.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**Background**: Meta's smart glasses, built with Ray-Ban maker EssilorLuxottica, embed cameras and AI assistants in frames that look much like ordinary eyewear, with a small LED meant to signal active recording. A kort geding is a fast-track Dutch court procedure used to obtain urgent provisional orders, and Dutch advocacy groups have used it repeatedly in privacy disputes. Consumer groups argue such devices undermine European privacy norms because bystanders cannot reliably tell when they are being recorded, and similar concerns have prompted guidelines in South Korea and proposed public-space restrictions in Norway.

<details><summary>References</summary>
<ul>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy ...</a></li>
<li><a href="https://www.rnz.co.nz/news/world/3356518/meta-ordered-to-halt-sales-of-smart-glasses-in-the-netherlands">Meta ordered to halt sales of smart glasses in the Netherlands | RNZ</a></li>
<li><a href="https://globallawexperts.com/summary-proceedings-netherlands/">Summary Proceedings Netherlands | Global Law Experts</a></li>

</ul>
</details>

**Discussion**: Commenters were largely sympathetic to the ruling, with one praising the judge's reasoning about shifting the burden of vigilance onto bystanders, while others questioned consistency — asking why shops' CCTV, phone cameras, or cameras in shirt pockets are not treated the same way and whether businesses get special rights. Several added legal context, noting that secretly filming strangers in public or recording audio is already a criminal matter under Dutch law (Art. 139a–b, 441b), and one pointed out that Luxottica and the popular Ray-Ban brand were also sued but barely mentioned in the judgment.

**Tags**: `#privacy`, `#surveillance`, `#smart-glasses`, `#regulation`, `#Meta`

---

<a id="item-4"></a>
## [Nvidia Plans to Become a Frontier AI Model Company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

Jensen Huang announced that Nvidia intends to become a frontier AI model company, competing directly with its own largest customers like OpenAI and Anthropic. He also framed a shift toward a subscription, hardware-as-a-service model, saying Nvidia will retain ownership of its chips "wherever there are questions" about end use. The world's dominant AI hardware vendor is signaling vertical integration into frontier model development and a move from one-time chip sales to recurring rental revenue, a major shift for the entire AI supply chain. It also creates acute channel conflict with customers who are simultaneously Nvidia's biggest buyers and its potential rivals in model building. Huang tied the subscription model to new market and regulatory demand for tracking chip end-use, and extended it to ownership claims along the entire supply chain rather than mere location verification. Nvidia has already rolled out GPU location-verification telemetry for H100/H200 chips and requires non-U.S. neocloud providers to install GPU tracking software to verify chip identity and location.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**Background**: Frontier AI models are the most advanced general-purpose models at or near the leading edge of AI development, capable of reasoning, multimodal generation, and agentic workflows; building them requires enormous compute and data, which is why Nvidia's chips underpin nearly all leading labs. Hardware-as-a-service (also called GPU-as-a-Service) replaces buying physical GPUs with renting compute by the hour, token, or subscription, with the provider handling maintenance, cooling, and drivers. Nvidia's move comes amid tightening U.S. export controls, which have pushed it to deploy chip-tracking technology to prove where its GPUs physically are.

<details><summary>References</summary>
<ul>
<li><a href="https://news.crashbytes.com/analysis/2025-12-10-nvidia-gpu-geolocation-tracking-export-controls">Nvidia Rolls Out GPU Location Tracking to Combat $160M AI Chip ...</a></li>
<li><a href="https://stocktwits.com/news-articles/markets/equity/nvidia-overhauls-export-compliance-ahead-of-jensen-huang-congressional-scrutiny-in-washington/cNR4SbbR9FC">Nvidia Overhauls Export Compliance Ahead Of Jensen...</a></li>
<li><a href="https://www.spheron.network/blog/gpu-as-a-service/">GPU as a Service (GPUaaS): Pricing Models and Providers | Spheron</a></li>
<li><a href="https://www.nvidia.com/en-us/glossary/frontier-models/">What Are Frontier AI Models and How They Work - NVIDIA</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly skeptical yet impressed by the strategic pivot: many saw Huang as cleverly turning export-control tracking requirements into a new growth engine, while others worried about channel conflict with OpenAI and Anthropic, echoing how 3dfx once competed with its own customers. Several flagged the robotics case as compelling because factories want on-site inference for latency, safety, and continuity reasons, and one argued the biggest barrier to Nvidia becoming a frontier lab is talent, since the small pool of frontier-training researchers is largely aligned with AI-safety culture at rivals.

**Tags**: `#nvidia`, `#ai-models`, `#business-strategy`, `#hardware-as-a-service`, `#robotics`

---