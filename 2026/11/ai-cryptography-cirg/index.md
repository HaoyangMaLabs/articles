---
title: "密码学，危？AI 找到“万能钥匙”了吗"
seoTitle: "AI 能破解密码吗？21 位密码学家成立 CIRG、MIT 议程改名、Coinbase 发声明，比特币还安全吗"
slug: "ai-cryptography-cirg"
date: 2026-11-30
author: "HaoyangMa"
lang: "zh-CN"
cover: "images/cover.jpg"
description: "11 月 29 日，21 位知名密码学家成立“密码学事件审查小组”（CIRG），声明尚未公布。Aaronson 说前沿实验室握有密码分析方面的重要成果，MIT 研讨会的“理解 Anthropic 的研究成果”议程被改名，Coinbase 发了安全声明。回到一手来源，把已确认的成果（HAWK、简化版 AES、RSA-896）和传闻分开，再看比特币到底受不受影响。"
tags: ["AI", "密码学", "Claude", "Anthropic", "AI安全", "比特币"]
keywords: ["AI 破解密码", "CIRG", "密码学事件审查小组", "Scott Aaronson", "Anthropic 密码学", "Claude Mythos HAWK", "简化版 AES", "RSA-896", "RSA-2048", "后量子密码", "格密码", "比特币安全吗", "ECDSA", "Coinbase 安全声明", "Steve Weis"]
about: ["密码学", "AI 密码分析", "后量子密码"]
categories: ["News"]
youtube: "SXeU3acIvAw"
videoTitle: "你的密码，正在被 AI 破解？21 位密码学家紧急成立审查小组 | 密码学\"万能钥匙\"传闻 | Claude 60 小时攻破两年审查的后量子算法 | RSA | 继黎曼猜想后，密码学也“危”了"
videoDuration: 568
chapters:
  - t: "00:00"
    title: "我们的数字世界靠什么保护"
  - t: "00:30"
    title: "21 位密码学家成立 CIRG"
  - t: "01:20"
    title: "Aaronson：实验室握有未公开成果"
  - t: "01:58"
    title: "CIRG 成员名单"
  - t: "02:27"
    title: "Steve Weis 澄清：不属于 Anthropic"
  - t: "02:37"
    title: "MIT 研讨会议程被改名"
  - t: "02:57"
    title: "为什么是格密码"
  - t: "03:15"
    title: "Anthropic 已公布的成果①：HAWK"
  - t: "03:49"
    title: "成果②：简化版 AES 快 200–800 倍"
  - t: "04:32"
    title: "RSA-896：2048 张 GPU、10 天"
  - t: "05:20"
    title: "算法突破 vs 堆算力"
  - t: "05:55"
    title: "比特币还安全吗"
  - t: "06:35"
    title: "后量子标准也基于格"
  - t: "06:58"
    title: "突破几天，迁移很多年"
  - t: "07:23"
    title: "Coinbase 安全声明"
  - t: "07:50"
    title: "社区在等的四个数据"
  - t: "08:02"
    title: "小心借机诈骗"
  - t: "08:13"
    title: "我们的看法"
  - t: "09:08"
    title: "等待 CIRG 的声明"
