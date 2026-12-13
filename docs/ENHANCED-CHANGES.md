# 增强改动清单

这份文档解决一个问题：上游（`sganggs/Stronghold-Protocol`）更新后，怎么知道增强版改过什么、为什么改、合并时哪里会冲突。

每次同步上游之前先读它，同步之后按实际结果更新它。它记录的是**与上游的差异**，不是功能说明书；功能说明见 `docs/PROJECT-STATE.md` 与 `CHANGELOG.md`。

## 0. 数字怎么取

```bash
git fetch upstream --prune --tags
git rev-list --left-right --count upstream/master...ds-enhanced-mode   # 落后 / 领先
git diff --shortstat upstream/master...ds-enhanced-mode               # 改动规模
git diff --name-status upstream/master...ds-enhanced-mode             # A=上游没有 / M=改过上游文件
git diff --numstat upstream/master...ds-enhanced-mode | sort -rn      # 谁改得多
```

判定一行是「新增」还是「修改」的标准：`git cat-file -e upstream/master:<path>` 是否存在。**新增文件合并时不会冲突**，所以要盯的只有「修改」那一栏。

## 1. 新增文件（上游没有对应物）

这类文件是增强版的净增量，同步时零冲突，也不需要重新附加。按领域分：

| 领域 | 代表路径 | 说明 |
| --- | --- | --- |
| Windows 原生容器 | `src-tauri/`（`src/`、`tauri.conf.json`、`capabilities/`、`icons/`、`release-frontend/`） | Tauri 外壳、内嵌静态服务、TCP 适配、素材内嵌校验 |
| Android 原生容器 | `android/app/src/main/java/org/strongholdprotocol/nativeclient/**`、`android/gradle*` | 原生客户端、素材包导入（`AssetStore`/`AssetPackage`/`AssetJson`）、WebView 桥、剪贴板读取桥（`MainActivity.ClipboardBridge` → `StrongholdAndroidClipboard`） |
| 原生桥协议 | `native/bridge/*`、`native/web/*` | 页面与宿主之间的契约、隐私契约 |
| 增强工具 | `tools/affected.mjs`、`tools/release-policy.mjs`、`tools/server-update.mjs`、`tools/check-native-compat.mjs`、`tools/check-embedded-assets.mjs` | 按改动挑测试、一处写版本号、服务端增量升级、原生契约检查 |
| 打包脚本 | `scripts/make-windows-bundle.mjs`、`make-windows-client.mjs`、`make-server-lite.mjs`、`win-copy.mjs`、`rust-check.mjs`、`shots.mjs`、`package*.mjs` 相关新增 | 客户端/服务端产物、增量包、截图回归 |
| 前端增强模块 | `public/js/lineups*.js`（本机配队）、`public/js/connection.js`（连接方式/地址与邀请解析、`clipboardCode`）、`public/js/ui/clipboard.js`（`readText`：Windows 走 `sp_read_clipboard`、安卓走 `StrongholdAndroidClipboard`、浏览器走 Clipboard API）、`public/js/ui/*` 增强模块 | 配队保存/读取、入口页组件、连接设置、剪贴板填入地址与同盟密钥 |
| 测试 | `test/native/**`、`test/ui/lineups.test.js`、`test/ui/title-layout.test.js`、`test/ui/clipboard-read.test.js`、`test/native/clipboard-bridge.test.js`、`test/server-update.test.js`、`test/affected.test.js`、`test/shots.test.js` 等 | 原生契约、配队、剪贴板读取、增量包、工具自身 |
| 文档 | `docs/NATIVE-RECONSTRUCTION.md`、`docs/WINDOWS.md`（新增段落）等 | 原生客户端与打包说明 |

## 2. 被修改的上游文件（43 个，冲突只可能出现在这里）

