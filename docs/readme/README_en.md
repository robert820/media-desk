<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI 3C | MediaDesk" width="300" />
</a>

<h1>MediaDesk</h1>

<p>A single-file Windows media workbench: repair, volume and audio, conversion, trim and merge, subtitles and sync</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <a href="README_zh-CN.md">简体中文</a> ·
  <strong>English</strong>
</p>

<p>
  <a href="https://github.com/robert820/media-desk/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/media-desk?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%207--11-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> MediaDesk is closed-source freeware. This repository holds only documentation, Releases and Issues, with no source code. The project is under active development. See [LICENSE](../../LICENSE).

<p align="center"><img src="../../docs/assets/ui-main.png" alt="MediaDesk main window" width="640" /></p>

## Features

- Originals stay read-only: results are written to new files.
- After-batch action: open the folder or play a sound; shut down and hibernate apply once only, leave your everyday setting untouched, and show a cancellable 60-second countdown.
- Managed FFmpeg: one-click download, integrity check and repair. Reference-based recovery of power-cut MP4 files needs the extra untrunc component.
- Output and watch folders: choose where results go, or process new files in a watched folder automatically.
- File repair: damaged or interrupted recordings, MP3 batch health check, legacy AVI index rebuild, single-track rescue.
- Volume and audio, format conversion, trim and merge, subtitles and sync.
- Traditional Chinese, Simplified Chinese and English, with light and dark modes.

## Download and verify

Get the latest version and release notes from [GitHub Releases](https://github.com/robert820/media-desk/releases/latest).

| File | Size | VirusTotal |
| --- | --- | --- |
| [MediaDesk-v1.0.0.exe](https://github.com/robert820/media-desk/releases/latest) | `12.62 MB` | [1/70](https://www.virustotal.com/gui/file/3237323ebb6d079ac444d6996db58171df762135802d8a3a293781acebcd3627) |

`MediaDesk-v1.0.0.exe` is a single portable executable for Windows 7 SP1 to Windows 11, 32-bit and 64-bit.

<details><summary><strong>SHA-256 and verification command</strong></summary>

`3237323ebb6d079ac444d6996db58171df762135802d8a3a293781acebcd3627`

```powershell
certutil -hashfile MediaDesk-v1.0.0.exe SHA256
```

[VirusTotal](https://www.virustotal.com/gui/file/3237323ebb6d079ac444d6996db58171df762135802d8a3a293781acebcd3627)

</details>

> The executable has no commercial EV code-signing certificate, so some antivirus tools may raise heuristic false positives. Compare the SHA-256 after downloading.

## Quick start

1. Run `MediaDesk-v1.0.0.exe`.
2. If the lower-left panel reports FFmpeg missing, download it from the Settings page.
3. Pick a tool page, add files and start.

## System requirements

| Operating system | Test status | Notes |
| --- | --- | --- |
| Windows 11 64-bit | Launch tested | This version |
| Windows 10 64-bit and 32-bit | Passed in virtual machines | Launch and main window (64-bit also update check) |
| Windows 8.1 64-bit and 32-bit | Passed in virtual machines | Launch and main window |
| Windows 8 64-bit and 32-bit | Passed in virtual machines | Launch and main window |
| Windows 7 SP1 64-bit and 32-bit | Passed in virtual machines | Launch and main window (64-bit also Settings page); older systems without TLS 1.2 enabled prompt you to download new versions from Releases |

## FAQ

<details>
<summary>Windows SmartScreen says it protected your PC. What now?</summary>

Confirm the SHA-256 matches the value above, then choose "More info" and "Run anyway".

</details>

<details>
<summary>What does the app use the network for?</summary>

Checking for new versions (automatic checks can be turned off in Settings) and downloading media components when you ask. Your media files are processed locally and are not uploaded.

</details>

## Support

- DEI 3C blog: [blog.dei3c.com](https://blog.dei3c.com/)
- Downloads and release notes: [GitHub Releases](https://github.com/robert820/media-desk/releases/latest)
- Bug reports and suggestions: [GitHub Issues](https://github.com/robert820/media-desk/issues)

## License and third-party notices

- [LICENSE](../../LICENSE)
- [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
