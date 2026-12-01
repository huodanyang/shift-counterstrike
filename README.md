# SHIFT · 移位反击

A solo game for **GitHub Game Off 2026 — SHIFT**.

**Play:** https://huodanyang.itch.io/shift-counterstrike

You do not carry a gun. Swap positions with an enemy and make its own attacks do the work. Traverse the Toy Kingdom, use springboards and hazards, collect upgrades, and break the final core's three shields.

## Controls

- Desktop: WASD to move; aim directly at an enemy with the mouse; Shift, Space, or left click to swap when the target is highlighted.
- Mobile (landscape): left joystick to move, tap an enemy to select it, then press SWAP.
- Pause, return to menu, language, sound and effects controls are available in the interface.

Red hunters hurt on contact. Yellow turrets and purple drones attack with bullets. All three enemy types can be swapped. Red floor hazards are continuously dangerous; purple pulses warn before bursting. Swap enemies into hazards to counterkill.

## Modes

- Finish run: follow the route and destroy the core. There is no time limit. After a core strike locks onto you, swap an enemy into its blast. A successful strike removes one shield; remove all three to win.
- Endless survival: no final core or time limit. In Toy Kingdom, reaching the route's end starts another lap. Survive as long as you can.
- Normal includes interactive teaching. Challenge starts directly with more and faster enemies.
- Two supply stops each offer three choices. Repeated rewards stack: quicker swap cooldown, a 1.5x/2x movement burst for 0.8s after swapping, or +1 maximum HP with 1 HP restored.

## Run locally

Open `index.html` in a modern browser. It includes touch and keyboard controls. `desktop.html` is the desktop-only layout. No npm installation, server, GPT account or API key is required. Graphics are drawn with Canvas; sound is synthesized with Web Audio. Leaderboards are stored locally and are not shared across devices. An internet connection is needed only to load the hosted page.

## Source and Android

The HTML files contain the game logic, styles, procedural graphics and audio code. `android-source.zip` contains the Android WebView wrapper project and embedded HTML. Extract it and open it in Android Studio; use JDK 17+, Android SDK 35 and a compatible Gradle installation. A Gradle wrapper is not included. Build a debug APK with Android Studio or `gradle assembleDebug`. Signing keys, local SDK paths and generated build directories are intentionally excluded.

## Theme interpretation

SHIFT is both the swap key and the central mechanic: shift your position, shift an attack's victim, and shift the balance of combat without firing a weapon.

## Credits and AI disclosure

Game direction, design choices, playtesting and iteration: huodanyang, with feedback from classmates and a teacher. OpenAI ChatGPT/Codex assisted substantially with code, debugging, gameplay ideas, UI text, procedural drawing and synthesized audio implementation. See `AI_DISCLOSURE.md`. No external music or sprite asset downloads are required by the game.

## 中文说明

《移位反击》是一款单人换位反杀游戏，主题为 SHIFT。你可以与红兽、黄色炮台、紫色无人机交换位置，让敌人承受自己的子弹或场地机关。主场景为玩具王国，包含终点闯关与无尽生存。电脑版 WASD 移动、鼠标指向目标、Shift 换位；手机横屏使用摇杆和换位按钮。排行榜仅保存在本机。源码及美术、音效实现主要由 AI 协助编写，作者负责设计决策、试玩反馈与迭代。

## Development history

See [DEVELOPMENT_HISTORY.md](DEVELOPMENT_HISTORY.md) for 15 major development milestones and the surviving edit/test script archive [development-history.zip](development-history.zip). This retrospective was added after submission; it does not fabricate historical commits or replace the playable build.