标记说明：**改动量**为 `+行/−行`；**上游频次**是该文件在 `upstream/master` 自 2026-05-01 起被改动的提交数（越大越容易撞车）。
两列数字在 2026-12-13 同步上游 v0.4.2 主线后重新统计（上游基线 `upstream/master @ 8c3c6696`，含 `v0.4.0` / `v0.4.1` /
`v0.4.2` 及之后 1 条主题指南提交）：改动量取 `git diff upstream/master...ds-enhanced-mode`，上游频次取
`git rev-list --count --since=2026-05-01 upstream/master -- <文件>`。并入 PR #73（标题画面与大厅读取剪贴板填入
地址 / 密钥）后再统计：合计 143 个文件、+23,160 / −130 行，其中新增（A）100 个、被修改（M）43 个——比 v0.4.2
同步时多出 3 个被修改文件（`public/css/components.css`、`public/js/screens/lobby.js`、
`public/css/screens/lobby.css`）与 3 个新增文件（`public/js/ui/clipboard.js`、`test/ui/clipboard-read.test.js`、
`test/native/clipboard-bridge.test.js`）。

### 入口页与连接

| 文件 | 改动量 | 增强目的 | 上游频次 | 同步注意 |
| --- | --- | --- | --- | --- |
| `public/js/screens/title.js` | 133 / 31 | 服务器地址并入登录区、代号框与地址框等高、原生外壳 WebSocket / TCP 切换（TCP 也收 `http://` 地址、`https://` 拒绝）、左右两栏布局；地址框右侧「读取剪贴板」 | 32 | **最大单点**：上游改标题页时逐段核对。素材入口 `AssetDownloadButton` / `AssetImportButton` **已被上游 `ResourceManagerButton` 取代**（0.4）；`title-main--reg` 改由 `.title-screen.is-reg-still .title-main` 承接，`<main class="title-main">` 保持字面结构（静态守卫要切片这一段）。剪贴板按钮是 `TextField` 的 `trailing` 槽，上游改地址行时连槽位一起保留 |
| `public/css/screens/title.css` | 66 / 6 | 同上，窄屏滚动与分栏（两栏 + 登录列滚动条）；地址框内「读取剪贴板」图标的注释锚点 | 25 | 与 title.js 一起看；尺寸下限按 `test/ui/ui-size.test.js` 乘 `--sp-ui`，`--tap-min` 的 44px 是该守卫的 `LISTED` 豁免 |
| `public/js/ui/components.js` | 11 / 5 | 登录区组件复用；`TextField` 新增可选 `trailing` 槽（地址框内嵌按钮用）与 `paste` 图标 | 45 | 小改，槽位缺失时按原样渲染 |
| `public/css/components.css` | 20 / 0 | `.field__trail`（框内浮层按钮）：绝对定位不占排版、聚焦时淡出并把宽度还给输入区 | 49 | 与 `components.js` 的 `trailing` 一起看 |
| `public/js/screens/lobby.js` | 25 / 3 | 选择同盟方式弹层（盟约「密钥加入」/ 规程「同盟模拟」共用 `AllianceSelect`）里的「读取剪贴板」按钮，用 `clipboardCode()` 从剪贴板取 4 位密钥，只填不加入 | 54 | 上游改大厅（v0.4.2 起是 `hub-stage` 新结构）时对照；入口在弹层里，两处入口一起看 |
| `public/js/ui/playerName.js` | 10 / 10 | 代号上限放宽到 16 字符（8 汉字，按显示宽度） | 2 | 与 `shared/constants.js`、`shared/nameWidth.js` 联动 |
| `public/js/main.js` | 5 / 0 | 连接方式（WebSocket/TCP）初始化 | 62 | 上游常改，按块保留 |
| `public/js/net.js` | 5 / 0 | 可编辑服务器地址、粘贴邀请 | 9 | 小改 |
| `public/js/screens/room.js` | 16 / 5 | 原生客户端复制邀请链接用服务器端点，缺地址时提示先填写（R-009） | 57 | 与上游邀请流程对照 |

### 配队与对局前

