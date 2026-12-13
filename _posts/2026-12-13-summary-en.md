---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 24 items, 6 important content pieces were selected

---

1. [OpenAI preprint claims proofs of the abc conjecture and Extended Riemann Hypothesis, with ~100k lines of Lean](#item-1) ⭐️ 10.0/10
2. [MediaTek Wi-Fi AP driver flaws allow WPA2/WPA3 bypass and SAE key recovery](#item-2) ⭐️ 9.0/10
3. [Casey Handmer uses a sub-$100 GPU pipeline to find reused images in Alzheimer's papers](#item-3) ⭐️ 8.0/10
4. [Home Assistant 2026.12.2 Patches Critical orjson Vulnerability](#item-4) ⭐️ 8.0/10
5. [Japanese CA SECOM Issued 1.01 Million Certificates With Predictable Serial Numbers](#item-5) ⭐️ 8.0/10
6. [OpenAI launches GPT-6.3 Astra with native audio/video understanding and unchanged API pricing](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI preprint claims proofs of the abc conjecture and Extended Riemann Hypothesis, with ~100k lines of Lean](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI has posted a preprint on its GitHub math repository, dated December 11, 2026, claiming proofs of the abc conjecture together with a proof of the Extended Riemann Hypothesis. The paper ships with a large accompanying Lean formalization — roughly 100,000 lines in total, about 27,000 for the abc material and 70,000 for the transcendence-related results, excluding mathlib. If the proofs hold up, they would settle two of the most famous open problems in number theory, and the fact that they arrive as machine-checkable Lean code rather than prose signals a real shift in how frontier mathematics is produced and verified. It also intensifies competition among AI labs and mathematicians racing to claim major results. The preprint reportedly proves the Extended Riemann Hypothesis, which implies the classical Riemann Hypothesis, and commenters note it appears independent of the separate GRH proof Levent Alpöge attributed to Claude earlier. A GitHub history note credits Alpöge and a colleague with Claude-assisted results on related problem families (383 and 384) announced on December 7, 2026, while emphasizing OpenAI's distinct approach connecting number theory to the Euclidean geometry of tensors. The key caveat is that a Lean formalization still rests on the correctness of its statements and any axioms or unproven inputs, so independent review is essential.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**Background**: The abc conjecture, posed by Joseph Oesterlé and David Masser in 1985, concerns triples of positive integers a + b = c and predicts that c cannot be much larger than the product of the distinct prime factors of a, b and c. The Riemann Hypothesis says all non-trivial zeros of the zeta function lie on a single critical line, and the Extended Riemann Hypothesis generalizes this to the Dedekind zeta-functions of number fields, which also implies the classical statement. Lean is a proof assistant in which theorems are written as code and checked by a machine, with a shared library called mathlib; formalizing a result in Lean gives a very high degree of confidence that the proof is correct, provided the underlying definitions faithfully capture the intended statement.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters highlighted that this release gives two apparently independent proofs of the Riemann Hypothesis within roughly three weeks, and questioned why Levent Alpöge pre-announced a solution without releasing it, calling it sloppy and an invitation for rivals to race ahead. Others dug into the formalization itself, breaking down the ~100k-line Lean proof into its ABC and transcendence components, and one compared the moment to the early, oddly structured output of "vibe coding" that later matured into something genuinely useful.

**Tags**: `#mathematics`, `#abc-conjecture`, `#Riemann-hypothesis`, `#Lean-theorem-proving`, `#AI-for-math`

---

<a id="item-2"></a>
## [MediaTek Wi-Fi AP driver flaws allow WPA2/WPA3 bypass and SAE key recovery](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

Security researcher Mohammed al-Ramadany disclosed on December 12 a set of severe vulnerabilities in MediaTek's proprietary mt_wifi access-point driver, including a two-step authentication bypass that lets an attacker join WPA2 and WPA3 networks without the password, recovery of WPA3 SAE session keys, and a pre-authentication denial of service that can reboot the router. He demonstrated the flaws on a GL.iNet GL-MT6000 and said every firmware version he examined was still unpatched. MediaTek's Wi-Fi chipsets power a very large share of the world's routers and access points, including models from GL.iNet, ASUS, Xiaomi, TP-Link and Cudy, and are heavily used in the OpenWrt ecosystem, so a pre-authentication bypass in this driver puts an enormous installed base at risk. Because the flaws are exploitable before any credential is exchanged, ordinary users cannot defend themselves by choosing a strong Wi-Fi password. The disclosure describes the WPA2/WPA3 authentication bypass as a two-step procedure and states that the WPA3 attack can additionally recover session keys, while the denial of service requires no prior authentication at all. The affected code is MediaTek's closed-source mt_wifi driver shipped in vendor firmware, and the write-up does not mention a CVE identifier or an official patch from MediaTek at the time of posting.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**Background**: WPA3 replaces WPA2's pre-shared-key handshake with SAE (Simultaneous Authentication of Equals, also called Dragonfly), which is designed to resist offline dictionary attacks on the Wi-Fi password; a flaw that lets an attacker recover the resulting session key largely negates that protection. "Pre-authentication" means the attacker needs no valid credentials or prior association with the network, so any radio in range can launch the attack. MediaTek's mt_wifi is a proprietary driver bundled in vendor router firmware, distinct from the community mt76 driver that OpenWrt often uses, which means fixes depend on each manufacturer shipping updated firmware.

<details><summary>References</summary>
<ul>
<li><a href="https://www.systemdesign.academy/explained/mediatek-wifi-driver-vulnerabilities">MediaTek Wi-Fi driver flaws: WPA3 bypass explained</a></li>
<li><a href="https://forum.level1techs.com/t/mediatek-wifi-ap-vulnerability/262011">MediaTek wifi AP vulnerability - Science, Engineering ...</a></li>
<li><a href="https://xab.info/en/posts/mediatek-wi-fi-driver-vulnerability-routers">MediaTek Wi-Fi Driver Under Threat: Passwordless Connection ...</a></li>

</ul>
</details>

**Discussion**: Commenters see this as part of a pattern: one noted that a WPS authentication bypass from roughly 15 years ago also worked on routers where WPS was supposedly disabled. Others drew a parallel to a similar flaw in Broadcom's home-router Wi-Fi stack that allowed unauthenticated wireless attacks and reportedly received no CVE because Broadcom considered it unnecessary, while another commenter stressed that MediaTek is effectively the default supplier for APs and routers worldwide and is widely used by OpenWrt. One GL-MT6000 owner added a practical warning, reporting that SSH on the device was bound to all interfaces behind a default-ACCEPT firewall with password authentication enabled, leaving it exposed to the internet.

**Tags**: `#security`, `#wireless`, `#wpa3`, `#mediatek`, `#vulnerability-disclosure`

---

<a id="item-3"></a>
## [Casey Handmer uses a sub-$100 GPU pipeline to find reused images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer built a custom GPU image-matching pipeline that compared every image region against every other image region drawn from the same researcher's papers, flagging the same pixels appearing in two different publications while allowing for cropping, rescaling, rotation, mirroring, recolouring, and contrast inversion. The whole all-vs-all run cost under $100 in compute and took only a few days on a single GPU. The investigation shows that systematic image-integrity screening at literature scale is now cheap enough for an individual to do over a weekend, which puts pressure on journals and publishers who still do not run such checks on every submission. Findings like these directly affect confidence in Alzheimer's research, a field where image manipulation allegations have already damaged key papers and the conclusions built on them. The pipeline is scoped to a single researcher's output, not an all-vs-all sweep of the literature, and the author notes that retracted papers often lose their figure files while many NIH author manuscripts never had them, so the searchable corpus is incomplete. The approach is essentially brute-force feature/pixel matching that is explicitly tolerant of common figure transformations, which is what lets it catch reuse that simple duplicate-detection would miss.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Background**: Reusing or duplicating image regions across figures and papers — sometimes with rotation, mirroring, or contrast changes to disguise it — is one of the classic signatures of fabricated or manipulated research, and several high-profile Alzheimer's findings have been challenged on exactly these grounds. Journals have historically relied on manual reviewer scrutiny or commercial tools such as Proofig and ImageTwin, while researchers have long used perceptual hashing and near-duplicate image detection techniques from forensics and computer vision. Handmer's contribution is to apply that machinery as an unsupervised, GPU-accelerated batch process over a body of published work at a cost almost anyone can afford.

<details><summary>References</summary>
<ul>
<li><a href="https://casrai.org/guides/detecting-image-manipulation-in-figures">Detecting Image Manipulation in Figures — CASRAI</a></li>
<li><a href="https://www.proofig.com/image-manipulation-detection/">Scientific Image Manipulation Detection & Alteration Analysis ...</a></li>
<li><a href="https://app.cochat.ai/papers/10.1016/j.ipm.2025.104086">Effective near- duplicate image detection using perceptual hashing ...</a></li>

</ul>
</details>

**Discussion**: Commenters asked whether the same matching could be run all-vs-all across the entire literature rather than filtered by authorship, and noted that retracted papers typically lose their figure files and many NIH manuscripts never had them, limiting any corpus. Others praised the work's value but criticized the AI-assisted prose as a slog to read, and one commenter called the line "Care for the old is literally dimming the future of the young" morally more disturbing than the documented image scandal itself.

**Tags**: `#research-integrity`, `#image-forensics`, `#alzheimers-research`, `#scientific-publishing`, `#peer-review`

---

<a id="item-4"></a>
## [Home Assistant 2026.12.2 Patches Critical orjson Vulnerability](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant shipped version 2026.12.2 on December 11, 2026 as an out-of-band critical security update, closing a vulnerability that stemmed from unpatched flaws in the third-party orjson JSON library. All releases up to and including 2026.12.1 are affected, so users are urged to upgrade immediately. Home Assistant is one of the most widely deployed open-source home automation platforms, and many installations are exposed to the internet through remote-access features, so a remotely triggerable flaw in a core parsing dependency puts a large user base at risk. The case also highlights how a single low-level library used by thousands of Python projects can become a systemic supply-chain concern. The weaknesses were found in orjson itself; Trail of Bits documented that orjson 3.12.0, released August 14, 2026, refactored code but did not actually fix the issues, and independent testing showed code execution and access-control bypass were achievable. Because Home Assistant cannot fix the upstream library itself, the patch presumably constrains how untrusted JSON is parsed, and users running container or custom-config setups should verify backups before upgrading.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**Background**: orjson is a fast, third-party JSON library for Python that is widely used as a drop-in replacement for the standard json module because of its speed, and it supports dataclasses, datetimes, NumPy arrays and UUIDs. Home Assistant is a Python-based smart-home platform whose integrations constantly parse JSON from devices, cloud APIs and webhooks, meaning untrusted input flows through that library routinely. Security firm Trail of Bits discovered the flaws on July 25, 2026, emailed the maintainer on August 6, and published a public disclosure on December 10, 2026 — the day before this Home Assistant release.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://cybersecuritynews.com/python-json-library-orjson-flaws/">Critical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>
<li><a href="https://pypi.org/project/orjson/">Fast, correct Python JSON library supporting dataclasses, datetimes...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive about the upgrade experience, with one praising Home Assistant's one-click backup-and-upgrade flow, while another warned they lost all device names when jumping from 2026.9 in a Docker setup with an external config directory. Others corrected the framing of the story — noting the vulnerable versions are 2026.12.1 and earlier and that 2026.12.2 is the fix — and linked both the underlying orjson Hacker News thread and separate Nabu Casa news about remote-access security.

**Tags**: `#security`, `#vulnerabilities`, `#home-assistant`, `#orjson`, `#python`

---

<a id="item-5"></a>
## [Japanese CA SECOM Issued 1.01 Million Certificates With Predictable Serial Numbers](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 8.0/10

Mozilla disclosed in Bugzilla bug 2096366 on October 30, 2026 that the issuance environment of Japanese certificate authority SECOM Trust Systems seeded its random number generator with system startup time when producing certificate serial numbers, making roughly 1.01 million serial numbers insufficiently random and reproducible. SECOM replaced the generator and removed the time-dependent seed on November 5, 2026; certificates issued after that point are unaffected, but 143,179 of the affected certificates were still valid as of November 30. Serial numbers are expected to be unique and unpredictable per RFC 5280, so a publicly trusted CA shipping a startup-time-seeded RNG is a real trust-and-compliance failure that undermines assumptions used by certificate transparency logs, precertificate handling, and revocation tooling. Anyone running TLS, code signing, or S/MIME infrastructure that chains to SECOM roots may need to assess whether the affected certificates remain in service, and repeated failures of this kind can ultimately put a CA's inclusion in browser root programs at risk. The flaw makes serial numbers predictable and reproducible rather than exposing private keys, so the practical attack surface is narrower and centers on serial-number collisions, precertificate or CT-log manipulation, and fingerprinting of issuance timing. The issue was found by an independent third-party researcher rather than through SECOM's own audits, and only certificates issued before the November 5, 2026 fix are affected, leaving a long tail of roughly 143k still-valid certificates weeks after remediation.

telegram · zaihuapd · Dec 12, 13:39

**Background**: A certificate authority (CA) is an entity trusted by browsers and operating systems to vouch for the identity behind a public key, and it does so by signing X.509 certificates. Every X.509 certificate carries a serial number that must be unique within the issuing CA, which lets clients identify certificates in revocation lists and Certificate Transparency logs. Those serial numbers are supposed to come from a cryptographically strong random source; seeding a generator with a predictable value such as process startup time makes the output deterministic, a weakness previously documented in research on OpenSSL-generated X.509 serial numbers.

<details><summary>References</summary>
<ul>
<li><a href="https://onlinelibrary.wiley.com/doi/pdf/10.1155/2019/6013846">The Prediction of Serial Number in OpenSSL’s X.509 Certificate</a></li>
<li><a href="https://www.researchgate.net/publication/332823999_The_Prediction_of_Serial_Number_in_OpenSSL's_X509_Certificate">The Prediction of Serial Number in OpenSSL’s X.509 Certificate</a></li>

</ul>
</details>

**Tags**: `#security`, `#PKI`, `#TLS certificates`, `#vulnerability disclosure`, `#cryptography`

---

<a id="item-6"></a>
## [OpenAI launches GPT-6.3 Astra with native audio/video understanding and unchanged API pricing](https://t.me/zaihuapd/45738) ⭐️ 8.0/10

OpenAI has released its flagship GPT-6.3 Astra model to ChatGPT and Codex users on Plus, Pro, Business, Edu, and Enterprise plans as well as the API, with API pricing unchanged at $8 per million input tokens and $40 per million output tokens. The company says Astra is its first model that natively understands audio and video, offers 3x the usage limits of the previous generation for Plus, Pro, and Business users, runs 25% faster via API, and adds a Persistent mode. Native audio-video understanding could remove the need for separate transcription and frame-sampling pipelines, making it easier to build assistants that reason over meetings, videos, and live media. Keeping API prices flat while raising usage limits and speed could accelerate enterprise adoption and intensify competition among flagship multimodal models. The new Persistent mode reportedly lets Astra work on a single complex task for up to 24 hours, including code migrations, game development, or monitoring long-running jobs, and is exposed through Codex. The announcement itself is a short Telegram post without benchmarks, safety evaluations, or independent verification, so performance claims should be treated cautiously.

telegram · zaihuapd · Dec 13, 02:29

**Background**: Most multimodal models handle video by extracting still frames and transcribing the audio separately, which can lose motion, timing, and acoustic cues. GPT-6.3 Astra is described as perceiving motion and sound in video directly, a capability often called native audio-video understanding. Persistent mode is a Codex setting that gives the model much more time than its normal maximum reasoning effort, allowing it to question assumptions and improve across attempts on long multistep jobs. Codex is OpenAI's AI coding agent, available through the ChatGPT web app, CLI, desktop app, and IDE integrations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mindstudio.ai/blog/gpt-6-3-astra-video-audio-understanding">GPT-6.3 Astra's Native Audio-Video Perception, Explained</a></li>
<li><a href="https://developers.openai.com/api/docs/guides/persistent-reasoning">Persistent reasoning | OpenAI API</a></li>
<li><a href="https://cryptobriefing.com/openai-codex-persistent-mode-gpt-6-3-astra/">OpenAI details Persistent Mode for Codex running on GPT-6.3 Astra</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#GPT-6.3 Astra`, `#multimodal AI`, `#API pricing`, `#model release`

---