# Changelog

## v0.4.7 (Build 18) - 2027-01-02

### 中文说明
- **彻底修复个人 Apple ID 登录（`-29004` / `-20970`）与登录掉帧**：
  - 对齐 Apple 最新环境校验规则，修复近期个人 Apple ID 登录高频出现 `-29004` 与 `-20970` 报错的问题，并接入官方默认验证节点 `ani.ouro.us.ci`（首次登录遇旧凭据自动无感刷新，不再需要反复手动重置）。
  - 隔离登录状态重绘范围、为大型软件源目录增加内存缓存，并将未固定应用的批量签名调整为后台静默执行，彻底消除 Apple ID 登录与验证码输入期间的明显掉帧。
- **修复连续安装误报「未开回环」并强化免回环 / 回环通道可靠性**：
  - 升级协议级本地回环探测，不再被 Egern / Shadowrocket / Clash 等代理 TUN 虚拟网卡误判；严格按配对格式匹配免回环直连与本地回环通道，避免同时存在两份配对文件时错配端口。
  - 在 Rust 底层通道补齐安装结束 `StopSession` 优雅关闭与瞬断自动二次探活跨通道兜底，彻底解决连续安装第 1 次成功、第 2 次误报「未开回环」的问题。
- **新增同账号 SideStore / AltStore 已装应用原位接管与统一续签**：
  - 通过 SideStore / AltStore / iloader 安装 `OuroApp-Universal.ipa` 并登录同一个人 Apple 账号后，Ouro 现直接复用当前正在运行的 `app.ouro.host.<TeamID>` 标识且按需注册桌面空壳，**不再多消耗免费 App ID 名额**，点击「立即续签」直接续签当前运行中的 Ouro 主程序。
  - 个人账号导入 `.ipa` 时自动匹配同账号已有的 `<原标识>.<TeamID>`，原位无损覆盖（保留全部数据、**0 新增 App ID**）并自动纳入 7 天统一续签；「已签应用」页同步自动发现同账号其他工具已装应用并提供一键「接管续签」入口；`App ID 明细` 页脚清晰区分「7 天 App ID 额度冷却释放」与「应用实际剩余有效期」。
- **自备证书体验升级：官方 300 MB 高速直装专线、单环境精简 UI 与扩展自适配**：
  - 根据本机安装方式自动识别「定制证书」或「个人 Apple 账号」环境，呈现更克制清爽的单环境界面与首屏免滚动「安装通道」；接入自建 300 MB 免配置官方直装专线 `sign.ouro.us.ci`（暖连接池 + 免重复压缩，传输大幅提速）、9 分钟「再次唤起」横幅、官网 `/cert` 一键同步证书（`ouro://import-cert`）、智能签名配方记忆与 12 小时静默 OCSP 巡检。
  - 修复部分自备/开发者证书更新 Ouro 自身时因内置扩展不匹配报错的问题（单 App ID / 非匹配前缀证书自动剥离扩展，跨团队覆盖前置明确提示）；统一离线本机直装的系统信任校验逻辑，确保自检通过即可直接安装；同步修复设置页顶部设备标识卡片换行、Tab 栏选中态丢失与多余默认夹具等问题。

### English
- **Fixed Personal Apple ID Sign-In (`-29004` / `-20970`) & Eliminated Login Frame Drops**:
  - Updated Apple environment verification headers and serial normalization to resolve recent `-29004` and `-20970` sign-in errors, backed by the default `ani.ouro.us.ci` verification node with automatic one-time credential refresh.
  - Isolated sign-in progress state into its own `@Observable` store, added in-memory caching for large software source catalogs, and deferred bulk background vault re-signing so signing in stays smooth at 120Hz.
- **Fixed False "Loopback Offline" Errors on Consecutive Installs**:
  - Replaced bare TCP probes with protocol-verified loopback probing immune to proxy TUN false positives, strictly matched classic vs. wireless pairing records to their respective transports, added graceful Rust `StopSession` teardown, and enabled automatic pre-upload second-chance & cross-transport failover.
- **SideStore / AltStore Same-Team Host Adoption & App Takeover Co-Renewal**:
  - When Ouro is sideloaded via SideStore / AltStore / iloader under the same personal Apple Team (`app.ouro.host.<TeamID>`), Ouro now adopts the running Bundle ID directly and provisions desktop stubs lazily on demand—burning zero extra App IDs and genuinely renewing the running Ouro app.
  - Personal standalone IPA imports automatically match existing `<bundleID>.<TeamID>` App IDs in place (zero extra App IDs, 100% data preserved) and enroll them into Ouro's unified 7-day renewal; **Signed Apps** now detects external same-team apps with a 1-tap **Take Over** button, and **App ID Details** clearly distinguishes Apple's 7-day App ID creation cooldown from actual app validity.
- **Zero-Setup 300 MB Official Direct-Install Relay, Streamlined Auto-Detected UI & Custom Cert Fixes**:
  - Automatically detects Certificate vs. Personal signing environment for a calmer, clutter-free UI with 1-screen **Install Channel** settings; connects to the 300 MB zero-setup official relay `sign.ouro.us.ci` (warm connection pool + fast ZIP passthrough), adds a 9-minute cloud OTA **Reopen** banner, 1-tap `ouro://import-cert` sync from `/cert`, smart signing recipe memory, and 12-hour quiet OCSP checks.
  - Automatically strips incompatible `.appex` extensions when signing with single-App-ID or non-matching prefix custom certificates, adds cross-Team self-overwrite preflight guards to OTA tracks, aligns offline local OTA host resolution with real system trust evaluation, and fixes Settings top-card wrapping, tab selection visuals, and redundant fixture clutter.

## v0.4.6 (Build 17) - 2026-12-29

### 中文说明
- **彻底修复自备证书导入闪退弹窗与文件夹无法选中的问题**：
  - 修复导入 `.p12` / `.mobileprovision` / `.zip` 证书包报错时弹窗直接静默关闭且不显示错误原因的问题；现在会在导入页内清晰弹出具体提示，精准区分「需要填写证书口令」与「证书口令不正确」，且口令出错时不再丢弃已选压缩包，填入正确口令即可直接重试。
  - 将自签环境下无法点击的「文件夹导入」升级为自签完全可用的 **「多选文件导入」**（一次多选 `.p12` + `.mobileprovision` + 密码文件），并在「分别选文件」新增可选「读取口令文件（选填）」；同时升级密码提取引擎，支持无扩展名口令文件（如 `密码`、`口令`、`password`、`pwd`）。
- **新增通用第三方侧载版 `OuroApp-Universal.ipa` 与同版本一键原地升级完整版**：
  - 针对 SideStore、iloader、AltStore、Sideloadly 等部分外部工具安装含扩展的完整版偶发报错（如无法注册 `OuroRunner.appex` 或免费额度受限）的场景，本次 Release 同步提供零扩展单 App ID 的 **`OuroApp-Universal.ipa`**。
  - 安装通用版进入 Ouro 后，只需在应用内直开组件提示中轻点 **「下载完整版原地覆盖启用」**（支持同版本原地覆盖），即可通过 Ouro 自研签名引擎直接补齐全部扩展能力。
- **个人 Apple 账号与企业 / 自备证书全面双模并存**：
  - 在「续签 / 证书」页顶部新增 `[ 个人账号 | 企业 / 自备证书 ]` 快速切换栏，无需反复进设置切换。
  - 首页「我的应用」与「已签应用」列表同时展示个人账号已签应用、桌面常驻应用与企业/自备证书已签应用，不再因切换模式隐藏另一侧应用；各应用的重签、安装与管理操作均自动按其所属签名方式独立执行。
  - IPA 导入配置页新增 `[ 容器导入 | 证书安装 | Apple ID 安装 ]` 三选一快捷方式，单次导入即可自由指定安装途径。
