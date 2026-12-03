---
title: "4 分钟学会 Codex：不懂代码也能用"
seoTitle: "OpenAI Codex 新手教程：安装、登录、一句话整理几百张照片、权限设置、Plan Mode、常用命令与 AGENTS.md（完整步骤和提示词）"
slug: "codex-4-minute-guide"
date: 2026-12-02
author: "HaoyangMa"
lang: "zh-CN"
cover: "images/cover.jpg"
description: "从零上手 OpenAI Codex：安装命令、登录选项、一句话批量重命名并压缩几百张照片的完整提示词、/permissions 三档权限怎么选、Shift+Tab 的 Plan Mode，以及 /model、/new、/compact、/status、/review、/init 和 AGENTS.md 的写法。"
tags: ["AI", "OpenAI", "Codex", "教程", "效率工具"]
keywords: ["Codex 教程", "OpenAI Codex 安装", "Codex 新手", "Codex 登录", "Codex 提示词", "Codex 权限", "Plan Mode", "AGENTS.md", "Codex 常用命令", "AI 编程智能体", "零基础 AI 编程"]
about: ["OpenAI Codex", "AI 编程智能体", "提示词"]
categories: ["Notes"]
youtube: "HjKHHuV_8G0"
videoTitle: "4 分钟学会 Codex ：0基础新手教程 | 一句话让 AI 帮你提升工作效率 | 安装配置使用【老马10分钟教程】| 2026 ChatGPT教程 | 2027 最新GPT教程"
videoDuration: 259
chapters:
  - t: "00:00"
    title: "开场：Claude Code 的老对手"
  - t: "00:17"
    title: "什么是 Codex"
  - t: "00:37"
    title: "安装与启动"
  - t: "00:58"
    title: "登录方式"
  - t: "01:08"
    title: "实战：一句话整理几百张照片"
  - t: "02:00"
    title: "权限设置"
  - t: "02:23"
    title: "Plan Mode"
  - t: "02:39"
    title: "常用命令"
  - t: "03:37"
    title: "AGENTS.md"
  - t: "04:06"
    title: "总结"
faqTitle: "常见问题"
faq:
  - q: "Codex 是什么？和 ChatGPT 网页版有什么区别？"
    a: "Codex 是 OpenAI 推出的 AI 编程智能体。和网页聊天不同，它能直接在你的电脑上读写文件、编写代码、执行命令，还能检查代码有没有问题。你只需要用中文说出想做什么。"
  - q: "Codex 怎么安装？"
    a: "macOS 或 Linux 在终端运行 curl -fsSL https://chatgpt.com/codex/install.sh | sh；已经装了 Node.js 的话，包括 Windows，也可以运行 npm install -g @openai/codex。装完输入 codex --version，能看到版本号就是成功了。"
  - q: "Codex 怎么登录？"
    a: "第一次运行 codex 会让你选择：用 ChatGPT 账号登录（Plus、Pro、Business、Enterprise 等套餐包含使用额度），或者用设备码从另一台设备登录，或者选“Sign in another way”使用 API Key 或其他提供方。用 API Key 按 API 用量计费。"
  - q: "/permissions 的三档权限怎么选？"
    a: "默认的 Ask for approval 可以在工作空间里读写文件、执行命令，联网或修改外部文件时会先问你；Read Only 只读不改，适合先让它看看项目；Full Access 权限最大、不再询问，新手不建议开启。"
  - q: "怎么让 Codex 先出方案再动手？"
    a: "按 Shift+Tab 切换到 Plan Mode。在这个模式下 Codex 会先给出执行方案，经过你确认后再开始动手。复杂任务建议先规划，避免 AI 误解需求、做大量不必要的操作。"
  - q: "AGENTS.md 是什么？"
    a: "AGENTS.md 是放在工作空间里的“AI 工作说明书”，记录你的工作内容、操作习惯和需要 AI 长期遵守的规则，比如始终使用中文回复、不要删除原始文件、图片统一导出为 JPG。输入 /init，Codex 会帮你生成。之后每次在这个工作空间开新对话，它都会先读这份文件。"
---

{{< youtube HjKHHuV_8G0 >}}

上一期讲了 [Claude Code]({{< ref "../claude-code-5-minute-guide/index.md" >}})，这期讲它的老对手：OpenAI 的 Codex。同样，就算完全不懂代码，也能用它把想法变成能运行的工具。

