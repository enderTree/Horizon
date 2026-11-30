---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 30 items, 3 important content pieces were selected

---

1. [Why a €1 email inbox is impossible under EU telecom rules](#item-1) ⭐️ 8.0/10
2. [UT Dallas Team Stores Encrypted Data in Living Human Cells](#item-2) ⭐️ 8.0/10
3. [Amazon plans to sell its custom AI chips to outside companies](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Why a €1 email inbox is impossible under EU telecom rules](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 8.0/10

A developer published a first-hand post explaining why he cannot offer a €1/month email inbox: because EU law classifies email hosting as a "publicly available electronic communications service," triggering obligations such as NIS2 registration in every member state where the service is offered, 24-hour incident reporting, GDPR-grade data handling, and lawful-interception readiness. The post reached the front page of Hacker News, drawing 776 points and 342 comments. The piece makes concrete a broader worry for the indie and small-hosting community: compliance overhead is largely fixed-cost, so a law aimed at large providers effectively bars micro-scale entrants from whole categories of infrastructure software. It matters because the same pattern shows up well beyond email, affecting anyone who wants to sell small hardware, networking, or communication services in the EU. The core dispute is legal interpretation: NIS2's scope borrows the definition of electronic communications services from Directive (EU) 2018/1972, which does cover interpersonal communications services such as email, yet earlier EU case law treated web-based email as not a telecom service. Commenters also note that in Germany, once a provider passes 10,000 accounts, it must buy a certified "SINA Box" for lawful interception under the TKÜV, plus analogous e-waste registration burdens for anyone shipping hardware.

hackernews · amaccuish · Nov 29, 18:35 · [Discussion](https://news.ycombinator.com/item?id=50690685)

**Background**: NIS2 is the EU's updated cybersecurity directive, which member states transpose into national law and which obliges "essential" and "important" entities to register, manage cyber risk, and report incidents within 24 hours. The question of who counts as an electronic communications provider traces back to the European Electronic Communications Code (Directive 2018/1972), which covers services normally provided for remuneration over electronic networks, including interpersonal communications services like email, VoIP and messaging. In Germany, TKÜV additionally sets out the technical and organisational requirements for lawful interception of telecommunications, which is why providers are said to need a certified interception box beyond a certain size.

<details><summary>References</summary>
<ul>
<li><a href="https://braindetox.kr/en/posts/eu_nis2_small_email_provider.html">NIS2 and Small Email Providers: What Articles 2 and 26 Say</a></li>
<li><a href="https://www.dwt.com/insights/2019/06/web-based-email-is-not-a-telecom-service-under-eu">Web-Based Email is Not a Telecom Service Under EU Law</a></li>
<li><a href="https://news.ycombinator.com/item?id=50690685">Why I can't sell you a €1 email inbox | Hacker News</a></li>

</ul>
</details>

**Discussion**: The thread is genuinely informative rather than one-sided: the top comment pushes back hard on the author's legal reading, arguing that email is an ancillary feature of a blog rather than a primary service and that a lawyer is needed to interpret "publicly available." Others add jurisdiction-specific detail (Germany's SINA Box at 10,000 accounts, EU-wide e-waste registration for hardware sellers), while some commenters defend the NIS2 requirements as reasonable and suggest that registration for small firms should be limited to their home country.

**Tags**: `#eu-regulation`, `#nis2`, `#compliance`, `#email-hosting`, `#small-business`

---

<a id="item-2"></a>
## [UT Dallas Team Stores Encrypted Data in Living Human Cells](https://news.utdallas.edu/science-technology/data-storage-in-living-cells-2026/) ⭐️ 8.0/10

Researchers at UT Dallas developed DNA CODEC (Compressed Obfuscated DNA Encoding in Cells), which encodes digital information into DNA sequences inserted into the genome of living human kidney cells, as reported in Nature Communications. They wrote 272 characters of a song into cells that divided for 10 rounds over roughly a month, and retrieved the data accurately after every division. This is the first system to combine data storage, obfuscation and controlled access inside living mammalian cells, suggesting a path toward traceable genetic archives for engineered cells used in medicine or research. If it scales, living cells could become a long-lived, self-replicating storage medium with built-in encryption. Reading the data requires a separately stored masking sequence that acts as a key; without it, a message this short has more than 10^179 possible reconstructions. The team estimates that a cell population smaller than a raindrop could hold hundreds of megabytes, and multi-site writing could reach several gigabytes.

telegram · zaihuapd · Nov 30, 02:05

**Background**: DNA digital data storage encodes binary data into synthesized DNA strands, exploiting DNA's extreme density and longevity as an archival medium. Most approaches store data in test tubes of synthetic DNA, but this work instead writes information into the genome of living cells, so the data is copied along with the cell's own DNA during division. Obfuscation adds a security layer: the payload is scrambled with a masking sequence kept outside the cells, so anyone who sequences the genome without the key cannot recover the message.

<details><summary>References</summary>
<ul>
<li><a href="https://phys.org/news/2026-11-dna-storage-human-cells-access.html">DNA storage system holds data in living human cells and protects...</a></li>
<li><a href="https://en.wikipedia.org/wiki/DNA_digital_data_storage">DNA digital data storage - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#DNA storage`, `#synthetic biology`, `#encryption`, `#living cells`, `#Nature Communications`

---

<a id="item-3"></a>
## [Amazon plans to sell its custom AI chips to outside companies](https://www.ithome.com/1/034/264.htm) ⭐️ 8.0/10

Amazon CEO Andy Jassy said on last month's earnings call that the company will sell its self-designed AI chips to other enterprises, turning what has so far been an internal rental model into a standalone product business. Founder Jeff Bezos reportedly believes the chip business could become Amazon's fourth major pillar after Prime, the online store, and AWS. Moving from renting its own silicon to selling it outright would put Amazon in direct competition with Nvidia, AMD, and Google's TPU effort in the merchant AI accelerator market, potentially giving hyperscalers and large enterprises a credible non-Nvidia option with better cost economics. Jassy said direct chip sales could correspond to a roughly $50 billion annual business, while executives noted the chip unit is growing more than 100% year over year and could double to about $100 billion by late 2027. An executive named DeSantis said the team believes its in-house chips are now capable of challenging Nvidia, AMD, and Google.

telegram · zaihuapd · Nov 30, 05:55

**Background**: AWS designs its own silicon for its data centers: Trainium chips are built for training and running AI models, Inferentia chips target low-cost inference, and Graviton CPUs handle general-purpose cloud workloads. Because Nvidia's GPUs and its CUDA software stack dominate AI computing, cloud providers have been developing in-house accelerators to cut costs and reduce dependence on a single supplier, with Google's TPUs the most prominent example of selling such chips beyond internal use.

<details><summary>References</summary>
<ul>
<li><a href="https://aws.amazon.com/ai/machine-learning/trainium/">AI Accelerator - AWS Trainium - AWS - aws.amazon.com</a></li>
<li><a href="https://aws.amazon.com/ai/machine-learning/inferentia/">AI Chip - Amazon Inferentia - AWS</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-trainium-graviton-ai-chips-explained">AWS Trainium and Graviton chips: How Amazon powers AI and ...</a></li>

</ul>
</details>

**Tags**: `#Amazon`, `#AI chips`, `#AWS`, `#semiconductors`, `#Nvidia competition`

---