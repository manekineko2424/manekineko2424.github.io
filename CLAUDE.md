# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

iOSアプリのポートフォリオサイト。目的はApp Storeへの入り口を広げてインストールを増やすこと。GitHub Pagesで静的ファイルとして公開している。ビルドツール・パッケージマネージャー不要。

## Local Preview

`index.html` をブラウザで直接開くだけで確認できる。`file://` で動作するよう `fetch()` は使わない。

サーバーが必要な場合（CORS等）:
```bash
python3 -m http.server 8000
```

## Deploy

`main` ブランチに `git push` するだけ。GitHub Pagesが自動で配信する。

## Architecture

シングルページ構成（`index.html` のみ）。アプリごとに個別ページは作らない。

```
Portfolio/
├── index.html              # アプリカード一覧ページ
├── css/
│   └── style.css
├── js/
│   └── main.js             # 軽量インタラクションのみ
└── assets/
    └── apps/
        └── <app-name>/
            ├── icon.png
            └── screenshots/
```

## Adding a New App

1. `assets/apps/<app-name>/` にアイコン（`icon.png`）とスクリーンショットを追加
2. `index.html` のアプリカードセクションに対応するHTMLブロックを追記

## Constraints

- npm・ビルドツール不要。外部依存はCDN経由のみ（Google Fonts、アイコン等）
- App StoreリンクはすべてiOS向け: `https://apps.apple.com/...`
- モバイルファーストで設計（375px基準）。iPhoneユーザーが主な訪問者
