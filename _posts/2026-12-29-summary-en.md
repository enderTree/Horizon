---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 31 items, 6 important content pieces were selected

---

1. [Anthropic Removes Hidden "Fraud Prevention" Fingerprinting Test from Claude Desktop](#item-1) ⭐️ 9.0/10
2. [Ansible's official Galaxy registry breached via exploited zero-day](#item-2) ⭐️ 8.0/10
3. [Morris Worm's original source code recovered after 38 years](#item-3) ⭐️ 8.0/10
4. [Linux man-pages project halts maintenance over funding shortfall](#item-4) ⭐️ 8.0/10
5. [China's First AI Law Draft Submitted to NPC Standing Committee](#item-5) ⭐️ 8.0/10
6. [Critical Cacti Flaw Allows Unauthenticated Admin Account Creation Under Specific nginx Configs](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anthropic Removes Hidden "Fraud Prevention" Fingerprinting Test from Claude Desktop](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 9.0/10

Anthropic published a support note stating it has removed a hidden "fraud prevention" test from Claude Desktop that ran between December 15 and 27 on fewer than 10% of Free, Pro, Max, and Ultra accounts, and said it is deleting the data collected. The test gathered hashed device identifiers — machine IDs, hardware serial numbers, and TPM public keys — that were scrambled on the user's machine before being reported. The episode has become a major trust and privacy controversy for a leading AI lab: users discovered the covert data collection themselves rather than being told about it, raising hard questions about consent and disclosure for desktop AI clients that increasingly run with deep system-level access. How Anthropic handles the fallout will shape expectations for transparency across the AI industry and could draw regulatory attention, particularly in the EU. Anthropic says the collected details "varied by device" and describes only what the reports "included," which critics read as an admission that the full scope may not have been disclosed. Commenters also highlighted that the FAQ asks "Was my account included?" without giving individuals any way to determine the answer, and that the support note contains no apology or acknowledgment of wrongdoing.

hackernews · matthieu_bl · Dec 29, 01:18 · [Discussion](https://news.ycombinator.com/item?id=51097445)

**Background**: Device fingerprinting is a fraud-prevention technique that combines hardware and software attributes — machine IDs, serial numbers, security-chip keys — into a stable identifier so a service can recognize the same device across sessions. In fraud and account security it is normally used as a risk signal rather than a standalone authenticator, and the data is often hashed so the raw values are not transmitted. Because these attributes are largely fixed, fingerprinting is powerful for spotting abusive accounts but also raises consent and transparency concerns, especially under EU privacy rules.

<details><summary>References</summary>
<ul>
<li><a href="https://nhimg.org/articles/device-fingerprinting-for-fraud-detection-privacy-and-trust-tradeoffs/">Device fingerprinting for fraud detection: privacy and trust ...</a></li>
<li><a href="https://docs.seon.io/knowledge-base/device-intelligence/understanding-hashes-device-identification-with-seons-device-intelligence">Understanding Hashes: Device Identification with SEON's ...</a></li>
<li><a href="https://seon.io/resources/device-fingerprinting/">Device Fingerprinting : How It Stops Fraud | SEON</a></li>

</ul>
</details>

**Discussion**: Commenters were overwhelmingly critical, calling the FAQ wording evasive — noting that Anthropic poses the question "Was my account included?" and then never answers it, and that listing what data collection "included" implies the full scope remains unknown. Many framed the takedown as damage control prompted only by discovery, pointing to an earlier 768-comment thread titled "Anthropic engineer confirms putting a trojan in Claude Desktop" and demanding an apology and regulatory action in the EU.

**Tags**: `#privacy`, `#Anthropic`, `#Claude`, `#device-fingerprinting`, `#security`

---

<a id="item-2"></a>
## [Ansible's official Galaxy registry breached via exploited zero-day](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Lava Security disclosed that an exploited zero-day in Ansible's official Galaxy registry allowed an attacker to compromise the registry, with the attack taking place on December 7. The company issued guidance urging organizations that pulled collections from Galaxy since that date — directly or via a mirror or cache — to verify the integrity of what they downloaded. Ansible Galaxy is the default source of collections and roles for a very large share of infrastructure automation pipelines, so a registry compromise can propagate malicious or tampered code straight into production environments. The incident highlights how package registries — the "factory" of the open-source supply chain — have become a high-value target, and it pushed many teams to re-evaluate mirroring, self-hosting, and signature verification practices. The exposure window begins December 7, and verification obligations extend to anyone who fetched content through a mirror or cache, not just direct Galaxy users; the Ansible documentation notes that `ansible-galaxy` supports GPG signature verification, though it can be disabled when installing from a Galaxy server. Community members have also circulated commands for enumerating which collections and roles are installed, at what versions, from which source, and on what date, to scope potential exposure.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**Background**: Ansible is an open-source configuration-management and automation tool, and Ansible Galaxy is its official registry where users download reusable "collections" and "roles" — bundles of modules, plugins, and playbooks that are pulled automatically by automation pipelines. A supply-chain attack works by compromising such a registry or package rather than an individual target, letting attackers ship malicious code to every downstream consumer at once. Registry compromises have become a recurring theme in open-source security, and in response many organizations run internal mirrors or private Galaxy servers to reduce dependence on the public registry.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://docs.ansible.com/projects/ansible/latest/cli/ansible-galaxy.html">ansible -galaxy — Ansible Community Documentation</a></li>
<li><a href="https://derscanner.com/blog/11-examples-of-supply-chain-attacks">11 Supply Chain Attack Examples and How to Prevent Them</a></li>

</ul>
</details>

**Discussion**: Commenters broadly treated the incident as a signal that package-manager repositories are currently the highest-risk surface, with several saying they plan to tighten self-hosted services behind a VPN. One user cross-posted commands for auditing which collections are installed, their versions, paths, sources, and install dates to the Ansible forum after an earlier comment was apparently removed, while a newer learner asked the fundamental question of how developers can tell a downloaded package is safe at all. A more philosophical thread argued that AI lowers the barrier to circumventing protections designed for an older threat landscape.

**Tags**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#incident-response`

---

<a id="item-3"></a>
## [Morris Worm's original source code recovered after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 8.0/10

A researcher at Stratosphere IPS recounts tracking down and recovering the original source code of the 1988 Morris Worm, publishing the story on December 26, 2026. Starting from the premise that someone somewhere still had a copy, the author compiled a list of more than 30 people involved in the 1988 analysis and wrote to all of them until the code was located, ending with a recovered archive containing files such as crack.c, hit.c, hosts.c, wds.c and zs.c. The Morris Worm is widely regarded as the first major internet worm and the incident that prompted the creation of CERT and the first conviction under the US Computer Fraud and Abuse Act, so an authentic copy of its source is a rare primary artifact for security researchers and internet historians. Having the actual code rather than second-hand reconstructions lets analysts verify how its propagation mechanisms really worked. The recovered archive unpacks into a thing.dir directory with a Makefile and C sources, and copies have been posted publicly at archive.org. Commenters noted two gaps in the account: no evident attempt to contact Robert Morris himself, and no Freedom of Information Act requests to the government agencies that analyzed the worm in 1988.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**Background**: On November 2, 1988, a self-replicating program written by Cornell graduate student Robert T. Morris spread across VAX and Sun-3 machines running Berkeley UNIX (4.2/4.3 BSD), reportedly disabling roughly 6,000 of the then-connected machines — about 10% of the internet at the time. It exploited three vectors: a debug-mode backdoor in Sendmail, a buffer overflow in the fingerd service caused by unsafe use of gets(), and weak or reused passwords plus trust relationships between hosts. Because the worm crashed machines through runaway re-infection rather than destroying data, and because Morris became a prominent figure who later co-founded ViaWeb and Y Combinator with Paul Graham, the episode remains a canonical case study in both malware design and computer ethics.

<details><summary>References</summary>
<ul>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm 's original source code , after 38...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://breachroad.com/en/blog/morris-worm-1988/">Morris Worm (1988): How It Worked and What It Broke</a></li>

</ul>
</details>

**Discussion**: Commenters added useful context, linking the archive.org release of the code and noting that the worm's namesake Robert T. Morris later co-founded ViaWeb and Y Combinator with Paul Graham. Others pushed back on the reporting itself, questioning why the author apparently never contacted Morris, whether FOIA requests to the three-letter agencies were attempted, and complaining about AI-padded prose. A newcomer to cybersecurity also asked whether such decades-old incidents are still instructive for today's developers.

**Tags**: `#cybersecurity`, `#Morris Worm`, `#historical source code`, `#malware analysis`, `#internet history`

---

<a id="item-4"></a>
## [Linux man-pages project halts maintenance over funding shortfall](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project, the canonical collection of manual pages documenting Linux system calls, library interfaces, and kernel behavior, has stopped being maintained because of a lack of funding, according to a message posted on an LWN mailing list. The announcement means no one is currently responsible for reviewing and merging updates to the core documentation that ships with virtually every Linux distribution. Man pages are the primary in-system reference developers consult when writing against Linux syscalls and C library interfaces, so losing a dedicated maintainer puts a foundational, community-wide documentation asset at risk of drifting out of sync with the kernel. It also highlights how much critical open-source infrastructure depends on a small number of unpaid or precariously funded individuals. Michael Kerrisk maintained the project from 2004 to 2021 before handing it to a successor, whose departure left it without an active maintainer. Community members note that the pages are treated as declarative design documentation—precisely the kind of curated, human-authored reference that many developers argue AI models should not write on their own, even though rapid advances in AI-generated text are increasingly cited as a substitute.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**Background**: A man page is the standard form of software documentation on Unix and Unix-like systems, viewable with the `man` command; on Linux, the Linux man-pages project maintains the pages covering syscalls, library functions, and configuration files such as procfs. Syscalls are the numbered kernel entry points that programs use to request services from the operating system, and their semantics are documented almost entirely through these pages and the kernel source. Open-source maintainer funding—direct payment for ongoing security, stability, and upkeep work—remains scarce and often informal, which is why documentation projects are especially vulnerable.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://nhimg.org/glossary/open-source-maintainer-funding/">What Is Open Source Maintainer Funding? Definition</a></li>

</ul>
</details>

**Discussion**: Commenters broadly framed the halt as a catastrophe for the ecosystem, with many observing that documentation and technical-writing roles were among the hardest hit by AI, leaving laid-off writers unable to find new work. Several developers argued that curated, declarative documentation is exactly what AI should not replace—one describing a dedicated `concepts/` directory that agents may read but never write—while others shared nostalgia for the clarity of Kerrisk-era pages and the days when reading a man page was enough to solve a problem.

**Tags**: `#linux`, `#documentation`, `#open-source`, `#maintenance`, `#funding`

---

<a id="item-5"></a>
## [China's First AI Law Draft Submitted to NPC Standing Committee](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

On December 28, the draft of the PRC Artificial Intelligence Law was submitted for its first deliberation at the 26th session of the 14th NPC Standing Committee. The draft spans 6 chapters and 81 articles, covering AI development, governance, international cooperation and legal liability, while reserving institutional space for sector-specific application rules. This is China's first foundational, comprehensive national AI law, and if enacted it would reshape compliance obligations for developers and deployers across the world's second-largest AI ecosystem. Its tiered, risk-classified and dynamically adaptive regulatory model signals a flexible posture that leaves room for sector-specific rules to be layered on later. The draft emphasizes coordinating development and security, establishes a national AI coordination mechanism, an efficient collaborative innovation system, and a safety risk prevention system covering the full AI lifecycle. It also creates a tiered and classified governance mechanism with special provisions for key AI, and defines legal liability for failing to perform safety obligations that cause risks or serious consequences.

telegram · zaihuapd · Dec 28, 08:18

**Background**: China has so far governed AI through departmental rules and interim measures, such as rules on generative AI services, rather than a single national statute. Under China's legislative practice, a draft submitted to the NPC Standing Committee is typically reviewed over multiple readings and revised before adoption, so this first reading is an early step rather than a final text. The law would sit as the basic, overarching statute above existing sector-specific regulations.

<details><summary>References</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/中华人民共和国人工智能法">中华人民共和国人工智能法 - 维基百科，自由的百科全书</a></li>
<li><a href="https://cn.chinadaily.com.cn/a/202612/28/WS6b31f9c5e4b0e14252fd38fc.html">人 工智能 法 草 案 提请 全 国 人 大 常 委 会 会 议 初 次 审 议 - 中 国 日报网</a></li>
<li><a href="https://news.qq.com/rain/a/20261228A0906M00">人工智能法草案提请全国人大常委会初次审议 共6章81条构建分级分类治...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China policy`, `#AI governance`, `#AI safety`, `#legislation`

---

<a id="item-6"></a>
## [Critical Cacti Flaw Allows Unauthenticated Admin Account Creation Under Specific nginx Configs](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti versions 1.2.0 through 1.2.31 are vulnerable to a CVSS 9.8-severity flaw that lets an unauthenticated attacker create a persistent administrator account when nginx forwards requests to PHP-FPM without first verifying that the requested file exists. The advisory, tracked as GHSA-qpc4-4j9q-wc9g, notes that public proof-of-concept code is available and that no patched release exists yet; no CVE ID has been assigned and no in-the-wild exploitation has been confirmed. Cacti is widely deployed for network monitoring, and gaining admin access typically exposes stored SNMP community strings and device credentials, giving attackers a path from a monitoring server into managed network devices. Because exploit code is public and no patch is available, administrators must mitigate through configuration changes rather than waiting for an update. The researchers reproduced the issue in a lab and identified three nginx configurations that block the attack, with recommended mitigations including restricting access to the Cacti interface, adding a file-existence check to the PHP location block, or setting cgi.fix_pathinfo=0 in php.ini. Defenders are also advised to audit existing Cacti user accounts and review stored SNMP community strings for signs of tampering.

telegram · zaihuapd · Dec 28, 13:57

**Background**: Cacti is an open-source network monitoring and graphing tool that polls routers, switches, and servers using SNMP, and SNMP community strings function as the shared credentials for accessing those devices' management planes — which is why an admin-level compromise of Cacti is a serious pivot point. The underlying issue is a classic nginx plus PHP-FPM misconfiguration class: when nginx passes a URI to PHP-FPM without checking that the file actually exists and PHP's cgi.fix_pathinfo is enabled, PHP may resolve and execute a path that the web server never intended to expose, a pattern previously seen in the CVE-2019-11043 PATH_INFO flaw. The standard hardening advice for such setups is to use try_files in the PHP location block and set cgi.fix_pathinfo=0, since either control alone prevents the trailing-path abuse.

<details><summary>References</summary>
<ul>
<li><a href="https://www.f5.com/company/blog/nginx/php-fpm-cve-2019-11043-vulnerability-nginx">Addressing the PHP-FPM Vulnerability (CVE-2019-11043) with NGINX</a></li>
<li><a href="https://blog.rottenwifi.com/how-to-find-and-set-cgi-fix_pathinfo-in-php-ini-for-nginx/">cgi . fix _ pathinfo in php.ini for Nginx : Set It to 0 and Verify PHP - FPM</a></li>
<li><a href="https://www.paessler.com/it-explained/what-is-an-snmp-community-string">What is an “SNMP Community String”? – IT Explained | PRTG SNMP Community String: What It Is & How to Secure It SNMP Community Strings Tutorial and Monitoring Tool Automation SNMP Options - Cacti Documentation SNMP… Strings Attached! - Black Hills Information Security</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#cacti`, `#nginx`, `#php-fpm`, `#unauthenticated-admin-creation`

---