# MyNotch ⌚️🎵

**A Dynamic Island for your Mac's notch.** Turns the notch (or a floating pill on
external displays) into a live music player, with AirPods & charging pop-ups —
inspired by the iPhone's Dynamic Island.

> Made by **rvilany** ♥ · Version **1.0**

<p align="center">
<a href="../../releases/latest"><img src="https://img.shields.io/badge/Download%20for%20macOS-111111?style=for-the-badge&logo=apple&logoColor=white" alt="Download for macOS"/></a>
&nbsp;
<a href="https://github.com/rvilany/MyNotch-Windows/releases/latest/download/MyNotch-Windows-Portable-x64.exe"><img src="https://img.shields.io/badge/Download%20for%20Windows-2a7bff?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows"/></a>
</p>

---

## 🆕 What's new
- **MyNotch is now on Windows!** 🎉 A full Windows version with the same vibe —
  now-playing music, hover-to-expand player, live lyrics, and calendar / battery /
  recently-played widgets. On Windows laptops (no notch) you pick **Notch Island**
  or **Dynamic Island** on first launch, switchable in Settings.
  → **[Get MyNotch for Windows](https://github.com/rvilany/MyNotch-Windows)**

---

## ✨ What it does
- 🎵 **Now playing at the notch** — album art, title, and controls for whatever's
  playing (Music, Spotify, browser, anything).
- 🖱️ **Rest your mouse on the notch** → it smoothly opens into a full player with
  a seek bar and ⏮ ▶ ⏭ controls.
- 🎧 **Live pop-ups** — AirPods/headphones connecting, battery, charging.
- 📅 Optional **calendar** widget, ⚙️ **settings**, and a compact mini-player.
- 🖥️ Works on the **built-in notch** *and* as a floating island on **external monitors**.

---

## ⬇️ Install (please read — it's a free hobby app, not from the App Store)

1. Download **`MyNotch.zip`** from the [**Releases**](../../releases) page and unzip it.
2. Drag **MyNotch.app** into your **Applications** folder.
3. **First launch:** RIGHT-CLICK MyNotch.app → **Open** → click **Open** in the popup.
   *(Don't double-click the first time — macOS blocks unknown apps until you do this once.)*
   - If it says *“damaged”*, run this in Terminal, then right-click → Open again:
     ```
     xattr -cr /Applications/MyNotch.app
     ```
4. It lives in your **menu bar** (the `◖◗` icon). Rest your mouse on the notch to use it.

### For the music info to work (one-time)
MyNotch reads “now playing” through Apple's built-in tools. If songs don't show up,
install Apple's Command Line Tools (free):
```
xcode-select --install
```
…then quit & reopen MyNotch.

---

## ⚙️ Tips
- Click the **`◖◗` menu-bar icon** → **Settings…** (or the **gear** when it's open) to
  toggle the calendar, battery, source logo, etc.
- **Launch at Login** is in the same menu.

---

## 📦 Version
**1.0** — first public release.

## 📝 License
© 2026 **rvilany**. All Rights Reserved. You may download and use MyNotch for free,
but you may **not** sell, copy, redistribute, modify, or reverse-engineer it.
See [LICENSE.txt](LICENSE.txt).