faqTitle: "常见问题"
faq:
  - q: "AI 已经破解了 RSA 或比特币吗？"
    a: "没有公开证据。截至 2026 年 11 月 30 日，CIRG 的声明尚未公布，“某实验室取得重大突破”仍是传闻。Scott Aaronson 说即将公布的是理论密码分析上的突破，不会对现有密码系统构成迫在眉睫的威胁；Coinbase 也表示没有人公开演示过对主流区块链签名的实用破解。"
  - q: "CIRG 是什么组织？"
    a: "密码学事件审查小组（Cryptography Incident Review Group），2026 年 11 月 29 日公开，由 21 位密码学家组成，包括 Dan Boneh、Matthew Green、Vinod Vaikuntanathan 等。官网说它的目标是审查重大密码分析成果，为如何披露、如何与受影响方沟通、如何提升密码韧性提供建议。Anthropic 的 Steve Weis 率先转发了官网，但随后澄清这是独立组织，不属于 Anthropic。"
  - q: "Anthropic 在密码学上公布过哪些成果？"
    a: "2026 年 7 月 28 日，Anthropic 公布 Claude Mythos Preview 的两项成果：用约 60 小时找到后量子签名候选方案 HAWK 的新攻击，有效密钥强度减半；把 7 轮简化版 AES-128 的最佳攻击提速 200–800 倍。每项约花 10 万美元 API 费用。HAWK 只是候选方案、尚未部署，完整的 AES 也没有被破解。"
  - q: "RSA-896 被分解，是不是说明 RSA-2048 也快了？"
    a: "不是。Steve Weis 用 Claude 把 CADO-NFS 移植到 GPU，最多 2048 张 GPU、10 天、约 30 GPU 年分解了 270 位的 RSA-896，但没有改进数域筛法本身的复杂度。他明确说这不影响已部署的 RSA-2048，不过说明 RSA-1024 对拥有数据中心级 GPU 的机构来说已经不安全。"
  - q: "比特币还安全吗？"
    a: "比特币用的是 secp256k1 椭圆曲线上的 ECDSA 和 Schnorr 签名，不是 RSA，RSA 被突破不会直接影响比特币私钥。只有椭圆曲线离散对数问题被突破，才会直接影响比特币、以太坊、部分 SSH 和密钥交换。目前没有这方面的公开证据，不必因为传闻急着转移资产，更要警惕借机骗取助记词和私钥的诈骗。"
---

{{< youtube SXeU3acIvAw >}}

我们的银行卡、手机支付、聊天记录、比特币钱包，都靠现代密码学保护。

以 RSA 为例：把两个很大的质数相乘，对计算机来说很容易；但只知道乘积，想反推出原来的两个质数，按现有的算法，即使用超级计算机，也可能要算到难以承受的时间。数字世界的很多安全机制，就建立在类似的数学难题之上。

但如果 AI 找到了一种全新的解题方法呢？

11 月 29 日，21 位知名密码学家宣布成立“密码学事件审查小组”。小组官网已经挂出“即将发布的声明”，内容还没公开。与此同时，海外科技社区都在传，某家顶级 AI 实验室可能在密码分析上取得了重大的数学突破。托管着 3770 亿美元资产的 Coinbase，也专门发了一份安全声明。

而早在今年 7 月，Claude 就已经找到了一种后量子签名方案的数学弱点，并把一种简化版 AES 的攻击速度提高了 200 到 800 倍；9 月，Claude 又帮研究人员调动最多 2048 张 GPU，分解了 RSA-896。

这一次，AI 有没有可能找到一把打开数字世界的万能钥匙？下面回到一手来源，把已经确认的和传闻分开来看。

## 事情是怎么开始的

11 月 25 日，计算机科学家 Scott Aaronson 在博客上说，根据多个可靠的消息来源，他“几乎可以肯定”前沿 AI 实验室手里握着这个领域的一项或多项重磅成果。不过他也说，在看到细节或者直接听实验室的人讲之前，他对这些成果的具体性质没那么有把握，也不想传播未经证实的传闻。

{{< figure src="images/aaronson-bombshells.jpg" alt="Scott Aaronson 博客 11 月 25 日的段落：他几乎可以肯定，根据多个可靠来源，AI 实验室手里握着该领域的一项或多项重磅成果；但在看到细节之前，他对这些成果的具体性质没那么有把握，也担心说法在传话中走样" caption="Aaronson 11 月 25 日的博客：“我几乎可以肯定（virtually certain）……AI 实验室手里握着一项或多项重磅成果。”（Shtetl-Optimized 博客截图）" >}}

Aaronson 长期研究量子计算和计算复杂性理论，此前也曾在 OpenAI 工作。

