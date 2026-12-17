<div align="center">

<img src="icon.svg" width="110" alt="FingerprintLab logo">

# 🖐️ FingerprintLab

### Browser Fingerprint & Privacy Checker — see what websites can learn from your own browser

**100% local · Nothing is sent anywhere · Free PWA · Bangla + English**

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-Open_App-7c3aed?style=for-the-badge)](https://nayoncodex.github.io/fingerprintlab/)
[![Download](https://img.shields.io/badge/⬇️_Download-v1.0.0_ZIP-22d3ee?style=for-the-badge)](https://github.com/NayonCodeX/fingerprintlab/releases/download/v1.0.0/fingerprintlab-v1.0.0.zip)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![PWA](https://img.shields.io/badge/PWA-Installable_&_Offline-a855f7?style=for-the-badge)](https://nayoncodex.github.io/fingerprintlab/)

</div>

---

## 🚀 Try it now

| | |
|---|---|
| 🌐 **Live app** | **https://nayoncodex.github.io/fingerprintlab/** |
| ⬇️ **Download ZIP** | [fingerprintlab-v1.0.0.zip](https://github.com/NayonCodeX/fingerprintlab/releases/download/v1.0.0/fingerprintlab-v1.0.0.zip) — all files, run `index.html` anywhere |
| 📦 **All releases** | https://github.com/NayonCodeX/fingerprintlab/releases |

> 🔒 **Privacy promise:** FingerprintLab computes everything **inside your own browser**. There is no server, no analytics and no tracking — **nothing is sent anywhere**. That is the whole point of the tool.

## ✨ Features

- 🖐️ **Full browser fingerprint** — everything any website can read from your browser without asking:
  - User agent, device/platform, browser vendor
  - Screen size, color depth, device pixel ratio, orientation
  - Language(s), timezone and UTC offset
  - CPU cores (hardware concurrency), device memory (where available), touch support / max touch points
  - **Canvas fingerprint hash** (drawn and hashed locally)
  - **WebGL vendor & renderer (GPU)**
  - **Font detection estimate** (canvas text measurement over a small font list)
  - Battery status and network connection type/downlink (where the browser exposes them)
  - Cookies enabled, Do Not Track signal, referrer, online status
  - Permission states for notifications / location / camera / microphone — **read only, never requested**
- 🇧🇩 **Bangla + English** — one-tap language toggle; every item explains in plain Bangla *why a website can see it and what the risk is* (“website কেন এটা দেখতে পারে / ঝুঁকি কী”)
- 🎯 **Uniqueness score (honest estimate)** — 0–100 with a per-category breakdown, clearly labelled as an estimate, not a measurement against real population data
- 🛡️ **Anti-tracking guide** — browser settings, the real limits of Private/Incognito mode, an honest note on VPNs, permission hygiene, and ad/tracker blockers
- 📋 **Copy-my-report button** — plain-text summary of your fingerprint and score
- 🔄 **Refresh button** — re-run the check any time (also auto-refreshes on online/offline change)
- ⚠️ **Honest fallbacks** — if your browser does not expose an API, the app says “not available in this browser”; it never invents a value
- 📱 **Installable PWA** — add to home screen, works offline, self-updating, premium dark neon (purple/cyan) mobile-first design

## 📱 Install on your phone

1. Open **https://nayoncodex.github.io/fingerprintlab/** in Chrome (Android) or Safari (iPhone).
2. Tap the browser menu (⋮ / Share) → **“Add to Home screen”** / **“Install app”**.
3. FingerprintLab now opens like a normal app and works offline.

**Or run it locally:** download the [release ZIP](https://github.com/NayonCodeX/fingerprintlab/releases/download/v1.0.0/fingerprintlab-v1.0.0.zip), unzip, and open `index.html` — or serve the folder with any static server (e.g. `python3 -m http.server`) so the service worker can register.

## 🧪 How it works

FingerprintLab is a single-page, dependency-free web app (`index.html` + `manifest.json` + `sw.js`). It uses only standard browser APIs — `navigator`, `screen`, Canvas 2D, WebGL, `Intl`, Battery/Connection/Permissions APIs where available — and renders the results locally. The canvas hash is an FNV-1a + djb2 hash of a locally drawn test image; the font list is estimated by measuring text widths. No network requests are made with your data, ever.

## ❓ FAQ

**Does FingerprintLab track me?**
No. Everything is computed locally in your browser. Open your browser's network tab and check — your fingerprint data never leaves the device.

**Is the uniqueness score exact?**
No, and the app says so. It is an estimate based on how many identifying signals your browser exposes. Real uniqueness needs comparison against millions of browsers, which would require sending data to a server — the opposite of this tool's purpose.

**Why do some items say “not available”?**
Browsers differ: e.g. Firefox and Safari hide battery, device memory and connection details that Chrome exposes. FingerprintLab reports that honestly instead of guessing.

## 👨‍💻 Credit

<div align="center">

**Developer:** Nayon Ahamed
**Brand:** NayonCodeX

[![GitHub](https://img.shields.io/badge/GitHub-NayonCodeX-181717?style=for-the-badge&logo=github)](https://github.com/NayonCodeX)
[![Facebook](https://img.shields.io/badge/Facebook-Nayon_Ahamed-1877F2?style=for-the-badge&logo=facebook)](https://www.facebook.com/NayonAhamedOfficial)

*Made with ❤️ in Bangladesh · FingerprintLab v1.0.0 · MIT License*

</div>
