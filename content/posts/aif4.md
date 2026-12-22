---
title: "拆解主动推理（四）：变分自由能"
date: 2026-12-07
math: true
---

## 拟合精确后验

上一节说，后验虽然重要，但是特别难算，计算特别复杂（以后有机会我可以更形象化的展示，现在如果不理解，可以默认就是特别难算）。

我们可以用一个好算的分布去近似这个后验，例如 $q(\text{IQ}) = \mathcal{N}(131.56,\; 2.65^2)$，去拟合上一节中，$p(\text{IQ} | \hat{o} = 672)$ 这个后验，我们可以在下图中看到，这个后验有一定的正偏，所以精准的后验不是高斯分布。

<figure>
  <img src="../img/aif/kl.png" style="max-height: 350px">
  <figcaption>用高斯分布 $q(\text{IQ}) = \mathcal{N}(131.56,\; 2.65^2)$，去拟合后验 $p(\text{IQ} | \hat{o} = 672)$</figcaption>
</figure>

用$q(\text{IQ}) = \mathcal{N}(131.56,\; 2.65^2)$ 这个分布和精准的后验相比，看起来很接近，峰值位置精准后验 $130.9$，高斯拟合是 $131.56$，精准后验的标准差是 $2.84$，高斯拟合是 $2.65$。为了更好地评价这个分布拟合的好不好，我们引入信息学的评价工具，KL 散度 （$D_{\text{KL}}$），由于这个概念会反复遇到，也有很好的实用价值，我们先建立一下KL散度的直觉。

## KL 散度


<figure>
  <img src="../img/aif/kl.png" style="max-height: 350px">
  <figcaption>用高斯分布 $q(\text{IQ}) = \mathcal{N}(131.56,\; 2.65^2)$，去拟合后验 $p(\text{IQ} | \hat{o} = 672)$</figcaption>
</figure>


为了评价两个分布之间的差别（信息距离）有多大，有几个方面需要考虑：

第一，不能直接用简单的差值，例如，$p(120) - q(120)$，因为0.01 和 0.02 的概率只差了 0.01，但其实发生的可能性差了一倍，所以二者的差距，要用比值来看，例如，$\frac{q(120)}{p(120)}$。

第二，当我们把每一个点的差别累加的时候，不能不看权重，也就是说，虽然上图中 $p(125)$ 和 $q(125)$，差了接近三倍，但因为本来 $q(125)$ 在这里押注就少，也就是权重不高，不应该和那些大概率的 $q(130)$ 的时候一样看起来严重，所以我们需要给 $q(125)$ 这个点加一个 $q(125)$ 的权重

<figure>
  <img src="../img/aif/kl-chi.png" style="max-height: 500px">
  <figcaption>上述两个分布，卡方散度的曲线</figcaption>
</figure>

第三，一个好的办法是 每个点的距离是，$q(120) \cdot \frac{q(120)}{p(120)}$，类似这种叫做卡方散度，但如上图所示，对于很多点会爆炸的高，导致下方不可积，以至于求不出来最后的整体差距。为了解决这个问题，也是因为信息学上，我们认为信息量是 $-\ln p$，于是乎，信息差距就采用二者的信息差，加上权重之后：

$$
q(x) \cdot (-\ln p(x) - (-\ln q(x))) = q(x)\cdot\ln \frac{q(x)}{p(x)}
$$

上面只是一个具体点的差距，例如，在点 134，我们可以精准算出，$q(134)\cdot\ln \frac{q(134)}{p(134)} = 0.0165$

<figure>
  <img src="../img/aif/kl-delta.png" style="max-height: 350px">
  <figcaption>上述两个分布， $q(x)\cdot\ln \frac{q(x)}{p(x)} $的曲线</figcaption>
</figure>

如果我们把所有的点都带入，就得到了一个信息差距的曲线，这个曲线的积分，也就是 KL 散度：

$$
D_{\text{KL}} (q(x) \,||\, p(x)) = \int q(x)\cdot\ln \frac{q(x)}{p(x)} \,dx
$$

因为我们用 $q(x)$ 加权来评价信息距离，那么也就可以表示成：

$$
D_{\text{KL}} (q(x) \,||\, p(x)) = \mathbb{E}_{q(x)} \left[\ln \frac{q(x)}{p(x)} \right]
$$

刚才的那两个分布比较接近，KL 散度只有 0.0209 nats。我们下面看一个差别比较大的：


<figure>
  <img src="../img/aif/kl-poor.png" style="max-height: 350px">
  <figcaption>用高斯分布 $q(\text{IQ}) = \mathcal{N}(122.9,\; 4.26^2)$，去拟合后验 $p(\text{IQ} | \hat{o} = 672)$</figcaption>
