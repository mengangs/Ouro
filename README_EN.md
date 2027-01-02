<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/icon-moon.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/images/icon-obsidian.png">
  <img src="docs/images/icon-obsidian.png" width="116" alt="Ouro">
</picture>

# Ouro

**Sign and run apps freely on your iPhone.**<br>
7-day automatic renewal and isolated app clones with a personal Apple ID, or unlimited installs with your own signing certificate.

[![Latest Release](https://img.shields.io/badge/Release-v0.4.7-3A6EA5?logo=github&logoColor=white&labelColor=2E3136)](https://github.com/mengangs/Ouro/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/mengangs/Ouro/total?label=Downloads&logo=icloud&logoColor=white&labelColor=2E3136&color=2D8A68)](https://github.com/mengangs/Ouro/releases)
![Platform](https://img.shields.io/badge/iOS-18%2B-525D73?logo=apple&logoColor=white&labelColor=2E3136)
[![Website](https://img.shields.io/badge/Website-ouro.us.ci-3F4859?logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjkiLz48cGF0aCBkPSJNMy42IDloMTYuOE0zLjYgMTVoMTYuOE0xMiAzYTE0IDE0IDAgMCAxIDAgMThNMTIgM2ExNCAxNCAwIDAgMCAwIDE4Ii8%2BPC9zdmc%2B&labelColor=2E3136)](https://ouro.us.ci)
[![License](https://img.shields.io/badge/License-Proprietary-525D73?logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xNyAxMGgtMVY3YTQgNCAwIDAgMC04IDB2M0g3YTIgMiAwIDAgMC0yIDJ2N2EyIDIgMCAwIDAgMiAyaDEwYTIgMiAwIDAgMCAyLTJ2LTdhMiAyIDAgMCAwLTItMnptLTctM2EyIDIgMCAwIDEgNCAwdjNoLTRWN3oiLz48L3N2Zz4%3D&labelColor=2E3136)](LICENSE)

<p>
  <a href="https://ouro.us.ci/#download"><img src="https://img.shields.io/badge/Download-ouro.us.ci-3A6EA5?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xMiAzYTEgMSAwIDAgMSAxIDF2OS41OWwyLjMtMi4zYTEgMSAwIDEgMSAxLjQgMS40MmwtNCA0YTEgMSAwIDAgMS0xLjQgMGwtNC00YTEgMSAwIDEgMSAxLjQtMS40MmwyLjMgMi4zVjRhMSAxIDAgMCAxIDEtMXpNNSAxOWExIDEgMCAwIDEgMS0xaDEyYTEgMSAwIDEgMSAwIDJINmExIDEgMCAwIDEtMS0xeiIvPjwvc3ZnPg%3D%3D&labelColor=2E3136" alt="Download from ouro.us.ci"></a>
  <a href="https://ouro.us.ci/cert"><img src="https://img.shields.io/badge/Certificate_Center-Redeem_%26_Lookup-525D73?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xMiAyTDQgNXY2LjA5YzAgNS4wNSAzLjQxIDkuNzYgOCAxMC45MSA0LjU5LTEuMTUgOC01Ljg2IDgtMTAuOTFWNWwtOC0zem0tMS4wNiAxMy41NEw3LjQgMTJsMS40MS0xLjQxIDIuMTIgMi4xMiA0LjI0LTQuMjQgMS40MSAxLjQxLTUuNjQgNS42NnoiLz48L3N2Zz4%3D&labelColor=2E3136" alt="Certificate Center"></a>
</p>

[简体中文](README.md) · **English**

[Latest Release](https://github.com/mengangs/Ouro/releases/latest) · [Website](https://ouro.us.ci) · [Certificate Center](https://ouro.us.ci/cert) · [Features](#features) · [Getting Started](#getting-started) · [Loopback Setup](#loopback-setup) · [FAQ](#faq)

</div>

> [!IMPORTANT]
> **Official Distribution Channels & Checksum Verification**:
> - **Official Website**: [ouro.us.ci](https://ouro.us.ci) (download edge: `dl.ouro.us.ci`)
> - **Certificate Center**: [ouro.us.ci/cert](https://ouro.us.ci/cert)
> - **Release Repository**: [github.com/mengangs/Ouro](https://github.com/mengangs/Ouro) (compiled `OuroApp.ipa` binaries, checksums, and release notes only; no source code)
> - Personal Apple ID signing authenticates directly on your device. Never install repacked binaries from unofficial mirrors, and always verify `OuroApp.ipa` against `SHA256SUMS.txt`.

---

## What's New in v0.4.7

- **Fixed Personal Apple ID Sign-In (`-29004` / `-20970`) & 120Hz Sign-In Smoothness**: Aligned Apple environment verification headers and switched default sign-in routing to `ani.ouro.us.ci` with one-time automatic credential refresh; isolated sign-in UI state, added in-memory source catalog caching, and moved bulk vault re-signing off the login critical path to eliminate frame drops.
- **Reliable Consecutive Installs & SideStore Same-Team App Takeover**: Upgraded loopback detection to protocol-verified handshakes immune to proxy TUN false positives, added graceful Rust `StopSession` teardown and automatic pre-upload cross-transport failover; Ouro now adopts SideStore's running `app.ouro.host.<TeamID>` Host ID with lazy desktop stubs (0 wasted App IDs), automatically matches `<bundleID>.<TeamID>` on IPA import, and offers 1-tap **Take Over** for external same-team apps in **Signed Apps** for unified 7-day renewal.
- **Auto-Detected Environment, 300 MB High-Speed Relay & Custom Cert Fixes**: Automatically adapts the UI to Certificate vs. Personal signing with 1-screen **Install Channel** settings; connects to the 300 MB zero-setup `sign.ouro.us.ci` relay (warm HTTP/2 pool + fast ZIP passthrough) with 9-minute **Reopen** banner, 1-tap `ouro://import-cert` sync, smart signing recipe memory, and 12-hour quiet OCSP; auto-strips incompatible `.appex` extensions on single-App-ID custom certificates and aligns offline local OTA host trust verification. See [Changelog](CHANGELOG.md).

## Features

| Feature | Details |
| --- | --- |
| **Auto-Detected Environment & High-Speed Multi-Track Install** | Automatically presents a clean Certificate or Personal Apple ID workspace based on how Ouro is signed (switchable anytime in Settings). Personal mode supports email & phone Apple IDs, the default `ani.ouro.us.ci` verification node, **SideStore / `.p12` no-revoke certificate reuse**, **same-team external app 1-tap takeover & unified 7-day renewal**, **Zero-VPN Direct** over Wi-Fi/Hotspot, and protocol-verified loopback immune to proxy TUN false positives. Certificate mode includes the zero-setup 300 MB `sign.ouro.us.ci` relay, 9-minute Reopen banner, Offline Local Install, and Local Wireless with automatic failover. |
| **Persistent Workspaces & Full Customization** | Preserves untouched base IPAs, pauses on the configure sheet by default when importing (toggleable), and supports lossless base IPA upgrades, notes, pins, manual sorting, and **dual-mode Batch Install / Install All**. Customize display name, icon, bundle ID, version/build, URL schemes, white/dark icon repair, Game Mode, minimum iOS, custom `Info.plist` keys, Watch removal, per-extension toggles, compression, filename templates, and unsigned `IPA`/`TIPA` export. |
| **Multi-Target Tweaks & Crash-Safe Loader** | Supports `.dylib`/`.deb`/`.framework`/`.zip` tweaks, automatic `.deb` app matching, one-tap dylib extraction, jailbreak path remapping, and visual Mach-O dependency editing. Inject into main binaries, frameworks, extensions, or Ouro's clean-room runtime loader (3-second crash-loop auto safe mode + three-finger control panel). |
| **Certificate Capability Matrix & Access Codes** | Import `.zip` bundles, multi-selected files, or individual files (including extensionless password files), and export standard `.zip` bundles with update-safe hardware-protected key persistence. Inspect 30+ capabilities, clean copyable `Bundle ID`, real-time revocation (with physical-interface direct bypass), device authorization, and IPA mismatches, plus 1-tap cloud certificate revocation, pairing file export, encrypted access codes, and batch re-signing. |
| **In-App Container Runner & Home Screen Pins** | Keep unlimited apps and isolated multi-instance clones inside Ouro's container and launch them directly full-screen inside Ouro on iOS 26 / 27 (seamless auto-reconnect after background reclamation, draggable floating pill, automatic duplicate-RPATH self-healing, systemic multi-scene UIKit / window-scene / cold-start modal / `CloudKit` / virtual Keychain / background-task crash guards, and 1-tap host-identity retry). Pin everyday apps to the Home Screen with zero-folder-picker launch and **automatic initial container data & sign-in migration**, swap them without burning extra weekly App IDs, and back up with instant snapshots and rollback. |
| **Built-In File Workbench, Editors & Transfer** | Manage App Library, downloads, inbox, workspaces, outputs, tweaks, clone data, and All Files with streaming hashes, password-protected ZIPs, per-item storage cleanup, visual binary/XML Plist editing, 4 KiB streaming hex editing, an image/asset browser, Wi-Fi HTTP/WebDAV servers, and a remote Alist/NAS WebDAV client. |
| **Discover Sources & Offline Translation** | Native iOS Search tab ("Discover") with a bespoke magnifying glass icon, streamlined telemetry bar, and **Manage Sources** drawer—featuring cross-source search, **smart auto-categorization & 120-item pagination for massive 20,000-app catalogs**, GitHub Releases subscriptions, paid/unlock-code sources with persistent unlock, batch & encoded source intake, readable short-path URL formatting, horizontal Source News cards with visibility toggle, Home pull-to-refresh update detection, a unified download center, and on-device offline translation. |
| **Full Backup, Background Queue & Privacy** | Export/restore modular encrypted `.ourobackup` archives, offload signing/packaging to a non-blocking background queue synced to Dynamic Island, and protect access with Face ID / Passcode App Lock and open deep links. Everything runs locally on your iPhone. |

Ouro supports **English** and **Chinese** (Simplified & Traditional locales), adapts to system Light and Dark appearance, features a clean two-level Settings architecture, and offers full 4-tab bar reordering/minimization, startup tabs, accent colors, and **Porcelain / Obsidian** app icons.

## Signing Modes

| Aspect | Personal Apple ID | Signing Certificate |
| --- | --- | --- |
| **Requirements** | Any existing free personal Apple ID | Your own certificate or a bundle from [Certificate Center](https://ouro.us.ci/cert) |
| **Install Capacity** | Unlimited container imports plus 2 reusable standalone Home Screen pins | Unlimited direct Home Screen installs |
| **Validity & Renewal** | 7-day cycle with automatic on-device renewal and reminders | Valid for the lifetime of the certificate; one-tap batch re-sign on renewal |
| **Switching Modes** | Upgrade to a certificate anytime while keeping all apps and data | Switch back to personal signing anytime without data loss |

## Getting Started

> Requires an iPhone running **iOS 18** or later.

### 1. Download & Verify

Download the latest `OuroApp.ipa` from [GitHub Releases](https://github.com/mengangs/Ouro/releases/latest) or [ouro.us.ci](https://ouro.us.ci), and verify its SHA-256 digest against `SHA256SUMS.txt`:

```sh
shasum -a 256 OuroApp.ipa
```

### 2. Install on iPhone

- **No-PC On-Device Install (OuroBoot)**: Run the following command inside `a-Shell` or `a-Shell mini` on your iPhone to launch the local guided installer (supports both personal Apple ID and zero-VPN signing certificate installs):

  ```sh
  curl -fsSL https://ouro.us.ci/ashell/install.sh | sh
  ```

- **Desktop or Third-Party Sideloader Install**: Install `OuroApp.ipa` using your preferred desktop sideloading tool or your own certificate. If **SideStore, iloader, AltStore, or Sideloadly** rejects app extensions or hits free App ID limits, install **`OuroApp-Universal.ipa`** (zero extensions, 1 free App ID) from the same Release and tap **Download Full Version to Overwrite In Place** inside Ouro to unlock all features.
- **Certificate Mode**: Open [Certificate Center](https://ouro.us.ci/cert) in iPhone Safari to retrieve your device identifier and download an import-ready `.zip` bundle. Share it directly to Ouro or import it from the Certificates tab.
- **Personal Apple ID Mode**: Sign in with your Apple ID inside Ouro, complete one-time device pairing, and enable the local loopback channel below for cable-free installs and 7-day renewals.

## Loopback Setup

Personal-account on-device installation and 7-day renewal support both **Zero-VPN Direct Connection** and **Local Loopback (`10.7.0.1`)**:

- **Zero-VPN Direct Connection (Recommended, No VPN Required)**: Import a classic device pairing record once under **Settings › Install & Renewal Channel › Wireless Trust & Credentials** and enable **Prefer Zero-VPN Direct Connection** to install and renew directly over Wi-Fi or Personal Hotspot without running any VPN (automatically falls back to the loopback channel below whenever needed; note that JIT still requires a local loopback VPN + wireless pairing).
- **Option A (Loopback · No daily proxy app)**: Install the free [LocalDevVPN](https://apps.apple.com/app/localdevvpn/id6755608044) from the App Store. It stays strictly local on device and forwards nothing to external servers.
- **Option B (Loopback · Keep your daily proxy running)**: Because iOS only permits one active VPN tunnel at a time, enable `10.7.0.1` loopback in your existing proxy app once and reconnect so you never have to switch VPNs:

| Proxy App | Minimum Version | Setup Path |
| --- | --- | --- |
| **Shadowrocket** | `2.2.93` (App Store) or TF `2.2.94(3535)` only | `Settings › Other › Include Route 10.7.0.1/32`, then reconnect (newer App Store releases removed local loopback) |
| **Egern** | Current | `Settings › Virtual Interface › Hairpin Addresses`, add `10.7.0.1` |
| **Karing** | `1.2.4.862+` | `Settings › TUN › Loopback Address`, set `10.7.0.1` |
| **Loon** | `3.5.3 (Build 1007)` only | Enable the `.lpx` plugin snippet below and reconnect (newer Loon releases removed local loopback) |
| **Surge** | Legacy `5.23.0 – 6.1.x` only | Enable Enhanced Mode (VIF), merge snippet below (`6.2.0+` removed local loopback; use another tool or LocalDevVPN) |
| **Quantumult X** | Current | Add `reflected_routes = 10.7.0.1/32` under `[general]` and reconnect |
| **Stash / Clash Mi** | mihomo core | Add `tun.loopback-address: [10.7.0.1]` via override and reconnect |
| **sing-box** | `1.12.0+` | Add `"loopback_address": ["10.7.0.1"]` to your `tun` inbound |

<details>
<summary><b>Show Loon / Surge (Legacy) / Egern / Quantumult X / Stash / Clash Mi / sing-box snippets</b></summary>

**Loon (`3.5.3 / Build 1007` only as `.lpx` plugin; newer versions removed loopback):**
```ini
#!name=Local Loopback Channel
#!loon_version=3.5.3(1007)

[General]
ipv6-vif = off
include-tun = 10.7.0.1/32

[IP Rewrite]
10.7.0.1 = reflect
```

**Surge (Legacy iOS `5.23.0 – 6.1.x` with Enhanced Mode / VIF; `6.2.0+` removed loopback):**
```ini
[General]
ipv6-vif = disabled
tun-included-routes = %INSERT% 10.7.0.1/32

[IP Rewrite]
10.7.0.1 = reflect
```

**Egern (top-level YAML):**
```yaml
vif_hairpin_addresses:
  - 10.7.0.1
```

**Quantumult X (`[general]` section):**
```ini
[general]
reflected_routes = 10.7.0.1/32
```

**Stash / Clash Mi (override):**
```yaml
tun:
  loopback-address:
    - 10.7.0.1
```

**sing-box (`1.12.0+`, inside existing `type: "tun"` inbound):**
```json
"loopback_address": ["10.7.0.1"]
```

</details>

> **Pairing Note**: On iOS 27 and later, Ouro supports direct on-device wireless pairing through `Settings › Privacy & Security › Developer Mode` without a computer. On iOS 18 through 26, generate a pairing file once from a computer and import it into Ouro; it stays valid until you change your device passcode or restore iOS.

## FAQ

<details>
<summary><b>What is the difference between Personal Apple ID mode and Certificate mode? Will switching erase my data?</b></summary>

Personal Apple ID mode works with your free Apple account and renews automatically on device every 7 days. Certificate mode removes the 3-app Home Screen limit and weekly renewal cycle. Both modes share the same app library and container storage, so switching either way preserves all apps and local data.
</details>

<details>
<summary><b>How does Ouro work around Apple's 3-app free account limit?</b></summary>

Apple limits free personal accounts to 3 simultaneously active Home Screen apps. Ouro uses 1 app registration for itself and keeps 2 reusable standalone Home Screen pins for your everyday apps, while all additional apps and isolated clones stay ready to launch inside Ouro's container library.
</details>

<details>
<summary><b>Does swapping a pinned Home Screen app consume extra weekly App IDs?</b></summary>

No. Ouro reuses the same fixed identifiers whenever you swap a pinned app, so changing which apps sit on your Home Screen does not eat into your weekly 10 App ID quota.
</details>

<details>
<summary><b>How do I import a .zip certificate bundle from Certificate Center?</b></summary>

Save the downloaded `.zip` archive to Files or share it straight to Ouro. Inside Ouro's Certificates tab, tap Import Certificate and select the `.zip` file. Ouro automatically extracts the `.p12`, profile, and `password.txt` with no manual unzipping required.
</details>

<details>
<summary><b>How can I safely upgrade an app without risking crashes or data loss?</b></summary>

Create a snapshot from the app menu before installing the update. Ouro archives the app bundle together with its local data so you can restore the exact previous state in seconds if the new version has issues.
</details>

<details>
<summary><b>On-device renewal cannot reach the local channel or pauses around 90%–95%. What should I do?</b></summary>

- **Zero-VPN option (Recommended)**: Import a classic pairing record under **Wireless Trust** and enable **Prefer Zero-VPN Direct Connection** to install and renew over Wi-Fi without turning on LocalDevVPN or proxy loopback.
- If using the local loopback channel, confirm LocalDevVPN is connected, or that your supported daily proxy (Shadowrocket `2.2.93` / TF `2.2.94(3535)`, Egern, Karing, Quantumult X, Stash / Clash Mi, sing-box) has `10.7.0.1` loopback enabled as shown in [Loopback Setup](#loopback-setup).
- Prefer **Wi-Fi**; if loopback still fails on Wi-Fi, try **temporarily turning off Cellular Data** in Control Center and retrying (some carrier 5G routes hijack local loopback traffic).
- When self-renewing Ouro itself, pausing near **90%** is normal while iOS replaces the running foreground app—briefly **return to the Home Screen** so iOS completes the icon refresh while Ouro keeps the tunnel alive in the background.
- If using a proxy app, check whether `include-all-networks` or IPv6 virtual interface settings are interfering; if pairing expired after a passcode change or restore, re-pair once following the in-app guide.
</details>

<details>
<summary><b>How do container apps run directly inside Ouro? Do I need to sign in again after Personal-Signed takeover?</b></summary>

- **In-App Direct Launch (iOS 26 / 27)**: Starting in `v0.4.0`, tapping any container app runs it full-screen inside Ouro without exiting to the Home Screen. A draggable floating pill lets you switch to Exclusive Mode or tap Exit to return straight to Ouro, and returning after iOS reclaims the backgrounded runner seamlessly restores the app without false interruption alerts. If an external sideloader stripped or did not register the in-app runner extension, Ouro detects this on launch and offers 1-tap in-place re-sign or built-in update repair.
- **Zero-Re-Login Personal Takeover**: Stock iOS requires the Ouro host and container apps to share the same personal development certificate. If Ouro was originally installed via a desktop sideloader or distribution certificate, tapping **"Install Personal-Signed Ouro"** hands off your Apple ID session, personal certificate, and wireless pairing over an ephemeral encrypted channel—open the new host and keep going with zero re-login.
- **Home Screen Pins Carry Over Container Data**: Free personal accounts embed the guest directly and automatically migrate your current clone's local data and sign-in state on initial pin—launch immediately with zero Files-app prompts (7-day renewals preserve newer Home Screen data, with an optional overwrite toggle when refreshing the same app); paid developer accounts sync live via secure shared storage.
- **Coexist With SideStore Without Revoking Certificates**: If you already use SideStore on the same iPhone, tap **Reuse from SideStore** or import a personal `.p12` certificate during sign-in or under **Settings › Signing Certificates** so both tools share the same personal certificate without invalidating existing apps.
</details>

<details>
<summary><b>Does in-app self-update overwrite Ouro or install a duplicate? How do I change the default install mode?</b></summary>

In both Certificate and Personal Apple ID modes, Ouro's in-app self-update defaults to **Overwrite Ouro** (preserving your running bundle identifier along with all certificates, apps, and workspaces; single-App-ID distribution certificates automatically strip incompatible extensions to prevent 71% install failures, while personal accounts keep the in-app runner with 0 extra App IDs). Certificate mode also offers an explicit **Install Side-by-Side** option on the update card. For all other imported IPAs, configure **Settings › Signing & Import Preferences › Default Install Mode** (Overwrite vs. Side-by-Side).
</details>

<details>
<summary><b>Why do some third-party repositories show "Proprietary Encrypted Source"?</b></summary>

Ouro supports standard AltStore / SideStore (v1/v2), GitHub Releases, standard `{"appstore": [...]}` catalogs, and open community `source[...]` encoded feeds. A few third-party repositories encrypt their catalog using a private cipher locked to one specific signing tool; Ouro detects these and asks for a standard JSON or open feed link instead of failing with a confusing error.
</details>

<details>
<summary><b>Why is source code not published here, and how can I verify binary integrity?</b></summary>

Ouro is proprietary, closed-source commercial software. This repository strictly distributes official compiled binaries, SHA-256 checksums, and release notes. Both [ouro.us.ci](https://ouro.us.ci) and `dl.ouro.us.ci` sync directly from GitHub Releases with automated `SHA256SUMS.txt` verification, so running `shasum -a 256 OuroApp.ipa` confirms an authentic build.
</details>

## Links & License

- [Official Website (`ouro.us.ci`)](https://ouro.us.ci)
- [Certificate Center (`ouro.us.ci/cert`)](https://ouro.us.ci/cert)
- [Changelog](CHANGELOG.md)
- [All Releases](https://github.com/mengangs/Ouro/releases)

Ouro is proprietary, closed-source software governed by the [Ouro Binary Distribution License](LICENSE). Official unmodified binaries may be downloaded for personal use on iOS devices you own or control; redistribution, modification, or commercial resale without written permission is prohibited.

<sub>Ouro is not affiliated with Apple Inc. Intended strictly for personal signing and container management on iOS devices you own or control.</sub>
