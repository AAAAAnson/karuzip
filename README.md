# Karuzip（かるジップ）

**軽い・安心・広告なしの解凍/圧縮ソフト（Windows 11 / 10・64bit）**  
**Lightweight, ad-free archive utility for Windows (6 languages: 日本語 / English / 한국어 / 简体中文 / 繁體中文〔台灣〕 / 繁體中文〔香港／澳門〕)**

- **公式サイト / Official Website**: https://karuzip.com （[English](https://karuzip.com/en/) / [한국어](https://karuzip.com/ko/) / [简体中文](https://karuzip.com/zh-cn/) / [繁體中文（台灣）](https://karuzip.com/zh-tw/) / [繁體中文（香港／澳門）](https://karuzip.com/zh-hk/)）
- **最新配布版 / Latest Direct Release**: **v3.3.6**（2026-12-27 / 17.81 MB / `17,814,409` bytes）
- **SHA-256 (`Karuzip_3.3.6_x64-setup.exe`)**: `D90CD67B6303616F572ABF2C2CA20908001DEC2DD3608F4C4FD4C748C3C07E3F`（[VirusTotal](https://www.virustotal.com/gui/file/d90cd67b6303616f572abf2c2ca20908001dec2dd3608f4c4fd4c748c3c07e3f)）
- **リリース履歴・過去版 / Release History & Previous Tags**: [GitHub Releases](https://github.com/AAAAAnson/karuzip/releases) ／ [更新履歴](https://karuzip.com/koushin-rireki.html)（直近タグ: [v3.3.5](https://github.com/AAAAAnson/karuzip/releases/tag/v3.3.5) · [v3.3.3](https://github.com/AAAAAnson/karuzip/releases/tag/v3.3.3)）

> このリポジトリは Karuzip の**公開配布専用**です（公式インストーラの公開・リリースノート・不具合報告用）。アプリ本体のソースコードは含みません。  
> This repository is for **public distribution and issue tracking only** (official installers, release notes, and third-party license notices). Application source code is not hosted here.

---

## 日本語（Japanese）

Karuzip は、ドラッグ＆ドロップや右クリックで ZIP・7z・RAR などの解凍（RAR は解凍のみ対応）や、ZIP・7z を含む 9 形式の作成ができる無料の Windows アプリです（日本語・英語・韓国語・簡体字中国語・繁体字中国語〔台湾／香港・澳門〕の 6 言語対応）。広告・バンドルソフト・テレメトリは一切ありません。

### ダウンロードと検証（v3.3.6・2026年12月27日公開）

- **GitHub Releases**: [最新版をダウンロード](https://github.com/AAAAAnson/karuzip/releases/latest)（`Karuzip_3.3.6_x64-setup.exe` / 17.81 MB / 17,814,409 bytes）
- **公式サイト固定 URL**: https://karuzip.com/download/Karuzip-Setup.exe
- **WinGet**: `winget install --id Karuzip.Karuzip -e`
- **Microsoft Store 版（Windows 11 向け）**: https://apps.microsoft.com/detail/9N9KD93CM84T （Microsoft による署名付きで、更新も Store が管理します。審査・配信日程は公式サイト版と独立して管理されるため、配信中の版数はストアの掲載情報をご確認ください）

公式サイト・GitHub 配布のインストーラは Authenticode コード署名なしのため、初回起動時に Windows SmartScreen の確認画面が表示される場合があります（[詳しい解説と確認手順](https://karuzip.com/smartscreen.html)）。PowerShell で SHA-256 を照合できます：

```powershell
Get-FileHash .\Karuzip_3.3.6_x64-setup.exe -Algorithm SHA256
# D90CD67B6303616F572ABF2C2CA20908001DEC2DD3608F4C4FD4C748C3C07E3F
```

### v3.3.6 の主な更新点

- **解凍前の文字化け確認とプレビュー**: ZIP（分割 ZIP を含む）・LZH・LHA で文字化けが疑われる場合、解凍前に文字コード（自動 / UTF-8 / CP932 / CP949 / GBK / Big5）を切り替え、プレビューで確認してから解凍できます（今回の解凍のみに適用）。
- **同名ファイルの検索・比較**: ファイル名検索、サイズ差・更新日時差での絞り込み、ページ送りに対応。初期選択は「両方を残す」で、選んだ操作は絞り込みで非表示の項目を含む全件に適用されます（上書き時は再確認）。
- **失敗した項目のみの再試行**: 一括解凍の結果を原因別に確認し、完了済み・中止済みを繰り返さず失敗分だけを再試行できます。不足巻がある分割書庫は巻を追加して個別に再開できます。
- **応答の遅い保存先のバックグラウンド確認**: ネットワーク共有フォルダーなどの確認中もほかの操作を続けられ、保存先の変更や確認の中止も選べます。
- **自動更新とインストーラーの改善**: 更新ダウンロード中の中止確認・再試行、更新画面からの再試行・手動起動、ダーク／ライト表示を改善しました（※3.3.5 から更新する際は従来の 6 言語テキスト要約が表示され、図入りの更新案内は 3.3.6 導入後の次回更新から表示されます。v1.4.0 以前からのみ署名鍵移行に伴う手動更新が一度必要です）。3.3.3／3.3.5 の分割書庫右クリック解凍や圧縮設定の終了確認も引き続き利用できます。

### 主な特長

- **解凍 320 拡張子**（動作検証済み 230・実機検証済み 12）・拡張子を変えない**スマート解凍**に対応
- **圧縮 9 形式**（ZIP / 7z / TAR / GZIP / BZIP2 / XZ / WIM / CAB / ISO。AES-256 暗号化と分割作成は ZIP・7z のみ対応。**RAR の作成は非対応**）
- 解凍パスワード帳（Windows 資格情報マネージャー保管・`.kzbk` 暗号化バックアップ。一時手入力パスワードは非保存）
- オフラインの「画像とPDF」ワークベンチ、最大 2 タスク並列解凍、起動中のみ動作する監視フォルダー自動処理、3 項目検証つき処理記録
- コマンドライン `karuzip-cli`（13 操作）とローカル MCP サーバー `karuzip-mcp` を同梱（Store 版はアプリ実行エイリアスで起動）
- ガイド: [使い方ガイド](https://karuzip.com/tsukaikata.html) ／ [更新履歴](https://karuzip.com/koushin-rireki.html) ／ [安全性](https://karuzip.com/anzen.html) ／ [CLI](https://karuzip.com/cli.html) ／ [MCP](https://karuzip.com/ai-agent.html) ／ [運営者情報](https://karuzip.com/operator.html)

---

## English

Karuzip is a free, ad-free Windows 11/10 (64-bit) archive utility with zero bundled software and zero app telemetry. It supports 6 display languages (Japanese, English, Korean, Simplified Chinese, Traditional Chinese Taiwan, and Traditional Chinese Hong Kong / Macau) across the app UI, installer, and File Explorer context menus.

- **Download**: [GitHub Releases](https://github.com/AAAAAnson/karuzip/releases/latest) (`Karuzip_3.3.6_x64-setup.exe`, 17.81 MB / 17,814,409 bytes) · [Direct Website Installer](https://karuzip.com/download/Karuzip-Setup.exe) · `winget install --id Karuzip.Karuzip -e`
- **Microsoft Store (Windows 11)**: https://apps.microsoft.com/detail/9N9KD93CM84T (Signed by Microsoft with updates managed through Microsoft Store; Store releases follow an independent review schedule—check the Store listing for the currently published Store version.)
- **Verify SHA-256**: `D90CD67B6303616F572ABF2C2CA20908001DEC2DD3608F4C4FD4C748C3C07E3F` ([SmartScreen & verification guide](https://karuzip.com/en/smartscreen.html))
- **What’s new in v3.3.6**: Preview and switch filename encodings (Auto / UTF-8 / CP932 / CP949 / GBK / Big5) before extracting garbled ZIP, LZH, or LHA archives; search, filter, and page through matching destination files (`Keep both` by default, confirmation before replacing); review batch extraction failures by reason and retry only failed items; check slow network folders in the background; improved updater recovery and dark/light installer legibility. Updating from 3.3.5 displays the legacy six-language plain-text summary, while the illustrated update dialog takes effect on the next update received from 3.3.6. Split-archive right-click extraction (3.3.3) and compression dialog safeguards (3.3.5) remain included.
- **Core capabilities**: Extract 320 registered extensions (230 sample-tested, 12 verified on Windows); create 9 formats (ZIP, 7z, TAR, GZIP, BZIP2, XZ, WIM, CAB, ISO; RAR is extract-only under the unRAR license); local Image & PDF workbench; `karuzip-cli` (13 actions) & local `karuzip-mcp` stdio server.
- **Docs**: [User Guide](https://karuzip.com/en/how-to-use-karuzip.html) · [Changelog](https://karuzip.com/en/changelog.html) · [Safety](https://karuzip.com/en/is-karuzip-safe.html) · [CLI](https://karuzip.com/en/cli.html) · [MCP](https://karuzip.com/en/mcp-server.html)

---

## 한국어 (Korean)

Karuzip은 광고, 번들 프로그램, 앱 사용 기록 전송이 없는 무료 Windows 11 / 10 (64비트) 압축·압축 풀기 프로그램입니다(한국어·일본어·영어·중국어 간체·대만 번체·홍콩/마카오 번체 6개 언어 지원).

- **다운로드**: [GitHub Releases](https://github.com/AAAAAnson/karuzip/releases/latest) (`Karuzip_3.3.6_x64-setup.exe`, 17.81 MB / 17,814,409 bytes) · [공식 웹사이트 설치 파일](https://karuzip.com/download/Karuzip-Setup.exe) · `winget install --id Karuzip.Karuzip -e`
- **Microsoft Store (Windows 11)**: https://apps.microsoft.com/detail/9N9KD93CM84T (Microsoft 서명이 적용되며 업데이트도 Microsoft Store에서 관리합니다. 스토어 버전은 별도 심사 일정으로 독립 배포되므로 현재 제공 버전은 스토어 페이지를 확인해 주세요.)
- **SHA-256 해시값**: `D90CD67B6303616F572ABF2C2CA20908001DEC2DD3608F4C4FD4C748C3C07E3F` ([SmartScreen 및 해시 확인 안내](https://karuzip.com/ko/smartscreen.html))
- **v3.3.6 주요 변경 사항**: ZIP(분할 ZIP 포함)·LZH·LHA 압축을 풀기 전에 인코딩을 전환해 깨진 파일 이름을 미리 확인하고 수정할 수 있으며, 이름이 같은 파일 검색·크기/수정 시간 차이 필터·비교(기본값 ‘둘 다 유지’, 덮어쓰기 재확인), 일괄 작업에서 원인별 확인 및 실패한 항목만 다시 시도, 느린 대상 폴더의 백그라운드 확인, 업데이트 재시도 및 라이트/다크 설치 화면 가독성을 개선했습니다(3.3.5에서 업데이트할 때는 기존 6개 언어 텍스트 요약이 표시되며, 아이콘이 포함된 새 업데이트 안내는 3.3.6 설치 후 다음 업데이트부터 표시됩니다). 3.3.3/3.3.5의 분할 압축 우클릭 해제와 압축 설정 닫기 확인 기능도 그대로 유지됩니다.
- **문서**: [한국어 홈](https://karuzip.com/ko/) · [사용 가이드](https://karuzip.com/ko/guide.html) · [업데이트 기록](https://karuzip.com/ko/changelog.html)

---

## 简体中文（Simplified Chinese）

Karuzip 是免费、无广告、无捆绑软件、不收集客户端使用记录的 Windows 11 / 10（64 位）解压与压缩软件，支持简体中文、繁体中文（台湾）、繁体中文（香港及澳门）、日语、英语、韩语六种界面语言。支持 320+ 种格式查看与解压、ZIP / 7z 等 9 种格式创建（受 unRAR 许可限制，RAR 仅支持查看与解压），随附本地图片与 PDF 离线工具、`karuzip-cli` 与 `karuzip-mcp`。

- **官方下载**：[GitHub Releases](https://github.com/AAAAAnson/karuzip/releases/latest)（`Karuzip_3.3.6_x64-setup.exe`，17.81 MB / 17,814,409 bytes）· [官网安装包直链](https://karuzip.com/download/Karuzip-Setup.exe) · `winget install --id Karuzip.Karuzip -e`
- **Microsoft Store（Windows 11）**：https://apps.microsoft.com/detail/9N9KD93CM84T （由 Microsoft 签名并负责更新；商店审核与分发独立进行，当前可用版本以商店页面为准）
- **SHA-256 校验值**：`D90CD67B6303616F572ABF2C2CA20908001DEC2DD3608F4C4FD4C748C3C07E3F`（官网安装包无 Authenticode 签名，安装前请核对下载来源与 SHA-256：[核验说明](https://karuzip.com/zh-cn/safety.html)）
- **v3.3.6 更新内容**（解压前可修正乱码文件名、对比同名文件。批量解压时可只重试失败项。）：
  - **解压前修正乱码**：文件名显示不对时，换一种编码，预览无误后再解压。
  - **对比同名文件**：搜索文件名，比较大小和修改时间，再决定保留两者、跳过还是覆盖。
  - **只重试失败项**：按原因查看失败任务。已成功的任务不会重复执行，补齐分卷后可单独继续。
  - **在后台检查目标文件夹**：等待检查结果时，可以先做其他操作，也可以更换文件夹或停止检查。
- **中文文档**：[简体中文首页](https://karuzip.com/zh-cn/) · [使用指南](https://karuzip.com/zh-cn/guide.html) · [更新日志](https://karuzip.com/zh-cn/changelog.html)

---

## 繁體中文（台灣）

Karuzip 為免費、無廣告、無搭售軟體且不傳送桌面端使用記錄的 Windows 11 / 10（64 位元）壓縮與解壓縮軟體，支援繁體中文（台灣）、繁體中文（香港及澳門）、簡體中文、日文、英文、韓文六種介面語言。支援 320+ 種格式檢視與解壓縮、ZIP / 7z 等 9 種格式建立（RAR 依授權規範僅供讀取與解壓縮），並內建本機圖片與 PDF 批次工具、`karuzip-cli` 與 `karuzip-mcp`。

- **官方下載**：[GitHub Releases](https://github.com/AAAAAnson/karuzip/releases/latest)（`Karuzip_3.3.6_x64-setup.exe`，17.81 MB / 17,814,409 bytes）· [官網安裝程式](https://karuzip.com/download/Karuzip-Setup.exe) · `winget install --id Karuzip.Karuzip -e`
- **Microsoft Store（Windows 11）**：https://apps.microsoft.com/detail/9N9KD93CM84T （由 Microsoft 簽署並負責更新；商店審核與發行進度獨立管理，目前提供的版本請以商店頁面為準）
- **SHA-256 雜湊值**：`D90CD67B6303616F572ABF2C2CA20908001DEC2DD3608F4C4FD4C748C3C07E3F`（官網安裝程式不含 Authenticode 簽章，安裝前請核對來源與 SHA-256：[安全性與核對說明](https://karuzip.com/zh-tw/safety.html)）
- **v3.3.6 更新內容**（解壓縮前可修正亂碼檔名、比較同名檔案。批次解壓縮時可只重試失敗的項目。）：
  - **解壓縮前修正亂碼**：檔名顯示不正確時，換一種編碼，預覽無誤後再解壓縮。
  - **比較同名檔案**：搜尋檔名，比較大小和修改時間，再決定兩者都保留、略過還是覆寫。
  - **只重試失敗項目**：依原因檢視失敗作業。已成功的作業不會重複執行，補齊分割檔後可單獨繼續。
  - **在背景檢查目的資料夾**：等待檢查結果時，可以先進行其他操作，也可以改選資料夾或停止檢查。
- **中文說明**：[台灣繁體首頁](https://karuzip.com/zh-tw/) · [使用教學](https://karuzip.com/zh-tw/guide.html) · [版本歷程](https://karuzip.com/zh-tw/changelog.html)

---

## 繁體中文（香港／澳門）

Karuzip 是免費、無廣告、無捆綁軟件且不傳送桌面版使用記錄的 Windows 11 / 10（64 位元）壓縮與解壓縮軟件，支援繁體中文（香港及澳門）、繁體中文（台灣）、簡體中文、日文、英文、韓文六種介面語言。支援 320+ 種格式檢視與解壓縮、ZIP / 7z 等 9 種格式建立（RAR 依授權限制只供讀取與解壓縮），並提供本機圖片與 PDF 離線工作台、`karuzip-cli` 及 `karuzip-mcp`。

- **官方下載**：[GitHub Releases](https://github.com/AAAAAnson/karuzip/releases/latest)（`Karuzip_3.3.6_x64-setup.exe`，17.81 MB / 17,814,409 bytes）· [官網安裝程式](https://karuzip.com/download/Karuzip-Setup.exe) · `winget install --id Karuzip.Karuzip -e`
- **Microsoft Store（Windows 11）**：https://apps.microsoft.com/detail/9N9KD93CM84T （由 Microsoft 簽署及負責更新；商店審核及發佈進度獨立管理，目前可用版本以商店頁面為準）
- **SHA-256 雜湊值**：`D90CD67B6303616F572ABF2C2CA20908001DEC2DD3608F4C4FD4C748C3C07E3F`（官網安裝程式沒有 Authenticode 簽署，安裝前請核對下載來源及 SHA-256：[安全性與核實說明](https://karuzip.com/zh-hk/safety.html)）
- **v3.3.6 更新內容**（解壓縮前可修正檔案名稱亂碼、核對同名檔案。批次解壓縮時可只重試失敗項目。）：
  - **解壓縮前修正亂碼**：檔案名稱顯示不正確時，換一種編碼，預覽無誤後再解壓縮。
  - **核對同名檔案**：搜尋檔案名稱，比較大小和修改時間，再決定保留兩者、跳過還是取代。
  - **只重試失敗項目**：按原因查看失敗任務。已成功的任務不會重複執行，補齊分卷後可單獨繼續。
  - **在背景檢查目標資料夾**：等待檢查結果期間，可以先處理其他工作，亦可改選資料夾或停止檢查。
- **中文說明**：[香港繁體首頁](https://karuzip.com/zh-hk/) · [使用教學](https://karuzip.com/zh-hk/guide.html) · [版本更新](https://karuzip.com/zh-hk/changelog.html)

---

## お問い合わせ・不具合報告 / Feedback & Support

不具合のご報告・ご要望は、このリポジトリの [Issues](https://github.com/AAAAAnson/karuzip/issues) または `support@karuzip.com` までお寄せください（公開 Issue にはパスワードや個人情報を含むパスを記載しないでください）。

## プライバシー / Privacy

Karuzip デスクトップアプリは広告を表示せず、利用者の個人情報やファイル内容・ファイル名・利用履歴を収集・送信しません（アプリからの通信は自動更新の確認と、利用者が送信内容をプレビュー確認したうえで行う任意の操作のみです）。

## ライセンス / Licenses

本体は無償で提供されます（[LICENSE](LICENSE)）。

Karuzip は解凍・圧縮エンジンとして、以下のソフトウェアを**改変せず**同梱・使用しています。第三者ライセンスの全文は [licenses/](licenses/) を参照してください（同じものがインストール先の `licenses` フォルダーにも入っています）。

| 同梱ソフトウェア / Component | ライセンス / License | ソースコード / Source |
|---|---|---|
| **7-Zip 26.06** | 主に GNU LGPL、一部 BSD および unRAR 制限（[全文](licenses/7-Zip-License.txt)／[日本語](licenses/7-Zip-License-ja.txt)） | https://www.7-zip.org/download.html （`7z2606-src.7z`） |
| **unar / lsar 1.8.1** | GNU LGPL 2.1（[全文](licenses/unar-LGPL-2.1.txt)） | 対応する XADMaster / universal-detector の commit を [licenses/unar-NOTICE.txt](licenses/unar-NOTICE.txt) に記載 |
| **Foundation.1.0.dll**（Cocotron 由来、unar が使用） | MIT（[全文・来歴](licenses/Foundation-MIT.txt)） | MIT のためソース提供義務なし。判明している来歴は同ファイルに記載 |

RAR は **解凍のみ** に対応します（[unRAR ライセンス](licenses/unRAR-LICENSE.txt)により RAR 形式の作成は行いません）。
