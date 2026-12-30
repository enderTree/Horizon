---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 37 条内容中筛选出 4 条重要资讯。

---

1. [ConfusedTCP（CVE-2026-157840）：默认配置下可远程触发的 Linux 内核内存破坏漏洞](#item-1) ⭐️ 9.0/10
2. [匿名仓库宣称证明 GL_n 上的朗兰兹互反律与大黎曼猜想](#item-2) ⭐️ 9.0/10
3. [潜伏 26 年的 glibc 漏洞可无密码获取 root 权限](#item-3) ⭐️ 8.0/10
4. [谷歌披露员工凭证被盗导致 Gemini 相关代码遭未授权外泄](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [ConfusedTCP（CVE-2026-157840）：默认配置下可远程触发的 Linux 内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

研究人员公开了编号为 CVE-2026-157840、代号 ConfusedTCP 的漏洞：Linux IP/TCP 协议栈中存在缺陷，远程未认证攻击者可触发一次越界读取，内核随后把读到的值当作指针执行自增操作，从而在默认配置下破坏内核内存。披露内容指出，该缺陷自 Linux 3.6（2012 年 9 月 30 日发布）起就使远程内核内存破坏成为可能。 一个在默认配置下即可被未认证远程触发的内核内存破坏漏洞，几乎把所有运行标准内核的 Linux 主机、容器宿主机和云虚拟机都纳入影响范围，后果可能是内核崩溃，甚至潜在的远程代码执行。由于该缺陷位于 TCP/IP 核心处理路径而非可选子系统，运维人员只能立即打补丁并重启，或先施加数据包过滤的临时缓解措施。 公开的临时缓解方案是一条 iptables 规则：使用 u32 匹配嵌入的指针值，丢弃来自非回环接口的 ICMP 目标不可达报文；不过读者提醒，邮件列表存档中的该命令因邮箱地址混淆而被破坏，需要从修正后的版本复制。对漏洞的分析还指出，利用该问题需要猜测，最快的崩溃路径大约需要 40 GB 伪造流量，而通往代码执行的路径约需 1.2 TB，且 Linux 6.7.4 不受影响。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**背景**: 该问题与 IPv4-in-IPv6 套接字有关，这是一种双栈特性，允许 AF_INET6 套接字通过 IPv4 映射地址接收 IPv4 流量——OpenBSD 选择移除这一便利兼容功能，而不是继续维护它。在 Linux 网络栈中，协议处理函数会通过指针定位每个 CPU 的统计计数器并对其自增，因此若能影响被解引用的那个值，统计更新就可能变成任意的内存写入。ICMP 目标不可达报文是触达该代码路径的具体报文类型，这也是临时缓解方案重点用 iptables 的 u32 载荷匹配扩展过滤此类报文的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 "ConfusedTCP": Linux remote ...</a></li>
<li><a href="https://computingforgeeks.com/linux-kernel-cve-2026-157840/">ConfusedTCP (CVE-2026-157840): Check, Mitigate, Patch Linux</a></li>
<li><a href="https://github.com/torvalds/linux">GitHub - torvalds/ linux : Linux kernel source tree · GitHub</a></li>

</ul>
</details>

**社区讨论**: 评论者提到 OpenBSD 预先移除了在 IPv6 套接字上使用 IPv4 的能力，认为双栈设计是内核复杂性与缺陷的可避免来源。另一些人提出更广泛的担忧：在内核这种体量下，修复一个缺陷几乎不可避免地会引入新缺陷；还有读者提醒，邮件列表中存档的 iptables 命令已被破坏，必须使用修正版。同时有人反驳“影响普遍”的说法，指出 6.7.4 并不受影响，并质疑为何此类漏洞总是在补丁进入内核发布版本之后才被披露。

**标签**: `#linux`, `#kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`

---

<a id="item-2"></a>
## [匿名仓库宣称证明 GL_n 上的朗兰兹互反律与大黎曼猜想](https://github.com/constantterm/gln) ⭐️ 9.0/10

一个名为 constantterm/gln 的匿名 GitHub 仓库发布了其所宣称的完整证明，涵盖数域上 GL_n 的朗兰兹互反律以及大黎曼猜想；维基百科条目将这次发布记录为 2026 年 12 月 29 日，并称其为一份据称有效的 Lean 证明。Scientific American 以“数学的大统一理论是否刚被 AI 解决”为题对此进行了报道。 如果得到验证，这将一次性解决一大批重要的公开问题——评论者列举出朗兰兹互反律、数域上椭圆曲线的模性、Fontaine–Mazur 猜想、广义 Ramanujan 猜想、weight-monodromy 猜想以及 Grothendieck–Katz 猜想等 ProofAtlas 百大公开问题都会随之尘埃落定。它同时也将成为机器可检验形式化证明（可能还涉及 AI 辅助发现）在纯数学前沿的一次标志性检验。 该宣称完全未经证实，而且讨论的很大一部分聚焦于来源而非数学本身：有评论者认为该仓库很可能出自 Alpoge 或其合作者之手，理由是仓库中某处 100 列换行的位置与早前一份经过涂黑处理的发布版本完全吻合，并指出该仓库包含了那一早期版本的去涂黑版本。恰恰是这种一口气同时声称 GL_n 朗兰兹互反律与大黎曼猜想的规模，使人们有理由保持怀疑。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**背景**: 朗兰兹纲领是一组把伽罗瓦表示与自守形式、L-函数联系起来的猜想网络；其在函数域上的对应情形已由 Laurent Lafforgue 于 1998 年证明，但数域情形始终难以攻克，被普遍视为数学中最难的问题之一。大黎曼猜想是黎曼猜想与广义黎曼猜想的推广，它断言所有自守 L-函数的非平凡零点都落在临界线 1/2 + it 上，Peter Sarnak 曾在 2010 年对该问题作过系统讨论。Lean 是一款用于形式化验证的交互式定理证明器，其中的证明由机器逐行检查，而不是由审稿人裁定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis</a></li>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/langlands_gln/">The Langlands program over number fields: the Lean repository ...</a></li>

</ul>
</details>

**社区讨论**: 社区情绪是真实的兴奋与尖锐的怀疑并存：评论者一边根据代码格式和过往发布记录做来源取证，一边列举若能成立便会倒下的数十个公开问题，并讨论其深远影响。一个被广泛认同的观点是，发现问题与解决问题之间传统的巨大不对称正在瓦解——有人称一旦某个问题被形式化，解决方案往往不到一周就会出现。

**标签**: `#mathematics`, `#langlands-program`, `#riemann-hypothesis`, `#proof-verification`, `#ai-for-math`

---

<a id="item-3"></a>
## [潜伏 26 年的 glibc 漏洞可无密码获取 root 权限](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

Wakefield 研究人员披露了编号为 CVE-2026-136270 的漏洞，这是潜伏在 GNU C 库（glibc）中长达 26 年的缺陷，本地用户只需操纵区域设置/编码相关环境变量，无需输入密码即可提升为 root 权限。Wakefield 表示已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上通过 su 等 setuid 程序复现该漏洞，并与 glibc 维护者合作完成修复，Ubuntu 和 Debian 已提供补丁。 glibc 几乎是所有主流 Linux 发行版的基础 C 运行时，而 su、sudo 这类 setuid-root 程序又是权限变更的标准入口，因此这里的本地提权路径会波及极为庞大的装机量。这一披露还恰逢业界激烈争论：面对如此复杂的软件栈，AI 辅助审计与桌面 Linux 的安全模型是否足够可靠。 该漏洞的 CVSS 评分为 7.8，成因涉及环境变量处理与 UTF-7 字符集转换：getopt 翻译后的错误信息被当作格式字符串传给 fprintf，攻击者可通过被忽略的未知字符集选项夹带字节（UTF-7 下 NUL 会被编码为 '+AA'），进而影响长度计算并以 root 权限写入内存。社区分析指出 glibc 的特权环境变量黑名单遗漏了 OUTPUT_CHARSET；Wakefield 称该漏洞是由 AI 智能体在测试德语报错信息时发现的，生成可用利用程序的成本仅“几分钱”。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**背景**: glibc（GNU C 库）为绝大多数 Linux 软件提供内存分配、字符串处理以及区域设置/字符集转换等核心例程，其中也包括用于切换用户身份的 setuid-root 程序。glibc 的区域与编码行为由 LANG、LC_ALL 以及字符集相关环境变量驱动，因此特权程序在处理用户输入前通常会清理或拉黑这些变量。setuid-root 程序无论被谁调用都以 root 权限运行，所以一旦它在处理用户可控环境数据时出错，普通用户就可能变成 root。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://cybersecuritynews.com/linux-glibc-privilege-escalation/">26-Year-Old Linux glibc Flaw Lets Users Gain Root Access ...</a></li>

</ul>
</details>

**社区讨论**: 评论区普遍将问题归咎于“以字符串为中心”的设计：一条高赞观点列出了五处字符串处理失误，从遗漏 OUTPUT_CHARSET 的黑名单到以 NUL 分隔的列表和 UTF-7 长度混淆；还有人感叹如果 C 语言数组长度能带外记录，技术面貌或许会大不相同。另一条热门讨论认为 AI 漏洞发现验证了 GrapheneOS 对桌面 Linux 软件栈的批评，并预测大型遗留代码库将被迅速替换；而实际层面的抱怨是文章没有提供 exploit.py，导致难以独立验证。

**标签**: `#security`, `#glibc`, `#linux`, `#privilege-escalation`, `#vulnerability-research`

---

<a id="item-4"></a>
## [谷歌披露员工凭证被盗导致 Gemini 相关代码遭未授权外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌发布博客文章披露，一名攻击者利用员工凭证，从某个测试环境中获取了两个已广泛公开的 Gemini AI 模型版本相关的代码副本。谷歌表示没有发现用户数据受到影响，也没有迹象表明攻击者访问了其他模型；《卫报》和《纽约时报》于 12 月 29 日报道了这一披露。 这起事件凸显了前沿 AI 实验室如何保护模型知识产权（代码、训练流程与权重）的问题；兰德公司等分析者认为，这类资产需要多层防御而非任何单一措施。它也引发了新的疑问：测试与预发布环境通常权限更宽松、监控弱于生产环境，是否正成为 AI 安全链条中最薄弱的一环。 谷歌的措辞明确指向“代码”而非模型权重，并称受影响资产是两个已经广泛可用的模型版本，同时表示没有迹象显示其他模型被访问——这种模糊表述让读者难以判断被拿走的是推理引擎、训练代码，还是更接近权重的东西。披露还强调没有用户数据泄露，但谷歌并未公开指认攻击者，也没有详细说明该凭证是如何被窃取的。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**背景**: 数据外泄（data exfiltration）指未经授权将数据从设备或网络中转移出去；在 AI 实验室里，最核心的资产通常是模型权重和训练代码，而非终端用户记录。测试环境和预发布（staging）环境是为上线前验证而搭建的系统副本，它们往往包含敏感的内部产物，却处在经过加固、严格监控的生产边界之外。兰德公司关于保护 AI 模型权重的研究认为，少数几项“银弹”式措施远远不够，防护需要大量基础设施投入以及许多相互叠加的控制手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kaspersky.com/resource-center/threats/data-exfiltration">Data Exfiltration: What It Is, How It Happens and How to Stop It</a></li>
<li><a href="https://www.rand.org/pubs/research_reports/RRA2849-1.html">Securing AI Model Weights : Preventing Theft and Misuse of... | RAND</a></li>
<li><a href="https://testsigma.com/blog/staging-environment-vs-test-environment/">Staging Environment vs Test Environment : Differences</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍对披露内容的模糊性持怀疑态度，多人表示无法判断被拿走的是代码、推理引擎还是真正的模型权重，并质疑如果谷歌的零信任（Zero Trust）防线确实奏效，这意味着什么。也有人称赞谷歌一贯出色的安全记录并指出没有用户数据泄露，另一些人则好奇为何公司要公开一起对用户毫无影响的事件；还有更广泛的讨论围绕前沿实验室推动监管与限制访问的做法，以及外界对开放权重实验室可能在提取前沿模型权重的怀疑。

**标签**: `#AI security`, `#Google Gemini`, `#security incident`, `#model IP protection`, `#data exfiltration`

---