- **「发现」页全面升级：专属图标、软件源自动分类与万级目录分页**：
  - 为「发现」底栏定制与其余三项体量统一的纯净放大镜矢量图标，并重构「发现」页顶栏遥测条、横向来源胶囊筛选、独立「管理订阅源」抽屉与横向卡片化「源动态」。
  - 为未自带分类字段的大型第三方软件源新增多字段解析 + 智能自动归类（社交、影音娱乐、实用工具、游戏、摄影修图、阅读资讯、效率办公等），并对超大型源（如上万款应用）启用 120 项分页按需加载，彻底消除滑动卡顿与分类缺失。
- **无线配对序列号标识化 & Apple ID 登录一键换线重试**：
  - 优化无线配对设备标识，在系统「设置 › Apple 账户 › 设备」中清晰呈现 `OUROPAIRING0` 序列号，替代原先无意义的 `AAAAAAAAAAAA`，便于日常识别与管理。
  - Apple ID 登录若遇环境校验或握手异常，弹窗直接提供 **「切换线路并重试」** 一键按钮，自动轮换至下一条内置验证线路并重试登录；同步优化「固定到主屏幕」页说明文案，清晰区分独立主屏幕应用与零额度桌面快捷方式。

### English
- **Fixed Silent Certificate Import Dismissal & Self-Signed Multi-File Import**:
  - Fixed an issue where importing a `.p12`, `.mobileprovision`, or `.zip` certificate bundle silently dismissed the import sheet and hid error messages when the password was missing or wrong; errors now display cleanly inside the sheet, distinguish missing vs. wrong password, and preserve selected ZIP archives for immediate retry.
  - Replaced the self-signed-incompatible folder picker with a reliable **Multi-File Import** mode (select `.p12`, `.mobileprovision`, and password file together in one pick), added an optional password file picker in **Select Separately**, and supported extensionless password files (`password`, `pwd`, etc.).
- **Added Universal Sideload IPA (`OuroApp-Universal.ipa`) & Same-Version In-Place Full Upgrade**:
  - Releases now include **`OuroApp-Universal.ipa`** (zero app extensions, 1 free App ID) for 100% compatibility with third-party sideloaders such as SideStore, iloader, AltStore, and Sideloadly.
  - Once inside Ouro, tap **Download Full Version to Overwrite In Place** (supports same-version component upgrade) to restore the full in-app container runner and Dynamic Island extensions using Ouro's own on-device signer.
- **Full Side-by-Side Coexistence of Personal Apple ID & Custom Certificate Modes**:
  - Added a quick `[ Personal Account | Enterprise / Custom Cert ]` segmented switcher at the top of the **Renew / Certificates** tab.
  - Both Home and **Signed Apps** now display Personal-signed apps, pinned apps, and Certificate-signed apps together without hiding the other authority, and per-app actions automatically use each record's own signing authority.
  - Added a 3-way `[ Container | Certificate | Apple ID ]` selector right on the IPA Import sheet.
- **Discover Tab Redesign, Auto-Categorization & 20,000-App Catalog Pagination**:
  - Crafted a bespoke pure-outline magnifying glass vector icon for **Discover**, paired with a streamlined telemetry bar, horizontal source pills, a dedicated **Manage Sources** drawer, and horizontal **Source News** cards.
  - Added multi-key category parsing + smart fallback categorization for large uncategorized repositories, and 120-item incremental pagination so catalogs with 15,000+ apps stay silky smooth.
- **Identifiable Wireless Pairing Serial (`OUROPAIRING0`) & 1-Tap Sign-In Route Switch Retry**:
  - Replaced upstream's hardcoded `AAAAAAAAAAAA` RemotePairing serial with `OUROPAIRING0` so Ouro's wireless pairing entry is easy to recognize in `Settings › Apple Account › Devices`.
  - Added a 1-tap **Switch Verification Route & Retry** button directly in Apple Sign-In error alerts when encountering environment mismatch or handshake errors, and clarified Home Screen pinning vs. quota-free shortcuts copy.

## v0.4.5 (Build 16) - 2026-12-26

### 中文说明
- **新增个人开发证书免吊销复用（兼容 SideStore 一键读取与 `.p12` 导入）**：
  - 个人 Apple 账号登录遇到云端开发证书名额已满时，不再强制吊销旧证书；新增「从 SideStore 一键复用」与「导入已有个人证书（`.p12`，支持无密码文件）」选项，复用后可与 SideStore 等工具长期共存、互不使已签应用失效。
  - 「设置 › 签名证书」在尚未激活本机证书时同样常驻共享复用入口，便于多工具或多设备平滑迁移。
- **修复免回环直连下个人模式「续签」误报回环阻断**：
  - 仅导入经典配对并连接 Wi-Fi 或个人热点时，个人模式「续签」页通道检测现准确识别为「免回环直连已就绪 / 热点免回环已就绪」，不再被「本地回环 VPN 尚未开启」拦截而无法点击续签；未连 Wi-Fi / 热点时也会明确提示开启热点或回环工具，并注明 JIT 调试仍需搭配本地回环 VPN 与无线配对。
- **免费个人账号固定到主屏幕自动带入容器数据与登录态**：
  - 首次将容器应用固定到主屏幕时，Ouro 自动把当前分身的本地数据与登录凭据安全迁移至主屏幕应用（7 天续签与版本刷新默认保留桌面已有新数据不覆盖；刷新同一应用时也可手动开启「用容器最新数据覆盖主屏幕」按需同步）。
- **根治 QQ 等应用容器内启动报重复加载路径失败，并修复手填应用标识被回退**：
  - 修复部分应用（如 QQ）改写运行路径后产生重复库搜索路径导致无法打开的问题，已导入旧包再次点击时也会自动无感原地修复，无需重新导入。
  - 修复工作区与导入页手动修改应用标识（Bundle ID）后被强制追加个人后缀或回退为旧标识的问题：用户手动填写的标识现一律严格生效，修改标识重签后自动迁移备注/置顶并清理旧工作区残留文件。
- **精简并扁平化「设置」与「安装通道」层级**：
  - 移除多余的中间汇总页，在「设置」中直接并列呈现「证书库 / 签名证书」「安装通道 / 安装与续签通道」「签名与导入偏好」；将无线配对、免回环直连、离线本机安装信任与自定义在线节点收拢至唯一的「安装通道」页面，消除循环跳转与多处重复入口。

### English
- **No-Revoke Personal Certificate Reuse (SideStore One-Tap & `.p12` Import)**:
  - When a personal Apple ID hits its active cloud certificate limit, Ouro now offers **Reuse from SideStore** and **Import Personal Certificate (`.p12`, including passwordless files)** so Ouro and SideStore can coexist without revoking each other's apps.
  - Cross-tool and multi-device certificate reuse options are also always available in **Settings › Signing Certificates**.
- **Fixed Zero-VPN Direct Being Blocked on Personal Renew Tab**:
  - When a classic pairing file is active over Wi-Fi or Personal Hotspot, Personal mode's **Renew** diagnostics now report **Zero-VPN Direct Ready / Hotspot Zero-VPN Ready** instead of blocking renewal with a false local loopback VPN error, while clearly noting that JIT still requires local loopback VPN + wireless pairing.
- **Home Screen Pins Automatically Carry Over Container Data on Free Accounts**:
  - Pinning a container app to the Home Screen on a free personal account now migrates that clone's existing app data and sign-in state on initial pin (while 7-day renewals preserve newer Home Screen data by default, with an optional toggle to overwrite Home Screen data when refreshing the same app).
- **Fixed Duplicate Library Path Launch Failures (e.g. QQ) & Manual Bundle ID Overrides**:
  - Deduplicated library search paths during patching and added automatic in-place self-healing on launch so previously imported apps like QQ open cleanly without re-importing.
  - Respected explicitly entered custom Bundle IDs verbatim instead of forcing a personal suffix, cleared stale signed caches on edit, and migrated workspace notes/pins cleanly when changing an app's Bundle ID.
