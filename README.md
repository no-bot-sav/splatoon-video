# スプラ動画コレクター（動画取り込み＋まとめ一覧）

- PC（`file:///` または `localhost`）: 保存フォルダ方式＋Tampermonkey連携スクリプトで、YouTube検索・収集ができます。
- GitHub Pages（https）: PCでは連携スクリプト v3.2.0 以降で検索・収集もできます。スマホでは閲覧・再生・URL貼り付けでの動画追加ができ、「⚙ 同期設定」でトークンを入れると GitHub の `videos.json` に自動で保存されます。
  - `?view=1` を付けるとPCでも閲覧モード、`?view=0` で通常モードになります。
- 動画データ `videos.json` `lists.json` `playlists.json` は、保存フォルダの中身をリポジトリのフォルダにコピーして置いてください。