</figure>


如果我们看内部被积的函数曲线（$q(x)\cdot\ln \frac{q(x)}{p(x)} $），可以看到在左侧 118 左右时的信息差很大，整体积分，结果就是，11.59 nats，要令人震惊的多。

<figure>
  <img src="../img/aif/kl-large.png" style="max-height: 350px">
  <figcaption>KL散度较大时，$q(x)\cdot\ln \frac{q(x)}{p(x)} $的曲线</figcaption>
</figure>

上面是两个例子，如果说，我们把所有大量的高斯分布拟合，都算出来值呢？

<figure>
  <img src="../img/aif/kl-landscape.png" style="max-height: 500px">
  <figcaption>在不同的高斯分布下，拟合精确后验的KL散度值</figcaption>
</figure>

上图中的蓝色点，也就是最开始那个拟合最好的分布，而黄色点是刚才拟合不太好的，可以看到通过地形图，我们可以想办法找到地形中的最低点，也就是说，我们可以把 $D_{\text{KL}}$ 当成是一个损失函数，来求出最低的那个均值和标准差的组合：

$$
\arg\min_{q(s)} D_{\text{KL}} (q(s) \,||\, p(s | \hat{o} = 672)) 
$$

这样我们就可以用这个最低点的 $q(s)$ 去近似精确的后验 $p(s | \hat{o} = 672)$。

因为已经相对熟悉了背景，那么接下来，将不再使用 $\text{IQ}$，而是用隐藏态的符号 $s$.

## 转化为联合概率

上面这个损失函数有一个大的问题，那就是还是要求解精确的后验分布，才能去比较 $q(s)$ 之间的优劣，而我们就是因为没办法求后验，才去拟合的。

我们手里有的工具是生成模型，更准确的说，我们可以算联合概率分布 $p(\hat{o} = 672,\, s)$。现在就进入了如何解题的领域，而这个题目是很好解的，首先：

$$
 p(\hat{o} = 672,\, s) = p(s | \hat{o} = 672) \cdot  p( \hat{o} = 672) 
$$

那么：

$$
p(s | \hat{o} = 672) = \frac{ p(\hat{o} = 672,\, s) } {  p( \hat{o} = 672) }
$$

KL 散度可以为：

$$
\begin{aligned}
D_{\text{KL}}  (q(s) \,||\, p(s | \hat{o} = 672))  &= \int q(s)\cdot\ln \frac{q(s)}{p(s | \hat{o} = 672)} \,ds \\
&= \int q(s)\cdot\ln \frac{q(s)}{ \frac{ p(\hat{o} = 672,\, s) } {  p( \hat{o} = 672) }}\, ds \\
&= \int q(s)\cdot\ln \frac{q(s) \cdot p( \hat{o} = 672)}{ p(\hat{o} = 672,\, s) } \, ds \\
&= \int q(s)\cdot\left(\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } + \ln p( \hat{o} = 672)\right)\, ds \\
&= \int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } \, ds + \int q(s)\cdot \ln p( \hat{o} = 672) \, ds \\
&= \int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } \, ds + \ln p( \hat{o} = 672) \cdot \int q(s)  \, ds \\
&= \int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } \, ds + \ln p( \hat{o} = 672)
\end{aligned}
$$

只写最后一行，可以得到：

$$
D_{\text{KL}}  (q(s) \,||\, p(s | \hat{o} = 672)) = \int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } \, ds + \ln p( \hat{o} = 672)
$$

虽然说 $\ln p( \hat{o} = 672)$ 不知道怎么算，但是我们知道这是一个常数，并不和 $s$ 取什么值，或者是什么分布有关系，因为是个常数，所以我们可以把难求的 KL 散度这个损失函数，用一个我们知道怎么求的函数去代理求解：

$$
\arg\min_{q(s)} D_{\text{KL}} (q(s) \,||\, p(s | \hat{o} = 672))   = \arg\min_{q(s)} \int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } \, ds
$$

回忆上一节，$p(\hat{o} = 672,\, s)$ 就是我们对生成模型地形图沿着观测值 672分，切出来的一个截面，也就是那个没有归一化的后验，如下图所示：

<figure>
  <img src="../img/aif/gm-672.png" style="max-height: 500px">
  <figcaption>生成模型地形图里的 $p(\hat{o} = 672,\, s)$</figcaption>
</figure>

因为没有归一化，所以下面这个式子不是 KL 散度，前节所述的2026版教材，说这个是一个KL 散度，是不对的：

$$
\int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } \, ds
$$

如果同样，我们在不同的高斯分布下，来算出上面的值，为了让事情具体，这里具体的计算。和上面一样，我们同样取 $q(s) = \mathcal{N}(122.9,\; 4.26^2)$，假设我们要求 $s=126$ 这个点，那么