| 文件 | 改动量 | 增强目的 | 上游频次 | 同步注意 |
| --- | --- | --- | --- | --- |
| `public/js/screens/loadout.js` | 84 / 0 | 本机配队保存/读取/删除，两个入口：卡片视图「更多」弹层 `loadout-presets-more`、经典视图工具栏 `loadout-presets` | 53 | **次大热点**：上游改调配界面时逐段核对 |
| `public/css/screens/loadout.css` | 25 / 0 | 配队区样式 | 43 | 与 loadout.js 一起看 |
| `public/css/screens/lobby.css` | 4 / 0 | 大厅「读取剪贴板」按钮样式：放在选择同盟方式弹层的「最近的同盟」行（`.ally-recent .join-read`），不挤密钥栏；`height: max(.32rem, 32px)` 的 32px 是触摸下限，按 `ui-size` 守卫口径保持裸 px | 41 | 上游改 `AllianceSelect` / `.ally-key` / `.ally-recent` 布局时对照 |
| `public/js/screens/briefing.js` | 8 / 1 | 进对局前预取干员立绘（`assetPreload`） | 22 | 小改；上游 0.4 新增的 `bondId` / 规程简报分支两侧都保留 |

### 服务端与共享层

| 文件 | 改动量 | 增强目的 | 上游频次 | 同步注意 |
| --- | --- | --- | --- | --- |
| `server/index.js` | 21 / 3 | 原生容器入口、TCP 监听接线 | 57 | 上游常改，接线块（放在 `eventLoop?.start()` 之前）必须整体保留 |
| `server/net.js` | 6 / 3 | 代号长度放宽 | 31 | 与常量联动 |
| `shared/constants.js` | 16 / 2 | 代号上限、`APP_VERSION` 与 `UPSTREAM_APP_VERSION` 映射 | 58 | 上游常改，注意别覆盖上游新常量。**`UPSTREAM_APP_VERSION` 已在 4.2.0 还原为公式推导**（`0.` + `APP_VERSION` 的 `M.N`，`4.2.0 → 0.4.2`）；0.4.2 同步期间曾临时固定 `'0.4.2'`，是因为当时工作树还自称 3.3.0 |
| `shared/packs.js` | 2 / 2 | 插件兼容链改用上游应用版本 | 5 | 与 plugins 三件套一起看 |
| `shared/plugins/manifest.js` | 9 / 9 | 同上；`appCompatible` / `appVersionMatches` 的默认版本走 `UPSTREAM_APP_VERSION` | 31 | 上游 0.4 新增 `versions` 字段与 `APP_ALSO_RUNS` 兼容链，上游改清单时对照 |
| `shared/plugins/catalog.js` | 3 / 3 | 同上（`entryStatus` / `annotateCatalog` 默认版本） | 5 | 小改 |
| `server/plugins/registry.js` | 7 / 7 | 同上 | 41 | 上游常改 |
| `server/studio/templates/index.js` | 3 / 3 | 同上：模板生成的 `app` 区间取上游主线版本 | 11 | 小改 |

### 版本映射、打包与工具

| 文件 | 改动量 | 增强目的 | 上游频次 | 同步注意 |
| --- | --- | --- | --- | --- |
| `package.json` | 15 / 2 | 增强版脚本（原生构建、打包、走查、挑测试） | 42 | 上游常加脚本，合并时保留两侧 |
| `package-lock.json` | 2 / 2 | 版本号同步（只动根两处） | 33 | 上游依赖没变时不用重建锁文件；有增减再 `npm install --package-lock-only` |
| `tools/package-update.mjs` | 13 / 2 | 增量升级包（`--update --from`） | 3 | 上游改打包工具时对照 |
| `tools/local-extract/extract.py` | 15 / 2 | 皮肤插件的 `app` 区间取上游应用版本：读 `shared/constants.js` 的 `UPSTREAM_APP_VERSION`（字面量），否则按 `M.N.R → 0.M.N` 映射 `package.json` 版本 | 60 | 上游改提取工具时对照；改动须保持 Python 3.8 语法（CI `compileall`） |
| `scripts/make-windows-bundle.mjs` | 8 / 8 | 便携客户端打包、WebView2 目录 | 3 | 与 `docs/WINDOWS.md` 一起看 |
| `test/version.test.js` | 28 / 0 | 版本映射断言 | 6 | 跟 `release-policy.json` 对齐 |
| `test/client-static.test.js` | 21 / 6 | 入口页静态断言 | 15 | 上游改 title 时同步改 |
| `test/lobby.test.js` | 8 / 2 | 代号长度断言 | 23 | 小改 |

