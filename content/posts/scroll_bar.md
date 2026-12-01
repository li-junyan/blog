---
title: "CSplitterWnd去掉内部View滚动条的方法" 
date: 2017-08-02
tags: ["MFC"]
---

方法一：
```c++
void CxxxxView::OnInitialUpdate()
{
    CFormView::OnInitialUpdate();
    m_nMapMode = -1;
}
```

方法二：
```c++
void CxxxxView::OnSize(UINT nType, int cx, int cy)
{
    CFormView::OnSize(nType, cx, cy);
    SetScaleToFitSize(CSize(cx, cy));
}
```