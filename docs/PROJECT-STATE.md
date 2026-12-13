# 项目状态快照（增强版）

本文件记录**增强版新增内容**的当前状态：版本、分支、产物、已验证与未验证的范围。
上游本体（干员、技能、敌人、盟约、战斗规则）的规则文档仍是 `docs/DESIGN.md`、
`docs/ARCHITECTURE.md`、`docs/DATA.md`、`docs/SIM.md` 等，本文件不重复它们。

## 版本与分支

| 项目 | 当前值 |
| --- | --- |
| 上游基线 | `0.4.2`（`upstream/master` @ `8c3c6696`，由同步合并提交 `fbc5600c` 引入，PR #77） |
| 增强版版本 | `4.2.0`（发版 PR `release/4.2.0`；按映射上游 `0.4.2` → `4.2.0`，修订号 `R=0`；Android `versionCode 37`。映射规则：上游 `0.M.N` → 增强版 `M.N.<增强修订>`） |
| 版本事实来源 | `package.json`、`release-policy.json`（`upstreamMainlineVersion` / `androidVersionCode`） |
| 集成分支 | `ds-enhanced-mode` |
| 已发布标签 | `enhanced-v3.3.0`；本版 `enhanced-v4.2.0` 待发版 PR 合并后打在合并提交上（在 `enhanced-v3.3.0`、`enhanced-v3.2.4`、`enhanced-v3.2.3`、`enhanced-v3.2.2` 之后） |
| GitHub Release | `Stronghold Protocol Enhanced 4.2.0`：同步上游 0.4.2 主线 + 标题画面 / 大厅读取剪贴板（内容见 `CHANGELOG.md`；尚未创建） |

版本校验：`node tools/release-policy.mjs` 必须输出
`Release policy valid: upstream 0.4.2, local 4.2.0, Android versionCode 37.`

版本写入：`node tools/release-policy.mjs --sync 4.2.0 --code 37` 从一处写入 `package.json`、`package-lock.json`、
`shared/constants.js`、`src-tauri/Cargo.toml`、`src-tauri/Cargo.lock`、`src-tauri/tauri.conf.json`、
`android/app/build.gradle` 的 `versionName` 与 `release-policy.json` 的 `androidVersionCode`（不给 `--code` 时不动
versionCode），写完后按上面同一套规则复校验。不带版本参数的 `--sync` 只把 `package.json` 的当前版本补齐到其余副本。
`src-tauri/Cargo.lock` 里本包的那一行也纳入校验（3.2.2 曾出现 lock 仍写 3.2.1，下一次 `cargo build` 才被改写）。

## 已发布：连接方式切换与 TCP 地址（3.2.4，2026-10-22）

本改动在 `feat/tcp-http-address` 分支（已合并进 `ds-enhanced-mode`，PR #68）与后续 `feat/switch-and-invite` 分支（PR #69），
随 `3.2.4` 发布（`enhanced-v3.2.4`）；Windows 客户端与 APK 需重装本版才生效：

- 标题卡在地址框上方恢复 `WebSocket / TCP` 分段切换（仅原生外壳显示；浏览器没有 TCP 桥，仍固定 WebSocket）。切换后点「应用」保存并立即重连，不再刷新页面（原生桥常驻、按 URL 分流，见 R-009）。
- TCP 模式接受 `主机:端口`、`tcp://主机:端口`、`http://主机:端口`；`https://` 被拒绝（原生套接字没有 TLS），缺端口也被拒绝（端口 80 是 HTTP 服务，不是帧端点）。保存值统一规范化为 `主机:端口` 写入 `sp.server.address` 与 `sp.native.tcp`。
- 粘贴的邀请链接若自带 `tcp://`，其传输方式覆盖切换按钮的选择。完整规则见 [NATIVE-RECONSTRUCTION.md](NATIVE-RECONSTRUCTION.md) R-008。
- 原生外壳的「复制链接」不再分享壳自己的来源：TCP 给 `tcp://主机:端口/?room=`，WebSocket 给服务器网页地址 `http://主机:端口/?room=`；没有服务器地址时提示先填写（R-009）。

## 4.2.0：同步上游 0.4.2 主线（2026-12-13，合并提交 `fbc5600c`）

