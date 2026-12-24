<p align="center"><img src="docs/images/banner.png" alt="ScrollPing" width="620"></p>

<p align="center">
ScrollPing is a free Telegram bot that messages you when a manga, manhwa or manhua you follow gets a new chapter,<br>with a link straight to the original site.
</p>

<p align="center"><a href="https://t.me/scrollpingbot"><b>Start on Telegram</b></a> &nbsp;·&nbsp; <a href="https://scrollping.app">Website</a> &nbsp;·&nbsp; <a href="https://scrollping.app/privacy.html">Privacy</a> &nbsp;·&nbsp; <a href="https://scrollping.app/terms.html">Terms</a></p>

---

## How it works

<table>
<tr>
<td align="center" width="33%"><img src="docs/images/start.jpg" width="230"><br><b>1. Open the bot</b><br>Tap Start in Telegram. That is the whole sign-up.</td>
<td align="center" width="33%"><img src="docs/images/add.jpg" width="230"><br><b>2. Paste a link</b><br>Send /add and a link to any series or chapter on a supported site.</td>
<td align="center" width="33%"><img src="docs/images/alert.jpg" width="230"><br><b>3. Get pinged</b><br>When a new chapter drops, you get a message with a link to the original site.</td>
</tr>
</table>

## Features

- **Straight to the source.** Every alert opens the original site, on the chapter or the series page, depending on the site, so you read it the way it was made.
- **Paste and done.** No searching, no importing. One link adds a series.
- **Your timing, per site and per series.** Early alerts for members, or a message when the chapter is free.
- **Your reading status.** Reading, completed, on hiatus. Only the series you are reading send alerts.
- **Pause or delete anytime.** One command, and your data goes with it.
- **Tell us what to add.** Report a bug, share an idea or request a website from inside the bot with `/feedback`.
- **Any device.** Wherever Telegram runs, your alerts follow.

## Supported sites

| Site | Alerts open | Early access and locked chapters |
|---|---|---|
| Tappytoon | The title page | Plain chapter alert, without a chapter number. Whether a chapter is free or needs coins depends on the comic |
| Asura Scans | The chapter page | Early access for members, or a message when the chapter unlocks |
| Comix | The title page | None. Only the newest updates are listed |
| Hive Toons | The chapter page | Locked chapters are marked with 🔒 |
| Flame Comics | The chapter page | None |
| Manhuaplus | The chapter page | None |
| KunManga | The chapter page | None |
| Vortex Scans | The chapter page | Locked chapters are marked with 🔒 |
| mgeko | The chapter page | None |

When a site does not give a chapter link for a series, the alert opens its title page and says so. Want another site? Send `/feedback` in the bot and choose Request a website. ScrollPing is not affiliated with any of the sites listed, and every alert sends you to the original site.

## Early access

Some sites release chapters to paying members first. ScrollPing never unlocks or shows anything, it only tells you when a chapter appears. On Asura Scans you choose whether you hear early (members) or when the chapter is free, once per site and again per series. You set it the first time you add a series and can change it any time in `/settings`. Tappytoon alerts do not say whether a chapter is free or needs coins, because that depends on the comic. Comix, Flame Comics, Manhuaplus, KunManga and mgeko have no early access.

## Commands

<img align="right" src="docs/images/commands.jpg" width="260" alt="ScrollPing's command menu in Telegram">

| Command | What it does |
|---|---|
| `/start` | Create your account and see a short welcome |
| `/add` | Follow a series by pasting its link |
| `/list` | Your series |
| `/settings` | Early-access account type |
| `/remove` | Stop following a series |
| `/status` | Change a reading status |
| `/stop` | Pause, or delete your account |
| `/feedback` | Send a bug report, an idea or a website request |
| `/help` | Help and supported sites |
| `/cancel` | Cancel what you were doing |

<br clear="right">

## Feedback

Send `/feedback` in the bot to report a bug, share an idea, request a website or write anything else. You can send up to 3 a day. Your message is kept without your Telegram ID.

<p align="center"><img src="docs/images/feedback.jpg" width="420" alt="The /feedback menu in Telegram with Bug, Idea, Request a website, Other and Cancel buttons"></p>

## Reliability

- Supported sites are checked about **hourly**, so alerts arrive within roughly an hour of a chapter appearing.
- Before launch, ScrollPing ran an **IP viability test**: 18 runs over 51 hours on GitHub Actions, all passing.
- The project has an **extensive automated test suite**, and a security review of its code and database permissions was completed and fixed before this release.
- Failures are isolated per site, so one site having trouble never stops alerts from the others. If a site stays unreachable for several hours, its followers get a short message that updates are delayed, and another when it is back.

## Documentation

Guides for every command and feature are in [`docs/`](docs/README.md).

## Your data

ScrollPing stores your Telegram ID, the series you follow and your settings. It does not store your name or phone number, and apart from feedback you choose to send it does not keep your messages. Feedback is stored separately and kept without your Telegram ID. `/stop` deletes your account and everything stored with it. Read the full [Privacy Policy](https://scrollping.app/privacy.html) and [Terms](https://scrollping.app/terms.html).

## Status

ScrollPing is live on Telegram, in an early phase with a limited number of accounts while it is tested.

## This repository

This repo holds ScrollPing's public website and documentation: plain HTML and CSS with no build step, deployed as a static site. The bot's own source code is private.

```
index.html   the landing page
style.css main.js   styles and scripts
privacy.html terms.html   legal pages
404.html 404.css   not-found page
llms.txt     a plain-text summary for AI assistants
assets/      logo, site tiles, screenshots, fonts, icons
```

## Community

Follow along or say hello: [Telegram channel](https://t.me/ScrollPing) · [X](https://x.com/ScrollPingbot) · [Instagram](https://www.instagram.com/scrollpingbot) · [Reddit](https://www.reddit.com/user/ScrollPing) · [r/ScrollPing](https://www.reddit.com/r/ScrollPing)

These are ScrollPing's only official accounts. ScrollPing has no other social accounts, so any other account using the ScrollPing name is not ours.

## Contact

Questions, data requests, takedowns and abuse reports: **contact.scrollping@gmail.com**

## License and use

**Copyright © 2026 Hrithik Vishwakarma. All rights reserved.**

ScrollPing is **not open source**. The source code, documentation, design and the ScrollPing name belong to the owner. They are visible here so the project can be read and evaluated, and nothing in this repository grants a license to use them.

Without the owner's prior written permission, you may not:

- copy, modify or redistribute the code, documentation or design, in whole or in part;
- run it as your own service, or host your own copy of it;
- present it, or anything derived from it, as your own work;
- use the ScrollPing name or branding.

Reading and evaluating the project is welcome. To ask for permission, contact the owner through the GitHub profile.

<p align="center">Built by <a href="https://hvcodes.me/">HVcodes</a></p>
