# はじめに

* 勉強用なので動作保証なし。参考までにコードを読んで下さい。

# Webappの準備

```
git clone git@github.com:dsmikuriya/elasticsearch-demo.git
cd elasticsearch-demo
npm install
npm start
```

# Elasticsearchの準備

### 【Elasticsearch5.6.5準備】

```
wget http://xxxxxxxxxxxxxxxx/elasticsearch-5.6.5.tar.gz
tar -xvzf elasticsearch-5.6.5.tar.gz
cd elasticsearch-5.6.5
```

```
vi config/elasticsearch.yml

// 以下２行を追加し保存
http.cors.allow-origin: "*"
http.cors.enabled: true
```

```
bin/elasticsearch-plugin install analysis-kuromoji
bin/elasticsearch
```

### 【Elasticsearch起動確認】

以下のコマンドを打って何か出ればOK

```
curl http://localhost:9200/_cat/indices?v
```

### 【インデックスのスキーマ作成時】

```
curl -X PUT -H 'Content-Type: application/json' 'localhost:9200/indexer01/' -d '
{
  "settings": {
    "index": {
      "analysis": {
        "tokenizer": {
          "kuromoji": {
            "type": "kuromoji_tokenizer",
            "mode": "normal"
          }
        },
        "analyzer": {
          "kuromoji_analyzer": {
            "type": "custom",
            "tokenizer": "kuromoji",
            "filter": ["stop_posfilter"]
          }
        },
        "filter": {
          "stop_posfilter": {
            "type": "kuromoji_part_of_speech"
          }
        }
      }
    }
  },
  "mappings": {
    "document": {
      "_all": { "enabled": false},
      "properties": {
        "question": { "type": "string", "analyzer" : "kuromoji_analyzer" },
        "answer": { "type": "string", "analyzer": "kuromoji_analyzer" },
        "date": { "type": "date", "format": "yyyy-MM-dd HH:mm:ss" }
      }
    }
  }
}'
```

### 【インデックスに流し込むデータサンプル(indexer01.json)】

よく分からんが、bulk apiっていうのは、２行が対になっている書式らしく、「次の行をindexしなさい　→　インデックスする列はquestionとanswerとdateですよ」みたいな連続

```
{ "index": {} }
{"question": "今日の天気は何ですか？", "answer": "晴れです", "date": "2017-05-11 22:55:00"}
{ "index": {} }
{"question": "明日の天気は何ですか？", "answer": "曇りです", "date": "2017-05-11 22:55:00"}
```

### 【インデックスデータの流し込み】

```
curl -X POST http://localhost:9200/indexer01/sample/_bulk --data-binary @indexer01.json
```

### 【検索時】

```
curl -s -X POST -H 'Content-Type: application/json' 'http://localhost:9200/indexer01/sample/_search' -d '
{
  "size": 1,
  "from": 0,
  "_source": ["question", "answer", "date"],
  "query": {
    "query_string": {
      "query": "検索ワード検索ワード検索ワード検索ワード検索ワード検索ワード",
      "fields": ["question"],
      "default_operator": "OR"
    }
  },
  "highlight": {
    "fields": {
      "question": {}
    }
  }
}' | jq
```