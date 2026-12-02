# sd.pages

静的サイト。公開先: https://tkoi125.github.io/site/

## 構成

- `index.html` … トップ（ページ一覧）
- `assets/pages.js` … ページ定義（slug / title / desc / date の配列）
- `assets/site.css` … 全ページ共通CSS
- `assets/img/` … 画像
- `pages/` … 各ページのHTML

## ページの追加手順

1. `pages/<slug>.html` を作る（既存ページをコピーすると早い。共通ヘッダーと `../assets/site.css` の読み込みをそのまま使う）
2. `assets/pages.js` の `PAGES` 配列に1行追加する（slug はファイル名と一致させる）
3. commit して push すれば、トップの一覧に自動で出る

## 共通ルール

- 角丸なし・影なし、白基調＋1px罫線＋赤アクセント（量販店風）
- ダーク/ライト切替はヘッダーのボタン（初期値は端末設定、保持はページ内のみ）
- 画像は `assets/img/` に同梱し、相対パスで参照する