$$
q(126) = \frac{1}{\sqrt{2\pi}\times 4.26}\exp\!\left(-\frac{(126 - 122.9)^2}{2 \times 4.26^2}\right)
$$

得到 $q(126) \approx 0.07186$, 取对数之后，$\ln q(126) \approx -2.633$。

接下来算 $p(\hat{o} = 672,\, s = 126)$，根据生成函数，可以知道 $g(126) \approx 642.13 $，具体算法可以看上一节的描述，下面只是展示：

$$
z_o = \frac{126 - 100}{0.70 \times 15} = \frac{26}{10.5} \approx 2.4762
$$

$$
g(126) = \frac{727.51}{1 + \exp\!\bigl(-0.8358\times(2.4762 - 0.0621)\bigr)} = \frac{727.51}{1 + e^{-2.0177}} = \frac{727.51}{1.1330} \approx \mathbf{642.13\text{ 分}}
$$

考场噪声为 $\sigma_o = 12$ 分，实考 $672$ 分比预期高出 $+29.87$ 分（约 $+2.49\sigma_o$），代入高斯似然：

$$
\begin{aligned}
p(\hat{o} = 672 \mid s = 126) & = \frac{1}{\sqrt{2\pi}\times 12}\exp\!\left(-\frac{(672 - 642.13)^2}{2 \times 12^2}\right)  \\
& \approx \mathbf{1.501 \times 10^{-3}}
\end{aligned}
$$

取对数得：$\ln p(\hat{o} = 672 \mid s = 126) \approx \mathbf{-6.502}$。而先验是 $p(s=126) = \mathcal{N}(126; 100, 15^2) \approx 0.005921$，把两者相乘，可以得到联合概率:

$$
p(\hat{o} = 672,\,s = 126) = (1.501 \times 10^{-3}) \times 0.005921 \approx \mathbf{8.889 \times 10^{-6}}
$$

如果我们知道了如何求解联合概率，那么接下来我们演示如何求解：

$$
\int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } \, ds
$$

$q(s)$、$p(\hat{o} = 672,\, s) $的曲线如下，高亮的点正是我们上面求的，其他的点是 $s$ 取别的值的时候算出来的（二者的 $y$ 轴是不一样的）：

<figure>
  <img src="../img/aif/f-1.png" style="max-height: 350px">
  <figcaption>$q(s)$、$p(\hat{o} = 672,\, s) $的曲线</figcaption>
</figure>

下面我们把每一个 $s$，带入到要积分的函数：

$$
q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) }
$$


<figure>
  <img src="../img/aif/f-2.png" style="max-height: 350px">
  <figcaption>$q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) }$ 的曲线</figcaption>
</figure>

上图高亮的点，就是我们带入 $s = 126$ 时候的 $q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) }$ 值。对上面的曲线积分，就得到了：

$$
\int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } \, ds = 18.9
$$
 
也就是说，我们知道了一个人的高考成绩 $\hat{o} $，然后再知道要拟合的函数 $q(s)$ 具体的形式，我们就能算出一个值，这个值能够评价我们是否拟合后验拟合的好。

如果我们如法炮制，把大量的、不同的高斯分布 $q(s)$ 带入，就能针对每一个 $q$ 得到一个损失函数值，也就是如下的一个地形图：

<figure>
  <img src="../img/aif/f-landscape.png" style="max-height: 500px">
  <figcaption>不同的高斯分布下，$\int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } \, ds$ 取值所形成的地形图</figcaption>
</figure>

看起来和上面精确后验的损失函数地形图很眼熟，其实就是一模一样，我们放一起看看：

<figure>
  <img src="../img/aif/f-both.png" style="max-height: 500px">
  <figcaption>不同的高斯分布下，$\int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } \, ds$ 取值所形成的地形图对比</figcaption>
</figure>

二者的形状就是一样的，除了在数值上处处都抬高了一个 $-\ln p(\hat{o})$，上面这两个地形图，让我们可以感受到，能让绿色处于最低点的$q(s)$，也一定是让蓝色处于最低点的 $q(s)$。

<figure>
  <img src="../img/aif/f-heat.png" style="max-height: 500px">
  <figcaption>不同的高斯分布下，$\int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } \, ds$ 取值所形成的热力图对比</figcaption>
</figure>

如果看热力图，可以说就更加直观的感觉二者的一致了。

## 变分自由能

说了这么半天，就是想证明或者想展示，可以通过下面这个损失函数，求得的概率分布 $q(s)$，可以用来拟合精准后验：