上游主线已到 `upstream/master @ 8c3c6696`（含 `v0.4.0` / `v0.4.1` / `v0.4.2` 及之后 1 条主题指南提交；核心是第五个版本
「规程·序列 I」、官方界面主题与可露希尔主题导入包、统一的「下载资源管理」入口、插件 `versions` 字段），同步分支
`sync/upstream-0.4.2` 已把 15 个冲突文件按「取上游新版 → 回贴增强小改动」合完（PR #77），细节见
[ENHANCED-CHANGES.md](ENHANCED-CHANGES.md) 第 6 节。本版由发版 PR `release/4.2.0` 升正式版本到 `4.2.0`：
`release-policy.json` 的 `upstreamMainlineVersion` = `0.4.2`、`androidVersionCode` = `37`，七处版本号、README 徽章与
`CHANGELOG.md` 一并更新。

增强侧需要注意的四处适配：

- 版本映射：`UPSTREAM_APP_VERSION` 已还原为公式推导（`0.` + `APP_VERSION` 的 `M.N`，`4.2.0 → 0.4.2`）。同步期间它曾固定为
  `'0.4.2'`，因为当时工作树还自称 `3.3.0`、推导会得 `0.3.3` 把 0.4 插件全判成不兼容。现在 0.4 插件由这个版本号判定，
  0.3 插件靠上游 `APP_ALSO_RUNS['0.4'] = ['0.3.9999']` 继续通过。
- 标题页：上游 0.4 用 `ResourceManagerButton`（「下载资源管理」：干员语音 / 下载素材 / 导入素材包 / 检查资源）取代了增强侧引用的
  `AssetDownloadButton` / `AssetImportButton`，两个导出已不存在——按「已被上游取代」只保留上游实现；增强的左右两栏、服务器地址行与
  原生 WebSocket/TCP 切换、`applyConnection` 解析规则不变。`title-main--reg` 改由 `.title-screen.is-reg-still .title-main` 承接。
- 规程 / 插件：插件清单新增 `versions` 字段；增强侧的兼容检查默认版本一律走 `UPSTREAM_APP_VERSION`，`server/studio` 模板生成的
  `app` 区间也取它（0.4 线为 `>=0.4.0 <0.5.0`）。`tools/local-extract/extract.py` 的皮肤插件 `app` 区间同样改取上游应用版本，
  不再写增强版号。
- 调配界面：本地配队仍有两个入口（经典视图 `loadout-presets`、卡片视图「更多」`loadout-presets-more`），`loadoutStore.get().entries`
  仍是 chess 键视图，`sp.pref.loadout` 的 v2 口径未变。

本版另含两项非同步改动：标题画面与大厅一键读取剪贴板填入服务器地址与同盟密钥（PR #73，Windows Tauri / Android 原生桥 /
浏览器 Clipboard API）；域名承载 WebSocket/TCP 的排查口径与合并 / 发版 CI 判据分离（PR #72，见
[RELEASE-POLICY.md](RELEASE-POLICY.md)）。Android 沿用 `3.2.4` / `3.3.0` 的签名证书（`C2:26:E6:…:0B:6A`），从 `3.2.4` / `3.3.0`
可直接覆盖升级，从 `3.2.3` 及更早的旧签名版本升级需先卸载重装。

验证（同步提交 `fbc5600c`，本机非沙箱）：

| 项目 | 结果 |
| --- | --- |
| 版本 / 原生契约 | `release-policy` 通过（同步当时 upstream 0.3.3, local 3.3.0, versionCode 36）；`check-native-compat` OK |
| i18n | `i18n check --all --strict`：四语言各 2827 / 2827 条，100%，0 missing / 0 errors |
| 守卫 / 静态检查 | `npm run test:guards` 28/28；`npm run lint` 0 error / 154 warning；`typecheck`、`check:imports` 通过 |
| golden | 全部通过（roster 49 / bonds 46 / fields 22 / matches 21 / standins 10 / diy 143） |
| 定向测试 | `test/native/*` + `connection` 46/46；主题相关 20/20；15 个核心测试文件 1074 通过 / 1 跳过（无 symlink 权限）/ 1 失败 |
| 失败项 | `test/plugins/versions.test.js:243` 的 regulation sandbox 用例报 `ERR_ACCESS_DENIED scripts --allow-fs-read`，隔离复测同因，需 CI 复核 |

发版 PR `release/4.2.0` 的本机自检：`node tools/release-policy.mjs --mainline` 通过（upstream 0.4.2 / local 4.2.0 /
versionCode 37）、`node tools/check-native-compat.mjs` OK、`test/version.test.js` 与 `test/docs-consistency.test.js` 通过
（`versionCode` 单调性用例要读 `git` 标签，沙箱里子进程被拒而跳过；上一标签 `enhanced-v3.3.0` 的 `androidVersionCode`
是 36，本版 37 递增）。