11 月 27 日，他又发了一篇博客，说自己已经掌握了具体信息：实验室很快会公布一项理论密码分析上的重大突破，但这项突破**不会**对任何已部署的密码系统构成迫在眉睫的危险。至于其他更严重的破解传闻，他说自己没有任何具体、可靠的信息。

{{< figure src="images/aaronson-every-call.jpg" alt="Scott Aaronson 博客 11 月 27 日的段落：他掌握具体信息，实验室将很快公布一项理论密码分析的重大突破，但不会对任何已部署的密码系统构成迫在眉睫的危险；另外关于其他破解的传闻，他没有具体、可靠的信息" caption="Aaronson 11 月 27 日的博客：这项突破“不会带来迫在眉睫的危险”（will not lead to imminent danger）。（Shtetl-Optimized 博客截图）" >}}

## 21 位密码学家成立 CIRG

两天后，11 月 29 日，密码学事件审查小组（Cryptography Incident Review Group，CIRG）进入公众视野。率先在 X 上转发官网的，是 Anthropic 的安全研究员 Steve Weis。

{{< figure src="images/cirg-members.jpg" alt="CIRG 官网：一个旨在审查并帮助应对密码分析进展的密码学家小组，为如何披露破解、与受影响方沟通、规划密码韧性提供建议；声明栏只有一条“即将发布的声明”；成员包括 Dan Boneh、Matthew Green、Nadia Heninger、Yael Tauman Kalai、Vinod Vaikuntanathan 等 21 人" caption="CIRG 官网：声明栏只有一条“Forthcoming statement”，下面是 21 位成员。（cirg.org 截图）" >}}

成员里有斯坦福的 Dan Boneh、约翰斯·霍普金斯的 Matthew Green、MIT 的 Vinod Vaikuntanathan，都是现代密码学领域很有影响力的研究者，方向覆盖公钥密码、数字签名、零知识证明和后量子密码。按官网的说法，这个小组的目标是审查和帮助应对密码分析上的新进展：建议如何披露一项破解、如何和受影响的各方沟通，以及如何规划密码系统的韧性。

不过，Weis 当天晚些时候就澄清：CIRG 是一个独立的密码学审查小组，不是 Anthropic 的组织；他转发只是因为认同这个小组的目标，不应被当成任何形式的宣布或故意的暗示。

CIRG 成员 Dan Boneh 此前在 a16z 的播客里说过一句话，最近又被网友翻出来：“在我们对现有的标准密码系统有新的认识之前，什么都没有改变。”

## MIT 研讨会的议程被改名

但社区很快又发现了一条新线索。

科技博主 Andrew Curran 发了一条长文：11 月 17 日，MIT CSAIL 举办了一场邀请制的格密码研讨会（Lattice Frontier Workshop）。他说，第二天中午的日程里原本有一个 30 分钟的环节，标题是“理解 Anthropic 的研究成果”（Understanding the Anthropic results），后来这一行被改成了普通的“讨论”（Discussion）。他还说，这场研讨会日程上列出的 14 位学术组织者、主持人和演讲者，全都是 CIRG 的创始成员。

格密码恰好是目前后量子密码的重要基础，多位相关领域的专家也在 CIRG 名单里。这让社区开始猜测：传闻中的突破，会不会涉及人类正在部署的下一代密码算法？

要注意，Curran 说会附上日程截图，但我们只在他的帖子里找到了 CIRG 成员页的截图，没有看到 MIT 日程的原图。他由此判断“Anthropic 在理论密码分析上取得了重大突破”，并预计 CIRG 的声明最早周一发布，这是他个人的推测，不是官方消息。会议具体讨论了什么，目前也没有公开确认。

## Anthropic 已经公布的两项成果

传闻之外，Anthropic 在密码学上其实已经公开过两项很具体的成果。7 月 28 日，Anthropic 发布了一份 Claude Mythos Preview 的密码学研究报告。

