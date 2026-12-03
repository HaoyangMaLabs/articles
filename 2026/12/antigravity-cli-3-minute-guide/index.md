---
title: "3 分钟学会 Antigravity：谷歌的 AI 编程工具，还能直接用 Claude"
seoTitle: "谷歌 Antigravity CLI 新手教程：安装 agy、登录、一句话合并记账表格、权限与计划模式、Gemini 4 Neon / Carbon / Hydrogen 模型选择、常用命令（完整步骤和提示词）"
slug: "antigravity-cli-3-minute-guide"
date: 2026-12-03
author: "HaoyangMa"
lang: "zh-CN"
cover: "images/cover.jpg"
description: "从零上手谷歌 Antigravity CLI（命令 agy）：安装、两种登录方式、一句话把 Excel 和 CSV 记账表格合并成总表并画折线图的完整提示词、权限提示怎么选、/diff、Esc 回退、Shift+Tab 计划模式，以及 /model 里的 Gemini 4 Neon、Carbon、Hydrogen 和 Claude，加上 agy -c、/context、/compact、/clear、/usage。"
tags: ["AI", "Google", "Gemini", "Antigravity", "教程", "效率工具"]
keywords: ["Antigravity 教程", "Antigravity CLI", "agy 命令", "谷歌 AI 编程", "Gemini 4 Neon", "Gemini 4 Carbon", "Gemini 4 Hydrogen", "Antigravity 安装", "Antigravity 登录", "agy -c", "AI 整理表格", "零基础 AI 编程"]
about: ["Antigravity CLI", "Gemini", "AI 编程智能体", "提示词"]
categories: ["Notes"]
youtube: "66VTErlfxW4"
videoTitle: "3分钟学会Antigravity CLI ：0基础新手教程 | 一句话让 AI 帮你做Excel表格 | 安装配置使用【老马10分钟教程】| 2027 最新Gemini Neon使用教程 谷歌双子座"
videoDuration: 235
chapters:
  - t: "00:00"
    title: "开场：前两期讲了 Claude Code 和 Codex"
  - t: "00:05"
    title: "谷歌的 Antigravity"
  - t: "00:18"
    title: "安装"
  - t: "00:36"
    title: "登录谷歌账号"
  - t: "00:45"
    title: "实战：记账表格合并出图"
  - t: "01:26"
    title: "/diff 与 Esc 回退"
  - t: "01:39"
    title: "计划模式"
  - t: "01:51"
    title: "/model：Gemini 4 系列"
  - t: "02:36"
    title: "编排模式与思考档位"
  - t: "02:57"
    title: "常用命令"
  - t: "03:29"
    title: "总结：换着用更好"
faqTitle: "常见问题"
faq:
  - q: "Antigravity 是什么？和 Claude Code、Codex 有什么不同？"
    a: "Antigravity 是谷歌的 AI 编程工具，命令行版本的命令叫 agy。它和 Claude Code、Codex 一样，能直接在你的电脑上读写文件、写代码、执行命令。有意思的地方是，除了谷歌自家的 Gemini，你还可以在 /model 里直接切换到 Claude。"
  - q: "Antigravity 怎么安装？"
    a: "macOS 或 Linux 打开终端，运行 curl -fsSL https://antigravity.google/cli/install.sh | bash。装完输入 agy --version，能看到版本号就是成功了。然后进入工作文件夹，输入 agy 启动。"
  - q: "Antigravity 怎么登录？"
    a: "第一次启动会让你选登录方式：Google OAuth（浏览器里登录谷歌账号），或者 Use a Google Cloud project（用 Google Cloud 项目登录）。个人使用选第一项，会跳转浏览器，登录谷歌账号后回到终端即可。"
  - q: "弹出“Run this command?”该选哪个？"
    a: "新手选第 1 项 Yes, run command，只允许这一次。第 2 项是在本次对话里对同类命令一直允许，第 3 项是永久允许并写入 settings.json，第 4 项取消。看不懂的命令先取消，或者让它解释。"
  - q: "怎么让它先出方案再动手？"
    a: "按 Shift+Tab 切换工作模式，切到 plan（计划模式）。这时它不会急着动手，而是先告诉你准备怎么做，你确认后再让它执行。复杂任务建议先规划。也可以直接用 /plan 加上你的需求。"
  - q: "今天没做完，明天怎么接着做？"
    a: "关掉终端后，第二天在同一个文件夹输入 agy -c，就能接着上次的对话继续。"
