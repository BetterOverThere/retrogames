<div align="center">

# 🎮 Retro Games

Build your own retro game emulator for iPhone just by chatting with Grok Bot, with no jailbreak, no sideloading stores, no JIT, and no code to write.

This repo holds prompts and setup steps only. It has no code, ROMs, BIOS files, keys, firmware, or game art. Only play games you own and back up yourself.

<br>

<a href="https://betteroverthere.com"><img src="assets/website.svg" height="36" alt="Better Over There"></a>&nbsp;
<a href="https://www.youtube.com/@BetterOverThere"><img src="assets/youtube.svg" height="36" alt="YouTube"></a>&nbsp;
<a href="https://x.com/betteroverthere"><img src="assets/x.svg" height="36" alt="X"></a>

<br>

*If software annoys you, build the app you wish existed.*

</div>

---

<br>

## Contents

1. [What you need](#1-what-you-need)
2. [Starter prompt](#2-starter-prompt)
3. [Follow-up prompts](#3-follow-up-prompts)
4. [Mac or cloud Mac](#4-mac-or-cloud-mac)

<br>

---

<br>

## 1. What you need

<br>

| | Item | Why |
| :-: | :--- | :--- |
| 🤖 | **Grok Bot** | Writes, builds, and installs the app for you |
| 🍎 | **Paid Apple Developer account** ($99/yr) | Free accounts expire apps every 7 days and can't use the high-memory entitlements 3D consoles need |
| 💻 | **A Mac with Xcode** *or* a **Grok Build cloud Mac** | Mac installs straight to your phone; a cloud Mac sends builds through TestFlight |
| 💾 | **Your own game backups** | Plus your own PS2 BIOS if you add PS2 |

<br>

---

<br>

## 2. Starter prompt

<br>

Paste this into Grok Bot. Change the consoles or style to suit you.

<br>

```text
Build me a personal native SwiftUI iOS retro gaming emulator app called "Retro Games" for my iPhone.

Core
- No native iOS JIT (no debugger tether or JIT enabler). Use no-JIT interpreter/IR modes with Metal rendering.
- Start with Wii, GameCube, PS2, and PSP using open-source ARM64 cores (Dolphin Cached Interpreter, ARMSX2 Interpreter, PPSSPP IR Interpreter). Keep the architecture clean so I can add consoles later.
- Enable Apple's increased-memory-limit and extended-virtual-addressing entitlements for my paid Apple Developer account.
- Ship empty, with a Files picker and Documents folder import for my own game backups (and BIOS import for PS2).

Layout
- True edge-to-edge full screen: hide the status bar, use the top safe area, and support rotation.
- Clean one-row-per-console library with bold console badges. Tapping a console shows all its games.
- Looping gameplay video behind the menu: tap to dim, double-tap to hide the UI, and an audio-only toggle.

Settings
- One icon-driven screen: Fit / Stretch / Fill, crop black bars, widescreen, 1x-4x resolution, save states, rename games, and custom artwork.
- 60-second gameplay clip recorder (with audio) to use my own clips as menu backgrounds.

Controls
- Small in-game menu button that fades in on touch: 1 tap pauses, 2 taps quit, 3 taps start/stop clip recording.
- Full Bluetooth/MFi controller support: hide touch controls when a controller connects, choose button position vs. label layout, and pick a Wii controller style.

Build and install
- Set up the Xcode project for my paid Apple Developer account, then install straight to my iPhone (Xcode/devicectl) or upload to TestFlight.
```

<br>

---

<br>

## 3. Follow-up prompts

<br>

Once it's on your phone, tweak it in plain English. Most changes take a minute or two.

<br>

**➕ Add a console**
```text
Add [console name] to Retro Games using a no-JIT ARM64 core, with the same row layout, badge style, and Files import.
```

**⚡ Speed up a system**
```text
Add a "Max Speed" preset in Settings for PS2 with safe no-JIT defaults so heavier games stay smooth.
```

**🎨 New icon and theme**
```text
Replace the app icon with a minimalist pixel-art controller and make the library badges pop over dark gameplay backgrounds.
```

**🎮 Controller shortcut**
```text
Map L3 + R3 on my Bluetooth controller to start and stop the 60-second clip recorder.
```

<br>

---

<br>

## 4. Mac or cloud Mac

<br>

| Setup | Installs by | Time per change | Best for |
| :--- | :--- | :--- | :--- |
| 💻 **Mac + Xcode** | USB or Wi-Fi (`devicectl`) | ~1-2 min | Fast tweaking and testing |
| ☁️ **Grok Build cloud Mac** | TestFlight | A few min (Apple processing) | Building from your phone, no Mac |

<br>

---

<br>

<div align="center">

**Built by Better Over There**

*If software annoys you, build the app you wish existed.*

<br>

<a href="https://betteroverthere.com"><img src="assets/website.svg" height="36" alt="Better Over There"></a>&nbsp;
<a href="https://www.youtube.com/@BetterOverThere"><img src="assets/youtube.svg" height="36" alt="YouTube"></a>&nbsp;
<a href="https://x.com/betteroverthere"><img src="assets/x.svg" height="36" alt="X"></a>

<br>

</div>
