---
title: "3 分钟学会 T3 Code：随时随地用 Claude Code，手机也能远程控制"
seoTitle: "T3 Code 教程：安装、远程访问（T3 Connect）、app.t3.codes 浏览器接力、手机 App 授权、t3 up 后台运行，降低 Claude Code 封号风险的思路（完整步骤）"
slug: "t3-code-3-minute-guide"
date: 2026-12-09
author: "HaoyangMa"
lang: "zh-CN"
cover: "images/cover.jpg"
description: "开源工具 T3 Code 的上手教程：装在实际运行 Agent 的电脑上，开启 Sharing & Access 和 T3 Connect，就能用自己的电脑浏览器（app.t3.codes）或手机 App，远程操作家里台式机或远程 Mac mini 上的 Claude Code / Codex；附 t3 up 后台运行、免费账号连接三台主机等注意事项，以及“降低封号风险”到底指什么。"
tags: ["AI", "T3 Code", "Claude Code", "Codex", "教程", "远程开发"]
keywords: ["T3 Code 教程", "T3 Code 安装", "T3 Connect", "app.t3.codes", "Claude Code 远程", "Claude Code 手机", "Claude Code 封号", "t3 up", "Mac mini 远程", "Codex 远程控制"]
about: ["T3 Code", "Claude Code", "远程开发"]
categories: ["Notes"]
youtube: "D0FcUaAOync"
videoTitle: "3分钟学会T3 Code| 降低Claude封号风险 | 随时随地使用Claude Code | 手机远程控制 开源教程"
videoDuration: 234
chapters:
  - t: "00:00"
    title: "账号被封与远程桌面的麻烦"
  - t: "00:35"
    title: "开源工具 T3 Code"
  - t: "01:08"
    title: "安装"
  - t: "01:30"
    title: "添加项目与新建对话"
  - t: "01:56"
    title: "开启远程访问"
  - t: "02:11"
    title: "在自己的电脑上操作"
  - t: "02:55"
    title: "出门用手机接着干"
  - t: "03:13"
    title: "注意事项"
  - t: "03:44"
    title: "总结"
faqTitle: "常见问题"
faq:
  - q: "T3 Code 是什么？"
    a: "T3 Code 是一款开源的 Agent 图形界面工具，可以在同一个聊天界面里使用 Claude Code、Codex 等 Agent。和纯命令行的工具相比，它有图形界面，新手更容易上手；更特别的是它支持远程：Agent 跑在一台电脑上，你可以从另一台电脑或手机操作它。"
  - q: "T3 Code 应该装在哪台电脑上？"
    a: "装在实际运行 Agent 的那台电脑上：如果是远程的 Mac mini，就先连上远程桌面再安装；如果是家里的台式机，直接在台式机上装。如果这台电脑上已经安装并登录了 Claude Code 或 Codex，打开 T3 Code 就能直接用，不需要重新配置。"
  - q: "怎么开启远程访问？"
    a: "在干活的那台电脑上打开 T3 Code 的设置，找到 Sharing & Access（共享与访问），登录 T3 Connect 账号，然后开启远程访问。之后就可以退出远程桌面，回到自己的电脑，用浏览器打开 app.t3.codes 登录同一个账号，或者在自己的电脑上装一个 T3 Code 客户端。"
  - q: "怎么用手机接着干活？"
    a: "在手机上打开 T3 Code App，登录同一个账号，就能看到之前的任务还在继续。如果中途弹出权限确认，可以直接在手机上授权。"
  - q: "怎么让 T3 Code 长期在后台运行？"
    a: "安装 T3 Code 的 CLI，然后在终端输入 t3 up，按照提示开启 T3 Connect。"
  - q: "这样真的能降低封号风险吗？"
    a: "视频里的说法是：读写文件、执行命令，以及向 Anthropic 发送模型请求，都是在运行 Agent 的那台电脑上完成的，换操作设备并不会改变运行环境。所以这只是有助于降低风险（防封号的思路之一），不保证不封号，使用时请遵守 Anthropic 的使用条款。"
  - q: "有什么限制？"
    a: "负责干活的那台电脑不能关机，也不能进入睡眠状态；目前 T3 Connect 的免费账号支持连接三台主机。"
---

{{< youtube D0FcUaAOync >}}

你是否有过这样的经历？

刚买的 Claude 会员，还没用几天，账号就被封了。于是你转头学会了在远程的 Mac mini 上运行 Claude Code。可远程意味着每次使用都要连接远程桌面，操作起来很麻烦。

