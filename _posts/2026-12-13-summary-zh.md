---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 24 条内容中筛选出 6 条重要资讯。

---

1. [OpenAI 预印本声称证明 abc 猜想与扩展黎曼猜想，附带约十万行 Lean 形式化代码](#item-1) ⭐️ 10.0/10
2. [联发科 Wi-Fi AP 驱动漏洞可绕过 WPA2/WPA3 认证并恢复 SAE 密钥](#item-2) ⭐️ 9.0/10
3. [Casey Handmer 用不到 100 美元的 GPU 流水线发现阿尔茨海默病论文中的重复图像](#item-3) ⭐️ 8.0/10
4. [Home Assistant 2026.12.2 修复 orjson 严重漏洞](#item-4) ⭐️ 8.0/10
5. [日本 CA 机构 SECOM 签发 101 万张序列号可预测的证书](#item-5) ⭐️ 8.0/10
6. [OpenAI 发布 GPT-6.3 Astra：原生理解音视频，API 价格不变](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI 预印本声称证明 abc 猜想与扩展黎曼猜想，附带约十万行 Lean 形式化代码](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 在其 GitHub 数学仓库中发布了一篇标注日期为 2026 年 12 月 11 日的预印本，声称证明了 abc 猜想，并同时给出了扩展黎曼猜想的证明。该论文还附带了一套规模庞大的 Lean 形式化代码，总计约十万行，其中 abc 相关部分约 2.7 万行、超越性相关结果约 7 万行，均不含 mathlib 本身。 如果证明成立，这将解决数论中两个最著名的未解难题；而它们以机器可检验的 Lean 代码而非纯文字形式出现，也标志着前沿数学的生产与验证方式正在发生真正的转变。此事同时加剧了 AI 实验室与数学家之间争夺重大成果首发权之争。 该预印本据称证明了扩展黎曼猜想，而后者可推出经典黎曼猜想；评论者指出，它似乎独立于 Levent Alpöge 早前归功于 Claude 的另一份广义黎曼猜想（GRH）证明。仓库历史记录中还提到，Alpöge 与一位同事于 2026 年 12 月 7 日宣布借助 Claude 在相关问题族（383 和 384）上取得成果，而 OpenAI 则强调自己的方法揭示了数论与张量欧氏几何之间的独特联系。关键提醒在于：Lean 形式化仍然依赖于其命题陈述以及任何公理或未证前提的正确性，因此独立评审不可或缺。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想由 Joseph Oesterlé 与 David Masser 于 1985 年提出，讨论满足 a + b = c 的正整数三元组，并预言 c 不会远大于 a、b、c 三者不同素因子之积。黎曼猜想断言 zeta 函数的所有非平凡零点都位于同一条临界线上，而扩展黎曼猜想把它推广到数域的 Dedekind zeta 函数，并且可以推出经典版本。Lean 是一种证明助手，定理以代码形式书写并由机器检验，配有名为 mathlib 的共享库；在 Lean 中完成形式化能带来极高可信度——前提是其中的定义如实刻画了原本要表达的命题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者指出，这次发布意味着在大约三周内出现了两份看似独立的黎曼猜想证明，并质疑 Levent Alpöge 为何先行预告成果却迟迟不公开，认为这种做法草率，等于邀对手抢先冲线。也有人深入形式化细节，把约十万行的 Lean 证明拆分为 abc 部分与超越性部分；还有评论将当下比作早期的“氛围编程”（vibe coding）——最初产出结构古怪，后来却逐渐变得真正有用。

**标签**: `#mathematics`, `#abc-conjecture`, `#Riemann-hypothesis`, `#Lean-theorem-proving`, `#AI-for-math`

---

<a id="item-2"></a>
## [联发科 Wi-Fi AP 驱动漏洞可绕过 WPA2/WPA3 认证并恢复 SAE 密钥](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

安全研究员 Mohammed al-Ramadany 于 12 月 12 日披露了联发科专有 mt_wifi 接入点驱动中的一组严重漏洞，其中包括可分两步绕过认证、无需密码即可接入 WPA2 和 WPA3 网络，恢复 WPA3 SAE 会话密钥，以及可在认证前触发路由器重启的拒绝服务攻击。他在 GL.iNet GL-MT6000 上演示了这些漏洞，并表示他检查过的所有固件版本均未修复。 联发科的 Wi-Fi 芯片被全球大量路由器和接入点采用，涉及 GL.iNet、华硕、小米、TP-Link、Cudy 等品牌，并在 OpenWrt 生态中被广泛使用，因此该驱动中的预认证绕过漏洞使规模极其庞大的设备群体面临风险。由于这些漏洞在交换任何凭据之前即可被利用，普通用户即便设置强 Wi-Fi 密码也无法自我防护。 该披露将 WPA2/WPA3 认证绕过描述为一个两步过程，并指出 WPA3 攻击还能恢复会话密钥，而拒绝服务攻击则完全不需要事先认证。受影响的是厂商固件中随附的联发科闭源 mt_wifi 驱动，且文章在发布时并未提及 CVE 编号或联发科的官方补丁。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**背景**: WPA3 用 SAE（对等实体同时认证，又称 Dragonfly）取代了 WPA2 的预共享密钥握手，其设计目标是抵御对 Wi-Fi 密码的离线字典攻击；而一旦攻击者能恢复由此产生的会话密钥，这项保护就基本失效。“预认证”意味着攻击者无需有效凭据、也无需先关联网络，任何处于信号范围内的无线设备都能发起攻击。联发科的 mt_wifi 是随厂商路由器固件分发的专有驱动，与 OpenWrt 常用的社区版 mt76 驱动并不相同，因此修复取决于各厂商是否推送更新固件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.systemdesign.academy/explained/mediatek-wifi-driver-vulnerabilities">MediaTek Wi-Fi driver flaws: WPA3 bypass explained</a></li>
<li><a href="https://forum.level1techs.com/t/mediatek-wifi-ap-vulnerability/262011">MediaTek wifi AP vulnerability - Science, Engineering ...</a></li>
<li><a href="https://xab.info/en/posts/mediatek-wi-fi-driver-vulnerability-routers">MediaTek Wi-Fi Driver Under Threat: Passwordless Connection ...</a></li>

</ul>
</details>

**社区讨论**: 评论者认为这属于一类反复出现的问题：有人指出大约 15 年前的一个 WPS 认证绕过漏洞，同样能在 WPS 被“禁用”的路由器上奏效。还有人将其与博通家用路由器 Wi-Fi 协议栈中的类似漏洞相提并论——该漏洞允许未经认证的无线攻击，据称因博通认为没有必要而未分配 CVE；另一位评论者则强调，联发科实际上已是全球 AP 和路由器的默认供应商，并被 OpenWrt 广泛采用。一位 GL-MT6000 用户还给出了实用警告：该设备的 SSH 默认绑定所有网卡、防火墙默认策略为 ACCEPT，且启用了密码认证，因而暴露在公网上。

**标签**: `#security`, `#wireless`, `#wpa3`, `#mediatek`, `#vulnerability-disclosure`

---

<a id="item-3"></a>
## [Casey Handmer 用不到 100 美元的 GPU 流水线发现阿尔茨海默病论文中的重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer 搭建了一条自定义的 GPU 图像匹配流水线，把同一位研究者各篇论文中的每一个图像区域与其他所有图像区域逐一比对，在允许裁剪、缩放、旋转、镜像、重新着色和对比度反转的前提下，找出在两篇不同论文中出现的相同像素。整个“全对全”比对只消耗不到 100 美元的算力，在一张 GPU 上几天就能跑完。 这项调查表明，面向整个文献规模的系统性图像完整性筛查如今已便宜到个人在周末就能完成，这让至今仍未对每篇投稿做此类检查的期刊和出版社面临压力。这类发现直接影响人们对阿尔茨海默病研究的信任，而该领域此前已因图像操纵指控导致关键论文及其衍生结论受损。 该流水线的范围限于某一位研究者的成果，而非对整个文献做全对全扫描；作者还指出，被撤稿的论文往往丢失了图件文件，而许多 NIH 作者手稿从未包含这些文件，因此可检索的语料并不完整。这一方法本质上是暴力式的特征/像素匹配，显式容忍常见的图件变换，这也正是它能发现简单查重会漏掉的重复使用的原因。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 在不同图件和不同论文之间重复使用或复制图像区域（有时还通过旋转、镜像或改变对比度来掩盖），是伪造或篡改研究的典型特征之一，若干备受关注的阿尔茨海默病研究成果正是因此受到质疑。期刊历来依赖审稿人人工审查或 Proofig、ImageTwin 等商业工具，而研究者则长期使用来自取证与计算机视觉领域的感知哈希和近似重复图像检测技术。Handmer 的贡献在于把这类方法变成一种无监督、GPU 加速的批处理流程，用于大批已发表论文，且成本几乎人人都负担得起。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://casrai.org/guides/detecting-image-manipulation-in-figures">Detecting Image Manipulation in Figures — CASRAI</a></li>
<li><a href="https://www.proofig.com/image-manipulation-detection/">Scientific Image Manipulation Detection & Alteration Analysis ...</a></li>
<li><a href="https://app.cochat.ai/papers/10.1016/j.ipm.2025.104086">Effective near- duplicate image detection using perceptual hashing ...</a></li>

</ul>
</details>

**社区讨论**: 有评论者询问，这种匹配能否不按作者过滤，而是对整个文献做全对全比对；也有人指出撤稿论文通常会丢失图件文件、许多 NIH 手稿从来就没有这些文件，从而限制了可用语料的范围。还有人肯定这项工作的价值，但批评其 AI 辅助生成的文字读起来很费劲；一位评论者则认为“照顾老人实际上正在拖累年轻人的未来”这句话在道德上比已记录在案的图像丑闻更令人不安。

**标签**: `#research-integrity`, `#image-forensics`, `#alzheimers-research`, `#scientific-publishing`, `#peer-review`

---

<a id="item-4"></a>
## [Home Assistant 2026.12.2 修复 orjson 严重漏洞](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant 于 2026 年 12 月 11 日紧急发布 2026.12.2 版本，作为一次计划外的关键安全更新，修复了源自第三方 JSON 库 orjson 未修补漏洞的安全问题。包括 2026.12.1 在内的所有此前版本均受影响，官方敦促用户立即升级。 Home Assistant 是部署最广泛的开源家庭自动化平台之一，许多实例通过远程访问功能暴露在公网上，因此核心解析依赖中出现可被远程触发的漏洞会让庞大用户群面临风险。这一事件也说明，一个被成千上万个 Python 项目使用的底层库可能演变为系统性的供应链隐患。 漏洞本身存在于 orjson 中；Trail of Bits 指出，2026 年 8 月 14 日发布的 orjson 3.12.0 虽然重构了代码，却并未真正修复问题，独立测试显示攻击者可以实现代码执行和绕过访问控制。由于 Home Assistant 无法直接修复上游库，本次补丁应当限制了不可信 JSON 的解析方式；使用容器或自定义配置目录的用户在升级前应先确认备份可用。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**背景**: orjson 是一个速度极快的第三方 Python JSON 库，因其性能优势常被用作标准 json 模块的替代品，并支持数据类、日期时间、NumPy 数组和 UUID 等类型。Home Assistant 是一个基于 Python 的智能家居平台，其各类集成需要不断解析来自设备、云 API 和 Webhook 的 JSON 数据，这意味着不可信输入会频繁流经该库。安全公司 Trail of Bits 于 2026 年 7 月 25 日发现这些缺陷，8 月 6 日向维护者发送邮件，并于 2026 年 12 月 10 日公开披露——正好是本次 Home Assistant 版本发布的前一天。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://cybersecuritynews.com/python-json-library-orjson-flaws/">Critical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>
<li><a href="https://pypi.org/project/orjson/">Fast, correct Python JSON library supporting dataclasses, datetimes...</a></li>

</ul>
</details>

**社区讨论**: 社区评论整体对升级体验持正面态度，有人称赞 Home Assistant 一键备份并升级的流程非常省心；但也有人提醒，自己在 Docker 环境配合外部配置目录从 2026.9 升级后丢失了全部设备名称。另一些评论纠正了报道的表述，指出存在漏洞的是 2026.12.1 及更早版本、2026.12.2 才是修复版本，并附上了 orjson 缺陷的 Hacker News 讨论帖以及 Nabu Casa 关于远程访问安全的另一则公告链接。

**标签**: `#security`, `#vulnerabilities`, `#home-assistant`, `#orjson`, `#python`

---

<a id="item-5"></a>
## [日本 CA 机构 SECOM 签发 101 万张序列号可预测的证书](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 8.0/10

Mozilla 于 2026 年 10 月 30 日在 Bugzilla 缺陷 2096366 中披露，日本证书颁发机构 SECOM Trust Systems 的部分签发环境在生成证书序列号时以系统启动时间作为随机数生成器的种子，导致约 101 万个序列号随机性不足、可被复现。SECOM 已于 2026 年 11 月 5 日更换生成器并移除时间依赖种子，此后签发的证书不受影响，但截至 11 月 30 日仍有 143,179 张受影响证书处于有效状态。 按照 RFC 5280 的要求，证书序列号应当唯一且不可预测，因此一家被公开信任的 CA 采用以启动时间为种子的随机数生成器，属于实打实的信任与合规失效，会动摇证书透明度日志、预证书处理以及吊销工具所依赖的前提假设。任何依赖 SECOM 根证书的 TLS、代码签名或 S/MIME 基础设施运营者，都可能需要评估这些受影响证书是否仍在服役；而此类问题反复出现，最终可能危及该 CA 在浏览器根证书计划中的地位。 该缺陷使序列号变得可预测、可复现，但并不等同于私钥泄露，因此实际攻击面相对较窄，主要集中在序列号碰撞、预证书或证书透明度日志操纵，以及推断签发时间等方面。问题由独立的第三方研究者发现，而非 SECOM 自身审计所察觉；只有 2026 年 11 月 5 日修复之前签发的证书受影响，且在修复数周后仍有约 14.3 万张证书处于有效状态，形成一条较长的“尾巴”。

telegram · zaihuapd · 12月12日 13:39

**背景**: 证书颁发机构（CA）是被浏览器和操作系统信任、用来为公钥背后身份背书的实体，其方式是签发 X.509 证书。每张 X.509 证书都带有一个在签发 CA 范围内必须唯一的序列号，客户端依靠它来在吊销列表和证书透明度日志中定位证书。这些序列号本应来自密码学强度的随机源；若用进程启动时间这类可预测的值作为生成器种子，输出就会变得确定，这一弱点此前已在针对 OpenSSL 生成 X.509 序列号的研究中被记录过。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://onlinelibrary.wiley.com/doi/pdf/10.1155/2019/6013846">The Prediction of Serial Number in OpenSSL’s X.509 Certificate</a></li>
<li><a href="https://www.researchgate.net/publication/332823999_The_Prediction_of_Serial_Number_in_OpenSSL's_X509_Certificate">The Prediction of Serial Number in OpenSSL’s X.509 Certificate</a></li>

</ul>
</details>

**标签**: `#security`, `#PKI`, `#TLS certificates`, `#vulnerability disclosure`, `#cryptography`

---

<a id="item-6"></a>
## [OpenAI 发布 GPT-6.3 Astra：原生理解音视频，API 价格不变](https://t.me/zaihuapd/45738) ⭐️ 8.0/10

OpenAI 发布旗舰模型 GPT-6.3 Astra，面向 ChatGPT 和 Codex 的 Plus、Pro、Business、Edu、Enterprise 用户及 API 开放，API 价格维持每百万 token 输入 8 美元、输出 40 美元不变。该模型首次可直接理解音频和视频，Plus、Pro、Business 用户用量提升至上一代的 3 倍，API 速度提升 25%，并新增持久模式（Persistent Mode）。 原生音视频理解有望省去单独的转录和抽帧流程，使开发者更容易构建能理解会议、视频和实时媒体的助手。API 价格不变的同时提高用量上限和速度，可能加速企业采用，并加剧旗舰多模态模型之间的竞争。 据称新增的持久模式可让 Astra 在单个复杂任务上持续工作最长 24 小时，例如代码迁移、游戏开发或监控长时间运行的任务，并通过 Codex 提供。该消息本身只是一则简短的 Telegram 帖子，没有基准测试、安全评估或独立验证，因此对性能宣称应保持谨慎。

telegram · zaihuapd · 12月13日 02:29

**背景**: 大多数多模态模型处理视频时会先抽取静态帧并单独转录音频，这可能丢失运动、时序和声学线索。GPT-6.3 Astra 被描述为能直接感知视频中的运动和声音，这种能力通常被称为原生音视频理解。持久模式是 Codex 中的一项设置，让模型获得远超常规最大推理努力的时间，从而在长时间多步骤任务中质疑假设并逐步改进。Codex 是 OpenAI 的 AI 编程智能体，可通过 ChatGPT 网页版、命令行工具、桌面应用和 IDE 集成使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mindstudio.ai/blog/gpt-6-3-astra-video-audio-understanding">GPT-6.3 Astra's Native Audio-Video Perception, Explained</a></li>
<li><a href="https://developers.openai.com/api/docs/guides/persistent-reasoning">Persistent reasoning | OpenAI API</a></li>
<li><a href="https://cryptobriefing.com/openai-codex-persistent-mode-gpt-6-3-astra/">OpenAI details Persistent Mode for Codex running on GPT-6.3 Astra</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#GPT-6.3 Astra`, `#multimodal AI`, `#API pricing`, `#model release`

---