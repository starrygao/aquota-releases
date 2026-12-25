<div align="center">

<img src="images/icon.png" width="120" alt="">

# Aquota

**AI 额度用了多少、还够用多久、都花在哪，一眼就知道。**<br>
Mac 应用，另有 iPhone 版可以带着走。

[English](README.md) · 简体中文

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/zh/overview-dark.png">
  <img src="images/zh/overview.png" alt="Mac 上的 Aquota：Claude 和 Codex 各一张图，今天做了什么，订阅值不值">
</picture>

Claude、ChatGPT、Cursor 这些 AI 都限制一周或一个月能用多少，而且各在各的地方看。Aquota 把它们放在一起，快用完之前提醒你。

## 怎么看

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/zh/chart-dark.png">
  <img src="images/zh/chart.png" width="520" alt="一周的用量图。蓝色：这周已经用掉 72%。虚线：照这个速度，周日就用完了。斜纹：用完以后，要等重置才能接着用">
</picture>

蓝色越高，用得越多，到顶就用完了。会看这个就够了。

## 不打开也能看到

屏幕顶上的菜单栏显示用了多少，点一下看详细的，右键可以自己选显示哪些 AI、显示什么：用了多少、还剩多少、今天还能用多少、多久后重置。屏幕边上每个 AI 一个圆圈，鼠标放上去就展开。

<img src="images/zh/desktop.png" alt="菜单栏下面的面板，和屏幕边上的四个圆圈">

## 都花在哪

每天用了多少，都在日历上。点一天，看它花在哪些项目、会话和模型上。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/zh/calendar-dark.png">
  <img src="images/zh/calendar.png" alt="日历上每天的用量，某一天的项目，一天里几点用得最多">
</picture>

同样的活按 API 价格要付多少钱，订阅值不值，也算给你看。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/zh/spending-dark.png">
  <img src="images/zh/spending.png" alt="按项目、模型、天和会话看用量，以及折合多少钱">
</picture>

## 还有这些

- **现在用哪个**：告诉你哪个 AI 剩得最多。
- **及时提醒**：快用完、用完了、恢复了、快过期还没用的，都会通知你。
- **好几个账户**：同一个 AI，自己的和公司的可以都加上，分开看。
- **正在跑什么**：哪个 AI 在做哪个项目，占了电脑多少。除了这台 Mac，还能看用 SSH 连得上的 Windows 电脑。
- **按量付费的**：余额还剩多少、平均每天花多少。API Key 可以设每月预算。
- **终端命令**：`aquota` 给脚本和 AI 用，让它们自己挑还有额度的。
- **八种语言**：简体中文、繁体中文、英文、日文、韩文、德文、法文、西班牙文。浅色和深色都有，时间按你电脑的时区显示。

<a name="iphone"></a>

## iPhone 版

<img src="images/zh/iphone.png" alt="iPhone 上的 Aquota：所有额度，其中一个的详情，每台电脑在跑什么">

手机上看到的数字和电脑上一样，还有小组件、通知和 Siri。用手机扫一次 Mac 上的二维码就能同步，在家在外都行。传输全程加密，不用注册账户，也不存到任何服务器。

> **在哪下载：** iPhone 版还没有上架 App Store。上架后，下载链接会放在这里。需要 iOS 18 或更高版本。

## 支持哪些 AI

**包月套餐：** Claude、Codex（ChatGPT）、GitHub Copilot、Cursor、Gemini、Google AI Ultra、Antigravity、Grok、Kimi Code、智谱 GLM、MiniMax、通义千问、豆包、小米 MiMo、阶跃 Step Plan、OpenCode Go、Kiro、Devin、Amp、Droid、ClinePass、Warp、Augment、JetBrains AI、Muse Code、Command Code、Kilo Code、Ollama Cloud、Synthetic、Chutes、Fireworks、Neuralwatt、Umans、ZenMux、omp pass

**按量付费：** OpenRouter、DeepSeek、Kimi 开放平台、阶跃开放平台、xAI API、Mistral、Vercel AI Gateway、LiteLLM、Poe、Venice、Charm Hyper、Novita AI、派欧云、AiHubMix、DeepInfra、Atlas Cloud、fal、ElevenLabs，以及用 New API、One API、sub2api 搭的中转站

这台 Mac 登录过的，点一下就加好。没登录过的，照着提示登录，或者填 API Key。

## 隐私

- 额度、用量记录和 API Key 都留在你自己的设备上。Key 存在钥匙串里，只发给它所属的那一家。
- 对话记录里，Aquota 只读标题、时间、项目名、用的模型和费用，不保存你们说了什么。
- 不用注册，没有广告，不做追踪。万一崩溃了，会先把报告给你看，由你决定要不要发邮件给我们。

## 下载

Mac 版现在也还不能下载。想第一时间知道，点本页上方的 **Watch → Custom → Releases**。需要 macOS 14 或更高版本，Apple 芯片和 Intel 都能用。

应用每天来这里看有没有新版本。每个版本改了什么，写在[发布记录](https://github.com/starrygao/aquota-releases/releases)里。源码不在这个仓库里。
