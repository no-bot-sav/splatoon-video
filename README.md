# スプラ動画コレクター（動画取り込み＋まとめ一覧）

攻略ツールから「動画コレクター」「振り返り（まとめ一覧）」だけを切り出した単独ツールです。

- PC（`file:///` または `localhost` で開く）: これまでと同じく、保存フォルダ方式＋Tampermonkey連携スクリプトで動きます。
- スマホ（GitHub Pages などの https で開く）: 閲覧モード。同じ場所に置いた `videos.json` / `lists.json` / `playlists.json` を読み込み、一覧・絞り込み・再生ができます。「視聴済み」「★」はその端末の中だけに保存されます。
  - `?view=1` を付けるとPCでも閲覧モード、`?view=0` で通常モードになります。

## ファイル
- `index.html` … ツール本体
- `favicon.svg` `favicon.ico` `apple-touch-icon.png` `icon-*.png` `manifest.webmanifest` … アイコン・ホーム画面用
- （任意）`videos.json` `lists.json` `playlists.json` … 保存フォルダの中身をコピーして置くと、スマホで読み込まれます
