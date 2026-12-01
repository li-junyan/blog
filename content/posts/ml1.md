---
title: "机器学习系列记录一" 
date: 2021-08-07
tags: ["机器学习", "python"]
---

# 用一行代码实现最简单的机器学习训练+预测

```python
import fasttext
model = fasttext.train_supervised(input = 'test.train')
print(model.predict("中国的政治中心"))
```
test.train训练集

> __label__北京 我爱北京天安门  
> __label__北京 毛泽东住在这里  
> __label__北京 中国最北边的都城  
> __label__北京 长城所在地  
> __label__北京 天安门是这里的标志建筑  
> __label__北京 明朝和清朝的首府  
> __label__成都 四川省的省会  
> __label__成都 好吃的好玩的这里都有  
> __label__成都 三千年没变过名字  
> __label__成都 没被侵略过  
> __label__西安 兵马俑所在地  
> __label__西安 秦始皇的建国的地方  
> __label__西安 六朝古都  
> __label__西安 吃羊肉泡馍的城市  

END！