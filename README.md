<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | MediaDesk 影音全能工具箱" width="300" />
</a>

<h1>MediaDesk 影音全能工具箱</h1>

<p>單一執行檔的 Windows 影音工作台：修復、音量與音訊、格式轉檔、剪輯合併、音畫與字幕</p>

<p>
  <strong>繁體中文</strong> ·
  <a href="docs/readme/README_zh-CN.md">简体中文</a> ·
  <a href="docs/readme/README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/media-desk/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/media-desk?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%207--11-0078D4?style=flat-square" alt="Platform" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> MediaDesk 為閉源免費軟體（Freeware），本倉庫僅提供說明、Releases 與 Issues，不含原始碼。本專案持續開發中。授權條款請見 [LICENSE](LICENSE)。

<p align="center"><img src="docs/assets/ui-main.png" alt="MediaDesk 主畫面" width="640" /></p>

## 主要功能

- 原檔唯讀保護：處理結果另存新檔，不覆蓋原始檔案。
- 批次完成後動作：可選開啟資料夾或提示音；關機、休眠僅作用一次，不覆寫日常設定，執行前有 60 秒可取消倒數。
- 受管 FFmpeg：一鍵下載，並可檢查與修復元件；斷電 MP4 的範本救援另需下載 untrunc 元件。
- 輸出與監控：可指定輸出資料夾，或監控資料夾自動處理新增檔案。
- 檔案修復：損壞或中斷錄影的影片、MP3 批次健檢、老舊 AVI 索引重建、單軌搶救。
- 音量與音訊、格式轉檔、剪輯合併、音畫與字幕。
- 繁體中文、簡體中文、英文介面，支援深色與淺色模式。

## 下載與驗證

前往 [GitHub Releases](https://github.com/robert820/media-desk/releases/latest) 下載最新版本與查看更新紀錄。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| [MediaDesk-v1.0.0.exe](https://github.com/robert820/media-desk/releases/latest) | `12.62 MB` | [1/70](https://www.virustotal.com/gui/file/3237323ebb6d079ac444d6996db58171df762135802d8a3a293781acebcd3627) |

`MediaDesk-v1.0.0.exe` 為單一執行檔，Win7 SP1 至 Win11 的 32 位元與 64 位元系統皆可執行，免安裝。

<details><summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

`3237323ebb6d079ac444d6996db58171df762135802d8a3a293781acebcd3627`

```powershell
certutil -hashfile MediaDesk-v1.0.0.exe SHA256
```

[VirusTotal](https://www.virustotal.com/gui/file/3237323ebb6d079ac444d6996db58171df762135802d8a3a293781acebcd3627)

</details>

> 本執行檔未購買商業 EV 程式碼簽章，部分防毒軟體可能出現啟發式誤報，建議下載後比對 SHA-256 雜湊值。

## 快速上手

1. 雙擊執行 `MediaDesk-v1.0.0.exe`。
2. 若左下角顯示缺少 FFmpeg，到「設定」頁下載元件。
3. 選擇功能頁、加入檔案後開始處理。

## 系統需求

| 作業系統 | 實測狀態 | 說明 |
| --- | --- | --- |
| Windows 11 64 位元 | 已啟動實測 | 本版本 |
| Windows 10（64 位元與 32 位元） | 虛擬機實測通過 | 啟動與主畫面（64 位元另含檢查更新） |
| Windows 8.1（64 位元與 32 位元） | 虛擬機實測通過 | 啟動與主畫面 |
| Windows 8（64 位元與 32 位元） | 虛擬機實測通過 | 啟動與主畫面 |
| Windows 7 SP1（64 位元與 32 位元） | 虛擬機實測通過 | 啟動與主畫面（64 位元另含設定頁）；較舊未啟用 TLS 1.2 的系統會提示手動前往 Releases 下載新版 |

## 常見問題

<details>
<summary>Windows SmartScreen 顯示「已保護您的電腦」怎麼辦？</summary>

請先確認檔案 SHA-256 與上方一致，再點擊「其他資訊」與「仍要執行」。

</details>

<details>
<summary>程式會連網做什麼？</summary>

檢查新版本（可在設定關閉自動檢查），以及在您要求時下載影音元件。影音檔案在本機處理，不會上傳。

</details>

## 支援與官方專頁

- 得翼科技 DEI 3C 官方部落格：[blog.dei3c.com](https://blog.dei3c.com/)
- 下載與更新紀錄：[GitHub Releases](https://github.com/robert820/media-desk/releases/latest)
- 問題回報與建議：[GitHub Issues](https://github.com/robert820/media-desk/issues)

## 授權與第三方聲明

- [LICENSE](LICENSE)
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
