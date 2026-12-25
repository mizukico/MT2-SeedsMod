# 更新记录

## 1.1.3（2026-12-25）— 修复经典结算被原生「生成挑战」抢点击；随机灵魂开局完整写入种子

- 经典模式结算页点「分享种子」却弹出系统「是否使用当前游戏生成可分享的挑战？」：克隆的 `ShareSeedButton` 与原生 `Create Challenge Button` 共用同一 `inputType`，游戏 `RunSummaryScreen.ApplyScreenInput` 先判原生 `createChallengeButton.TryTrigger` 且只比对映射、不比对实际点击对象，于是经典局里处于激活状态的原生按钮先把点击吃掉（灵魂局该按钮隐藏，所以不触发）。现插件用 Harmony 前置钩子先行拦截：`RunSummaryScreen.ApplyScreenInput`（先 `TryTriggerSummary` 后 `RequestOpen(1)`、跳过原生分发）与 `StartRunOptionsDialog.TryTriggerButtons`（先 `TryTriggerStartRun` 后 `RequestOpen(0)`），与 iOS 源码补丁同逻辑；克隆按钮同时清除从模板复制来的 `onClick` 监听。PC 原生「生成挑战」原有行为不变，只是不会再抢种子按钮的点击。
- 灵魂模式随机灵魂开局：游戏在 `SaveManager.LoadSoulsFromStartingConditions` 把已解析的开局灵魂写回 `Souls`，但把 `random` 占位原样留在 `QuickRestartSouls`（重开时会用 `RngId.NonDeterministic` 重新随机）。导出改为按槽位把 `QuickRestartSouls` 中的 `random` 替换为本局 `Souls` 里对应的实际灵魂 ID，不丢弃字段、不加警告提示——种子里的开局灵魂与重开灵魂都是确定 ID；导入侧仍拒绝含 `random` 的种子。
- 随机氏族/随机火种：开局时游戏已把解析出的实际 ID 写回 `StartingConditions`（`randomId` 仅作记录），导出会写实际 ID 并清掉随机标记，不会报错。
- 版本号 `1.1.1 → 1.1.3`（1.1.2 的临时“丢弃 random 重开灵魂 + 提示”做法作废）。

## 1.1.1（2026-12-25）— 修复两个入口点击后不出界面

**出发菜单「种子」与游戏概况「分享种子」点击无反应（日志 `entry-open-fail reason=no-overlay`）。**

- 根因：面板组件挂在 BepInEx 的 `BepInEx_Manager` 上；当 `BepInEx.cfg` 的 `HideManagerGameObject = true`（BepInEx 隐藏管理器 GameObject 的选项）时，该对象带 `HideFlags.HideAndDontSave`，Unity `Object.FindObjectOfType<MT2SeedShareOverlay>()` 会跳过它并返回 `null`，所以两个入口都打不开。1.0.13 的自绘入口按钮不走这个查找，旧版未暴露。
- 修复：`MT2SeedShareOverlay.RequestOpen` 优先使用面板 `Awake` 时登记的静态实例 `_instance`；仍为空时依次用 `FindObjectOfType` 与 `Resources.FindObjectsOfTypeAll`（可检索隐藏对象）兜底，并记录 `entry-open ... via=instance|find|resources`。`MT2SeedSharePlugin.Awake` 查找已有面板也改用同一静态实例。
- 出发/导入与结算/分享两处入口共用 `RequestOpen`，一处修复同时生效。
- 版本号 `1.1.0 → 1.1.1`；其余功能、界面与沙盒无改动。

## 1.1.0（2026-12-25）— 对齐 iOS b31 端

**界面 / 按钮 / 内容 / 沙盒全面对齐 iOS 端，发布形态改为 Thunderstore 的纯 mod 包。**

### 按钮位置与样式