---

{{< youtube 66VTErlfxW4 >}}

前两期讲了 [Claude Code]({{< ref "../claude-code-5-minute-guide/index.md" >}}) 和 [Codex]({{< ref "../codex-4-minute-guide/index.md" >}})，这期是谷歌的 Antigravity。它有个挺有意思的地方：除了谷歌自家的 Gemini，你还可以在里面**直接用 Claude**。同样不需要懂编程，用中文说需求就行。

这篇是视频《3 分钟学会 Antigravity》的文字版，把视频里一带而过的命令、提示词和每一步的选项写完整，可以对着一步步做。命令行版本的命令叫 `agy`。

## 第一步：安装

先打开终端。macOS：按 `Command + 空格`，输入“终端”回车。Linux 打开自带的终端即可。

复制下面这行，粘贴，回车：

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

装完后输入下面这条，能显示版本号就说明装好了：

```bash
agy --version
```

Windows：官方同一地址下也提供了 PowerShell 版安装脚本（`install.ps1`）。视频里只演示了上面的 macOS / Linux 命令，Windows 的这条是按同样的地址规律写的参考写法，以官方页面为准：

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

## 第二步：建一个工作文件夹，启动

和另外两款一样，agy 以“当前所在的文件夹”为工作范围。视频里说“新建一个文件夹，或者直接进入你平时工作的文件夹”，如果你从没在终端里切换过目录，照下面做：

```bash
# 新建文件夹（名字用英文）
mkdir my-workspace
# 进入这个文件夹
cd my-workspace
# 确认你在哪里；列出文件夹里的文件
pwd
ls
```

Windows PowerShell 里，`pwd` 一样能用，列文件用 `dir`。把要处理的文件放进去：macOS 输入 `open .`，Windows 输入 `explorer .`，会打开这个文件夹，把文件拖进去就行。然后启动：

```bash
agy
```

想退出时连按两次 `Ctrl + C`；回到上一级文件夹输入 `cd ..`；下次继续用，重新打开终端，先 `cd my-workspace` 再启动。

## 第三步：登录

第一次启动会让你选择怎么登录。我们用 Antigravity CLI 1.5.23，在一个全新的空环境里实际启动，看到的是这样：

```text
 Welcome to the Antigravity CLI. You are currently not signed in.

 Select login method:
 > 1. Google OAuth
   2. Use a Google Cloud project

   ↑/↓ Navigate · enter Select
```

- **Google OAuth**：个人使用选它。回车后会跳转到浏览器，登录谷歌账号，授权后回到终端，就可以用了。
- **Use a Google Cloud project**：用 Google Cloud 项目登录。选它之后，还有两项：

```text
 Select Google Cloud sign-in method:
 > 1. Continue with Google Cloud
   2. Use advanced SSO config

   ↑/↓ Navigate · enter Select · esc Back
```

**小技巧：想看登录界面、又不想动现在在用的登录状态。** 把用户目录指向一个空文件夹再启动，就会像新装一样出现登录选项：

```bash
mkdir -p /tmp/agy-empty
cd /tmp/agy-empty
HOME=/tmp/agy-empty agy
```

看完按 `Ctrl + C` 退出，删掉这个文件夹即可，你原来的登录状态和配置不会被碰到。（上面的文字就是这样实际运行出来的。）

## 第四步：第一个实际任务：一句话合并几年的记账表格

案例：电脑里存了好几年的记账表格，有 Excel 的，有 CSV 的，每张表的格式还不一样。手动整理要花不少时间。

