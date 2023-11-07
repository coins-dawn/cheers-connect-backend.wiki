# 全体
* ステータスコードについては、成功した場合は `200`, 失敗した場合は `400` を返却する
* データはこちらにアーカイブされている `latest` のものを利用する
  * https://github.com/coins-dawn/cheers-connect-data/releases

# 各APIについて

## /recommend-store
### 概要
* 駅を指定しておすすめの店舗情報(最大10件)と、店舗の代表飲み物情報を返却する
  * 正確には、指定された駅からの距離が一定範囲にある店舗のうち、代表飲み物代金が小さい店舗を最大10件返却する
### INPUT
* `station_id`: [必須] 検索対象の駅ID。複数指定する場合はハイフン `-` でつなぐ。
* `search_radius`: [必須] 検索範囲。最大5000[m]まで指定可能。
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

## /search-route
### 概要
* 指定された出発駅IDと、到着駅IDで経路探索を行い、所要時間と経路情報を返却する
* 内部的には路線ごと（例：山手線、横須賀線、etc）の所要時間をDBに保持して、乗り換えはDijkstraで計算している
  * 現状、乗り換え時間は10分固定
  * 直通運転は考慮できていないため、その部分では所要時間を盛りすぎている可能性はある
* 直線距離 200[m] 以内の駅は乗り換え可能と判定している
* cheers-connect では直接利用しない
  * dijkstraは複数駅指定で必要になるため、せっかくなのでbackend APIとして公開してみたという程度
### INPUT
* `org_station_id`: 出発駅ID
* `dst_station_id`: 到着駅ID
### OUTPUT
* 省略。必要になったら記載する。
### サンプル入出力
`/search-route?org_station_id=00006668&dst_station_id=00009451`
```
{
  "org_station": {
    "id": "00006668",
    "name": "東京"
  },
  "dst_station": {
    "id": "00009451",
    "name": "流山セントラルパーク"
  },
  "transit_time_minute": 41,
  "station_list": [
    {
      "id": "00006668",
      "name": "東京",
      "coord": "35.68081,139.76779"
    },
    {
      "id": "00004464",
      "name": "神田(東京都)",
      "coord": "35.691982,139.771014"
    },
...
```
### 補足
* 出発駅から到着駅に到達不可能な場合は `400` エラーを返却する
  * これは「到達できない」という妥当な結果を返却しているので本来は200系で返却すべき
  * だが、ハンドリングが面倒くさいので今のところそうしている