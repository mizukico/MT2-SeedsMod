# MT2SeedShare（PC · 怪物火车 2 种子分享）

《怪物火车 2》PC 版的本地开局种子分享 / 导入 mod。只保存与传递**开局数据**（`StartingConditions`：模式、seed、主副氏族、勇者、火种、契约等级、难度档位、开局/重开灵魂、变异、DLC 等）及其环境指纹；**不包含**局内进度、卡组、金币、地图、成绩或账号信息。导入后在本地直接开局，不联网、不注册服务器挑战、不写排行榜。

**1.1.0 起界面、按钮位置与样式、面板内容与样式、沙盒逻辑全部以 iOS 端（b31）为准对齐**：出发菜单的「种子」按钮、终局游戏概况的「分享种子」按钮均改为克隆原生控件，位置算法与 iOS 相同；种子界面使用同一套 760×620 紧凑圆角卡片、同一配色/字号/控件/文案/滚动条；种子局进度沙盒的 Harmony 前缀集合、进度投影与解锁口径与 iOS 完全相同。

- 不触碰 PC/Steam 原生经典种子流程：不替换、不拦截游戏原生的种子生成、种子导入、RNG、新游戏流程或原生种子 UI；经典模式只额外提供「终局游戏概况导出」与「用户主动导入后本地开局」。
- 不含任何联网、商店、云存档、遥测或官方分发逻辑；不包含 BepInEx 本体（仅发布 mod 本体）。

---

## 功能特性

- **导入种子（出发菜单）**：主菜单「出发」面板打开后，右上角出现原生风格小按钮「种子」。点击打开紧凑「导入种子」卡片：
  - 粘贴 `MT2C1.`（经典）/ `MT2S1.`（灵魂）文本码，或从 `.mt2seed` 文件列表读取；自动识别模式与来源；
  - 自动校验（格式、校验和、seed/氏族/勇者/火种/契约/难度档位/灵魂/DLC 结构等），显示游戏环境紧凑摘要（模式、seed、氏族、火种、契约、变异、DLC、开局灵魂等）；
  - 点击「开始对局」后：若当前有进行中的同模式对局需替换，或环境/版本存在差异，会先弹出确认（「确认替换并开始」/「仍要开始（不保证复现）」/「取消」）；若是同一 seed 的当前对局，可选「继续当前对局」「重新开始（覆盖）」「取消」；确认后本地开局。
- **导出种子（终局游戏概况 RunSummary）**：结算界面「生成挑战」按钮右侧出现原生克隆按钮「分享种子」（无论「生成挑战」是否显示都可见）。点击打开「分享种子」卡片：
  - 只读取该局已保存的开局快照生成种子，显示摘要与环境信息；
  - 「复制种子文本」把完整文本码写入剪贴板；「保存 .mt2seed 文件」把格式化 JSON 写入种子目录。
- **种子文件目录**：`<Application.persistentDataPath>/MT2Seeds/`，Windows 典型为 `%USERPROFILE%\AppData\LocalLow\Shiny Shoe\MonsterTrain2\MT2Seeds\`。面板内显示实际目录。
- **本地离线**：导入/导出/校验/开局完全本地完成。

## 与 iOS 端对齐（1.1.0）

| 项目 | iOS b31 基准 | PC 1.1.0 |
|---|---|---|
| 出发菜单入口 | 克隆 `TrainCustomizationOption` 为原生小按钮，放入 0.65 固定缩放的 `SeedOptionSlot`，置于 Depart 面板背景容器右上带（右边距 32 设计单位、Header 下 5.1）；若与顶部选项冲突则移到选项下方，若与主菜单 HUD 按钮重叠则继续下移（最多 8 次），始终限制在面板内 | 相同算法与常量（`MT2SeedEntryInstaller`） |
| 终局导出入口 | 克隆 `Create Challenge Button` 为 `ShareSeedButton`，插在其后一位，常显；清除 demo 锁定徽标 | 相同（另在找不到节点名时用 `RunSummaryDetailsUI.generateChallengeButton` 反射兜底） |
| 界面卡片 | 760×620 紧凑圆角卡片（设计高 1080，`UiScale=clamp(h/1080,0.75,4)`），圆角 26、暗底 `#11161E`、金边 `#B88F54`、标题 36 粗体、副标题 20、正文 22、小字 17 | 同一套 `BuildLayout/DrawPanel/BuildImportContent/BuildExportContent` 与调色板/纹理/字体栈（已含 Windows 字体 Microsoft YaHei / SimHei / Arial） |
| 按钮样式 | 主按钮 `#A86E29`（悬停 `#C78737`、按下 `#7F501B`），次按钮 `#1B2330`（悬停 `#263345`、按下 `#121822`），圆角 16，金/白文字 | 相同纹理与样式 |
| 控件/文案 | 导入：标题「导入种子」、副标题「本地开局 · 自动识别经典 / 灵魂模式」、说明、粘贴框、粘贴/解析并预览/清空、文件列表与刷新、读取按钮、预览摘要、开始对局/返回修改、替换/警告确认区；导出：标题「分享种子」、副标题「只导出开局条件 · 可复制或保存为 .mt2seed」、摘要、复制种子文本/保存 .mt2seed 文件 | 逐项一致（同一份 iOS `MT2IOSSeedOverlay` 源码移植） |
| 滚动 | 触摸友好的主滚动条（命中带 ≥ max(48 设计单位, ceil(132px/uiScale))，视觉滑块 24 宽、最小 56 高）、文件列表独立滚动条、滚轮/拖动/双指滚动 | 保留同一套绘制与命中算法（PC 鼠标滚轮/拖动可用） |
| 关闭 | 右上「关闭」按钮、点击卡片外关闭、Esc（先清输入焦点再关闭）、切屏自动关闭 | 相同 |
| 沙盒 | `MT2SeedSandbox`：run id 持久标记 + 42 个方法名 / 43 个 Harmony 前缀（`SaveManager` 36 个 void 名共 37 个方法 + 4 个 bool 方法 + `AchievementManager` 2 个方法），普通局完全放行 | 同一份 iOS `MT2SeedSandbox` 源码（纯反射安装，幂等）；PC 实测 `SaveManager`/`AchievementManager` 43 个目标方法全部存在（missing=0） |
| 种子 / 沙盒标记路径 | iOS `Documents/files/MT2Seeds`、`Documents/files/MT2SeedShare-sandbox-runids.txt` | PC `<persistentDataPath>/MT2Seeds`、`<persistentDataPath>/MT2SeedShare-sandbox-runids.txt` |

