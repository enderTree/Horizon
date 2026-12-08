---
layout: default
title: "Horizon Summary: 2026-12-08 (ZH)"
date: 2026-12-08
lang: zh
---

> 从 38 条内容中筛选出 9 条重要资讯。

---

1. [Linux 内核自 4.11 起存在 TCP 端口劫持漏洞](#item-1) ⭐️ 8.0/10
2. [研究人员在 Zoom 自定义视频编解码器中发现零日 RCE 漏洞](#item-2) ⭐️ 8.0/10
3. [21 年 Linux netfilter 漏洞可让 IPv6 分片绕过防火墙](#item-3) ⭐️ 8.0/10
4. [Alpöge 宣称证明了 ABC、Vojta 等重大数论猜想](#item-4) ⭐️ 8.0/10
5. [“氛围编程”走向一线：非工程师开始自建实用工具](#item-5) ⭐️ 8.0/10
6. [TeamViewer 修复客户端 CVSS 10.0 远程代码执行漏洞链](#item-6) ⭐️ 8.0/10
7. [FearsOff 研究员称播放特制语音消息即可触发 Telegram 远程代码执行漏洞](#item-7) ⭐️ 8.0/10
8. [英伟达、微软、OpenAI 与 Notion 组建 AI 智能体互操作联盟](#item-8) ⭐️ 8.0/10
9. [微软发布 Sico-GUI 安卓智能体模型，基于阿里千问 3.5 打造](#item-9) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Linux 内核自 4.11 起存在 TCP 端口劫持漏洞](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 8.0/10

CVE-2026-143532 在 oss-security 邮件列表公开披露，这是一个 Linux 内核 TCP 绑定缺陷，允许非特权本地用户劫持其他用户的 TCP 端口；据报告，4.11 至 7.4-rc3 的内核均受影响。 在堡垒机、跳板机或多租户服务器等共享 Linux 系统上，已经获得 shell 的攻击者可能接管服务端口并拦截或冒充其流量，因此该漏洞的主要风险出现在初始入侵之后，而不是作为远程攻击入口。 据报告，利用该漏洞需要受害服务仅监听 IPv4 通配地址 0.0.0.0，且攻击者能够绑定该端口；同时监听 IPv6 的服务以及受权限检查保护的 1024 以下端口被视为限制条件。根因是 TCP 绑定路径中缓存了已通过检查的套接字，评论者还指出反向的 IPv4/IPv6 种子变体也可能奏效。

hackernews · acossta · 12月7日 21:06 · [社区讨论](https://news.ycombinator.com/item?id=50800677)

**背景**: 当程序绑定 TCP 端口时，Linux 内核会将新套接字与该端口上已有套接字进行冲突检查，并拒绝冲突的绑定。为了加速打开大量 SO_REUSEPORT 监听套接字的工作负载，2017 年 Linux 4.11 的一项改动会缓存一个已通过检查的套接字，而据报告该缺陷正是滥用这一缓存来跳过后续冲突检查。因此，能够创建套接字的本地用户可能最终监听本应属于另一进程的地址和端口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/07/3">oss-security - CVE-2026-143532: Linux TCP port hijack by...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50800677">Unprivileged users can hijack TCP ports on Linux kernels since 4.11</a></li>

</ul>
</details>

**社区讨论**: Hacker News 评论者认为该漏洞主要对堡垒机或跳板机等共享系统构成严重风险，但也有不少人指出其实际严重性有限，因为 1024 以下特权端口受保护，而且按描述监听 IPv6 的服务不受影响。还有人提到可以用 auditd 规则帮助检测此类行为，并指出反向的 IPv4/IPv6 变体也可能被利用。

**标签**: `#Linux kernel`, `#security vulnerability`, `#TCP networking`, `#privilege escalation`, `#port hijacking`

---

<a id="item-2"></a>
## [研究人员在 Zoom 自定义视频编解码器中发现零日 RCE 漏洞](https://mrbruh.com/zoom/) ⭐️ 8.0/10

一名安全研究人员发布了详细分析文章，讲述如何在 Zoom 自定义视频编解码器中发现一个零日远程代码执行漏洞。 由于 Zoom 在企业和个人通话中被广泛使用，一个可由恶意视频数据触发的编解码器漏洞可能使会议客户端成为主机被攻陷的入口，同时也凸显了自定义媒体解析器和本地安装的会议软件所带来的风险。 该文章被描述为一项编解码器层面的安全研究发现，但所提供的信息未包含 CVE 编号、受影响的 Zoom 版本、利用前提条件或补丁状态，因此这些具体信息应在原文中核实。

hackernews · mtlynch · 12月8日 01:32 · [社区讨论](https://news.ycombinator.com/item?id=50803168)

**背景**: 零日漏洞是指在披露时厂商尚不知晓或尚无可用修复程序的漏洞。远程代码执行（RCE）意味着攻击者可以在受害者机器上运行任意代码，通常通过利用解析不可信输入的软件中的内存安全缺陷来实现。视频编解码器是压缩和解压缩数字视频的软件或硬件，其解码器必须处理来自其他参与者的视频流。自定义编解码器可以提升性能或增加功能，但也会引入专有的解析代码，成为安全研究人员和攻击者审视的对象。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Video_codec">Video codec - Wikipedia</a></li>
<li><a href="https://developers.zoom.us/docs/video-sdk/">Power custom video experiences with Zoom 's core technology.</a></li>

</ul>
</details>

**社区讨论**: 评论者大多将这一发现视为不信任 Zoom 本地安装软件的又一个理由：一人回忆起 Zoom 曾在 2019 年安装本地 Web 服务器以绕过操作系统安全提示，另一人描述了持续运行的 Zoom 更新任务干扰考试监考软件的情况。一些人表示更倾向于使用浏览器端会议以减少攻击面，同时也有一些评论偏离主题。

**标签**: `#security research`, `#zero-day`, `#RCE`, `#Zoom`, `#video codec`

---

<a id="item-3"></a>
## [21 年 Linux netfilter 漏洞可让 IPv6 分片绕过防火墙](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) ⭐️ 8.0/10

一个编号为 CVE-2026-139281 的 Linux 内核 netfilter 漏洞被公开，其 IPv6 分片重组与连接跟踪逻辑缺陷可让精心构造的分片数据包绕过有状态防火墙规则。该缺陷被描述为已潜伏约 21 年，目前已有修复和缓解措施。 大量 Linux 路由器、网络设备和服务器依赖 netfilter，因此该漏洞可能让本应在 IPv6 网络中受保护的 Web 管理界面和其他内部服务暴露出来。它也再次说明 IP 分片长期是防火墙绕过和“死亡数据包”类缺陷的来源，网络运维者需要尽快核查内核补丁状态。 报道指出问题出在 Netfilter 连接跟踪的分片重组代码，攻击者无需认证即可让流量逃过状态防火墙规则。实际缓解方式包括升级内核，以及在不需要分片流量的环境中通过 nftables 丢弃 IPv6 分片。

hackernews · talboren · 12月7日 21:20 · [社区讨论](https://news.ycombinator.com/item?id=50800830)

**背景**: IP 分片是一种正常的网络机制：当数据包超过路径 MTU 时，将其拆成小块传输，并在目的地重组。IPv6 与 IPv4 不同，规定只有发送主机可以分片，沿途路由器不再分片。Netfilter 的 conntrack 组件负责跟踪连接状态，供有状态防火墙判断数据包是否属于已允许的会话；如果分片重组结果与防火墙检查时看到的内容不一致，就可能出现绕过。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.secpod.com/learn/security-research/cve-2026-139281-21-year-old-linux-netfilter-flaw-bypasses-i-pv6-firewalls">CVE-2026-139281: Linux IPv6 Netfilter Firewall Bypass | SecPod</a></li>
<li><a href="https://www.redtigersecurity.com/advisory/linux-netfilter-ipv6-firewall-bypass">Critical 21-Year-Old Linux Netfilter Flaw Lets IPv6 Fragments ...</a></li>
<li><a href="https://computingforgeeks.com/cve-2026-139281-conntrack-ipv6-firewall-bypass/">CVE-2026-139281: Check and Patch the IPv6 Firewall Bypass</a></li>

</ul>
</details>

**社区讨论**: 评论者指出该新闻三天前已被发布过，并质疑 IPv6 为何仍保留发送主机侧分片，有人甚至主张彻底移除分片机制。工程师们分享了现场经验，称 IPv4 和 IPv6 分片反复引发“死亡数据包”类缺陷，也有人认为任何运行旧内核的路由器都应被视为已经暴露。

**标签**: `#linux-kernel`, `#security-vulnerability`, `#ipv6`, `#netfilter`, `#firewall-bypass`

---

<a id="item-4"></a>
## [Alpöge 宣称证明了 ABC、Vojta 等重大数论猜想](https://twitter.com/__alpoge__/status/2130080183470411888) ⭐️ 8.0/10

数学家 Levent Alpöge 在 X（Twitter）上公开宣称自己得到了 ABC 猜想、Vojta 猜想以及其他若干重大数论结果的证明，且似乎得到了 Anthropic 的 Claude 模型的大力协助。这一声明以社交媒体帖子的形式发布，而非预印本或正式论文，因此目前尚无任何证明经过数学界的检验。 如果这些证明成立，将是数论领域真正的范式转变——仅 ABC 猜想一项就能直接推出大量著名结果，而 Vojta 猜想被认为威力更强。而前沿 Claude 模型在这一发现中据称发挥了核心作用，这使得它作为“AI 用于数学”的里程碑具有双重意义。 该声明只是一条未经证实的推文，发布时并无配套论文，而这类“一举攻克多个大猜想”的宣称在历史上的成功率很低，因此独立验证与形式化才是真正的考验。讨论中还提到，据称关键一步是找到了正确的定义，此后论证的其余部分便水到渠成。

hackernews · magoghm · 12月7日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50802204)

**背景**: ABC 猜想由 Joseph Oesterlé 和 David Masser 于 1985 年提出，其内容是：对于满足 a + b = c 的互素正整数，c 很少会远大于 abc 的不同素因子之积（即根数 radical）；它可推出充分大指数下的费马大定理以及众多其他结果。Vojta 猜想由 Paul Vojta 提出，研究数域上代数簇上点的高度，其动机来自丢番图逼近与复分析中 Nevanlinna 理论之间的类比。Levent Alpöge 是一位土耳其裔美国数学家，以运用人工智能攻克长期未解难题而闻名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Vojta's_conjecture">Vojta's conjecture - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者总体持兴奋态度，认为 Anthropic 当前的模型在数学能力上实现了大幅跃升，并认为大语言模型已证明能够进行新颖的理论构建，而不只是做“下一个词预测”。也有人担忧由此产生的不平等：如果某位数学家的机构能提前几个月用上先进模型，其产出效率就可能远超同行；还有人强调，验证与“可自测性”将决定这些成果有多少是真实的。

**标签**: `#mathematics`, `#large-language-models`, `#number-theory`, `#AI-for-science`, `#research-verification`

---

<a id="item-5"></a>
## [“氛围编程”走向一线：非工程师开始自建实用工具](https://fig.blue/posts/they-are-vibecoding-in-the-field/) ⭐️ 8.0/10

一篇题为《They are vibecoding in the field》的博客文章及其 Hacker News 讨论帖（571 分、314 条评论）记录了工程部门以外的人——一线工作人员、项目人员与机构雇员——如何借 AI 辅助编程为自己搭建小而实用的工具。这些案例显示，他们绕过了此前阻碍此类需求的缓慢内部工具团队与 IT 采购流程。 这指向一股正在快速壮大的、由大语言模型催生的“影子 IT”浪潮：最了解问题的人自己交付方案，而不是排队等官方渠道。对企业而言，这既带来实实在在的效率提升，也引出治理、数据处理、可维护性以及既有工具背后的内部政治等新问题。 讨论中有不少生动的具体案例：一位 Retool 员工说收到一笔来自美国海军的 Stripe 付款，追问后发现实际是陆军工程兵团在疏浚美国港口的工作流程中需要帮助；另一位评论者的工作是为资源匮乏的国家开发海事监控工具，用于打击非法捕捞。评论者也提到反向趋势：一些管理层明令禁止“氛围编程”产出的工具以保护既有系统的地位，而另一些团队则选择把自家 API 做得更易调用。

hackernews · nathanfig · 12月7日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=50797510)

**背景**: “氛围编程”（vibe coding）指借助 AI 的软件开发方式：用户用自然语言描述想要完成的任务，由大语言模型自动生成代码，且往往不逐行审阅就直接接受输出。该词由 OpenAI 联合创始人、特斯拉前 AI 负责人 Andrej Karpathy 于 2025 年 2 月提出，柯林斯英语词典将其评为 2025 年度词汇。支持者认为它让业余者无需多年训练也能做出可用软件，批评者则指出其责任归属不清、可维护性差、引入安全漏洞的风险更高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vibe_coding">Vibe coding</a></li>
<li><a href="https://www.hostinger.com/tutorials/vibe-coding/">Vibe coding : what it is and how it works</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论总体热情但务实：多位评论者认为“氛围编程”释放了那些从未有时间和金钱学编程的人身上“被压抑的创造力”，也是内部工具摩擦过大时的自然反应。也有人提出治理层面的担忧，指出有管理层为维护既有权力结构而封禁这类工具，并质疑此类软件长期如何维护、保障安全与获得支持。

**标签**: `#vibe coding`, `#AI-assisted development`, `#internal tools`, `#enterprise software`, `#HN discussion`

---

<a id="item-6"></a>
## [TeamViewer 修复客户端 CVSS 10.0 远程代码执行漏洞链](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 8.0/10

2026 年 12 月 7 日，TeamViewer 发布安全公告 TV-2026-1017，披露其客户端中存在一个漏洞链（编号 CVE-2026-125690，CVSS 3.1 评分 10.0），可让攻击者通过网络远程执行代码，桌面版修复版本为 15.84.7 及以上。TeamViewer 表示目前没有迹象显示该漏洞已被利用，暂不公布技术细节，并已在服务器端加设防护措施：受影响设备只接受此前成功连接过的伙伴发起的连接。 TeamViewer 是家庭用户、IT 运维人员和小型企业中部署最广泛的远程访问工具之一，因此其客户端中一个满分、可远程触达且无需登录的漏洞，对规模庞大的用户群体构成严重风险。这起事件也再次引发外界对远程支持软件在设计上对入站连接给予多少信任的审视。 该漏洞影响用于 TeamViewer Remote、Tensor 和 ONE 的客户端，所有受支持平台均已提供修复版本，但 TeamViewer 暂未公布具体技术细节。这项临时的服务器端措施明确不能替代安全更新：运行受影响版本的设备在完成更新前无法接受新的入站连接；无法立即修补的用户被建议先停止相关应用和服务。

hackernews · gaybees · 12月7日 11:35 · [社区讨论](https://news.ycombinator.com/item?id=50793983)

**背景**: CVSS 是一套标准化的 0 到 10 分漏洞严重性评分体系，10.0 分意味着最坏情况：可经由网络远程利用、无需认证或用户交互，并且机密性、完整性和可用性完全丧失。“漏洞链”指多个独立缺陷被组合利用，通常先用一个漏洞获得立足点，再用另一个提升权限，比单一缺陷更难发现和修复。像 TeamViewer 这类远程桌面工具尤其敏感，因为它们的设计目标就是接受入站连接，并以较高权限在主机上运行，而这正是攻击者所看重的特性。这也是 TeamViewer 近月来第二次出现客户端侧缺陷：此前在 2026 年 10 月，其适用于 Linux 和 macOS 的完整客户端屏幕图像解码器曾修复过一个越界写入漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/">TV-2026-1017 - TeamViewer</a></li>
<li><a href="https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html">TeamViewer Warns of Critical CVSS 10.0 Flaw That Could Allow ...</a></li>
<li><a href="https://cybersecuritynews.com/teamviewer-remote-code-execution/">Critical TeamViewer Vulnerability Lets an Attacker Execute ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者建议，作为减少攻击面的通用习惯，优先使用 TeamViewer、Google Meet 和 Teams 的浏览器版本而非安装本地应用，同时承认这并非万无一失。也有人希望商业远程访问软件能提供类似 SSH 中 ssh-client 与 sshd 分离的“仅客户端”模式，让用户可以在不自曝主机的前提下对外提供支持；还有评论者对 TeamViewer 在法兰克福市场的股价竟因该消息上涨 1.45% 表示意外。

**标签**: `#security`, `#vulnerability`, `#remote-access`, `#TeamViewer`, `#RCE`

---

<a id="item-7"></a>
## [FearsOff 研究员称播放特制语音消息即可触发 Telegram 远程代码执行漏洞](https://t.me/zaihuapd/45623) ⭐️ 8.0/10

12 月 7 日，安全公司 FearsOff 联合创始人兼 CTO Kirill Firsov 与研究员 h4x0r_dz 披露了 Telegram 存在一项高危远程代码执行（RCE）漏洞。研究人员称，攻击者可发送特制音频消息，用户点击播放后即会执行恶意代码；演示视频中 macOS 版 Telegram 播放音频后直接启动了系统计算器，以此证明代码执行能力。 Telegram 拥有数亿用户，而一个仅需播放语音消息即可触发的 RCE 漏洞，意味着攻击者能以极低的用户交互成本执行任意代码，甚至窃取设备数据。研究人员称 iOS、Android 与桌面端均受影响，若该说法得到证实，这将是近年来主流即时通讯应用中较为严重的客户端安全问题之一。 目前的演示仅止于弹出 macOS 计算器，这证明了代码执行能力，但并未展示完整的攻击链，现有资料中也没有详细的技术分析或 CVE 编号。该漏洞同时波及 iOS、Android 和桌面端三套不同客户端代码库这一说法值得关注，因为这意味着可能存在共用的解析组件，例如语音消息的音频解码器。

telegram · zaihuapd · 12月7日 15:20

**背景**: 远程代码执行（RCE）是指攻击者能够通过网络在受害者机器上运行任意代码的一类漏洞，通常会导致系统被完全控制以及敏感数据被窃取，被公认为最严重的软件缺陷类别之一。即时通讯客户端是尤为敏感的攻击目标，因为它们会自动接收任何能给你发消息的人所发送的内容，而对音频、图片、视频等不可信媒体的解析历来是内存破坏或反序列化漏洞的经典入口。在通常的漏洞披露流程中，研究人员会先私下通知厂商，待修复版本发布并分配 CVE 编号后，技术细节才会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.imperva.com/learn/application-security/remote-code-execution/">Remote Code Execution (RCE) | Types, Examples & Mitigation ... What is Remote Code Execution (RCE)? - GeeksforGeeks What Is Remote Code Execution (RCE)? Attacks ... - Fortinet TeamViewer vulnerability lets hackers remotely take over ... Arbitrary code execution - Wikipedia Remote Code Execution (RCE) Explained in Detail - Splunk</a></li>
<li><a href="https://en.wikipedia.org/wiki/Arbitrary_code_execution">Arbitrary code execution - Wikipedia</a></li>
<li><a href="https://www.crowdstrike.com/en-us/cybersecurity-101/cyberattacks/remote-code-execution/">What is Remote Code Execution (RCE)? | CrowdStrike</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#Telegram`, `#remote-code-execution`, `#messaging-apps`

---

<a id="item-8"></a>
## [英伟达、微软、OpenAI 与 Notion 组建 AI 智能体互操作联盟](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful) ⭐️ 8.0/10

12 月 7 日，英伟达、微软、OpenAI 与 Notion 宣布组建行业联盟，推动不同 AI 智能体跨平台共享数据与上下文。联盟由 Notion 发起并首先联系微软，英伟达、OpenAI 随后加入；其在联合公开信中表示将以 MCP、AGENTS.md、Agent Skills 及 Agent Plugins 等现有规范为起点进行扩展、填补标准空白，并邀请其他厂商加入或通过标准 API 实现兼容。 企业在部署多步骤智能体工作流时，目前面临工具割裂的问题——在不同智能体之间切换需要重复上传文档和指令；由芯片巨头、超大规模平台厂商与领先模型提供方共同组成的联盟，有望让上下文可移植性从定制集成项目变成默认预期。如果该联盟选择扩展现有规范而非另起炉灶，还可能整合目前分散在 MCP、AGENTS.md 以及各类插件格式之间的标准格局。 该联盟是在现有规范之上做扩展，而非发布全新协议；联合公开信中一项关键约束是：用户的对话历史、长期记忆及偏好等内部状态仍保留在原平台，不作强制共享。公开信还明确邀请其他厂商加入或通过标准 API 实现兼容，因此其实际价值将取决于扩展后的规范发布与落地速度。

telegram · zaihuapd · 12月8日 02:11

**背景**: 模型上下文协议（MCP）是 Anthropic 于 2024 年 11 月推出的开放标准，用于规范 AI 系统与外部工具、数据库和数据源的连接方式，现已成为智能体调用工具的事实标准层。AGENTS.md 是一种纯 Markdown 约定，用于向智能体提供分层指令（全局、项目及文件夹级规则）；Agent Skills 与 Agent Plugins 则分别解决可复用工作流以及不同智能体客户端之间扩展打包与发现的问题。这些规范各自解决智能体互操作的一个边界问题，因此联盟可以逐层扩展，而不必从零设计新协议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Model_Context_Protocol">Model Context Protocol - Wikipedia</a></li>
<li><a href="https://www.ibm.com/think/topics/model-context-protocol">What is Model Context Protocol (MCP)? - IBM</a></li>
<li><a href="https://macgpu.com/en/blog/2026-0807-agent-plugins-ai-agent-standard-explained.html">Agent Plugins Explained: Can OpenAI, Google, and... | MACGPU Blog</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#interoperability standards`, `#MCP`, `#industry alliance`, `#enterprise AI`

---

<a id="item-9"></a>
## [微软发布 Sico-GUI 安卓智能体模型，基于阿里千问 3.5 打造](https://www.ithome.com/1/038/385.htm) ⭐️ 8.0/10

12 月 5 日，微软发布了本地 AI 模型 Sico-GUI，它可以截取安卓屏幕、识别界面，并按用户指令在应用内点击、滑动或输入文字。该系列共有 8 亿至 90 亿参数四种规格，而且是基于阿里巴巴的千问 3.5 开发，并非微软自家的 Phi 系列。 值得关注的是，微软为自己发布的 GUI 智能体选择了第三方中国开源权重模型作为底座，这说明千问已成为下游微调的常用起点。同时，该系列以宽松的 MIT 协议在 Hugging Face 上开放，降低了开发者构建手机自动化智能体的门槛。 在 Google DeepMind 的 AndroidWorld 基准测试的 116 项任务中，最大的 Sico-GUI 模型完成率为 61.5%，最小的仅有 29%，可见不同参数量之间的能力差距明显。四款模型均以 MIT 协议免费开放下载，但要在真机上运行还需要额外配置。

telegram · zaihuapd · 12月8日 06:05

**背景**: 移动 GUI 智能体是指像人一样操作智能手机的 AI 模型：它通过视觉读取屏幕内容、规划操作步骤，并发出触摸或输入动作，而不是调用应用 API。Google DeepMind 发布的 AndroidWorld 是一个可真实运行的安卓环境，用 20 个真实应用中的 116 项程序化任务为智能体打分，因而成为该领域的常用衡量标准。千问（Qwen）是阿里云的开源权重语言与多模态模型系列，其宽松的许可协议使其成为微调衍生模型的热门底座。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://google-research.github.io/android_world/">AndroidWorld : A Dynamic Benchmarking Environment for...</a></li>
<li><a href="https://qwen.ai/blog?id=qwen3.5">Qwen3.5：迈向原生多模态智能体</a></li>
<li><a href="https://grokipedia.com/page/Qwen_35">Qwen 3.5</a></li>

</ul>
</details>

**标签**: `#Microsoft`, `#Qwen`, `#Android GUI agents`, `#open models`, `#mobile AI`

---