做法：把这些表格放进工作文件夹，启动 `agy`，输入下面这条提示词。视频里是口述的，意思如下：

```text
把这个文件夹里的账单合并成一张总表，按月统计支出，再画一张折线图。
```

这条提示词值得照着写的地方：

- **对象明确**：“这个文件夹里的账单”。
- **要做的事分成三件**：合并成总表、按月统计、画折线图，每件都具体。
- **没有限定格式**：不用管 Excel 还是 CSV，它会自己读、自己清洗。

回车之后，它会先读取文件，再自己写代码处理数据。我们用三份格式各不相同的示例账单（英文列名的 CSV、日期写成 `2025/3/7` 且金额带“元”的 CSV、用制表符分隔的 txt）实际跑了一遍，它的汇报是这样的：

```text
  已将文件夹里的三份账单统一清洗合并、按月统计，并生成了月度支出折线图：

  生成文件
  • 合并账单表：合并账单.csv（共 280 笔，按日期升序排列）
  • 按月统计表：月度支出统计.csv（共 35 个月，含每月总支出、笔数及类别分项小计）
  • 月度折线图：月度支出折线图.png

  数据清洗说明
  • 2024账单.csv：英文列名 date,category,amount
  • 2025年记账.csv：日期 YYYY/M/D 转为 YYYY-MM-DD，金额去除“元”后缀
  • 今年流水.txt：制表符分隔，日期 M月D日 补全年份
```

（数据是示例，不是真实账本。）视频里还提到一点：没有特意要求，它顺手把支出最高和最低的月份标了出来。

效果不满意，直接用中文继续提要求，比如：

```text
折线图里把每个月的数字也标上，图的标题改成“月度支出”。
```

（这是示例写法，视频里是口头说明。）

## 权限提示：看清楚再允许

中间会弹出提示，问你是否允许它修改文件或者执行命令。我们实际看到的是这样：

```text
Requesting permission for:
   ls -la && find . -maxdepth 3 -not -path '*/.*'

Run this command?
> 1. Yes, run command
  2. Yes, and always allow in this conversation for commands that start with 'ls'
  3. Yes, and always allow for commands that start with 'ls' (Persist to settings.json)
  4. No, cancel

  ↑/↓ Navigate · tab Amend · ctrl+g edit/expand command
```

四个选项：

1. **Yes, run command**：只允许这一次。新手用这个。
2. **本次对话里，对以这个命令开头的命令一直允许。**
3. **永久允许**，并写入 `settings.json`。
4. **No, cancel**：取消。

确认没问题，回车就行；看不懂的命令先选 4，或者问它这条命令是做什么的。

说明：新版本默认是 **Auto 模式**，安全的命令和编辑会自动同意，所以你不一定会看到这个提示。想每一步都问你，按下面的 `Shift+Tab` 切换到默认的询问模式。

## 看改动、改需求、先出方案

**/diff：看它改了什么。** 想知道它刚才到底改了哪些文件，输入 `/diff`，可以按“All Changes”“Per Turn”等视图查看。（界面标题是 “Diff (git)”，我们实际试的时候，文件夹里没有未提交的改动，它显示的是 “No uncommitted changes”。）

**连按两下 Esc：回到之前的消息。** 刚才的需求没说清楚，可以在输入框为空时连按两下 `Esc`，找到之前那条消息，改一下重新发送。界面上会提示 `press esc again to rewind`。

**Shift+Tab：切换工作模式。** 界面提示是 “Press Shift+Tab to cycle modes (default, accept-edits, plan)”，再加上新版默认的 auto。视频里的做法是：遇到比较复杂的任务，先按 `Shift+Tab` 切到**计划模式（plan）**。这时它不会急着动手，先告诉你准备怎么做，你觉得没问题，再让它执行。也可以直接用 `/plan` 加需求，比如：

```text
/plan 再加一张按类别的支出饼图
```

（这是我们实际试过的写法。）当前模式会显示在输入框下面一行，比如 `plan · Gemini 4 Neon · high`。

## 模型：/model

