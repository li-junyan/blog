---
title: "搜索引擎——elasticsearch【1】"
date: 2024-08-10
tags: ["搜索", "es"]
---

# 概述

关系数据库 ⇒ 数据库 ⇒ 表 ⇒ 行 ⇒ 列(Columns)

Elasticsearch ⇒ 索引(Index) ⇒ 类型(type) ⇒ 文档(Docments) ⇒ 字段(Fields)

# 安装elastic search

官网：
```https://www.elastic.co/cn/downloads/elasticsearch```

## 启动

默认是启动的，启动/关闭：

```bash
elasticsearch
```

# 常用操作

## 基本信息查询

```bash
curl http://localhost:9200
```

## 创建索引

```bash
curl -X PUT http://127.0.0.1:9200/test-index --header 'Content-Type: application/json' --data '{"settings":{"analysis":{"analyzer":{"single_word_analyzer":{"tokenizer":"single_word_tokenizer","filter":["lowercase"]}},"tokenizer":{"single_word_tokenizer":{"type":"ngram","min_gram":1,"max_gram":1}}}},"mappings":{"properties":{"name":{"type":"text","analyzer":"single_word_analyzer","search_analyzer":"single_word_analyzer"}}}}'
```

## 模糊查找索引

```bash
curl http://127.0.0.1:9200/_cat/indices?index=test-*
```

## 查看索引信息

```bash
curl http://127.0.0.1:9200/test-index?pretty
```

## 查看索引mapping

```bash
curl http://127.0.0.1:9200/test-index/_mapping
```

## 设置索引别名

```bash
curl -X POST http://127.0.0.1:9200/_aliases --header 'Content-Type: application/json' --data '{"actions":[{"add":{"index":"test-index-1723087247","alias":"text-index","is_write_index":true}}]}'
```

## 通过别名获取索引

```bash
curl -X POST http://127.0.0.1:9200/_alias/test-index
```

## 删除索引

```bash
curl -X DELETE http://127.0.0.1:9200/test-index
```

## 创建文档

```bash
curl -X PUT http://127.0.0.1:9200/test-index/_doc/1 --header 'Content-Type: application/json' --data '{"name": "张三"}'
```

## 查看所有文档  

```bash
curl http://127.0.0.1:9200/test-index/_search
```

## 查询文档

```bash
curl http://127.0.0.1:9200/test-index/_search?q=name:张三
```

## 使用query查询文档

```bash
curl -X POST -H "Content-Type: application/json" -d '{"query": {"match": {"author":"关节"}}}' localhost:9200/test-index/_search
```

## 统计文档个数

```bash
curl -X GET http://127.0.0.1:9200/test-index/_count
```

## 删除文档

```bash
curl -X DELETE http://127.0.0.1:9200/test-index/_doc/1
```

## 查看切词结果

```bash
curl -X GET http://127.0.0.1:9200/test-index/_doc/12345/_termvectors?fields=name
```