{{< figure src="images/anthropic-hawk.jpg" alt="Anthropic 报告段落：HAWK 是 NIST 额外数字签名征集的第三轮候选方案，经过两年两轮专家审查后，Mythos 只用 60 小时就改进了已知最佳攻击，有效密钥强度减半；第二项成果是在简化版 AES 上把此前最佳攻击提速 200 到 800 倍；两项都不影响当前的生产系统" caption="Anthropic 7 月的报告：HAWK 经过两年两轮审查，Mythos 用 60 小时改进了已知最佳攻击；两项成果都不影响当前的生产系统。（Anthropic 官网截图）" >}}

**第一项是 HAWK。** 这是一种为量子计算时代设计的数字签名方案，目前是 NIST 额外数字签名征集的第三轮候选。数字签名的用途很广，比如安装软件更新时，系统要靠签名确认软件确实来自开发者、没有被篡改。

HAWK 此前已经经历了大约两年、两轮专家审查。Claude Mythos 用了约 60 小时，找到了一种更快的攻击，相当于把有效密钥长度减半：要达到原来的安全强度，密钥得加倍。以最小的 HAWK-256 为例，完整恢复密钥的预期成本从 2⁶⁴ 降到了 2³⁸。不过，这仍然是指数时间的攻击，只针对 HAWK，不影响其他后量子签名候选方案，也不影响整个格密码。

**第二项是 AES。** 我们平时的文件加密、磁盘加密和网络通信，都可能用到这个算法。研究者常常减少 AES 的运算轮数，通过研究简化版来评估完整算法的安全性。完整的 AES-128 有 10 轮，Claude 攻击的是 7 轮的简化版：相比此前针对这个简化版的最佳方法，它把攻击速度提高了 200 到 800 倍。

Anthropic 在实验中用了多个 Agent 协作，让 AI 阅读论文、提出数学假设、编写实验程序并验证结果。每项研究大约花了 10 万美元的 API 费用。报告也提到，Claude 只用一周就自主找到了 AES 的新攻击，而两位研究员花了将近一个月才确认它是对的。

同样要强调：HAWK 只是候选方案、并没有部署，AES 的实验针对的是简化版，完整的 AES 并没有被破解。

## RSA-896：2048 张 GPU、10 天

9 月，Steve Weis 又公布了一项大整数分解实验。

{{< figure src="images/weis-rsa896.jpg" alt="Steve Weis 博客 RSA-896：2026 年 9 月 19 日用 Claude 分解了 RSA-896 挑战数；Claude 把 CADO-NFS 移植到 GPU，在最多 2048 张 GPU 的空闲时间里运行，持续 10 天，约 30 GPU 年；这项工作没有实质改进数域筛法的运行时间，不影响已部署的 RSA-2048，但说明 RSA-1024 对拥有数据中心级 GPU 的机构来说是脆弱的" caption="Weis 的 RSA-896 原文：“它不影响已部署的 RSA-2048 密钥。但它确实说明，RSA-1024 对许多拥有数据中心级 GPU 的机构来说是脆弱的。”（saweis.net 截图）" >}}

他用 Claude 把现有的分解软件 CADO-NFS 移植到 GPU 上，利用最多 2048 张 GPU 在常规任务之间的空闲时间运行。整个计算持续 10 天，约 30 GPU 年，最终分解了 RSA-896 这个 270 位十进制数字的挑战数。

但这次实验用的仍然是现有的数域筛法，没有实质改变算法本身的计算复杂度。目前广泛使用的 RSA-2048，模数约有 617 位十进制数字，随着长度增加，分解难度会急剧上升。所以，即使 RSA-896 已经被分解，也不能按显卡数量简单推算出破解 RSA-2048 要多久。Weis 自己的结论是：这不影响已部署的 RSA-2048，但 RSA-1024 对拥有数据中心级 GPU 的机构来说已经不安全了。

