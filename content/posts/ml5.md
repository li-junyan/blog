---
title: "机器学习系列记录五" 
date: 2022-03-17
tags: ["机器学习", "python"]
---

# 朴素贝叶斯分类
## 公式
$$
P(A | B)=\frac{P(B | A)*P(A)}{P(B)}
$$
推导过程：
$$
P(A | B)=\frac{P(AB)}{P(B)}
$$
$$
P(B | A)=\frac{P(AB)}{P(A)}
$$
$$
P(AB)=P(B|A)*P(A)
$$
代入即可：
$$
P(A | B)=\frac{P(B | A)*P(A)}{P(B)}
$$