---
layout: default
title: "Horizon Summary: 2026-12-27 (EN)"
date: 2026-12-27
lang: en
---

> From 24 items, 4 important content pieces were selected

---

1. [HN Debate: Everyone Is Building Software, Nobody Is Using It](#item-1) ⭐️ 8.0/10
2. [Essay Argues Biology Defies AI's Compute-Scaling 'Bitter Lesson'](#item-2) ⭐️ 8.0/10
3. [North Korean Hackers Used US AI Tools Like Claude to Steal Files From 1,400+ Victims](#item-3) ⭐️ 8.0/10
4. [Hackers Use AI to Breach Chinese Payment Firms' Settlement Accounts](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [HN Debate: Everyone Is Building Software, Nobody Is Using It](https://news.ycombinator.com/item?id=51061881) ⭐️ 8.0/10

A "Tell HN" post on Hacker News argues that AI coding agents have created a severe supply-and-demand imbalance in software: thousands of non-slop projects ship every day, but almost nobody installs or uses any of them. The thread drew roughly 1496 points and 1066 comments, making it one of the most engaged discussions of this topic on the site. The post captures a felt shift in the industry's bottleneck: from writing code to distribution, curation, and adoption, which raises hard questions about how much value AI-generated code actually delivers. It touches developers building endless side projects, open source maintainers, and employers whose hiring signals may no longer match reality. The author suggests the missing piece is coordination, proposing that agents offer people a multiple-choice list of tasks for their tokens to fund, or that larger organizations define the tasks so the output has actual value. It is a subjective commentary post rather than a product or research release, and commenters push back that self-use software has value regardless of adoption.

hackernews · thelamer · Dec 26, 15:10

**Background**: AI coding agents are LLM-based tools that can write, debug, test, and document code, and the practice of "vibe coding" — describing what you want in natural language and accepting whatever the model produces — has made it cheap to spin up a small app. That collapse in the cost of generation has coincided with growing worries about "AI slop": LF Research and the OpenSSF report that 25% of incoming open source pull requests are considered AI slop, and a recent paper describes an "AI-DDoS" effect where plausible but low-quality contributions overwhelm maintainer capacity. With generation near-free, the scarce resources become review, curation, distribution, and demand.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AI_coding_agent">AI coding agent</a></li>
<li><a href="https://openssf.org/press-release/2026/10/30/new-lf-research-survey-shows-generative-ai-cuts-open-source-coding-time-in-half-but-25-of-incoming-pull-requests-are-considered-ai-slop/">LF Research: GenAI Cuts Coding Time But Increases 'AI Slop'</a></li>
<li><a href="https://arxiv.org/abs/2607.04003">[2607.04003] "AI Slop is DDoSing Open Source": Understanding ...</a></li>

</ul>
</details>

**Discussion**: Opinion is split: the top comment compares today's AI output to the early phonograph era, when people recorded "testing 123" for the novelty of hearing their own voice, implying quality and curation eventually arrive. Others celebrate "software for one" — a developer building a custom Android launcher exactly to their taste, and another whose vibe-coded orchid journaling app actually kept the plants alive. The bleakest note comes from a commenter with 20 years of experience who applied to roughly 1000 roles with almost no interviews while shipping dozens of products a year, arguing the software industry is "largely dead."

**Tags**: `#AI coding agents`, `#software industry`, `#open source`, `#developer productivity`, `#tech commentary`

---

<a id="item-2"></a>
## [Essay Argues Biology Defies AI's Compute-Scaling 'Bitter Lesson'](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) ⭐️ 8.0/10

Aaron Feller published a Substack essay arguing that biology's physical, non-modular, and temporally dynamic nature breaks the assumptions behind Rich Sutton's 2019 "Bitter Lesson," which holds that general methods leveraging compute ultimately win. The post drew heavy practitioner engagement (roughly 324 points and 350 comments), with synthetic biologists and chronobiologists chiming in on why scaling compute alone has not solved life-science modeling. The piece pushes back on the dominant "scale compute and win" narrative that has driven much of the recent AI boom, offering concrete biological counterexamples relevant to anyone betting on foundation models for drug discovery, genomics, or cell biology. It also highlights data quality and experimental design — not model size — as the binding constraint in the life sciences. A commenter with five years in synthetic biology notes there are no "API boundaries" in biology — DNA is a physical molecule, RNA can act as an enzyme, and protein function varies with context — undermining the standardization that computing assumes. A chronobiologist adds that virtually every study, mouse or human, is a single time point or scattered across the day, so temporal phase structure is smeared into what gets dismissed as noise, and no AI solution exists for that.

hackernews · JohnHammersley · Dec 26, 14:51 · [Discussion](https://news.ycombinator.com/item?id=51061657)

**Background**: Rich Sutton's 2019 essay "The Bitter Lesson" argued that across 70 years of AI research, general methods that simply leverage more computation — search and learning — have consistently beaten approaches built on hand-crafted human domain knowledge, and that researchers should therefore focus on scalable methods riding Moore's Law. Computational biology is an interdisciplinary field combining life sciences with mathematics, statistics, and machine learning to model biological systems. This essay contends that biological data's physical, non-modular, and time-dependent character makes it a domain where the bitter lesson may not apply.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bitter_lesson">Bitter lesson - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Computational_biology">Computational biology - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Practitioners largely agreed with the essay: a synthetic biologist endorsed the "no API boundaries" point, a chronobiologist described single-timepoint sampling as making temporal modeling untenable, and one commenter argued that biology already has more data than it can process, with AI models actually limiting progress. Others pushed back or reframed the debate — one skeptic suggested the limits are imposed by biologists themselves, while another cited a recent preprint by Carnegie Mellon cognitive neuroscientist Michael J. Tarr on inductive biases in natural versus artificial systems.

**Tags**: `#computational biology`, `#AI/ML`, `#bitter lesson`, `#scientific computing`, `#data quality`

---

<a id="item-3"></a>
## [North Korean Hackers Used US AI Tools Like Claude to Steal Files From 1,400+ Victims](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 8.0/10

A Wall Street Journal investigation reports that North Korean hackers used American AI tools, including Anthropic's Claude, to help develop malware and run phishing attacks, with servers holding files stolen from more than 1,400 victims. The WSJ also reports the group had compromised the computers of at least five Binance employees, two of them executives, before an October incident at the exchange. It is a concrete, documented case of a state-sponsored threat actor abusing commercial LLMs to accelerate malware development and social engineering, undercutting the assumption that vendor safety guardrails prevent offensive use. Crypto exchanges and their employees remain the primary targets, and stolen funds are widely believed to finance North Korea's weapons programs. Chat titles in the hackers' Claude sessions reportedly show them trying to obtain passwords and keystroke data, with a recurring playbook of luring victims into fake video calls, recording them, and pressing them to "update" an app that installs malware. The report is a secondhand summary and does not disclose technical indicators, the specific jailbreak methods, or the model versions involved, so independent verification is limited.

telegram · zaihuapd · Dec 26, 05:56

**Background**: North Korea's state hacking apparatus is tracked under the umbrella name Lazarus Group, and a sub-unit known as TraderTraitor specializes in attacking cryptocurrency companies — the FBI attributed the $1.5 billion Bybit hack in late 2024 to TraderTraitor actors. According to the UN and the US government, Pyongyang uses stolen cryptocurrency to fund its weapons programs. Large language models such as Claude are aligned with safety training to refuse malicious requests, but attackers use jailbreak techniques to steer them into producing offensive code and plausible phishing lures.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wiz.io/blog/north-korean-tradertraitor-crypto-heist">TraderTraitor : Deep Dive | Wiz Blog</a></li>
<li><a href="https://www.wired.com/story/tradertraitor-north-korea-crypto-theft/">TraderTraitor : The Kings of the Crypto Heist | WIRED</a></li>
<li><a href="https://ziosec.com/blog/ai-jailbreak-techniques-in-2026-a-complete-technical-guide-ziosec">AI Jailbreak Techniques in 2026: A Complete Technical Guide | ZioSec</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI-misuse`, `#North-Korea`, `#crypto-theft`, `#threat-intelligence`

---

<a id="item-4"></a>
## [Hackers Use AI to Breach Chinese Payment Firms' Settlement Accounts](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 8.0/10

Multiple payment industry sources told Caixin that hackers used AI tools to breach the bank-enterprise direct-connect (银企直连) settlement accounts of more than 50 Chinese third-party payment institutions, with individual corporate accounts drained of several million yuan. The most recent wave of attacks occurred on the night of December 24, and Caixin reports this is the first mainland China case in a global wave of AI-enabled attacks on financial systems that began in late September 2026. The incident shows that AI-assisted attackers can now chain software vulnerabilities into real, unauthorized money transfers against financial infrastructure, not just data theft. Because bank-enterprise direct-connect interfaces link corporate ERP systems straight to bank payment rails, the weak point is the enterprise software layer rather than the banks themselves, meaning thousands of businesses using similar setups could be exposed. According to payment industry sources, attackers exploited vulnerabilities to enter corporate ERP and OA systems, then modified system code to send transfer instructions directly to banks; most bank-enterprise online banking interfaces reportedly use ERP products such as Kingdee and Yonyou. Two sources confirmed that one company that suffered losses was using a bank-enterprise direct-connect interface provided by an agent (a fourth-party institution) of a Shanghai-based third-party payment firm. No technical details of the specific vulnerabilities or the AI tools used have been publicly disclosed.

telegram · zaihuapd · Dec 26, 15:08

**Background**: Bank-enterprise direct connection (银企直连) is a setup in which a company's ERP or financial software talks directly to its bank's systems, allowing automated balance queries, payments and batch transfers without a human logging into online banking each time. Many Chinese third-party payment institutions resell or operate such interfaces for merchants, often through agents known as fourth-party or aggregated-payment providers, which adds another layer between the enterprise and the bank. ERP and OA systems are the core business and office-automation software that hold these credentials and generate payment instructions, so compromising them effectively gives an attacker a legitimate-looking path to move funds. Since late September 2026, security researchers and the press have reported a wave of attacks in which generative AI tools help adversaries find and exploit vulnerabilities faster than defenders can patch them.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.caixin.com/2026-12-26/102519369.html">黑客借助 AI 攻 击 多家银 企 直联支付账户 有 企 业 被盗划数百万元</a></li>
<li><a href="https://finance.eastmoney.com/a/202612273965154047.html">危险：ERP、财务软件与 银 行 直 连 的安全被AI攻破了！ _ 东方财富网</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/711011260">聚合支付那些事儿 - 知乎 - 知乎专栏</a></li>

</ul>
</details>

**Tags**: `#AI Security`, `#Cybersecurity`, `#Financial Systems`, `#Payment Infrastructure`, `#China`

---