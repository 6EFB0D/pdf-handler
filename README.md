# LeafDesk — pdf Handler for Windows

[![GitHub release](https://img.shields.io/github/v/release/6EFB0D/pdf-handler?style=flat-square)](https://github.com/6EFB0D/pdf-handler/releases/latest)
[![GitHub all releases](https://img.shields.io/github/downloads/6EFB0D/pdf-handler/total?style=flat-square&label=total%20downloads&cacheSeconds=3600)](https://github.com/6EFB0D/pdf-handler/releases)
[![GitHub release downloads](https://img.shields.io/github/downloads/6EFB0D/pdf-handler/v1.7.25/total?style=flat-square&label=v1.7.25%20downloads&cacheSeconds=3600)](https://github.com/6EFB0D/pdf-handler/releases/tag/v1.7.25)
[![License](https://img.shields.io/github/license/6EFB0D/pdf-handler?style=flat-square)](LICENSE)

**LeafDesk**（旧称 pdfHandler / PDFハンドラ）は、ファイルサーバーやローカルフォルダ上の PDF を、Windows デスクトップから効率よく閲覧・整理・編集するためのアプリケーションです。

| | |
|---|---|
| **製品紹介・購入** | [LeafDesk 製品ページ](https://office-goplan.com/leafdesk) |
| **ダウンロード** | [GitHub Releases](https://github.com/6EFB0D/pdf-handler/releases/latest) — **Latest = v1.7.24**。ページ下部の **Assets** から取得 |
| **お問い合わせ** | [Google フォーム](https://docs.google.com/forms/d/1NpXzk1kyUn2LhUzQhhMHq_tnT1oOGAsv561L-7nMfos/viewform) |

## できること

| 機能 | 説明 |
|------|------|
| PDF プレビュー | フォルダを開き、一覧から PDF を選んで右ペインに表示。メニュー「表示」→「プレビュー品質」で、速さ優先／標準／きれいさ優先を選べます（既定は標準）。倍率とページは数字でも指定できます |
| ファイル名変更 | プレビュー中でも F2 でリネーム（ファイルロックを回避） |
| PDF 結合・分割 | 複数 PDF の結合、ページ指定での分割。分割では「元の PDF を残す」を選べます（既定は残す） |
| N-up（面付け） | 複数ページを 1 枚にまとめる（2／4／6／9-in-1、用紙 A4／A3、縦／横）。配置はセルに合わせて回転、または原稿の向きのまま縮小 |
| ページ回転・編集 | プレビュー／サムネで表示中ページの回転、削除・挿入。複数ページの選択・複製・並べ替えにも対応 |
| ヘッダ／フッタ | 文書に付け外しできる。本文・図面を消さない |
| フォルダツリー | 階層表示。下層があるフォルダには展開印が付きます。ドラッグ＆ドロップでのコピー／移動。フォルダの作成・削除・名前変更 |
| 画面の折りたたみ | 左ペイン・中央ペイン・ページストリップを、境界のつまみまたはメニュー「表示」から折りたたみ／再表示。状態は次回起動まで残ります |
| 並べ替えの破棄 | ページ順を変えたあと、保存せず元に戻せる |
| ライセンス | 14 日間の試用のあと、アプリ内から買い切りライセンスを購入可能 |

詳細は [製品ページ](https://office-goplan.com/leafdesk) を参照してください。

## ダウンロード（インストーラ）

**Latest（`releases/latest`）は [v1.7.24](https://github.com/6EFB0D/pdf-handler/releases/latest) です。**  
次版の **[v1.7.25（prerelease）](https://github.com/6EFB0D/pdf-handler/releases/tag/v1.7.25)** もあります（標準倍率付近の見え方、倍率とページの直接入力。Assets から取得）。  
新規導入の安定版は当面 **v1.7.24** を推奨します。

**重要**: インストーラは Releases 各ページの **一番下「Assets」** から取得してください。ページ上部の「Source code (zip)」はアプリではありません。

1. [GitHub Releases](https://github.com/6EFB0D/pdf-handler/releases) を開く
2. ページを **下までスクロール** し、「**Assets**」を展開
3. 次のファイルから選ぶ:

| ファイル | 用途 |
|----------|------|
| `LeafDesk-<version>-prod-setup.zip` | ZIP を展開して中の `setup.exe` を実行（例: `LeafDesk-1.7.25-prod-setup.zip`。取説 .txt 同梱） |
| `LeafDesk-<version>-prod-setup.exe` | 同じインストーラの直接配布 |
| `LeafDesk-<version>-prod-setup-checksum.txt` | setup.exe の SHA-256（任意） |

4. **zip を展開した `setup.exe`**（または exe を直接）を実行
5. 画面の指示に従ってインストール（per-user・管理者権限不要）
6. スタートメニューまたはデスクトップのショートカットから起動

> **Source code (zip)** は GitHub が自動付与するソースアーカイブです。インストーラではありません。

### システム要件

- Windows 10 / 11（64bit）
- .NET 8.0 Runtime（インストーラに同梱）

### ソフトウェアの更新

- 起動時に新しいバージョンがあればお知らせします（自動ダウンロード・インストールは行いません）
- **ヘルプ → バージョン情報** で更新を確認できます

## ライセンス・試用

- **Standard 版（買い切り）**: ¥4,980（税込）— [製品ページ](https://office-goplan.com/leafdesk)
- **試用期間**: 初回起動から 14 日間
- **販売対象**: 有償ライセンスの直接販売は **日本国内** の個人・法人向けです。国外への直接販売は行いません。

## 変更履歴

[GitHub Releases](https://github.com/6EFB0D/pdf-handler/releases) の各バージョン説明を参照してください。

## サポート

- **[お問い合わせフォーム（Google フォーム）](https://docs.google.com/forms/d/1NpXzk1kyUn2LhUzQhhMHq_tnT1oOGAsv561L-7nMfos/viewform)**
- [support@office-goplan.com](mailto:support@office-goplan.com)

## このリポジトリについて

この GitHub リポジトリは **LeafDesk のダウンロード案内** 用です。プログラム本体は [Releases](https://github.com/6EFB0D/pdf-handler/releases/latest) のインストーラ（Assets）から取得してください。
