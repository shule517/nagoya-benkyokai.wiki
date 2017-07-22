# 名古屋勉強会らむだ WebAPIリファレンス
名古屋の勉強会情報をjsonで返します。

## ① 勉強会一覧
名古屋の勉強会一覧を返します。
##### リクエストURL
- `http://nagoya-benkyokai.com/api/v1/events`
##### サンプル
- [http://nagoya-benkyokai.com/api/v1/events](http://nagoya-benkyokai.com/api/v1/events)
##### レスポンスフィールド

|パラメータ|型|説明|例|
|--|--|--|--|
|id|整数|勉強会のid(ユニーク)|1505|
|source|文字列|"connpass" or "doorkeeper" or "atnd"|doorkeeper|
|event_id|整数|connpass / Doorkeeper / ATNDで管理されている勉強会のid(source と event_idでユニークになる)|61170|
|title|文字列|タイトル|第3回 ガンダムナイト＠名古屋ギークバー|
|catch|文字列|キャッチ|【概要】\n\n昨年開催し好評だった『ガンダムナイト』を今年も、やろうと思います。\n\n\nガンダム好き同士で語りたい\nランバ・ラルについて語りたい\nジーク・ジオンと叫びたい\nとりあえず敬礼したい\nZまでくらいしかしらないんだが（ファースト世代）\nガンダムとガンダムが戦う意味が分からない（ファースト世代）\n\n\nなどなど、ガンダムが多少でも好きであれば楽しめる会にしたいと思います。\n※濃い目の話もテーブルで存分に語れます\n\n【今回の範囲】\n\nファースト（ORIGINを含む　※）をメインとしていますが、\nその他、いずれかのシリーズでも事前にお知らせ頂ければ調整可能です。\n\n※ 「ORIGINは認めていない」という方もぜひ、ファーストとの違いなど、発見の場になるのではと思います。\n\n参考資料としては劇場版3部作、ORIGIN Ⅰ～Ⅴ（Ⅴは2017/9/2 より公開予定）\n\n【スピーカー紹介】\n\n※テーマ、内容・順序は微調整の可能性あり\n\n19:15〜  前説： ガンダムクイズ\n\n19:30〜 1.テーマ：「ホワイトベースの操艦者について」\n\n中村 さん\n\nhttps://www.facebook.com/nakamura.local\n\n20:30〜 2.テーマ：「トミノ・ファーストVSヤスヒコ・オリジン」　あなたはドッチ派？\n\n岡本 さん\n\nhttps://www.facebook.com/tetsuharu.okamoto.3\n\nガンダム会議in浜松 主催\n\n3.テーマ：　\n\n【募集】\n\n何か語りたい、という方も募集しています。\nご希望される方はお知らせください＾＾\n\n【連絡先】　相澤\nhttps://www.facebook.com/emiko.aizawa\n\n\n\n名古屋ギークバーについて\n\n毎週月曜日 19:00- 名古屋・新栄のピアノバー「PIANO BAR club Adriana」さんをお借りして開催しています。\n入場料：1500円（本件イベントの参加費用によって充当されます\n\nソフトドリンク、スナック類は無料です。\nアルコール、フード類は有料（キャッシュオンデリバリ）です。\n電源、Wi-Fiは完備しています。\n\n店内は原則禁煙です。タバコは入り口付近でお願いします。|
|description|文字列|概要(HTML形式)|\u003ch1\u003e【概要】\u003c/h1\u003e\n\n\u003cp\u003e昨年開催し好評だった『ガンダムナイト』を今年も、やろうと思います。\u003c/p\u003e\n\n\u003cul\u003e\n\u003cli\u003eガンダム好き同士で語りたい\u003c/li\u003e\n\u003cli\u003eランバ・ラルについて語りたい\u003c/li\u003e\n\u003cli\u003eジーク・ジオンと叫びたい\u003c/li\u003e\n\u003cli\u003eとりあえず敬礼したい\u003c/li\u003e\n\u003cli\u003eZまでくらいしかしらないんだが（ファースト世代）\u003c/li\u003e\n\u003cli\u003eガンダムとガンダムが戦う意味が分からない（ファースト世代）\u003c/li\u003e\n\u003c/ul\u003e\n\n\u003cp\u003eなどなど、ガンダムが多少でも好きであれば楽しめる会にしたいと思います。\u003cbr\u003e\n※濃い目の話もテーブルで存分に語れます\u003c/p\u003e\n\n\u003ch1\u003e【今回の範囲】\u003c/h1\u003e\n\n\u003cp\u003eファースト（ORIGINを含む　※）をメインとしていますが、\u003cbr\u003e\nその他、いずれかのシリーズでも事前にお知らせ頂ければ調整可能です。\u003c/p\u003e\n\n\u003cp\u003e※ 「ORIGINは認めていない」という方もぜひ、ファーストとの違いなど、発見の場になるのではと思います。\u003c/p\u003e\n\n\u003cp\u003e参考資料としては劇場版3部作、ORIGIN Ⅰ～Ⅴ（Ⅴは2017/9/2 より公開予定）\u003c/p\u003e\n\n\u003ch1\u003e【スピーカー紹介】\u003c/h1\u003e\n\n\u003cp\u003e※テーマ、内容・順序は微調整の可能性あり\u003c/p\u003e\n\n\u003ch2\u003e19:15〜  前説： ガンダムクイズ\u003c/h2\u003e\n\n\u003ch2\u003e19:30〜 1.テーマ：「ホワイトベースの操艦者について」\u003c/h2\u003e\n\n\u003ch3\u003e中村 さん\u003c/h3\u003e\n\n\u003cp\u003e\u003ca href=\"https://www.facebook.com/nakamura.local\" rel=\"nofollow\"\u003ehttps://www.facebook.com/nakamura.local\u003c/a\u003e\u003c/p\u003e\n\n\u003ch2\u003e20:30〜 2.テーマ：「トミノ・ファーストVSヤスヒコ・オリジン」　あなたはドッチ派？\u003c/h2\u003e\n\n\u003ch3\u003e岡本 さん\u003c/h3\u003e\n\n\u003cp\u003e\u003ca href=\"https://www.facebook.com/tetsuharu.okamoto.3\" rel=\"nofollow\"\u003ehttps://www.facebook.com/tetsuharu.okamoto.3\u003c/a\u003e\u003c/p\u003e\n\n\u003cp\u003eガンダム会議in浜松 主催\u003c/p\u003e\n\n\u003ch2\u003e3.テーマ：　\u003c/h2\u003e\n\n\u003ch2\u003e【募集】\u003c/h2\u003e\n\n\u003cp\u003e何か語りたい、という方も募集しています。\u003cbr\u003e\nご希望される方はお知らせください＾＾\u003c/p\u003e\n\n\u003cp\u003e【連絡先】　相澤\u003cbr\u003e\n\u003ca href=\"https://www.facebook.com/emiko.aizawa\" rel=\"nofollow\"\u003ehttps://www.facebook.com/emiko.aizawa\u003c/a\u003e\u003c/p\u003e\n\n\u003chr\u003e\n\n\u003ch1\u003e名古屋ギークバーについて\u003c/h1\u003e\n\n\u003cp\u003e毎週月曜日 19:00- 名古屋・新栄のピアノバー「PIANO BAR club Adriana」さんをお借りして開催しています。\u003cbr\u003e\n入場料：1500円（本件イベントの参加費用によって充当されます\u003c/p\u003e\n\n\u003cp\u003eソフトドリンク、スナック類は無料です。\u003cbr\u003e\nアルコール、フード類は有料（キャッシュオンデリバリ）です。\u003cbr\u003e\n電源、Wi-Fiは完備しています。\u003c/p\u003e\n\n\u003cp\u003e店内は原則禁煙です。タバコは入り口付近でお願いします。\u003c/p\u003e|
|event_url|文字列|connpass / Doorkeeper / ATNDの掲載URL|[https://geekbar.doorkeeper.jp/events/61170](https://geekbar.doorkeeper.jp/events/61170)|
|url|文字列|参考URL (ATNDのみ設定される)|null|
|logo_url|文字列|勉強会のロゴ画像|[https://dzpp79ucibp5a.cloudfront.net/groups_logos/1995_normal_1380975297_251035_156371434432231_4785187_n.jpg](https://dzpp79ucibp5a.cloudfront.net/groups_logos/1995_normal_1380975297_251035_156371434432231_4785187_n.jpg)|
|started_at|日時|イベント開催日時 (ISO-8601形式)|2017-07-17T10:30:00.000Z|
|ended_at|日時|イベント終了日時 (ISO-8601形式)|2017-07-17T13:00:00.000Z|
|place|文字列|開催会場|Club Adriana|
|place_enc|文字列|開催会場(エンコード済み)|Club%20Adriana|
|address|文字列|開催住所|名古屋市中区葵1-27-37シティハイツ1F|
|lat|小数|開催会場の緯度|35.170239|
|lon|小数|開催会場の経度|136.92266159999997|
|limit|整数|定員|30|
|accepted|整数|参加者数|13|
|waiting|整数|補欠者数|0|
|group_id|整数|グループID|1995|
|group_title|文字列|グループ名|名古屋ギークバー|
|group_url|文字列|グループページのURL|[https://geekbar.doorkeeper.jp/](https://geekbar.doorkeeper.jp/events/61170)|
|group_logo_url|文字列|グループのロゴ画像|[https://dzpp79ucibp5a.cloudfront.net/groups_logos/1995_normal_1380975297_251035_156371434432231_4785187_n.jpg](https://dzpp79ucibp5a.cloudfront.net/groups_logos/1995_normal_1380975297_251035_156371434432231_4785187_n.jpg)|
|update_time|日時|掲載情報の更新日時 (ISO-8601形式)|2017-07-13T03:20:27.165Z|
|hash_tag|文字列|ツイッター ハッシュタグ|null|
|twitter_list_name|文字列|ツイッターリスト名|第3回 ガンダムナイト|
|twitter_list_url|文字列|ツイッターリストURL|[https://twitter.com/nagoya_lambda/lists/35](https://twitter.com/nagoya_lambda/lists/35)|
|created_at|日時|データの作成日時|2017-07-16T15:01:09.996Z|
|updated_at|日時|データの更新日時|2017-07-16T15:01:43.789Z|

---

## ② ユーザ情報
指定ユーザの参加する勉強会一覧を返します。
##### リクエストURL
- `http://nagoya-benkyokai.com/api/v1/users/ユーザID` (ユーザID = 参加者のツイッターID)
##### サンプル
- [http://nagoya-benkyokai.com/api/v1/users/shule517](http://nagoya-benkyokai.com/api/v1/users/shule517)
##### レスポンスフィールド
- 「① 勉強会一覧」と同じ

---

## ③ グループ情報
指定グループの参加する勉強会一覧を返します。
##### リクエストURL
- `http://nagoya-benkyokai.com/api/v1/groups/グループ名` (グループ名 = 「① 勉強会一覧」のgroup_title)
##### サンプル
- [http://nagoya-benkyokai.com/api/v1/groups/名古屋ギークバー](http://nagoya-benkyokai.com/api/v1/groups/名古屋ギークバー)
##### レスポンスフィールド
- 「① 勉強会一覧」と同じ