- **Flattened Settings & Unified Install Channel Navigation**:
  - Removed the redundant intermediate settings hub so Certificates, Install Channel, and Signing Preferences sit directly under **Settings**, and consolidated wireless pairing, zero-VPN direct, offline direct-install trust, and custom online nodes into one authoritative **Install Channel** screen with zero circular navigation.

## v0.4.4 (Build 15) - 2026-12-25

### 中文说明
- **新增付费 / 解锁码软件源完整支持**：
  - 兼容主流付费解锁软件源格式（自动解析 `payURL`、`unlockURL`、`message`、`sourceicon` 及单应用 `lock: "1"` 锁定态），保留完整目录展示而不再静默隐藏。
  - 在「发现」页与「应用详情」页提供清晰的「需解锁 / 已解锁」徽标、行内「解锁」按钮与原生居中解锁弹窗（支持直接填写解锁码验证或一键前往源站获取解锁码），验证通过后自动记住解锁状态并在后续刷新时持续同步解锁目录。
- **工作区「全部安装 / 批量安装」全面支持双模式**：
  - 「已签应用」页现支持在**个人 Apple 账号模式**与**企业/自备证书模式**下使用多选「批量安装」，并在「待安装 / 已卸载保留配置」分组顶部提供一键「全部安装」入口，同时展示实时批量安装进度与完成汇总。
- **经典免回环配对文件支持独立导出，并修复仅经典配对设备识别问题**：
  - 「无线信任」「设置 › 签名与通道设置」与「续签」页均支持单独导出经典免回环配对文件（`Ouro-Classic-Pairing.mobiledevicepairing`），便于跨工具复用或备份。
  - 修复 iOS 26 及以下设备在仅导入经典免回环配对文件时，登录或签名提示「无法读取设备信息」的问题；同步补齐冷启动状态识别、个人签接管迁移与 JIT 通道回退。
- **繁体中文地区显示与通道「检测」即时反馈修复**：
  - 补齐宿主与扩展的繁体中文（`zh-Hant`）本地化资源与语言识别，修复台湾/香港等繁体中文设备自动回退英文界面的问题。
  - 优化「无线信任 › 验证通道连通性」后的「检测」按钮交互：点击立即呈现清晰加载态，完成后触发震动反馈、弹出页内轻量提示并将行内按钮切换为绿色 `✓ 已通过`（或红色 `重试`）状态胶囊。
- **Apple App ID 报错纠偏与容器内登录运行时加固**：
  - 区分 Apple 服务返回码 `9401`（该应用标识已被其他开发者全局占用）与 `9120`（本周 10 个 App ID 额度已用完），不再将标识冲突误报为本周额度不足；个人账号下若自定义标识与原 App Store 标识完全相同，自动追加专属后缀避免冲突。
  - 加固应用内容器扩展（`OuroRunner.appex`）前台运行态兼容性：将客体读取的 `UIApplication.applicationState` 规范修正为活跃状态，在客体及内嵌动态库加载后重断言 `CloudKit` 空桩防护，避免扩展内 `WKWebsiteDataStore` 阻塞，改善部分第三方客户端（如 `VVebo`）在容器内短信验证码登录卡转圈的问题。

### English
- **Paid & Unlock-Code Software Sources**:
  - Added full support for unlock-code software sources (`payURL`, `unlockURL`, `message`, `sourceicon`, and per-app `lock: "1"` entries), preserving locked catalogs instead of dropping entries.
  - Added "Locked / Unlocked" badges, inline "Unlock" buttons, and a native centered unlock alert in **Discover** and **App Details** (with optional 1-tap source unlock link); verified unlock codes are persisted and automatically reused on future refreshes.
- **Dual-Mode "Install All" & "Batch Install" for Signed Workspaces**:
  - Upgraded **Signed Apps** multi-select **Batch Install** and added a 1-tap **Install All** header button for pending/archived apps across both **Personal Apple ID** and **Custom Certificate** modes, complete with a live batch progress section.
- **Independent Classic Pairing Export & Classic-Only Device Detection Fix**:
  - Added independent export for classic zero-VPN pairing files (`Ouro-Classic-Pairing.mobiledevicepairing`) across **Wireless Trust**, **Settings**, and **Renew**.
  - Fixed "Could Not Read Device Info" on iOS 26 devices that only imported a classic pairing file, and ensured cold-start status, personal-host takeover handoff, and JIT probing all recognize classic-only records.
- **Traditional Chinese (`zh-Hant`) Support & Instant Connectivity "Check" Feedback**:
  - Bundled `zh-Hant.lproj` across the host app and extensions and prioritized `AppleLanguages` so Traditional Chinese devices display Chinese instead of falling back to English.
  - Added a perceptible spinner, haptic feedback, in-sheet toast, and inline green "Verified" / red "Retry" pill to the **Verify Connectivity** check button in **Wireless Trust**.
- **Accurate Apple App ID Error Classification & In-App Container Login Hardening**:
  - Separated Apple Portal `9401` (global App ID collision) from `9120` (weekly 10-App-ID quota limit) so identifier collisions are no longer misreported as quota exhaustion, and automatically append the personal team suffix if a custom identifier matches the original App Store Bundle ID.
  - Hardened the in-app ExtensionKit runner (`OuroRunner.appex`) by reporting `.active` for `UIApplication.applicationState` in foreground, re-asserting the `CloudKit` compatibility guard after guest/dylib loading, avoiding extension `WKWebsiteDataStore` stalls, and pre-creating `Library/Cookies` to resolve third-party login spinners (such as `VVebo` SMS verification).

## v0.4.3 (Build 14) - 2026-12-24

### 中文说明
- **应用内直开后台回收无感自动重连**：
  - 修复在应用内运行容器应用后切到后台一段时间再返回 Ouro 时，系统正常回收扩展子进程却误报「应用中断」弹窗的问题；现在切回前台会自动静默恢复并拉起客体应用，同时在进入后台前自动同步落盘隔离配置。
  - 若前台运行中确实发生异常中断，弹窗新增「重新打开」一键重试入口。
- **主屏幕常驻「免目录授权即装即开」**：
  - 针对免费个人账号（系统「文件」App 不显示 `我的 iPhone › Ouro` 目录的场景），固定到主屏幕现默认直接内嵌客体应用并提示「免目录授权即装即开」，彻底消除首次点击桌面图标卡在授权选择目录的问题；旧书签失效时自动回退至内嵌副本。
- **容器运行时登录转圈与退出异常加固**：
  - 加固容器内 `CloudKit` 兼容层，所有异步操作与回调均立即以未登录状态规范完结，彻底消除依赖 CloudKit 的应用（如部分第三方客户端登录页）永久转圈或退出时触发异常信号的问题；同步为 `WKWebsiteDataStore` 补充主线程保护，并增强虚拟钥匙串对现代数据保护查询键、默认访问组与忽略大小写查询的兼容。
- **App ID 剩余额度权威对账与多扩展前置预检**：
  - 直接对齐苹果服务端返回的每周真实可用额度，并在「App ID 明细」页清晰说明处于 7 天滚动冷却期内的已消耗名额，避免出现页面显示有余量却安装被拒的困惑。
  - 独立签名安装含多个扩展的应用前，先一次性校验「主应用 + 扩展」所需总数，余额不足时直接拦截并提示改选「仅保留主应用」，绝不先消耗主应用名额再半途失败；同时个人账号默认不再附加随机后缀占用多余额度。
- **免电脑安装（OuroBoot v0.2.19）同步适配直开扩展**：
  - 同步升级 `OuroBoot` 至 `v0.2.19` 与机内签名引擎，完整支持重写与签名 `Extensions/OuroRunner.appex` 应用内直开扩展（若系统拒绝则自动回退精简版重试），彻底修复 `a-Shell mini` 安装时偶发的 `IXErrorDomain Code=8` 报错。

