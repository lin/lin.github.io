---
title: "拆解主动推理-其他"
date: 2028-12-30
math: true
draft: true
---

```py
import numpy as np

def g(iq, r=0.70):
    z_o = (iq - 100.0) / (r * 15.0)
    return 727.51 / (1.0 + np.exp(-0.8358 * (z_o - 0.0621)))

def g_prime(iq, r=0.70):
    z_o = (iq - 100.0) / (r * 15.0)
    s = 1.0 / (1.0 + np.exp(-0.8358 * (z_o - 0.0621)))
    return 727.51 * s * (1.0 - s) * (0.8358 / (r * 15.0))

# 慢参数（突触连接强度）
IQ_p, Sigma_p = 100.0, 15.0 ** 2   # 225.0
o_hat, Sigma_o = 646.0, 12.0 ** 2  # 144.0

# 欧拉法模拟三节点耦合动力学
dt = 0.002
T = 20.0
steps = int(T / dt)

phi = np.zeros(steps + 1)
ep  = np.zeros(steps + 1)
eo  = np.zeros(steps + 1)

phi[0], ep[0], eo[0] = IQ_p, 0.0, 0.0

for i in range(steps):
    # 式 (12): 信念节点 φ 的更新（兴奋性似然推力 − 抑制性先验回拉）
    dphi = eo[i] * g_prime(phi[i]) - ep[i]
    # 式 (13): 先验误差节点 ε_p（进水 φ−IQ_p − 漏电 Σ_p·ε_p）
    dep  = phi[i] - IQ_p - Sigma_p * ep[i]
    # 式 (14): 观测误差节点 ε_o（进水 ô−g(φ) − 漏电 Σ_o·ε_o）
    deo  = o_hat - g(phi[i]) - Sigma_o * eo[i]

    phi[i + 1] = phi[i] + dt * dphi
    ep[i + 1]  = ep[i]  + dt * dep
    eo[i + 1]  = eo[i]  + dt * deo

for t in [0.0, 0.02, 0.5, 2.0, 5.0, 10.0, 20.0]:
    idx = int(round(t / dt))
    print(f"t={t:5.2f} | phi={phi[idx]:8.4f} | ep={ep[idx]:+.5f} | eo={eo[idx]:+.5f}")
```


我们可以通过生成模型，来看线性高斯模型（先验分布和考场噪声都是高斯分布）的局限，我们假设先验是一个朝夕相处的同班学霸，平时都是年组前三，你很确信他的IQ在130左右，我们根据这个先养，

<figure>
  <img src="../img/aif/post.png" style="max-height: 500px">
  <figcaption>2007年高考成绩和等效IQ的某个生成模型</figcaption>
</figure>

<figure>
  <img src="../img/aif/post.png" style="max-height: 500px">
  <figcaption>2007年高考成绩和等效IQ的某个生成模型</figcaption>
</figure>

我们截取的绿色是高考的实际值，从这个图可以看到后验精度，也就是切片的宽度，切片内曲线的高矮说明事实发生的概率，曲线胖瘦说明如果事情发生了，对这个结果的确信程度，也就是精度高低，虽然颜色深度不一，但是从下图可以看到似乎曲线的宽度都差不多，也就是精度差不多。这是因为：

$$\gamma_{\text{post}} = \gamma_{\text{prior}} + \gamma_{\text{like}} \approx \frac{1}{\sigma_{\text{IQ}}^2} + \frac{\big[g'(\text{IQ})\big]^2}{\sigma_o^2}$$

我们现在使用的高斯分布模型，后验精度与 $\hat{o}$ 无关，但是不对的，因为如果一个平时 690分的学霸，突然考出了 500分，怎么能还觉得这个分数的精度很高呢？所以后面我们会引入二阶精度，也就是注意力（Attention）。


求解后验，就是在给出一个证据之后，在生成模型取一个截面得到的相交线，在生成模型山顶附近截取，那就证据比较高，惊奇度低，而像截图中那样，截取的高考成绩接近山脚下，那么证据就比较低，惊奇度就高，说明这个事很奇怪，需要注意。