---
title: "机器学习系列记录二" 
date: 2022-01-21
tags: ["机器学习", "python"]
---

<!-- KaTeX -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.10.0-rc.1/katex.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.10.0-rc.1/katex.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.10.0-rc.1/contrib/auto-render.min.js"></script>

<script>
    document.addEventListener("DOMContentLoaded", function() {
      renderMathInElement(document.body, {
              delimiters: [
                  {left: "$$", right: "$$", display: true},
                  {left: "$", right: "$", display: false}
              ]
          });
    });
</script>

# 方法一 使用标准方程进行线性回归
标准方程公式：

$$
{ \boldsymbol  { \theta} } = ( \boldsymbol{X^{T}} \ \boldsymbol {X}  )^{-1} \boldsymbol{X^T}  \boldsymbol{Y}
$$

推导规则： 最小二乘估计

拟合目标函数：
$$
\hat{y}=X\theta
$$

损失函数(MSE)：
$$
L(\theta)=\frac{1}{2m}\sum_{i=1}^{m}(\hat{y}^{(i)}-y^{(i)})^2
$$

矩阵形式：
$$
L(\theta)=\frac{1}{2m}(X\theta - y)^T(X\theta - y)
$$

$$
L(\theta)=\frac{1}{2m}(X^T\theta - y^T)(X\theta - y)
$$

$$
L(\theta)=\frac{1}{2m}(X^TX{\theta}^2 - X^Ty{\theta} - y^TX\theta + y^Ty)
$$

$$
L(\theta)=\frac{1}{2m}(X^TX{\theta}^2 - (X^Ty + y^TX){\theta} + y^Ty)
$$

$$
L(\theta)=\frac{1}{2m}(X^TX{\theta}^2 - 2X^Ty{\theta} + y^Ty)
$$

参数偏导数：
$$
\frac{{\partial_{L{(\theta)}}}}{\partial_{\theta}} = \frac{1}{m}(X^TX{\theta} - X^Ty)
$$

计算标准方程：

令梯度为零，以找到使损失函数最小的参数𝜃

$$
\frac{{\partial_{L{(\theta)}}}}{\partial_{\theta}} = \frac{1}{m}(X^TX{\theta} - X^Ty) = 0
$$

$$
X^TX{\theta} - X^Ty = 0
$$

$$
X^TX{\theta} = X^Ty
$$

$$
{\theta} = (X^TX)^{-1}X^Ty
$$

```python
# 使用标准方程进行线性回归拟合
import numpy as np

# 随机产生数据
X = 2 * np.random.rand(100, 1)  # X坐标数组
y = 4 + 3 * X + np.random.randn(100, 1)  # Y坐标数组，加上噪声

Xa = np.c_[np.ones((100, 1)), X]  # 生成100 * 2的矩阵
# theta = （X^T * X）^(-1) * X^T * Y
# 使用标准方程进行线性回归拟合
theta_best = np.linalg.inv(Xa.T.dot(Xa)).dot(Xa.T).dot(y)  # [2, 100] * [100, 2] * [2, 100] * [100, 1] = [2, 1]
print(theta_best)

# 构造测试case
X_test = np.array([[0], [1], [2]])
X_test_a = np.c_[np.ones((3, 1)), X_test]  # 包含偏置项的测试集
print(X_test_a)

# 开始预测
y_predict = X_test_a.dot(theta_best)  # [3, 2] * [2, 1] = [3, 1]
print(y_predict)
```
结果

```bash
[[3.72314887]
 [3.16031946]]
[[1. 0.]
 [1. 1.]
 [1. 2.]]
[[ 3.72314887]
 [ 6.88346833]
 [10.04378779]]
```
# 方法二 线性回归模型进行预测

```python
# 使用线性回归模型进行预测
from sklearn.linear_model import LinearRegression
lin_reg = LinearRegression()
lin_reg.fit(X,y)
print(lin_reg.intercept_,lin_reg.coef_)
print(lin_reg.predict(X_new))
```
结果

```bash
[4.11178634] [[2.81601919]]
[[ 4.11178634]
 [ 7.20940744]
 [10.02542663]]
```
# 方法三 手动梯度下降算法预测

```python
# y = 3x + 0
x = [1, 2, 3, 4]
y = [3, 6, 9, 12]

k = 1000 # 初始值
b = 1000 # 初始值
learning_rate = 0.1 # 学习率 or 步长
#epoch = 1500 # 训练次数
train_num = len(x)
k_gradient_diff = 1000
b_gradient_diff = 1000
while k_gradient_diff > 0.001 or b_gradient_diff > 0.001:#for i in range(epoch):
    ksum = 0
    bsum = 0
    for idx in range(len(x)):
        ksum += (x[idx] * (k * x[idx] + b - y[idx]))
        bsum += (k * x[idx] + b - y[idx])
    k_gradient_diff = learning_rate * 1/train_num * ksum
    b_gradient_diff = learning_rate * 1/train_num * bsum
    k = k - learning_rate * 1/train_num * ksum
    b = b - learning_rate * 1/train_num * bsum
    print('k = {}, b = {}'.format(k, b))
```
拟合目标函数：
$$
h_{(x,b)}=kx+b
$$
损失函数 or 代价函数：
$$
L_{(k,b)}=\frac{1}{2m}\sum_{i=1}^{m}(h_{(x,b)}-\hat{y})^2
$$
参数偏导数：
$$
\frac{{\partial}L_{(k,b)}}{\partial_k}=\frac{1}{m}\sum_{i=1}^{m}(h_{(x,b)}-\hat{y})*x
$$
$$
\frac{{\partial}L_{(k,b)}}{\partial_b}=\frac{1}{m}\sum_{i=1}^{m}(h_{(x,b)}-\hat{y})
$$
梯度下降迭代公式：
$$
k=k - \lambda * \frac{{\partial}L_{(k,b)}}{\partial_k}【注：\lambda为学习率】
$$
$$
b=b - \lambda * \frac{{\partial}L_{(k,b)}}{\partial_b}【注：\lambda为学习率】
$$
以下为numpy矩阵模式：

```python
import numpy as np

learning_rate = 0.1 # 学习率 or 步长
theta = np.array([[1.0, 0.0]]) # 初始值：k=1, b=0
X = 2 * np.random.rand(100,1) # X坐标数组
Y = 4 + 3 * X  # Y坐标数组，加上噪声
train_num = len(X)
XB = np.c_[X, np.ones((train_num,1), float)]  #沿着矩阵行拼接, 搞成4*3矩阵 [x1,x2,1], 为了1*b
epoch = 10000 # 训练次数
# for i in range(epoch):
while True:
    L = XB.dot(theta.T) + Y * np.full((train_num,1), -1)
    flag = True
    for i in range(len(theta[0])):
        gradient_diff = learning_rate * 1.0 / train_num * (XB[:,i].reshape(1,train_num).dot(L))[0][0]
        theta[0][i] = theta[0][i] - gradient_diff
        if abs(gradient_diff) > 0.0001:
            flag = False
    print(theta[0])
    if flag:
        break
```
