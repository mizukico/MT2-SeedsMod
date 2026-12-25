# MT2SeedShare（PC · 怪物火车 2 种子分享）

《怪物火车 2》PC 版的本地开局种子分享 / 导入 mod。只保存与传递**开局数据**（`StartingConditions`：模式、seed、主副氏族、勇者、火种、契约等级、难度档位、开局/重开灵魂、变异、DLC 等）及其环境指纹；**不包含**局内进度、卡组、金币、地图、成绩或账号信息。导入后在本地直接开局，不联网、不注册服务器挑战、不写排行榜。

**1.1.0 起界面、按钮位置与样式、面板内容与样式、沙盒逻辑全部以 iOS 端（b31）为准对齐**：出发菜单的「种子」按钮、终局游戏概况的「分享种子」按钮均改为克隆原生控件，位置算法与 iOS 相同；种子界面使用同一套 760×620 紧凑圆角卡片、同一配色/字号/控件/文案/滚动条；种子局进度沙盒的 Harmony 前缀集合、进度投影与解锁口径与 iOS 完全相同。

**1.1.1 修复**：BepInEx 开启 `HideManagerGameObject` 时，出发菜单「种子」与结算「分享种子」点击后不出界面（日志 `entry-open-fail reason=no-overlay`）。面板查找改为优先使用 `Awake` 登记的静态实例，并加可检索隐藏对象的兜底；界面与功能本身与 1.1.0 相同。

**1.1.3 修复**：经典结算页「分享种子」曾被原生「生成挑战」抢走点击而弹出系统挑战/种子生成（克隆按钮与原生按钮共用 inputType，原生输入分发先命中它）——现在先拦截种子按钮并打开种子面板、跳过原生分发；灵魂模式用随机灵魂开局时，「重开灵魂」里的 `random` 占位会按槽位固定为本局实际解析出的开局灵魂，种子完整确定（不丢弃、无随机项）；随机氏族/随机火种在开局时已由游戏解析为实际 ID 写回，同样正常导出。

- 不触碰 PC/Steam 原生种子流程：不替换、不拦截游戏原生的种子生成、种子导入、RNG、新游戏流程或原生种子 UI；经典模式只额外提供「终局游戏概况导出」与「用户主动导入后本地开局」。
- 不含任何联网、商店、云存档、遥测或官方分发逻辑；不包含 BepInEx 本体（仅发布 mod 本体，BepInEx 由 Thunderstore 依赖或自行安装）。

---

## 功能特性

- **导入种子（出发菜单）**：主菜单「出发」面板打开后，右上角出现原生风格小按钮「种子」。点击打开紧凑「导入种子」卡片：
  - 粘贴 `MT2C1.`（经典）/ `MT2S1.`（灵魂）文本码，或从 `.mt2seed` 文件列表读取；自动识别模式与来源；
  - 自动校验（格式、校验和、seed/氏族/勇者/火种/契约/难度档位/灵魂/DLC 结构等），显示游戏环境紧凑摘要；如有环境/版本差异给出黄色警告；
  - 点击「开始对局」后：若当前有进行中的同模式对局需替换，或环境/版本存在差异，会先弹出确认（「确认替换并开始」/「仍要开始（不保证复现）」/「取消」）；若是同一 seed 的当前对局，可选「继续当前对局」「重新开始（覆盖）」「取消」；确认后本地开局。
- **导出种子（终局游戏概况 RunSummary）**：结算界面「生成挑战」按钮右侧出现原生克隆按钮「分享种子」（无论「生成挑战」是否显示都可见）。点击打开「分享种子」卡片：
  - 只读取该局已保存的开局快照生成种子，显示摘要与环境信息；
  - 「复制种子文本」把完整文本码写入剪贴板；「保存 .mt2seed 文件」把格式化 JSON 写入种子目录。