又或者，你平时习惯用台式机工作，但出门的时候，总会面临生产力和便携性的两难：没法背着台式机出门，笔记本的性能又太弱。

有没有一种“全都要”的办法？有，这就是今天介绍的开源工具 **T3 Code**。它和前几期介绍的 [Claude Code]({{< ref "../claude-code-5-minute-guide/index.md" >}})、[Codex]({{< ref "../codex-4-minute-guide/index.md" >}})、[Antigravity]({{< ref "../antigravity-cli-3-minute-guide/index.md" >}}) 不一样：它不只有图形界面，新手操作更友好；而且只需要通过人人都熟悉的聊天框，就能远程连到你在家的台式机，或者云端的那台 Mac mini，直接操作 Agent。即使你只带了手机，也能通过手机 App 操作。

这篇是视频《3 分钟学会 T3 Code》的文字版，把操作步骤和注意事项写完整。

## 第一步：安装

**注意：要安装 T3 Code 的，是实际运行 Agent 的那台电脑。**

- 如果是远程的 Mac mini，先连接远程桌面，在 Mac mini 上操作；
- 如果是家里的台式机，直接在台式机上操作。

打开 T3 Code 官网，下载对应系统的安装包，装完打开。

如果这台电脑上已经安装并登录了 Claude Code 或者 Codex，就可以直接用了，不需要重新配置。

## 第二步：添加项目，新建对话

1. 添加一个项目，也就是选择一个工作文件夹。
2. 新建对话。在这里可以切换 **Agent、模型、思考强度和权限模式**。

多任务、代码改动查看、Git Worktree、内置终端这些常规功能它也都有，这里不一一展开。

## 第三步：开启远程访问

1. 打开设置，找到 **Sharing & Access**（共享与访问）。
2. 登录 **T3 Connect** 账号，然后开启远程访问。

做完这两步，就可以退出远程桌面了。

## 第四步：在自己的电脑上操作

回到自己的电脑，打开浏览器，访问 **app.t3.codes**，登录刚才的账号。你也可以在自己的电脑上装一个 T3 Code 客户端。

刚才那台 Mac mini 已经出现在列表里了，点进去，之前的项目和对话都在。

新建一个对话，给 Claude Code 安排个任务。视频里的例子是：

> 帮我开发一个图片批量处理工具，支持图片压缩、尺寸调整和格式转换。

要注意的是：虽然你是在自己的电脑上和 Claude Code 对话，但**读写文件、执行命令，包括向 Anthropic 发送模型请求，都是在远程的 Mac mini 上完成的**。换了操作设备，Agent 的运行环境并没有变。

![对话在你的电脑上发起，读写文件、执行命令和发送模型请求都发生在远程的 Mac mini 上](images/remote-run.jpg)

## 第五步：出门用手机接着干

假设你现在有事要出门：直接合上笔记本，拿出手机，打开 T3 Code App，登录同一个账号。刚才的任务还在继续。

如果中途弹出了权限确认，可以直接在手机上授权。这样你就能在手机上接着用你的 Claude Code。

## 注意事项

1. **负责干活的那台电脑不能关机，也不能进入睡眠状态。**
2. 想让 T3 Code 长期在后台运行，可以安装它的 CLI，然后在终端输入 `t3 up`，按照提示开启 T3 Connect。
3. 目前 T3 Connect 的免费账号**支持连接三台主机**。比如你可以在家里的 Windows 台式机上跑 Codex，在远程的 Mac mini 上跑 Claude Code，然后在同一个界面里来回切换。

![干活的电脑要保持开机，并防止自动进入睡眠](images/notes.jpg)

## 关于“降低封号风险”

标题里提到的“降低封号风险”，指的只是这一点：不管你从哪台设备操作，真正读写文件、执行命令、向 Anthropic 发送请求的，始终是那台固定的电脑，运行环境不变。这是 Claude Code 防封号的思路之一，**只是有助于降低风险，不保证不封号**，请遵守 Anthropic 的使用条款。

## 总结

以上就是 T3 Code 的基本使用方法：装在干活的电脑上，开启 Sharing & Access 和 T3 Connect，之后用浏览器或手机就能远程接着用 Claude Code / Codex。以后出门，带不带电脑另说，生产力是可以带着走了。

*说明：视频中的界面为示意动画，按实际操作流程绘制，项目与任务内容为示例；功能与额度以官方当前版本为准。*
