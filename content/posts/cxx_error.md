---
title: "CXX0017与CXX0033错误" 
date: 2017-07-27
tags: ["MFC"]
---

今天在调试一个lib代码的时候，发现进入lib中的代码段后，一直显示不出类中成员变量的信息，监视窗口也无法看见。  
查了半天，得出的结果是：  

```这是VS2010的BUG，之前的2008也有，VS2012才修复。```  

解决办法是：在project->Properties->C/C++->Precompiled Header改成Not Using Precompiled Headers就可以了！（前提：在Debug模式下）  

（ps：更改之后，再改回去也能看见调试信息。）  

希望能帮到大家！