- **种子文件目录**：`<Application.persistentDataPath>/MT2Seeds/`，Windows 典型为 `%USERPROFILE%\AppData\LocalLow\Shiny Shoe\MonsterTrain2\MT2Seeds\`。面板内显示实际目录。
- **本地离线**：导入/导出/校验/开局完全本地完成。

## 界面与原生入口（对齐 iOS b31）

| 项目 | 实现 |
|---|---|
| 出发菜单入口 | 克隆 `TrainCustomizationOption` 为原生小按钮，放入 0.65 固定缩放的 `SeedOptionSlot`，置于 Depart 面板背景容器右上带（右边距 32 设计单位、Header 下 5.1）；与顶部选项冲突时下移，与主菜单 HUD 按钮重叠时继续避让（最多 8 次），始终限制在面板内 |
| 终局导出入口 | 克隆 `Create Challenge Button` 为 `ShareSeedButton`，置于其右侧同一 GridLayout，常显并清除 demo 锁定徽标；找不到节点名时用 `RunSummaryDetailsUI.generateChallengeButton` 反射兜底 |
| 界面卡片 | 760×620 紧凑圆角卡片（设计高 1080、`UiScale=clamp(h/1080,0.75,4)`）、圆角 26、暗底 `#11161E`、金边 `#B88F54`、标题 36 粗体、副标题 20、正文 22、小字 17；导入/导出两页控件、摘要、状态条、确认分支与 iOS 逐字一致 |
| 按钮样式 | 主按钮 `#A86E29`（悬停 `#C78737`/按下 `#7F501B`）、次按钮 `#1B2330`（悬停 `#263345`/按下 `#121822`），圆角 16，金/白文字；含自绘纹理、摘要框、信息/警告/错误条、自绘滚动条 |
| 关闭 | 右上「关闭」按钮、点击卡片外关闭、Esc（先清输入焦点再关闭）、切屏自动关闭 |
| 输入隔离 | 面板打开期间冻结下层输入：raw `CoreInput` 鼠标/键盘/手柄惰性驱动替换、`EventSystem` 导航关闭并清除选中、全屏半透明 UGUI 阻挡层；关闭后 2 帧宽限恢复；无法隔离时拒绝打开（fail-closed）并写日志 |

## 安装

**前置依赖**：BepInEx 5.4.x x64。本包**只含 mod 本体**（`plugins/MT2SeedShare/MT2SeedShare.dll`），不含 `winhttp.dll`、`doorstop_config.ini`、`BepInEx/core` 等 BepInEx 运行时文件；安装包内 `manifest.json` 已声明 Thunderstore 依赖 `BepInEx-BepInExPack-5.4.2305`，使用模组管理器时会自动装好。

- **Thunderstore Mod Manager / r2modman**：在 Monster Train 2 社区搜索 `MT2SeedShare` 安装（管理器会自动安装 BepInEx 依赖并放入正确配置档案），从管理器启动游戏。
- **手动安装**：先确认游戏根目录（`MonsterTrain2.exe` 所在目录）已安装 BepInEx 5.4.x x64；把包内 `plugins/MT2SeedShare/` 整个目录复制到 `BepInEx/plugins/` 下，最终为 `BepInEx/plugins/MT2SeedShare/MT2SeedShare.dll`。无需改动游戏本体或任何原生文件。
- **卸载**：删除 `BepInEx/plugins/MT2SeedShare/` 即可。

## 使用