### English
- **Seamless Auto-Reconnect After Background Reclamation in In-App Runner**:
  - Fixed a false "App Interrupted" alert when returning to Ouro after iOS reclaims the backgrounded in-app runner extension process—Ouro now silently restores the guest app on foreground resume and flushes isolated preferences before entering background.
  - Genuine foreground crashes now also include a 1-tap "Reopen" button directly on the alert.
- **Zero-Folder-Picker Home Screen Pins on Free Personal Accounts**:
  - When system Files visibility is disabled for external Share import compatibility, pinning an app to the Home Screen now embeds the guest directly and displays a clean "Launch Without Folder Authorization" indicator instead of prompting for a hidden `On My iPhone › Ouro` folder; stale folder bookmarks automatically fall back to the embedded bundle.
- **Container Login Spinner & Virtual Keychain Hardening**:
  - Upgraded the container `CloudKit` compatibility stub to asynchronously complete all operations and callbacks with `CKErrorNotAuthenticated` instead of dropping them, preventing indefinite login spinners and exit-time continuation traps; added a main-thread guard for `WKWebsiteDataStore.dataStoreForIdentifier:` and broadened virtual Keychain matching for data-protection query keys, default access groups, and case-insensitive lookups.
- **Authoritative Weekly App ID Quota & Multi-Extension Preflight**:
  - Reconciles Apple's authoritative server-side `availableQuantity` and displays 7-day rolling cooldown consumption in **App ID Details** so remaining quota always matches Apple's enforcement.
  - Standalone installs now preflight the combined count of main app + extensions before registering any new App ID (zero wasted quota on shortfall, with clear guidance to switch to Main App Only), and personal accounts no longer append random suffixes that burn extra IDs.
- **OuroBoot v0.2.19 & Signer Support for ExtensionKit Runners**:
  - Updated `OuroBoot` (`v0.2.19`) and the on-device signer to rewrite and sign `Extensions/OuroRunner.appex` and `.appextensionpoint` definitions (with automatic strip fallback if rejected), resolving `IXErrorDomain Code=8` during no-PC `a-Shell mini` installs.

## v0.4.2 (Build 13) - 2026-12-24

### 中文说明
- **新增免回环直连通道（导入经典配对凭据后免开 VPN 安装与续签）**：
  - 全新支持免回环直连传输，导入一次本机经典配对凭据后，无需开启 LocalDevVPN 或配置代理回环即可在 Wi-Fi 下直接完成个人账号安装与 7 天免电脑续签，同时完整保留原有回环通道并支持自动回退。
  - 在「设置 › 通道与签名偏好」与「无线信任」页新增「优先使用免回环直连」显式开关，将「本机无线配对」与「免回环经典配对」拆分为独立可管理分区（支持单独更换或移除），并实时展示双通道连通状态；同步加固本机离线 HTTPS 直装通道并优化独立安装失败诊断日志。
- **系统级容器运行时全面加固（彻底修复 VVebo 等多场景 / 早期 SDK 应用崩溃与白屏）**：
  - 针对第三方多场景 UIKit 应用（如 `VVebo`）及早期 iOS 13–18 SDK 应用进行通用级运行时加固：补齐应用内直开模式下的 `UIApplication.shared.delegate` 代理转发、过滤扩展加载占位窗防止弹窗误挂、全路径窗口自动挂载前台活跃场景、修复 iOS 26/27 宿主下启动早期触发 `UIScreen` 外观变更引发的崩溃、对冷启动窗口可见前过早触发的模态弹窗自动延后安全呈现以根治白屏，并补全扩展模式标准应用生命周期通知。
  - 实测 `VVebo`（应用内直开 + 独占模式）、`HotCards`、`WCLab`、`WQ Files` 全部稳定运行、0 崩溃。
- **文件工作台与整机备份体验升级**：
  - 文件工作台新增「应用库」与「全部文件」视图并支持智能落地，快速浏览与管理已导入应用目录；修复免费账号固定到主屏幕时的偶发死锁问题。
  - 「备份与还原」页现直接列出本机已有 `.ourobackup` 完整备份归档，支持点击一键还原，无需反复到系统「文件」中手动翻找。

### English
- **Zero-VPN Direct Install & Renewal Channel (No Loopback VPN Required)**:
  - Added full zero-VPN direct transport: import a classic device pairing record once to install and auto-renew personal-account apps directly over Wi-Fi without turning on LocalDevVPN or configuring proxy loopback, with automatic fallback to the classic loopback tunnel whenever needed.
  - Added an explicit "Prefer Zero-VPN Direct Connection" toggle in **Settings › Install Channel & Signing** and **Wireless Trust**, split **On-Device Wireless Pairing** and **Zero-VPN Classic Pairing** into independently manageable sections (replace or remove each separately), and added live dual-channel status pills. Also hardened local offline HTTPS direct-install transport and redacted standalone-install error diagnostics.
- **Systemic Container Runtime Hardening (Fixes Multi-Scene & Legacy SDK Crashes / White Screens such as VVebo)**:
  - Hardened Ouro's container runtime across whole classes of UIKit/SwiftUI guest apps: added `UIApplication.shared.delegate` forwarding inside the in-app runner, isolated hidden runner loading windows from `UIApplication.windows` / `keyWindow` / `UIWindowScene.windows`, attached foreground `UIWindowScene` across all window display paths, guarded pre-scene `UIScreen.traitCollectionDidChange:` races on iOS 26/27 hosts, deferred premature cold-start `presentViewController:` calls made before `makeKeyAndVisible()` to eliminate white screens, and posted standard application/scene lifecycle notifications after in-app guest bootstrap.
  - Verified on iOS 27 across `VVebo` (both In-App Runner and Exclusive Mode), `HotCards`, `WCLab`, and `WQ Files` with zero crashes.
- **File Workbench & Backup Restore Enhancements**:
  - Added **App Library** and **All Files** views with smart default landing in the File Workbench, and fixed a rare deadlock when pinning apps to the Home Screen.
  - **Backup & Restore** now directly lists local `.ourobackup` archives stored on device for 1-tap restore without digging through the Files app.

## v0.4.1 (Build 12) - 2026-12-23

### 中文说明
- **根治多款第三方应用容器内启动闪退（`WCLab` / `HotCards` / `WQ Files` 等）**：修复容器运行时临时目录拦截的内存生命周期缺陷，彻底消除调用临时目录接口引发的启动 3 秒内闪退，实测 `WCLab`、`HotCards`、`WQ Files` 等均可在容器内稳定全屏运行；同步修复应用内直开子进程中断时可能连带主程序退出的并发问题，并增强崩溃偏移诊断记录。
- **应用内直开组件保留、诊断与自更新全链路修复**：
  - 修复包体检与修改导出遗漏 `Extensions/` 扩展目录的问题；个人账号模式下载更新 Ouro 时现自动配置为原地覆盖并保留应用内直开组件（0 额外 App ID 消耗）。
  - 若当前 Ouro 由外部签名工具安装导致直开组件未注册或被精简，首次点击容器应用时会弹出清晰引导，支持一键原地重签修复或通过内置更新覆盖修复。
  - 修复证书模式下使用单应用分发证书自更新 Ouro 卡在 71% 失败的问题（按通配符证书与单应用证书自动分流内置扩展），并补齐原地覆盖自身 88%+ 系统接管防误报。
- **Apple 账号登录 `-29004` 精准诊断与一键重置**：将 Apple 服务状态码 `-29004` 从「去系统设置验证」纠偏为「验证环境未同步」，不再触发冷却锁号，并在登录弹窗直接提供一键「重置本机验证身份」按钮。
- **证书天数统一、准备状态修复与全站震动气泡提示**：
  - 统一首页状态条与证书页圆环表盘的证书剩余天数计算口径，彻底消除两处相差 1 天的不一致。
  - 修复清空已签名应用列表后首页重新弹出「完成证书直签准备 2/3」的显示异常。
  - 将证书详情、安装包体检、局域网传输、软件源批量复制及本机加密直装自检通过等轻提示统一升级为底部自动消隐震动气泡，告别反复点击「知道了」。