- 出发菜单：改为克隆原生车库小按钮 `TrainCustomizationOption`，放入 0.65 固定缩放的 `SeedOptionSlot`，按 iOS W2945 算法放到 Depart 面板背景容器的**右上带**（右边距 32 设计单位、Header 下 5.1）；与顶部选项冲突时落在选项下方，与主菜单 HUD 按钮重叠时继续避让（最多 8 次），并限制在面板内。文字通过 I2 词条 `MT2Seed_ImportSeed` 本地化（种子 / Seed / 種子），保留原生动效与交互。
- 终局游戏概况：改为克隆 `Create Challenge Button`（`UIFooter`）为 `ShareSeedButton`，紧跟原按钮右侧同一 GridLayout，清除 demo 锁定徽标，常显（经典与灵魂结算都可用）——与 iOS W2878 相同。
- 移除 1.0.x 的 IMGUI 浮层入口按钮及其专属点击/几何缓存代码（iOS 端已移除同类浮层）；入口全部来自原生克隆按钮，点击调用 `MT2SeedShareOverlay.RequestOpen(mode)`。
- PC 端在插件中用 Harmony 后置钩子接入 `StartRunOptionsDialog.Open` 与 `RunSummaryScreen.Initialize`（不改游戏文件）；若 `RunSummaryScreen` 节点名搜索失败，额外用 `RunSummaryDetailsUI.generateChallengeButton` 反射兜底取模板。

### 种子界面内容与样式

- 完整移植 iOS b31 `MT2IOSSeedOverlay` 的紧凑卡片界面：
  - 760×620 紧凑圆角卡片（设计高 1080、`UiScale=clamp(Screen.height/1080,0.75,4)`、安全区适配），不再使用旧版全窗口 GUILayout 皮肤；
  - 自绘圆角纹理与统一调色板：卡片 `#11161E`/金边 `#B88F54`、阴影、内嵌摘要框 `#090E15`/边框 `#384A5F`、输入框 `#060A10`、主按钮 `#A86E29`（悬停 `#C78737`/按下 `#7F501B`）、次按钮 `#1B2330`（悬停 `#263345`/按下 `#121822`）、信息/警告/错误条与主/次/滑块滚动条；
  - 字号体系：标题 36 粗体、副标题 20、节标题 24 粗体、正文 22、字段标签 18 粗体、字段值 22、小字 17、文件行 18、提示条 20；动态 OS 字体栈（含 PingFang SC / Microsoft YaHei / SimHei / Arial）；
  - 导入/导出两页的控件、段落文案、摘要（`BuildCompactSummary`）、状态条、确认分支（相同种子继续/重开；替换确认；环境警告确认）与 iOS 逐字一致；
  - 自绘滚动条（主内容区 + 文件列表分别滚动；命中带 `max(48 设计单位, ceil(132px/uiScale))`、视觉滑块 24 宽/最小 56 高）、鼠标滚轮、拖动滑块/双指滚动、点击卡片外关闭、Esc 关闭（先清输入焦点）、切屏自动关闭。
- 保留 PC 输入模态：raw `CoreInput` 鼠标/键盘/手柄惰性驱动隔离、`EventSystem` 导航关闭与选中清除、全屏 UGUI 阻挡层（`cullTransparentMesh=false`、alpha 0.004、排序按最高活动 Canvas），2 帧宽限恢复，失败拒绝打开（fail-closed）。
- 保留全部导入/导出/预览/启动校验与日志（`[seedshare]` 前缀写入 `MT2SeedShare.log`），PC 环境指纹仍为 `portBuild=pc-1.0.0`、实际 Unity 版本、BepInEx 插件 `guid@version` 列表。

### 沙盒逻辑