1. **导入**：主菜单 →「出发」（Depart 对话框）→ 右上角「种子」→ 在「导入种子」卡片粘贴 `MT2C1.`/`MT2S1.` 文本码（点「粘贴」读剪贴板）或从 `.mt2seed` 文件列表点「读取」→「解析并预览」→ 查看摘要与警告 →「开始对局」→ 按需在确认框中选择继续/重开/替换/仍要开始。
2. **导出**：完成一局进入终局「游戏概况」（或从历史记录打开该局概况）→ 底部「生成挑战」右侧「分享种子」→ 查看摘要 →「复制种子文本」或「保存 .mt2seed 文件」→「关闭」。
3. 种子文件默认存于 `%USERPROFILE%\AppData\LocalLow\Shiny Shoe\MonsterTrain2\MT2Seeds\`；详细界面步骤见包内 `使用.md`。

## 与 iOS 种子互通

- **文本码格式完全一致**：`MT2C1.<base64url(UTF-8 JSON)>.<16 位 SHA-256 前缀>`（经典）与 `MT2S1....`（灵魂）；直接复制粘贴即可互相导入。
- **`.mt2seed` 文件**：同一份格式化 JSON 封装，复制到另一端种子目录即可（iOS 为 `Documents/files/MT2Seeds/`）。
- **未加 `platform` 字段**：封装字段与 iOS 一致（`format/formatVersion/mode/runType/seed/conditions/gameVersion/gameBuild/gameCommit/portBuild/unityVersion/catalogVersion/unlockedSoulCount/unlockedSoulHash/unlockedSoulIds/modFingerprint/mods/source/checksum`）；多字段会破坏 iOS 的完整性校验，因此平台差异只体现在 `portBuild/unityVersion`。
- **环境指纹**：`portBuild` 为 `pc-1.0.0`；`unityVersion` 取实际 Unity 版本（PC 正式版通常为 `2022.3.62f2`）；`mods` 为 BepInEx 已加载插件的 `guid@version` 列表（排除本插件自身），无其他插件时为空，与 iOS 无 mod 环境一致。两端 `gameBuild`/`gameCommit` 相同时端口/Unity 版本差异只作为提醒并要求确认，不会硬拒绝。
- **校验口径一致**：负 seed、未解析的随机氏族/火种/灵魂、主副氏族相同、勇者索引非法、灵魂种子含契约、经典种子含难度档位或灵魂字段、开局灵魂超过 3 个、spChallengeId、新手流程标记、未知 DLC、缺少必需 DLC、损坏/校验和不符等均拒绝；Daily/Endless/未提交的编辑页等不支持的来源对局不导出。**不使用本机账号解锁状态拒绝导出或导入**：导出只编码已保存的开局快照，导入只做结构与资源存在性检查；灵魂种子的开局灵魂解锁状态在导入时做源侧解锁投影（临时替换内存中的解锁列表，导入后 `finally` 恢复，不写账号存档）。

## 种子局进度沙盒

导入种子开局后，`Launch` 会把当前 run id 写入 `<persistentDataPath>/MT2SeedShare-sandbox-runids.txt` 并持久保存（进程重启/继续同一 run id 仍被识别）。该 run id 进行期间，Harmony 前缀拦截以下持久化/进度入口，使其不写账号进度、不触发解锁与成就：

- `SaveManager`（36 个方法名 / 37 个方法）：`AddXPToClass, RollCharacterDialogue（2 个重载）, TrackRunResults, TrackClassVictory, TrackClassDefeat, UpdateLifetimeRunStats, UpdateUnlockedMasteryCriteria, CheckForNewUnlocks, IncrementTrackedValueForUnlocks, IncrementTrackedValueDebuffsApplied, IncrementTrackedValueBuffsApplied, IncrementTrackedValueUnitDeath, IncrementTrackedValueDamageDone, IncrementTrackedValueBattleFinished, IncrementRunStat, IncrementRunTypeStat, SetRunStat, SetLastStatHighlight, MarkEndlessRewardAsObtained, MarkOneTimeMessageComplete, SetStoryChoiceSeen, SetFtueScenarioSeenIfAdvanced, SetStoryState, UnlockMasteryFrameType, SetActiveMasteryFrameType, AddPendingUnlock, MarkChampionUpgradeDiscovered, MarkCardDiscovered, MarkRelicDiscovered, AddRecentSharecode, SetClassSelectState, SetCustomChallengesLastSeen, SetDailyChallengeLastSeen, SetDLCEnabled, StartSavingMetagame, SaveMetagameImpl_`；
- `SaveManager`（4 个 bool 方法）：`AllowXpGain, UnlockSoul, UnlockPyreHeart, UnlockRoomCosmetic`；
- `AchievementManager`（2 个方法）：`InnerTriggerAchievementById, InnerTriggerWinRunActivityComplete`。

普通（非种子）对局与其余进度路径完全不受影响。该安装为幂等纯反射实现（运行时加载已存在的 `0Harmony`），不会修改游戏 DLL 或存档文件格式。

## 输入隔离与边界

- 面板打开期间冻结：raw `CoreInput` 鼠标/键盘/手柄驱动槽替换为惰性驱动（原驱动 `enabled=false` 并清零按钮/轴/滚轮状态）、`EventSystem.sendNavigationEvents=false` 并清除选中、全屏 UGUI 阻挡层（`Canvas` 排序取当前活动游戏 Canvas `sortingOrder+100`，`cullTransparentMesh=false`，alpha 0.004）；关闭后 2 帧宽限恢复，切屏/销毁时立即恢复；找不到 `CoreInput` 或对应驱动时拒绝打开（fail-closed）并写日志。
- IMGUI 面板自身的按钮、文本输入、滚轮/拖动与 Esc 关闭不受隔离影响。
- 不使用 Harmony 修改 `CoreInput*`/`InputManager`/原生种子/原生开局流程；入口与结算按钮均通过 Harmony 后置钩子调用安装器克隆原生控件（不改游戏文件、不编辑场景资源）。
- 已知限制：绕过 `CoreInput`/`EventSystem` 直接读取 `UnityEngine.Input` 的代码不在隔离范围；PC 中文输入依赖系统 IME 与 Unity IMGUI `TextField`，在极端输入法下可能出现候选框位置偏差，但不影响粘贴/读取文件。

## 版本

当前版本 **1.1.3**。历史与变更见 `CHANGELOG.md`（即 `更新.md`）。

## 错误反馈

请在仓库 Issues 提交：<https://github.com/mizukico/MT2-SeedsMod/issues>。请附 mod 版本、游戏版本（`gameBuild`/`commit`）、其他已加载 mod（`guid@version`）、复现步骤、实际/预期结果，以及 `BepInEx/LogOutput.log` 与 `<persistentDataPath>/MT2SeedShare.log` 相关行（日志含 `[seedshare]` 前缀）。本 mod 不上传任何日志或数据。

## 许可与致谢

本 mod 为离线单机本地工具；种子文本格式与 iOS 移植端保持一致，界面配色/布局/文案与 iOS 端同源实现。

---

# MT2SeedShare (PC · Monster Train 2 seed sharing) — English

A local opening-seed sharing / import mod for **Monster Train 2** on PC. It stores and transfers only **starting conditions** (`StartingConditions`: mode, seed, main/sub clan, champion, pyre, covenant level, difficulty tier, starting/reset souls, mutators, DLC, etc.) together with an environment fingerprint. It contains **no** in-run progress, deck, gold, map, score or account information. Importing starts a local run; no network, no server challenge registration, no leaderboard.

**Since 1.1.0 the UI, button positions and styles, panel content and styles, and sandbox logic are all aligned with the iOS build (b31)**: the "Seed" button in the Depart menu and the "Share Seed" button on the run summary are clones of native controls using the same placement algorithm as iOS; the seed panel uses the same compact 760×620 rounded card, palette, font sizes, widgets, copy and scrollbars; the seed-run progression sandbox uses the same Harmony prefix set and projection rules as iOS.

- It does not touch the native PC/Steam seed flow: it never replaces or intercepts native seed generation, native seed import, RNG, new-game flow or native seed UI. Classic mode only adds "export from the run summary" and "user-initiated local start after import".
- No network, shop, cloud save, telemetry or official distribution logic; BepInEx itself is not bundled (only the mod is published; BepInEx comes from the Thunderstore dependency or your own install).

## Features

- **Import seed (Depart menu)**: open the main menu's **Depart** dialog and a native-style compact **Seed** button appears in the upper-right of the panel. Click it to open the compact **Import Seed** card:
  - Paste an `MT2C1.` (classic) / `MT2S1.` (soul) text code, or pick a `.mt2seed` file from the list. The mode and source are detected automatically.
  - Validation covers format, checksum, seed, clans, champions, pyre, covenant, difficulty tier, souls, DLC structure, etc. A compact environment summary is shown; environment/version differences produce a yellow warning.
  - Click **Start Run**: if a same-mode run is already in progress and must be replaced, or the environment/version differs, a confirmation dialog appears first (**Confirm replace and start** / **Start anyway (not guaranteed)** / **Cancel**). If the current run is the same seed, you can **Continue current run**, **Restart (overwrite)** or **Cancel**. After confirmation the run starts locally.
- **Export seed (RunSummary)**: on the end-of-run summary, a native-clone **Share Seed** button appears immediately to the right of the **Create Challenge** button and is always visible (even when Create Challenge is hidden). Click it to open the **Share Seed** card:
  - Reads only the saved starting snapshot of that run and shows its summary and environment info.
  - **Copy seed text** copies the complete text code to the clipboard; **Save .mt2seed file** writes the formatted JSON into the seed folder.
- **Seed folder**: `<Application.persistentDataPath>/MT2Seeds/` — typically `%USERPROFILE%\AppData\LocalLow\Shiny Shoe\MonsterTrain2\MT2Seeds\` on Windows. The actual path is shown in the panel.
- **Fully offline**: import, export, validation and starting a run are all local.

## Native entry points and UI (aligned with iOS b31)

| Item | Implementation |
|---|---|
| Depart menu entry | Clones `TrainCustomizationOption` into a native small button inside a 0.65-scaled `SeedOptionSlot`, placed in the upper-right band of the Depart panel background container (32 design units from the right, 5.1 below the Header). It moves below the options on conflict and keeps dodging main-menu HUD buttons (up to 8 times), always clamped inside the panel |
| Run summary export entry | Clones `Create Challenge Button` as `ShareSeedButton`, placed right next to it in the same GridLayout, always visible with the demo lock badge cleared; falls back to `RunSummaryDetailsUI.generateChallengeButton` via reflection if the node name is not found |
| Panel card | 760×620 compact rounded card (design height 1080, `UiScale=clamp(h/1080,0.75,4)`), radius 26, dark base `#11161E`, gold edge `#B88F54`, title 36 bold, subtitle 20, body 22, small 17; import/export pages, widgets, summaries, status bars and confirmation branches match iOS word for word |
| Buttons | Primary `#A86E29` (hover `#C78737` / pressed `#7F501B`), secondary `#1B2330` (hover `#263345` / pressed `#121822`), radius 16, gold/white text; self-drawn textures, summary box, info/warning/error bars, custom scrollbars |
| Closing | Top-right **Close**, click outside the card, Esc (clears input focus first), and automatic close on screen change |
| Input isolation | While the panel is open, lower layers are frozen: raw `CoreInput` mouse/keyboard/gamepad slots are swapped for inert drivers, `EventSystem` navigation is disabled and selection cleared, and a full-screen translucent UGUI blocker is shown. A 2-frame grace period restores input on close; if isolation cannot be established the panel refuses to open (fail-closed) and logs why |

