# go jp rss

[各府省の新着情報](https://www.gov-online.go.jp/info/index.html) を RSS にするツール

## 概要

このプロジェクトは、[各府省の新着情報](https://www.gov-online.go.jp/info/index.html) ウェブページから情報を取得し、RSS フィードに変換するツールです。GitHub Actions を使用して毎日自動的に実行され、最新の情報を RSS フィードとして提供します。

[www.gov-online.go.jp-info.rss](https://t-ashula.github.io/go-jp-rss/www.gov-online.go.jp-info.rss)

## 機能

- 各府省の新着情報ウェブページから情報を取得
- HTML を解析して RSS フィードに変換
- 最大 40 件の情報を RSS フィードに含める
- 取得したページの最後の記事が 1 週間より古い場合は、次のページの取得を停止

## セットアップ

### 必要条件

- Node.js 24
- npm

### インストール

```bash
# リポジトリをクローン
git clone https://github.com/t-ashula/go-jp-rss.git
cd go-jp-rss

# 依存関係をインストール
npm install
```

### 実行方法

```bash
npm run generate
```

通常は、一覧の先頭から前回の先頭記事（`media/*/LAST` に記録した URL）の直前までを新着として扱います。新着があれば `feed/www.gov-online.go.jp-info.rss` を新着記事だけで上書きし、なければ既存の RSS ファイルを維持します。

#### 環境変数

`IGNORE_LAST=1` を指定すると、`LAST` を読み込まず、一覧の先頭から最大 40 件を RSS に収録します。

```bash
IGNORE_LAST=1 npm run generate
```

## GitHub 連携

- GitHub Actions により日本時間 13:30 に毎日自動実行
- `IGNORE_LAST=1` で毎回最大 40 件を収録
- RSS の内容が変わったときだけ、RSS ファイルをコミットして push
- GitHub Pages で RSS フィードを公開 (`https://<username>.github.io/go-jp-rss/www.gov-online.go.jp-info.rss`)

## 技術スタック

- TypeScript
- Node.js
- jsdom (HTML 解析)
- pino (ロギング)
- GitHub Actions (自動実行)
- GitHub Pages (配信)
