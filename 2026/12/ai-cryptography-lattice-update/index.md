---
title: "密码学暂时活过来了：Claude 的“星系级算法”，为什么伤不到你的密码"
seoTitle: "Anthropic 公布 4 篇格密码学论文：ML-KEM、ML-DSA 安全吗？CIRG 与 Cloudflare 的结论、星系级算法、Lean 4 形式化证明"
slug: "ai-cryptography-lattice-update"
date: 2026-12-01
author: "HaoyangMa"
lang: "zh-CN"
cover: "images/cover.jpg"
description: "11 月 30 日，Anthropic 公布 4 篇格密码学论文，成果来自未公开的内部 Claude 模型。最重要的一篇是针对 ML-KEM、ML-DSA 背后数学难题的新量子算法，但它是“星系级算法”：即使对最小参数，所需量子运算也远超 2 的 1000 次方。对照 Anthropic、CIRG、Cloudflare 的原文，讲清楚它是什么、为什么暂时不会影响你，以及真正值得关注的地方。"
tags: ["AI", "密码学", "Claude", "Anthropic", "后量子密码", "AI安全"]
keywords: ["Anthropic 格密码学", "ML-KEM", "ML-DSA", "星系级算法", "Galactic Algorithm", "CIRG 初步评估", "Cloudflare 后量子", "结构化格", "Lean 4 形式化证明", "后量子密码安全吗", "Claude 数学研究", "混合加密"]
about: ["格密码学", "后量子密码", "AI 数学研究"]
categories: ["Notes"]
youtube: "4AlL0KvxzbI"
videoTitle: "你的密码还安全吗？Anthropic 公布 4 篇格密码学论文，密码学暂时安全，但动摇了\"结构化格\"的长期信心 | 后量子密码 | RSA加密"
videoDuration: 491
chapters:
  - t: "00:00"
    title: "谜底揭开：4 篇格密码学论文"
  - t: "00:14"
    title: "来自未公开的内部 Claude 模型"
  - t: "00:23"
    title: "新量子算法打到了谁"
  - t: "00:33"
    title: "ML-KEM 与 ML-DSA"
  - t: "00:56"
    title: "为什么暂时没有实际影响"
  - t: "01:09"
    title: "复杂度更低，为什么反而没威胁"
  - t: "01:56"
    title: "星系级算法"
  - t: "02:05"
    title: "远超 2 的 1000 次方"
  - t: "02:28"
    title: "数十亿个逻辑量子比特"
  - t: "02:49"
    title: "优化没有成功"
  - t: "03:08"
    title: "结构化格 vs 非结构化格"
  - t: "03:35"
    title: "另外三篇论文"
  - t: "04:06"
    title: "541 页与 Lean 4 形式化证明"
  - t: "04:22"
    title: "什么是形式化证明"
  - t: "05:10"
    title: "CIRG：提前披露与评估结论"
  - t: "05:38"
    title: "建议：继续迁移、混合加密"
  - t: "05:55"
    title: "算法切换能力"
  - t: "06:10"
    title: "Cloudflare：73% 已后量子加密"
  - t: "06:34"
    title: "我们的看法"
  - t: "07:26"
    title: "没公布的信息"
  - t: "07:49"
    title: "现有密码仍然安全，保持关注"
faqTitle: "常见问题"
faq:
  - q: "Anthropic 这次到底公布了什么？"
    a: "11 月 30 日，Anthropic 在 GitHub 上公开了 4 篇格密码学论文（共 541 页）和用 Lean 4 写的形式化证明。仓库说明里写明，成果由内部研究用的 Claude 模型发现，形式化证明由 AI 模型编写。最重要的一篇提出了一种新的量子算法，理论上能比已知方法更快地求解 ML-KEM、ML-DSA 背后的部分数学难题。"
  - q: "我的密码、网银、加密货币现在不安全了吗？"
    a: "没有证据表明不安全。Anthropic 自己说这些结果“对今天的安全系统没有现实后果”；CIRG 的初步评估认为，对 ML-KEM 和 ML-DSA 的实际参数，这个算法所需的计算量远超此前已知的攻击，而那些攻击本身已经远在现实能力之外。普通用户没有必要因此修改密码。"
  - q: "既然复杂度更低，为什么反而没有威胁？"
    a: "算法效率看的是计算量随问题规模增长的速度，不是某个具体规模下的运算次数。如果新算法前面带着极大的常数，只有在规模大到离谱时才显出优势，对实际使用的参数就仍然比现有方法慢得多。这类算法被称为“星系级算法”（galactic algorithm）。"
  - q: "为什么 Anthropic 说降低了对“结构化格”的信心？"
    a: "ML-KEM 和 ML-DSA 用的是带有特殊代数结构的格，这样运行更快、密钥和签名更小。新算法正是利用了这种代数结构。Anthropic 把它看作“结构化格以后可能被找出弱点的有限信号”；同时另外三篇论文增强了对非结构化格的信心。"
  - q: "形式化证明说明论文一定对吗？"
    a: "不能这么说。形式化证明把定理和推导写成计算机能严格检查的形式，能排除“看似合理的逻辑漏洞”，但不等于论文已经完成独立同行评审，也不等于结论可以直接用到现实的密码系统上。"
  - q: "后量子密码迁移还要继续吗？"
    a: "要。CIRG 建议继续迁移，使用各应用能支持的最高安全等级，采用混合方案，并把系统设计成可以快速替换单个算法。Cloudflare 表示不会因此停止部署后量子加密。"
