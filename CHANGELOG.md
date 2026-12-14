# Changelog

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
