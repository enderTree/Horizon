---
layout: default
title: "Horizon Summary: 2026-12-10 (ZH)"
date: 2026-12-10
lang: zh
---

> 从 37 条内容中筛选出 11 条重要资讯。

---

1. [SemiAnalysis 梳理 VLSI 2026：台积电 A16、英特尔 18A-P、三星 SF2P 及更多前沿技术](#item-1) ⭐️ 9.0/10
2. [月之暗面开源 Kimi K3.1 Pro 权重：2.8T 参数原生多模态智能体模型](#item-2) ⭐️ 9.0/10
3. [Cloudflare 被迫将 1.1.1.1 DNS 服务撤出比利时](#item-3) ⭐️ 8.0/10
4. [iDroid 在普通安卓应用内启动未经修改的 iOS 27](#item-4) ⭐️ 8.0/10
5. [Fortinet 确认 FortiManager 严重认证绕过漏洞已被在野利用](#item-5) ⭐️ 8.0/10
6. [NemesIIS：.NET Framework 的 ASP.NET 编译管道存在严重未授权远程代码执行漏洞](#item-6) ⭐️ 8.0/10
7. [思科安全邮件网关曝出正被利用的未认证 root 远程代码执行漏洞](#item-7) ⭐️ 8.0/10
8. [Datasette 新插件通过 llama.cpp 在本地运行 Qwen 模型，实现离线数据分析](#item-8) ⭐️ 8.0/10
9. [三名研究者称证明布尔函数对称 q 稳定性猜想并用 Lean 4 验证](#item-9) ⭐️ 8.0/10
10. [消息称 DeepSeek 拟科创板 IPO，目标估值约 2500 亿美元](#item-10) ⭐️ 8.0/10
11. [美国两党《TRACE 法案》拟对开源 AI 模型托管平台实施 KYC 身份核验](#item-11) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [SemiAnalysis 梳理 VLSI 2026：台积电 A16、英特尔 18A-P、三星 SF2P 及更多前沿技术](https://newsletter.semianalysis.com/p/vlsi2026) ⭐️ 9.0/10

SemiAnalysis 发布了 VLSI 2026 会议的综述文章，横向对比了台积电 A16、英特尔 18A-P 与三星 SF2P 三大先进制程路线图，同时涵盖 High-NA EUV  stitching（拼接曝光）技术、CFET 晶体管架构、1000 层 NAND 以及 3D 与 Z-Angle DRAM 设计。文章将研讨会上发表的多篇技术论文汇总为一份前瞻性对比，说明各家厂商在未来几代制程中将要交付的技术。 这些制程节点与存储架构将在本十年后半段决定 AI 加速器和高性能芯片的算力、功耗与成本，因此这份对比让芯片设计者和系统工程师能提前判断哪家厂商的路线图更可信。文章同时表明，如今的微缩越来越依赖封装、光刻技巧和 3D 堆叠，而不再只是传统的晶体管缩小。 文章将 High-NA EUV 拼接曝光视为关键使能技术：0.55 数值孔径的光学系统单次曝光视场更小，必须跨曝光边界把图形拼接起来，因而要求设计与工艺协同优化。文章还把 CFET（将 nMOS 与 pMOS 垂直堆叠的器件）定位为后 GAA 时代的关键架构，用以在 1nm 级节点之后继续降低标准单元高度。

rss · Semianalysis · 12月10日 02:40

**背景**: VLSI 研讨会是半导体行业发布制程与电路早期研究的主要场合之一，其论文常常预示着晶圆厂数年后量产的技术方向。High-NA EUV 是 EUV 光刻的下一代形态，通过更高的数值孔径（0.55）实现 10nm 以下的图形分辨率。CFET 将互补的一对晶体管垂直堆叠，以便在全环绕栅极（GAA）器件面积难以为继时继续节省面积；Z-Angle Memory（ZAM）则是一种新兴的 3D 堆叠 DRAM 概念，由英特尔与软银旗下的 Saimemory 推动，被视为 AI 系统中 HBM 的潜在替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.imec-int.com/en/articles/imec-puts-complementary-fet-cfet-logic-technology-roadmap">CFET ( complementary FET ) | imec</a></li>
<li><a href="https://semiengineering.com/tuning-design-and-process-for-high-na-euv-stitching/">Tuning Design And Process For High-NA EUV Stitching</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#TSMC`, `#Intel`, `#Samsung`, `#EUV`, `#memory`

---

<a id="item-2"></a>
## [月之暗面开源 Kimi K3.1 Pro 权重：2.8T 参数原生多模态智能体模型](https://t.me/zaihuapd/45691) ⭐️ 9.0/10

月之暗面在 Hugging Face 上发布了 Kimi K3.1 Pro 的开放权重，这是一个原生多模态智能体模型，总参数 2.8T、激活参数 104B，上下文长度约 100 万 token，权重以 MXFP4 量化形式发布。官方同步在 platform.kimi.ai 开放 API（模型名 kimi-k3.1-pro），兼容 OpenAI 与 Anthropic 两种接口，该模型也是 K3.1 系列的首个成员。 一家头部中国实验室将前沿规模的模型以开放权重形式放出，明显缩小了闭源与开源生态之间的差距，使研究机构和企业可以自行托管万亿级多模态智能体模型，而不必依赖租用。兼容 OpenAI 与 Anthropic 的 API 还降低了迁移成本，现有工具链和智能体框架几乎无需改代码即可切换到 Kimi。 2.8T 总参数与 104B 激活参数的组合说明它采用混合专家（MoE）架构：每个 token 的计算量只与 104B 激活参数相关，但要完整装载一份模型仍需容纳全部 2.8T 参数，因此即便以 MXFP4 形式发布，自托管门槛依然很高。MXFP4 是一种 4 比特浮点格式，可大幅降低显存占用，但目前推理工具链主要针对少数模型验证过支持，实际部署仍取决于各家推理框架的适配进度。

telegram · zaihuapd · 12月10日 10:00

**背景**: Kimi 是月之暗面的旗舰模型系列，其 Hugging Face 模型卡显示，K3.1 Pro 是在 Kimi K3 基础上，通过覆盖数百个下游领域的大规模联合强化学习后训练而来。如今的大模型普遍采用混合专家（MoE）结构，每个 token 只激活一部分参数，因此产生了“总参数”与“激活参数”的区别：前者决定需要多少硬件来承载模型，后者决定每个 token 的计算开销。MXFP4 这类量化格式把权重压缩为 4 比特浮点数，使超大模型能塞进小得多的显存，但可能带来一定的精度损失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">moonshotai/Kimi-K3.1-Pro · Hugging Face</a></li>
<li><a href="https://huggingface.co/docs/transformers/quantization/mxfp4">MXFP4 · Hugging Face</a></li>
<li><a href="https://www.f22labs.com/blogs/active-vs-total-parameters-whats-the-difference/">Active vs Total Parameters: What’s the Difference?</a></li>

</ul>
</details>

**标签**: `#open-weights`, `#LLM`, `#multimodal`, `#Moonshot AI`, `#model release`

---

<a id="item-3"></a>
## [Cloudflare 被迫将 1.1.1.1 DNS 服务撤出比利时](https://blog.cloudflare.com/1111-withdrawal-from-belgium/) ⭐️ 8.0/10

Cloudflare 宣布，由于一项法院命令，它被迫将免费的 1.1.1.1 公共 DNS 解析服务撤出比利时，而不是去满足该命令提出的封锁要求。这意味着比利时的用户将无法再使用这项服务，而它此前一直被作为替代运营商 DNS 的快速、注重隐私的选择。 这一事件开了一个先例：中立的 DNS 解析器可以被当作版权网站封锁的执行节点，从而带来风险——其他国家可能提出类似的过滤要求，或把全球性的基础设施服务商赶出自己的司法辖区。对比利时用户而言，这意味着要退回使用运营商提供的解析器，而它们同样受制于相同的封锁命令，进而影响隐私和基于 DNS 的安全防护。 1.1.1.1 是一个递归解析器，同时支持 DNS over HTTPS 和 DNS over TLS，因此查询可以被加密；Cloudflare 还另外运营一个经过过滤的版本“1.1.1.1 for Families”（1.1.1.2），有评论者建议用它来满足法院要求，而不是整体撤出。此外，DNS 层面的封锁普遍被认为是一种容易绕过的管控手段，因为用户可以更换解析器、启用加密 DNS，或走其他解析路径。

hackernews · janee · 12月10日 10:10 · [社区讨论](https://news.ycombinator.com/item?id=50836021)

**背景**: 域名系统（DNS）相当于互联网的电话簿：解析器负责把 example.com 这样的域名翻译成访问所需的 IP 地址，因此谁控制了解析，谁就控制了用户能找到什么。Cloudflare 于 2018 年与 APNIC 合作推出 1.1.1.1，作为一个速度快、注重隐私的公共解析器，它很快成为最广泛使用的运营商 DNS 替代品之一。欧洲法院近年来频繁发布网站封锁禁令——通常由体育版权方和媒体公司推动——要求 ISP 和 DNS 服务商等中间机构让盗版网站无法访问；本案把这一逻辑延伸到了一个跨境运营的第三方解析器上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/1.1.1.1">1.1.1.1 - Wikipedia</a></li>
<li><a href="https://www.cloudflare.com/learning/dns/what-is-1.1.1.1/">What is 1.1.1.1? - Cloudflare</a></li>
<li><a href="https://en.wikipedia.org/wiki/DNS_blocking">DNS blocking - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者总体上对这一结果持批评态度，认为这是欧洲政策制定者在“搬起石头砸自己的脚”，并主张在如今快速变化的世界里，长达数十年的版权保护期已经不再合理。不少人指出，真正推动强硬执法的是非法足球直播，以及流媒体公司的大力游说；也有人提出了技术或法律层面的变通方案——把比利时的流量导向经过过滤的 1.1.1.1 for Families 服务，或者在境外为比利时用户提供服务，让本地 ISP 不得不自己去封锁这个解析器。

**标签**: `#Cloudflare`, `#DNS`, `#internet policy`, `#copyright enforcement`, `#censorship`

---

<a id="item-4"></a>
## [iDroid 在普通安卓应用内启动未经修改的 iOS 27](https://github.com/tiann/iDroid) ⭐️ 8.0/10

名为 iDroid 的开源项目由 tiann 发布在 GitHub 上，它可以在 arm64 安卓设备的普通应用内，以原生方式启动未经修改的 iOS 27.2.1 固件的用户空间，既不需要 root，也不需要刷机。据项目介绍，它会启动 launchd 以及约 200 个守护进程、backboardd 和 SpringBoard，启动时间不到一分钟，运行速度原生、最高可达 120 FPS。 在竞争对手的平台上以应用形式运行苹果闭源的 iOS 用户空间是一项引人注目的技术壮举，它模糊了模拟、虚拟化与原生执行之间的界限，并在 Hacker News 上引发了大量关注（372 分、133 条评论）。对开发者而言，这暗示着未来测试 IPA 或验证跨平台应用行为时，或许不再需要购买 Mac 和 iPhone。 该项目明确只是演示而非可用产品：早期测试者反馈滑动手势失效（返回操作被安卓系统截获）、相机无法使用、Wi-Fi 无法连接。它与此前工作的区别在于以原生方式运行未经修改的 iOS 用户空间，而不是模拟硬件，不过它只覆盖用户空间而非完整的系统栈。

hackernews · jeswin · 12月10日 04:39 · [社区讨论](https://news.ycombinator.com/item?id=50833569)

**背景**: iOS 是苹果的闭源移动操作系统，其内核 XNU 源自开源的 Darwin 代码，这也是爱好者长期以来能够在非苹果硬件上启动苹果系统组件的原因。此类先例包括把 Apple TV 系统移植到小米电视盒子、把 watchOS 移植到前 iOS 时代的 iPod Nano，以及在多种 arm64 设备上或在 Linux 用户空间中运行 macOS（例如 xnulinux 项目）。iDroid 走的是另一条路线：它不虚拟化整台机器，而是把真正的 iOS 用户空间——即各类守护进程和 SpringBoard 界面层——直接加载在安卓内核与服务之上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hackiosx.dev/">hackiosx: iOS on Android phones</a></li>

</ul>
</details>

**社区讨论**: 评论者对新奇性表示赞赏，但对可用性直言不讳：一位测试者确认 iOS 确实能运行，但遇到滑动手势、相机和 Wi-Fi 失效的问题，称其“作为演示不错，但当前形态并不好用”。其他人补充了先例背景（基于 XNU 的 Apple TV、watchOS 和 macOS 移植，以及 xnulinux），并表达了实际期待——用类似 iDroid 的方案替代 PlayCover 来运行 Things 3 这类 IPA，或者在不购买 Mac 和 iPhone 的情况下验证 iOS 构建。

**标签**: `#iOS`, `#Android`, `#virtualization`, `#reverse-engineering`, `#mobile-development`

---

<a id="item-5"></a>
## [Fortinet 确认 FortiManager 严重认证绕过漏洞已被在野利用](https://www.fortiguard.com/psirt/FG-IR-26-290) ⭐️ 8.0/10

Fortinet 发布安全公告 FG-IR-26-290，确认 FortiManager 中存在一个 CVSS 评分为 9.6 的严重认证绕过漏洞，并且该漏洞已被攻击者在真实环境中积极利用。该漏洞可让攻击者绕过受影响管理设备上的登录认证流程，而厂商确认在野利用，使这一漏洞从“尽快打补丁”的理论风险升级为需要立即应急响应的事件。 FortiManager 是 FortiGate 防火墙等 Fortinet 安全设备的集中管理平台，一旦被攻陷，攻击者就可能掌控本应用于保护网络的安全基础设施本身。由于这是一个可远程触达、无需任何凭据即可利用的认证绕过漏洞，任何将管理界面暴露在互联网或不可信网段的组织，都应假定自身资产可能已被入侵。 CVSS 9.6 属于“严重”级别，但 CVSS 框架衡量的是漏洞本身的固有严重性，而非特定部署环境中的实际风险，后者在很大程度上取决于暴露面。社区成员指出，加固规范本就要求将 FortiManager 这类管理平面置于隔离网段并只能通过堡垒机访问，同时也质疑 FortiAnalyzer 是否适用同样的假设。

hackernews · wondersky · 12月10日 01:10 · [社区讨论](https://news.ycombinator.com/item?id=50831882)

**背景**: 认证绕过漏洞是指登录或身份验证过程中的缺陷，攻击者可借此完全跳过认证、在没有有效凭据的情况下获得访问权限，通常还是管理员权限。CVSS（通用漏洞评分系统）是业界评估漏洞严重性的标准框架，分值范围为 0 到 10，9.0 及以上被归类为“严重”。FortiManager 是 Fortinet 用于集中管理、下发配置和监控 FortiGate 防火墙及其他 Security Fabric 产品的管理设备，因此成为企图关闭或反向利用边界防御的攻击者的高价值目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.strongdm.com/what-is/authentication-bypass-vulnerability">What Is an Authentication Bypass Vulnerability ? | StrongDM</a></li>
<li><a href="https://www.geotrust.com/resources/cvss-vulnerability-severity-levels-explained/">CVSS Severity Levels Explained: What Critical, High, Medium ...</a></li>
<li><a href="https://grokipedia.com/page/FortiManager">FortiManager</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论出现分歧：一些人认为 CVSS 9.6 高估了现实风险，因为最佳实践本就要求将 FortiManager 隔离在堡垒机之后；另一些人则吐槽 Fortinet 软件质量，提到 FortiClient 和 macOS 应用体验糟糕，并询问在即将进行的大规模部署中是否应重新考虑该厂商。也有反对意见表示，自己在基础网络中使用的 FortiGate 路由器一直稳定运行，并希望听到具体的避坑理由。

**标签**: `#cybersecurity`, `#vulnerability`, `#Fortinet`, `#auth-bypass`, `#infosec`

---

<a id="item-6"></a>
## [NemesIIS：.NET Framework 的 ASP.NET 编译管道存在严重未授权远程代码执行漏洞](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 8.0/10

一个编号为 CVE-2026-142748、被命名为 NemesIIS 的严重未授权远程代码执行漏洞影响旧版 .NET Framework 中的 ASP.NET 运行时编译管道，多家安全公司现已报告该漏洞在 IIS 服务器上被实际利用。公开公告最初称截至 12 月 8 日尚未确认遭到利用，但有评论者指出英国 NCSC 随后表示已获悉该漏洞在野被积极利用。 由于该漏洞可经由网络在未授权的情况下被利用，任何仍承载 .NET Framework ASP.NET 内容且暴露于互联网的 IIS 服务器都可能在无需凭据的情况下被攻陷；同一套运行时编译管道还支撑着 Microsoft Exchange Server 和 SharePoint Server 等产品。这使得大量仍在运行旧版 Framework 应用、且往往无法快速迁移的组织直接处于风险范围之内。 根据技术分析，根本原因是 ASP.NET 动态编译管道中对代码生成控制不当（CWE-94），这属于平台级逻辑缺陷而非内存破坏，攻击者只需让请求的 URL 路径包含特制字符便可能触发代码执行。关键之处在于，.NET Core 与 .NET 5 及以上版本不受影响，但 IIS 的默认网站可能在主机自有应用全部基于 Core 的情况下仍启用旧版框架；修复依赖安装 12 月的 .NET Framework 安全更新（按 KB 逐一修补）并排查入侵指标。

hackernews · testemailfordg2 · 12月9日 21:03 · [社区讨论](https://news.ycombinator.com/item?id=50828804)

**背景**: .NET Framework 是微软早期仅限 Windows 的 ASP.NET 运行时，与其后继者、跨平台开源的 .NET Core / .NET 5+ 属于不同产品线；大量业务应用从未迁移，至今仍运行在 Windows  Web 服务器 IIS 上的 Framework 之上。ASP.NET 的“运行时编译管道”是指在请求到达时才按需编译页面与 Razor 视图（而非仅在构建时编译）的机制，正因如此，该管道中的缺陷可以通过一个普通 HTTP 请求从远程触达。此外，IIS 自带一个默认网站，它可能在管理员自认为运行的应用之外独立启用 ASP.NET，这是一处容易被忽视的暴露来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wiz.io/blog/cve-2026-142748-asp-net-framework-remote-code-execution-vulnerability">CVE-2026-142748: ASP.NET Remote Code Execution Vulnerability ...</a></li>
<li><a href="https://kudelskisecurity.com/research/nemesiis">Microsoft .NET Framework ASP.NET Runtime Compilation Code ...</a></li>
<li><a href="https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet">Exploitation of NemesIIS (CVE-2026-142748) Targets IIS ...</a></li>

</ul>
</details>

**社区讨论**: 评论者报告了真实遭遇：有一个团队尽管只运行 .NET Core 应用仍被探测，原因是 IIS 默认网站启用了旧版框架；另有人称朋友的公司当天就被攻陷。讨论普遍认同 .NET Core / .NET 5+ 不受影响、补丁压力落在仍使用 Framework 的用户身上；多位开发者表示托管 WAF 与托管服务如今更像是必备项而非可选项，也有人指出 Razor Pages 与 WCF 的强绑定是迁离旧运行时的主要障碍。

**标签**: `#.NET Framework`, `#security vulnerability`, `#remote code execution`, `#IIS/ASP.NET`, `#patch management`

---

<a id="item-7"></a>
## [思科安全邮件网关曝出正被利用的未认证 root 远程代码执行漏洞](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) ⭐️ 8.0/10

思科披露并修复了 CVE-2026-131530：Cisco Secure Email Gateway 的 AsyncOS 反垃圾邮件引擎存在代码注入漏洞，未认证的远程攻击者可利用该漏洞以 root 权限执行任意命令。该漏洞影响物理和虚拟设备，且与具体设备配置无关。 安全邮件网关通常位于企业邮件链路的关键位置并暴露于互联网，未认证 root RCE 正被积极利用意味着攻击者可能完全控制设备并拦截、篡改或阻断邮件，企业需立即排查和修补。此次事件也加剧了外界对思科邮件安全产品反复出现 root 级漏洞以及维护投入不足的担忧。 漏洞根源在于邮件头解析逻辑的保护不足，可导致未认证攻击者注入并以 root 权限执行任意命令。思科公告指出，受影响范围覆盖物理和虚拟 Secure Email Gateway，且与具体设备配置无关，因此即使设备未做大量定制也应评估暴露风险。

hackernews · wondersky · 12月10日 00:10 · [社区讨论](https://news.ycombinator.com/item?id=50831338)

**背景**: 安全邮件网关（SEG）是部署在邮件路径上的设备或虚拟服务，在邮件到达用户邮箱前检查并过滤垃圾邮件、恶意软件和其他威胁。Cisco Secure Email Gateway 源自思科收购的 IronPort Email Security Appliance，运行 AsyncOS，常被企业部署在网络边缘处理 SMTP 流量。此类设备上的 root 级 RCE 尤其危险，因为网关位于邮件链路中，攻击者可借此拦截、篡改或阻断企业通信。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cisco.com/c/en/us/support/security/email-security-appliance/series.html">Cisco Secure Email Gateway</a></li>
<li><a href="https://www.cisco.com/site/us/en/products/security/secure-email/index.html">Cisco Secure Email Threat Defense Hackers Exploit Cisco Secure Email Gateway Flaw That Can ... Cisco Secure Email Gateway Vulnerability Exploited Cisco Secure Email Gateway SQL Injection Vulnerability Cisco Secure Email Gateway Code Injection Vulnerability Secure Email Licensing - Cisco</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html">Hackers Exploit Cisco Secure Email Gateway Flaw That Can ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 评论者表达了担忧和质疑，指出这是思科邮件产品在不到一年内出现的第四个 root 级漏洞（并提到 CVE-2025-20393、CVE-2026-76461 和 CVE-2026-76519）。有评论者回顾称，IronPort 被收购前有上百名开发者，而多年后思科只有两三名名义上负责该产品的工程师；还有人讨论研究人员究竟如何发现这类高影响企业漏洞——是靠大规模扫描、模糊测试还是 AI。

**标签**: `#security`, `#vulnerability-disclosure`, `#cisco`, `#rce`, `#enterprise-software`

---

<a id="item-8"></a>
## [Datasette 新插件通过 llama.cpp 在本地运行 Qwen 模型，实现离线数据分析](https://simonwillison.net/2026/Dec/9/running-local-llms/) ⭐️ 8.0/10

Simon Willison 发布了新插件 datasette-llama-server，它通过启动 llama.cpp 的 llama-server 子进程来提供本地模型服务，用户可以在 Datasette Agent 中直接对模型提问。在演示视频中，他用 Qwen 3.5 4B（2.7 GB）和 Qwen 4 35B-A3B（58.8 GB）探索 SQLite 数据库、回答关于数据的问题，并用 Datasette Apps 生成了一个自定义仪表盘；模型下载完成后，整个流程可以完全离线运行。 这让本地的开源权重模型成为主流数据探索工具中的一等选项，分析人员可以用大模型查询敏感数据集，而无需把任何数据发送到云端 API。这也说明 4B 级别的小模型如今已足以在笔记本电脑上完成实际的智能体式数据任务，从而降低了 AI 辅助分析的成本与隐私门槛。 该插件自带 llama-server 可执行文件（演示中通过 datasette-llama-server-mac 包安装），用一条 uvx 命令即可同时加载 datasette-apps、datasette-llama-server 和 datasette-agent 并打开 content.db 数据库。在本地运行 58.8 GB 的模型需要大容量内存和磁盘，因此对普通笔记本而言，2.7 GB 的 4B 版本是更实际的选择。

rss · Simon Willison · 12月9日 23:56

**背景**: Datasette 是 Simon Willison 开发的开源数据探索与发布工具，通常通过网页界面和以读取为主的 SQL 查询来浏览 SQLite 数据库。llama.cpp 是一个用 C/C++ 编写的推理引擎，能在消费级硬件上以极简配置本地运行大语言模型，许多本地 LLM 工具底层都依赖它。Qwen（通义千问）是阿里云推出的开源权重模型家族，覆盖从小型到超大型的多种规格。Datasette Agent 与 Datasette Apps 则是让模型能够对数据库发起工具调用，并把结果渲染成应用或仪表盘的组件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp">GitHub - ggml-org/ llama . cpp : LLM inference in C/C++ · GitHub</a></li>
<li><a href="https://en.wikipedia.org/wiki/Qwen">Qwen - Wikipedia</a></li>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi- tool for exploring ...</a></li>

</ul>
</details>

**标签**: `#local LLMs`, `#Datasette`, `#llama.cpp`, `#data analysis`, `#AI tooling`

---

<a id="item-9"></a>
## [三名研究者称证明布尔函数对称 q 稳定性猜想并用 Lean 4 验证](https://arxiv.org/abs/2612.11578) ⭐️ 8.0/10

Adel Javanmard、Vahab Mirrokni 和 David P. Woodruff 在 arXiv 发布论文，声称证明了布尔函数在 q∈[1/2,9]、相关系数 ρ∈[−1,1] 上的对称 q 稳定性猜想，并用 Lean 4 完成了形式化验证。 若得到确认，这将解决布尔函数分析与噪声稳定性中一个核心极值问题，并覆盖完整的参数范围。Lean 4 形式化还为这项高关注度理论结果提供了可机器检验的证明工件。 论文声称结果覆盖整个相关范围 ρ∈[−1,1]，精确刻画了极值函数，并指出 q=1/2 与 q=9 两个端点都是尖锐的、无法再放宽；Lean 4 代码据称发布在 google-research 的 GitHub 仓库中。

telegram · zaihuapd · 12月10日 08:30

**背景**: 布尔函数把比特串映射到 0 或 1，是布尔函数分析中的核心对象，相关研究关注其傅里叶结构、影响力和噪声稳定性。对称 q 稳定性猜想涉及一个带参数 q 的稳定性度量，并断言在平衡布尔函数中独裁函数能最大化该度量。Lean 4 是一个交互式定理证明器和编程语言，可对证明进行机器检查，因此用 Lean 4 形式化有助于降低长数学论证中出现隐蔽错误的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.11578">[2612.11578] A Proof of the Symmetric q-Stability Conjecture ...</a></li>
<li><a href="https://arxiv.org/pdf/2612.11578">A Proof of the Symmetric q-Stability Conjecture for Boolean ...</a></li>
<li><a href="https://mathdb.com/p/365291/symmetric-q-stability-conjecture">Symmetric q-stability conjecture | MathDB</a></li>

</ul>
</details>

**标签**: `#Boolean functions`, `#q-stability`, `#Lean 4`, `#formal verification`, `#theoretical computer science`

---

<a id="item-10"></a>
## [消息称 DeepSeek 拟科创板 IPO，目标估值约 2500 亿美元](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/) ⭐️ 8.0/10

路透社 12 月 10 日援引知情人士称，DeepSeek 计划在 2027 年 2 月 6 日前提交上海科创板上市申请，目标估值约 2500 亿美元。报道还称，DeepSeek 在 2026 年 10 月完成融资后估值超过 6000 亿元人民币，约合 900 亿美元。 若消息属实，这将成为中国历史上规模最大的科技 IPO 之一，也是公开市场对一家以开放权重模型闻名的中国头部 AI 实验室的重要检验。它还可能为中国 AI 行业树立一个高关注度的估值标杆，并为 DeepSeek 提供大规模新资金，用于算力与模型研发。 该报道基于匿名知情人士，提交时间表和 2500 亿美元目标估值均未最终确定，仍需监管审批。这一目标估值约为 2026 年 10 月约 900 亿美元估值的 2.8 倍；知情人士称，若审核提速，DeepSeek 可能在 2027 年年中上市。

telegram · zaihuapd · 12月10日 12:15

**背景**: DeepSeek 是一家总部位于杭州的 AI 公司，由梁文锋于 2023 年 7 月创立，并获得中国量化对冲基金幻方量化的资金支持；它以 DeepSeek-R1 等开放权重的大语言模型而闻名。上海科创板（STAR Market）正式名称为“科技创新板”，于 2019 年推出，是为可能不满足主板盈利要求的科技与创新企业设立的上市平台。因此，赴科创板 IPO 将使 DeepSeek 能够募集公开市场资金，同时保持为中国上市公司。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek_(Company)">DeepSeek (Company)</a></li>
<li><a href="https://grokipedia.com/page/Shanghai_Stock_Exchange_STAR_Market">Shanghai Stock Exchange STAR Market</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#IPO`, `#China AI`, `#STAR Market`, `#AI industry news`

---

<a id="item-11"></a>
## [美国两党《TRACE 法案》拟对开源 AI 模型托管平台实施 KYC 身份核验](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools) ⭐️ 8.0/10

12 月 9 日，美国国会两党议员联合提出《TRACE 法案》，拟要求 GitHub、Hugging Face 等代码与模型托管平台对上传或下载特定 AI 模型、智能体及黑客工具的用户进行“了解你的客户”（KYC）身份核验与登记。适用对象包括与中国、伊朗、朝鲜等“受关注国家”相关的模型和工具，以及能力规模达到美国商务部所定门槛的模型；未履行义务的平台最高可被罚款 5 万美元，违规个人最高可被罚款 1 万美元。 若该法案最终成法，将把金融领域的身份合规机制引入开源 AI 分发的核心基础设施，可能改变模型与代码跨境自由流通的方式以及可访问人群的范围。这也标志着政策取向的转变：前沿 AI 能力与开放模型分发正被视为安全敏感事项，全球的平台、开发者与研究人员都将受到影响。 该法案目前仅为提案，尚未成为法律，且将关键定义留待后续确定，尤其是美国商务部设定的能力门槛以及“受关注国家”的具体范围。合规义务落在托管平台而非模型作者个人身上，这意味着平台需要为受管辖内容的上传与下载两端都建立身份核验流程。

telegram · zaihuapd · 12月10日 13:22

**背景**: KYC（了解你的客户）是银行与金融科技公司在客户开户环节使用的身份核验流程，用于确认用户真实身份并评估风险，通常属于反洗钱合规的一部分。《TRACE 法案》试图把这一模式从金融领域移植到软件与 AI 托管领域：GitHub 是开源项目最主要的代码托管平台，Hugging Face 则是研究人员与企业发布、下载预训练 AI 模型和数据集的主要枢纽。目前这两个平台基本是开放的，任何人注册账号即可下载公开模型，无需身份核验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.okta.com/identity-101/kyc-verification/">The KYC Verification Process: 3 Steps to Compliance | Okta</a></li>
<li><a href="https://huggingface.co/">Hugging Face – The AI community building the future.</a></li>
<li><a href="https://aimec.io/ollama-vs-hugging-face-which-should-you-choose/">Ollama vs Hugging Face : Which Should You Choose? - AIMEC</a></li>

</ul>
</details>

**社区讨论**: 部分开源社区开发者在论坛上表达了担忧，认为此举会抬高个人研发的门槛，并影响开源生态的自由流通。讨论还将该提案与微软总裁布拉德·史密斯此前主张对前沿算力实施 KYC 式核验的演讲联系起来，认为产业界与政策制定者正在向“身份准入”方向靠拢。

**标签**: `#AI regulation`, `#open source`, `#KYC`, `#TRACE Act`, `#tech policy`

---