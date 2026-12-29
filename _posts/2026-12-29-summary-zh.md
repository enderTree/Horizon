---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 31 条内容中筛选出 6 条重要资讯。

---

1. [Anthropic 移除 Claude Desktop 中隐藏的“防欺诈”设备指纹测试](#item-1) ⭐️ 9.0/10
2. [Ansible 官方 Galaxy 仓库遭零日漏洞攻击并被入侵](#item-2) ⭐️ 8.0/10
3. [莫里斯蠕虫原始源代码在 38 年后被寻回](#item-3) ⭐️ 8.0/10
4. [Linux man-pages 项目因资金短缺停止维护](#item-4) ⭐️ 8.0/10
5. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-5) ⭐️ 8.0/10
6. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员账户](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anthropic 移除 Claude Desktop 中隐藏的“防欺诈”设备指纹测试](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 9.0/10

Anthropic 发布支持文档，称已移除 Claude Desktop 中一项隐藏的“防欺诈”测试；该测试在 12 月 15 日至 27 日期间运行，覆盖不到 10% 的 Free、Pro、Max 和 Ultra 账户，公司表示正在删除所收集的数据。测试收集的是经过哈希处理的设备标识符——机器 ID、硬件序列号以及安全芯片（TPM）公钥——这些信息在用户电脑上先被转换为乱码后才上报。 这一事件已成为这家领先 AI 实验室的重大信任与隐私争议：用户是自己发现这次隐蔽的数据收集，而非被提前告知，这让人们质疑那些日益拥有深度系统级权限的桌面 AI 客户端在用户同意与信息披露上的做法。Anthropic 如何处理后续，将影响整个 AI 行业对透明度的预期，也可能尤其在欧洲招致监管关注。 Anthropic 称所收集的细节“因设备而异”，并且只说明了报告中“包含”哪些内容，批评者认为这等于承认完整范围可能并未披露。评论者还指出，该 FAQ 提出了“我的账户是否被包含在内？”这一问题，却没有给个人任何确认答案的途径，而且整篇支持文档既没有道歉，也没有承认不当行为。

hackernews · matthieu_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**背景**: 设备指纹识别是一种防欺诈技术，它把硬件和软件属性——机器 ID、序列号、安全芯片密钥——组合成一个稳定标识符，使服务能跨会话识别同一台设备。在反欺诈与账户安全中，它通常被用作风险信号而非独立的身份验证手段，并且这些数据往往经过哈希处理，以免原始值被传输。由于这些属性基本固定，指纹识别在发现滥用账户方面非常有效，但也带来用户同意与透明度方面的担忧，在欧盟隐私规则下尤其如此。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nhimg.org/articles/device-fingerprinting-for-fraud-detection-privacy-and-trust-tradeoffs/">Device fingerprinting for fraud detection: privacy and trust ...</a></li>
<li><a href="https://docs.seon.io/knowledge-base/device-intelligence/understanding-hashes-device-identification-with-seons-device-intelligence">Understanding Hashes: Device Identification with SEON's ...</a></li>
<li><a href="https://seon.io/resources/device-fingerprinting/">Device Fingerprinting : How It Stops Fraud | SEON</a></li>

</ul>
</details>

**社区讨论**: 评论者几乎一致批评，认为 FAQ 的措辞刻意回避问题——Anthropic 提出了“我的账户是否被包含在内？”却从不给出答案，而只列出收集内容“包含”什么，暗示完整范围仍不为人知。许多人把此次移除视为只因被发现才做的危机公关，并援引此前那条有 768 条评论、标题为“Anthropic 工程师确认在 Claude Desktop 中植入木马”的帖子，要求公司道歉并呼吁欧盟采取监管行动。

**标签**: `#privacy`, `#Anthropic`, `#Claude`, `#device-fingerprinting`, `#security`

---

<a id="item-2"></a>
## [Ansible 官方 Galaxy 仓库遭零日漏洞攻击并被入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

安全公司 Lava 披露，Ansible 官方 Galaxy 仓库中一个已被实际利用的零日漏洞导致该仓库被入侵，攻击发生于 12 月 7 日。Lava 同时发布指引，要求自该日期起直接或通过镜像、缓存下载过 collection 的组织校验所下载内容的完整性。 Ansible Galaxy 是大量基础设施自动化流水线默认使用的 collection 与 role 来源，因此仓库被入侵意味着恶意或被篡改的代码可能直接进入生产环境。该事件凸显出软件包仓库这一开源供应链的“工厂”已成为高价值攻击目标，也促使许多团队重新审视镜像、自建仓库与签名校验等做法。 暴露时间窗口自 12 月 7 日起算，需要校验的不只是直接访问 Galaxy 的用户，还包括通过镜像或缓存获取内容的所有人；Ansible 文档指出 `ansible-galaxy` 支持 GPG 签名校验，但从 Galaxy 服务器安装时该校验可以被关闭。社区成员还整理了用于排查已安装 collection 与 role 的来源、版本和安装日期的命令，以便界定受影响范围。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**背景**: Ansible 是一款开源配置管理与自动化工具，Ansible Galaxy 是其官方仓库，用户从中下载可复用的 collection 与 role——即模块、插件和 playbook 的打包集合，自动化流水线会自动拉取这些内容。供应链攻击的思路是入侵仓库或软件包而非单个目标，从而让恶意代码一次性分发到所有下游使用者。仓库被入侵已成为开源安全领域的反复出现的问题，为此许多组织搭建内部镜像或私有 Galaxy 服务器，以减少对公共仓库的直接依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://docs.ansible.com/projects/ansible/latest/cli/ansible-galaxy.html">ansible -galaxy — Ansible Community Documentation</a></li>
<li><a href="https://derscanner.com/blog/11-examples-of-supply-chain-attacks">11 Supply Chain Attack Examples and How to Prevent Them</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为该事件说明软件包管理仓库是当前风险最高的环节，不少人表示打算把自托管服务收进 VPN 之后以缩小暴露面。有用户把排查已安装 collection 的版本、路径、来源与安装日期的命令交叉发到 Ansible 论坛（此前一条评论疑似因代码片段被删除），也有刚入门的读者提出一个根本性问题：开发者究竟如何判断下载的包是安全的。另有一条更偏思辨的讨论认为，AI 降低了绕过既有防护的门槛，而这些防护是针对旧威胁环境设计的。

**标签**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#incident-response`

---

<a id="item-3"></a>
## [莫里斯蠕虫原始源代码在 38 年后被寻回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 8.0/10

Stratosphere IPS 的一名研究人员讲述了如何追查并找回 1988 年莫里斯蠕虫原始源代码的过程，并于 2026 年 12 月 26 日发布了这篇文章。作者从“总有人手里还留着它”这一设想出发，整理出当年参与分析的 30 多人的名单并逐一联系，最终获得了一份包含 crack.c、hit.c、hosts.c、wds.c、zs.c 等文件的源码压缩包。 莫里斯蠕虫被普遍视为第一起重大互联网蠕虫事件，它直接促成了 CERT 的成立，并导致了美国《计算机欺诈与滥用法案》下的首次定罪，因此一份真实的源码副本对安全研究人员和互联网史学者来说是极为珍贵的一手材料。拥有真正的代码而非二手复原版本，使分析者能够验证其传播机制的真实运作方式。 寻回的压缩包解压后是一个 thing.dir 目录，内含 Makefile 和多个 C 语言源文件，副本已被公开上传至 archive.org。评论者指出该报道存在两处遗漏：没有明显迹象表明作者联系过罗伯特·莫里斯本人，也没有向 1988 年分析过该蠕虫的政府机构提交《信息自由法》申请。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**背景**: 1988 年 11 月 2 日，康奈尔大学研究生罗伯特·莫里斯编写的一个自我复制程序在运行伯克利 UNIX（4.2/4.3 BSD）的 VAX 和 Sun-3 机器上扩散，据称导致当时联网的约 6000 台机器瘫痪，约占当年互联网总量的 10%。它利用了三类攻击途径：Sendmail 的调试模式后门、fingerd 服务中因不安全使用 gets() 导致的缓冲区溢出，以及弱密码或被复用的密码和主机间的信任关系。由于该蠕虫是凭借失控的重复感染而非破坏数据使机器宕机，加之莫里斯本人后来与保罗·格雷厄姆共同创办了 ViaWeb 和 Y Combinator，这一事件至今仍是恶意软件设计与计算机伦理领域的经典案例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm 's original source code , after 38...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://breachroad.com/en/blog/morris-worm-1988/">Morris Worm (1988): How It Worked and What It Broke</a></li>

</ul>
</details>

**社区讨论**: 评论者补充了有价值的背景，贴出了 archive.org 上的代码发布链接，并指出蠕虫同名者罗伯特·莫里斯后来与保罗·格雷厄姆共同创办了 ViaWeb 和 Y Combinator。也有人对报道本身提出质疑，问作者为何似乎从未联系莫里斯本人、是否尝试过向“三字母”情报机构提交《信息自由法》申请，并抱怨文章存在 AI 灌水式的冗长文风。还有一位网络安全初学者提问：这类几十年前的事件对今天的开发者是否仍有借鉴意义。

**标签**: `#cybersecurity`, `#Morris Worm`, `#historical source code`, `#malware analysis`, `#internet history`

---

<a id="item-4"></a>
## [Linux man-pages 项目因资金短缺停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

根据 LWN 邮件列表上发布的消息，Linux man-pages 项目——记录 Linux 系统调用、库接口与内核行为的权威手册页集合——因缺乏资金支持而停止维护。这一声明意味着目前无人负责审核并合并那些几乎随每个 Linux 发行版一起分发的核心文档的更新。 手册页是开发者在调用 Linux 系统调用和 C 库接口时最先查阅的本地参考资料，因此失去专职维护者意味着这项支撑整个社区的基础性文档资产可能逐渐与内核脱节。此事也凸显出，大量关键的开源基础设施实际依赖于极少数无偿或资金来源不稳定的个人。 Michael Kerrisk 从 2004 年到 2021 年一直维护该项目，之后将其移交给继任者，而继任者的离开使项目失去了活跃维护者。社区成员指出，这些手册页被视为对设计的权威声明性文档——正是许多开发者认为不应由 AI 模型自行撰写的那类经人工策展的参考资料，尽管 AI 生成文本的快速进步正日益被拿来当作替代方案。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**背景**: 手册页是 Unix 及类 Unix 系统上软件文档的标准形式，可通过 `man` 命令查看；在 Linux 上，Linux man-pages 项目负责维护涵盖系统调用、库函数以及 procfs 等配置文件的手册页。系统调用是程序向操作系统请求服务时使用的带编号内核入口，其语义几乎完全依赖这些手册页和内核源码来记录。开源维护者资助——为持续的安全、稳定性与日常维护工作直接付费——目前仍然稀缺且往往不够正式，这正是文档类项目尤其脆弱的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://nhimg.org/glossary/open-source-maintainer-funding/">What Is Open Source Maintainer Funding? Definition</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为，此次停摆对整个生态是一场灾难，许多人指出文档与技术写作岗位正是被 AI 冲击最严重的领域，导致被裁员的写作者难以找到新工作。多位开发者认为，经过策展的权威性文档恰恰是 AI 不应取代的部分——其中一人描述了自己设立专门的 `concepts/` 目录，只允许智能体读取而绝不允许其写入——也有人怀念 Kerrisk 时代手册页的清晰文风，以及仅靠读一篇手册页就能解决问题的年代。

**标签**: `#linux`, `#documentation`, `#open-source`, `#maintenance`, `#funding`

---

<a id="item-5"></a>
## [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，就人工智能发展、治理、国际合作和法律责任作出规定，同时为各行业应用发展预留制度空间。 这是中国人工智能领域首部基础性、综合性法律，一旦通过将重塑全球第二大人工智能生态中开发者与部署者的合规义务。草案采取分级分类、动态适应的监管思路，为后续各行业细化规则预留空间，体现灵活、渐进的治理取向。 草案强调统筹发展和安全，明确国家建立人工智能协调机制、完善高效协同的创新体系，并构建覆盖人工智能全生命周期的安全风险防治体系。草案还建立分级分类治理机制并对关键人工智能作出特别规定，同时针对不履行安全义务导致安全风险或严重后果的行为明确了法律责任。

telegram · zaihuapd · 12月28日 08:18

**背景**: 此前中国对人工智能的规范主要依靠部门规章和暂行办法（如生成式人工智能服务管理相关办法），尚无统一的全国性法律。按照中国立法惯例，提请全国人大常委会审议的法律草案通常要经过多次审议和修改后才付诸表决，因此本次初次审议只是立法进程的早期一步。该法若通过，将成为位于现有各行业规定之上的基础性、综合性法律。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/中华人民共和国人工智能法">中华人民共和国人工智能法 - 维基百科，自由的百科全书</a></li>
<li><a href="https://cn.chinadaily.com.cn/a/202612/28/WS6b31f9c5e4b0e14252fd38fc.html">人 工智能 法 草 案 提请 全 国 人 大 常 委 会 会 议 初 次 审 议 - 中 国 日报网</a></li>
<li><a href="https://news.qq.com/rain/a/20261228A0906M00">人工智能法草案提请全国人大常委会初次审议 共6章81条构建分级分类治...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China policy`, `#AI governance`, `#AI safety`, `#legislation`

---

<a id="item-6"></a>
## [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 1.2.0 至 1.2.31 版本存在一个评分为 9.8 的严重漏洞：当 nginx 在未先检查文件是否存在的情况下将请求交给 PHP-FPM 处理时，攻击者无需登录即可创建永久性的管理员账户。该公告以 GHSA-qpc4-4j9q-wc9g 跟踪，指出概念验证代码已经公开、目前尚无修复版本，同时也没有分配 CVE 编号，且尚未确认存在实际攻击。 Cacti 在网络监控场景中被广泛部署，一旦获得管理员权限，攻击者通常可以读取其中保存的 SNMP community string 和设备凭据，从而以监控服务器为跳板进入被管理的网络设备。由于利用代码已经公开且补丁尚未发布，管理员无法等待升级，只能通过修改配置来缓解风险。 研究人员已在实验室中复现该问题，并指出有三种 nginx 配置可以阻止攻击；建议的缓解措施包括限制对 Cacti 界面的访问、在 PHP 的 location 配置块中添加文件存在性检查，或在 php.ini 中设置 cgi.fix_pathinfo=0。此外，防御方还应审查现有 Cacti 账户并检查已存储的 SNMP community string 是否被篡改。

telegram · zaihuapd · 12月28日 13:57

**背景**: Cacti 是一款开源网络监控与绘图工具，通过 SNMP 轮询路由器、交换机与服务器，而 SNMP community string 相当于访问这些设备管理面的共享凭据，因此 Cacti 被提升到管理员权限往往意味着可以进一步渗透到被监控的网络设备。该漏洞的根本原因属于经典的 nginx 与 PHP-FPM 配置缺陷类别：当 nginx 未确认文件确实存在就把 URI 交给 PHP-FPM，同时 PHP 启用了 cgi.fix_pathinfo 时，PHP 可能解析并执行 Web 服务器本不打算暴露的路径，这一模式此前也出现在 CVE-2019-11043 的 PATH_INFO 漏洞中。针对此类部署的通用加固建议是在 PHP 的 location 配置块中使用 try_files，并将 cgi.fix_pathinfo 设为 0，这两项控制中任意一项生效即可阻止利用附加路径进行攻击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.f5.com/company/blog/nginx/php-fpm-cve-2019-11043-vulnerability-nginx">Addressing the PHP-FPM Vulnerability (CVE-2019-11043) with NGINX</a></li>
<li><a href="https://blog.rottenwifi.com/how-to-find-and-set-cgi-fix_pathinfo-in-php-ini-for-nginx/">cgi . fix _ pathinfo in php.ini for Nginx : Set It to 0 and Verify PHP - FPM</a></li>
<li><a href="https://www.paessler.com/it-explained/what-is-an-snmp-community-string">What is an “SNMP Community String”? – IT Explained | PRTG SNMP Community String: What It Is & How to Secure It SNMP Community Strings Tutorial and Monitoring Tool Automation SNMP Options - Cacti Documentation SNMP… Strings Attached! - Black Hills Information Security</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#cacti`, `#nginx`, `#php-fpm`, `#unauthenticated-admin-creation`

---