## Installation

**Dependency**: BepInEx 5.4.x x64. This package contains **only the mod** (`plugins/MT2SeedShare/MT2SeedShare.dll`); it does not bundle `winhttp.dll`, `doorstop_config.ini`, `BepInEx/core` or other BepInEx runtime files. Its `manifest.json` declares the Thunderstore dependency `BepInEx-BepInExPack-5.4.2305`, which mod managers install automatically.

- **Thunderstore Mod Manager / r2modman**: search for `MT2SeedShare` in the Monster Train 2 community and install it (the manager installs the BepInEx dependency into the same profile). Launch the game from the manager.
- **Manual install**: make sure BepInEx 5.4.x x64 is installed in the game root (next to `MonsterTrain2.exe`); copy the `plugins/MT2SeedShare/` folder from this package into `BepInEx/plugins/` so that the DLL ends up at `BepInEx/plugins/MT2SeedShare/MT2SeedShare.dll`. No game files need to be modified.
- **Uninstall**: delete `BepInEx/plugins/MT2SeedShare/`.

## Usage

1. **Import**: Main menu → **Depart** → **Seed** (upper-right of the Depart dialog) → in the Import Seed card, paste an `MT2C1.`/`MT2S1.` text code (the Paste button reads the clipboard) or pick a `.mt2seed` file from the list and click Read → **Parse and preview** → review the summary and warnings → **Start Run** → choose Continue / Restart / Replace / Start anyway in any confirmation dialog.
2. **Export**: finish a run and open the run summary (or open that run's summary from run history) → **Share Seed** to the right of **Create Challenge** → review the summary → **Copy seed text** or **Save .mt2seed file** → Close.
3. Seed files are stored in `%USERPROFILE%\AppData\LocalLow\Shiny Shoe\MonsterTrain2\MT2Seeds\`. See `使用.md` inside the package for the full UI walkthrough.

## Cross-platform with iOS

- **Identical text code format**: `MT2C1.<base64url(UTF-8 JSON)>.<16-hex SHA-256 prefix>` (classic) and `MT2S1....` (soul). Copy and paste between PC and iOS directly.
- **`.mt2seed` files**: the same formatted JSON envelope; copy them into the other side's seed folder (on iOS: `Documents/files/MT2Seeds/`).
- **No `platform` field**: the envelope fields match iOS (`format/formatVersion/mode/runType/seed/conditions/gameVersion/gameBuild/gameCommit/portBuild/unityVersion/catalogVersion/unlockedSoulCount/unlockedSoulHash/unlockedSoulIds/modFingerprint/mods/source/checksum`); adding fields would break the iOS integrity check, so the platform difference only shows in `portBuild/unityVersion`.
- **Environment fingerprint**: `portBuild` is `pc-1.0.0`; `unityVersion` is the actual Unity version (PC release is usually `2022.3.62f2`); `mods` lists loaded BepInEx plugins as `guid@version` (excluding this plugin), empty when no other plugins are loaded — matching an unmodded iOS environment. When both sides share `gameBuild`/`gameCommit`, port/Unity version differences only produce a warning and require confirmation, never a hard rejection.
- **Same validation rules**: negative seeds, unresolved random clans/pyres/souls, identical main/sub clan, invalid champion index, covenant in a soul seed, difficulty tier or soul fields in a classic seed, more than 3 starting souls, spChallengeId, FTUE flags, unknown DLC, missing required DLC, corrupt data or checksum mismatch are rejected. Daily/Endless/uncommitted editor runs are not exportable. **Local account unlock state never blocks export or import**: export only encodes the saved starting snapshot; import checks structure and content existence; starting-soul unlocks for soul seeds are projected on the source side during import by temporarily replacing the in-memory unlock list and restoring it in `finally` — the account save is never written.

## Seed-run progression sandbox

When a run is started from an imported seed, `Launch` writes the run id to `<persistentDataPath>/MT2SeedShare-sandbox-runids.txt` (persisted across restarts; resuming the same run id is still recognized). While that run id is active, Harmony prefixes intercept the following persistence/progression entry points so they do not write account progress or trigger unlocks and achievements:

- `SaveManager` (36 method names / 37 methods): `AddXPToClass, RollCharacterDialogue (2 overloads), TrackRunResults, TrackClassVictory, TrackClassDefeat, UpdateLifetimeRunStats, UpdateUnlockedMasteryCriteria, CheckForNewUnlocks, IncrementTrackedValueForUnlocks, IncrementTrackedValueDebuffsApplied, IncrementTrackedValueBuffsApplied, IncrementTrackedValueUnitDeath, IncrementTrackedValueDamageDone, IncrementTrackedValueBattleFinished, IncrementRunStat, IncrementRunTypeStat, SetRunStat, SetLastStatHighlight, MarkEndlessRewardAsObtained, MarkOneTimeMessageComplete, SetStoryChoiceSeen, SetFtueScenarioSeenIfAdvanced, SetStoryState, UnlockMasteryFrameType, SetActiveMasteryFrameType, AddPendingUnlock, MarkChampionUpgradeDiscovered, MarkCardDiscovered, MarkRelicDiscovered, AddRecentSharecode, SetClassSelectState, SetCustomChallengesLastSeen, SetDailyChallengeLastSeen, SetDLCEnabled, StartSavingMetagame, SaveMetagameImpl_`;
- `SaveManager` (4 bool methods): `AllowXpGain, UnlockSoul, UnlockPyreHeart, UnlockRoomCosmetic`;
- `AchievementManager` (2 methods): `InnerTriggerAchievementById, InnerTriggerWinRunActivityComplete`.

Normal (non-seed) runs and all other progression paths are unaffected. The install is idempotent pure reflection (uses the existing `0Harmony` at runtime) and never modifies game DLLs or save-file formats.

## Input isolation and boundaries

- While the panel is open: raw `CoreInput` mouse/keyboard/gamepad driver slots are swapped for inert drivers (original drivers disabled and button/axis/wheel state zeroed), `EventSystem.sendNavigationEvents=false` with selection cleared, and a full-screen UGUI blocker is created (Canvas sortingOrder = highest active game Canvas + 100, `cullTransparentMesh=false`, alpha 0.004). A 2-frame grace period restores input on close; switching screens or destroying the panel restores immediately. If `CoreInput` or a driver cannot be found, the panel refuses to open (fail-closed) and logs it.
- IMGUI controls of the panel itself (buttons, text input, wheel/drag, Esc) are unaffected by the isolation.
- No Harmony patches modify `CoreInput*`/`InputManager`/native seeding/native run-start flow; entry buttons are installed via Harmony postfix hooks that clone native controls (no game files or scene assets edited).
- Known limits: code that bypasses `CoreInput`/`EventSystem` and reads `UnityEngine.Input` directly is outside the isolation; Chinese input depends on the system IME and Unity IMGUI `TextField` — exotic IMEs may misplace the candidate window, but paste and file reading still work.

## Version

Current version **1.1.3**. See `CHANGELOG.md` for history.

## Feedback

Please open an issue at <https://github.com/mizukico/MT2-SeedsMod/issues> with the mod version, game build/commit, other loaded mods (`guid@version`), reproduction steps, expected/actual result, and relevant lines from `BepInEx/LogOutput.log` and `<persistentDataPath>/MT2SeedShare.log` (lines are prefixed with `[seedshare]`). This mod uploads no logs or data.

## License and credits

An offline single-player local tool. The seed text format matches the iOS port, and the panel palette/layout/copy come from the same implementation as iOS.