**未完成 / 待验收**

- 发版判据是同一提交的 CI `test`（ubuntu / windows × node 22 × 片 0–3）、`node24` 守卫、`tooling`、`golden` 与
  `local-extract` 全绿（口径见 [CI.md](CI.md)）；完整 `npm run ci` 本机未跑。
- 未重打 Windows 客户端与 Android APK；产物大小与 SHA-256 留待打包后写入 Release 说明与本地入账，本文件不预填。
- 桌面 + TCP + 可用 Android 客户端的真机走查尚未进行。
- 发版 PR 需经用户确认合并回 `ds-enhanced-mode`，再在合并提交上打 `enhanced-v4.2.0` 标签并创建 Release。

## 同步上游 0.3.3（2026-10-24，合并提交 `be43a420`）

上游 v0.3.3 完整包对应的代码已合入同步分支 `sync/upstream-0.3.3`，15 个冲突文件全部按「取上游新版 → 回贴增强小改动」处理，
细节见 [ENHANCED-CHANGES.md](ENHANCED-CHANGES.md) 第 6 节。增强侧需要注意的三处适配：

- 上游重写了调配界面的卡片视图，「本地配队」入口从经典视图工具栏迁到卡片视图「更多」弹层内的
  `data-testid="loadout-presets-more"` 菜单项；经典视图仍用 `loadout-presets`。
- 上游把 `sp.pref.loadout` 从 v1 平面表改成 v2 按干员存（`{v:2, byChar, ops}`），`test/ui/lineups.test.js` 的
  存储形状断言随之上移，读取接口 `loadoutStore.get().entries` 仍是 chess 键视图。
- `server/index.js` 的 TCP 监听块必须在上游 `eventLoop?.start()` 之前启动，失败时整套（network / wss / http）回滚。

验证范围（本机）：eslint 0 error / 145 warning、`tsc --noEmit --checkJs` 通过、`node tools/release-policy.mjs` 通过、
定向 51 个调配/房间/服务端/版本用例通过（3 个依赖子进程的版本用例在本机 spawn EPERM 未跑）。
完整测试矩阵以同一提交的 CI 四车道为准。尚未升级版本、未重打客户端与 APK、未做真机走查。

## 产物与命名

正式产物只放工作区的 `enhanced-client-servers/02-增强版正式发布/v<版本>/`，目录名固定，文件名沿用旧口径。`3.2.1` 只升版本并发 Release，**未重打安装包**；下表是最后一次实际打出的 `3.2.0` 客户端产物（3.2.1 的界面修复已在 `04-测试与验证/v3.2.0-post-merge/` 的测试包里验证过）；`3.2.2` 只发服务端包，客户端与 APK 未重打：

| 产物 | 文件名 | 大小 | SHA-256 |
| --- | --- | --- | --- |
| Windows 客户端 | `Stronghold-Protocol-Client-v3.2.0-win-x64.zip` | 830,758,577 B | `40658C507B905CC13701DF0B99A9B025F9F0ED19867F06AA0EB17F82998B2EC5` |
| Android 客户端 | `android-client/Stronghold-Protocol-Client-v3.2.0-android.apk` | 858,810,511 B | `122AFAD90554F992D6270A0CF9F5961E13252EF11D884D09A5DA76453D90370A` |
| 精简服务端 | `Stronghold-Protocol-Server-v3.2.0-win-x64.zip` | 67,589,830 B | `8DDC9870C0269A6FFD44987DB68F2CFD159E5B5950C51427DBABB43774007653` |

- 命名由脚本固定：`scripts/make-windows-client.mjs`、`scripts/make-android-client.mjs`、
  `scripts/make-server-lite.mjs`；目录名照 `--out`，压缩包写到 `--out` 同级。
- Android 正式签名指纹 `68:9A:53:F1:DC:42:71:A5:0A:26:58:91:EE:BF:E1:AC:08:76:87:93:69:CE:5E:AA:EE:53:12:3A:42:03:31:DE`；
  发布前必须过 `apksigner verify --print-certs` 与 `zipalign -c -p 4`。
