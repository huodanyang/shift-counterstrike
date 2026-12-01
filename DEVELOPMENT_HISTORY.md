# Development history / 重大开发改动记录

This retrospective was assembled from the development conversation and surviving local edit/test scripts after the Game Off submission. It is not a reconstruction of old executable releases or a claim that historical Git commits existed. The scripts preserve many actual edits; some rely on earlier source states that are no longer available. Their file timestamps are not release dates. The current playable game is unchanged by this documentation update.

本文件根据开发讨论和本地保留的修改、验证脚本整理。旧版本并非全部保留，因此这里只记录开发过程，不伪造历史提交时间，也不声称能完整运行每一版。

## 01. Core swap-and-counterkill gameplay / 换位反杀核心机制

Established movement, aiming, swapping positions with enemies and using hostile bullets to counterkill. Added limited health, swap cooldown, combo statistics and perfect swaps near incoming bullets. Clarified that every enemy can be swapped: red hunters cause contact damage, while yellow turrets and purple drones attack with bullets.

Evidence: `perfect-test.cjs`, `fairness.py`, `enemy-rule.py`, `combat-clarity.py`.

## 02. Step-by-step interactive teaching / 分步教学

Separated movement, swapping and bullet counterkills into independent steps. Paused after successful operations, simplified text, distinguished desktop mouse aiming from mobile target tapping, and explicitly taught swapping with red hunters. Red floor spikes and purple pulse countdowns became a combined visual demonstration. Scene-specific mechanics were moved to the final teaching step.

Evidence: `strict-lessons.py`, `freeze-tutorial.py`, `short-tutorial.py`, `six-feedback.cjs`, `scene-last-lesson.cjs`.

## 03. Multiple themed environments / 多场景探索

Explored Neon Arena, Frozen Relics, Toy Kingdom and Twilight Garden with distinct scenery and hazards. Added ice that breaks after a countdown, toy springboards and a recycling basket, and a garden snap flower. The toy mechanic evolved into launching enemies into the basket while players land safely nearby. Later, the public game was narrowed to Toy Kingdom to improve consistency and clarity; the other scene code was retained.

Evidence: `scenes.py`, `worlds-rebuild.py`, `thin-ice.py`, `ice-visible.py`, `specials.py`, `basket.py`, `toy-polish.py`, `world-details.py`, `toy-only.cjs`.

## 04. Local co-op experiment and return to solo / 双人实验与回归单人

Prototyped same-computer cooperation, a second character, separate movement/swap input and revival. Target selection with one mouse was confusing, so the public game returned to solo. No online multiplayer server was introduced.

Evidence: `coop.py`, `coop-test.cjs`, `solo-only.py`.

## 05. Bilingual settings, audio and rankings / 中英文、音效与排行榜

Added Chinese/English switching, synthesized music/effects, sound volume and screen-shake toggles. Moved controls to accessible corners. Added device-local run history with score, counterkills and survival time, then changed the leaderboard to open only when requested. Records do not synchronize between devices.

Evidence: `localize.py`, `audio-upgrade.py`, `audio-exit.py`, `top-settings.py`, `leaderboard.py`, `big-scoreboard.py`.

## 06. Mobile packaging and touch controls / 手机移植

Adapted the game for landscape touch play with a left joystick, target tapping and a SWAP button. Packaged the HTML game in Android WebView and a Harmony application wrapper. Adjusted navigation bars, fullscreen display, mobile settings visibility, app name/icon and touch instructions. iPhone players use the browser version; no native iOS package was produced.

Evidence: `android-touch.py`, `android-icon.py`, `app-brand.py`, `immersive.py`, `mobile-settings-visible.py`, `harmony-integrate.py`.

## 07. Readability, character identity and hit feedback / 可读性与战斗反馈

Changed the player from a robot to a distinctive human with green armor, gold shoulders and a large yellow cape. Made turret barrels clearer, simplified background contrast and made bullets stand out. Added red health blocks, damage animation, armor/bandage changes, hit sounds and floating health loss. Stronger counterkill, shield-break, victory and defeat feedback followed; result screens show damage causes and recent hits.

Evidence: `update-characters.py`, `damage-look.py`, `readability-upgrade.cjs`, `hero-and-warmup.cjs`, `strong-feedback.cjs`, `survival-feedback.cjs`.

