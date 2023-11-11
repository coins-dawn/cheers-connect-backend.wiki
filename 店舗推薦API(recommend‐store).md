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
        "code": "12",
        "name": "イタリアン"
      },
      {
        "code": "43",
        "name": "居酒屋"
      },
      {
        "code": "94",
        "name": "焼き鳥"
      }
    ],
    "budget": 5000,
    "min_comment_num": 10,
    "min_save_num": 0,
    "max_transit_time_minute": 40,
    "free_word": "",
    "min_rate": 3.3
  },
  "search_result": [
    {
      "store_detail": {
        "id": "852",
        "name": "神田 タンだけ",
        "genre": [
          "焼肉",
          "牛タン",
          "居酒屋"
        ],
        "description": "専門店ならではの牛タンコースを贅沢に満喫",
        "area": "神田駅 238m",
        "rate": 3.5,
        "coord": "35.69076993871082,139.76916578447887",
        "comment_num": 14,
        "save_num": 325,
        "dinner_budget_lower_limit": 3000,
        "dinner_budget_upper_limit": 3999,
        "lunch_budget_lower_limit": 1000,
        "lunch_budget_upper_limit": 1999,
        "url": "https://tabelog.com/tokyo/A1310/A131002/13272024/",
        "represent_drink": {
          "name": "生ビールグラス",
          "price": "550",
          "extra_info": "",
          "genre_name": "ビール"
        }
      },
      "transit_time": {
        "00007820": 20.0,
        "00009451": 39.0,
        "00000813": 22.0
      },
      "nearest_station": {
        "id": "00004464",
        "name": "神田(東京都)",
        "distance_m": 214
      }
    },
    {
      "store_detail": {
        "id": "856",
        "name": "神田焼肉 俺の肉 本店",
        "genre": [
          "焼肉",
          "ホルモン",
          "居酒屋"
        ],
        "description": "A5ランク黒毛和牛・赤身焼肉専門店",
        "area": "神田駅 147m",
        "rate": 3.47,
        "coord": "35.691723138710366,139.76962458448816",
        "comment_num": 14,
        "save_num": 325,
        "dinner_budget_lower_limit": 3000,
        "dinner_budget_upper_limit": 3999,
        "lunch_budget_lower_limit": 1000,
        "lunch_budget_upper_limit": 1999,
        "url": "https://tabelog.com/tokyo/A1310/A131002/13078598/",
        "represent_drink": {
          "name": "中ジョッキ350ml",
          "price": "627",
          "extra_info": "",
          "genre_name": "キリン一番搾り生ビール"
        }
      },
      "transit_time": {
        "00007820": 20.0,
        "00009451": 39.0,
        "00000813": 22.0
      },
      "nearest_station": {
        "id": "00004464",
        "name": "神田(東京都)",
        "distance_m": 128
      }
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