### 开发页与守卫

| 文件 | 改动量 | 增强目的 | 上游频次 | 同步注意 |
| --- | --- | --- | --- | --- |
| `public/dev/uikit.js` | 2 / 2 | 组件预览页跟随代号上限（`NAME_MAX_LEN`） | 4 | 仅开发页（不进产物）；上游改组件示例时顺带核对 |
| `test/ui/ui-size.test.js` | 6 / 3 | 样式守卫的 `LISTED` 豁免（`--tap-min` 44px）与路径正斜杠（Windows CI） | 2 | 上游改守卫时把豁免键与 `.split(path.sep)` 一起复核 |
| `test/version-assets.test.js` | 4 / 1 | Pillow 守卫：没装 Pillow 时跳过贴图导出用例（上游 #881） | 5 | 上游改素材用例时保留 `skip` 口径 |

### 文档与杂项

| 文件 | 改动量 | 增强目的 | 同步注意 |
| --- | --- | --- | --- |
| `docs/WINDOWS.md` | 189 / 0 | 增强版打包与原生说明 | 纯文档，手动合并 |
| `docs/PLAYING.md` | 11 / 0 | 入口页分栏、连接设置、邀请流程（§16）、读取剪贴板（标题页地址框与选择同盟方式弹层） | 上游改得勤，冲突直接保留两侧 |
| `docs/DEPLOY.md` | 5 / 2 | 服务端增量升级 | 同上 |
| `CHANGELOG.md` | 121 / 0 | 增强版条目 | 冲突时保留双方条目 |
| `README.md` | 1 / 1 | 版本徽章跟随增强版版本号（正文无增强差异） | 小改 |
| `AGENTS.md` | 5 / 0 | 挑测试工具的说明 | 小改 |
| `.gitignore` | 8 / 0 | 原生构建产物、素材、本地数据 | 小改 |

### 语言包（单独说明）

| 文件 | 改动量 | 上游频次 |
| --- | --- | --- |
| `public/i18n/en.json` | 48 / 1 | 324 |
| `public/i18n/ja.json` | 48 / 1 | 297 |
| `public/i18n/ko.json` | 48 / 1 | 301 |
| `public/i18n/zh-TW.json` | 48 / 1 | 296 |

四个语言包各新增 48 条增强字符串（配队、入口页、连接设置、剪贴板读取）。**这是全仓最容易冲突的地方**：上游几乎每个版本都会动语言包。

减负方案（**尚未实施，需单独分支**）：`public/js/ui/lang.js` 已支持 `uiOverlay`（主语言包之后再取一个覆盖文件），把增强字符串移进 `public/i18n/enhanced.<lang>.json`，并让 `tools/i18n.mjs` 的 `check --all --strict` 也认这个覆盖层，就能把这四个文件从差异集里永久摘掉。注意 i18n 的更新口径仍以上游为准。

## 3. 上游同步流程

```bash
# 1. 取最新
git fetch origin --prune --tags
git fetch upstream --prune --tags

# 2. 从集成分支建同步分支（不直接改 ds-enhanced-mode）
git switch -c sync/upstream-<上游版本> origin/ds-enhanced-mode

# 3. 合并上游
git merge --no-ff upstream/master

# 4. 只看被改过的 43 个文件有没有冲突
git diff --name-only --diff-filter=U

# 5. 验证
node tools/affected.mjs --run     # 按改动挑测试
npm test                          # 上游 runner（tools/test-run.mjs，按 ci-shards.json 分片）
npm run test:guards               # 分片表与 runner 自身的守卫用例
npm run ci                        # npm test + smoke + lint + imports + types
npm run golden                    # 行为基准，未有意改动玩法时不得变化
node tools/i18n.mjs check --all --strict
```

冲突处理原则：

