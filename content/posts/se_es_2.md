---
title: "搜索引擎——elasticsearch【2】"
date: 2024-08-11
tags: ["搜索", "es"]
---

# 索引

```bash
{
    "settings": {
        "number_of_shards": 1, // 索引的主分片数
        "number_of_replicas": 0 // 每个主分片的副本数
    },
    "mappings": {
        "properties": {
            "id": {
                "type": "long", // 数据类型
                "index": false // 是否对字段进行索引, 默认为true
            },
            "authors": {
                "type": "nested", // 数据类型是嵌套对象
                "properties": {
                    "name": {
                        "type": "text"
                    },
                    "company": {
                        "type": "text"
                    }
                }
            },
            "text": {
                "type": "keyword", //表示 text 字段将被存储为原始的、不分词的值。这使得它适用于精确匹配查询、排序或聚合操作。
                "index": true
            }
        }
    }
}
```

# 切词分析器

```bash
{
    "settings":{
        "analysis":{ // 分析器和分词器的配置，以便自定义文本的分析和分词行为
            "analyzer": {
                "single_analyzer": { // 单字数据分析
                    "tokenizer": "single_tokenizer",
                    "filter": ["lowercase"]
                }
            },
            "tokenizer": { // 单字切词器
                "single_tokenizer": {
                    "type": "ngram", // 指定分词器类型为 ngram。
                    "min_gram": 1,
                    "max_gram": 1  
                }
            }
        }
    },
    "mappings":{
        "properties":{
            "name":{
                "type":"text",
                "analyzer": "single_analyzer" // 指定该字段使用的分析器
            }
        }
    }
}
```