输入 `/model` 切换模型。我们实际看到的列表：

```text
Switch Model

> Gemini 4 Neon     (current)
  Gemini 4 Carbon
  Gemini 4 Hydrogen
  Orchestrator
  Claude Opus 5.5
  Claude Sonnet 5.5

  Effort  ◂  low   medium   high   xhigh  ▸
  Deeper reasoning for complex problems — slower but stronger
```

视频里对这几个的建议：

- **Gemini 4 Neon**：11 月 18 日刚发布的。按谷歌的说法，能力接近 Carbon，速度可以做到 Flash 的水平，上下文 100 万 token。谷歌公布的部分测试成绩里，它甚至跑赢了 Claude Opus 5.5 和 GPT-6.2。不过跑分归跑分，实际好不好用，还得看具体任务。
- **Gemini 4 Carbon**：比较复杂、需要长时间处理的任务选它。
- **Gemini 4 Hydrogen**：平时改个文件、处理点数据、写简单的脚本，用它就够了，速度快，也比较省额度。
- **Orchestrator（编排模式）**：让 Neon、Carbon，甚至 Claude 来制定方案，再交给 Hydrogen 具体执行。这样不用从头到尾都消耗高性能模型的额度。
- **Claude**：习惯 Claude 的话，直接在这里切过去。
- **Effort（思考档位）**：用左右方向键调，简单的事情没必要每次都开到最高。

不进界面也能指定，启动时加参数：

```bash
agy --model gemini-4-neon-high
agy --effort medium
```

`agy models` 会列出你账号下当前可用的模型。**模型名称以你实际看到的 /model 列表为准。**

## 常用命令

- **`agy -c`**：今天的活没干完，直接关掉终端，明天在同一个文件夹输入它，接着上次的对话继续。退出时界面也会提示 `Resume with -c`。
- **`/context`**：查看上下文还剩多少。我们实际看到的是这样一行：`Gemini 4 Neon (High) · 36.6k/1.0M tokens (3.5%)`，下面还有用户消息、模型回复、工具调用各占多少。
- **`/compact`**：一个任务聊了很久、上下文快用完时，让它把前面的对话整理成摘要，腾出空间。
- **`/clear`**：准备做一件完全不相关的事情，重新开始。
- **`/usage`**：查看额度使用情况。

简单区分：任务换了用 `/clear`，任务没换、只是聊得太长了用 `/compact`。

## 三款工具怎么选

到这期，Claude Code、Codex 和 Antigravity 就都介绍完了。其实不用太纠结哪个最好，**手上有哪家的账号，就先用哪个。**

视频里的做法是换着用：比如用一个模型写代码，再让另一个模型检查一遍。有时候真能发现之前没注意到的问题。

## 小结：照着做一遍

1. 安装，`agy --version` 确认。
2. 新建工作文件夹，进去输入 `agy`，选 Google OAuth 登录。
3. 把一件耗时间的事交给它：对象、要做的几件事都说清楚。
4. 权限提示看清楚再选，新手选 1；复杂任务先 `Shift+Tab` 切到 plan。
5. 用 `/diff` 看改动，说错了连按两下 `Esc` 回退。
6. `/model` 里按任务选模型，`agy -c` 接着做，`/context` 看余量，`/compact`、`/clear` 腾空间。

## 说明

视频中的 Antigravity 界面是示意动画，按真实操作流程还原（视频制作时的版本为 Antigravity CLI 1.5.22），其中的文件、数据和输出内容为示例。本文的终端文字是我们用 1.5.22 / 1.5.23 实际运行得到的原始输出，文件和数据同样是示例。跑分是谷歌官方公布的部分测试成绩，实际效果看具体任务。文中标注“参考写法”或“示例写法”的内容是我们补充的，视频里是口头说明。

## 相关链接

- 上一期：[4 分钟学会 Codex]({{< ref "../codex-4-minute-guide/index.md" >}})
- 前一期：[5 分钟学会 Claude Code]({{< ref "../claude-code-5-minute-guide/index.md" >}})
