---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 43 条内容中筛选出 5 条重要资讯。

---

1. [DirtyWrap 漏洞致 Linux v4.20 以来几乎所有内核可被提权至 root](#item-1) ⭐️ 9.0/10
2. [影子图书馆元搜索引擎 Anna's Archive 据报已关闭](#item-2) ⭐️ 8.0/10
3. [《Own Your Phone》宣言呼吁立法保障用户对售后代码执行的控制权](#item-3) ⭐️ 8.0/10
4. [Oracle 修复潜伏 24 年的 Oracle24Shell 免登录远程代码执行漏洞](#item-4) ⭐️ 8.0/10
5. [中国团队在 La-Sc 笼型氢化物中实现 270K 超导，两篇论文同期登《自然》](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [DirtyWrap 漏洞致 Linux v4.20 以来几乎所有内核可被提权至 root](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 9.0/10

安全研究员 Juan Agustin Niccolini 公开了 Linux 内核 TLS 子系统（net/tls，即 kTLS）漏洞“Dirty Wrap”（CVE-2026-145930）的细节与利用代码：本地普通用户可以修改自己仅有只读权限的文件在页缓存中的内容，并借此在内存中改写 `su` 程序实现提权至 root。该漏洞的 PoC 开箱即用，影响范围覆盖 v4.20（2018 年）至 v7.4-rc6 的内核以及 RHEL 8.10 等部分向后移植版本，并已在 RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8-10、Debian 12/13 和 Ubuntu 24.04 等六大发行版系列的默认配置下验证成功。 几乎所有 2018 年以来部署的 Linux 系统在默认配置下都受影响，而披露时尚无任何内核版本包含修复，服务器、桌面和云主机面临极宽的暴露窗口。作者还称已在 Ubuntu 22.04 和 24.04 上利用该漏洞从没有挂载卷、没有额外 capability 的默认 Docker 容器逃逸到宿主机 root，这对依赖容器实现的多租户隔离构成威胁。 利用该漏洞需要本机代码执行权限且系统已加载 tls 模块，因此无法直接远程利用；RHEL/CentOS 6、7 不受影响，Ubuntu 26.04 因默认限制加载 tls 模块通常难以利用，Android 则因通常不启用 kTLS 而基本不受影响。文中指出所称的容器逃逸依赖宿主机加载了 tls 模块，并且在讨论发生时还没有包含修复的内核版本发布。

hackernews · MarcScott · 12月17日 00:04 · [社区讨论](https://news.ycombinator.com/item?id=50928210)

**背景**: kTLS（内核 TLS）是 Linux 的内核态 TLS 记录层：它不再完全依赖 OpenSSL 等用户态库加密流量，而是把记录层下沉到内核，还可以把加解密工作卸载到网卡硬件，从而实现零拷贝 HTTPS 与线速 VPN 转发。由于 kTLS 直接操作待发送文件的页缓存页（例如通过 sendfile/splice），该模块中的逻辑缺陷就可能变成“向只读页缓存写入”的原语——这正是 Dirty Pipe、Dirty COW 一类漏洞所属的漏洞类别。这类原语尤其危险，因为它们可以在内存中篡改属于 root 的只读二进制文件（如 `su`），从而无需内核内存破坏竞态即可完成提权。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux 'Dirty Wrap' Exploit Lets Unprivileged Users Gain Root ...</a></li>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap: any user becomes root through kTLS</a></li>
<li><a href="https://kernel-internals.org/net/ktls/">Kernel TLS ( kTLS ) - Linux Kernel Internals</a></li>

</ul>
</details>

**社区讨论**: 有评论者指出近期大多数 Linux 漏洞利用都出自网络协议栈，主张应将网络协议栈与内核空间隔离开，并质疑为何 tls 模块竟然能修改只读页缓存的写权限。不少人对容器逃逸的说法感到困惑，因为容器内无法访问宿主机的 SUID 二进制文件；也有人认为致谢时间线有些奇怪，强调 PoC 开箱即用且尚无修复版本发布，并指出 Android 因通常不启用 kTLS 而未受影响。

**标签**: `#linux-kernel`, `#privilege-escalation`, `#security-vulnerability`, `#container-escape`, `#kTLS`

---

<a id="item-2"></a>
## [影子图书馆元搜索引擎 Anna's Archive 据报已关闭](https://annas-archive.gl/) ⭐️ 8.0/10

由化名“Anna”于 2022 年创立的影子图书馆元搜索引擎 Anna's Archive 据报已关闭；该站点索引了 Z-Library、Sci-Hub 和 Library Genesis 的记录，并将用户引导至第三方来源。其消失引发了 Hacker News 上 2685 分、660 条评论的大讨论，评论者推荐了 Z-Library、LibGen、WeLib 和 open-slum.org 等替代站点。 Anna's Archive 是盗版图书与学术论文最知名的聚合平台之一，因此其关闭对知识开放获取以及担心非正式存档基础设施脆弱性的数字保存倡导者而言是一大事件。它也凸显出富裕机构之外的大量研究与阅读需求，在多大程度上依赖处于法律灰色地带的影子图书馆。 评论者指出，数据副本很可能仍保存在私人手中，但真正托管并做种的人很少；一位评论者抱怨档案的种子分类不足，这让他不愿参与分享。另一位用户表示，他花约 11000 欧元购买了一台配备 18 块 22TB 硬盘的二手 Dell R740xd2 来镜像 Sci-Hub、Z-Library 和 LibGen 的杂志合集，每月电费约 100 欧元，不过他承认别处仍有其他副本。

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**背景**: 影子图书馆是未经授权收录图书、论文和杂志的在线集合，其中最知名的有 Library Genesis（LibGen）、提供付费墙内学术论文的 Sci-Hub，以及 Z-Library。2022 年上线的 Anna's Archive 是一个免费的非营利元搜索引擎，它索引这些馆藏并把用户链接到第三方下载源，将自身定位为依托开源代码、具备抗压能力的索引平台，而不是单一托管站点。这类服务与版权法直接冲突，并面临诉讼和域名查封，因此其基础设施刻意分散在镜像站点和种子之中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>
<li><a href="https://shadowlibraries.github.io/DirectDownloads/AnnasArchive/">Anna ' s archive | Shadow Libraries</a></li>

</ul>
</details>

**社区讨论**: 社区情绪以惋惜和感激为主，许多人称该档案对研究人员和普通公众都是极具价值的资源。主要讨论围绕做种的现实经济性（参与度低、种子分类差、硬件噪音和电费）以及一条被广泛引用的 David Graeber 观点：当正式机构无法服务普通人时，非正式甚至非法的系统会不可避免地自行出现。也有评论者不认为这是终结，指出 Z-Library、LibGen、WeLib 和 open-slum.org 等替代站点仍然存在。

**标签**: `#shadow libraries`, `#copyright`, `#digital preservation`, `#open access`, `#internet freedom`

---

<a id="item-3"></a>
## [《Own Your Phone》宣言呼吁立法保障用户对售后代码执行的控制权](https://www.ownyourphone.org/) ⭐️ 8.0/10

名为“Own Your Phone”的新倡议活动发布了一份宣言，主张设备所有者在购买后对代码执行应拥有不低于甚至高于厂商的控制权，并且行使这一权力必须受到法律保护，使其免受应用和服务的歧视性限制。该网站呼吁建立国际法律保护，禁止厂商规定用户在自己拥有的硬件上能安装什么、不能安装什么。 该倡议把设备所有权重新定义为法律与公民权利问题，而非技术爱好者的个人诉求，直指锁定 bootloader、强制代码签名以及应用层面封杀改装设备等做法，这些做法会迫使用户过早更换硬件。由于同样的限制会波及银行应用、移动支付、passkey 和安全更新，其结果将决定个人在手机日益成为身份与支付基础设施的情况下还能保留多大的控制权。 该宣言建立在两项原则之上：一是“权力对称”，即终端用户对售后代码执行的控制权应等于或大于厂商，绝不应更小；二是“非歧视”，即用户选择行使这一权力时不得被应用或服务惩罚。该倡议属于政策与倡导活动，而非技术发布，并引发了关于权衡取舍的讨论，例如解锁 bootloader 带来的安全风险以及硬件级完整性保障的丧失。

hackernews · todsacerdoti · 12月16日 19:58 · [社区讨论](https://news.ycombinator.com/item?id=50925154)

**背景**: 每部 Android 手机都带有 bootloader，这是在操作系统之前运行的底层代码，负责验证即将启动的固件是否由厂商进行了密码学签名；它默认处于锁定状态，而在支持的设备上可通过 fastboot flashing unlock 解锁，从而允许安装 LineageOS 等自定义固件。解锁通常会触发警告，并可能破坏依赖验证启动（verified boot）的功能，这也是部分应用拒绝在改装设备上运行的原因。在 iOS 一侧，苹果的代码签名机制以及当前 SDK 只支持有限 iOS 版本窗口，意味着即便开发者也无法让应用在几年前的老设备上继续运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ownyourphone.org/en/">Own Your Phone - Fight Planned Obsolescence & Reclaim ...</a></li>
<li><a href="https://source.android.com/docs/core/architecture/bootloader/locking_unlocking">Lock and unlock the bootloader | Android OS core topics ... What Is a Bootloader on Android? Complete Guide What Is Bootloader Unlocking on Android? Risks, Benefits ... What is a Bootloader & how do you unlock it on Android? Find ... What is the bootloader and why do you need it in Android?</a></li>
<li><a href="https://news.ycombinator.com/item?id=50925154">Own Your Phone Initiative | Hacker News</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者总体表示支持，认为“权力对称”和“非歧视”是宣言中最重要的理念，并指出随着 LLM 降低开发门槛，这一议题变得更加紧迫。多位用户分享了具体遭遇：有人批评苹果的代码签名做法和过窄的 SDK 支持窗口，还有一位长期在 OnePlus 5 上使用 LineageOS 的用户表示，仅因解锁了 bootloader 就被银行应用、Google Wallet、Cash App 和使用 passkey 的服务拒之门外，他拒绝被“胁迫着制造电子垃圾”。

**标签**: `#digital-rights`, `#mobile-platforms`, `#right-to-repair`, `#bootloaders`, `#apple`

---

<a id="item-4"></a>
## [Oracle 修复潜伏 24 年的 Oracle24Shell 免登录远程代码执行漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 12 月关键补丁更新中修复了 CVE-2026-127507（代号 Oracle24Shell）。该漏洞潜伏约 24 年，位于 Oracle XML DB 组件中，攻击者无需任何账号即可在数据库服务器上执行操作系统命令，CVSS 评分高达 9.8。漏洞本质是解析 HTTP 认证头时的整数下溢导致越界写，除 XML DB 的 HTTP 接口外，也可通过默认的 1521 端口数据库监听器触发。 这是部署极为广泛的企业级数据库中的一个免登录远程代码执行漏洞，任何暴露在互联网或内网的 1521 监听器都可能成为无需凭据的入口。潜伏 24 年意味着受影响的 Oracle 版本装机量极其庞大，加之公开技术分析与第三方利用代码已经流出，管理员必须尽快打补丁或收紧监听器访问。 受影响版本为 19.3 至 19.32、21.3 至 21.24 以及 23.4.0 至 23.26.3（含 Free 版）；19c 与 23ai 需分别升级到 19.33 和 23.26.4 及以上版本，21c 则需安装 12 月补丁。目前尚未发现确认的在野利用，但该漏洞不会留下常规的登录失败审计记录，安全团队还提醒 Web 应用防火墙不能替代打补丁，因为它可能根本看不到直连数据库监听器的流量。

telegram · zaihuapd · 12月16日 16:25

**背景**: Oracle 数据库的外部连接由 Oracle Net 监听器接收，它默认监听 TCP 1521 端口并使用 TNS 协议建立 SQL 会话。Oracle 数据库还内置了 Oracle XML DB（XDB），这是一种原生 XML 存储与检索技术，负责处理 HTTP 和 WebDAV 流量，本漏洞就出在其中解析 HTTP 认证头的代码里。整数下溢是指某个数值递减到零以下后回绕成极大的数字，在本例中由此造成内存越界写，这正是实现远程代码执行的典型手法。免登录漏洞之所以格外危险，是因为所在代码路径在任何凭据校验之前即可触达；而 9.2、10.2 等已停止支持的老版本同样存在同源缺陷，只是触发路径和利用链偏移略有差异。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html">24-Year-Old Oracle 24Shell Database Flaw Lets Attackers Run Server...</a></li>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24Shell: A 24-Year-Old Pre- Authentication RCE in Oracle ...</a></li>
<li><a href="https://secably.com/learn/ports/port-1521/">Port 1521 (Oracle DB): What It Is & Security Risks | Secably</a></li>

</ul>
</details>

**标签**: `#security`, `#oracle`, `#vulnerability`, `#CVE-2026-127507`, `#remote-code-execution`

---

<a id="item-5"></a>
## [中国团队在 La-Sc 笼型氢化物中实现 270K 超导，两篇论文同期登《自然》](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

吉林大学物理学院刘广韬团队和黄晓丽团队分别独立在高压下的镧-钪氢化物中观测到 270K 及以上的超导转变，两篇独立论文同期发表于《自然》，将此前约 250K 的超导转变温度纪录进一步刷新。 这是目前报道的最高超导转变温度，使氢基超导体进一步逼近室温，并强化了以氢原子振动（声子）为主导机制的证据链。对寻找近常压高温超导体的凝聚态物理和材料研究者意义重大，但距离实际应用仍然遥远。 刘广韬团队在约 255 至 267 GPa 的高压下合成出笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中重复观测到 270K 以上的超导转变。黄晓丽团队在立方结构 La-Sc-H 体系中证实了同等级的超导转变，并通过氢氘同位素替换使转变温度下降约 72K，直接证明氢原子振动是超导配对的关键来源。

telegram · zaihuapd · 12月17日 00:46

**背景**: 富氢材料被视为实现近室温超导的重要候选，因为氢同时具有高声子振动频率和强电子-声子耦合，在常规 BCS 理论框架内可显著提高超导转变温度。在数十万大气压的极端高压下，H₃S、LaH₁₀ 等氢化物的超导 Tc 已达到约 250K。由金属原子与氢笼构成的“笼型”结构是一种被提出的高温超导体设计思路；而同位素替换（用较重的氘替换氢会降低声子频率、从而降低 Tc）则是检验声子是否为配对媒介的经典判据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://iop.cas.cn/xwzx/kydt/202612/t20261217_8326281.html">与德国马普所合作发现LaSc₂H₂₄近室温超导体 - 中国科学院物理研究所</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/2116696802611274190">Nature｜高压三元 La–Sc–H 氢化物中观测到 270 K 以上的超导迹象</a></li>
<li><a href="https://www.163.com/dy/article/LEBA6A7105346RC6.html">我国科研团队刷新超导转变温度纪录|晶体|氢原子|新型高温超导体_网易...</a></li>

</ul>
</details>

**标签**: `#superconductivity`, `#condensed-matter physics`, `#high-pressure physics`, `#materials research`, `#Nature publication`

---