### English
- **Fixed Container Startup Crashes Across Third-Party Apps (`WCLab`, `HotCards`, `WQ Files`, etc.)**: Resolved a container runtime memory-lifetime defect in temporary-directory interception that caused immediate `SIGSEGV` crashes within 3 seconds of launch; verified `WCLab`, `HotCards`, and `WQ Files` all launch cleanly in-app. Also fixed a Swift 6 XPC callback isolation crash when a child runner exits unexpectedly and enhanced crash-offset diagnostics.
- **In-App Runner Preservation, Repair Guidance & Self-Update Fixes**:
  - Updated IPA inspection and export pipelines to scan and preserve `Extensions/` app extensions alongside `PlugIns/`. Personal-account self-updates now automatically configure in-place overwrite while retaining the in-app runner (0 extra App IDs).
  - When an external sideloader strips or fails to register the in-app runner extension, tapping a container app now shows a one-time alert explaining why and offering 1-tap in-place re-sign or built-in update repair.
  - Fixed Certificate-mode self-updates failing at ~71% on single-App-ID distribution certificates by automatically stripping incompatible embedded extensions on non-wildcard certificates (while retaining them on wildcard certificates), plus 88%+ self-overwrite handoff protection.
- **Accurate Apple Sign-In `-29004` Diagnostics & One-Tap Identity Reset**: Reclassified Apple status `-29004` as a verification environment mismatch (instead of prompting iOS Settings account verification), exempted it from anti-lockout cooldowns, and added a 1-tap "Reset Local Verification Identity" action directly on the sign-in alert.
- **Unified Certificate Days, Readiness Persistence & Haptic Toasts**:
  - Unified remaining-day rounding between the Home status strip and the Certificate timepiece dial so both always show the exact same day count.
  - Fixed the "Complete Certificate Setup (2/3)" card reappearing after clearing the signed apps list.
  - Replaced modal "OK" copy and lightweight success alerts across Certificate Details, IPA Inspection, LAN Transfer, Source Export, and Local Direct-Install Self-Test with non-blocking, auto-dismissing haptic toasts.

## v0.4.0 (Build 11) - 2026-12-23

### 中文说明
- **应用内直接运行容器应用（免跳回主屏幕）**：在 iOS 26 / 27 上轻点容器内应用即可全屏直接运行，彻底告别弹回桌面再重新点开 Ouro 变身的繁琐流程；顶部悬浮极简控制胶囊支持自由拖动、一键切换全屏独占模式或退出返回 Ouro 主界面，并支持连续切换多款容器应用。同步加固容器兼容性（新增 CloudKit 空桩防闪退、孤立窗口自动兜底、Scene 配置自动补全与资源目录查找修复）。
- **个人自签版一键免重登无缝接管**：从分发证书版或电脑端安装版点击「一键安装个人自签版 Ouro」后，自动通过一次性加密通道无缝交接当前 Apple 账号会话、设备身份、个人签名证书、无线信任配对与主屏幕绑定账本，打开新版即自动跳过引导且无需重新登录；若原版本已导入容器应用，也会清晰展示数据迁移提示。
- **固定到主屏幕与 Ouro 共享数据开关**：固定应用到主屏幕时新增「与 Ouro 共享同一份数据」选项（默认开启）。免费个人账号仅需在首次打开时选择一次 `OuroVault` 目录，即可与 Ouro 容器内保持 100% 同一份应用数据；若偏好零弹窗独立数据，关闭该开关即可自动使用独立沙盒。
- **支持手机号 Apple 账号登录与精细报错诊断**：登录页现完整支持国内 11 位手机号（自动补全 `+86`）与 `+国家码` 格式的 Apple 账号；细化 Apple 服务常见错误码说明并在未归类响应中附带状态码，排查更直观。
- **检查更新、快捷指令续签与导入配置停留优化**：
  - 「设置 › 检查 Ouro 更新」已是最新时改为行内绿色「已是最新」与底部自动消隐轻量提示，不再弹出阻断式弹窗；应用内自更新卡片升级为全高界面并补充原地覆盖保留数据提醒。
  - 自动续签引导升级为系统原生「打开 URL」动作（支持 `ouro://renew?auto=1` 及个人自签专属链接），支持一键复制并直达「快捷指令」App。
  - 新增「导入 IPA 时停留在配置页」开关（默认开启，可在「设置 › 签名与导入偏好」或导入页内随时切换），外部「共享到 Ouro」与软件源下载后均可先核对名称、标识与插件再手动触发签名安装。
- **在线直装节点清理、吊销检测穿透与回环指南更新**：清理退役在线直装节点，为证书实时吊销检测补充物理网卡直连穿透以应对代理拦截；同步更新内置本地回环指南，明确标注 Shadowrocket 仅 `2.2.93`（App Store）或 TestFlight `2.2.94(3535)` 支持本地回环、Surge 新版（`6.2.0+`）已移除回环，并补充蜂窝网络干扰排查提示。

### English
- **In-App Direct Container Launch (No Home Screen Exit)**: Tap any container app on iOS 26 / 27 to launch it directly full-screen inside Ouro—no more exiting to the Home Screen and reopening Ouro to morph. A draggable floating pill lets you switch to Exclusive Mode or exit cleanly back to Ouro for consecutive app launches. Container compatibility is further hardened with `CloudKit` null-stub crash guards, orphan `UIWindow` rescue, automatic `UISceneConfiguration` completion, and asset/nib resource lookup hooks.
- **Zero-Re-Login One-Tap Personal Host Takeover**: Installing Personal-Signed Ouro from a distribution-signed or desktop-installed host now hands off your active Apple ID session, device identity, personal signing certificate, wireless pairing record, and Home Screen pin ledger over an ephemeral encrypted channel—open the new host directly to your workspace with zero re-login, plus a clear migration notice if your previous host had imported container apps.
- **Shared Vault Data Toggle for Pinned Home Screen Apps**: Pinning an app to the Home Screen now includes a "Share Data with Ouro" toggle (ON by default). Free accounts pick `OuroVault` once on first launch to share 100% of app data with Ouro's in-app runner, or toggle it OFF for a zero-prompt isolated sandbox.
- **Phone-Number Apple ID Sign-In & Refined Auth Diagnostics**: Sign in with 11-digit China mobile numbers (auto-normalized to `+86`) or international `+code` Apple IDs, backed by expanded Apple GSA error-code mappings and visible status codes on fallback errors.
- **Non-Blocking Update Checks, Native URL Shortcuts & Pause-on-Import**:
  - "Check for Ouro Updates" now shows a clean inline green "Up to Date" badge and auto-dismissing bottom Toast instead of a blocking alert; the self-update sheet is now full-height with a clear overwrite data-preservation note.
  - Auto-renewal Shortcuts setup now uses iOS's built-in "Open URL" action (`ouro://renew?auto=1` or your personal-host scheme) with 1-tap copy and direct launch into Shortcuts.
  - Added a "Pause on Configure Sheet When Importing IPAs" toggle (ON by default, available in Signing Preferences and inline on the import sheet) honored by external Share and software source downloads.
- **OTA Node Cleanup, Physical-Interface OCSP & Updated Loopback Guide**: Retired unreachable legacy OTA nodes and added physical-interface direct bypass for Apple OCSP revocation checks; updated the built-in Loopback VPN guide to reflect Shadowrocket (`2.2.93` or TestFlight `2.2.94(3535)` only), Surge (`6.2.0+` removed local loopback), and a cellular-data toggle troubleshooting tip.

## v0.3.5 (Build 10) - 2026-12-22

