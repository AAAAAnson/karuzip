# Karuzip（かるジップ）

**軽い・安心・広告なしの解凍/圧縮ソフト（Windows）**

Karuzip は Windows 用の無料の解凍・圧縮ソフトです。ZIP・7z・RAR などの中身を確認して、必要なファイルだけを解凍できます。圧縮時は ZIP や 7z など 9 形式から選べます。広告・バンドルソフト・テレメトリはありません。

**公式サイト: https://karuzip.com**（[English](https://karuzip.com/en/) / [한국어](https://karuzip.com/ko/)）

> このリポジトリは Karuzip の**配布専用**です（インストーラの公開・更新履歴・不具合報告のため）。アプリ本体のソースコードは含みません。

## ダウンロード

**[GitHub 版 v3.3.5 をダウンロード](https://github.com/AAAAAnson/karuzip/releases/tag/v3.3.5)**（Windows 10 / 11、x64）

- [公式サイト](https://karuzip.com/) から [インストーラー](https://karuzip.com/download/Karuzip-Setup.exe) を入手する場合は、サイトの配布バージョンをご確認ください。
- [Microsoft Store 版](https://apps.microsoft.com/detail/9N9KD93CM84T) は Windows 11 向けです。
  更新は Microsoft Store から届きます。GitHub 版と配信時期が異なる場合があります。

GitHub 版 v3.3.5 のインストーラーは 16.59 MB（17,398,399 バイト）です。

### 初回起動時の警告について（SmartScreen）

GitHub 版のインストーラーには Authenticode 署名がないため、初回起動時に Windows の SmartScreen が警告を表示することがあります。

自動更新ではアプリが更新用の電子署名を検証します。手動でダウンロードした場合は、ファイル名と SHA-256 を下記の値と照合できます。

[SmartScreen の警告について](https://karuzip.com/smartscreen.html)

PowerShell でファイルを保存したフォルダーを開き、次のコマンドを実行します。

```powershell
Get-FileHash .\Karuzip_3.3.5_x64-setup.exe -Algorithm SHA256
# 361E108CC765569E35DB31C1D132BA030C75CF66559ACDF79D560D17BCFE89B0
```

## v3.3.5 の変更点

- エクスプローラーの右クリックメニューから開いた圧縮設定は、変更がなければ Esc キーや右上の「×」ですぐに閉じられます。変更した場合は、破棄する前に確認できます。
- 解凍先に同名のファイルがあるときは、書庫内のファイルと比較できます。初期選択は「両方を残す」です。上書きする場合は、もう一度確認します。
- ライトモードとダークモードでツールバーやダイアログの余白を調整しました。「対応形式の一覧」では、拡張子で検索したり、圧縮できる形式に絞り込んだりできます。
- 公式サイト版や GitHub 版と Microsoft Store 版を併用する場合、エクスプローラーの「プログラムから開く」で、デスクトップ版は「Karuzip Desktop」、Store 版は「Karuzip」と表示されます。
- 分割された 7z、ZIP、RAR も引き続き右クリックで解凍できます。同じ書庫の分割ファイルを複数選んでも、解凍は一度で済みます。すべての分割ファイルを元の名前のまま同じフォルダーにそろえてください。

## v3.3.3 の変更点

- エクスプローラーで分割された 7z、ZIP、RAR ファイルを右クリックしたときに、解凍メニューが表示されるようになりました。`.7z.002`、`.zip.002`、`.z01`、`.r00` などのファイルからも解凍を始められます。
- 同じ書庫の分割ファイルを複数選んでも、解凍は一度で済みます。分割ファイルは名前を変えず、同じフォルダーにそろえてください。

[過去のリリース](https://github.com/AAAAAnson/karuzip/releases)

## 特長

- ドラッグ＆ドロップでかんたんに解凍・圧縮
- **解凍は 320 種類の拡張子に対応**（うち動作検証済み 230 種類、実機ファイルでの検証済み 12 種類）。ZIP・7z・RAR・tar・gz・LZH ほか
- **圧縮は ZIP・7z・TAR・GZIP・BZIP2・XZ・WIM・CAB・ISO の 9 形式に対応**（**RAR の作成は行いません**。下記ライセンス参照）
- パスワード付き（暗号化）書庫の解凍と作成に対応（AES-256。7z はファイル名も暗号化）
- **文字化けしたファイル名の一覧確認・手動文字コード切替に対応**（自動 / UTF-8 / 韓国語 CP949 / 日本語 CP932 / 簡体字 GBK / 繁体字 Big5）
- 分割書庫（`.zip.001` / `.part1.rar` など）の解凍と、ZIP・7z の分割書庫作成に対応
- エクスプローラーの右クリックメニューから解凍、内容の確認、圧縮を開始できます。選択内容と Windows のバージョンによって表示される項目が変わります。
- 「画像とPDF」ワークベンチで、画像の一括変換・リサイズ・軽量化や PDF の結合・抽出・分割・並べ替え・軽量化を別ファイルとして保存
- ローカル AI エージェント連携（`karuzip-mcp`）とコマンドライン（`karuzip-cli`）に対応。Microsoft Store 版では Windows のアプリ実行エイリアスから起動できます。
- 監視フォルダーの自動処理、解凍前チェック、検索できる処理記録に対応（自動処理は Karuzip を起動している間だけ動作します）
- 自動更新に対応（公式サイト版 v1.4.1 以降。v1.4.0 以前からは一度だけ手動更新が必要です。Store 版は Microsoft Store が更新します）
- **6 つの表示言語**（日本語、英語、韓国語、簡体字中国語、繁体字中国語［台湾］、繁体字中国語［香港・マカオ］）を設定から切り替えられます。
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
| **7-Zip 26.06** | 主に GNU LGPL、一部 BSD および unRAR 制限（[全文](licenses/7-Zip-License.txt)／[日本語](licenses/7-Zip-License-ja.txt)） | [7z2606-src.7z](https://github.com/ip7z/7zip/releases/download/26.06/7z2606-src.7z) |
| **unar / lsar 1.8.1** | GNU LGPL 2.1（[全文](licenses/unar-LGPL-2.1.txt)） | 対応する XADMaster / universal-detector の commit を [licenses/unar-NOTICE.txt](licenses/unar-NOTICE.txt) に記載 |
| **Foundation.1.0.dll**（Cocotron 由来、unar が使用） | MIT（[全文・来歴](licenses/Foundation-MIT.txt)） | MIT のためソース提供義務なし。判明している来歴は同ファイルに記載 |

RAR は **解凍のみ** に対応します（[unRAR ライセンス](licenses/unRAR-LICENSE.txt)により RAR 形式の作成は行いません）。
