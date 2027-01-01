# スプラ動画コレクター（動画取り込み＋まとめ一覧）

- PC（`file:///` または `localhost`）: 保存フォルダ方式＋Tampermonkey連携スクリプトで、YouTube検索・収集・再生リスト作成ができます。
- GitHub Pages（https）: 既存ツールと同じ操作（まとめへの追加・移動・削除、ライブラリから削除、視聴済み、YouTubeに再生リスト作成など）ができます。
  変更は「⚙ 同期設定」でトークンを入れると、GitHub の `videos.json` `lists.json` `playlists.json` に自動で保存されます。
  YouTubeの検索・収集と「YouTubeに再生リスト作成」は、PCで連携スクリプト v3.2.0 以降が検出できているときだけ使えます。
  - `?view=1` を付けるとPCでも閲覧モード、`?view=0` で通常モードになります。
- 動画データ `videos.json` `lists.json` `playlists.json` は、保存フォルダの中身をリポジトリのフォルダにコピーして置いてください。
