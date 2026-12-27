<div align="center">

<img src="docs/media/logo.png" alt="Nicole" width="96" />

# Nicole

**The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background.**

Native Nicole + **OpenCode** engine (with scoped Focus Profile memory), **Prism Download**, unified **`Nicole Agent Data/`** storage, **Google Antigravity** sign-in, built-in browser, offline voice packs, calls, and automation — working on a hidden background screen while you use your phone as usual.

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


## License

[Apache-2.0](LICENSE) · [NOTICE](NOTICE) · [Third-party components](licenses/THIRD_PARTY_NOTICES.md)
