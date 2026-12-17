---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 43 items, 5 important content pieces were selected

---

1. [DirtyWrap kTLS flaw grants root on every Linux kernel since v4.20](#item-1) ⭐️ 9.0/10
2. [Anna's Archive, the Shadow Library Metasearch Engine, Reportedly Shuts Down](#item-2) ⭐️ 8.0/10
3. ['Own Your Phone' Manifesto Demands Legal Rights Over Post-Sale Code Execution](#item-3) ⭐️ 8.0/10
4. [Oracle Patches Oracle24Shell, a 24-Year-Old Pre-Auth RCE in XML DB](#item-4) ⭐️ 8.0/10
5. [Chinese Teams Report 270 K Superconductivity in La-Sc Hydrides, Two Nature Papers](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [DirtyWrap kTLS flaw grants root on every Linux kernel since v4.20](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 9.0/10

Security researcher Juan Agustin Niccolini publicly disclosed "Dirty Wrap" (CVE-2026-145930), a bug in the Linux kernel's TLS module (net/tls, kTLS) that lets any local user alter the cached contents of files they can only read, and used it to rewrite the `su` binary in memory to become root. The exploit works out of the box, covers kernels from v4.20 (2018) through v7.4-rc6 plus some backports such as RHEL 8.10, and was verified on the default configurations of six major distribution families including RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8-10, Debian 12/13 and Ubuntu 24.04. Virtually every Linux system deployed since 2018 is affected under default configurations, and at the time of disclosure no kernel release contained a fix, leaving a very broad window of exposure for servers, desktops and cloud hosts. The author also reports escaping a default Docker container with no mounts and no added capabilities to reach root on the host under Ubuntu 22.04 and 24.04, which puts container-based multi-tenant isolation at risk. Exploitation requires local code execution and the tls module to be loaded, so it is not remotely triggerable; RHEL/CentOS 6 and 7 are unaffected, Ubuntu 26.04 is generally hard to exploit because it restricts loading the tls module, and Android is not typically affected since kTLS is usually not enabled there. The write-up notes the reported container escape depends on the host having the tls module loaded, and there was no patched kernel release yet when the discussion took place.

hackernews · MarcScott · Dec 17, 00:04 · [Discussion](https://news.ycombinator.com/item?id=50928210)

**Background**: kTLS (Kernel TLS) is Linux's in-kernel TLS record layer: instead of encrypting traffic entirely in userspace with libraries such as OpenSSL, it moves the record layer into the kernel and can even hand crypto off to NIC hardware, enabling zero-copy HTTPS and line-rate VPN relays. Because kTLS operates directly on page cache pages of files being transmitted (for example via sendfile/splice), a logic bug in that module can turn into a "write to read-only page cache" primitive — the same bug class popularized by Dirty Pipe and Dirty COW. Such primitives are especially dangerous because they allow tampering with root-owned read-only binaries like `su` in memory, yielding privilege escalation without any kernel memory corruption race.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux 'Dirty Wrap' Exploit Lets Unprivileged Users Gain Root ...</a></li>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap: any user becomes root through kTLS</a></li>
<li><a href="https://kernel-internals.org/net/ktls/">Kernel TLS ( kTLS ) - Linux Kernel Internals</a></li>

</ul>
</details>

**Discussion**: Commenters observed that most recent Linux exploits arrive through the network stack and argued the network stack should be isolated from kernel space, asking why the tls module is even allowed to change write permissions on read-only page cache. Several were puzzled about the container-escape claim, since a container cannot reach the host's SUID binaries, while others flagged the odd credit timeline, noted the PoC works out of the box with no kernel release available, and pointed out Android is unaffected because it does not typically enable kTLS.

**Tags**: `#linux-kernel`, `#privilege-escalation`, `#security-vulnerability`, `#container-escape`, `#kTLS`

---

<a id="item-2"></a>
## [Anna's Archive, the Shadow Library Metasearch Engine, Reportedly Shuts Down](https://annas-archive.gl/) ⭐️ 8.0/10

Anna's Archive, the shadow library metasearch engine launched in 2022 by the pseudonymous "Anna," has reportedly shut down, taking offline a site that indexed records from Z-Library, Sci-Hub, and Library Genesis and pointed users to third-party sources. Its disappearance drew a 2,685-point, 660-comment Hacker News discussion, with commenters recommending alternatives such as Z-Library, LibGen, WeLib, and open-slum.org. Anna's Archive was one of the most prominent aggregators of pirated books and academic papers, so its shutdown is a major event for open access to knowledge and for advocates of digital preservation who worry about the fragility of informal archiving infrastructure. It also highlights how much research and reading outside wealthy institutions depends on shadow libraries that operate in a legal gray zone. Commenters noted that copies of the data likely persist in private hands, but few people actually host and seed the torrents, and one commenter complained that the archive's torrents were poorly categorized, which discouraged seeding. Another user said they spent roughly €11,000 on a second-hand Dell R740xd2 with eighteen 22TB drives to mirror Sci-Hub, Z-Library, and LibGen magazine collections, at about €100 per month in electricity, though they acknowledged other copies still exist elsewhere.

hackernews · jarboot · Dec 16, 18:58 · [Discussion](https://news.ycombinator.com/item?id=50924202)

**Background**: Shadow libraries are unauthorized online collections of books, papers, and magazines; the best known are Library Genesis (LibGen), Sci-Hub, which provides paywalled academic articles, and Z-Library. Anna's Archive, launched in 2022, was a free nonprofit metasearch engine that indexed these collections and linked users to third-party downloads, positioning itself as a resilient, open-source-backed index rather than a single hosting site. Such services operate in direct conflict with copyright law and have faced lawsuits and domain seizures, which is why their infrastructure is deliberately distributed across mirrors and torrents.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>
<li><a href="https://shadowlibraries.github.io/DirectDownloads/AnnasArchive/">Anna ' s archive | Shadow Libraries</a></li>

</ul>
</details>

**Discussion**: Sentiment was overwhelmingly sad and appreciative, with many describing the archive as a hugely valuable resource for researchers and the general public. Key threads covered the practical economics of seeding (low participation, poor torrent categorization, noisy hardware, electricity costs) and a widely echoed framing from David Graeber about informal, sometimes illegal systems arising inevitably when formal institutions under-serve ordinary people. Several commenters disagreed that the loss was final, pointing to surviving alternatives such as Z-Library, LibGen, WeLib, and open-slum.org.

**Tags**: `#shadow libraries`, `#copyright`, `#digital preservation`, `#open access`, `#internet freedom`

---

<a id="item-3"></a>
## ['Own Your Phone' Manifesto Demands Legal Rights Over Post-Sale Code Execution](https://www.ownyourphone.org/) ⭐️ 8.0/10

A new advocacy campaign called 'Own Your Phone' has published a manifesto arguing that a device's owner should have equal or greater control over code execution after purchase than the manufacturer, and that exercising that control must be legally protected from discrimination by apps and services. The site calls for international legal protections against manufacturers dictating what users can and cannot install on hardware they own. The campaign reframes device ownership as a legal and civil-rights question rather than a technical hobbyist concern, targeting practices like locked bootloaders, mandatory code signing, and app-level blocking of modified devices that push users into premature hardware replacement. Because the same restrictions affect banking apps, mobile payments, passkeys and security updates, the outcome would shape how much control individuals retain over phones that increasingly serve as identity and payment infrastructure. The manifesto is built on two principles: 'power symmetry' — the end user should have equal or more control over post-sale code execution than the manufacturer, never less — and 'non-discrimination,' meaning the choice to use that power must not be penalized by apps or services. The initiative is a policy and advocacy campaign rather than a technical release, and it has sparked debate over trade-offs such as security risk and the loss of hardware-backed integrity guarantees when bootloaders are unlocked.

hackernews · todsacerdoti · Dec 16, 19:58 · [Discussion](https://news.ycombinator.com/item?id=50925154)

**Background**: Every Android phone ships with a bootloader, the low-level code that runs before the operating system and verifies that the firmware being started is cryptographically signed by the manufacturer; by default it is locked, and unlocking it (via fastboot flashing unlock on supported devices) allows custom firmware such as LineageOS to be installed. Unlocking typically triggers warnings and can break features that depend on verified boot, which is why some apps refuse to run on modified devices. On the iOS side, Apple's code signing and the limited window of iOS versions supported by current SDKs mean even developers cannot keep apps working on devices more than a few years old.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ownyourphone.org/en/">Own Your Phone - Fight Planned Obsolescence & Reclaim ...</a></li>
<li><a href="https://source.android.com/docs/core/architecture/bootloader/locking_unlocking">Lock and unlock the bootloader | Android OS core topics ... What Is a Bootloader on Android? Complete Guide What Is Bootloader Unlocking on Android? Risks, Benefits ... What is a Bootloader & how do you unlock it on Android? Find ... What is the bootloader and why do you need it in Android?</a></li>
<li><a href="https://news.ycombinator.com/item?id=50925154">Own Your Phone Initiative | Hacker News</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly supportive, highlighting 'power symmetry' and 'non-discrimination' as the manifesto's most important ideas and arguing the issue is more urgent as LLM-assisted experimentation lowers the barrier to building software. Several shared concrete grievances, including Apple's code-signing practices and narrow SDK support windows, and one long-time OnePlus 5 user on LineageOS reported being locked out of banking apps, Google Wallet, Cash App and passkey-dependent services purely for having an unlocked bootloader, refusing to be 'bullied into generating e-waste.'

**Tags**: `#digital-rights`, `#mobile-platforms`, `#right-to-repair`, `#bootloaders`, `#apple`

---

<a id="item-4"></a>
## [Oracle Patches Oracle24Shell, a 24-Year-Old Pre-Auth RCE in XML DB](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle's December Critical Patch Update fixed CVE-2026-127507 (dubbed Oracle24Shell), a roughly 24-year-old flaw in the Oracle XML DB component that lets an unauthenticated attacker execute operating system commands on the database server, rated CVSS 9.8. The bug is an integer underflow in the parsing of HTTP authentication headers that leads to an out-of-bounds write, and it can be triggered not only through XML DB's HTTP interface but also via the default port 1521 database listener. This is a pre-authentication remote code execution flaw in one of the most widely deployed enterprise databases, meaning any internet- or intranet-exposed 1521 listener is a potential entry point with no credentials required. Because a 24-year latent defect means an enormous installed base of Oracle versions is affected, and because public technical analysis and third-party exploit code are already circulating, patching or restricting listener access is urgent. Affected releases are 19.3 through 19.32, 21.3 through 21.24, and 23.4.0 through 23.26.3, including the Free edition; Oracle 19c and 23ai must be upgraded to 19.33 and 23.26.4 or later respectively, while 21c requires the December patch. No confirmed in-the-wild exploitation has been reported, but the flaw leaves no normal login-failure audit trail, and researchers note that a web application firewall is no substitute for patching because it may never see traffic aimed directly at the database listener.

telegram · zaihuapd · Dec 16, 16:25

**Background**: External connections to an Oracle Database arrive at the Oracle Net listener, which by default listens on TCP port 1521 and speaks the TNS protocol to establish SQL sessions. Oracle Database also ships with Oracle XML DB (XDB), a native XML storage and retrieval technology that handles HTTP and WebDAV traffic, which is where the vulnerable HTTP authentication header parsing lives. An integer underflow happens when a value is decremented below zero and wraps around to a very large number, which in this case produces an out-of-bounds write in memory — a classic building block for remote code execution. Pre-authentication flaws are especially dangerous because they sit in code paths reachable before any credential check, and older, out-of-support releases such as 9.2 and 10.2 share the same underlying defect with slightly different trigger paths.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html">24-Year-Old Oracle 24Shell Database Flaw Lets Attackers Run Server...</a></li>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24Shell: A 24-Year-Old Pre- Authentication RCE in Oracle ...</a></li>
<li><a href="https://secably.com/learn/ports/port-1521/">Port 1521 (Oracle DB): What It Is & Security Risks | Secably</a></li>

</ul>
</details>

**Tags**: `#security`, `#oracle`, `#vulnerability`, `#CVE-2026-127507`, `#remote-code-execution`

---

<a id="item-5"></a>
## [Chinese Teams Report 270 K Superconductivity in La-Sc Hydrides, Two Nature Papers](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

Two independent teams at Jilin University's College of Physics — led by Liu Guangtao and Huang Xiaoli — have each observed superconducting transitions at 270 K and above in high-pressure lanthanum-scandium hydrides, with their separate papers published back-to-back in Nature. The result raises the record transition temperature above the roughly 250 K reported for earlier hydrogen-rich superconductors. This is the highest confirmed superconducting transition temperature to date, pushing hydrogen-based superconductors closer to room temperature and strengthening the case for the phonon-driven mechanism behind them. It matters most to condensed-matter physicists and materials researchers hunting for near-ambient-pressure high-Tc superconductors, though any practical application remains far off. The Liu team synthesized the clathrate-type compound LaSc₂H₁₄-like LaSc₂H₂₄ and reproduced transitions above 270 K across more than ten samples, at pressures in the range of roughly 255–267 GPa. The Huang team confirmed the same 270 K-class transition in a cubic La-Sc-H phase and showed that substituting deuterium for hydrogen lowered Tc by about 72 K, direct evidence that hydrogen lattice vibrations drive the pairing.

telegram · zaihuapd · Dec 17, 00:46

**Background**: Hydrogen-rich hydrides are leading candidates for near-room-temperature superconductivity because hydrogen has both very high phonon frequencies and strong electron-phonon coupling, which within conventional BCS theory raises the transition temperature. Under extreme pressures of hundreds of gigapascals, hydrogen compounds such as H₃S and LaH₁₀ have already shown Tc near 250 K. Clathrate-type structures — hydrogen cages enclosing metal atoms — are a design strategy proposed to stabilize such phases, and isotope substitution, where heavier deuterium lowers the phonon frequency and hence Tc, is a classic test of whether phonons are indeed the pairing glue.

<details><summary>References</summary>
<ul>
<li><a href="https://iop.cas.cn/xwzx/kydt/202612/t20261217_8326281.html">与德国马普所合作发现LaSc₂H₂₄近室温超导体 - 中国科学院物理研究所</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/2116696802611274190">Nature｜高压三元 La–Sc–H 氢化物中观测到 270 K 以上的超导迹象</a></li>
<li><a href="https://www.163.com/dy/article/LEBA6A7105346RC6.html">我国科研团队刷新超导转变温度纪录|晶体|氢原子|新型高温超导体_网易...</a></li>

</ul>
</details>

**Tags**: `#superconductivity`, `#condensed-matter physics`, `#high-pressure physics`, `#materials research`, `#Nature publication`

---