{{< figure src="images/rsa896-vs-2048.jpg" alt="RSA-896 是 270 位十进制数字，已在 2026 年 9 月被分解；RSA-2048 是 617 位，位数增加后难度急剧上升，不能按显卡数量线性外推" caption="RSA-896 与 RSA-2048 的长度对比。（示意图，视频自制）" >}}

## 算法突破和堆算力的区别

现在社区真正关心的，是 AI 有没有发现一种全新的数学算法。

举个例子：一道题原本要做一万亿次运算，新算法只要一百万次。即使计算机性能没有任何提升，效率也提高了一百万倍。加显卡只能快 N 倍，换算法可能快几个数量级，这就是算法突破和单纯加算力的区别。

{{< figure src="images/algorithm-vs-compute.jpg" alt="举例：旧算法需要一万亿次运算，新算法只需要一百万次，硬件不变的情况下快了一百万倍；加显卡只能快 N 倍，换算法可能快几个数量级" caption="算法突破和堆算力的区别。（示意图，视频自制）" >}}

过去，我们一直在等量子计算机达到足够规模，才会对 RSA 和椭圆曲线密码构成现实威胁。现在 AI 提供了另一种可能：通过发现新的数学方法，让现有的计算机和 GPU 就具备更强的密码分析能力。

## 比特币还安全吗

这几天，加密货币社区讨论得很热闹，但很多人忽略了一个技术细节：比特币并不用 RSA 来授权交易，它用的是 secp256k1 椭圆曲线上的 ECDSA 和 Schnorr 签名，依赖的是另一个数学难题，椭圆曲线离散对数问题。

即使 RSA 被破解，比特币私钥也不会因此自动失守。只有椭圆曲线离散对数问题被突破，比特币、以太坊、部分 SSH 登录方式和互联网上的密钥交换，才会受到更直接的影响。

{{< figure src="images/bitcoin-ecdsa.jpg" alt="比特币交易签名：曲线 secp256k1，签名算法 ECDSA 和 Schnorr，依赖的难题是椭圆曲线离散对数；不使用 RSA，RSA 被破不等于比特币私钥失守；真正直接受影响的是椭圆曲线离散对数被突破，影响比特币、以太坊、部分 SSH 和密钥交换" caption="比特币签名用的不是 RSA。（示意图，视频自制）" >}}

如果突破发生在格密码，影响范围又不一样。2024 年 8 月，美国国家标准与技术研究院（NIST）发布了首批三项后量子密码标准，其中两种主力方案 ML-KEM（FIPS 203）和 ML-DSA（FIPS 204）都建立在格上的数学难题之上，另一种 SLH-DSA（FIPS 205）基于哈希。

{{< figure src="images/nist-pqc.jpg" alt="NIST 2024 年 8 月 13 日新闻：发布首批三项最终版后量子加密标准，用于抵御量子计算机攻击，并鼓励系统管理员尽快开始迁移" caption="NIST 2024 年 8 月发布首批后量子密码标准，并鼓励尽快开始迁移。（NIST 官网截图）" >}}

这些算法本来就是为了应对未来的量子攻击而设计的。如果 AI 在格密码分析上取得重大进展，一部分正在研究和部署的新一代方案也可能要重新评估。

这就带来一个很现实的时间差：一次数学突破可能只要几天，但更换全球的密码基础设施可能要很多年。银行服务器、企业网络、手机芯片、智能汽车、工业设备，都要做兼容性测试和系统更新，还有大量设备早已没有厂商支持。所以密码学界需要提前准备披露流程和算法迁移方案，这也正是 CIRG 想做的事。

## Coinbase 的声明

11 月 28 日，Coinbase 专门发了一篇关于 AI 和密码学的安全声明。这家平台三季度末托管着 3770 亿美元的资产，约占现存比特币的 12%。

