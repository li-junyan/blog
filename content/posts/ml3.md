---
title: "机器学习系列记录三" 
date: 2022-03-09
tags: ["机器学习", "python"]
---

决策树

```python
import numpy as np
import json
import math

def entropy(counts: list, classify_count: int) -> float:
    '''
    @brief 信息熵【越小越纯】【ID3】
    @param[in] counts: 统计数据列表 [4,9,3]
    @param[in] classify_count: 分类数,1个单位由2个信号表示,熵的结果就是几个bit, 比如:a = [10, 10], entropy(a, 2) == 1
    @return 信息熵
    '''
    percentages = counts/np.sum(counts)
    S=0
    for p in percentages:
        if p==0:
            continue
        #S=S-(p*np.log2(p))
        S=S-(p*math.log(p, classify_count))
    return S

def Gini(counts: list) -> float:
    '''
    @brief 信息熵【越小越纯】【CART】
    @param[in] counts: 统计数据列表 [4,9,3]
    @return 信息熵
    '''
    percentages = counts/np.sum(counts)
    S = 0
    for p in percentages:
        if p==0:
            continue
        S += p*p
    S = 1 - S
    return S

datas = [   ["下雨", "大风", "高温", "不打网球"],
            ["下雨", "无风", "低温", "不打网球"], 
            ["下雨", "微风", "常温", "不打网球"],
            ["晴天", "大风", "高温", "不打网球"],
            ["晴天", "大风", "低温", "不打网球"],
            ["晴天", "大风", "常温", "打网球"],
            ["晴天", "微风", "低温", "打网球"],
            ["晴天", "微风", "常温", "打网球"],
            ["晴天", "无风", "常温", "打网球"],
            ["晴天", "无风", "高温", "不打网球"],
            ["晴天", "无风", "低温", "打网球"],
            ]

class DTree:
    def __init__(self, datas: list):
        self.datas = datas
        self.classify = set() # 分类集合
        self.classify_num = 0 # 分类个数
        self.condition_num = 0 # 条件个数
        for data in self.datas:
            if len(data) <= 2 or (self.condition_num != 0 and self.condition_num != len(data) - 1):
                return None
            self.condition_num = len(data) - 1
            self.classify.add(data[len(data) - 1])
        self.classify_num = len(self.classify)
        # 构建决策树
        ret = self.__build_tree(self.condition_num, {})
        print(json.dumps(ret, ensure_ascii=False))
    
    def __statistic(self, datas: list) -> dict:
        '''
        @brief 统计数据
        @param[in] datas: 输入数据 [ [x1,y1,c1],[x2,y2,c2] ]
        @return 统计结果 {classify_idx: {c1:count1}, {c2:count2} }
        '''
        ret = {}
        column = self.condition_num
        for data in datas:
            if not ret.get(data[column], None):
                ret[data[column]] =0
            ret[data[column]] += 1
        return {column:ret}
    
    def __statistic_1(self, column: int, datas: list) -> dict:
        '''
        @brief 统计数据1
        @param[in] datas: 输入数据 [ [x1,y1,c1],[x2,y2,c2] ]
        @return 统计结果 {column_name1: {c1:count1}, {c2:count2}, column_name2:xxx }
        '''
        ret = {}
        for data in datas:
            if not ret.get(data[column], None):
                ret[data[column]] = {}
            if not ret[data[column]].get(data[self.condition_num], None):
                ret[data[column]][data[self.condition_num]] = 0
            ret[data[column]][data[self.condition_num]] += 1
        return ret
    
    def __pick_data_1(self, condition: map) -> list:
        '''
        @brief 提取数据
        @param[in] condition: 条件 {idx:c1, idx:c2}
        @return 筛选结果
        '''
        ret = []
        for data in self.datas:
            flag = True
            for k,v in condition.items():
                if data[k] != v:
                    flag = False
                    break
            if flag:
                ret.append(data)
        return ret
    
    def __calulate_entropy(self, classify_data: dict) -> float:
        '''
        @brief 计算信息熵
        @param[in] classify_data:输入数据 { a1:{c1:count1,c2:count2}, a2:{c1:count1, c2:count2} }
        '''
        ret = 0
        total_num = 0
        for v in classify_data.values():
            total_num += sum(list(v.values()))
        for v in classify_data.values():
            ret += (sum(list(v.values())) / total_num) * entropy(list(v.values()), 2)# or Gini(list(v.values()))
        return ret

    def __build_tree(self, classify_idx: int, condition: dict) -> dict:
        '''
        @brief 构建决策树
        '''
        ret = {}
        sub_datas = self.__pick_data_1(condition)
        classify_dict = self.__statistic(sub_datas)
        origin_entropy = self.__calulate_entropy(classify_dict)
        min_entropy = origin_entropy
        min_entropy_idx = 0
        min_dict = self.__statistic_1(classify_idx, sub_datas)
        for idx in range(self.condition_num):
            if idx in condition.keys():
                continue
            calcu_dict = self.__statistic_1(idx, sub_datas)
            calcu_entropy = self.__calulate_entropy(calcu_dict)
            if calcu_entropy < min_entropy:
                min_entropy = calcu_entropy
                min_entropy_idx = idx
                min_dict = calcu_dict
        if min_entropy <= 0 and len(min_dict) <= 1:
            return list(min_dict.values())[0]
        for k in min_dict.keys():
            ret[k] = self.__build_tree(min_entropy_idx, dict({min_entropy_idx: k}.items() | condition.items()))
        return ret

    def predict(self, data: list):
        '''
        @Todo
        '''
        return list(self.classify)[0]

if __name__=="__main__":
    dt = DTree(datas)
    dt.predict(["晴天", "大风", "高温"])
```
结果：
```json
{"高温": {"不打网球": 3}, "低温": {"无风": {"下雨": {"不打网球": 1}, "晴天": {"打网球": 1}}, "大风": {"不打网球": 1}, "微风": {"打网球": 1}}, "常温": {"下雨": {"不打网球": 1}, "晴天": {"打网球": 3}}}
```
