# Karuzip（かるジップ）

**軽い・安心・広告なしの解凍/圧縮ソフト（Windows）**

Karuzip は、ZIP・7z・RAR などをドラッグ＆ドロップや右クリックでかんたんに解凍／圧縮できる無料の Windows アプリです（日本語・英語・韓国語）。広告・バンドルソフト・テレメトリは一切ありません。

**公式サイト: https://karuzip.com**（[English](https://karuzip.com/en/) / [한국어](https://karuzip.com/ko/)）

> このリポジトリは Karuzip の**配布専用**です（インストーラの公開・更新履歴・不具合報告のため）。アプリ本体のソースコードは含みません。

## ダウンロード

**→ [最新版をダウンロード](https://github.com/AAAAAnson/karuzip/releases/latest)**（公式サイト・GitHub 配布版 v3.2.0）

- 公式サイトから: https://karuzip.com/download/Karuzip-Setup.exe （常に最新版）
- **Microsoft Store 版**: https://apps.microsoft.com/detail/9N9KD93CM84T
  （Microsoft の署名が付くため **SmartScreen の警告が出ません**。Windows 11 向け。更新の配信時期は公式サイト版と異なるため、ストアの掲載情報をご確認ください）

対応: Windows 11 / 10（64bit）／ 公式サイト・GitHub インストーラ: 15.69 MB（16,454,135 bytes）

### 初回起動時の警告について（SmartScreen）

公式サイト・GitHub で配布しているインストーラは現在**コード署名なし**のため、初回起動時に Windows の SmartScreen が「WindowsによってPCが保護されました」と青い画面で警告を表示することがあります。これはウイルスを検出したという意味ではなく、利用実績の少ない新しいアプリへの注意表示です。［詳細情報］→［実行］で起動できます。

警告を出したくない場合は、上記の **Microsoft Store 版**をご利用ください。

くわしい解説: https://karuzip.com/smartscreen.html

ご不安な場合は、配布ファイルの SHA-256 ハッシュをご確認ください（各リリースページにも記載しています）:

```powershell
Get-FileHash .\Karuzip_3.2.0_x64-setup.exe -Algorithm SHA256
# 65117E528A7F26660C6F2332639A0B841750BA75B622FF599FD60DC19FCDA68D
```

v3.2.0 では、拡張子を変えずに実内容から書庫や分割巻を自動判別し本来の Office 文書やアプリを保護する**スマート解凍とエクスプローラー右クリック「確認して解凍…」**、再起動・フォルダー移動・NAS 再接続をまたぐ**欠巻タスク復元（SHA-256 照合付き）**、検索・ピン留め・メモ・名前変更・`.kzbk` 暗号化バックアップを備えた**本機「解凍パスワード帳」**、完全成功したローカル解凍後に確認してから元ファイルを移せる**安全なごみ箱移動**、および**制御付き最大 2 タスク並列実行・取消隔離**を追加しました。v3.1.0 の「澄・間」デザイン／ダークモード「澄・夜」・画像とPDFワークベンチ・韓国語正式対応・ローカル AI エージェント／CLI 連携（`karuzip-mcp` 21 ツール※Store 版には非同梱／`karuzip-cli` 13 アクション）・9 形式作成も引き続き利用できます。

## 特長

- ドラッグ＆ドロップでかんたんに解凍・圧縮
- **解凍は 320 種類の拡張子に対応**（うち動作検証済み 230 種類、実機ファイルでの検証済み 12 種類）。ZIP・7z・RAR・tar・gz・LZH ほか
- **圧縮は ZIP・7z・TAR・GZIP・BZIP2・XZ・WIM・CAB・ISO の 9 形式に対応**（**RAR の作成は行いません**。下記ライセンス参照）
- パスワード付き（暗号化）書庫の解凍と作成に対応（AES-256。7z はファイル名も暗号化）
- **文字化けしたファイル名の一覧確認・手動文字コード切替に対応**（自動 / UTF-8 / 韓国語 CP949 / 日本語 CP932 / 簡体字 GBK / 繁体字 Big5）
- 分割書庫（`.zip.001` / `.part1.rar` など）の解凍と、ZIP・7z の分割書庫作成に対応
- 右クリックで「ここに解凍」「フォルダーに解凍」「中身を見る」や圧縮操作を選択（Windows 11 の Store 版は最初のメニューの `Karuzip` から操作。書庫だけを選んだときは圧縮項目を表示しません）
- 「画像とPDF」ワークベンチで、画像の一括変換・リサイズ・軽量化や PDF の結合・抽出・分割・並べ替え・軽量化を別ファイルとして保存
- ローカル AI エージェント連携（`karuzip-mcp`・現在公開中の Store 2.2 版には非同梱）およびコマンドライン `karuzip-cli`（13 アクション）に対応
- 監視フォルダーの自動処理、解凍前チェック、検索できる処理記録に対応（自動処理は Karuzip を起動している間だけ動作します）
- 自動更新に対応（公式サイト版 v1.4.1 以降。v1.4.0 以前からは一度だけ手動更新が必要です。Store 版は Microsoft Store が更新します）
- **日本語・英語・韓国語の 3 言語に対応**（設定で切り替え。右クリックメニューとファイル種別名も追従します）
- 広告・バンドルソフトなし、個人情報の収集・送信なし

## ドキュメント

- [使い方ガイド（実際の画面つき）](https://karuzip.com/tsukaikata.html) ／ [User Guide (English)](https://karuzip.com/en/how-to-use-karuzip.html) ／ [사용 가이드 (한국어)](https://karuzip.com/ko/guide.html)
- [更新履歴](https://karuzip.com/koushin-rireki.html)
- [これまでの歩みと開発予定](https://karuzip.com/kaihatsu.html) ／ [Roadmap](https://karuzip.com/en/roadmap.html) ／ [개발 로드맵](https://karuzip.com/ko/roadmap.html)
- [ローカル AI エージェント連携（MCP）](https://karuzip.com/ai-agent.html) ／ [CLI の使い方](https://karuzip.com/cli.html)
- [安全性について](https://karuzip.com/anzen.html)
- [運営者情報・お問い合わせ](https://karuzip.com/operator.html)

不具合のご報告・ご要望は、このリポジトリの [Issues](https://github.com/AAAAAnson/karuzip/issues) か support@karuzip.com までお願いします。

## プライバシー

Karuzip は広告を表示せず、利用者の個人情報を収集・送信しません（アプリからの通信は自動更新の確認と、利用者が明示的に送信ボタンを押した不具合報告のみです）。

## ライセンス

本体は無償で提供されます（[LICENSE](LICENSE)）。

Karuzip は解凍・圧縮エンジンとして、以下のソフトウェアを**改変せず**同梱・使用しています。第三者ライセンスの全文は [licenses/](licenses/) を参照してください（同じものがインストール先の `licenses` フォルダーにも入っています）。

| 同梱ソフトウェア | ライセンス | ソースコード |
|---|---|---|
| **7-Zip 25.01** | 主に GNU LGPL、一部 BSD および unRAR 制限（[全文](licenses/7-Zip-License.txt)／[日本語](licenses/7-Zip-License-ja.txt)） | https://www.7-zip.org/download.html （`7z2501-src.7z`） |
| **unar / lsar 1.8.1** | GNU LGPL 2.1（[全文](licenses/unar-LGPL-2.1.txt)） | 対応する XADMaster / universal-detector の commit を [licenses/unar-NOTICE.txt](licenses/unar-NOTICE.txt) に記載 |
| **Foundation.1.0.dll**（Cocotron 由来、unar が使用） | MIT（[全文・来歴](licenses/Foundation-MIT.txt)） | MIT のためソース提供義務なし。判明している来歴は同ファイルに記載 |

RAR は **解凍のみ** に対応します（[unRAR ライセンス](licenses/unRAR-LICENSE.txt)により RAR 形式の作成は行いません）。
