# Cockpit

**Your whole day in one window.** A free daily dashboard for Mac and Windows: calendar, Notion tasks, the mail and messages that need a reply, music and portfolio, around a 24-hour day dial.

[![Website](https://img.shields.io/badge/Website-yorben.me-08090d?style=flat-square&logo=safari)](https://yorben.me/cockpit/)
[![Homebrew](https://img.shields.io/badge/Homebrew-cask-FBB040?style=flat-square&logo=homebrew)](https://github.com/Yvsleyen00941/homebrew-tap)
[![Downloads](https://img.shields.io/github/downloads/Yvsleyen00941/Cockpit/total?style=flat-square&color=28a745)](https://github.com/Yvsleyen00941/Cockpit/releases)
[![Platform](https://img.shields.io/badge/Platform-macOS%2026%20%7C%20Windows%2010%20%26%2011-lightgrey?style=flat-square)](https://yorben.me/cockpit/)

![Cockpit's Today screen: the day dial in the middle, with the next meeting, portfolio, music, signals and agenda around it](docs/cockpit/today.webp)

*Screens show sample data.*

> [!TIP]
> **Exams coming up?** Try [Hup](https://yorben.me/hup/), free for Mac and Windows: open TikTok or Shorts while you study, and a little guy climbs up your browser and smashes the tab shut.

## Download

**Mac** (macOS 26 or later, Apple silicon and Intel): [Cockpit-macOS-v1.1.0.zip](https://github.com/Yvsleyen00941/Cockpit/releases/download/v1.1.0/Cockpit-macOS-v1.1.0.zip), or with Homebrew:

```bash
brew install --cask Yvsleyen00941/tap/cockpit
```

Cockpit isn't notarized, so macOS won't open it the first time. Go to **System Settings → Privacy & Security** and click **Open Anyway**.

**Windows** (10 and 11): [x64](https://github.com/Yvsleyen00941/Cockpit/releases/download/v1.1.0/Cockpit-Windows-x64-v1.0.0.zip) for almost every PC, [ARM64](https://github.com/Yvsleyen00941/Cockpit/releases/download/v1.1.0/Cockpit-Windows-ARM64-v1.0.0.zip) for Snapdragon laptops. Unzip and open `Cockpit.exe`. SmartScreen may ask once: **More info → Run anyway**.

## What it shows

| Screen | What's on it |
|---|---|
| **Today** | The day dial: what's done, what's planned, what needs you. Around it: your next meeting, tasks, portfolio, music, signals and agenda |
| **Portfolio** | Positions you enter yourself, with quotes, dividends, allocation and price alerts |
| **Agenda** | Calendar and Notion on one timeline, with clashes flagged |
| **Signals** | Only the mail and messages that need something from you: handle, park or mute |
| **Media** | What's playing. The room takes the album cover's colours |

![Signals: one message at a time, with Open in Mail, Later and Not important](docs/cockpit/signals.webp)

![Media: the room takes the colours of the album cover](docs/cockpit/media.webp)

The window follows the sky: dawn, day, dusk and night each have their own look.

## Set it up on a Mac

Cockpit starts empty. The bar at the top of Today connects your sources, and you can skip any of them:

| Source | What it adds | How |
|---|---|---|
| Calendar | Today's events and clashes | Click **Calendar**, then Allow |
| Full Disk Access | Mail and Messages, read on your Mac | **System Settings → Privacy & Security → Full Disk Access**, add Cockpit, then reopen it |
| Contacts | Names instead of phone numbers | Click **Contacts**, then Allow |
| Notifications | Price alerts, meeting reminders, briefings | Click **Notifications**, then Allow |
| Notion | Your tasks and deadlines, two-way | Sign in with Notion, then pick your tasks database |
| Gemini | Ask Cockpit in plain words, written briefings and TL;DRs | Optional, with your own API key from [Google AI Studio](https://aistudio.google.com/apikey) |

Shortcuts: **⌘1** to **⌘5** switch screens, **⌘K** or **⌥Space** opens Ask Cockpit, **⌃⌥N** is quick capture.

After an update, macOS asks for these permissions again, because the app isn't signed with a paid Apple certificate.

## Privacy

- No account and no tracking. Everything Cockpit stores stays on your computer.
- Mail and Messages are read-only. Cockpit never sends or deletes anything; it opens the message in Mail or Messages.
- Without a Gemini key, nothing from your mail, messages or calendar goes to an AI service. With one, Ask Cockpit and the briefings send Google what they work with: event and task titles, senders and subjects of mail that needs you, the first lines of unread messages, your portfolio total and what's playing. Asking for a mail's TL;DR sends that mail.
- Quotes come from Yahoo Finance (European ones are about 15 minutes late). Travel times come from Apple Maps, the weather from Open-Meteo.

## Good to know

- On a Mac, music works with Apple Music. On Windows it works with anything in the Windows media controls, such as Spotify.
- On Windows you connect Google Calendar with its secret iCal link and Gmail with an app password. The setup guide is in the zip.
- The portfolio counts in euros.

## What's in this repository

The releases are the Cockpit dashboard for Mac and Windows. The source code here is **Control Center**, an earlier project: an iPad and iPhone control surface with a Mac helper. It has its own page: [docs/CONTROL-CENTER.md](docs/CONTROL-CENTER.md).

## More apps by Yorben

All free and open source.

- **[Frostline](https://github.com/Yvsleyen00941/Frostline)**: Free snow app for Mac and Windows: snow piles up on your windows and a little red plow clears it. [Website](https://yorben.me/frostline/)
- **[Hup](https://github.com/Yvsleyen00941/Hup)**: Study buddy for Mac and Windows: open TikTok or Shorts while you study and a little guy smashes the tab shut. [Website](https://yorben.me/hup/)
- **[Snow for websites](https://github.com/Yvsleyen00941/frostline-snow)**: Frostline's snow on any website, in one line of code. [Website](https://yorben.me/snow/)
- **[Veil](https://github.com/Yvsleyen00941/Veil)**: Focus app for Mac: the whole screen freezes over, except the one or two apps you work in. [Website](https://yorben.me/veil/)
- **[Rime](https://github.com/Yvsleyen00941/Rime)**: PDF reader for Mac: only the page is left, the rest freezes over. [Website](https://yorben.me/rime/)
- **[Tape](https://github.com/Yvsleyen00941/Tape)**: Stock ticker in the empty corner beside the Dock. [Website](https://yorben.me/tape/)
- **[Needle](https://github.com/Yvsleyen00941/Needle)**: What’s playing, in the empty corner beside the Dock. [Website](https://yorben.me/needle/)
- **[Waybill](https://github.com/Yvsleyen00941/Waybill)**: A delivery game for iPad, in 3D. [Website](https://yorben.me/waybill/)
