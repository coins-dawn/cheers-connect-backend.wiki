## /recommend-store
### 概要
* 駅を指定して検索を行い、おすすめの店舗情報および店舗の最寄り駅等の情報を返却する
  * 返却する件数は最大100件
* INPUTのパラメタで店舗にフィルタをかけ、残った店舗を評価(☆)の降順で返却している
  * 返却する際の並び順は今後よりよいものにする予定
### INPUT
* `station_id`: [必須] 検索対象の駅ID。複数指定する場合はハイフン `-` でつなぐ。
* `budget` : [任意] 予算上限
* `min_comment_num` : [任意] コメント数下限
* `min_save_num` : [任意] 保存数下限
* `max_transit_time_minute` : [任意] 各駅からの所要時間の上限
* `free_word` : [任意] フリーワード検索。店舗概要等に指定されたワードが含まれる店舗のみ返却する。
* `min_rate` : [任意] 評価(☆)数の下限
* `genre_code` : [任意] 対象とするジャンルコード。複数指定する場合はハイフン `-` でつなぐ。
* `store_sort_priority`: [任意]上記までのフィルタをかけて残った店舗を、どの優先度で出力するかの指定。下記のいずれかを指定可能。
  * `balance`：店舗の良さと、集合駅の良さのバランスをとる
  * `gather_station`： 集合駅の良さ（平均移動時間、出発駅ごとの所要時間の偏りの小ささ）を優先
  * `store`：店舗の良さ（現状、店舗の評価(☆)のみ）を優先
### OUTPUT
* 省略。必要になったら記載する。
### サンプル入出力
`http://127.0.0.1:5001/cheers-connect-db-sandbox/us-central1/execute/recommend-store?station_id=00007820-00009451-00000813&nearest_station_distance_limit=1000&budget=5000&min_comment_num=10&max_transit_time_minute=40&min_rate=3.3&genre_code=12-43-94`
```
{
  "search_conditions": {
    "station_list": [
      {
        "id": "00007820",
        "name": "表参道"
      },
      {
        "id": "00009451",
        "name": "流山セントラルパーク"
      },
      {
        "id": "00000813",
        "name": "押上[スカイツリー前]"
      }
    ],
    "nearest_station_distance_limit": 1000,
    "genre_code_list": [
      {
        "code": "1",
        "name": "海鮮"
      },
      {
        "code": "3",
        "name": "日本料理"
      },
      {
        "code": "17",
        "name": "もつ鍋"
      }
    ],
    "budget": 5000,
    "min_comment_num": 10,
    "min_save_num": 0,
    "max_transit_time_minute": 40,
    "free_word": "",
    "min_rate": 3.3,
    "store_sort_priority": "BALANCE"
  },
  "search_result": [
    {
      "store_detail": {
        "id": 13141552,
        "name": "是屋",
        "genre": [
          "居酒屋",
          "創作料理",
          "海鮮"
        ],
        "description": "",
        "area": "北千住駅 343m",
        "rate": 3.54,
        "coord": "35.74632703868734,139.80618488501412",
        "comment_num": 230,
        "save_num": 22857,
        "dinner_budget_lower_limit": 4000,
        "dinner_budget_upper_limit": 4999,
        "url": "https://tabelog.com/tokyo/A1324/A132402/13141552/"
      },
      "transit_time": {
        "00007820": 30.0,
        "00009451": 16.0,
        "00000813": 18.0
      },
      "nearest_station": {
        "id": "00008355",
        "name": "北千住",
        "distance_m": 400
      },
      "store_score": 27,
      "gather_station_score": 31
    },
    {
      "store_detail": {
        "id": 13164810,
        "name": "凛",
        "genre": [
          "日本料理",
          "居酒屋"
        ],
        "description": "下町・北千住に凛と佇む和食店。カウンター席で楽しむのは大切な方との時間と趣ある和の贅沢",
        "area": "北千住駅 311m",
        "rate": 3.54,
        "coord": "35.746540138687074,139.80578978501651",
        "comment_num": 86,
        "save_num": 9832,
        "dinner_budget_lower_limit": 5000,
        "dinner_budget_upper_limit": 5999,
        "url": "https://tabelog.com/tokyo/A1324/A132402/13164810/"
      },
      "transit_time": {
        "00007820": 30.0,
        "00009451": 16.0,
        "00000813": 18.0
      },
      "nearest_station": {
        "id": "00008355",
        "name": "北千住",
        "distance_m": 367
      },
      "store_score": 27,
      "gather_station_score": 31
    },
...
```

### 備考1
* 各店舗から直線距離が最も近い駅をその駅の最寄り駅と定義し、**各人は店舗の最寄り駅で降りて店舗に向かう**想定でアルゴリズムを組んでいる
  * この前提は現実的ではないことがある
    * 乗り換えなどの関係で、店舗最寄り駅ではない駅で降りて店舗に向かう人もいるため
* こうした前提を置いているのは推薦アルゴリズムをシンプルにするため
  * 余力があったら改良するかも

### 備考2
* 現在、最寄り駅が `station_id` に指定した駅のいずれかである店舗は、推薦されないという不具合がある
  * 例： `station_id` に大宮・浦和が指定されている場合、最寄り駅がこの両駅である店舗は推薦されない
* この挙動は意図せず生まれたものだが、仕様としては妥当感がある気もする
  * ユーザが「大宮から電車に乗る」と指定しているのに大宮の店舗に案内するのは微妙なはず（？）
* 修正した方がよさそうであれば修正します

### 備考3
* 店舗をソートする際は、次のようにして計算したキー情報の降順になるようにしている
  * 店舗スコア( `store_score` ) × 店舗係数 + 集合駅スコア( `gather_station_score` ) × 集合駅係数
    * 店舗スコア、集合駅スコアはソート対象の店舗（とその最寄り駅）から計算される情報
    * 店舗係数、集合駅係数はリクエストパラメタの `store_sort_priority` から計算される
      * `balance` の場合はいずれも `1.0`, `store` の場合は店舗係数のみ5倍、`gather_station` の場合は集合駅係数のみ5倍にしている
* 店舗スコア、集合駅スコアはレスポンス中で確認できる
* 店舗スコア、集合駅スコアの計算方法は下記
  * 店舗スコア：(評価 - 3.0) × 50
    * 例：評価が3.5の店舗の店舗スコアは、(3.5 - 3.0) × 50 = 25
  * 集合駅スコア：60 - 最寄り駅から各出発駅への平均所要時間[分] - (所要時間の最大値 - 最小値)[分]
    * 例：店舗最寄り駅から各出発駅への所要時間が10分, 20分, 30分の場合、集合駅スコアは、60 - mean(10, 20, 30) - (30 - 10) ≒ 60 - 20 - 20 = 20
* 現状、各種スコアは雰囲気で設定しているので、改良の余地はありそう