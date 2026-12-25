---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 31 条内容中筛选出 4 条重要资讯。

---

1. [anacron 上游 2.3-46 至 2.3-53 版本被发现植入后门](#item-1) ⭐️ 8.0/10
2. [Calif 披露基于 TLS 漏洞的完整零点击 AirDrop 攻击链](#item-2) ⭐️ 8.0/10
3. [荷兰法院裁定 Meta 必须在荷兰停售智能眼镜](#item-3) ⭐️ 8.0/10
4. [英伟达宣布进军前沿 AI 模型领域](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [anacron 上游 2.3-46 至 2.3-53 版本被发现植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

自 2025 年 12 月起被植入 anacron 上游代码的后门在 oss-security 邮件列表上被公开，受影响版本为 2.3-46 至 2.3-53。Ubuntu 26.10 和 Kali Linux 都发布了受影响的软件包，而 Debian 稳定版不受影响（Debian trixie 只有 2.3-43）。 anacron 通过 task-desktop 和 task-laptop 元软件包被默认安装，因此其中的后门会影响普通台式机和笔记本用户，而不仅仅是服务器。这是继一系列上游供应链投毒事件之后的又一起案例，说明对一个长期稳定的小型工具做一次恶意提交，就可能向下游扩散到众多发行版。 该后门从 /tmp 读取载荷，因此攻击者首先需要具备在该目录写入文件的能力；而且它由多个组件组成、必须同时就位才能生效，暗示其目标是本地权限提升。在虚拟机中用无害载荷测试发现，anacron 会给这个临时文件追加邮件头，使其膨胀到约 4300 字节，因此一条可用的检测命令是 `sudo grep -laF 'Message-ID:1_LbOyJPOl_kNlU008ZLv4k_Uym-q9aY08ZfuTlk0B0=' /tmp/anacron-*`，因为只在 /tmp 中查找 4096 字节文件会漏掉已经运行过的载荷。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**背景**: anacron 是一个类似 cron 的任务调度工具，但它不假定机器持续开机：它读取任务列表文件（通常是 /etc/anacrontab），记录过往运行的时间戳，并补跑系统关机期间被错过的每日、每周、每月任务。由于笔记本和台式机会频繁休眠、关机，这类系统上通常默认就装有 anacron。此类供应链后门——最著名的例子是 2024 年的 XZ Utils 后门——的手法是把恶意代码合入上游项目，让下游发行版在未经额外审查的情况下打包并发布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.man7.org/linux/man-pages/man8/anacron.8.html">anacron (8) - Linux manual page - man7.org</a></li>
<li><a href="https://en.wikipedia.org/wiki/XZ_Utils_backdoor">XZ Utils backdoor - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者确认只有 2.3-46 至 2.3-53 版本受影响，因此未使用 Debian testing 或 sid 的用户无需担心，并指出 Ubuntu 26.10 桌面版、27.04 每日构建镜像以及 Debian testing 的 live 镜像都默认安装了 anacron。不少人质疑这样一个庞大却毫无实际价值、被合入本就稳定老旧软件包的改动为何能被接受，怀疑只是被草率盖章通过。还有人就攻击者的意图展开讨论：由于载荷需要 /tmp 的写权限，它更像是本地权限提升而非远程立足点；其中一位评论者还给出了经实测验证的 grep 检测特征。

**标签**: `#security`, `#supply-chain-attack`, `#backdoor`, `#linux`, `#anacron`

---

<a id="item-2"></a>
## [Calif 披露基于 TLS 漏洞的完整零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

包括资深漏洞研究者 Stefan Esser 在内的 Calif 安全研究人员发布研究，展示了针对 iOS 27.3 的完整零点击 AirDrop 攻击链：从一个 TLS 证书链漏洞入手，再串联 iOS PDF 查看器漏洞实现沙箱逃逸，从而完全控制设备。他们还给出了第二条不依赖该 TLS 漏洞、而是利用窃取设备凭据的攻击路径，Apple 已在 iOS 27.3.1 中修复。 这条攻击链推翻了“仅限联系人”这一 AirDrop 设置能够挡住攻击者的假设：TLS 漏洞可让攻击者伪造机主身份，使传入的传输看起来来自你自己的设备或某位联系人。随后 PDF 漏洞在无需用户交互的情况下突破 iOS 沙箱，因此这属于 Apple 生态中较为严重的一类移动端攻击。 根本原因在于 libboringssl.dylib 中 Google 的 BoringSSL 与 Apple 胶水代码之间的不一致——该层负责把收到的每张证书转换为系统可识别的 SecCertificateRef，从而导致证书链校验可被绕过。Calif 表示 Lockdown Mode 有帮助，因为设备会先询问是否接收文件而非自动接收，但伪造身份依然有效；研究人员同时称仍保留了三枚未公开的关键 iOS 漏洞，其中包括一个沙箱逃逸漏洞。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**背景**: AirDrop 是 Apple 在 iOS、macOS、iPadOS 和 visionOS 上的文件共享功能，通过无线自组网运行，因此传入的传输往往在用户打开任何应用之前就已到达。TLS 证书链是设备在握手过程中证明身份的机制，而 BoringSSL 是 Google 对 OpenSSL 的分支，Apple 以修改后的形式随系统提供。所谓“零点击”攻击意味着受害者完全不需要做任何操作——既不用点击也不用打开链接——这正是把网络协议漏洞与文档解析漏洞串联成沙箱逃逸被认为是最危险的移动端攻击组合的原因，也是 Apple 提供可选加固设置 Lockdown Mode 的背景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can | Calif</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-25-airdrop-zero-click-tls-chain/">How a TLS Flaw Unlocked a Zero-Click iOS AirDrop Attack Chain</a></li>
<li><a href="https://onejailbreak.com/blog/calif-research-details-0-click-airdrop-chain-on-ios-27-3/">Calif Research Details 0-Click AirDrop Chain on iOS 27.3</a></li>

</ul>
</details>

**社区讨论**: 评论者对团队阵容印象深刻，提到 Stefan Esser 在 PHP 安全领域的声望，以及 lcamtuf、Parisa Tabriz、Tavis Ormandy 等人的名字；另一些人则质疑为何 iOS 的 PDF 查看器屡屡被攻破，是否应当更好地沙箱化。反复出现的担忧是那三枚未公开的关键 iOS 漏洞是否已向 Apple 报告，还有读者把 Lockdown Mode 视为实用的缓解手段，同时指出伪造身份这一环节依然成立。

**标签**: `#security`, `#iOS`, `#AirDrop`, `#TLS`, `#exploit`

---

<a id="item-3"></a>
## [荷兰法院裁定 Meta 必须在荷兰停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

2026 年 12 月 24 日，荷兰法院在简易程序（kort geding）中裁定 Meta 必须停止在荷兰销售其带摄像头的智能眼镜。该案由荷兰消费者协会 Consumentenbond 与倡导组织 Offlimits、The Firewall 共同提起。法院认为，外观普通的眼镜迫使旁观者猜测自己是否正被拍摄，还得去辨认微小的 LED 指示灯，这给公众带来了不合理的负担。 这是首批以旁观者隐私为由迫使大型 AI 可穿戴设备退出某一国家市场的裁决之一，可能为欧洲带摄像头可穿戴设备的产品设计、LED 提示要求和市场准入树立先例。由于裁决针对的是“难以分辨录制眼镜与普通眼镜”这一问题，它可能推动监管机构与厂商采用更严格、更易识别的录制提示机制。 该命令来自加速审理的 kort geding（荷兰简易程序，用于在延迟会造成不可弥补损害时发出临时措施），而非完整审判；本案还将 Meta 的眼镜合作方、雷朋品牌母公司 EssilorLuxottica 列为被告。此前 Meta 在 2026 年已收紧旁观者隐私保护，包括推出在用户篡改 LED 录制指示灯时直接禁用摄像头的功能。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**背景**: Meta 的智能眼镜由雷朋母公司 EssilorLuxottica 参与打造，把摄像头和 AI 助手嵌入外观几乎与普通眼镜无异的镜框中，并依靠一个很小的 LED 灯提示正在录制。kort geding 是荷兰法院的快速程序，用于获得紧急临时命令，荷兰的倡导组织已在多起隐私争议中反复使用这一途径。消费者团体认为，这类设备削弱了欧洲隐私规范，因为旁观者无法可靠判断自己何时被拍摄；类似担忧已促使韩国出台相关指引、挪威提出公共场所限制建议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy ...</a></li>
<li><a href="https://www.rnz.co.nz/news/world/3356518/meta-ordered-to-halt-sales-of-smart-glasses-in-the-netherlands">Meta ordered to halt sales of smart glasses in the Netherlands | RNZ</a></li>
<li><a href="https://globallawexperts.com/summary-proceedings-netherlands/">Summary Proceedings Netherlands | Global Law Experts</a></li>

</ul>
</details>

**社区讨论**: 评论区总体支持该裁决，有人称赞法官关于“把警惕义务转嫁给旁观者”的论述；也有人质疑标准是否一致——为何商店监控、手机摄像头或衬衫口袋里的摄像头不受到同样的对待，商家是否享有特殊权利。还有人补充法律背景，指出在公共场秘密拍摄陌生人或录制音频在荷兰已属刑事违法（第 139a–b 条、441b 条），并有一位评论者指出 Luxottica 及热销的雷朋品牌同样被起诉，但在判决中几乎未被提及。

**标签**: `#privacy`, `#surveillance`, `#smart-glasses`, `#regulation`, `#Meta`

---

<a id="item-4"></a>
## [英伟达宣布进军前沿 AI 模型领域](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

黄仁勋宣布英伟达将转型为一家前沿 AI 模型公司，直接与 OpenAI、Anthropic 等自身最大客户展开竞争。他还提出向订阅式"硬件即服务"模式转变，称"凡是有疑问的地方"英伟达将保留对芯片的所有权。 作为全球占主导地位的 AI 硬件供应商，英伟达此举标志着其向模型层纵向整合，并从一次性芯片销售转向经常性租赁收入，对整个 AI 供应链影响重大。同时也与其最大客户形成尖锐的渠道冲突——这些客户既是英伟达的大买家，又可能成为其模型业务的竞争对手。 黄仁勋将订阅模式与市场及监管对追踪芯片最终用途的新需求挂钩，并把这种控制从定位验证扩展到对整条供应链的所有权主张。英伟达已为 H100/H200 推出 GPU 位置验证遥测机制，并要求非美国本土的 neocloud 服务商安装 GPU 追踪软件以验证芯片身份与所在地。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**背景**: 前沿 AI 模型是处于或接近 AI 发展最前沿的最先进通用模型，具备推理、多模态生成和智能体工作流能力，训练它们需要海量算力与数据，这正是几乎所有领先实验室都依赖英伟达芯片的原因。硬件即服务（也称 GPU 即服务）用按小时、按 token 或订阅方式租用算力取代购买实体 GPU，由服务商负责维护、散热和驱动更新。英伟达此举发生在美国出口管制不断收紧的背景下，管制压力促使其部署芯片追踪技术以证明 GPU 的物理位置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.crashbytes.com/analysis/2025-12-10-nvidia-gpu-geolocation-tracking-export-controls">Nvidia Rolls Out GPU Location Tracking to Combat $160M AI Chip ...</a></li>
<li><a href="https://stocktwits.com/news-articles/markets/equity/nvidia-overhauls-export-compliance-ahead-of-jensen-huang-congressional-scrutiny-in-washington/cNR4SbbR9FC">Nvidia Overhauls Export Compliance Ahead Of Jensen...</a></li>
<li><a href="https://www.spheron.network/blog/gpu-as-a-service/">GPU as a Service (GPUaaS): Pricing Models and Providers | Spheron</a></li>
<li><a href="https://www.nvidia.com/en-us/glossary/frontier-models/">What Are Frontier AI Models and How They Work - NVIDIA</a></li>

</ul>
</details>

**社区讨论**: Hacker News 评论者整体持怀疑但佩服的态度：不少人认为黄仁勋巧妙地把出口管制下的芯片追踪要求转化为新的增长引擎，也有人担忧这会与 OpenAI、Anthropic 等客户产生渠道冲突，并举出 3dfx 当年与自家客户竞争的教训。一些人指出机器人场景很有说服力，因为工厂出于延迟、安全和连续性考虑希望推理硬件就放在本地；还有人认为英伟达进军前沿模型的最大障碍是人才，因为少数懂得训练前沿模型的研究者大多认同竞争对手的 AI 安全文化。

**标签**: `#nvidia`, `#ai-models`, `#business-strategy`, `#hardware-as-a-service`, `#robotics`

---