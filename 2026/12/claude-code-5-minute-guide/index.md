---
title: "5 分钟学会 Claude Code：不懂代码也能用"
seoTitle: "Claude Code 新手教程：安装、登录、第一个任务、Plan Mode、常用命令与 CLAUDE.md（完整步骤和提示词）"
slug: "claude-code-5-minute-guide"
date: 2026-12-01
author: "HaoyangMa"
lang: "zh-CN"
cover: "images/cover.jpg"
description: "从零上手 Claude Code：macOS / Windows 安装命令、三种登录方式、让 AI 做一支动画视频的完整提示词、Shift+Tab 四种工作模式、权限确认怎么选，以及 /model、/clear、/compact、/context、/init、/effort 和 CLAUDE.md 的写法。"
tags: ["AI", "Claude", "Claude Code", "教程", "效率工具"]
keywords: ["Claude Code 教程", "Claude Code 安装", "Claude Code 新手", "Claude Code 登录", "Claude Code 提示词", "Plan Mode", "CLAUDE.md", "Claude Code 常用命令", "AI 编程智能体", "零基础 AI 编程"]
about: ["Claude Code", "AI 编程智能体", "提示词"]
categories: ["Notes"]
youtube: "qXEDagjrqrw"
videoTitle: "5 分钟学会 Claude Code ：0基础新手教程 | 一句话让 AI 帮你做视频 | 安装配置使用【老马10分钟教程】| 2026 claude教程 | 2027 最新claude教程"
videoDuration: 333
chapters:
  - t: "00:00"
    title: "编程是 AI 时代的入场券"
  - t: "00:30"
    title: "什么是 Claude Code"
  - t: "00:57"
    title: "安装与启动"
  - t: "01:31"
    title: "实战：让 Claude Code 做视频"
  - t: "02:50"
    title: "工作模式与 Plan Mode"
  - t: "03:18"
    title: "常用命令"
  - t: "04:47"
    title: "CLAUDE.md"
  - t: "05:18"
    title: "总结"
faqTitle: "常见问题"
faq:
  - q: "完全不懂代码，能用 Claude Code 吗？"
    a: "可以。Claude Code 和聊天工具的区别是它能直接在你的电脑上读写文件、写代码、执行命令，你只需要用中文说清楚想做什么。遇到需要安装工具或执行命令的地方，它会先停下来问你，看清楚再允许就行。"
  - q: "Claude Code 怎么安装？"
    a: "macOS 或 Linux 打开终端，运行 curl -fsSL https://claude.ai/install.sh | bash；Windows 打开 PowerShell，运行 irm https://claude.ai/install.ps1 | iex。装完输入 claude --version，能看到版本号就是成功了。"
  - q: "Claude Code 怎么登录？有哪几种方式？"
    a: "第一次运行 claude 会让你选登录方式：Claude 订阅账号（个人、团队或企业，按订阅额度使用）；Anthropic Console 账号（按 API 用量计费）；第三方云平台（Amazon Bedrock、Microsoft Foundry、Google Vertex AI）。"
  - q: "Plan Mode 是什么，什么时候用？"
    a: "Plan Mode（规划模式）下，Claude Code 会先分析需求、给出执行方案，等你确认后才动手。任务复杂、需求容易被误解的时候先规划，可以避免 AI 做一大堆不必要的操作。用 Shift+Tab 切换。"
  - q: "/clear 和 /compact 有什么区别？"
    a: "/clear 清空当前对话，适合一个任务结束、开始完全不同的新任务；/compact 把历史对话压缩成摘要，保留关键内容、释放上下文空间，适合同一个任务聊得很长的时候。"
  - q: "CLAUDE.md 是什么，要怎么写？"
    a: "CLAUDE.md 是放在工作文件夹里的“AI 工作说明书”，写上长期要遵守的规则，比如始终用中文回复、不要删除原始素材、视频统一 16:9。每次在这个文件夹开新会话，Claude Code 都会先读它。可以直接让 Claude Code 帮你创建。"
---

{{< youtube qXEDagjrqrw >}}

编程是普通人进入 AI 时代的一张入场券：很多要花几个小时的工作，靠程序可能几分钟，甚至几秒钟就能完成。过去的门槛是学习成本，现在你只要学会 Claude Code，哪怕完全不懂代码，也能享受到这种效率。