---

{{< youtube 4AlL0KvxzbI >}}

上一期讲到，21 位密码学家成立了“密码学事件审查小组”（CIRG），传闻有人握有密码分析方面的重要成果。[那一期]({{< ref "../../11/ai-cryptography-cirg/index.md" >}})的结尾留了个悬念：到底是什么成果？

现在谜底揭开了。这篇把 Anthropic 的公告、CIRG 的初步评估和 Cloudflare 的分析对照着读一遍。结论先说：**有影响，但范围不大，现有密码仍然安全，迁移继续，保持关注。**

## 公布了什么

11 月 30 日，Anthropic 在 X 上宣布发布一组格密码学的理论论文，四篇论文和形式化证明放在 GitHub 的 [anthropics/formal-math](https://github.com/anthropics/formal-math/tree/main/lattices) 仓库里。仓库的说明写得很直接：这些成果由内部研究用的 Claude 模型发现，形式化证明由 AI 模型编写。公告里还提到，成果是用“未发布的 Claude 模型”找到的。Anthropic 没有说是哪个模型。

{{< figure src="images/gh-discovered.jpg" alt="GitHub 仓库 anthropics/formal-math 的 lattices 目录说明：四篇关于格问题和基于格的密码学的论文，以及这些结果的 Lean 4 形式化；结果由内部研究 Claude 模型发现，形式化由 AI 模型编写；研究产物，不维护、不接受贡献" caption="仓库说明：结果由内部研究 Claude 模型发现，形式化证明由 AI 模型编写（标黄处）。（GitHub 截图）" >}}

上一期提到的 CIRG，同步发布了对这些成果的[初步评估](https://cirg.org/statements/1/)。评估里写明，Anthropic 在 11 月 16 日就把成果交给了其中几位专家；Anthropic 的公告也说，草稿同时提前交给了外部密码学家和美国政府。

{{< figure src="images/cirg-statement.jpg" alt="CIRG 初步评估《Initial Assessment of Anthropic's Findings on Lattice Cryptography》，2026 年 11 月 30 日，11 月 16 日 Anthropic 向其中几位成员分享了一组关于格密码学的数学结果" caption="CIRG 的初步评估（2026 年 11 月 30 日）。（cirg.org 截图）" >}}

## 最重要的一篇：打向 ML-KEM 和 ML-DSA

四篇里最受关注的是第一篇，《Galactic quasi-polynomial quantum algorithms for integral and module lattices》。它提出一种量子的、拟多项式时间的算法，用来攻击某些模格（module lattice）问题，包括部分版本的 Ring-LWE 和 Module-LWE。

这两个名字背后是美国 NIST 2024 年 8 月发布的首批后量子密码标准里的两项：

- **ML-KEM**（FIPS 203）：用来在通信双方之间建立共享密钥，保护数据传输。
- **ML-DSA**（FIPS 204）：数字签名，用来验证软件更新的来源，以及数据有没有被篡改。

它们正在逐步部署到互联网和各种基础设施里。这篇论文触及的，正是它们背后的数学基础。

{{< figure src="images/nist-pqc.jpg" alt="NIST 2024 年 8 月新闻稿：NIST 发布首批三项最终确定的后量子加密标准" caption="NIST 2024 年 8 月发布首批三项后量子密码标准，其中包括 ML-KEM 和 ML-DSA。（nist.gov 截图）" >}}

## 为什么“更低的复杂度”反而没有威胁

这是最容易让人困惑的地方。评价算法，不只看某个规模下要算多少次，还要看随着问题规模变大，计算量增长得有多快。

打个比方：一个算法的计算量是问题规模的平方；另一个只随规模线性增长，但前面带着一个极大的常数。问题规模小的时候，第二个反而要花更多计算资源；只有规模大到离谱，它才显出理论上的优势。

{{< figure src="images/complexity.jpg" alt="两条曲线：平方增长的算法与带很大常数的线性增长算法，小规模时后者更费，规模极大时才反超" caption="平方增长与“大常数的线性增长”的对比。（示意图，视频自制）" >}}

Claude 找到的算法就属于这种情况，密码学家用一个很形象的词称呼它：**Galactic Algorithm，星系级算法**。理论上有研究价值，实际成本高得惊人。

CIRG 的评估给了一个量级：对最小参数的 ML-KEM-512 和 ML-DSA-44，即使攻击者的条件再有利，哪怕是 2^1000 次量子运算，也远远低于这个攻击所需的成本。

{{< figure src="images/cirg-2-1000.jpg" alt="CIRG 评估脚注：为了说明规模，对最小参数集 ML-KEM-512 和 ML-DSA-44，即使是 2 的 1000 次方次量子运算，也远低于该攻击的成本，即使假设对攻击者有利" caption="CIRG 脚注：即使是 2^1000 次量子运算，也“远低于”这个攻击对最小参数集的成本。（cirg.org 截图）" >}}

2^1000 大约是 10 的 301 次方；整个可观测宇宙的原子数，常见估计只有 10 的 80 次方左右。你可以在任何一台电脑上自己验证这个数量级：

{{< figure src="images/scale-demo.jpg" alt="Python 终端：len(str(2**1000)) 得 302，即约 10 的 301 次方；与可观测宇宙原子数 10 的 80 次方相比还差 10 的 221 倍" caption="2^1000 有多大。（示意图，视频自制；10^80 为常见估计）" >}}

Cloudflare 从硬件上补了一刀：这个算法需要一台“巨大的”量子计算机，直接实现至少要**数十亿个逻辑量子比特**；而今天的量子计算机只有大约几千个量子比特。Cloudflare 的原话是，用实际部署的参数运行这个算法，需要的资源比我们银河系里所有的都多。

{{< figure src="images/cf-qubits.jpg" alt="Cloudflare 博文：算法需要体量巨大的量子计算机，直接实现至少需要数十亿个逻辑量子比特，而今天的量子计算机只有几千个量子比特量级" caption="Cloudflare：至少需要数十亿个逻辑量子比特。（blog.cloudflare.com 截图）" >}}

CIRG 还指出了这个结果的真正含义：它的意义是**渐近的**。意思是，如果这些标准按某种方式放大规模，它们的量子安全性会比此前认为的增长得慢得多。而 ML-KEM 和 ML-DSA 提升安全等级的办法，是增加组件数量（秩 k），同时把每个组件的度数 n 固定在 256，所以这个攻击恰好用不上力。（论文中的运行时间是 n 的 poly(k)·log n 次方。）

Anthropic 说，他们试过把它扩展成对已部署方案的现实威胁，没有成功。

## 值得注意的一句：结构化格

Anthropic 公告里有一句话值得单独看：这些结果**降低了他们对结构化格长期安全性的信心**，他们把它看作“未来可能发现结构化格弱点的有限信号”。同时，另外三篇论文提高了他们对非结构化格的信心。

区别在这里：

- **结构化格**：为了让算法在手机、服务器上高效运行，设计者利用有特殊代数结构的格，减少计算量，也让密钥和签名更小。ML-KEM 和 ML-DSA 用的就是这一类。
- **非结构化格**：效率更低，但可能给攻击留下更少的入口。

高效，往往来自那些特殊的数学结构，而这些结构也可能给密码分析提供额外的切入点。Claude 这次的算法，正是针对带有特殊代数结构的格问题；其余三篇论文则从不同角度研究了格问题之间的关系和相关密码体系的安全基础。CIRG 的评估是：Anthropic 没有发现对任何主流格密码体系的经典（非量子）攻击的改进，对非结构化格的量子攻击也没有改进；其他发现反而加强了非结构化格密码学的理论基础。

{{< figure src="images/cirg-unstructured.jpg" alt="CIRG 评估：Anthropic 表示，没有发现对两类主流格密码体系的经典攻击的改进，也没有发现对非结构化格的量子攻击的改进；报告中的其他发现加强了基于非结构化格密码学的理论基础，这是主流非结构化格系统后量子安全的有意义证据" caption="CIRG：其他发现加强了非结构化格的理论基础。（cirg.org 截图）" >}}

所以这四篇论文并不是单纯在找漏洞：一方面提出了新的攻击方向，另一方面也给某些密码体系提供了新的理论依据。

## 541 页，加上 AI 写的形式化证明

四篇论文合计 541 页（283、114、95、49 页）。Anthropic 还公开了用 Lean 4 写的形式化证明。

所谓形式化证明，就是把定理、定义和推导转换成能被计算机严格检查的形式。AI 做数学推导时，可能写出一段看起来很合理、实际有逻辑漏洞的证明，证明长达几十页甚至几百页时，人工检查的成本也很高。形式化系统可以按严格的规则做机器检查。

仓库说明里的数字：主要定理 132 条陈述，中间定理、注记和细节形式 190 条，另有关于计算模型本身的 63 条定理，由 Lean 的比对器（Comparator）检查。仓库同时写明：结果是渐近的，这些算法对 ML-KEM 和 ML-DSA 的参数集并不实用；它是“研究产物，不维护、不接受贡献”。

但要注意边界：通过形式化验证，**不等于**整篇论文已经完成独立同行评审，也不等于其中所有数学结论都能直接用到现实密码系统。它的意义在于：AI 发现新的数学规律之后，还能进一步生成可供机器检查的证明材料。

## 该怎么做：CIRG 与 Cloudflare 的建议

CIRG 的结论是：这些成果不会降低现有后量子标准在实际参数下的安全性；但他们也预计，这个攻击在不久的将来可能会被改进，关键问题是改进后能否真正降低攻破 NIST 标准的成本。因此他们建议：

- **继续迁移到后量子密码。** 拖延只会让系统继续依赖那些用更少量子资源就能被攻破的现有密码。
- **选择各应用能支持的最高安全等级。**
- **采用混合方案**，同时使用基于不同数学基础的算法，不把整个系统的安全建立在单一算法上。
- **设计敏捷的系统**，提前考虑替换算法的需求，需要时能快速换掉其中一个，而不是出问题后再重新设计整个系统。

{{< figure src="images/cirg-hybrid.jpg" alt="CIRG 建议：采用最高安全等级；鼓励混合方案，把基于不同数学基础的方案结合起来；建议设计敏捷系统，以便需要时能快速替换单个方案" caption="CIRG 建议：混合方案和敏捷系统。（cirg.org 截图）" >}}

Cloudflare 在 12 月 1 日发了一篇题为《Post-quantum cryptography is still safe》的分析。博文里写到，目前访问 Cloudflare 的人类流量中，已经有 **73%** 使用了后量子加密。他们表示不会因为这项研究而停止部署。

{{< figure src="images/cf-73.jpg" alt="Cloudflare 博文：2019 年开始迁移，2022 年为所有网站和 API 启用后量子加密，截至发文时，访问 Cloudflare 的人类流量中 73% 是后量子加密的" caption="Cloudflare：截至发文，73% 的人类流量已使用后量子加密。（blog.cloudflare.com 截图）" >}}

对普通用户来说，目前没有必要因此修改密码，或者停止使用现有的网络服务。

## 我们认为真正值得关注的

这次没有现实可行的攻击，但有两点值得记住。

**第一，AI 已经开始直接参与新一代密码算法的数学安全研究。** 密码学里有一类重要工作，就是不断改进攻击算法，以评估现有标准能抵御多大规模的计算。Claude 这次没有找到现实可行的方案，但它开出了一条此前未知的数学路径。一旦新路径出现，后来的研究者，以及能力更强的 AI，就可以在上面继续做。算法的改进往往就是这样一点点积累的：最初的算法可能毫无实用价值，但随着方法完善，复杂度和实际成本都有可能变化。能变到什么程度，现在无法预测。

**第二，有几项数据 Anthropic 没有公布：** 参与研究的 Claude 模型名称、具体研究过程，以及整个研究消耗的 token 和算力成本。CIRG 也在评估里呼吁前沿 AI 实验室公开他们试过什么、哪些系统扛住了攻击、每一项投入了多少精力。这些数据决定了这种规模的数学研究，将来是只有少数 AI 实验室做得起，还是普通科研团队也能用上。

至少从已公布的结果看，现有密码系统仍然安全，后量子迁移也应该继续。但评估密码的长期安全时，AI 的数学研究能力，会是一个越来越重要的变量。

## 说明

文中的结论以 Anthropic 公告、CIRG 初步评估、Cloudflare 博文、GitHub 仓库说明和 NIST 文件为准。文中带“示意图，视频自制”的图，是我们为解释概念自制的，数字出自上述来源。其余为原始页面截图，黄色标注为我们所加。

## 相关链接

- Anthropic 公告：[x.com/AnthropicAI/status/2127538548119339339](https://x.com/AnthropicAI/status/2127538548119339339)
- 论文与 Lean 4 形式化证明：[github.com/anthropics/formal-math/tree/main/lattices](https://github.com/anthropics/formal-math/tree/main/lattices)
- CIRG 初步评估：[cirg.org/statements/1/](https://cirg.org/statements/1/)
- Cloudflare：[Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/)
- NIST FIPS 203（ML-KEM）：[csrc.nist.gov/pubs/fips/203/final](https://csrc.nist.gov/pubs/fips/203/final)
- NIST FIPS 204（ML-DSA）：[csrc.nist.gov/pubs/fips/204/final](https://csrc.nist.gov/pubs/fips/204/final)
- NIST 首批后量子标准（2024-08）：[nist.gov 新闻稿](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards)
- 上一期：[密码学，危？AI 找到“万能钥匙”了吗]({{< ref "../../11/ai-cryptography-cirg/index.md" >}})