- 上游已有相同或相似实现时**保留上游实现**，只保留必要且经过测试的最小增强差异。
- 新增的 100 个文件永远不冲突；冲突只可能出现在上面 43 个文件里，按表逐项对照即可。
- 文档类冲突（`docs/*`、`CHANGELOG.md`）保留两侧内容，不删任何一方。
- 合并后如果某条增强的前提被上游改掉了（比如上游自己做了同功能），在本文档对应行标注「已被上游取代」并说明删除理由，不要留死代码。

同步后的收尾：

- 版本号 `R` 归零：新上游基线从 `M.N.0` 开始（见根 `AGENTS.md` 第 4 节）。
- 走查中断点：桌面 + TCP + 可用 Android 客户端，跑完停住等用户确认。
- 通过 PR 合并回 `ds-enhanced-mode`，不直接提交。

## 4. 冲突热点与减负路线

按上游改动频次排序，同步时优先看这几处：

1. 四个语言包（296–324 次）→ 见上表的 `uiOverlay` 方案，待独立分支。
2. `shared/constants.js`（58）、`server/plugins/registry.js`（41）、`server/index.js`（57）→ 都是小改但上游常动，注意保留上游新增内容。
3. `public/js/main.js`（62）、`package.json`（42）。
4. `public/js/screens/loadout.js`（53）、`room.js`（57）、`public/js/screens/title.js`（32）。

文档（`CHANGELOG.md` 836、`docs/PLAYING.md` 387、`docs/DEPLOY.md` 114）上游改得比任何代码都勤，但只按「保留两侧」处理，不进代码冲突判断。

进一步减负（都还没做，等需要时再提）：

- `title.js` 的 117/−31 收敛成「新模块 + 上游文件里 1~2 行调用」，把最大单点降成小改。
- `loadout.js` 的 +84 同样拆成独立模块。
- 每次同步后回填本文档的改动量与频次。

## 5. 维护规则

- 改动任何一个 `upstream/master` 已存在的文件，必须在第 2 节登记：文件、改动量、目的、同步注意。
- 新增文件按领域补进第 1 节，一句话说明用途。
- 删除某条增强时，把对应行改成「已被上游取代（版本）」或「已移除（原因）」，不直接删行，保留历史判断。
- 本文档只记差异与同步口径；玩法、架构、发布细节分别写在 `docs/DESIGN.md`、`docs/ARCHITECTURE.md`、`docs/RELEASE-POLICY.md`。

## 6. 同步记录（按上游版本倒序）

### 0.4.2 主线（8c3c6696）→ 增强版下一版（2026-12-13）

上游 `upstream/master @ 8c3c6696`（含 `v0.4.0` / `v0.4.1` / `v0.4.2` 及之后 1 条主题指南提交）合入同步分支
`sync/upstream-0.4.2`，合并提交 `fbc5600c`（`同步: 合并上游 v0.4.2 主线（15 个冲突文件按上游新版回贴增强改动）`）。
这一批上游的核心变化：第五个版本「规程·序列 I」（`act3autochess@V3_1` / `V3_1_1`）、界面主题与主题包、统一的
「下载资源管理」入口、插件 `versions` 字段与 0.3 兼容链、观战席上限，以及房间 / 调配 / 简报界面的重做。
15 个文件冲突，处理方式统一为「整文件取上游新版，再回贴增强的最小改动」：

