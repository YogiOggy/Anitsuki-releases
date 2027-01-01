<div align="center">

<img src="https://github.com/user-attachments/assets/914fe974-889c-4cd9-b553-9cc7ae3278a1" alt="Anitsuki" width="110">

# Anitsuki

**Same skies, different worlds.**

A cinematic desktop anime client for Windows, built for late-night viewing.<br>
Install it, open it, press play. No extensions, no DNS changes, no setup.

[Download](https://anitsuki.pages.dev/download.html) &nbsp;•&nbsp; [Website](https://anitsuki.pages.dev/) &nbsp;•&nbsp; [Telegram](https://t.me/AnitsukiOfficial) &nbsp;•&nbsp; [Privacy](PRIVACY.md)

</div>

<br>

<div align="center">
<img src="https://anitsuki.pages.dev/shots/frieren.webp" alt="Anitsuki Home" width="100%">
<img src="https://anitsuki.pages.dev/shots/details.webp" alt="Anime page" width="55.5%">
<img src="https://anitsuki.pages.dev/shots/idle.webp" alt="Idle screen" width="42.5%">
</div>

<br>

## Overview

Anitsuki is a free desktop application that turns watching anime into a calm, uninterrupted experience. It opens straight into a dark, cinematic interface, remembers where you stopped, and keeps itself up to date in the background.

There is nothing to configure on first launch. Pick a title and watch it.

## Features

| | |
|---|---|
| **Watching** | Continue Watching row and Up Next queue. Sub or dub, with every audio language a server offers. A default server and language you set once, and Anitsuki remembers the server and language you last used for each anime. Automatic fallback across servers when one fails. Sleep timer, hold-for-2x speed, keyboard shortcuts, and a mini player that keeps your episode running while you browse. |
| **Atmosphere** | A Home that follows the time of day and the season, and a "Today I feel / Tonight I feel" mood chip that reorders your rows to match. Posters cast a soft, mood-colored glow when you hover them. Two performance modes, Shikai (eco) and Bankai (full), so it runs well on lighter PCs. |
| **Discovery** | A rotating featured banner on Home. A New Episodes row that updates as episodes release. Search with filters, shortcuts for Airing Now, This Season, Movies and Top Rated, and genre browsing. A weekly Release Calendar with countdowns that highlights titles from your own list. |
| **Anime pages** | Four tabs: Overview, Episodes, Characters and More (relations and related titles). An Up Next card, per-episode progress, airing countdowns, and an optional spoiler shield that hides thumbnails and synopses of episodes you have not watched yet. |
| **Library** | Organise by Watching, Completed, Planning, Paused, Dropped and Rewatching. Search, sort and filter. Track progress, rate titles out of 10, count rewatches, and adjust progress by hand with +1 / -1. Correct a wrong match yourself with the Match button. |
| **Notifications** | Alerts when a new episode is ready to watch, with quiet hours and an optional tray mode. |
| **Accounts** | Sign in to track your list, or use Guest mode and skip it entirely. |
| **Updates** | Silent background updates, with a small notice when a new version is ready and a changelog viewer in Settings. |
| **Control** | 18+ titles are hidden by default and appear only if you turn them on in Settings. A built-in Help section with setup steps and a FAQ. |

## Requirements

| | |
|---|---|
| **Operating system** | Windows 10 or Windows 11 |
| **Network** | Internet connection |
| **Account** | None required |

## Installation

1. Get the installer from the [download page](https://anitsuki.pages.dev/download.html).
2. Run the installer.

After the first install, updates are delivered automatically.
### Verify your download

Each release lists the SHA-256 checksum of its installer. To check your copy, run this in PowerShell from the folder containing the file:

```powershell
Get-FileHash .\Anitsuki-Setup-<version>.exe -Algorithm SHA256
```

The result should match the value on the release page.

## FAQ

<details>
<summary><b>An episode will not play.</b></summary>
<br>
Switch servers from the player. If none of them has the episode, it is not available on any server right now. Try again later.
</details>

<details>
<summary><b>How do dubs and audio languages work?</b></summary>
<br>
SUB plays the original Japanese audio. DUB offers every other audio language the current server has for that episode, and the options you see depend on the anime and the server. If a language is not available, its option is dimmed. Popular shows usually have the most languages. If the language you want is missing, try another server.
</details>

<details>
<summary><b>Do I need an account?</b></summary>
<br>
No. Guest mode covers browsing and watching. Sign in only if you want to track your list.
</details>

<details>
<summary><b>How do updates work?</b></summary>
<br>
Anitsuki checks for new versions and installs them quietly in the background. A small notice tells you when an update is ready, and the changelog is available in Settings.
</details>

<details>
<summary><b>Is there an Android version?</b></summary>
<br>
Not yet. Android is on hold, and there is no release date. The Windows app keeps receiving patches and updates in the meantime. News will be posted on Telegram.
</details>

<details>
<summary><b>Is the source code available?</b></summary>
<br>
This repository contains release builds only.
</details>

## Updates and support

- **Release news and patch notes:** [Telegram channel](https://t.me/AnitsukiOfficial)
- **Bug reports and suggestions:** message on Telegram and include your Windows version, the Anitsuki version, and what you were doing when the problem occurred.

Release notes are published with every release on the [Releases](../../releases) page.

## Privacy

Anitsuki has no developer-run servers, no analytics and no ads. Your watch progress and settings stay on your device. Read the full [Privacy Policy](PRIVACY.md).

## Disclaimer

Anitsuki is an independent desktop client. It does not host or store any video content and is not affiliated with any anime studio or service.

This product uses the TMDB API but is not endorsed or certified by TMDB.

<br>

<div align="center">
<sub>Built and maintained by an independent developer.</sub>
</div>