Coinbase 说，尽管过去一周传闻不断，他们并不认为存在一项对现代系统所依赖的密码学构成即时、实际威胁的 AI 突破；截至目前，也没有人公开演示过对任何主流区块链签名方案的实用破解。他们提到，最近有研究者借助 AI 对分解大整数做了“温和的改进”，影响的是 RSA，而区块链并不使用 RSA。

同时，Coinbase 已经在为后量子时代做准备：今年 7 月宣布开发支持多种后量子签名方案的密钥管理系统 PQ-CoreKMS，10 月发布了比特币分阶段迁移签名算法的提案。

## 社区在等的四个数据

海外密码学社区现在在等几个关键信息：

1. 究竟是什么算法被突破了？
2. 计算复杂度下降了多少？
3. 需要什么规模的硬件？
4. 能不能在真实的密钥长度上完成破解？

在这些信息公布之前，没有必要因为网络传闻就急着转移自己的数字资产。尤其要当心有人借机制造恐慌，诱导你提交钱包助记词和私钥。任何让你“紧急迁移资产”、要你输入助记词的链接或客服，都应该当成诈骗处理。

## 我们的看法

过去几个月，Claude 已经展示了三个层次的密码学研究能力：

- 找出密码算法在软件实现中的漏洞；
- 优化已有的密码分析程序，提高计算效率，比如 RSA-896；
- 研究算法本身的数学结构，发现此前没被识别的弱点，比如 HAWK 和简化版 AES。

而这次传闻指向的，可能是更进一步的数学研究成果。

现在，Anthropic 已经愿意投入十万美元级别的模型费用，让多个 AI Agent 连续几十个小时研究同一个密码学问题。随着推理成本下降、Agent 的科研能力提升，未来同样规模的研究，可能只要一万美元，甚至一千美元。这意味着越来越多的研究机构，甚至小团队，都可能拥有以前只有少数大型实验室才负担得起的数学研究能力。密码算法的安全审查周期，以及发现新攻击方法的速度，都可能因此改变。

目前，我们还没有看到能打开整个数字世界的万能钥匙。但人类花了几十年建立起来的密码体系，已经迎来了一个新的研究参与者。接下来，就看这 21 位密码学家的声明会公布什么。

如果 AI 真的让密码分析的成本降到小团队也负担得起，你觉得最先受影响的会是什么？

## 相关链接

- CIRG 官网：[cirg.org](https://cirg.org/)
- Steve Weis 转发 CIRG：[x.com/sweis/status/2126956656768799014](https://x.com/sweis/status/2126956656768799014)
- Steve Weis 澄清：[x.com/sweis/status/2127076530337747130](https://x.com/sweis/status/2127076530337747130)
- Andrew Curran（MIT 议程）：[x.com/AndrewCurran_/status/2127127873802911864](https://x.com/AndrewCurran_/status/2127127873802911864)
- Scott Aaronson 博客（11-25）：[scottaaronson.blog/?p=10379](https://scottaaronson.blog/?p=10379)
- Scott Aaronson 博客（11-27）：[scottaaronson.blog/?p=10387](https://scottaaronson.blog/?p=10387)
- Anthropic：[Discovering cryptographic weaknesses with Claude](https://www.anthropic.com/research/discovering-cryptographic-weaknesses)
- Steve Weis：[RSA-896](https://saweis.net/posts/rsa-896.html)
- Coinbase：[AI and cryptography: What we know and how we protect client assets](https://www.coinbase.com/blog/ai-and-cryptography-what-we-know-and-how-we-protect-client-assets)
- NIST：[首批三项后量子密码标准](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards)
- a16z：[Can AI Actually Break Cryptography?（Dan Boneh）](https://www.youtube.com/watch?v=k_CoOoDsZ5Y)
- Scott Aaronson 访谈：[The Mathocalypse](https://www.youtube.com/watch?v=ORlscppGGh4)
- Vinod Vaikuntanathan 讲座：[Lattices and Cryptography](https://www.youtube.com/watch?v=5LGwaICJ5sw)