> 平台差异只有输入模态与存储根路径：PC 使用 `CoreInput` 驱动隔离（鼠标/键盘/手柄惰性驱动）+ `EventSystem` 导航冻结 + 半透明 UGUI 阻挡层（沿用 1.0.11/W2925 已验证实现）；iOS 使用触屏 claim / primary-pointer gate。两者对外表现一致：面板打开期间下层界面不响应输入，关闭后 2 帧宽限恢复。

## 安装

**前置依赖**：BepInEx **5.4.23.5 x64**（或同系列 5.4.x）。本包**不包含** BepInEx（无 `winhttp.dll`、`doorstop_config.ini`、`BepInEx/core` 等），`manifest.json` 的 `dependencies` 为空，请自行安装 BepInEx 后再安装本 mod。

- **Thunderstore Mod Manager / r2modman**：在 Monster Train 2 社区搜索 `MT2SeedShare` 安装；若管理器未自动装 BepInEx，请先把 `BepInEx-BepInExPack` 加入同一配置档案。从管理器启动游戏。
- **手动安装**：先确认游戏根目录（`MonsterTrain2.exe` 所在目录）已安装 BepInEx 5.4.23.5 x64；把本仓库的 `plugins/MT2SeedShare/` 整个目录复制到 `BepInEx/plugins/` 下，最终为 `BepInEx/plugins/MT2SeedShare/MT2SeedShare.dll`。无需改动游戏本体或任何原生文件。
- **卸载**：删除 `BepInEx/plugins/MT2SeedShare/` 即可。

## 使用

见 [使用.md](使用.md)。要点：主菜单「出发」面板右上「种子」→ 粘贴文本码或读取 `.mt2seed` → 解析并预览 → 开始对局（必要时确认替换）；终局「游戏概况」→「分享种子」（生成挑战右侧）→ 复制文本或保存文件。

## 与 iOS 种子互通

- **文本码格式完全一致**：`MT2C1.<base64url(UTF-8 JSON)>.<16 位 SHA-256 前缀>`（经典）与 `MT2S1....`（灵魂）；直接复制粘贴即可互相导入。
- **`.mt2seed` 文件**：同一份格式化 JSON 封装，手动复制到另一端种子目录即可（iOS 为 `Documents/files/MT2Seeds/`）。
- **未加 `platform` 字段**：封装字段与 iOS 一致（`format/formatVersion/mode/runType/seed/conditions/gameVersion/gameBuild/gameCommit/portBuild/unityVersion/catalogVersion/unlockedSoulCount/unlockedSoulHash/unlockedSoulIds/modFingerprint/mods/source/checksum`），多字段会破坏 iOS 的完整性校验，因此平台差异只体现在 `portBuild/unityVersion`。
- **环境指纹**：`portBuild` 为 `pc-1.0.0`；`unityVersion` 取实际 Unity 版本（PC 正式版通常为 `2022.3.62f2`，iOS 端为 iOS 构建所用版本）；`mods` 为 BepInEx 已加载插件的 `guid@version` 列表（排除本插件自身），无其他插件时为空，与 iOS 无 mod 环境一致。两端 `gameBuild`/`gameCommit` 相同时端口/Unity 版本差异只作为提醒并要求确认，不会硬拒绝。
- **校验口径一致**：负 seed、未解析的随机氏族/火种/灵魂、主副氏族相同、勇者索引非法、灵魂种子含契约、经典种子含难度档位或灵魂字段、开局灵魂超过 3 个、spChallengeId、新手流程标记、未知 DLC、缺少必需 DLC、损坏/校验和不符等均拒绝；Daily/Endless/未提交的编辑页等不支持的来源对局不导出。**不使用本机账号解锁状态拒绝导出或导入**（1.0.13/W2927 口径）：导出只编码已保存的开局快照，导入只做结构与资源存在性检查；灵魂种子的开局灵魂解锁状态在导入时做源侧投影，不改写本机账号解锁。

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
- 已知限制：绕过 `CoreInput`/`EventSystem` 直接读取 `UnityEngine.Input` 的代码不在隔离范围（与 1.0.13 相同）；PC 中文输入依赖系统 IME 与 Unity IMGUI `TextField`，在极端输入法下可能出现候选框位置偏差，但不影响粘贴/读取文件。

## 版本

当前版本 **1.1.0**。历史与变更见 [更新.md](更新.md)。

## 错误反馈

请在仓库 Issues 提交：mod 版本、游戏版本（`gameBuild`/`commit`）、其他已加载 mod（`guid@version`）、复现步骤、实际/预期结果，以及 `BepInEx/LogOutput.log` 与 `<persistentDataPath>/MT2SeedShare.log` 相关行（日志含 `[seedshare]` 前缀）。本 mod 不上传任何日志或数据。

## 许可与致谢

本 mod 为离线单机本地工具；种子文本格式与 iOS 移植端保持一致，界面配色/布局/文案与 iOS 端同源实现。