$$
\arg\min_{q(s)} \int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o} = 672,\, s) } \, ds
$$

第三次我们看一下，通过降低上面的损失函数，在高斯分布里找到的最优解 $q(s)$ 拟合后验的效果：

<figure>
  <img src="../img/aif/kl.png" style="max-height: 350px">
  <figcaption>用高斯分布 $q(\text{IQ}) = \mathcal{N}(131.56,\; 2.65^2)$，去拟合后验 $p(\text{IQ} | \hat{o} = 672)$</figcaption>
</figure>

因为 $\hat{o} = 672$ 只是我们拿了一次成绩做例子，实际上，给定任何一个观测值 $\hat{o}$，我们都能写出同一种形式的损失函数，把它记作 $F$，这就是**变分自由能（Variational Free Energy）**：

$$
F[q, \hat{o}] = \int q(s)\cdot\ln \frac{q(s)}{p(\hat{o},\, s)} \, ds
$$

当你拿到一个观测值之后，能让 $F$ 最小的那个分布 $q^*(s)$，就是对真实后验的最佳近似。

**为什么叫做“变分”自由能？** 因为在普通的机器学习里，我们最小化的对象通常是**有限个数字（参数 $\theta$）**。比如最经典的线性回归最小二乘法，我们要优化的是斜率 $k$ 和截距 $b$ 这两个数：

$$
\arg\min_{(k,\, b)}  \sum_{i=1}^{n}\bigl(y_i - (k x_i + b)\bigr)^2
$$

但上面的 $F[q, \hat{o}]$ 不一样，它的输入不是几个数字，而是**一整条概率密度曲线 $q(s)$**，输出仍然是一个标量数字。这种“以函数为输入、以实数为输出”的映射，在数学上叫做**泛函（Functional）**（这就是为什么我们用方括号 $F[q]$ 而不是圆括号）。

我们要做的不再是微调几个数字，而是不断扭动、重塑一整条函数曲线 $q(s)$ 的形状，去寻找让泛函取极小值的**最优函数**，而研究“如何对函数本身求极值”的数学分支（例如物理学里求最速降线、最小作用量原理的拉格朗日力学），就叫做**变分法（Calculus of Variations）**。这就是“变分”二字的由来。至于为什么叫做“自由能”，我们稍后再说。

而我们在上一节把 $q(s)$ 限定成高斯分布 $\mathcal{N}(\mu, \sigma^2)$，其实是用了一个工程捷径（固定形式变分推理），强行把“在无穷维函数空间里找一条最优曲线”的变分问题，重新降维成了像最小二乘法一样、只优化 $\theta = (\mu, \sigma)$ 这两个数字的普通参数优化问题。但实际上，这里的 $q(s)$ 可以是任何一个合法的概率分布。

如果不做任何形状限制，让 $F[q, \hat{o}]$ 取到全局最小值的那个 $q^*(s)$，其实就是精确后验 $p(s\mid\hat{o})$ 本身。

## 惊奇度的上限（负 ELBO）

刚才我们知道，$q(s)$ 和后验之间的KL 散度可以拆解为：

$$
D_{\text{KL}}  (q(s) \,||\, p(s | \hat{o})) = \int q(s)\cdot\ln \frac{q(s) }{ p(\hat{o},\, s) } \, ds + \ln p( \hat{o})
$$

根据定义，也就是：

$$
D_{\text{KL}}  (q(s) \,||\, p(s | \hat{o})) = F[q, \hat{o}] + \ln p( \hat{o})
$$

移过来就是：

$$
F[q, \hat{o}] = D_{\text{KL}}  (q(s) \,||\, p(s | \hat{o}))  - \ln p( \hat{o})
$$


上一节我们提到 $ -\ln p(\hat{o})$ 是一个至关重要的概念，也就是惊奇度，而可以证明 $D_{\mathrm{KL}} \ge 0$（这里就不展开了），于是就有：

$$F[q, \hat{o}] = \underbrace{D_{\mathrm{KL}}\!\bigl(q(s)\,\|\,p(s\mid\hat{o})\bigr)}_{\ge\, 0} \underbrace{-\ln p(\hat{o})}_{\text{惊奇度}} \ge -\ln p(\hat{o})$$

这说明，**变分自由能是惊奇度的上界**。大脑算不出真实惊奇度 $-\ln p(\hat{o})$，但只要压低可算的 $F$，就在同时逼近真实后验、并压低惊奇度的天花板（机器学习里把 $-F$ 叫做证据下界 ELBO）。

上一节说，生命的本质就是最小化惊奇度。因为惊奇度和证据成反比，所以也可以说，生命的本质就是最大化自己存在的证据。现在，我们也可以说，生命的本质就是最小化变分自由能。