| 文件 | 处理 |
| --- | --- |
| `public/js/screens/title.js` | 取上游 0.4 结构（规程 / 盟约开场、`ResourceManagerButton`、`title-main` 动态类）后回贴增强的左右两栏（`title-hero` + `title-side`）、服务器地址行与原生 WebSocket/TCP 切换、`applyConnection` 解析规则与「请先填写服务器地址」。素材双按钮已被上游取代，删除其导入 |
| `public/css/screens/title.css` | 保留上游 `has-alliance`、资源管理器、语音库、规程 still 规则；回贴两栏布局、登录列滚动条、`--tap-min` 触控高度；`.title-main--reg` 改由 `.title-screen.is-reg-still .title-main` 承接 |
| `shared/constants.js` | `APP_VERSION` 保持 `3.3.0`；`UPSTREAM_APP_VERSION` 本轮固定 `'0.4.2'`；上游新增的观战席上限、`CUSTOM_CHECK`、预览区与限伤等常量全部保留 |
| `shared/plugins/manifest.js` | 取上游 `versions` / `APP_ALSO_RUNS` / `appCompatible`，默认版本仍走 `UPSTREAM_APP_VERSION`（0.3 与 0.4 插件都通过兼容校验） |
| `shared/plugins/catalog.js` | 同上；`entryStatus` / `annotateCatalog` 默认版本走 `UPSTREAM_APP_VERSION`，`bytes` 上限取 `PLUGIN_MAX_BYTES` |
| `server/studio/templates/index.js` | 上游只改注释；模板 `app` 区间仍按 `UPSTREAM_APP_VERSION` 生成（0.4 线为 `>=0.4.0 <0.5.0`） |
| `package.json` / `package-lock.json` | 版本号保持 `3.3.0`；保留上游 `build:roster` 与全部增强脚本；锁文件只改根两处（上游依赖无增减，未重建） |
| `public/js/screens/room.js` | 合并两侧导入；保留 `inviteLink()` 走 `buildInviteLink` + `readSettings()` 与「缺地址先提示」 |
| `public/js/screens/loadout.js` | 取上游卡片视图重构（分组、折叠、快速配置、规程官方自选），回贴本地配队的状态与两个入口（经典视图 `loadout-presets`、卡片视图「更多」`loadout-presets-more`） |
| `public/js/screens/briefing.js` | 取上游新结构（`bondId`、规程简报分支），只回贴 `assetPreload` 预取 |
| `CHANGELOG.md` / `README.md` / `docs/DEPLOY.md` / `docs/PLAYING.md` | 两侧内容都保留；文档按 0.4 文案校正（素材按钮 → 「下载资源管理」、邀请粘贴位置改到「服务器地址」栏） |

**版本策略**：本轮不升正式版本号——`package.json` / `package-lock.json` / `APP_VERSION` 仍 `3.3.0`，
`release-policy.json` 仍 `0.3.3`；`UPSTREAM_APP_VERSION` 暂固定 `'0.4.2'`，让 0.3 / 0.4 社区插件都能通过兼容校验。
发版 PR 时一并改：`package.json` → `4.2.0`、`release-policy.json` 的 `upstreamMainlineVersion` → `0.4.2`、
`androidVersionCode` 递增，并把 `UPSTREAM_APP_VERSION` 换回「`0.` + `APP_VERSION` 的 `M.N`」推导公式（4.2.0 → 0.4.2，等价）。

**验证（本机非沙箱，同一提交 `fbc5600c`）**：`release-policy` 通过（upstream 0.3.3 / local 3.3.0 / versionCode 36）、
`check-native-compat` OK、`i18n check --all --strict` 四语言各 2827 条 100%、`test:guards` 28/28、`lint` 0 error / 154 warning、
`typecheck` 与 `check:imports` 通过、`golden` 全部通过、`test/native/*` + `connection` 46/46、主题相关 20/20，
15 个核心测试文件 1074 通过 / 1 跳过（无 symlink 权限）/ 1 失败（`test/plugins/versions.test.js:243` 的 regulation
sandbox 用例报 `ERR_ACCESS_DENIED scripts --allow-fs-read`，隔离复测同因，交 CI 四矩阵复核）。
完整 `npm run ci` 未跑；桌面 + TCP + Android 真机走查、重打客户端与 APK 都还没做，留到发版环节。