### 中文说明
- **根治覆盖更新后签名证书丢失或无法解密问题**：新增私有目录硬件保护密钥锚点并补全通配钥匙串访问组，确保跨工具或跨版本覆盖更新 Ouro 时已导入证书持久保留不丢失；如旧版本升级时钥匙串已被清除，也会给出清晰的重新导入提示。
- **修复免费个人账号固定到主屏幕（OuroStub）找不到目录的问题**：无需在系统「文件」App 中手动寻找「我的 iPhone › Ouro」，免费账号下固定到主屏幕时自动内嵌客体应用并使用独立沙盒目录，即装即用且 7 天续签保留数据。
- **容器运行时稳定性加固与启动诊断升级**：自动拦截未授权后台任务注册引发的崩溃、透传系统服务宿主标识并捕获完整异常根因；触发保护熔断时直接提供一键「以宿主标识重试」，首次从容器启动应用时补充一次性切壳说明。
- **清理缓存后导出已签安装包自动补签**：开启安装后自动清理缓存时，后续仍可直接点击「导出已签 IPA」，Ouro 将自动从保留的原始安装包快速重新签名并导出，不再报错拦截。
- **发现页分类切换优化与全 4 项底栏自由排序**：切换单个软件源时自动重置失效分类并保留分类栏与一键「显示全部分类」，过滤测试版幽灵分类；「设置 › 外观与布局 › 底栏设置」现支持将「发现」在内的全部 4 个底栏标签自由拖拽排序。
- **个人签云端证书吊销、配对文件直出与证书详情优化**：个人签「证书管理」为所有云端开发证书提供一键「吊销」按钮；证书页与设置页新增一键「导出本机配对文件」；证书详情自动剥离 Team ID 前缀，清晰展示并一键复制纯净 `Bundle ID`。
- **首页交互与证书页视觉打磨**：首页与已签列表已安装按钮统一精简为「已安装」（点击仍可直接重装），长按菜单改为「重新安装至主屏幕」，操作完成提示升级为底部自动消隐轻量横幅；证书页上部周期表盘紧凑化重构，首屏直接完整呈现「证书与直装体检」核心信息。

### English
- **Persistent Certificate Vault Across App Updates**: Mirrors a hardware-protected key anchor alongside Keychain and emits wildcard-compatible `keychain-access-groups` so imported signing certificates survive in-place updates across signing tools, with clear actionable recovery guidance if an older upgrade already cleared Keychain.
- **Zero-Folder Home Screen Pins (`OuroStub`) on Free Personal Accounts**: Eliminated the "On My iPhone › Ouro" missing-folder hurdle by embedding the guest app directly inside `OuroStub` with its own persistent sandbox vault on accounts without App Groups—launch immediately after pinning while keeping data across 7-day renewals.
- **Container Crash Guards, Diagnostics & First-Launch Clarity**: Intercepts unpermitted background task registrations that previously triggered `SIGABRT`, preserves host identity for Apple system XPC handshakes, captures readable `NSException` crash breadcrumbs, adds a 1-tap "Retry with Host Bundle ID" action on breaker alerts, and shows a one-time cold-switch explanation on first container launch.
- **Auto-Resign on Signed IPA Export After Cache Cleanup**: Exporting a signed IPA after post-install cache cleanup now transparently re-signs from the preserved original package without failing or resetting installed status.
- **Discover Category Filter Fixes & Full 4-Tab Bar Reordering**: Switching sources automatically resets stale categories, keeps the filter bar visible with a 1-tap "Show All Categories" recovery action, and filters beta-only ghost categories. Bottom tab bar customization now lets you reorder all 4 tabs including Discover.
- **Cloud Certificate Revocation, Direct Pairing Export & Clean Bundle ID**: Added visible 1-tap "Revoke" buttons for every cloud development certificate, direct "Export Device Pairing File" actions in Certificates and Settings, and Team-ID-stripped copyable `Bundle ID` display in certificate details.
- **Home Interaction & Compact Certificate Header Polish**: Unified installed pills to clean "Installed" (still taps to reinstall), updated context menus to "Reinstall to Home Screen", replaced blocking completion alerts with a lightweight auto-dismissing bottom Toast, and compacted the certificate timepiece header so diagnostics fit cleanly above the fold.

## v0.3.4 (Build 9) - 2026-12-21

### 中文说明
- **优化已订阅软件源链接展示**：智能识别 GitHub Raw、jsDelivr、Gist、GitLab、Gitee 与常见域名源，在「发现」页独立清晰呈现可读短路径（如 `GitHub · owner / repo / file.json`），彻底告别 `raw.githubusercontent.c...` 截断，并支持长按一键复制完整源链接。
- **支持一键隐藏「源动态」板块**：在「源动态」区标题右侧新增「隐藏」快捷入口，同时在「发现」页右上角 `+` 菜单及「设置 › 外观与布局」中提供持久化的「显示源动态」开关，隐藏后可直接将应用目录置顶首屏。

### English
- **Readable Software Source URL Formatting**: Automatically formats GitHub Raw, jsDelivr, Gist, GitLab, Gitee, and custom-domain repository URLs into concise, multi-line readable paths (e.g., `GitHub · owner / repo / file.json`) without clipping into `raw.githubusercontent.c...`, plus long-press context menu to copy the full URL.
- **Toggleable "Source News" Section**: Added a quick "Hide" action directly in the Source News section header alongside a persistent "Show Source News" toggle in the Discover `+` menu and **Settings › Appearance & Layout**, letting you bring the app catalog straight to the top.

## v0.3.3 (Build 8) - 2026-12-21

### 中文说明
- **修复容器内应用无法直接启动与异常提示模糊的问题**：启动前自动核验当前 Ouro 主程序的签名权限与本机证书一致性（识别分发证书受系统沙盒限制、以及外部工具安装导致与 Ouro 内部证书不一致两类常见原因），直接提供「一键安装个人自签版 Ouro」与「固定到主屏幕运行」指引；同步细化容器加载失败原因提示、优化旧版应用二进制保护页适配并自动补全内嵌动态库可执行权限。
- **容器启动默认返回主界面（不再锁死在上次应用）**：关闭容器内打开的应用并重新打开 Ouro 时，现在默认直接回到 Ouro 主界面，方便随时切换其他应用或管理分身；如需保持「每次继续上次打开的容器应用」，可在「设置 › 签名与通道设置」中按需开启。
- **首页已签名应用排版精简、状态按钮清晰分化与下拉联动查更**：精简已签名应用副标题避免长证书名被截断成 `...`；已安装应用右侧改为「重装」，待安装显示「安装」，检测到软件源新版后自动切换为高亮「更新」支持一键下载覆盖更新；首页下拉刷新现在会自动同步检测已启用软件源的新版本。
- **新增自定义底栏与设置页二级归类重构**：在「设置 › 外观与布局 › 底栏设置」中支持自定义底部主标签排列顺序，并可自由开关 iOS 26/27「滚动时自动收起底栏」；设置首页重构为清晰的二级归类结构（通道与签名偏好、文件与传输、外观与布局），顶层入口由 25+ 项精简至 12 项，清爽直观且零功能删减。
- **细节打磨**：导入与工作区改包页的「应用标识 / 自定义标识」旁新增清晰 `Bundle ID` 标注；本地回环指南补充 Loon 仅 `3.5.3` 版本支持本地回环说明。