这篇是视频《5 分钟学会 Claude Code》的文字版，把视频里一带而过的命令、提示词和每一步的选项都写完整，可以对着一步步做。

## Claude Code 是什么

Claude Code 是 Anthropic 推出的 AI 编程智能体。和平时用的聊天工具相比，最大的区别是它能**直接在你的电脑上执行任务**：读写文件、编写代码、调用工具、执行命令。

比如批量处理图片、整理 Excel 表格、自动剪视频，或者按你的需求开发一个专属的小工具。你只需要用中文告诉它想做什么。

## 第一步：安装

打开终端（macOS）或 PowerShell（Windows），复制对应的命令，粘贴，回车。（不知道怎么打开终端，看下一步的第 1 点。）

```bash
# macOS / Linux
curl -fsSL https://claude.ai/install.sh | bash
```

```powershell
# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```

装完后输入下面这条，能显示版本号就说明装好了：

```bash
claude --version
```

官方安装文档：[code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup)。

## 第二步：建一个工作文件夹，启动

Claude Code 以“当前所在的文件夹”为工作范围，所以先给它一个专用的空间。如果你从没在终端里切换过目录，照下面一步步做就行。

**1. 打开终端。** macOS：按 `Command + 空格`，输入“终端”回车。Windows：按 `Win` 键，输入 `PowerShell` 回车。刚打开时，你所在的位置是自己的用户目录（主目录）。

**2. 新建文件夹**，名字用英文，比如 `my-workspace`（macOS 和 Windows 通用）：

```bash
mkdir my-workspace
```

**3. 进入这个文件夹**（`cd` 就是“进入某个文件夹”）：

```bash
cd my-workspace
```

**4. 确认你在哪里**，用来看当前路径和文件夹里有什么：

```bash
# macOS / Linux：显示当前路径；列出文件
pwd
ls
```

```powershell
# Windows PowerShell：显示当前路径；列出文件
pwd
dir
```

**5. 把要处理的文件放进这个文件夹。** 下面这条会用系统的文件管理器打开当前文件夹，直接把文件拖进去就行：

```bash
# macOS
open .
```

```powershell
# Windows PowerShell
explorer .
```

**6. 启动：**

```bash
claude
```

想退出，输入 `/exit` 回车，或者连按两次 `Ctrl + C`。想回到上一级文件夹，输入 `cd ..`。下次要继续用，重新打开终端，先输入 `cd my-workspace` 进去再启动。（每次打开终端都是回到主目录，所以要先 `cd`。）

第一次在某个文件夹里启动，会问你是否信任这个文件夹，选 Yes 即可。

{{< figure src="images/trust-folder.jpg" alt="Claude Code 首次进入文件夹时的信任确认" caption="首次进入文件夹，确认信任（视频录屏，Claude Code v2.1.333）" >}}

## 第三步：登录

第一次启动还需要选择怎么接入。界面上有三个选项：

{{< figure src="images/login-methods.jpg" alt="Claude Code 的登录方式选择界面" caption="登录方式选择（视频录屏，Claude Code v2.1.333）" >}}