**CI 修复（shard 1，2026-12-13）**：`test/local-extract/skins.test.js:750`（真实皮肤插件、中文目录、非 UTF-8 locale、无 Pillow）
在 CI 报 `PLUGIN_APP_MISMATCH`：`tools/local-extract/extract.py` 的 `app_version()` 原先直接返回 `package.json` 的增强版版本号
（`3.3.0`），皮肤插件因此写成 `>=3.3.0 <3.4.0`，与插件校验链比较的 `UPSTREAM_APP_VERSION`（`0.4.2`）不符。改为优先读
`shared/constants.js` 里写成字面量的 `UPSTREAM_APP_VERSION`（当前 `0.4.2`；公式恢复后回退到 `package.json` 的 `M.N.R → 0.M.N`
映射，`4.2.0 → 0.4.2`；上游本体 `0.x.y` 原样返回）。生成区间变为 `>=0.4.0 <0.5.0`；`skins.py` 的 `app_range()` 与其
上游测试断言未动。改动只用 Python 3.8 可解析的语法（`ast.parse(..., feature_version=(3, 8))` 通过，CI 的
`python -m compileall -q -f tools/local-extract` 同口径），需复跑 `test/local-extract/skins.test.js` 与 local-extract shard。

### 0.3.3 → 增强版下一版（2026-10-24）

15 个文件冲突，处理方式全部是「整文件取上游新版，再回贴增强的小改动」——上游对 `room.js`、`loadout.js`、`loadout.css` 与四个语言包
的改动量远大于增强侧（每文件 4–94 行），逐段合并只会把上游新结构搅碎。

| 文件 | 回贴的增强内容 |
| --- | --- |
| `public/js/screens/loadout.js` | 上游新增 `diySlotList/slotRecord` 导入与卡片视图；保留增强的 `lineupModel` 导入、配队状态与函数、配队弹层。**新增入口**：「更多」弹层里加「本地配队」菜单项（`data-testid="loadout-presets-more"`），否则卡片视图下点不到 |
| `public/css/screens/loadout.css` | 配队弹层样式并入上游新样式表 |
| `public/js/screens/briefing.js` | 上游删掉了 `MicroLabel/Img/RichText/tParts` 用法，只留增强的 `assetPreload` 预热效果 |
| `public/js/screens/room.js` | `inviteLink()` 走 `buildInviteLink` + `readSettings()`；`copy()` 缺服务器地址时提示而不是复制壳来源（R-009） |
| `server/index.js` | 保留 TCP 监听启动块，并放在上游 `eventLoop?.start()` 之前（TCP 失败时 eventLoop 尚未启动） |
| `package.json` | 采用上游 `test`（`tools/test-run.mjs`）与 `test:guards`，保留增强 `test:affected`；版本号维持增强版 |
| `package-lock.json` | 取增强侧，只保留根两处版本号 |
| 四个语言包 / `README` / `CHANGELOG` / `docs/PLAYING.md` | 两侧条目都保留 |

同步时修掉的不兼容：`test/ui/lineups.test.js` 断言 `sp.pref.loadout` 是 v1 平面表，上游 0.3.3 改成 v2 按干员存
（`{v:2, byChar, ops}`），断言改为 v2 形状。

同步后的增强适配（上游新增的守卫会扫到增强侧的样式）：上游 0.3.2 起 `test/ui/ui-size.test.js` 要求 `public/css` 里每个
`max(<rem>, <N>px)` 下限都乘 `--sp-ui`，增强侧 16 处没有——`loadout.css` 的本地配队块 13 处按上游口径补齐（非尺寸值写
`max(<rem>, calc(Npx * var(--sp-ui, 1)))`，列表高度写 `max(3.2rem, 32px, calc(260px * var(--sp-ui, 1)))`），`title.css`
的「应用」按钮按 `devices.css` 的 `.field--lg` 抄成同一把尺子；按钮的 `min-width: max(.64rem, var(--tap-min, 44px))` 保留
不缩放（`--tap-min` 是触摸命中下限，与裸 32px 同理），登记为该守卫的 `LISTED` 豁免。守卫内部的 `path.relative` 统一转成
正斜杠，否则手写的豁免键只在 Linux 生效、Windows 上照样红。

已知工具缺陷（待单独修）：`tools/release-policy.mjs` 的 `versionLine()` 用带 `g` 的正则交给 `text.replace`，
会替换 `package-lock.json` 里所有同版本号的依赖条目（本次把 `@puppeteer/browsers` 的 3.2.3 误写成 3.2.4），需要限定到根两处。
