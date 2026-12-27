---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

> 从 24 条内容中筛选出 4 条重要资讯。

---

1. [HN 热议：人人都在造软件，却没人去用](#item-1) ⭐️ 8.0/10
2. [文章称生物学特性挑战 AI“苦涩教训”式的算力制胜论](#item-2) ⭐️ 8.0/10
3. [朝鲜黑客借助 Claude 等美国 AI 工具行窃，逾 1,400 名受害者文件被盗](#item-3) ⭐️ 8.0/10
4. [黑客借 AI 入侵国内支付机构结算账户，企业被盗划数百万元](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [HN 热议：人人都在造软件，却没人去用](https://news.ycombinator.com/item?id=51061881) ⭐️ 8.0/10

Hacker News 上的一篇「Tell HN」帖文指出，AI 编程智能体已经造成软件领域的严重供需失衡：每天都有成千上万个并非「扔了就忘的垃圾」的项目发布，但几乎没有人去安装和使用。该帖获得约 1496 分和 1066 条评论，成为站内关于这一话题讨论最热烈的帖子之一。 这篇帖文捕捉到了行业瓶颈的真实转移：从「写代码」转向分发、筛选与采纳，这让人不得不追问 AI 生成的代码究竟创造了多少实际价值。它同时牵动三类人群：不断生产个人项目的开发者、开源维护者，以及招聘信号可能已经失真的雇主。 作者认为缺失的一环是协调机制，建议让智能体以多选题的形式把任务列给用户来投放 token，或者由更大的机构来定义任务，从而让产出真正有价值。这是一篇主观评论帖而非产品或研究成果发布，评论者则反驳说，即便没人采用，自用软件本身也有价值。

hackernews · thelamer · 12月26日 15:10

**背景**: AI 编程智能体是基于大语言模型的工具，可以编写、调试、测试并文档化代码；而「氛围编程」（vibe coding）——用自然语言描述需求、直接接受模型给出的结果——让起一个小应用变得极其便宜。生成成本崩塌的同时，「AI 垃圾」（AI slop）的担忧也在上升：LF Research 与 OpenSSF 的调研显示，开源项目收到的拉取请求中有 25% 被视为 AI 垃圾；近期一篇论文还描述了「AI-DDoS」效应，即看似合理但质量低下的贡献把维护者的处理能力压垮。当生成几乎免费时，真正稀缺的就变成了评审、筛选、分发和需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AI_coding_agent">AI coding agent</a></li>
<li><a href="https://openssf.org/press-release/2026/10/30/new-lf-research-survey-shows-generative-ai-cuts-open-source-coding-time-in-half-but-25-of-incoming-pull-requests-are-considered-ai-slop/">LF Research: GenAI Cuts Coding Time But Increases 'AI Slop'</a></li>
<li><a href="https://arxiv.org/abs/2607.04003">[2607.04003] "AI Slop is DDoSing Open Source": Understanding ...</a></li>

</ul>
</details>

**社区讨论**: 社区观点明显分化：最高赞评论把当下 AI 的产出类比为留声机诞生初期，人们为了听见自己声音的新鲜感而对着话筒说「testing 123」，暗示质量与精选终将到来。另一些人则享受「一个人的软件」——有人按自己心意打造 Android 启动器，也有人用氛围编程做出的兰花日记应用真的把植物养活了。最悲观的是一位有 20 年经验的开发者：投了约 1000 个岗位却几乎没有面试，同时一年产出几十个产品，直言软件行业「基本已经死了」。

**标签**: `#AI coding agents`, `#software industry`, `#open source`, `#developer productivity`, `#tech commentary`

---

<a id="item-2"></a>
## [文章称生物学特性挑战 AI“苦涩教训”式的算力制胜论](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) ⭐️ 8.0/10

Aaron Feller 在 Substack 发表文章，认为生物学具有物理性、非模块化和时间动态性的特点，打破了 Rich Sutton 于 2019 年提出的“苦涩教训”（即利用算力的通用方法终将胜出）所依赖的前提假设。该文引发从业者大量讨论（约 324 分、350 条评论），合成生物学家和生物节律研究者纷纷解释为何单纯堆算力无法解决生命科学建模问题。 该文对近年 AI 热潮中盛行的“堆算力就能赢”主流叙事提出反驳，并给出具体的生物学反例，对押注基础模型用于药物研发、基因组学或细胞生物学的人都有直接参考价值。文章还指出，生命科学的真正瓶颈是数据质量与实验设计，而非模型规模。 一位有五年合成生物学经验的评论者指出，生物学中不存在“API 边界”——DNA 是实体分子，RNA 有时充当酶，蛋白质功能随环境变化——这破坏了计算机科学所依赖的标准化假设。一位生物节律研究者补充说，无论小鼠还是人类研究，几乎都是单一时间点采样或散布在全天，导致时间相位结构被抹平进通常被当作“噪声”的部分，而且目前没有 AI 方案能应对这一点。

hackernews · JohnHammersley · 12月26日 14:51 · [社区讨论](https://news.ycombinator.com/item?id=51061657)

**背景**: Rich Sutton 在 2019 年的文章《苦涩的教训》中指出，回顾 70 年 AI 研究史，那些单纯依赖更多算力的通用方法——搜索与学习——始终胜过基于人工领域知识手工设计的方案，因此研究者应聚焦于能借助摩尔定律扩展的可扩展方法。计算生物学是一门将生命科学与数学、统计学及机器学习相结合以建模生物系统的交叉学科。本文认为，生物学数据具有物理性、非模块化和时间依赖等特点，使这一领域可能并不适用“苦涩教训”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bitter_lesson">Bitter lesson - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Computational_biology">Computational biology - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 从业者总体上认同文章观点：一位合成生物学家赞同“没有 API 边界”的说法，一位生物节律研究者称单一时间点采样令时间维度建模难以为继，还有评论者认为生物学已有超出其处理能力的数据，而 AI 模型实际上在限制研究进展。也有人提出反驳或重新框定讨论——一位怀疑者认为限制是生物学家自己施加的，另一位则引用了卡内基梅隆大学认知神经科学家 Michael J. Tarr 近期关于自然系统与人工系统归纳偏置的预印本。

**标签**: `#computational biology`, `#AI/ML`, `#bitter lesson`, `#scientific computing`, `#data quality`

---

<a id="item-3"></a>
## [朝鲜黑客借助 Claude 等美国 AI 工具行窃，逾 1,400 名受害者文件被盗](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 8.0/10

《华尔街日报》的一项调查报道称，朝鲜黑客利用包括 Anthropic 旗下 Claude 在内的美国 AI 工具辅助开发恶意软件并实施钓鱼攻击，相关服务器中存有窃自 1,400 多名受害者的文件。报道还称，在该交易所 10 月发生的一起事件之前，该团伙已入侵了至少 5 名币安员工的电脑，其中 2 人为高管。 这是一个有据可查的具体案例，显示国家支持的黑客组织滥用商用大模型来加速恶意软件开发与社会工程攻击，动摇了“厂商安全护栏足以阻止恶意使用”的假设。加密货币交易所及其员工仍是首要目标，而被盗资金普遍被认为用于资助朝鲜的武器项目。 据报道，黑客在 Claude 会话中的聊天标题显示他们试图获取密码和键盘输入数据，其惯用手法是诱骗受害者参加虚假视频通话并偷录画面，再以“更新”应用为名诱导对方安装恶意软件。该报道属于二手摘要，未披露技术指标、具体的越狱手法或涉及模型版本，因此独立验证的空间有限。

telegram · zaihuapd · 12月26日 05:56

**背景**: 朝鲜的国家级黑客体系以“Lazarus Group（拉撒路集团）”这一总称被追踪，其中名为“TraderTraitor”的分支专门攻击加密货币公司——美国联邦调查局将 2024 年底 Bybit 交易所 15 亿美元被盗案归因于该分支。据联合国和美国政府说法，平壤利用窃取的加密货币资助其武器项目。Claude 等大模型经过安全对齐训练以拒绝恶意请求，但攻击者会利用越狱技术绕过限制，诱导其生成攻击性代码和逼真的钓鱼诱饵。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wiz.io/blog/north-korean-tradertraitor-crypto-heist">TraderTraitor : Deep Dive | Wiz Blog</a></li>
<li><a href="https://www.wired.com/story/tradertraitor-north-korea-crypto-theft/">TraderTraitor : The Kings of the Crypto Heist | WIRED</a></li>
<li><a href="https://ziosec.com/blog/ai-jailbreak-techniques-in-2026-a-complete-technical-guide-ziosec">AI Jailbreak Techniques in 2026: A Complete Technical Guide | ZioSec</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI-misuse`, `#North-Korea`, `#crypto-theft`, `#threat-intelligence`

---

<a id="item-4"></a>
## [黑客借 AI 入侵国内支付机构结算账户，企业被盗划数百万元](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 8.0/10

多位支付行业人士向财新反映，50 多家第三方支付机构的银企直连业务端口结算账户遭黑客借助 AI 工具入侵，个别企业账户资金被盗划数百万元。最近一波攻击发生在 12 月 24 日夜间，财新称这是自 2026 年 9 月末以来黑客借 AI 密集攻击全球金融系统浪潮中的首个中国内地案例。 该事件表明，AI 辅助的攻击者已能把软件漏洞串联成真实的未授权资金划转，而不再只是窃取数据。由于银企直连接口把企业 ERP 系统直连到银行支付通道，薄弱环节在企业软件侧而非银行本身，这意味着大量采用类似架构的企业都可能暴露在风险之下。 据支付行业人士透露，攻击者通过系统漏洞进入企业侧 ERP、OA 系统，修改系统代码后直接向银行下发划款指令；银企业务的网银接口多数使用金蝶、用友等 ERP 系统。两位人士证实，一家出现资金损失的企业所用银企直连接口服务由上海某第三方支付机构的代理商（即第四方机构）提供。具体的漏洞细节和所使用的 AI 工具目前尚未公开披露。

telegram · zaihuapd · 12月26日 15:08

**背景**: 银企直连是指企业的 ERP 或财务软件与银行系统直接对接，从而实现自动查询余额、付款和批量划转，无需人工逐笔登录网银操作。国内许多第三方支付机构为商户提供或转售此类接口，且往往通过被称为第四方或聚合支付的代理商层层拓展，这就在企业与银行之间又多出一层环节。ERP 和 OA 系统是企业存放相关凭据、生成划款指令的核心业务与办公自动化软件，一旦被攻陷，攻击者就获得了一条看起来合规的资金转移路径。自 2026 年 9 月末以来，安全界和媒体已多次报道出现一波攻击潮，攻击者借助生成式 AI 工具以快于防守方修补的速度发现并利用漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.caixin.com/2026-12-26/102519369.html">黑客借助 AI 攻 击 多家银 企 直联支付账户 有 企 业 被盗划数百万元</a></li>
<li><a href="https://finance.eastmoney.com/a/202612273965154047.html">危险：ERP、财务软件与 银 行 直 连 的安全被AI攻破了！ _ 东方财富网</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/711011260">聚合支付那些事儿 - 知乎 - 知乎专栏</a></li>

</ul>
</details>

**标签**: `#AI Security`, `#Cybersecurity`, `#Financial Systems`, `#Payment Infrastructure`, `#China`

---