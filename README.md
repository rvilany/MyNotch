# MyNotch ⌚️🎵

**A Dynamic Island for your Mac's notch.** Turns the notch (or a floating pill on
external displays) into a live music player, with AirPods & charging pop-ups —
inspired by the iPhone's Dynamic Island.

> Made by **rvilany** ♥ · Version **1.0**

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