这篇是视频《4 分钟学会 Codex》的文字版，把视频里一带而过的命令、提示词和每一步的选项都写完整，可以对着一步步做。

## Codex 是什么

Codex 是 OpenAI 推出的 AI 编程智能体。和 ChatGPT 这样的网页聊天工具相比，最大的区别是它能**直接在你的电脑上干活**：读写文件、编写代码、执行命令，还能帮你检查代码有没有问题。你只需要用中文告诉它想做什么。

## 第一步：安装

打开终端（macOS）或 PowerShell（Windows），复制命令，粘贴，回车。（不知道怎么打开终端，看下一步的第 1 点。）

macOS / Linux：

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

已经装了 Node.js 的话（包括 Windows），可以用通用方式：

```bash
npm install -g @openai/codex
```

装完输入下面这条，能显示版本号就说明装好了：

```bash
codex --version
```

## 第二步：建一个工作文件夹，启动

Codex 以“当前所在的文件夹”为工作范围，所以先给它一个专用的空间。如果你从没在终端里切换过目录，照下面一步步做就行。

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
codex
```

想退出，连按两次 `Ctrl + C`。想回到上一级文件夹，输入 `cd ..`。下次要继续用，重新打开终端，先输入 `cd my-workspace` 进去再启动。（每次打开终端都是回到主目录，所以要先 `cd`。）

## 第三步：登录

第一次启动会让你选择怎么登录。我们用 codex-cli 0.173.0 在一个全新的空环境里实际启动，看到的是这样：

```text
  Welcome to Codex, OpenAI's command-line coding agent
  Choose how you want to use Codex.
> 1. Sign in with ChatGPT
     Usage included with Plus, Pro, Business, and Enterprise plans
  2. Sign in with Device Code
     Sign in from another device with a one-time code
  3. Sign in another way
     Use an API key or another provider
  Press enter to continue
```

- **Sign in with ChatGPT**：用 ChatGPT 账号登录，Plus、Pro、Business、Enterprise 等套餐包含使用额度，浏览器授权，按订阅额度使用。
- **Sign in with Device Code**：在另一台设备上输入一次性代码完成登录。
- **Sign in another way**：选它之后，可以用 OpenAI API Key（按 API 用量计费），也可以接 Amazon Bedrock，使用你自己的 AWS 凭证。

```text
  Sign in another way
> 1. Use an OpenAI API key
     Pay for what you use
  2. Use Amazon Bedrock
     Connect using your AWS credentials
