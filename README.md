<div align="center">

<img src="icons/icon128.png" width="88" height="88" alt="Smriti logo">

# Smriti

**The private form filler that remembers you, and tells no one else.**

<sub>स्मृति · *“memory”*</sub>

<br>

<a href="https://github.com/DevnetraConsultancy/Smriti-Auto-Fast-Browser-Form-Filler/archive/refs/heads/main.zip"><img src="docs/button.svg" alt="Download Smriti" height="48"></a>

![version](https://img.shields.io/badge/version-2.3.0-1f3a8a?style=flat-square)
![Manifest](https://img.shields.io/badge/Manifest-V3-1f3a8a?style=flat-square&logo=googlechrome&logoColor=white)
![Chrome](https://img.shields.io/badge/Chrome-111%2B-1f3a8a?style=flat-square)
![vault](https://img.shields.io/badge/vault-AES--256--GCM-c9a24b?style=flat-square)
![network requests](https://img.shields.io/badge/network%20requests-0-1f3a8a?style=flat-square)
![license](https://img.shields.io/badge/license-proprietary-555?style=flat-square)
[![Stars](https://img.shields.io/github/stars/DevnetraConsultancy/Smriti-Auto-Fast-Browser-Form-Filler?style=flat-square&color=c9a24b)](https://github.com/DevnetraConsultancy/Smriti-Auto-Fast-Browser-Form-Filler/stargazers)

[**Download**](https://github.com/DevnetraConsultancy/Smriti-Auto-Fast-Browser-Form-Filler/archive/refs/heads/main.zip) &nbsp;·&nbsp;
[Features](#features) &nbsp;·&nbsp;
[Safety](#built-to-say-no) &nbsp;·&nbsp;
[Install](#install) &nbsp;·&nbsp;
[Privacy](#privacy) &nbsp;·&nbsp;
[FAQ](#faq)

<br>

<img src="docs/screenshots/hero.png" alt="Smriti filling a job application in one click" width="100%">

</div>

<br>

<table>
<tr>
<td width="33%" valign="top">

### <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/zap.svg"><img src="docs/icons/light/zap.svg" width="20" height="20" align="absmiddle" alt=""></picture> One Click
Press **Alt+Shift+F** and the whole form is filled. In the picture above, 14 fields took one click.

</td>
<td width="33%" valign="top">

### <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/shield-check.svg"><img src="docs/icons/light/shield-check.svg" width="20" height="20" align="absmiddle" alt=""></picture> Private
Profiles stay on your computer, locked with your own password. Nothing is uploaded, synced or shared.

</td>
<td width="33%" valign="top">

### <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/scan-text.svg"><img src="docs/icons/light/scan-text.svg" width="20" height="20" align="absmiddle" alt=""></picture> Reads Real Forms
Labels, placeholders and hints, in React, Vue and Angular pages, dropdowns and date pickers.

</td>
</tr>
</table>

## Features

| | Feature | What it means |
| --- | --- | --- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/zap.svg"><img src="docs/icons/light/zap.svg" width="16" height="16" align="absmiddle" alt=""></picture> | **One click or shortcut** | **Fill this page** or **Alt+Shift+F**. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/scan-text.svg"><img src="docs/icons/light/scan-text.svg" width="16" height="16" align="absmiddle" alt=""></picture> | **Reads real forms** | Labels, placeholders, autocomplete hints. Works with React, Vue, Angular, dropdowns, date pickers, shadow DOM. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/users.svg"><img src="docs/icons/light/users.svg" width="16" height="16" align="absmiddle" alt=""></picture> | **Up to 20 profiles** | Personal, Work, Family. Switch in one tap. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/target.svg"><img src="docs/icons/light/target.svg" width="16" height="16" align="absmiddle" alt=""></picture> | **Custom rules** | Teach it odd fields. *Example: "notice period" → "30 days".* |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/shield-check.svg"><img src="docs/icons/light/shield-check.svg" width="16" height="16" align="absmiddle" alt=""></picture> | **AES-256-GCM** | Key derived with 600,000 PBKDF2 rounds from your password. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/timer.svg"><img src="docs/icons/light/timer.svg" width="16" height="16" align="absmiddle" alt=""></picture> | **Auto-lock** | After 5, 15 or 60 minutes, on Chrome close, or after every fill. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/key-round.svg"><img src="docs/icons/light/key-round.svg" width="16" height="16" align="absmiddle" alt=""></picture> | **Recovery key** | Forgot your password? The key gets you back in. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/hard-drive.svg"><img src="docs/icons/light/hard-drive.svg" width="16" height="16" align="absmiddle" alt=""></picture> | **Encrypted backups** | `.smriti` files, readable only with your password. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/sun-moon.svg"><img src="docs/icons/light/sun-moon.svg" width="16" height="16" align="absmiddle" alt=""></picture> | **Light and dark** | Passport-inspired design. |

<p align="center">
  <img src="docs/screenshots/profiles.png" alt="Profile editor" width="49%">
  <img src="docs/screenshots/profiles-dark.png" alt="Profile editor in dark mode" width="49%">
</p>

## Built to Say No

| Smriti never... | Why |
| --- | --- |
| fills passwords, card numbers, CVVs, OTPs or government IDs | Even a custom rule cannot override this. |
| fills hidden, transparent, tiny or off-screen fields | Those are bot traps. |
| ticks checkboxes or radio buttons | It can't accept terms for you. |
| fills `http://` pages (default) | Typed data can be read in transit. |
| overwrites your existing text (default) | Opt in from Settings. |

In the picture at the top, the **Create password** field was left empty on purpose.

## Privacy

- Runs **only** when you click, and **only** on the tab in front of you.
- No "read all websites" or browsing-history permission. Only `storage`, `activeTab`, `scripting`, `alarms`.
- The security policy **blocks all network access**. No server exists to send data to.
- No account. No analytics. No ads.

<p align="center">
  <img src="docs/screenshots/settings.png" alt="Settings and backup" width="80%">
</p>

## Install

1. [Download the ZIP](https://github.com/DevnetraConsultancy/Smriti-Auto-Fast-Browser-Form-Filler/archive/refs/heads/main.zip) and unzip it.
2. Open `chrome://extensions` and turn on **Developer mode** (top right).
3. Click **Load unpacked** and select the unzipped folder (the one containing `manifest.json`).
4. Pin Smriti from the puzzle-piece menu.
5. Set a password and save your recovery key.

Then open any form and click **Fill this page**.

> [!TIP]
> Keep the folder in place after loading. Chrome runs the extension from it.

<p align="center">
  <img src="docs/screenshots/popup-locked.png" alt="Locked popup" width="260">
</p>

## FAQ

<details>
<summary><b>I forgot my password. What now?</b></summary>
<br>Use your recovery key on the unlock screen. If you lose both, nobody can decrypt your data, including us.
</details>

<details>
<summary><b>Can websites read my profiles?</b></summary>
<br>No. A page only sees the fields Smriti fills, as if you typed them.
</details>

<details>
<summary><b>Does it work offline?</b></summary>
<br>Yes. It never goes online.
</details>

<details>
<summary><b>Which browsers does it work in?</b></summary>
<br>Chrome 111 or later, and Chromium browsers such as Edge and Brave.
</details>

## For Developers

| File | Purpose |
| --- | --- |
| `manifest.json` | MV3 manifest, strict CSP (`connect-src 'none'`) |
| `background.js` | Service worker: shortcut and auto-lock alarms |
| `popup.html` / `popup.js` | Toolbar popup: unlock, pick profile, fill |
| `options.html` / `options.js` | Profile editor, settings, backup |
| `filler.js` | Field detection and filling engine |
| `vault.js` | AES-256-GCM vault, PBKDF2, recovery key |
| `xlsx.js` | Import of spreadsheet exports |
| `docs/screenshots/` | Real screenshots, fictional data |

No build step. Load the folder unpacked.

## About

<table>
  <tr>
    <td width="170" align="center" valign="middle">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/brand/devnetra-logo-white-text.svg">
        <img src="docs/brand/devnetra-logo-dark-text.svg" alt="Devnetra Consultancy" width="140">
      </picture>
    </td>
    <td valign="middle">
      <strong>Devnetra Consultancy</strong> designs and builds thoughtful, privacy-first software.<br>
      Smriti answers a simple question: why should a form filler need your data on someone else’s server?<br><br>
      <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icons/dark/mail.svg"><img src="docs/icons/light/mail.svg" width="16" height="16" align="absmiddle" alt=""></picture> <a href="mailto:devnetraconsultancy@gmail.com">devnetraconsultancy@gmail.com</a> · support, feedback and partnerships
    </td>
  </tr>
</table>

### More from Devnetra

<table>
<tr><th colspan="3" align="left"><br>Browser Extensions</th></tr>
<tr>
<td width="64" align="center"><a href="https://github.com/DevnetraConsultancy/Kshan"><img src="docs/logos/kshan.png" width="36" height="36" alt="Kshan logo"></a></td>
<td width="190"><a href="https://github.com/DevnetraConsultancy/Kshan"><b>Kshan</b></a></td>
<td width="584">Screenshots of any area or a whole page, in one click</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://github.com/DevnetraConsultancy/Sutra-Fast-Bookmark-Manager"><img src="docs/logos/sutra.png" width="36" height="36" alt="Sutra logo"></a></td>
<td width="190"><a href="https://github.com/DevnetraConsultancy/Sutra-Fast-Bookmark-Manager"><b>Sutra</b></a></td>
<td width="584">A fast, private new tab with your bookmarks in groups</td>
</tr>
<tr><th colspan="3" align="left"><br>Windows Software</th></tr>
<tr>
<td width="64" align="center"><a href="https://github.com/DevnetraConsultancy/NDM-Nee-Download-Manager"><img src="docs/logos/ndm.png" width="36" height="36" alt="NDM logo"></a></td>
<td width="190"><a href="https://github.com/DevnetraConsultancy/NDM-Nee-Download-Manager"><b>NDM</b></a></td>
<td width="584">A download manager with parallel connections, video and torrents</td>
</tr>
<tr><th colspan="3" align="left"><br>Learning and Exams</th></tr>
<tr>
<td width="64" align="center"><a href="https://devnetra-study.pages.dev/geography/"><img src="docs/logos/geoonline.png" width="36" height="36" alt="GeoOnline logo"></a></td>
<td width="190"><a href="https://devnetra-study.pages.dev/geography/"><b>GeoOnline</b></a></td>
<td width="584">A map atlas and quiz for UPSC</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://devnetra-study.pages.dev/polity"><img src="docs/logos/polity.png" width="36" height="36" alt="Polity Master logo"></a></td>
<td width="190"><a href="https://devnetra-study.pages.dev/polity"><b>Polity&nbsp;Master</b></a></td>
<td width="584">The whole Indian Polity syllabus, in Bengali</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://devnetra-study.pages.dev/math"><img src="docs/logos/math.png" width="36" height="36" alt="Math Champion logo"></a></td>
<td width="190"><a href="https://devnetra-study.pages.dev/math"><b>Math&nbsp;Champion</b></a></td>
<td width="584">Quantitative aptitude for SSC, with every step shown</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://devnetra-study.pages.dev/reasoning"><img src="docs/logos/reasoning.png" width="36" height="36" alt="Reasoning Master logo"></a></td>
<td width="190"><a href="https://devnetra-study.pages.dev/reasoning"><b>Reasoning&nbsp;Master</b></a></td>
<td width="584">Verbal and non-verbal reasoning, in Bengali</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://devnetra-study.pages.dev/static-gk"><img src="docs/logos/sgk.png" width="36" height="36" alt="Static GK logo"></a></td>
<td width="190"><a href="https://devnetra-study.pages.dev/static-gk"><b>Static&nbsp;GK</b></a></td>
<td width="584">Static GK to learn, revise and quiz, in Bengali</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://neeline.vercel.app"><img src="docs/logos/neeline.png" width="36" height="36" alt="NeeLine logo"></a></td>
<td width="190"><a href="https://neeline.vercel.app"><b>NeeLine</b></a></td>
<td width="584">All of history on one number line</td>
</tr>
<tr><th colspan="3" align="left"><br>Daily Life</th></tr>
<tr>
<td width="64" align="center"><a href="https://godwatch-theta.vercel.app"><img src="docs/logos/godwatch.png" width="36" height="36" alt="GodWatch logo"></a></td>
<td width="190"><a href="https://godwatch-theta.vercel.app"><b>GodWatch</b></a></td>
<td width="584">A daily habit tracker with streaks and analytics</td>
</tr>
<tr>
<td width="64" align="center"><a href="https://familyvista.vercel.app"><img src="docs/logos/familyvista.png" width="36" height="36" alt="FamilyVista logo"></a></td>
<td width="190"><a href="https://familyvista.vercel.app"><b>FamilyVista</b></a></td>
<td width="584">Private family photo albums, shared by email</td>
</tr>
</table>

See them all at [devnetra.vercel.app](https://devnetra.vercel.app).

<div align="center">

<br>

If Smriti saves you time, star the repository and tell a friend who fills in a lot of forms.

<sub>© 2026 Devnetra Consultancy · All rights reserved · Proprietary software, see <a href="LICENSE.txt">LICENSE.txt</a> · Icons by <a href="https://lucide.dev">Lucide</a>, under the <a href="docs/icons/LICENSE.txt">ISC License</a></sub>

</div>
