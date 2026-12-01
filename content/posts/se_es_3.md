---
title: "搜索引擎——elasticsearch【3】"
date: 2024-08-12
tags: ["搜索", "es"]
---

# 基础查询

## 模糊匹配

```bash
{
    "query": {
        "match": {
            "name": "hello world"
        }
    }
}
```

```bash
{
    "query": {
        "query_string": {
            "query": "hello world"
        }
    }
}
```

## 精准匹配

```bash
{
    "query": {
        "match_phrase": {
            "name": "hello world"
        }
    }
}
```

```bash
{
    "query": {
        "multi_match": {
            "query": "hello world",
            "type": "phrase",
            "fields": ["name"]
        }
    }
}
```

# 高级查询

```bash
{
    "query": {
        // 通用模糊匹配查询+无序
        "query_string" : {
            "query" : "小二王"
        }

        // 完全匹配查询+有序+slop控制间隔
        "match_phrase": {
            "title": {
                "query":"王二",
                "slop": 1
            }
        }

        // 完全匹配查询+有序
        "multi_match": {
            "query":"王二", "fields": ["*"], "type": "phrase"
        }

        // 完全匹配查询+有序+过滤
        "bool": {
            "must": [
                {"multi_match": {"query":"hello", "fields": ["*"], "type": "phrase"}},
                {"multi_match": {"query":"world", "fields": ["*"], "type": "phrase"}}
            ],
            "filter": {
                "term": {"type": "测试"}
            }
        }

        // 模糊匹配查询+无序
        "query_string": {
            "query": "王二 AND 小 AND type:测试"
        }

        // 完全匹配查询+有序
        "query_string": {
            "query": "\\*:\"王二\""
        }
    }
}

```

# 嵌套查询

```bash
{
    "query": {
        "nested": {
            "path": "authors",
            "query": {
                "query_string": {
                    "query": "hello"
                }
            }
        }
    }
}
```

# 范围查询

```bash
{
    "query" : {
        "constant_score" : {
            "filter" : {
                "range" : {
                    "price" : {
                        "gte" : 20,
                        "lt"  : 40
                    }
                }
            }
        }
    }
}
```