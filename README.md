# Ouro

Official release distribution repository for **Ouro** (iOS).

Website: [https://ouro.us.ci](https://ouro.us.ci)  
Certificate Center: [https://ouro.us.ci/cert](https://ouro.us.ci/cert)

---

## 简介（中文）

**Ouro** 是一款面向 iOS 18 及以上版本 iPhone 的原生应用签名与独立多开容器工具。

- **双模式签名**：支持免费个人 Apple 账号 7 天自动续签与主屏幕常驻复用，也支持导入签名证书实现不限数量直装与一键批量重签。
- **独立多开容器**：同一应用可运行多个数据完全隔离的独立分身。
- **整包快照与一键回滚**：升级应用或换机前一键归档完整应用及本地数据，异常时数秒无损回退。
- **社区软件源与本机离线翻译**：订阅主流软件源，调用系统本机语言包离线翻译外语简介与更新日志。
- **本地优先**：签名与容器管理全部在你的 iPhone 本地完成。

### 下载与校验

请前往本仓库 [Releases](https://github.com/mengangs/Ouro/releases/latest) 或官网 [https://ouro.us.ci](https://ouro.us.ci) 下载最新版 `OuroApp.ipa`。

校验文件完整性：

```sh
shasum -a 256 OuroApp.ipa
```

将输出结果与同版本 Release 附带的 `SHA256SUMS.txt` 或官网公布的 `SHA-256` 摘要比对一致即可。

---

## Overview (English)

**Ouro** is a native iOS app signing and isolated app container utility for iPhone running iOS 18 or later.

- **Dual-Mode Signing**: 7-day automatic personal Apple ID renewal with reusable Home Screen pins, or unlimited direct installs with your own signing certificate and one-tap batch re-signing.
- **Isolated App Clones**: Run multiple independent copies of the same app with separate data sandboxes.
- **Full Snapshots & Rollback**: Archive an app together with all container data before updating or migrating devices, and roll back cleanly in seconds.
- **Sources & Offline Translation**: Follow standard community repositories with on-device offline translation and instant original toggle.
- **Local-First Privacy**: Signing and container isolation happen strictly on your iPhone.

### Download & Verification

Download the latest `OuroApp.ipa` from [GitHub Releases](https://github.com/mengangs/Ouro/releases/latest) or [https://ouro.us.ci](https://ouro.us.ci), and verify its checksum against `SHA256SUMS.txt`:

```sh
shasum -a 256 OuroApp.ipa
```

---

## Notice

This repository publishes official compiled binaries, checksums, and release notes only. Source code is proprietary and closed-source. See [LICENSE](./LICENSE).