### English
- **Fixed Container App Launch Failures & Diagnostic Clarity**: Preflight now validates both `get-task-allow` sandbox eligibility and certificate alignment between the installed Ouro host and locally signed container apps—catching distribution-signed hosts and external-sideloader certificate mismatches before launch with direct "Install Personal-Signed Ouro" and "Pin to Home Screen" actions. Also refines container load error messages, upgrades legacy `LC_DYLD_INFO_ONLY` guard-page patching, and ensures embedded libraries carry `0755` execute permissions after signing.
- **Non-Sticky Container Launch by Default**: Closing a container app and reopening Ouro now returns cleanly to the Ouro Home screen by default instead of trapping you in the last app; users who prefer resuming the previous container app can opt in under **Settings › Signing & Channels › Resume Last Container App**.
- **Cleaner Home Signed-App Rows & Pull-to-Refresh Update Checks**: Shortened Home signed-app subtitles so long certificate names no longer clip with `...`, differentiated trailing action pills (`Reinstall` vs. `Install` vs. highlighted `Update`), and hooked Home pull-to-refresh into enabled software sources so newly published versions appear immediately for 1-tap overwrite updates.
- **Customizable Bottom Tab Bar & Streamlined Settings Hierarchy**: Reorder the primary bottom tabs and toggle iOS 26/27 scroll-down tab bar minimization under **Settings › Appearance & Layout › Tab Bar**. Reorganized Settings into clean two-level hubs (Install Channel & Signing, Files & Transfer, Appearance & Layout), cutting top-level rows in half while keeping every feature one tap away.
- **Polish**: Added explicit `Bundle ID` labels next to app identifier inputs in import & workspace editors, and clarified that Loon local loopback is supported specifically in version `3.5.3`.

## v0.3.2 (Build 7) - 2026-12-20

### 中文说明
- **自更新默认原地覆盖 + 全局默认安装策略**：证书模式下应用内自更新默认锁定当前 Ouro 应用标识原地覆盖安装（完整保留所有应用数据、工作区与证书），同时在更新卡提供「覆盖当前 Ouro / 独立多开安装」切换；「设置 › 签名与导入偏好」新增清晰的「默认安装策略」分段设置（覆盖原应用 / 独立多开）。
- **个人免费账号自续签 95% 交接优化与防掉登录保护**：底层本机安装桥接放宽 80%+ 系统替换阶段停滞容忍上限至 150 秒并补齐 `PackageType`，续签/安装期间自动保持屏幕常亮并申请后台保活窗口，确保进度接近 90% 时切回主屏幕完成交接不断连；手动续签改为先校验本地回环通道再请求 Apple 服务，彻底避免 5G 蜂窝或回环未开时误触发会话失效导致掉登录；新配置默认开启「仅连接 Wi-Fi 时自动续签」，并明确快捷指令自动化手动创建提示。
- **多工具本地回环配置指南**：新增内置「本地回环配置」指南页，完整覆盖 **LocalDevVPN / StosVPN**、**Shadowrocket（2.2.93+ 包含路由 `10.7.0.1/32`）**、**Surge（回环模块）** 与 **Clash Mi（`loopback-address: 10.7.0.1`）**，支持一键复制与 Wi-Fi/90% 交接说明。
- **软件源格式兼容增强**：新增兼容 `{"appstore": [...]}` 数组及加密嵌套字符串软件源封装；遇到仅限第三方工具读取的私有加密密文源时，改为明确提示加密格式不兼容而非误报「软件源缺少应用列表」。

### English
- **In-Place Self-Update Overwrite & Default Install Mode**: Certificate-mode in-app self-updates now default to overwriting the currently running Ouro bundle identifier in place (preserving all apps, workspaces, and certificates) with an explicit Overwrite / Side-by-Side selector on the update sheet; added a clear "Default Install Mode" segmented control (Overwrite / Side-by-Side) in Signing & Import Preferences.
- **Personal Account 95% Self-Renewal Resilience & Session Protection**: Extended the local `installd` finalization stall window (80%+) to 150s with `PackageType = Developer`, enabled screen-awake + iOS `beginBackgroundTask` keep-alive so briefly returning to the Home Screen around 90% completes handoff cleanly, and moved loopback pre-checks before Apple Developer Portal calls so offline/cellular attempts never invalidate your cached session. Fresh installs now default "Auto-Renew on Wi-Fi Only" to ON with clearer Shortcuts automation guidance.
- **Multi-Tool Loopback VPN Guide**: Added a built-in Loopback Setup sheet covering **LocalDevVPN / StosVPN**, **Shadowrocket 2.2.93+** (`10.7.0.1/32`), **Surge** (loopback module), and **Clash Mi** (`loopback-address: 10.7.0.1`) with one-tap copy pills.
- **Improved Software Source Compatibility**: Supports top-level `{"appstore": [...]}` arrays and encoded string envelopes, and reports a clear proprietary-encryption notice instead of a misleading "missing app list" error on client-locked encrypted feeds.

## v0.3.1 (Build 6) - 2026-12-15

### 中文说明
- **修复个人 Apple 账号登录偶发/必现 503 无响应问题**：为 Apple 官方账号登录与设备初始化握手升级为纯 Swift 独立短连接 HTTP/1.1 通道（消除长连接与 HTTP/2 复用触发的边缘 `HTTP 503` 拦截），并在命中代理/网络 503 时自动经物理网卡（无线局域网 / 蜂窝网络）穿透直连救援，大幅提升个人免费账号一次登录成功率。
- **新增「固定线路 C · SideStore 节点」内置预设**：在「设置 › 验证线路」与登录页直接内置官方社区标准 V3 节点（`new.ani.sidestore.io`），无需手动输入地址即可自由固定选择（保持单节点锁定不自动轮换，保障账号安全）。
- **验证状态排版优化**：精简登录页与验证线路页的绿色检测状态文案并放宽换行限制，彻底消除延迟与指纹信息被截断成省略号的问题。

### English
- **Fixed Apple ID Sign-In `HTTP 503` Failures**: Upgraded Apple GrandSlam sign-in and device provisioning handshakes to use clean, isolated single-use HTTP/1.1 (`Connection: close`) TLS connections—eliminating edge `503` drops caused by Keep-Alive/HTTP/2 reuse—with automatic physical-interface (`Wi-Fi`/`Cellular`) direct-bypass rescue when TUN proxies trigger `403/502/503/504`.
- **Added Built-In "Fixed Route C · SideStore" Preset**: Pre-configured `new.ani.sidestore.io` as a selectable fixed V3 verification route in Settings and the sign-in sheet while strictly preserving single-node pinning (zero auto-rotation).
- **Refined Route Status Layout**: Shortened healthy probe status lines and expanded line wrapping so latency and device fingerprints are never clipped with ellipses.

## v0.3.0 (Build 5) - 2026-12-15

### 中文说明
- **持久化应用工作区与全量精细改包**：支持仅保存为工作区并随时无损更换新版底包，完整保留备注、置顶、手动排序、图标、扩展插件与全部改包开关；新增多选批量重签/导出/删除、移除应用跳转、修复白色与深色图标、游戏模式开关、最低系统版本/Build 号编辑、自定义配置键值、独立移除 Watch 伴侣包、内置扩展逐项勾选、仅修包导出 IPA/TIPA、压缩级别与自定义输出文件名模板。
- **证书全量权限体检与安装包深度体检**：证书库支持一键查看 X.509 摘要指纹、全量 30+ 项核心能力对照（已具备 / 未包含筛选）与本机设备授权高亮，支持从文件夹导入、导出标准 `.zip` 证书包及端到端离线加密存取码跨设备恢复；导入页与工作区一键深度体检安装包架构、加密态、内置扩展、内嵌框架与证书权限差异。
- **多目标插件注入、防闪退中控与依赖编辑**：支持将插件定向注入主程序、内置框架、应用扩展或托管至运行时插件加载中控（内置 3 秒闪退自动安全恢复与三指长按控制面板）；支持一键提取应用内第三方动态库、`.deb` 自动匹配关联应用、`.framework`/`.zip` 插件入库、越狱绝对路径自动重映射，以及可视化无损移除/修改主程序动态库依赖。
- **内置文件工作台、专业编辑器与无线传输**：新增内置文件工作台（流式哈希、加密 ZIP 解压与打包、逐文件勾选清理），内置二进制/XML Plist 可视化编辑、4 KiB 流式十六进制编辑与图片资源浏览器；支持一键开启局域网 HTTP 网页传文件与 WebDAV 服务端、连接远程 Alist/NAS 网盘，以及非阻塞后台处理队列、灵动岛实时进度同步与统一下载管理中心。
- **多节点测速直装、原生搜索「发现」与安全体验**：新增多节点测速在线直装（自动优先低延迟并支持无缝离线回退）；接入 iOS 26/27 原生 Liquid Glass 搜索位「发现」支持跨源全局搜索、加密软件源与多链接批量订阅及单源启停；新增默认启动页、自由强调色盘、`.ourobackup` 整机流式加密备份还原、开放快捷链接与说明页、冷启动自更新卡片及面容 ID / 密码应用锁。

