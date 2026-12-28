<div align="center">

<img src="docs/media/logo.png" alt="Nicole" width="96" />

# Nicole

**The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background.**

Native Nicole + **OpenCode** engine (with scoped Focus Profile memory), **Prism Download**, unified **`Nicole Agent Data/`** storage, **Google Antigravity** sign-in, built-in browser, offline voice packs, calls, and automation — working on a hidden background screen while you use your phone as usual.

<a href="https://github.com/DanielFirmans/Nicole/releases/latest"><img src="https://img.shields.io/badge/Download%20APK-Android%2010%2B-2ea043?style=for-the-badge&logo=android&logoColor=white" alt="Download APK" /></a> <a href="#get-started-in-three-steps"><img src="https://img.shields.io/badge/Get%20started-↓-555?style=for-the-badge" alt="Get started" /></a> <a href="docs/README.en.md"><img src="https://img.shields.io/badge/Docs-Guide-555?style=for-the-badge" alt="Docs" /></a>

<a href="https://github.com/DanielFirmans/Nicole"><img src="https://img.shields.io/github/stars/DanielFirmans/Nicole?style=flat&logo=github&label=Star&color=FFD700" alt="Star" /></a> <a href="https://github.com/DanielFirmans/Nicole/releases"><img src="https://img.shields.io/github/downloads/DanielFirmans/Nicole/total?label=downloads&color=2ea043" alt="downloads" /></a> <a href="https://github.com/DanielFirmans/Nicole/releases/latest"><img src="https://img.shields.io/github/v/release/DanielFirmans/Nicole?include_prereleases&label=version" alt="version" /></a>

<sub>Open source fork of <a href="https://github.com/wangzan101/Mika">Mika</a> (Apache-2.0) · <code>com.ellcrp.nicole</code> · <code>app.nicole.crp</code> · No server · No root · X: <a href="https://x.com/NeonSCE">@NeonSCE</a></sub>
## Call it from anywhere

<table>
<tr>
<td align="center" width="26%"><img src="docs/media/readme/remote-wechat.webp" width="180" alt="In WeChat, send Nicole &quot;check how many stars DanielFirmans/Nicole has on GitHub and send me a screenshot&quot;; Nicole checks in the background and sends the text and screenshot back to WeChat" /><br/><b>Out and about? Send one line in WeChat</b><br/><sub>Results come back to WeChat; Feishu works too</sub></td>
<td align="center" width="74%"><img src="docs/media/readme/remote-computer.webp" width="700" alt="On the left, Claude on a computer hands off a task in one sentence; on the right, Nicole on the phone opens an SUV sales chart on its background screen, and the result goes back to the computer" /><br/><b>AI agents on your computer can hand it tasks</b><br/><sub>One sentence in Claude Code or Codex and it gets done on the phone (<a href="docs/computer.en.md">use Nicole from a computer</a>)</sub></td>
</tr>
</table>

| From | How |
|---|---|
| **Floating capsule** | In any app, tap the capsule and pick **Ask about this screen** to send it what you're looking at: "how should I reply?", "save these places"; you can also type or speak |
| **Long-press power** | Once Nicole is the default digital assistant, long-press to call it with the current screen attached |
| **Phone calls** | Answers and places calls for you, then writes up a summary and follow-up messages |

## Get started in three steps