## 08. Stage objectives and supply rewards / 阶段目标与强化奖励

Introduced explicit stage objectives, core shields and inter-stage reward choices. Added a 25-second introductory practice period. Challenge mode was made direct and continuous, without teaching. Later, route supply stations replaced timed rewards for Toy Kingdom. Rewards focus on survival and mobility rather than only extra score.

Evidence: `encounters.py`, `stage-briefings.cjs`, `combat-polish.cjs`, `timed-reward-check.cjs`, `endless-menu.cjs`.

## 09. From a fixed arena to a scrolling route / 固定竞技场改为路线闯关

First experimented with a larger roaming map, then adopted a winding, walled route. Added camera follow, route arrows, a minimap, line-of-sight checks and wall collision for movement, bullets and swaps. Enemy locations vary between runs. The final core moved to the route endpoint. Desktop screen-to-world aiming was corrected after camera movement caused swap targeting problems.

Evidence: `roaming-toy.cjs`, `route-prototype.cjs`, `random-layout-check.cjs`, `aim-regression-check.cjs`.

## 10. Longer route and endless play / 加长路线与无尽模式

Expanded the toy route to approximately 16,320 centerline units, roughly 2.5 times its earlier length. Removed the 120-second timeout from the finish route and retained elapsed-time records. Added supply stops around 33% and 67% route progress. Added an explicit endless-survival selector; the toy route loops into another lap instead of spawning a final core. The retained legacy fixed-arena code has different rules, but is not exposed in the public scene selector.

Evidence: `long-route.cjs`, `endless-menu.cjs`, `long-route-check.cjs`, `endless-check.cjs`.

## 11. Faster combat and earlier camera follow / 提速与提前跟随

Reduced formal turret firing intervals and increased projectile speed. Increased player speed to 380 units/s in formal play and 270 in teaching. Changed vertical camera thresholds to follow near the center of the screen and increased follow responsiveness, so the player sees the route ahead sooner.

Evidence: `endless-menu.cjs`, `faster-player.cjs`, `camera-early.cjs`.

## 12. Startup freeze fix / 默认场景引起的启动卡死修复

Setting Toy Kingdom as the default exposed an initialization-order error: the first frame attempted to read player coordinates before the player existed. Initialized the menu preview before animation began and added a first-frame regression check. Verified normal teaching and direct challenge movement in the published browser game.

Evidence: `startup-fix.cjs`, `startup-check.cjs`.

## 13. Sustained practice turrets / 试玩持续补充炮台

The 25-second practice now begins with three yellow turrets, replenishes toward four, and replaces defeated or distant enemies. The practice restricts enemies to yellow turrets for focused counterkill learning while retaining its gentler speed and warning settings.

Evidence: `warmup-turrets.cjs`, `warmup-turrets-check.cjs`.

## 14. Prevent unseen projectile damage / 处理屏幕外炮弹伤害

Turrets outside the camera view stop firing. Projectiles now retain their shooter reference and expire when the shooter leaves the view or the projectile crosses the viewport or wall. Added the specific damage reason beneath the health-loss popup. Fixed the active arena to the viewport so page scrolling cannot crop part of combat away.

Evidence: `visible-damage.cjs`, `visible-damage-check.cjs`.

## 15. Repeatable rewards and stronger swap burst / 奖励可重复与换位加速

Both supply stops offer all three choices. Repeated quick swaps reduce cooldown further; vitality adds another maximum-health slot and restores one HP even at full health. Repeated escape rewards now increase movement to 1.5x after the first selection and 2x after the second, for 0.8 seconds after swapping. Switching the highlighted card before confirming does not duplicate health rewards.

Evidence: `repeat-rewards.cjs`, `boost-rewards.cjs`, `boost-rewards-check.cjs`.

## Archive / 脚本归档

`development-history.zip` contains surviving edit and test scripts. These are historical working artifacts, not an ordered migration system. Do not run all scripts against the final source: many replacements expect specific old code, some are non-idempotent, and older tests intentionally reflect superseded behavior. The final `boost-rewards-check.cjs` combines several current regression cases; it expects the original workspace-style `outputs/...` paths.

No private signing keys, account credentials, chat screenshots, reference videos, local SDK settings or generated application caches are included. The archive does not add features to the submitted game or alter its playable build.