```

**小技巧：想看登录界面、又不想动现在在用的配置。** 把用户目录和 `CODEX_HOME` 都指向一个空文件夹再启动，就会像新装一样出现登录选项。注意 `CODEX_HOME` 指向的目录要先建好，否则会直接报错：

```bash
mkdir -p /tmp/codex-empty/.codex
HOME=/tmp/codex-empty CODEX_HOME=/tmp/codex-empty/.codex codex
```

试完直接删掉这个文件夹即可，你原来的登录状态和配置都不会被碰到。（上面的文字就是这样实际运行出来的。视频发布时的简介只写了两种登录方式，0.173.0 里多了设备码这一项，以你实际看到的为准。）

## 第四步：第一个实际任务：一句话整理几百张照片

案例：手机里拍的几百张照片，文件名乱七八糟。想按拍摄日期重新命名，再统一压缩成适合发朋友圈的大小。手动做可能要花一个下午。

做法：把照片放进工作文件夹，对 Codex 输入这条提示词（视频里就是这一句）：

```text
帮我把这个文件夹里的照片，按拍摄日期重新命名，统一压缩到两千像素宽，放到新的文件夹里，原图不要动。
```

这条提示词值得照着写的地方：

- **对象明确**：“这个文件夹里的照片”。
- **规则明确**：按拍摄日期命名、两千像素宽，没有留给 AI 猜的空间。
- **输出位置和底线明确**：放到新的文件夹里，**原图不要动**。涉及文件的任务，一定要把“不要改原件”这类底线说出来。

回车之后，Codex 会先读取文件夹里的内容，然后写脚本，在终端里执行。遇到需要安装工具、或者要修改工作空间以外的文件时，它会先停下来征求你的同意，确认没问题再允许它继续。几十秒后，整理好的照片就会出现在新文件夹里。

效果不满意，直接用中文继续提要求就行，比如想加上地点信息：

```text
文件名里再加上拍摄地点，没有地点信息的照片就先不加。
```

（这是示例写法，视频里是口头说明。）

## 权限设置：/permissions

输入 `/permissions`，可以选择 Codex 被允许做哪些事。三档：

1. **Ask for approval**（默认）：可以在工作空间里读写文件、执行命令；联网，或者修改工作空间以外的文件时，会先问你。
2. **Read Only**：只读，不改。适合先让它看看一个项目，了解情况。
3. **Full Access**：权限最大，不再询问。**新手不建议开启。**

新手保持默认就好。让它先看一看、不想它动手的时候，临时切到 Read Only。

## Plan Mode：先出方案再动手

按 `Shift+Tab` 可以切换到 Plan Mode（规划模式）。在这个模式下，Codex 会先给出执行方案，等你确认后，才开始动手。

复杂任务建议先规划：需求容易被误解的时候，先看它打算怎么做，不对就纠正，避免做一大堆不必要的操作。比如上面整理照片的任务，可以先在 Plan Mode 里提同样的需求，看它打算怎么命名、怎么压缩，确认后再让它执行。

## 常用命令

在输入框里输入一个 `/`，就会列出当前支持的所有命令。最常用的六个：

- **/model**：切换模型和思考强度。视频里演示的三个模型：Astra 能力最强，适合复杂任务；Sol 速度和能力均衡，适合日常使用；Luna 速度快、成本低，适合简单任务。觉得它做事不够仔细时，可以在这里调高思考强度。**模型名称以你实际看到的 /model 列表为准。**
- **/new**：开启新的对话。结束一个任务、开始新任务时，开个新对话，避免无关信息干扰 AI。
- **/compact**：压缩上下文。对话越来越长时，它会把历史整理成摘要，保留关键内容，释放空间。
- **/status**：查看当前的模型、权限，以及上下文还剩多少空间。
- **/review**：让 Codex 检查刚才的改动，找出潜在的问题。
- **/init**：生成 AGENTS.md，下一节细讲。

另外，**按 Esc 可以随时中断** Codex 当前正在执行的任务。

简单区分：任务换了用 `/new`，任务没换、只是聊得太长了用 `/compact`。

## AGENTS.md：AI 的工作说明书

`AGENTS.md` 是放在工作空间里的一份说明书。把你的工作内容、操作习惯，以及需要 AI 长期遵守的规则写进去。之后每次在这个工作空间开新对话，Codex 都会先读这份文件，你就不用重复交代。

视频里的例子：始终使用中文回复；不要删除原始文件；图片统一导出为 JPG 格式。

生成方法：输入 `/init`，Codex 会帮你生成这份文件。如果想自己指定内容，也可以直接把规则告诉它，参考写法：

```text
把这些规则写进 AGENTS.md：始终使用中文回复；不要删除原始文件；图片统一导出为 JPG 格式。
```

（这是示例写法，视频里是用 /init 生成。）写得越具体，AI 越不容易“自作主张”。

## 小结：照着做一遍

1. 安装，`codex --version` 确认。
2. 新建工作文件夹，进去输入 `codex`，选择登录方式。
3. 找一件平时很耗时间的事，用具体的提示词交给它：对象、规则、输出位置、不能动什么，都说清楚。
4. 复杂任务先 `Shift+Tab` 切到 Plan Mode 看方案。
5. 权限保持默认，需要它放手做的时候再放宽，Full Access 新手别开。
6. 任务结束 `/new`，聊太长 `/compact`，做完让它 `/review`，长期规则写进 `AGENTS.md`。

后续会继续介绍更多进阶功能。

## 说明

视频中的 Codex 界面是示意动画，按真实操作流程还原（codex-cli 0.173.0），其中的文件名、照片和输出内容为示例，不是真实录屏，所以本文没有放视频截图。登录界面的文字是我们用 0.173.0 在空环境里实际启动得到的原始输出。文中标注“参考写法”或“示例写法”的提示词是我们补充的，视频里是口头说明。

## 相关链接

- 上一期：[5 分钟学会 Claude Code]({{< ref "../claude-code-5-minute-guide/index.md" >}})
