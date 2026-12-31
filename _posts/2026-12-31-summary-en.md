---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 30 items, 5 important content pieces were selected

---

1. [NIST Crypto Transitions Page Sets Post-Quantum Deprecation Timelines](#item-1) ⭐️ 8.0/10
2. [Ladybird Independent Browser Engine Ships First Windows Alpha](#item-2) ⭐️ 8.0/10
3. [Rust project agent-wechat reimplements WeChat's native protocol from scratch](#item-3) ⭐️ 8.0/10
4. [UK to Ban Under-16s From Major Social Media Starting May 26, 2027](#item-4) ⭐️ 8.0/10
5. [Eight Tech Giants Jointly Back U.S. Post-Quantum Cryptography Guidance](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [NIST Crypto Transitions Page Sets Post-Quantum Deprecation Timelines](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST's Cryptographic Algorithm Transitions project page now lays out concrete milestones for retiring quantum-vulnerable cryptography, notably marking RSA and elliptic-curve cryptography on P-384 and larger curves as deprecated after December 31, 2028, and it publishes the timelines in a machine-readable JSON feed. The page pairs these deadlines with the approved post-quantum replacements and gives organizations a single reference for when NIST approval for each algorithm or parameter set ends. These deadlines affect anyone operating TLS, SSH, code signing, or JWT/PKI infrastructure, because federal deprecation dates tend to become de facto global migration targets for vendors and enterprises. With the replacement standards ML-KEM, ML-DSA, and SLH-DSA already finalized, the transition is now a scheduling and inventory problem rather than a research question, and the 2028 milestone is far tighter than the 2030/2035 window described in NIST IR 8547. The page distinguishes between algorithms being deprecated (approval withdrawn but still permitted for legacy use with risk acceptance) and later disallowed outright, and NIST IR 8547 describes a broader 2030 deprecation and 2035 disallowance window for quantum-vulnerable public-key algorithms. The migration targets are the three finalized PQC standards: ML-KEM (formerly Kyber) for key encapsulation, ML-DSA (formerly Dilithium) for signatures, and SLH-DSA (formerly SPHINCS+) for hash-based signatures, all of which carry larger keys and signatures than the RSA and ECC they replace.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, which would be able to break RSA and elliptic-curve schemes via Shor's algorithm. NIST ran a multi-year standardization process and finalized its first PQC standards (FIPS 203, 204, and 205) in 2024, and it now uses its crypto transitions project to schedule when older approved algorithms stop being acceptable. NIST IR 8547 is the accompanying transition report that sets the overall deprecation and disallowance windows for quantum-vulnerable algorithms in US federal systems.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post-Quantum Cryptography Standards</a></li>
<li><a href="https://shattered.io/ml-kem-ml-dsa-slh-dsa-compared-2026/">ML-KEM vs ML-DSA vs SLH-DSA: NIST PQC Compared [2026]</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly skeptical that the timelines are aggressive enough, with one arguing that setting multi-year migration deadlines no longer makes sense in a fast-moving threat environment where the risk is binary. Others noted the page mostly restates existing expectations except for the notably aggressive push to go fully post-quantum rather than to larger curves, speculated that more concrete announcements would come in mid-January, and praised the JSON feed as a useful canary to monitor. Several readers asked for plain-language guidance on which algorithms to pick today for SSH keys and JWTs, and one raised concern about political instability affecting critical government cryptographic work.

**Tags**: `#post-quantum-cryptography`, `#NIST`, `#security-standards`, `#cryptography`, `#migration-timelines`

---

<a id="item-2"></a>
## [Ladybird Independent Browser Engine Ships First Windows Alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird, the browser engine built entirely from scratch by the non-profit Ladybird Browser Initiative, has published its first alpha build for Windows, extending availability beyond macOS and Linux. The project's site now lists alpha builds for all three desktop platforms, though the team continues to warn that it is alpha software that may crash or fail to render some sites. Ladybird is the first genuinely new independent browser engine in years, not derived from Chromium, Gecko or WebKit, so Windows support opens it to the vast majority of desktop users and to developers who want a non-Chromium engine for embedding. A viable third engine matters for web-platform diversity, since the browser market is otherwise dominated by Chromium with Firefox as the only significant alternative. The engine uses its own rendering engine and JavaScript interpreter with WebAssembly support, is licensed under BSD 2-Clause, and is backed by a 501(c)(3) non-profit that explicitly promises no default search deals, crypto tokens, or other user monetization. Community testing on macOS suggests rendering is competitive but slightly behind Chrome on heavy canvas and WebAssembly workloads, and Firefox-signed extensions such as uBlock Origin reportedly install and work.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**Background**: Browser engines are the core software that turns HTML, CSS and JavaScript into pixels; today nearly all browsers rely on one of three engines — Chromium's Blink, Mozilla's Gecko, or Apple's WebKit. Ladybird started as a small project and evolved into an independent engine written from scratch, without reusing code from any of those engines, maintained by a non-profit rather than an advertising or platform company. Windows is the largest desktop platform, and embedding engines in desktop apps (for example Chromium Embedded Framework inside Electron-style applications) is a major use case that has so far lacked a mature non-Chromium option.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_(web_browser)">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic but divided on strategy: one argued that switching away from Firefox would only fragment an already thin non-corporate browser market, while another called Ladybird the first non-Chromium engine genuinely well suited to embedding, citing its performance, small runtime, APIs and license, and predicting Ladybird-based variants of Electron and Tauri. Others shared hands-on impressions — slightly slower heavy canvas and WebAssembly pages than Chrome on macOS, working uBlock Origin support, and memory figures ranging from 112 MB when empty to roughly 1.5 GB with five or six heavy sites — with memory reportedly being released quickly after tabs close.

**Tags**: `#browsers`, `#ladybird`, `#browser-engine`, `#open-source`, `#windows`, `#web-platform`

---

<a id="item-3"></a>
## [Rust project agent-wechat reimplements WeChat's native protocol from scratch](https://t.me/zaihuapd/46105) ⭐️ 8.0/10

A GitHub project called agent-wechat has emerged that reimplements WeChat's native protocol stack from scratch in pure Rust, without relying on the official client, DLL hooks, or RPA automation. The project claims coverage of 1:1 and group audio/video calls, SILK voice messages, Channels video, Moments, favorites and notes, transfers and red packets, official accounts, and mini programs, along with in-place read/write access to WeChat's official Linux encrypted database. If it holds up, this is a rare clean-room reimplementation of a major closed messaging platform's protocol, which could enable fully independent cross-platform WeChat clients and third-party tooling instead of fragile hook- or UI-automation-based workarounds. It also makes WeChat's protocol and database internals far more accessible to security researchers, while raising obvious legal and terms-of-service questions. The implementation is pure Rust with no OpenSSL dependency and can even be compiled to WASM for reuse by third parties, and the same unified backend powers a native cross-platform desktop app, a CLI, and HTTP/SSE/WebSocket interfaces. The project reports in-place read/write of the official Linux encrypted database, the trickiest part of which is handling the SQLCipher-encrypted storage and its key.

telegram · zaihuapd · Dec 30, 10:42

**Background**: WeChat's client-server traffic is protected by MMTLS, a proprietary TLS-like stack that Tencent developed based on a TLS 1.3 draft to encrypt essentially all network communication between the client and server; reproducing it from scratch is the core of any independent client. Voice messages use SILK, an audio codec originally developed by Skype Limited that later influenced the Opus standard, so a standalone client must implement SILK decoding itself. On Linux, WeChat stores local chat data in SQLCipher-encrypted SQLite databases (AES-256 with HMAC-SHA512 integrity checks), which is why reading them requires handling both the encryption layer and its keys.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/WeMobileDev/article/blob/master/基于TLS1.3的微信安全通信协议mmtls介绍.md">article/基于 TLS 1.3的 微 信 安全通 信 协 议 mmtls 介绍.md at master...</a></li>
<li><a href="https://zh.wikipedia.org/zh-hans/SILK">SILK - 维基百科，自由的百科全书 - zh.wikipedia.org</a></li>
<li><a href="https://www.xugj520.cn/archives/wechat-database-decryption-sqlcipher-hacking.html">微 信 聊天记录彻底 解 锁实战：破 解 SQLCipher ... | 高效码农</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#reverse-engineering`, `#WeChat`, `#protocol-implementation`, `#open-source`

---

<a id="item-4"></a>
## [UK to Ban Under-16s From Major Social Media Starting May 26, 2027](https://t.me/zaihuapd/46112) ⭐️ 8.0/10

The UK government announced on December 7 that from May 26, 2027, children under 16 will be barred from major social platforms including YouTube, X, Facebook, Instagram, TikTok and Snapchat. Platforms covered by the ban will be required to deploy "highly effective" age assurance measures, with non-compliant services facing fines of up to 10% of global turnover. This is one of the strictest national under-16 social media bans to date and directly targets global platforms with billions of users, effectively forcing them to rebuild sign-up and age-checking flows for the UK market. Because the penalty is calculated on worldwide turnover, the rule gives the UK regulator real leverage over how YouTube, Meta, TikTok and others design products for minors far beyond Britain. Ofcom will publish the final list of in-scope platforms on May 7, 2027, a few weeks before the ban takes effect, and only those listed services will have to apply the age-assurance requirements. Instant messaging, online games and music streaming services are exempt for now, and the government has signalled it also wants to avoid a "cliff-edge" when children turn 16 and suddenly gain access to the most addictive features.

telegram · zaihuapd · Dec 30, 15:23

**Background**: The ban builds on the UK's Online Safety Act, which already makes Ofcom responsible for enforcing child safety duties and for requiring "highly effective age assurance" — meaning age verification (such as ID or credit-card checks) or age estimation (such as facial age analysis from a selfie) that is genuinely reliable at separating children from adults. Under the Act, Ofcom can already impose fines of up to 10% of a company's global turnover for serious breaches. The new measures extend that framework from protecting children from harmful content to restricting their access to social media accounts altogether, with Ofcom saying the government has entrusted it and given it additional resources to deliver the restrictions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ofcom.org.uk/online-safety/protecting-children/ofcom-statement-on-social-media-restrictions-for-under-16s">Ofcom statement on social media restrictions for under-16s</a></li>
<li><a href="https://www.gov.uk/government/publications/fact-sheet-new-rules-to-protect-children-online/fact-sheet-new-rules-to-protect-children-online">Fact sheet: New rules to protect children online - GOV.UK</a></li>
<li><a href="https://www.ofcom.org.uk/siteassets/resources/documents/online-safety/enforcement/highly-effective-age-assurance--frequently-asked-questions-faq.pdf?v=393828">Highly Effective Age Assurance Frequently Asked ... - Ofcom</a></li>

</ul>
</details>

**Tags**: `#social media regulation`, `#age verification`, `#UK policy`, `#online safety`, `#platform compliance`

---

<a id="item-5"></a>
## [Eight Tech Giants Jointly Back U.S. Post-Quantum Cryptography Guidance](https://t.me/zaihuapd/46117) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle issued a joint statement strongly endorsing U.S. government guidance and urging organizations to adopt NIST post-quantum cryptography (PQC) algorithms and accelerate migration. The statement follows a December 1 NSA cybersecurity advisory telling National Security System operators to begin PQC migration immediately, starting with cryptographic asset inventories and upgrading to TLS 1.3. The endorsement comes from companies that collectively operate much of the world's cloud, browser, AI, and enterprise infrastructure, giving the migration push unusual weight across the broader internet ecosystem. It signals that quantum-safe security is moving from a long-term research topic to a concrete, near-term engineering requirement for governments and enterprises alike. The statement pledges that the signatories are working to help organizations and governments implement the change across the internet, and the NSA advisory it amplifies frames cryptographic asset inventory and TLS 1.3 adoption as the first practical steps. Notably, NIST's PQC standardization has already selected four primary algorithms announced in 2022 plus a fifth in 2025, so migration targets exist even though quantum computers capable of breaking current encryption remain years to decades away.

telegram · zaihuapd · Dec 31, 01:54

**Background**: Post-quantum cryptography refers to public-key algorithms designed to resist attacks from future quantum computers, which are expected to be able to break widely used schemes such as RSA and elliptic-curve cryptography. NIST has been running a global standardization effort to select these algorithms, producing the standards organizations are now being asked to adopt. The urgency is driven partly by "harvest now, decrypt later" risk: adversaries can record encrypted traffic today and decrypt it once quantum machines mature, which is why inventories of where cryptography is used and upgrades to modern protocols like TLS 1.3 matter now rather than later.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.nist.gov/pqc">Post-quantum cryptography | NIST</a></li>
<li><a href="https://www.ibm.com/think/topics/cryptographic-inventory">What is a cryptographic inventory? | IBM</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST standards`, `#security migration`, `#industry coalition`, `#TLS`

---