1. **Claude account with subscription**：Claude 订阅账号，个人、团队或企业版都可以，浏览器登录，按订阅额度使用。
2. **Anthropic Console account**：Anthropic Console 账号，按 API 用量计费。
3. **3rd-party platform**：第三方云平台，选它之后可以接 Amazon Bedrock、Microsoft Foundry 或 Google Vertex AI。其中 Bedrock 和 Vertex AI 在界面里按步骤配置，Microsoft Foundry 会打开官方文档：[code.claude.com/docs/en/microsoft-foundry](https://code.claude.com/docs/en/microsoft-foundry)。

**小技巧：想看登录界面、又不想动现在在用的配置。** 把用户目录和配置目录都指向一个空文件夹再启动，就会像新装一样出现登录选项，不会读到也不会改动你本机正在用的账号和设置：

```bash
mkdir -p /tmp/claude-empty
HOME=/tmp/claude-empty CLAUDE_CONFIG_DIR=/tmp/claude-empty/.claude claude
```

（本篇的启动画面就是这样实际运行出来的：Claude Code v2.1.335，先出现主题选择，回车之后才是上面的登录方式。试完直接删掉这个文件夹即可。）

## 第四步：第一个实际任务：让它做一支视频

视频里的案例是：我手上有一段口播音频和一份文字稿，想做成带动态文字、图形动画、配音和背景音乐的视频。传统剪辑要导入素材、排时间轴、打关键帧、做动画、导出；现在交给 Claude Code。

做法是：把口播音频和文字稿放进工作文件夹，然后输入这条提示词（视频里就是这一句）：

```text
帮我根据这段口播制作一个动画视频，根据口播内容设计画面，添加动态文字、图形动画和转场效果，让画面与口播节奏保持一致，最后导出为 MP4 视频。
```

这条提示词有几个值得照着写的地方：

- **说清楚素材在哪**：“这段口播”指的是工作文件夹里的文件，它会自己去找。
- **说清楚要什么**：动态文字、图形动画、转场效果，都是具体的元素，而不是“做得好看一点”。
- **说清楚怎么算完成**：“让画面与口播节奏保持一致”是质量要求，“导出为 MP4”是交付格式。

回车之后，Claude Code 会开始分析需求、写代码、调用工具。这个过程中它可能要安装工具或依赖，会弹出确认，见下一节。完成后打开生成的视频看效果。

{{< figure src="images/video-done.jpg" alt="Claude Code 完成视频制作后的总结输出" caption="完成后它会列出每个时间段的设计，并标出哪些是它自己加的内容，方便你确认（视频录屏）。这次实际运行用时 3 分 49 秒，使用的是 Sonnet 5.5" >}}

**不满意就直接说。** 比如动画节奏太慢、画面不够美观，不需要重来，直接用中文提修改意见，它会继续调整。例如：

```text
前半段节奏太慢，每个画面的停留时间缩短一半，转场换成更快的切换。
```

（这是示例写法，视频里是口头说明。）

**把流程固定成工具。** 做满意之后，可以让它把整套流程封装起来，以后换新文案和新音频，就能按同样的风格自动出片。参考提示词：

```text
把刚才做视频的整个流程封装成一个可重复使用的工具。以后我只需要提供新的口播音频和文字稿，就能按照同样的风格自动生成视频，并告诉我怎么使用它。
```

（同样是参考写法。）这个思路可以搬到自己的工作里：把重复的操作一件件变成自动化。

## 权限确认：看清楚再允许

Claude Code 要执行命令、安装东西时，会先停下来问你。界面大致是这样：

{{< figure src="images/permission-prompt.jpg" alt="Claude Code 的命令权限确认界面" caption="权限确认：显示要执行的命令，并给出四个选项（视频录屏）" >}}

四个选项的意思：

1. **Yes**：只允许这一次。
2. **Yes, and don’t ask again for: …**：允许，并且以后同类命令不再询问。
3. **Yes, and switch to auto mode**：允许，并切换到自动模式，之后这类确认由系统代为处理。
4. **No**：拒绝。

新手建议先选 1，每次看清楚要做什么再放行。**看不懂的命令，先别点允许**，直接问它：

```text
这条命令具体会做什么？会不会修改或删除我的文件？
```

等它解释清楚再决定。（参考写法。）

## 四种工作模式：Shift+Tab 切换

按 `Shift+Tab` 可以在不同的工作模式之间切换，输入框下方会显示当前模式：

- `manual mode on`：手动模式，需要确认的地方都会问你。
- `accept edits on`：自动接受文件修改。
- `plan mode on`：规划模式。
- `auto mode on`：自动模式，权限确认交给系统处理。

视频里重点讲的是 **Plan Mode**。它会先分析需求、给出执行方案，等你确认后才开始执行。需求复杂或者容易被误解的时候，先切到规划模式，可以避免 AI 理解错了、白白做一堆操作。

{{< figure src="images/plan-mode.jpg" alt="Claude Code 处于规划模式，输入框下方显示 plan mode on" caption="切到规划模式后，再输入需求（视频录屏）" >}}

用法：`Shift+Tab` 切到 `plan mode on`，输入需求（比如上面做视频的那条提示词），看它给出的方案，没问题再让它执行；不对就直接说哪里要改。

## 常用命令

在输入框里输入一个 `/`，就会列出当前支持的所有命令。最常用的六个：

### /model：切换模型

不同模型对应不同的能力、速度和成本。视频里的说明：

- **Fable**：定位最高，适合高难度任务。
- **Opus**：适合复杂任务。
- **Sonnet**：综合能力均衡，日常使用的首选。
- **Haiku**：速度快、成本低，适合简单任务。

日常用 Sonnet 就够了，再根据任务难度和你的账号支持情况选择其他模型。

{{< figure src="images/model-select.jpg" alt="Claude Code 的 /model 模型选择界面" caption="/model 的选择界面，下方还能调整思考强度（视频录屏）" >}}

### /clear：清空上下文

做完一个任务、要开始一个完全不相关的新任务时，先 `/clear`，避免旧对话里的无关信息干扰 AI，同时减少上下文消耗。

### /compact：压缩上下文

AI 一次能处理的信息量是有限的，对话越长，历史消息和读过的文件占的空间越多。`/compact` 会把这些历史整理成摘要，保留关键内容，释放空间，也能减少后续的 Token 消耗。必要时 Claude Code 也会自动压缩。

简单区分：任务换了用 `/clear`；任务没换、只是聊得太长了用 `/compact`。

### /context：查看上下文占用

查看当前上下文空间被什么占用了、还剩多少。

{{< figure src="images/context.jpg" alt="Claude Code 的 /context 上下文占用情况" caption="/context 会按类别列出占用（视频录屏）" >}}

### /init：初始化 CLAUDE.md

在当前文件夹生成 `CLAUDE.md`，下一节细讲。

### /effort：调节思考强度

当你觉得模型做事不够仔细、欠缺思考时，可以调高思考强度。录屏里的档位从低到高是 low、medium、high、xhigh、max，用左右方向键调整。界面上一头写着 Faster，一头写着 Smarter：越往右想得越多，也越慢，按任务需要调，不必一直开到最高。

{{< figure src="images/effort.jpg" alt="Claude Code 的 /effort 思考强度调节界面" caption="/effort：从 Faster 到 Smarter，左右方向键调整（视频录屏）" >}}

另外，**按 Esc 可以随时中断** AI 当前正在执行的任务。

## CLAUDE.md：AI 的工作说明书

`CLAUDE.md` 是放在工作文件夹里的一份说明书。把你的工作内容、操作习惯，以及需要 AI 长期遵守的规则写进去。之后每次在这个文件夹里开新会话，Claude Code 都会先读它，你就不用每次重复交代。

视频里的做法是直接让 Claude Code 帮你创建，输入：

```text
帮我创建 CLAUDE.md，记录这些规则：始终使用中文回复；不要删除原始素材；视频统一使用 16:9 比例。
```

{{< figure src="images/claudemd.jpg" alt="在 Claude Code 里输入创建 CLAUDE.md 的提示词" caption="直接用一句话让它创建 CLAUDE.md（视频录屏）" >}}

适合写进去的内容：

- **语言和风格**：始终使用中文回复。
- **安全底线**：不要删除原始素材；改动之前先备份。
- **输出规格**：视频统一 16:9；动画的配色、字体和设计风格。
- **工作习惯**：你常用的文件夹结构、命名方式。

写得越具体，AI 越不容易“自作主张”。写好之后想补充，也是直接对它说一句“把这条规则也加进 CLAUDE.md”。

## 小结：照着做一遍

1. 安装，`claude --version` 确认。
2. 新建工作文件夹，进去输入 `claude`，选择登录方式。
3. 找一件平时很耗时间的事，用具体的提示词交给它：说清素材在哪、要什么、怎么算完成。
4. 复杂任务先 `Shift+Tab` 切到 Plan Mode 看方案。
5. 权限确认看清楚再允许，看不懂就先问。
6. 任务结束 `/clear`，聊太长 `/compact`，长期规则写进 `CLAUDE.md`。

后续会继续介绍 Skills、MCP 等进阶功能。

## 说明

视频中的 Claude Code 界面多数来自真实操作录屏（v2.1.333），工作路径已统一替换。为讲清概念，视频里部分画面是示意动画（AI 聊天窗口与终端的对比、四种能力演示、/clear 与 /compact 的过程、安装窗口、批量处理图片 / Excel / 剪辑 / 周报的小工具、Plan Mode 方案、CLAUDE.md 的创建过程等），其中的文件名、数据和输出为示例。本文的截图均为真实录屏画面，文中标注“参考写法”的提示词是我们补充的示例，视频里是口头说明。

## 相关链接

- Claude Code 安装文档：[code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup)
- 第三方云平台接入（Microsoft Foundry）：[code.claude.com/docs/en/microsoft-foundry](https://code.claude.com/docs/en/microsoft-foundry)
- 下一期：[4 分钟学会 Codex]({{< ref "../codex-4-minute-guide/index.md" >}})