- 3.2.0 未生成 Windows 增量包（只出完整包）；3.2.1 未重打包。
- `3.2.2` 起的精简服务端包另行携带 `app\MANIFEST.json`，并额外出
  `Stronghold-Protocol-Server-v<版本>-win-x64-update.zip`（服务端增量包，见 [WINDOWS.md](WINDOWS.md) §7.1）。
  已发布的 3.2.0 / 3.2.1 完整包没有这份清单，仍可充当增量包的基线：服务器核对的是升级后的状态，不看基线包有没有清单。
- 3.2.2 只发服务端：完整包 `Stronghold-Protocol-Server-v3.2.2-win-x64.zip`（52,862,385 B，2,983 个文件 / 解压后
  150.0 MB）与增量包 `Stronghold-Protocol-Server-v3.2.2-win-x64-update.zip`（559,424 B，18 个文件，同时支持 3.2.0 与
  3.2.1 两个基线）。哈希与端到端验证记录只留在本地
  `enhanced-client-servers/02-增强版正式发布/v3.2.2/release-validation/v3.2.2-server.md`，不入 Git。
- 服务端增量包保留最近 2 个基线，已发布的完整包与增量包全部保留、不清理（客户端增量包才按主线验证后清理中间小版本）。

## 3.2.1 包含的修复

- 原生客户端「复制链接」改为玩家实际连接的 TCP 端点（	cp://host:port/?room=CODE），不再复制 WebView/Tauri 外壳自己的页面地址。
- 标题页登录列在手机上不再画滚动条（44px 触控热区与输入框角标画在盒子外，Android WebView 会为这几像素溢出画通栏滚动条）。
- 标题页的服务器地址框与博士代号框统一为 .field--lg，「应用」按钮跟同一把尺子，三者严格等高。
- 精简服务端打包改为按服务端真实 import 收缩运行时依赖（pp/node_modules 6,002 → 1,885 文件）。

## 3.2.0 包含的增强

