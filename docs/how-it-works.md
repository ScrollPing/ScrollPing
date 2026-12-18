# How it works

<p align="center"><img src="images/alert.jpg" width="260" alt="A ScrollPing new chapter alert in Telegram"></p>

## In three steps

1. **Open the bot.** Go to [@scrollpingbot](https://t.me/scrollpingbot) and tap Start.
2. **Add a series.** Send `/add`, then paste a link to a series or chapter page on a supported site.
3. **Get pinged.** When a new chapter appears, you get a Telegram message with a link to the original site.

## Supported sites

Tappytoon, Asura Scans, Comix, Hive Toons, Flame Comics, Manhuaplus, KunManga, Vortex Scans and mgeko.

## How often sites are checked

Supported sites are checked about once an hour. Alerts therefore reach you within roughly an hour of a chapter appearing, not instantly.

## Where alerts lead

Every alert opens the original site, on the chapter or the series page, depending on the site. ScrollPing does not host, copy or show chapters, so you read on the site itself the way it was made.

| Site | Alert opens | Chapter number |
|---|---|---|
| Tappytoon | The title page | No. The alert says a new chapter is out |
| Comix | The title page | Yes. Only the site's newest updates are listed |
| Asura Scans, Hive Toons, Flame Comics, Manhuaplus, KunManga, Vortex Scans, mgeko | The chapter page | Yes |

If a site does not give a chapter link for a series, the alert opens its title page instead and is tagged `· title page`. Every series page in the bot ends with what its alerts open.

## When a site has trouble

Sites are checked one by one, so a problem with one never stops alerts from the others. If a site stays unreachable for several hours, everyone following it gets a short message that updates are delayed, and another when it works again.

## Your reading status

Each series has a status: reading, completed, on hiatus or left. Only series marked as reading send alerts. Change a status any time with `/status`.

## Your data

ScrollPing stores your Telegram ID, the series you follow and your settings, and `/stop` deletes everything. Feedback you send with `/feedback` is kept without your Telegram ID. Details are in the [Privacy Policy](https://scrollping.pages.dev/privacy.html).
