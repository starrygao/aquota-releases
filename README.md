<div align="center">

<img src="images/icon.png" width="120" alt="">

# Aquota

**How much of your AI quotas is used, how long the rest will last, and where it went.**<br>
A Mac app, with an iPhone app to take along.

English · [简体中文](README.zh-CN.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/en/overview-dark.png">
  <img src="images/en/overview.png" alt="Aquota on the Mac: Claude and Codex with a chart each, what was worked on today, and what the plans are worth">
</picture>

Claude, ChatGPT, Cursor and all the others limit how much you can use in a week or a month, and each of them shows it somewhere else. Aquota puts them side by side, and tells you before you run out.

## How to read it

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/en/chart-dark.png">
  <img src="images/en/chart.png" width="520" alt="A chart of one week. Blue: 72% of this week’s quota is used. Dashed line: at this pace it runs out on Sunday. Stripes: used up, so you wait for the reset">
</picture>

The higher the blue, the more is used. That is all there is to learn.

## In sight without opening it

The menu bar shows how much is used. Click it for the details, or right-click to choose what it shows: which AIs, and how much of each is used, left, or left for today, with the time to the reset if you like. At the side of the screen there is a circle for every AI. Point at one and it opens.

<img src="images/en/desktop.png" alt="The panel under the menu bar, and the sidebar with a circle for each of four AIs">

## Where it went

Every day in a calendar, and for every day the projects, conversations and models that took it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/en/calendar-dark.png">
  <img src="images/en/calendar.png" alt="A calendar with the use of every day, the projects of one of them, and the busiest hours">
</picture>

What the same work would have cost at API prices, and whether the plan is worth its money.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/en/spending-dark.png">
  <img src="images/en/spending.png" alt="What was used by project, by model, by day and by conversation, with its price">
</picture>

## And also

- **Which AI to use now:** the one with the most to spare.
- **In time:** a notification when a quota runs low, runs out, is back, or is about to go to waste.
- **Several accounts** of the same AI, yours and the one at work, each by itself.
- **What is running:** which agent works on which project, on this Mac and on Windows computers you reach over SSH, and how much of the machine it takes.
- **Pay-as-you-go:** what is left of a balance, what a day costs, and a monthly budget for your API keys.
- **In the terminal:** an `aquota` command, so that scripts and agents can pick an AI that has quota left.
- **In your language:** English, Simplified and Traditional Chinese, Japanese, Korean, German, French and Spanish. Light and dark, in your time zone and by your clock.

<a name="iphone"></a>

## iPhone

<img src="images/en/iphone.png" alt="Aquota on the iPhone: all quotas, one of them in detail, and what runs on the computers">

The same numbers on your phone, with widgets, notifications and Siri. Scan the code on your Mac once and the two stay in sync, at home and on the road. The connection is encrypted from end to end, there is no account to create, and no server keeps anything.

> **Where to get it:** the iPhone app is not in the App Store yet. The link will be here as soon as it is. It needs iOS 18 or later.

## Works with

**Plans:** Claude, Codex (ChatGPT), GitHub Copilot, Cursor, Gemini, Google AI Ultra, Antigravity, Grok, Kimi Code, GLM, MiniMax, Qwen, Doubao, MiMo, Step Plan, OpenCode Go, Kiro, Devin, Amp, Droid, ClinePass, Warp, Augment, JetBrains AI, Muse Code, Command Code, Kilo Code, Ollama Cloud, Synthetic, Chutes, Fireworks, Neuralwatt, Umans, ZenMux, omp pass

**Pay-as-you-go:** OpenRouter, DeepSeek, Kimi API, StepFun API, xAI API, Mistral, Vercel AI Gateway, LiteLLM, Poe, Venice, Charm Hyper, Novita AI, PPIO, AiHubMix, DeepInfra, Atlas Cloud, fal, ElevenLabs, and relays built on New API, One API or sub2api

What your Mac is already signed in to takes one click. For the rest there is an API key to enter, or a sign-in to follow.

## Privacy

- Your quotas, your history and your API keys stay on your devices. The keys are kept in the keychain and only go to the service they are for.
- Of your conversations, Aquota reads the title, the time, the project, the model and the cost. It keeps nothing of what was said.
- No account, no ads, no tracking. If Aquota ever crashes, you get to read the report and decide whether to mail it.

## Get Aquota

The Mac app cannot be downloaded yet either. To hear when it can, choose **Watch → Custom → Releases** at the top of this page. It needs macOS 14 or later and runs on Apple silicon and Intel.

This is where the app looks for new versions. What has changed is written down with [every release](https://github.com/starrygao/aquota-releases/releases). The source code is not in this repository.