### 原生客户端（Windows / Android）
- Windows 是 Tauri 便携包（**不生成安装器**），`client\` 必须与 `Stronghold Protocol.exe` 同层
  （`src-tauri/src/protocol.rs` 的 `client_root()` 先找 `resource_dir()/client`，再找 exe 旁的 `client`）。
- 启动可诊断：日志写到 `%LOCALAPPDATA%\Stronghold Protocol Enhanced\client.log`（回退 `%TEMP%`、exe 同目录），
  WebView2 配置目录固定并跟随 exe 旁（便携），首次创建失败会换一个干净目录重试。
- 没有内置服务器地址：地址只在标题页填写，缺地址时不发起 TCP 连接，标题页提示「请先填写服务器地址」。
- Android 原生桥同时接受 `report(id, event)` 与 `report({id, type, …})` 两种事件形状
  （安卓壳用后者；3.1.0 以来 Android 一直接不上就是这里），由 `test/native/bridge-contract.test.js` 保护。
- 素材：「素材」浮动按钮已移除（标题页负责下载/导入）；进入对局前由 `public/js/assetPreload.js`
  按本局内容集预取干员头像与立绘，网页端同样生效。

### 打包与服务端
- `npm run package:client:win` / `package:client:android` / `package:server:lite` 分别产出上表三件产物；
  玩家完整包（含素材）仍是 `npm run package`，不带素材的社区分享包是 `package:lite`。
- 精简服务端包不含任何素材文件，但保留 `data/assets.json` 清单（客户端据此请求素材）；
  启动器默认 HTTP `3000` + TCP `3001`、`SP_ASSET_INDEX=0`、单进程。
- 打包链细节见 `docs/WINDOWS.md` 第 7、8 节，原生改造的决策记录见 `docs/NATIVE-RECONSTRUCTION.md`。

## 验证状态（2026-10-19）

| 项目 | 结果 |
| --- | --- |
| HTTP 走查（桌面 1920×1080） | 8 步 / 失败 0 / 25.6 s；console 错误 0、页面异常 0、失败请求 0、4xx-5xx 0 |
| TCP 走查（3001） | 3/3：连接、ping→pong、hello→welcome |
| Android 走查（模拟器实装 APK） | 标题 → 协议选择 → 房间 → 简报 → 策略 → 战场，素材即时显示 |
| Windows 走查（打包 exe，普通权限） | 标题 → 模式选择 → 房间 → 简报 → 策略 → 战场 |
| 单元测试 | `docs-consistency` / `docs-paths` / `asset-preload` 36 pass；`test/native/*`、`connection`、`title-layout`、`client-static` 全绿 |
| i18n | `node tools/i18n.mjs check --all --strict`：四语言包各 2176 msgid / 100% / 0 missing |
| 原生兼容契约 | `node tools/check-native-compat.mjs` → OK |

**未验证 / 已知限制**

- 完整 `npm run ci` 未跑完：本机缺少 `SeCreateSymbolicLink` 特权，依赖符号链接的用例报 `EPERM`，
  另有并行构建下的超时；相关用例已单独复跑通过，但完整套件结论仍按「未通过」记录。
- 3.2.2 的完整 `npm test` 没有在放开限制的环境重跑（8,621 个用例里 89 个失败，均判断为本机 symlink/子进程/超时/
  性能阈值）：下一次生成完整包时按 `RELEASE-POLICY.md` 验证清单补跑，全过则把 3.2.2 的结论记为正常，未过照实报告。
- 上游 `0.3.2` 尚未打标签，增强版 `3.2.0` 的「上游基线」指 `upstream/master` 的 `c9d804f4`。
- Windows 增量包（`--update`）本轮未生成。

## 构建与自检

```bash
node tools/doctor.mjs          # 环境与素材自检
npm run release:check          # 版本一致性（上游基线首次发布用 node tools/release-policy.mjs --mainline）
npm run release:sync -- 3.2.3 --code 34   # 一处写 7 个文件版本号与 androidVersionCode
node tools/check-native-compat.mjs
node tools/i18n.mjs check --all --strict
node --test test/docs-consistency.test.js test/docs-paths.test.js
npm run package:client:win     # Windows 便携客户端（需 Rust MSVC + 已构建的 release exe）
npm run package:client:android # 收集已签名的 release APK
npm run package:server:lite    # 精简服务端（不含素材）
npm run package:server:update -- --from <旧包>,<旧包>   # 服务端增量包（覆盖最近 2 个基线）
```

## 前端截图自检（不打包）

改 CSS 或布局时不必走「打包 → 装机 → 截图」：

```bash
npm start                                                    # 另开一个终端，本地服务端在 3000
node scripts/shots.mjs --name title --url http://127.0.0.1:3000/
node scripts/shots.mjs --name title --url http://127.0.0.1:3000/ --compare test/e2e/out/shots
```

- 输出 `test/e2e/out/shots/<名字>.png`，同时报 HTTP 状态、页面标题、控制台/请求错误和横向溢出（`scrollWidth > clientWidth`）。
- `--compare <目录>` 与上一版逐像素比，给出不同像素数与 `<名字>.diff.png`（差异标红、其余压暗）；与 `--out` 指向同一目录时，比的是「上一次 vs 这一次」。
- 有控制台错误、横向溢出或与基线有差异时退出码为 1，可以直接当门禁。
- 其它选项：`--size 1280x720`、`--wait 4000`（多等动画/素材）、`--full-page`、`--json`。
- 它自己以 `--headless=new` 起本机 Chrome，再用 CDP 连它的调试端口（不用管道），所以需要 Chrome 或 `CHROME_PATH`。**在 DSH 沙箱里 Chrome 要建 Mojo 命名管道，会启动失败**，需对该条命令放宽权限或在沙箱外运行。

## 按改动挑测试

测试有 870 个文件，全量跑很慢。改完代码先让工具按改动挑：

```bash
node tools/affected.mjs                 # 相对 origin/ds-enhanced-mode 的全部改动
node tools/affected.mjs --uncommitted   # 只看工作区（对比 HEAD）
node tools/affected.mjs --staged        # 只看已暂存
node tools/affected.mjs --run           # 挑出来顺手跑掉
node tools/affected.mjs --json          # 给脚本用
```

- 判定方式：扫全部 `test/**/*.test.js` 的 import，建「文件 → 引用它的测试」反向表；改到哪个源文件，就跑引用了它的测试。
- Rust（`src-tauri/`）、文档（`docs/`、`*.md`）、界面（`public/css`、`ui/`、`*.css`）分别提示对应的门禁命令，不混进 Node 测试清单。
- **会自动升级为全量**：改了 `package.json` 等根配置；改了 `shared/`、`server/`、`public/js/` 却没有测试引用（可能是测试按路径读文件，索引看不到）；有文件无法归类；挑出的测试超过总量一半。
- 宁可多跑不可漏跑；它只影响「本地先跑哪些」，合入前的 `npm run ci` 仍是全量。

跑单个测试请用 `node test/<文件>`，不要用 `node --test <文件>`——后者要 spawn 子进程，受限沙箱里报 `spawn EPERM`。

改动历史见 `CHANGELOG.md`。