1. **Install**: download the APK from [Releases](https://github.com/DanielFirmans/Nicole/releases/latest).
2. **Connect a model**: in Settings › Model, enter an API key, or just sign in with a ChatGPT, xAI or OpenRouter account ([models and sign-in](docs/models.en.md)). Models are billed at the provider's prices; Nicole itself is free.
3. **To operate phone apps**: follow the "Set up phone control" wizard in Settings and pair wireless debugging on the phone once ([setup guide](docs/setup-guide.en.md)). Skip this if you only want chat, web and files.

Then try saying: "Set alarms for 9:40 and 10:00 tomorrow morning".

> 💡 Have a computer handy? Send this to the AI agent on it and it will set everything up for you:<br/>
> `Follow https://github.com/DanielFirmans/Nicole/blob/main/docs/install-with-agent.en.md to install Nicole on the Android phone connected over USB.`

## And more

<table>
<tr>
<td align="center" width="25%"><img src="docs/media/readme/skip-splash-ad.webp" width="150" alt="A splash ad gets skipped automatically" /><br/><sub>Splash ads, skipped in a blink</sub></td>
<td align="center" width="25%"><img src="docs/media/readme/ask-screen-reply.webp" width="150" alt="A text message arrives; tap the capsule and ask about this screen, &quot;how should I reply?&quot;, and Nicole suggests replies for a few cases" /><br/><sub>Ask about this screen: "how should I reply?"</sub></td>
<td align="center" width="25%"><img src="docs/media/readme/teach-skill.webp" width="150" alt="Teaching Nicole to look up an SUV sales ranking in a car app; after one demo it turns the steps into a skill" /><br/><sub>Show it once and it learns</sub></td>
<td align="center" width="25%"><img src="docs/media/readme/memory-preference.webp" width="150" alt="Say &quot;from now on, always less ice in my coffee&quot; and a new preference appears on the memory page" /><br/><sub>Say it once, remembered for good</sub></td>
</tr>
</table>

- **Talk while it works**: add, correct or stop at any time while a task runs; after a stop, say "continue" and it picks up where it left off.
- **Saved and multi-step tasks**: save things you say often as templates with blanks; chain several steps and it does them in order.
- **Hold to talk**: the phone's built-in recognition, a dozen-plus speech providers, or an offline voice pack.
- **Nicole additions**: **OpenCode** engine with scoped Focus Profile (`Work` / `Private`) memory injection, **WelcomeScreen** one-tap storage access button, unified **`/storage/emulated/0/Nicole Agent Data/`** folder (with MediaStore fallback), **Prism Download**, **Google Antigravity** sign-in, and mirrored **`voice-models-v1`** offline voice packs.
- **Extensions**: MCP servers (Notion, GitHub and more, with guided setup) and plugins; a Feishu bot ([Feishu](docs/feishu.en.md)).
- **See every step**: replay what it tapped and typed at each step; token usage by day and by provider.

By default Nicole runs in **Ask mode**: it checks with you only before spending money (placing orders, paying) and just does everything else. You can switch to **Autonomous mode** instead ([Ask and Autonomous](docs/modes.en.md)). For the details of each feature, see [features in detail](docs/features.en.md).

<details>
<summary>Apps and websites with built-in usage knowledge (anything not listed still works)</summary>

The names are shown as they appear in the knowledge files.

<!-- generated:knowledge:start -->
<!-- Generated by ./gradlew updateReadme; do not edit by hand -->
| Category | Built in |
|---|---|
| **Apps** | 阿里巴巴, 支付宝, Amazon, Android 设置, 百度, 百家号, 哔哩哔哩, BOSS直聘, ChatGPT, Chrome, 得到, 大众点评, Discord, 抖音, 飞书, GitHub, Gmail, Google Calendar, Google Maps, Instagram, 京东, 即刻, 快手, 领英, 美团, 美团外卖, Netflix, 拼多多, QQ, QQ邮箱, QQ音乐, Reddit, Slack, Spotify, 淘宝, Telegram, TikTok, 今日头条, Uber, Uber Eats, 微信, 微博, WhatsApp, X, 闲鱼, 小黑盒, 小红书, YouTube, 知乎 |
| **Websites** | 铁路12306, 1688, Amazon, 百度搜索, 哔哩哔哩, Google Calendar, 携程旅行, 大众点评, 豆瓣, 抖音, GitHub, Instagram, 京东, Gmail, Google Maps, 美团, 淘宝网, Telegram, 百度贴吧, 百度热搜, 微博, 搜狗微信, WhatsApp, 小红书, 小宇宙, QQ音乐, YouTube, 知乎, BOSS直聘 |
| **How-to skills** | App 自带函数, 改 Nicole 自己的设置, 把内容整理成文字, 处理 PDF 文档, 查清一件事, 消息与邮件, 做小应用, 写技能 |
<!-- generated:knowledge:end -->

</details>

<details>
<summary>Supported model providers</summary>

<!-- generated:providers:start -->
<!-- Generated by ./gradlew updateReadme; do not edit by hand -->
Presets for DeepSeek, 通义千问, 阿里云百炼 Token Plan, Kimi, 智谱, 智谱 Coding Plan, 硅基流动, 火山方舟, 火山方舟 Coding Plan, 火山方舟 Agent Plan, MiniMax, 阶跃星辰, 腾讯混元, 百度千帆, OpenRouter, OpenDesign Go, OpenCode Go, Anthropic, Gemini, OpenAI, xAI, Mistral, Groq, Cloudflare Workers AI, Ollama, LM Studio and more; for any other provider pick Custom (自定义), which takes any OpenAI-compatible, Anthropic, Gemini or OpenAI Responses endpoint.
<!-- generated:providers:end -->

You can also skip the key and sign in with a ChatGPT (Plus / Pro), xAI / Grok or OpenRouter account. Steps for adding a model, and what to know about each sign-in, are in [models and sign-in](docs/models.en.md).

</details>

## Which phones

Chat, web and files work from Android 10; operating apps needs Android 12, and **Android 14+ is recommended**. Not sure your phone is up to it? Run Settings › Advanced › Recovery & repair › **Compatibility self-check**: it takes about a minute, and you can [send us the results](https://github.com/DanielFirmans/Nicole/issues/new?template=device-report.yml) in one tap.

<details>
<summary>Detailed requirements</summary>

| | Requirement |
|---|---|
| Chat, web, files | Android 10 or later |
| Operating phone apps | Android 12 or later; **Android 14+ recommended** (the background screen has its own focus, so it doesn't get in the way of your typing on the main screen, and tasks from different conversations can run at the same time) |
| Linux sandbox | arm64 devices |
| AI calls | Depends on the phone's call audio; on a few models the other side can't hear the AI |

</details>

## Privacy & safety

- **There is no Nicole server**: what you say and what's on your screen go only to the model provider you set up; API keys and memories are stored encrypted on the phone, conversations and run records stay on the device, and update checks only contact GitHub and the update mirrors listed under About (on by default; you can edit them or turn them off).
- Memory keeps only preferences and ways of doing things you've clearly told it, and you can view, edit or delete them; passwords, verification codes and card numbers are never kept.
- Operating third-party apps and websites automatically may break their terms of service, so use your own judgment. For anything important, use Ask mode and check the results ([disclaimer](docs/disclaimer.en.md)). Apps like WeChat run their own risk controls and may show a security warning or restrict login when operated automatically: keep the pace moderate and be careful with important accounts.

<details>
<summary><b>FAQ</b></summary>

**Wireless debugging turned itself off?** Android turns it off when you change Wi-Fi or restart. With your permission, Nicole turns it back on by itself; if it still can't connect, go back to "Set up phone control" and pair again.

**Can't find wireless debugging on my phone?** Some phone systems leave it out. You can start the phone helper from a computer over USB instead; see the [setup guide](docs/setup-guide.en.md).

**Some screens can't be read or captured?** Pages like payments and password entry block screenshots, so Nicole asks you to take over there.

**Can I use a model running on my own computer?** Yes: pick "Custom" as the provider and enter its address on your local network.

**Is the app in English?** Yes. The app UI comes in **English, Bahasa Indonesia, and Simplified Chinese**, follows your system language, and can be switched in Settings › Language & appearance.

**Where do updates come from?** Only from this repository's [Releases](https://github.com/DanielFirmans/Nicole/releases); you can also upgrade in the app from About › Check for updates.

More answers are in the [FAQ](docs/faq.en.md).

</details>

## How it works

The phone helper is started over wireless debugging (pair once) and opens apps on a separate virtual screen; Nicole reads the UI structure, looks at a screenshot when that isn't enough, and decides what to tap next. The full design is in the [architecture notes](docs/dev/architecture.md).

<details>
<summary>Diagram</summary>

```mermaid
flowchart LR
    you["What you say"] --> mika["Nicole<br/>(on your phone)"]
    mika <--> model["Model provider you pick"]
    mika --> screen["Background screen<br/>phone helper + accessibility"] --> apps["Apps on the phone"]
    mika --> web["Built-in browser"] --> sites["Websites"]
    mika --> data["Phone data<br/>SMS, calendar, contacts…"]
    mika --> box["Linux sandbox"]
    mika --> call["Calls<br/>real-time voice"]
```
</details>

## Community & contributing

- **Docs**: all docs and a suggested reading order are in the [docs index](docs/README.en.md)
- **Report a problem**: [open an issue](https://github.com/DanielFirmans/Nicole/issues/new/choose); About › Send feedback in the app can attach diagnostics
- **Contribute**: pull requests and issue reports are welcome — see the [contributing guide](.github/CONTRIBUTING.md)

<p align="center">⭐ If Nicole saves you time, give it a star — it helps more people find it.</p>

## Star History

<a href="https://star-history.com/#DanielFirmans/Nicole&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=DanielFirmans/Nicole&type=Date&theme=dark" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=DanielFirmans/Nicole&type=Date" width="600" />
  </picture>
</a>

## Contributors

Maintained by **DanielFirmans** (forked from Apache-2.0 upstream [Mika](https://github.com/wangzan101/Mika)):

<a href="https://github.com/DanielFirmans/Nicole/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=DanielFirmans/Nicole&max=100&columns=12" alt="Contributors" />
</a>

## License

[Apache-2.0](LICENSE) · [NOTICE](NOTICE) · [Third-party components](licenses/THIRD_PARTY_NOTICES.md)
