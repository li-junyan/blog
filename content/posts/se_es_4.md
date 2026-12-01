---
title: "搜索引擎——elasticsearch【4】"
date: 2024-08-13
tags: ["搜索", "es"]
---

# 高亮查询

```bash
{
    "query":{
        "bool":{
            "must":[
                {
                    "bool":{
                        "should":[
                            {
                                "multi_match":{
                                    "query":"奋斗",
                                    "type":"phrase",
                                    "fields":[
                                        "name"
                                    ],
                                    "boost":4
                                }
                            },
                            {
                                "nested":{
                                    "path":"authors",
                                    "query":{
                                        "bool":{
                                            "should":[
                                                {
                                                    "multi_match":{
                                                        "query":"奋斗",
                                                        "type":"phrase",
                                                        "fields":[
                                                            "authors.name"
                                                        ],
                                                        "boost":4
                                                    }
                                                }
                                            ]
                                        }
                                    },
                                    "inner_hits":{
                                        "name": "alias_1", // 可以设置别名
                                        "highlight":{
                                            "fields":{
                                                "authors.name":{
 
                                                }
                                            },
                                            "pre_tags":"<a>",
                                            "post_tags":"</a>"
                                        }
                                    }
                                }
                            }
                        ]
                    }
                },
                {
                    "bool":{
                        "should":[
                            {
                                "multi_match":{
                                    "query":"的方法",
                                    "type":"phrase",
                                    "fields":[
                                        "name"
                                    ],
                                    "boost":4
                                }
                            },
                            {
                                "nested":{
                                    "path":"authors",
                                    "query":{
                                        "bool":{
                                            "should":[
                                                {
                                                    "multi_match":{
                                                        "query":"的方法",
                                                        "type":"phrase",
                                                        "fields":[
                                                            "authors.name"
                                                        ],
                                                        "boost":4
                                                    }
                                                }
                                            ]
                                        }
                                    },
                                    "inner_hits":{
                                        "name": "alias_2",
                                        "size": 100,
                                        "highlight":{
                                            "fields":{
                                                "authors.name":{
 
                                                }
                                            },
                                            "pre_tags":"<a>",
                                            "post_tags":"</a>"
                                        }
                                    }
                                }
                            }
                        ]
                    }
                }
            ],
            "should":[
 
            ],
            "filter":[
                {
                    "term":{
                        "deleted":"0"
                    }
                }
            ]
        }
    },
    "highlight":{
        "fields":{
            "name":{
 
            }
        },
        "pre_tags":"<a>",
        "post_tags":"</a>"
    }
}
```

注意：

1. nested高亮默认3个，最大设置100，要想更大，This limit can be set by changing the [index.max_inner_result_window] index level setting.
2. 一个查询中不能出现两个以上同一nested path的高亮查询，如不能避免，则需要设置inner hit别名
