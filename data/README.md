# data/ — サイトの中身（正本はGoogleスプレッドシート）

このフォルダのCSVは、Googleスプレッドシートの各シートと1対1で対応します。
シート名 = ファイル名（拡張子なし）。1行目は列名で、スプレッドシートでも同じ列名を使います。

| ファイル | 中身 |
|---|---|
| artists.csv | 人物。カード・要点・SNS・写真クレジット。legend=1 でトップの「レジェンド」枠に入り、カードに LEGEND マーク |
| timeline.csv | バンド変遷（年表） |
| gear.csv | 使用機材 |
| gear_videos.csv | 機材が映る動画（YouTube埋め込み。メーカー・販売店・音楽メディアの公式チャンネルのみ） |
| songs.csv | 代表曲・公式動画（公式YouTube。`source_url` は動画のURL）。`point_ja` に「聴きどころ」、その出典を `point_source_url` / `point_source_label` に |
| style.csv | 奏法の特徴（1行1項目。`order` 順。1行でもあるとページタイトルが「奏法・使用機材・代表曲」型になる） |
| stories.csv | 「恋と素顔」のエピソード（1行1話。`order` 順。`kind`＝恋愛／結婚／友情など）。本人の発言か信頼できる報道で確認できた話だけを載せ、噂や、暴力・病気・子どもに関する話は載せない（取り込みの対象外。CSVを直接編集） |
| relations.csv | ギタリスト同士のつながり（`kind`＝奏法／同じ時代／共演／影響など、`reason_ja`＝理由）。`artist_id` と `other_id` の両方のページの「つながりのあるギタリスト」に出る。出典がない行は編集部の見立て |
| career.csv | 経歴の「主なできごと」年表（1行1つのできごと。`year` が空なら最後に表示） |
| discography.csv | 代表作（アルバム・シングル・参加作・映像）。`kind` はアルバム／シングル／参加アルバム／映像など |
| japan.csv | 来日情報 |
| glossary.csv | 機材・奏法の用語集。`category`＝guitar／technique／amp／effects、`example_ja`＝使用例（人物ページに出典つきで載せた内容だけを書く）、`artist_ids`＝使用例からリンクする人物のid（空白区切り） |
| news.csv | 更新情報 |
| shop_items.csv | 個人輸入ガイドの「どこで買えるか」一覧。`affiliate_url` を入れるとそのリンクを使い、ページに「PR」表記が出る（スプレッドシート取り込みの対象外。CSVを直接編集） |

## 共通の列
- `status` … `draft`（AIの下書き・確認待ち）／`approved`（本人確認済み＝公開）
  - 本番ビルドでは `approved` の行だけが表示されます。
  - `npm run dev`、環境変数 `SHOW_DRAFTS=1`、Cloudflare Pages の master 以外のブランチ（確認用）では `draft` も「確認待ち」バッジ付きで表示されます。
- `source_url` … 出典URL
- `source_label` … `公式`（本人・メーカー・レーベル）／`インタビュー`（本人の発言が載った記事）／`資料`（報道・事典などの記録）
- `checked_on` … 確認日（YYYY-MM-DD）

## スプレッドシートから取り込む
`npm run sync:sheets` で、スプレッドシートの各シートをCSVとして取り込みます（`scripts/sync-sheets.mjs` 参照）。

## 機材の画像（gear.csv）

- `illust`: 画像がないときに出すイメージ図の形。`superstrat`（ストラト型）/ `singlecut`（レスポール型）/ `doublecut`（SG型）/ `acoustic`（アコースティック）/ `amp-head` / `amp-stack` / `amp-combo` / `modeler` / `pedal`
- `image_url`: 実物の写真（サイト内に置く場合は `public/images/gear/` に保存し `/images/gear/xxx.jpg` と書く）。**使用許可のあるもの（CCライセンス・パブリックドメイン等）だけ**。メーカー公式サイトやSNSの写真は転載しない
- 画像の形をそろえる: 480×480の正方形・白背景・機材を中央に。ギターは縦向きでヘッドが上（横向きの商品画像は回転する）。アンプ・エフェクターは正面
- `image_credit` / `image_license` / `image_source_url`: 写真の作者・ライセンス（例: CC BY-SA 4.0）・元ページ。メーカーから使用許可を得た商品画像は `image_license` を「メーカー許諾」、`image_credit` を社名にすると「画像提供：社名」と表示（許可の記録は /mnt/project-files/shred-queens/画像使用許可の記録.md）。`image_url` を入れたら必ず3つとも埋める