### English
- **Persistent App Workspaces & Full Package Customization**: Save apps as non-destructive workspaces and swap in newer base IPAs while preserving notes, pins, manual order, custom icons, tweaks, and all customization toggles. Adds multi-select batch re-sign/export/delete, URL scheme filtering, white/dark icon repair, Game Mode toggle, minimum iOS & build number editing, custom `Info.plist` entries, Watch companion removal, per-extension toggling, unsigned IPA/TIPA patching, compression presets, and custom output filename templates.
- **Full Certificate Capability Matrix & Deep Package Inspection**: Inspect certificates with X.509 fingerprints, 30+ capability checks (included vs. missing filters), and highlighted local device authorization, plus folder import, standard `.zip` export, and offline end-to-end encrypted access codes. Deeply inspect incoming IPAs for architecture, encryption state, embedded extensions/frameworks, and capability mismatches against your active certificate.
- **Multi-Target Tweak Injection, Crash-Safe Plugin Loader & Dependency Editor**: Inject tweaks into the main binary, embedded frameworks, app extensions, or Ouro's clean-room runtime plugin loader (with 3-second crash-loop auto safe mode and three-finger hold control panel). Adds one-tap dylib extraction, automatic `.deb` bundle matching, `.framework`/`.zip` tweak intake, jailbreak path remapping, and non-destructive dependency viewing, path editing, and removal.
- **Built-In File Workbench, Editors & Wireless Transfer**: Manage files on device with streaming SHA-256/MD5 hashing, password-protected ZIP support, per-item storage cleanup, visual binary/XML Plist editing, 4 KiB streaming hex editing, and an image/asset browser. Includes local Wi-Fi HTTP and WebDAV file servers, remote WebDAV client (Alist/NAS), a non-blocking background processing queue with Live Activity progress, and a unified download center.
- **Multi-Node Direct Install, Native Search Tab & Security**: Multi-node latency-probed online direct install with automatic failover and seamless offline fallback; native Liquid Glass Search tab ("Discover") with cross-source search, encrypted & batch source subscription, and per-source toggles; customizable startup tab and accent color picker; encrypted `.ourobackup` full workspace backup & restore; open deep links with built-in guide; cold-start self-update sheet; and Face ID / Passcode App Lock.

## v0.2.2 (Build 4) - 2026-12-14

### 中文说明
- **彻底修通外部「分享到 Ouro」直接导入安装**：修复自签/证书签环境下从 Telegram、微信、Safari、系统「文件」分享 `.ipa` 跳转到 Ouro 后无反应的问题，冷启动与热启动均秒弹导入页；同时支持直接分享 `.zip` / `.p12` / `.mobileprovision` 证书包自动预填并识别口令，并自动识别被重命名为 `.zip` 的安装包。
- **修复内嵌框架应用签名校验失败**：为第三方安装包内的 `.framework` 组件补全完整的资源与配置摘要封签，并自动清理脱壳包残留的商店校验文件，解决含内嵌框架的 `.ipa` 安装时报「系统未通过应用签名校验」的问题。
- **优化商业单应用分发证书的标识策略**：支持保留原应用标识直接覆盖更新，也可自由切换「独立多开」并存多个分身，不再将不同应用强制改写为同一个标识。
- **导入页视觉打磨**：未开始安装/还原前隐藏空白灰色进度条与步骤点，失败态错误提示更清晰贴合当前签名模式。

### English
- **Fixed External "Share to Ouro" Direct Import & Install**: Resolved silent drops when sharing `.ipa` packages from Telegram, WeChat, Safari, or the Files app into Ouro (cold and warm starts). Also supports sharing `.zip` / `.p12` / `.mobileprovision` certificate bundles with automatic password detection, and auto-detects `.ipa` archives renamed as `.zip`.
- **Fixed Embedded Framework Code-Signing Verification**: Sealed full resource and plist digests on embedded `.framework` bundles and stripped stale App Store verification stubs from decrypted packages, fixing "code signature verification failed" errors during installation.
- **Improved Commercial Ad-Hoc Distribution Bundle ID Handling**: Preserves each app's original bundle identifier for clean in-place updates while allowing optional multi-instance isolation without forcing distinct apps onto the same identifier.
- **Import Sheet Polish**: Hides idle progress bars and step indicators until installation begins, and refines mode-aware failure messages.

## v0.2.1 (Build 3) - 2026-12-09

### 中文说明
- **全站自研 120Hz 流畅圆角左滑引擎**：所有列表支持逐个滑出圆钮（1 → 2 → 3）、多行 0 缝隙邻行联动圆角、点击任意区域防误触自动收回与高精度阻尼回弹，消除直角跳变与频闪抖动。
- **彻底分离「重签」与「安装」**：证书模式下行内主按钮直装已签安装包、不重复签名；左滑或菜单执行「重签」仅更新本机签名包，完成后展示明确状态并提供「立即安装 / 导出安装包 / 稍后再说」自主选择。
- **证书直装与安装状态全面修正**：接入本机加密直装真实传输回传，彻底消除通道未连上却误报安装完成的问题；优化覆盖安装与原应用标识保留策略，新增预置证书包首次启动自动导入，并修复检测域名 / 证书体检偶发转圈超时。
- **软件源与容器导入增强**：新增直接订阅 GitHub Releases 仓库与个人访问令牌支持、优化源动态标题与排版，并修复真机下载安装容器应用时误报「安装包主程序路径越界」的问题。

### English
- **Clean-room 120Hz Fluid Rounded Swipe Engine**: Sequential one-by-one circular buttons (1 → 2 → 3), zero-gap multi-row neighbor corner morphing, tap-anywhere dismiss without accidental button triggers, and critically damped anti-flicker motion across every list.
- **Clean Separation of Re-Sign vs. Install**: In certificate mode, primary row actions install already-signed IPAs directly without redundant re-signing; re-signing updates the local signed package and presents clear completion feedback with choices to install, export, or dismiss.
- **Accurate Direct-Install Telemetry & Overwrite Fixes**: Tracks real local HTTPS install transfer state (no false completion notices), improves in-place overwrite & bundle ID preservation, adds automatic first-launch import for bundled certificates, and adds hard timeout guards to network/OCSP probes.
- **Software Sources & Container Import Fixes**: Direct GitHub Releases source subscriptions with optional Personal Access Token support, cleaner feed previews, and a fix for false "executable path out of bounds" errors on real iOS `/var` symlinked containers.

## v0.2.0 (Build 2) - 2026-12-07

### 中文说明
- 双模式签名完整融合：支持个人 Apple 账号 7 天自动续签与主屏幕复用，也支持一键导入 `.zip` / `.p12` 证书包实现不限数量直装与批量重签。
- 独立多开容器与 APFS 无损全态快照，支持升级前归档与秒级回滚。
- 兼容主流社区软件源，内置苹果系统级端侧离线翻译并支持随时对照原文。
- 完整简体中文 / 英文双语界面与原生浅色 / 深色外观适配。

### English
- Unified dual-mode signing: 7-day automatic personal Apple ID renewal with reusable Home Screen pins, plus one-tap `.zip` / `.p12` certificate import for unlimited installs and batch re-signing.
- Isolated multi-instance app containers with lossless full-state snapshots and instant rollback.
- Community software source feeds with on-device offline translation and one-tap original toggle.
- Full Simplified Chinese and English localization with native Light and Dark appearance support.
