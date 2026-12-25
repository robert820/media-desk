<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | MediaDesk 影音全能工具箱" width="300" />
</a>

<h1>MediaDesk 影音全能工具箱</h1>

<p>单一执行文件的 Windows 影音工作台：修复、音量与音频、格式转换、剪辑合并、音画与字幕</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <strong>简体中文</strong> ·
  <a href="README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/media-desk/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/media-desk?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%207--11-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> MediaDesk 为闭源免费软件（Freeware），本仓库仅提供说明、Releases 与 Issues，不含源代码。本项目持续开发中。授权条款请见 [LICENSE](../../LICENSE)。

<p align="center"><img src="../../docs/assets/ui-main.png" alt="MediaDesk 主界面" width="640" /></p>

## 主要功能

- 原文件只读保护：处理结果另存新文件，不覆盖原始文件。
- 批量完成后动作：可选打开文件夹或提示音；关机、休眠仅生效一次，不覆盖日常设置，执行前有 60 秒可取消倒计时。
- 受管 FFmpeg：一键下载，并可检查与修复组件；断电 MP4 的样本救援另需下载 untrunc 组件。
- 输出与监控：可指定输出文件夹，或监控文件夹自动处理新增文件。
- 文件修复：损坏或中断录制的视频、MP3 批量体检、老旧 AVI 索引重建、单轨抢救。
- 音量与音频、格式转换、剪辑合并、音画与字幕。
- 繁体中文、简体中文、英文界面，支持深色与浅色模式。

## 下载与验证

前往 [GitHub Releases](https://github.com/robert820/media-desk/releases/latest) 下载最新版本与查看更新记录。

| 文件 | 大小 | VirusTotal |
| --- | --- | --- |
| [MediaDesk-v1.0.0.exe](https://github.com/robert820/media-desk/releases/latest) | `12.62 MB` | [1/70](https://www.virustotal.com/gui/file/3237323ebb6d079ac444d6996db58171df762135802d8a3a293781acebcd3627) |

`MediaDesk-v1.0.0.exe` 为单一执行文件，Win7 SP1 至 Win11 的 32 位与 64 位系统皆可运行，免安装。

<details><summary><strong>SHA-256 哈希值与验证命令</strong></summary>

`3237323ebb6d079ac444d6996db58171df762135802d8a3a293781acebcd3627`

```powershell
certutil -hashfile MediaDesk-v1.0.0.exe SHA256
```

[VirusTotal](https://www.virustotal.com/gui/file/3237323ebb6d079ac444d6996db58171df762135802d8a3a293781acebcd3627)

</details>

> 本执行文件未购买商业 EV 代码签名，部分杀毒软件可能出现启发式误报，建议下载后比对 SHA-256 哈希值。

## 快速上手

1. 双击运行 `MediaDesk-v1.0.0.exe`。
2. 若左下角显示缺少 FFmpeg，到“设置”页下载组件。
3. 选择功能页、添加文件后开始处理。

## 系统要求

| 操作系统 | 实测状态 | 说明 |
| --- | --- | --- |
| Windows 11 64 位 | 已启动实测 | 本版本 |
| Windows 10（64 位与 32 位） | 虚拟机实测通过 | 启动与主界面（64 位另含检查更新） |
| Windows 8.1（64 位与 32 位） | 虚拟机实测通过 | 启动与主界面 |
| Windows 8（64 位与 32 位） | 虚拟机实测通过 | 启动与主界面 |
| Windows 7 SP1（64 位与 32 位） | 虚拟机实测通过 | 启动与主界面（64 位另含设置页）；较旧且未启用 TLS 1.2 的系统会提示手动前往 Releases 下载新版 |

## 常见问题

<details>
<summary>Windows SmartScreen 显示“已保护你的电脑”怎么办？</summary>

请先确认文件 SHA-256 与上方一致，再点击“更多信息”与“仍要运行”。

</details>

<details>
<summary>程序会联网做什么？</summary>

检查新版本（可在设置关闭自动检查），以及在你要求时下载影音组件。影音文件在本机处理，不会上传。

</details>

## 支持与官方页面

- 得翼科技 DEI 3C 官方博客：[blog.dei3c.com](https://blog.dei3c.com/)
- 下载与更新记录：[GitHub Releases](https://github.com/robert820/media-desk/releases/latest)
- 问题反馈与建议：[GitHub Issues](https://github.com/robert820/media-desk/issues)

## 授权与第三方声明

- [LICENSE](../../LICENSE)
- [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
