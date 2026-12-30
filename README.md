# スプラ動画コレクター（動画取り込み＋まとめ一覧）

- PC（`file:///` または `localhost` で開く）: 保存フォルダ方式＋Tampermonkey連携スクリプトで動きます。
- スマホ（GitHub Pages などの https で開く）: 閲覧モード。GitHub上の `videos.json` / `lists.json` / `playlists.json` を表示・再生でき、URLを貼って動画を追加できます。
  「⚙ 同期設定」でトークンを入れると、スマホで追加した動画・視聴済みの印が GitHub の `videos.json` に自動で保存され、PCでは GitHub Desktop の Fetch / Pull で受け取れます。
  - `?view=1` を付けるとPCでも閲覧モード、`?view=0` で通常モードになります。

## ファイル
- `index.html` … ツール本体
- `favicon.*` `apple-touch-icon.png` `icon-*.png` `manifest.webmanifest` … アイコン・ホーム画面用（Androidでは「共有」からの追加にも対応）
- 動画データ `videos.json` `lists.json` `playlists.json` は、保存フォルダの中身をリポジトリのフォルダにコピーして置いてください。