- `MT2SeedSandbox` 换成 iOS b31 同一份实现：持久 run id 标记 + 纯反射 Harmony 安装（运行时加载已存在的 0Harmony、幂等），`SaveManager` 36 个 void 方法名（37 个方法，含 `RollCharacterDialogue` 两个重载）+ 4 个 bool 方法 + `AchievementManager` 2 个方法 = **43 个前缀**；普通局放行。
- 移除旧 PC 列表里 iOS `SaveManager` 不存在的 3 个名字（`SetCurrentAscensionLevel`、`SetEquippedGlobalRoomCosmetic`、`SetEquippedPyre`）。
- 实测 PC 游戏程序集：43 个目标方法全部存在（`missingNames=0`）；沙盒安装日志 `sandbox-harmony-installed patched=... missing=0 failed=0 marker=...`。
- 导出/导入校验口径与 iOS 一致：导出只编码已保存的 `StartingConditions`（W2927，不再因本机解锁标志拒绝）；灵魂导入源侧开局灵魂解锁投影保留（W2919/W2929）。

### 打包与仓库

- 版本号 `1.0.13 → 1.1.0`；`manifest.json` 的 `name` 保持 `MT2SeedShare`，`version_number=1.1.0`，`dependencies=[]`，`website_url` 指向本仓库。
- 发布物仅包含 mod 本体（`plugins/MT2SeedShare/MT2SeedShare.dll` + `manifest.json`）与说明文档；不再随包附带 BepInEx 5.4.23.5 运行时（前置依赖见 README）。

### 之前的版本（PC 1.0.x）

- **1.0.13**（W2927）：导出移除全部本地解锁拒绝（tier 解锁、class/champion/pyre/soul feature/灵魂 id 解锁均不再拒绝）；导入同样不再因本地解锁标志/职业等级比较拒绝，只检查存在性/DLC/数据范围；保留 W2919 灵魂设施源解锁投影与进度沙盒。
- **1.0.12**（W2926）：合入灵魂解锁投影；经典/灵魂共用审计；新增 `MT2SeedSandbox`（进度入口 Harmony 前缀）。
- **1.0.11**（W2925）：修复面板操作穿透下层 UGUI：阻挡层 Image 由透明（alpha=0）改为 `cullTransparentMesh=false` + alpha 0.004 + `raycastTarget`；面板打开时消费 IMGUI 输入事件；新增 `panel-isolation` 诊断日志。
- **1.0.10**（W2922）：RunSummary「分享种子」从右上角改到 `generateChallengeButton` 右侧 +16 虚拟单位、垂直居中；页面切换按钮可见时放到最右活动按钮右侧；节点不可用时在 footer 上方右下兜底。
- **1.0.9**（W2921）：默认关闭 3 秒心跳与 Debug.Log 镜像；`DriverUpdate` 最多 4Hz 轮询，`DriverOnGUI` 在面板关闭且入口不可见时直接返回；几何/样式缓存、位置日志仅在变化时写一次。
- **1.0.8**（W2920）：导入按钮由「出发标签下方」下移到与「裂隙车站」可见标签中线平齐，按分辨率/Canvas 自适应并做安全区限制。
- **1.0.7**（W2918）：删除 1.0.6 的黑色常驻拖动浮窗；导入按钮改为半透明并基于真实 UGUI 节点矩形定位，随分辨率自适应；保留结算导出按钮。
- **1.0.6**（历史）：改为插件自身 `Update/OnGUI` 驱动；曾验证全程常驻可拖动「种子」胶囊浮窗（1.0.7 删除）。
- **1.0.5**：修复出发菜单无按钮：多路探测 `StartRunOptionsDialog` 实例与 `MainMenuScreen.startRunOptionsDialog` 字段；安装失败时走 IMGUI 兜底。
- **1.0.4**：出发菜单新增原生样式「种子」小按钮（克隆原生车库按钮）；仅点击该按钮打开导入面板，不自动弹出。
- **1.0.0–1.0.3**：本地经典/灵魂种子文本码（`MT2C1.`/`MT2S1.`）与 `.mt2seed` 文件导入/导出、预览校验、替换确认；面板期间鼠标/键盘/手柄/UGUI 导航输入隔离（CoreInput 惰性驱动与阻挡层）。
