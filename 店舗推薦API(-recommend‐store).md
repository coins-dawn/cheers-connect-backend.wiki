## /recommend-store
### 概要
* 駅を指定しておすすめの店舗情報(最大10件)と、店舗の代表飲み物情報を返却する
  * 正確には、指定された駅からの距離が一定範囲にある店舗のうち、代表飲み物代金が小さい店舗を最大10件返却する
### INPUT
* `station_id`: [必須] 検索対象の駅ID。複数指定する場合はハイフン `-` でつなぐ。
* `genre_code` : [任意] 対象とするジャンルコード。複数指定する場合はハイフン `-` でつなぐ。
* `max_budget` : [任意] 予算上限
* `min_comment_num` : [任意] コメント数下限
* `min_save_num` : [任意] 保存数下限
* `max_transit_time_minute` : [任意] 各駅からの所要時間の上限
* `free_word` : [任意] フリーワード検索。店舗概要等に指定されたワードが含まれる店舗のみ返却する。
* `min_rate` : [任意] 評価(☆)数の下限
### OUTPUT
* 省略。必要になったら記載する。
### サンプル入出力
`/recommend-store?station_id=00005767&search_radius=500`
```
{
  "station_info": {
    "id": "00005767",
    "name": "大門(東京都)",
    "coord": "35.656658,139.755934",
    "kana": "だいもん"
  },
  "search_radius": 500,
  "recommend_store_list": [
    {
      "id": 1184,
      "store_name": "ホルモン焼肉 キラク",
      "genre": "焼肉、ホルモン、居酒屋",
      "description": "六本木のスーパーネギタン塩が浜松町価格！",
      "area": "浜松町駅 172m",
      "rate": "3.07",
      "coord": "35.65408613872983,139.75562178411784",
      "comment_num": "14",
      "save_num": "325",
      "dinner_budget": "￥3000～￥3999",
      "lunch_budget": "￥1000～￥1999",
      "url": "https://tabelog.com/tokyo/A1314/A131401/13259035/",
      "represent_drink": {
        "drink_name": "スーパードライ　小",
        "price": "480円",
        "extra_info": "",
        "genre_name": "ビール"
      }
    },
...
```