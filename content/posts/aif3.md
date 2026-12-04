---
title: "拆解主动推理（三）：贝叶斯推理"
date: 2026-12-02
math: true
---

## 写在前面

在前两节中，为了更容易的理解，使用的是雅思这种相对离散的数据，这一节将使用2007年高考的真实历史数据，再一次对如何求解贝叶斯后验建立起更好的直觉，毫不夸张地说，建立贝叶斯思维是在所有学习中，收益率最高的一个抽象概念，但是人在做推理的时候，很容易产生偏见，常常忽略了先验（例如，在《Thinking, Fast and Slow》第十六章 Causes Trump Statistics 所提到的出租车问题），也会错算似然（例如，Monty Hall 问题）。

智慧的本质是对信息的压缩，而贝叶斯推理是对压缩概念的压缩。内化贝叶斯，至关重要，却并不是一件容易的事。

本节的目的就是希望能通过一个更加容易理解的方式，加深对各个概念的体会，建立贝叶斯直觉，并以此为依据，在接下来的文章中理解为什么要引入变分自由能，也就是证据下界（ELBO）。

本节既是对 2017年自由能原理教程论文《A tutorial on the free-energy framework for modeling perception and learning》[^bogacz2017] 中 2.1 小节的展开，也是前文所用教材《Fundamentals of Active Inference》[^namjoshi2026] 中 2.2 节的展开。

本文并不依赖这个系列的前两节文章，上两节需要大一数学，这节高中知识就够用。

## 升级版的技能测量

上两节中，我用了雅思成绩来推断一个人英语水平这个例子，但都是离散的四、五个数值的简单例子，因为今年我写了很多有关自己[中高考时期](./kao.md)的文章，很方便的就把自己参加过2007年高考全国II卷来分析。

从某种意义上来说，高考成绩是对一个人智力水平的粗糙测量，尤其是晶体智力的测量，本节中测量值就是一个人的高考成绩 (也就是用 $o$ 来表示)，而隐藏态就是一个人的综合智力水平（G因子），而采用的量化方式就是综合认知水平在人群中的稀有度，我们采用均值 100、标准差 15 的高斯分布取近似这个稀有度，并粗糙的定义 IQ 值就是这个稀有度的数值表现，而不是严格的心理学测试得到的结果。

因为对晶体智力的测量，包含着很多教育资源多寡以及勤奋程度强弱的干扰，我们这里统一把 IQ 按照 0.7 的相关系数下调，从而对应高考测量的局限性，我们把这个关系记作 $g$，也就是 generative 的意思。

$$
o = g(\text{IQ})
$$

<figure>
  <img src="../img/aif/125.png" style="max-height: 500px">
  <figcaption>2007年黑龙江高考，等价 IQ 与 高考成绩的对应曲线 $g$（IQ为 124.5时）</figcaption>
</figure>

上图是根据真实的高考一分一段表绘制的曲线，如果我们用 Sigmoid 拟合，那么 $g$ 函数的生成规则示意如下：

```python
def g(iq, r=0.70):
    """
    2007 黑龙江高考理科生成模型 g(IQ) -> 预期高考分
    z_o 表示在高考排名高出同龄人平均水平多少个标准差
    1) 相关性映射：IQ = 100 + 15 * r * z_o  
        也就是：z_o = (IQ - 100) / (15 * r)
    2) Sigmoid 拟合一分一段表（480~710 分段 RMSE = 2.07 分）
    """
    z_o = (iq - 100.0) / (15.0 * r)
    # 下面的函数是拟合的是现实中2007年黑龙江高考理科的近似一分一段表
    return 727.51 / (1.0 + np.exp(-0.8358 * (z_o - 0.0621)))
```

## IQ 124.5 对应的高考分？

我们假设一个人智商 124.5，也就是每20人中有一个，大约每个小学班级（45人）有两个。

通过后天努力，在高考成绩上表现出来的稀有度是 135，也就是前1%，也就是每100个人中有一个，大约每两个小学班级有一个，那么这个人在2007年高考能考出多少分呢？ 

那一年黑龙江全省约有 55 万同龄人，前 1% 大约 5,400 人，考虑到约三成分流去了文科或者没有参加高考，落到理科大概是全省第 3,800 名左右，而这个排名在那一年，大约是高考 631 分，也就是哈工大那年在黑龙江的录取分数线。

也就是入学时，每两个小学班级，大约只有一个能最终考到哈工大这一档及以上，两个班级里，另外三个智力同样达到 124.5 门槛的人，但是因为教育资源缺乏或者后天努力不足，而没有在高考兑现。

这只是稀有度的对应关系，也就是打到 631分的概率是最高的，但是实际上，一个智商 124.5 的考生，在高考上有很多随机性，比如临时考场发挥，这里假设考试的时候有标准差为 $1.6%$ 的噪音（也就是高考分数偏差的一个标注差为12分）。

那如果让这个 124.5 智商的考生参加十次考试，预期分 $\mu = g(\text{IQ} = 124.5) = 631.1$ 分，考场噪声 $\sigma = 12$ 分，即 $\mathcal{N}(631.1, 12^2)$，也就是：

$$p(o \mid \text{IQ} = 124.5) = \frac{1}{\sqrt{2\pi}\times 12}\exp\!\left(-\frac{(o - g(\text{IQ} = 124.5))^2}{2 \times 12^2}\right)$$



用 Python 随机模拟 10 次考试，他的成绩可能会是：

| 场次 | 随机考分 | 偏离预期 | 2007 理科省排名 | 对应可够到的代表院校 |
| :--- | :--- | :--- | :--- | :--- |
| 第 1 次 | **636 分** | +5 分 | 第 3,078 名 | 哈工大 (631) / 西交 (633) |
| 第 2 次 | **648 分** | +17 分 | 第 1,761 名 | 北师大 (648) / 北航 (644) |
| 第 3 次 | **648 分** | +17 分 | 第 1,761 名 | 北师大 (648) / 北航 (644) |
| 第 4 次 | **612 分** | −19 分 | 第 7,644 名 | 大连海事 (612)  |
| 第 5 次 | **641 分** | +10 分 | 第 2,471 名 | 上财 (640) / 同济 (638) |
| 第 6 次 | **618 分** | −13 分 | 第 6,222 名 | 华东理工 (617) / 哈工程 (615) |
| 第 7 次 | **628 分** | −3 分 | 第 4,272 名 | 北理 (627) / 厦大 (627) |
| 第 8 次 | **620 分** | −11 分 | 第 5,798 名 | 中山 (620) / 西工大 (620) |
| 第 9 次 | **624 分** | −7 分 | 第 4,987 名 | 华北电力(京) (623)  |
| 第 10 次 | **629 分** | −2 分 | 第 4,107 名 | 北理 (627) / 厦大 (627) |

可以看到，同样一个 IQ = 124.5 的考生，仅仅因为 $\pm 12$ 分的正常考场噪声，省排名就会在 第 1,761 名（北师大/北航） 到 第 7,644 名（大连海事） 之间剧烈摇摆。

因为 IQ 是我们的隐藏态，这个分布是我们已知的，也就是 $p(\hat{o}|\text{IQ})$ 是很容易计算的。但是如果知道了高考分去算 IQ 就是算后验，就没那么简单了。

## 高考646分对应的IQ？

如果问题反过来，如果我们知道了高考分数是 646分，怎么去推算一个人的IQ呢？也就是求：

$$p(\text{IQ} \mid \hat{o}=646)$$

根据贝叶斯定理：

$$p(\text{IQ} \mid \hat{o}=646) = \frac{p(\hat{o}=646\mid \text{IQ})\cdot p(\text{IQ})}{p(\hat{o}=646)}$$

也就是，虽然我不知道这个学生的 IQ 具体是多少，但是你给我一个 IQ，我可以给你算算概率：

$$p(\text{IQ} = 125 \mid \hat{o}=646) = \frac{p(\hat{o}=646\mid \text{IQ} = 125)\cdot p(\text{IQ}= 125)}{p(\hat{o}=646)}$$

分母 $p(\hat{o}=646)$ 是出了名的难算，暂且不管。

$p(\hat{o}=646\mid \text{IQ} = 125)$，上面刚刚提到，


$$p(o \mid \text{IQ}) = \frac{1}{\sqrt{2\pi}\times 12}\exp\!\left(-\frac{(o - g(\text{IQ}))^2}{2 \times 12^2}\right)$$


这样的数值很容易算，带入数值，先算 IQ 等于125的，然后在把所有 IQ 对应的值都算出来，挑软柿子先捏着，算出一点是一点。

## 似然曲线

<figure>
  <img src="../img/aif/127.png" style="max-height: 500px">
  <figcaption>2007年黑龙江高考，等价 IQ 与 高考成绩的对应曲线（高考分为 646 分时）</figcaption>
</figure>

如果我们假设学生的 IQ 是 125，他能打到 646分的概率是多少呢？首先，我们通过一分一段表，找到对应的期望分数，也就是直接查上面的曲线125对应的 $g(\text{IQ}=125)$，得到 $634.17$ 分，也就是在 IQ 为 125时，其分数分布为：

$$o \sim \mathcal{N}(634.17,\; 12^2)$$

而依此，那么恰好是 646分的概率为  $p(\hat{o}=646 \mid \text{IQ}=125)$：

$$p(646 \mid 125) = \frac{1}{\sqrt{2\pi}\times 12}\exp\!\left(-\frac{(646 - 634.17)^2}{2 \times 12^2}\right) \approx \mathbf{0.0204}$$

同理，如上图中所式，当蓝色虚线确定的时候，我们求出对每一个 IQ 的概率是很好求的，例如：

$$p(\hat{o}=646 \mid \text{IQ}=123) =  0.0041$$

$$p(\hat{o}=646 \mid \text{IQ}=127) =  0.0332$$ 

$$p(\hat{o}=646 \mid \text{IQ}=129) =  0.0219$$ 

$$p(\hat{o}=646 \mid \text{IQ}=131) =  0.0070$$

如果我们同时求解 $\text{IQ}=100$ 到 $\text{IQ}=150$ 的每一个值，就得到了一个似然曲线，似然也叫做，测量模型 / 观测模型（Measurement / Observation Model），也就是 似然的本质就是描述测量过程的，这次的测量准不准，什么区间准，什么区间虚。

<figure>
  <img src="../img/aif/645.png" style="max-height: 350px">
  <figcaption>2007年黑龙江高考， 高考分为 646 分时， 等价 IQ 的似然可信度</figcaption>
</figure>

同理，我们可以用这个方法去看高考分数为 488分时的似然曲线，可以看到峰值要窄很多，也就是这张考卷对于这个区间的测量精度比较高：

<figure>
  <img src="../img/aif/488.png" style="max-height: 350px">
  <figcaption>2007年黑龙江高考， 高考分为 488 分时， 等价 IQ 的似然可信度</figcaption>
</figure>

以及 695 分时的似然曲线，可以看到峰值要宽很多，也就是这张考卷对于这个区间的测量精度比较低。

<figure>
  <img src="../img/aif/695.png" style="max-height: 350px">
  <figcaption>2007年黑龙江高考， 高考分为 695 分时， 等价 IQ 的似然可信度</figcaption>
</figure>

精度的高低，峰值的胖瘦，和 $g(\text{IQ})$ 曲线的斜率有关系，当 IQ 处于 110 附近的时候，曲线比较陡，也就是 $g'$ 比较大，所以穿过的高概率区的就少。

<figure>
  <img src="../img/aif/110.png" style="max-height: 500px">
  <figcaption>2007年黑龙江高考，等价 IQ 与 高考成绩的对应曲线 $g$（IQ为 110时）</figcaption>
</figure>

而在 IQ 在 140 附近的时候，曲线比较平，也就是 $g'$ 比较小，所以穿过的高概率区的就多，也就会比较宽，精度低。

<figure>
  <img src="../img/aif/140.png" style="max-height: 500px">
  <figcaption>2007年黑龙江高考，等价 IQ 与 高考成绩的对应曲线 $g$（IQ为 140.2时）</figcaption>
</figure>

如第一篇文章所说，对似然曲线不是概率分布，所有概率相加并不是 1，假如我们让这些高三学生参加小学三年级数学考试，而得到满分的概率都是接近于1，如下图所示：

<figure>
  <img src="../img/aif/grade-3.png" style="max-height: 350px">
  <figcaption>2007年高考考生去参加小学三年级数学考试， 分数为 100 分时， IQ 的似然可信度</figcaption>
</figure>

总结来说，每一个似然曲线，对应着一次测量（高考）中的每一个测量值（高考分），似然曲线的形状，带来的信息增益，就是一个实验设计的好不好，在某个区间内，测量出来的值准不准。

<figure>
  <img src="../img/aif/likelihood-3d.png" style="max-height: 500px">
  <figcaption>2007年黑龙江高考，等价 IQ 与 高考成绩的似然曲线3D图</figcaption>
</figure>

如果我们把整个区间的所有似然曲线都画出来，就得到了一个3D的似然立体图，z轴的高度就是似然的可信度，下面的这个俯视图更容易看出，不同分数段的峰值宽度是不一样的，也就是测量的精度不同，可以是似然函数就是用来描述某个测量的精准度、灵敏度的，是对一个测量仪器质量优劣的评价。

<figure>
  <img src="../img/aif/likelihood.png" style="max-height: 500px">
  <figcaption>2007年黑龙江高考，等价 IQ 与 高考成绩的似然曲线3d俯视图</figcaption>
</figure>

可以看到对于2007年高考理科全国II卷这个测量仪器或者尺子，在IQ 110左右的还是测的很准的，但是在IQ 140之后就误差变得很大。

## 精度

在统计中，最重要的两个数值就是均值和方差，而精度是方差（有时也叫做温度）的倒数：

$$
\gamma = \frac{1}{\sigma^2} = \frac{n}{\sum_i(x_i-\bar{x})^2}
$$

一般精度用 $\pi$ 表示，但是因为策略（policy）接下来会占用 $\pi$ 符号，所以精度就用 $\gamma$ 表示了。

例如，如果一个学生，四次模拟考试的成绩为：640分，620分，638分，658分，四次考试的平均分是：

$$
\bar{x} = \frac{640+620+638+657}{4} = 639
$$

那么精度就是：

$$
\gamma = \frac{4}{(640-639)^2 + (620-639)^2 + (638-639)^2 + (658-639)^2}
$$

精度的大小由两部分组成，一个是测量仪器本身，另一个就是即使测量仪器极为精准，在本例中，高考也没办法去判断一个人是否因为家庭环境的影响而无法用心读书，无法排除是否学生那几天身体特别不适造成的影响，也无法消除因为时间有限，所考察知识点是否对一部分不公平的随机偶然。这一部分仪器之外的外部因素，我们刚才在上面用 $\sigma = 12$ 来表示，也就是我们假设那年高考题是一个不引入额外噪声的理想考卷。另外一部分的精度，也就是刚才看到的斜率，精度和这个斜率之间的近似关系为：

$$
\gamma \approx \frac{\left[g'(\text{IQ})\right]^2}{\sigma_{\text{考试噪音}}^2}
$$

在2007年高考题，高分段的题目相对简单，就像一个体温计测不了开水的温度，小学数学考卷区分不了大学生数学水平，后面的数值就开始爆表了，也就到达了天花板效应，导致斜率更贴近于零，对于上面提到的理想试卷，斜率并不影响考试噪音的方差，因为同样的高考难度，你再考十几次，大家分数波动不会太大。

虽然没有引入额外的噪音，2007年的高考题也不是一个好的高考卷，因为之前说的负偏严重，也就是刻度有问题，该精度高的地方，精度太低，我们假设高考成绩是一个测量 IQ 的尺子，从下图中就可以看到，本来应该起到区分度的区域，精度不高，挤到了一起，对应着上面的 $g'$：


<figure>
  <img src="../img/aif/ruler-2007.png" style="max-height: 500px">
  <figcaption>2007年黑龙江高考，刻度更密集的尺子</figcaption>
</figure>

上面是2007年，下面是我中考那年、2004年的黑龙江高考，从图中可以看到，对于高考想区分的群体，这把尺子看起来要好用很多。

<figure>
  <img src="../img/aif/ruler-2004.png" style="max-height: 500px">
  <figcaption>2004年黑龙江高考，刻度更均匀的尺子</figcaption>
</figure>

但是考试噪音这一项也可以由试卷的质量来决定，以及随着主观阅卷评分而波动，也就是，如果一个智力水平固定的学生群体，可以看到分数是比较集中，还是比较分散。2007年高考题，就因为超纲、出错题以及奇怪的评分标准导致考试的噪音很大，测量波动大。

我们这里假设一个更加极端的情况，命题人像是在会考中简单题目出了100道题，一个题0.5分，中档题，出了30道题，一个题1分，而高难度题目只有一个，分值20分。因为一个题目的难度、知识点存在随机，样本数量少，就会出现大量的波动，让一个学生答10次这样的考卷会出现十个分数，而如果是100到基础题，因为样本大，可以降低随机造成的误差，那么按照这样的假设，2007年高考的似然立体图，可能如下：

<figure>
  <img src="../img/aif/likelihood-high-sigma.png" style="max-height: 500px">
  <figcaption>2007年高考，如果难度越大，考题数量越少，形成的似然立体图</figcaption>
</figure>

当然也可以反过来，命题人像是在竞赛题中困难的题目出了100道，那么高考的似然立体图如下：

<figure>
  <img src="../img/aif/likelihood-low-sigma.png" style="max-height: 500px">
  <figcaption>2007年高考，如果难度越大，考题数量越多，形成的似然立体图</figcaption>
</figure>

前面提到，给定一个 IQ 值，例如 124.5，那么观测值是一个高斯分布：

$$p(o \mid \text{IQ} = 124.5) = \frac{1}{\sqrt{2\pi}\times \sigma_\text{考试噪音}}\exp\!\left(-\frac{(o - g(\text{IQ} = 124.5))^2}{2 \times \sigma_\text{考试噪音}^2}\right)$$

于是，似然曲线中可信度最高点，就有这个 $\sigma_\text{考试噪音}$决定，$\sigma_\text{考试噪音}$大的时候因为宽度大而高度低。

<figure>
  <img src="../img/aif/likelihood-low-sigma-x.png" style="max-height: 500px">
  <figcaption>2007年高考，如果难度越大，考题数量越多，形成的似然立体图</figcaption>
</figure>

这种情境下，可以看到一个有趣现象，因为考题数量变少，低难度区间的学生，虽然曲线斜率比较高，但是考试噪音增加，导致整体的似然精度下降，从而看到上图中，不同 IQ 区间，似然精度几乎相近，因为宽度长度度，但是高度却差别很大，再一次说明了似然不是概率分布，积分之后的不等于 1。

<figure>
  <img src="../img/aif/likelihood-bread.png" style="max-height: 500px">
  <figcaption>形似榴莲千层的似然地形图</figcaption>
</figure>

我们可以在此回顾一下似然曲线是如何画出来的，生成模型知道怎么生产 $p(o \mid \text{IQ} = 124.5)$，也就是很容易做出上图中的每一个饼皮切片，然后我们把大量的这样的小饼皮叠放到一起，观察就是垂直于榴莲千层的方向切了一刀，那么截面的外轮廓就是这个观测值的似然曲线。而且，每一个小饼皮的面积都是一样，成本是一样的，

因为测量值是由隐藏态决定的，所以似然就是我们认为环境处于不同的隐藏态的概率打分。似然包含的信息就是智能体对测量仪器属性的估计。

似然就是根据你的多年经验，对于不同观测值，在各种隐藏态下产生的概率。而似然的生成函数，是智能体大量观测和学习而来的，简而言之，就是同时出现的频率比较高，neurons that fire together wire together，这一部分要到后面讲学习的时候展开。

我们现在看到的例子是单峰，这意味着这类似然，给的是智能体在进行某次观测后（高考），对于一个观测值（高考分数），对隐藏态（智力水平）的期望值推断，以及对这个期望值的把握程度（精度）。

## 高考出错题？

虽然似然也可以有很多峰，贝叶斯定理并不在乎几个峰，但智能体会对选择性的避开那些多峰似然的测量方式，认为没有这种测量效率太低，从而逐步避开这种测量，也就是说，如果高考数学题用英语或者法语考察，就对智力水平的评价失真，从而失去大家对高考信任度，从而更换其他的测量形式（改变策略和行为，例如，在黑暗的房间里开灯），来收集其他的测量值，从而更容易的估算智能体在乎的一个隐藏态。

2007年高考题就出现了这种逆向测量的问题，比如那年的 [物理压轴题出错](./irresponsible.md)，导致更加严谨、反应更快学生反而受到惩罚，也就是说，可能出现你的智力水平越高，反而分数不高的可能。

我们这里假设，那年高考出现了一个更奇葩的假设，判卷机器出错了，数学压轴题和物理压轴题如果做对了，不仅不给分，反而扣分，得多少分就扣多少分，本来打700分的考生，因为50分全对，在650基础上，扣掉了50分，导致只能打600。会发生什么？

现在，你知道一个考生打了 615 分，你怎么推断他的智力水平？同上，我们可以画出生成曲线，以及似然曲线：

<figure>
  <img src="../img/aif/615-2.png" style="max-height: 500px">
  <figcaption>2007年高考压轴题倒扣时，等价 IQ 与 高考成绩的对应曲线</figcaption>
</figure>


<figure>
  <img src="../img/aif/likelihood-615.png" style="max-height: 350px">
  <figcaption>2007年高考压轴题倒扣时，等价 IQ 与 高考成绩为615分的似然曲线</figcaption>
</figure>

一个老师看到这个成绩就蒙圈了，这个学生可能同时是122，也可能是135.5，而且122的精度要高一些。

<figure>
  <img src="../img/aif/likelihood-3d-615.png" style="max-height: 500px">
  <figcaption>2007年高考压轴题倒扣时，等价 IQ 与 高考成绩的似然曲线3D图</figcaption>
</figure>

我们画出全部的似然曲线，也就上面的这个3d图，其实就是在看这张高考卷测量的有多靠谱，对于高考分 500分的学生，一般也不看压轴题，不靠这两个题拿分，所以高考分数也就算是一个好的测量方式。

看到这个成绩会，学校老师肯定会奇怪，一个人毕竟不能同时有两个 IQ 值，那么如果 615分 这个成绩是平时年组第一的，大概率老师觉得这个学生 IQ 在 135附近，而学生以前成绩的这个信息，就是先验。

## 先验

似然只是一个测量工具的操作手册，是隐藏态的一个代理指标。而我们手里有的测量工具是很多的，不应该依赖一个工具的一次测量，而是珍惜自己拥有的其他测量过的指标。

比如说，平时常常年组第一，几次高考模拟，都能打680分的学生，高考打了600分，并不应该因为一次高考失利，而就此压低了这个学生的学习能力。对于这样的学生，口语中常称为学霸，那么在智能体眼里智力分布可能是高度集中在 130左右，也就是10个班级里能出一个这样的人：

<figure>
  <img src="../img/aif/lord.png" style="max-height: 350px">
  <figcaption>等价 IQ 约为 130 的先验曲线</figcaption>
</figure>

但如果一个高三学生是你在坐火车上遇到的，之前没有任何了解，那么这个人就是高中生人群中的正常一员，那么这个智能体可能对这样一个人的等效 IQ 可能是：

<figure>
  <img src="../img/aif/normal.png" style="max-height: 350px">
  <figcaption>等价 IQ 约为 130 的先验曲线</figcaption>
</figure>

二者对比，我们不仅看到了均值的变化，也有这精度的变化，因为第一个学生是你的同学，你了解的信息对，你对这个信息的精度比较高，而另外一个人因为从来没接触过，你的精度就要低很多。先验就是在你没用一个测量手段前（例如，高考），你对一个隐藏态（智力水平）的估算，似然是你对这个测量手段的使用手册，后验测量之后、得到测量值，你对一个隐藏态（智力水平）估算的更新。

前面我们讨论似然的目的是为了解决，如果我们知道了高考分数是 646分，怎么去推算一个人的IQ呢？也就是求：

$$p(\text{IQ} \mid \hat{o}=646)$$

根据贝叶斯定理：

$$p(\text{IQ} \mid \hat{o}=646) = \frac{p(\hat{o}=646\mid \text{IQ})\cdot p(\text{IQ})}{p(\hat{o}=646)}$$

现在我们知道了，如果给定一个 IQ，如何求似然 $p(\hat{o}=646\mid \text{IQ})$ 以及 后验 $p(\text{IQ})$，那么接下来就要理解 $p(\hat{o}=646)$，注意到这个值没有随着 IQ 变化，说明当测量值一定时，这是一个常数。

## 证据与后验

$$p(\hat{o}=646) = \sum_{\text{IQ}} p(\hat{o}=646\mid \text{IQ})\,p(\text{IQ})$$

## 后验

## 先验和似然拔河

<figure>
  <img src="../img/aif/tug-of-war-prior.png" style="max-height: 500px">
  <figcaption>2007年高考，如果难度越大，考题数量越少，形成的似然立体图</figcaption>
</figure>

<figure>
  <img src="../img/aif/tug-of-war-likelihood.png" style="max-height: 500px">
  <figcaption>2007年高考，如果难度越大，考题数量越少，形成的似然立体图</figcaption>
</figure>

<figure>
  <img src="../img/aif/tug-of-war-surprise.png" style="max-height: 500px">
  <figcaption>2007年高考，如果难度越大，考题数量越少，形成的似然立体图</figcaption>
</figure>

## 惊奇度

## 混淆后验和似然

## 生成模型

<figure>
  <img src="../img/aif/balls.png" style="max-height: 500px">
  <figcaption>2007年高考压轴题倒扣时，等价 IQ 与 高考成绩的对应曲线</figcaption>
</figure>

<figure>
  <img src="../img/aif/gm.png" style="max-height: 500px">
  <figcaption>2007年高考成绩和等效IQ的生成模型</figcaption>
</figure>

生成模型就是一个三维的概率分布图，对于给定的任何一个等效IQ和高考成绩后，生成模型可以告诉你这个点发生的概率多大。

可以看到先验曲线（隐藏态的边缘分布）是生成模型沿高考分$o$轴方向压扁到 IQ 墙上，而证据（边缘似然）曲线是生成模型沿IQ方向压扁到高考分$o$墙上。

如果我们从正上方往下看，就得到了下面这个热力图，颜色越深说明概率越高，我们截取的绿色是高考的实际值，从这个图可以看到后验精度，也就是切片的宽度，切片内曲线的高矮说明事实发生的概率，曲线胖瘦说明如果事情发生了，对这个结果的确信程度，也就是精度高低，虽然颜色深度不一，但是从下图可以看到似乎曲线的宽度都差不多，也就是精度差不多。这是因为：

$$\gamma_{\text{post}} = \gamma_{\text{prior}} + \gamma_{\text{like}} \approx \frac{1}{\sigma_{\text{IQ}}^2} + \frac{\big[g'(\text{IQ})\big]^2}{\sigma_o^2}$$

我们现在使用的高斯分布模型，后验精度与 $\hat{o}$ 无关，但是不对的，因为如果一个平时 690分的学霸，突然考出了 500分，怎么能还觉得这个分数的精度很高呢？所以后面我们会引入二阶精度，也就是注意力（Attention）。

<figure>
  <img src="../img/aif/post.png" style="max-height: 500px">
  <figcaption>2007年高考成绩和等效IQ的生成模型</figcaption>
</figure>


求解后验，就是在给出一个证据之后，在生成模型取一个截面得到的相交线，在生成模型山顶附近截取，那就证据比较高，惊奇度低，而像截图中那样，截取的高考成绩接近山脚下，那么证据就比较低，惊奇度就高，说明这个事很奇怪，需要注意。

## 无处不在的后验推断

为什么要去求解隐藏态？因为隐藏态更好用。隐藏态要比我们观测的数值有着更多的应用场景。可以不说一个人雅思是 7 分，但你说一个人英语是母语水平，那么这个人就可以胜任很多需要英语的工作，可以去美国、英国留学，可以一个人去美国旅游而没有语言障碍。

在推理小说和漫画中，观测值就是破案的线索，似然是常识推理，当侦探用似然处理线索、沙盘推演后，会得到一个洞察，这个洞察就是后验。侦探不会轻易更新自己的常识库，比如，氰化钾是剧毒物质。但是，判断凶手是侦探这次的一次临时的数据，可能处理完案件后，就不记得案情细节了。

一般来说，观测值是高维数据，而隐藏态是压缩后的低维数据。智慧即压缩，压缩即寻找隐藏态。观测值是放在一个山坡上的各种各样的小球，而隐藏态就是所有小球都要滑落到的谷底。隐藏态是PCA求出的关键维度，是被找到低维流形。隐藏态是统计意义上的高频信号，是和大量信号同时出现的中间代理商。

无论是感知、学习、规划还是行动，大脑都在无时无刻进行着后验推断，隐藏态可能是当下情景的触发源，也可能是世界运行的物理规律，甚至可以是智能体下一刻要执行的动作。

既然后验推断这么重要，但是精确的后验计算却无所下手，就必须使用变分自由能来处理。


<!-- ================= Textbooks & Tutorials ================= -->
[^namjoshi2026]: Namjoshi, S. V. (2026). *Fundamentals of Active Inference: Principles, Algorithms, and Applications of the Free Energy Principle for Engineers*. The MIT Press.
[^parr2022]: Parr, T., Pezzulo, G., & Friston, K. J. (2022). *Active Inference: The Free Energy Principle in Mind, Brain, and Behavior*. The MIT Press.
[^smith2022]: Smith, R., Friston, K. J., & Whyte, C. J. (2022). A step-by-step tutorial on active inference and its application to empirical data. *Journal of Mathematical Psychology*, 107, 102632.
[^bogacz2017]: Bogacz, R. (2017). A tutorial on the free-energy framework for modelling perception and learning. *Journal of Mathematical Psychology*, 76, 198–211. https://doi.org/10.1016/j.jmp.2015.11.003
[^buckley2017]: Buckley, C. L., Kim, C. S., McGregor, S., & Seth, A. K. (2017). The free energy principle for action and perception: A mathematical review. *Journal of Mathematical Psychology*, 81, 55–79.

<!-- ================= FEP Foundations & Physics ================= -->
[^friston2006]: Friston, K., Kilner, J., & Harrison, L. (2006). A free energy principle for the brain. *Journal of Physiology-Paris*, 100(1–3), 70–87.
[^friston2010]: Friston, K. (2010). The free-energy principle: A unified brain theory? *Nature Reviews Neuroscience*, 11(2), 127–138. https://doi.org/10.1038/nrn2787
[^hohwy2016]: Hohwy, J. (2016). The self-evidencing brain. *Noûs*, 50(2), 259–285.
[^ramstead2018]: Ramstead, M. J. D., Badcock, P. B., & Friston, K. J. (2018). Answering Schrödinger's question: A free-energy formulation. *Physics of Life Reviews*, 24, 1–16. https://doi.org/10.1016/j.plrev.2017.09.001
[^friston2019physics]: Friston, K. (2019). A free energy principle for a particular physics. *arXiv preprint* arXiv:1906.10184.
[^friston2021obs]: Friston, K. J., Da Costa, L., & Parr, T. (2021). Some interesting observations on the free energy principle. *Entropy*, 23(8), 1076.
[^fields2022]: Fields, C., Friston, K., Glazebrook, J. F., & Levin, M. (2022). A free energy principle for generic quantum systems. *Progress in Biophysics and Molecular Biology*, 173, 36–59.
[^friston2023simple]: Friston, K., Da Costa, L., Sajid, N., Heins, C., Ueltzhöffer, K., Pavliotis, G. A., & Parr, T. (2023). The free energy principle made simpler but not too simple. *Physics Reports*, 1024, 1–29. https://doi.org/10.1016/j.physrep.2023.07.001

<!-- ================= Discrete Active Inference (POMDP) ================= -->
[^friston2009rl]: Friston, K. J., Daunizeau, J., & Kiebel, S. J. (2009). Reinforcement learning or active inference? *PLoS ONE*, 4(7), e6421.
[^friston2015epistemic]: Friston, K., Rigoli, F., Ognibene, D., Mathys, C., FitzGerald, T., & Pezzulo, G. (2015). Active inference and epistemic value. *Cognitive Neuroscience*, 6(4), 187–214. https://doi.org/10.1080/17588928.2015.1020053
[^fitzgerald2015urn]: FitzGerald, T. H. B., Schwartenbeck, P., Moutoussis, M., Dolan, R. J., & Friston, K. (2015). Active inference, evidence accumulation, and the urn task. *Neural Computation*, 27(2), 306–328.
[^friston2017process]: Friston, K., FitzGerald, T., Rigoli, F., Schwartenbeck, P., & Pezzulo, G. (2017). Active inference: A process theory. *Neural Computation*, 29(1), 1–49.
[^friston2017temporal]: Friston, K. J., Rosch, R., Parr, T., Price, C., & Bowman, H. (2017). Deep temporal models and active inference. *Neuroscience & Biobehavioral Reviews*, 77, 388–402. https://doi.org/10.1016/j.neubiorev.2017.04.009
[^friston2017curiosity]: Friston, K. J., Lin, M., Frith, C. D., Pezzulo, G., Hobson, J. A., & Ondobaka, S. (2017). Active inference, curiosity and insight. *Neural Computation*, 29(10), 2633–2683.
[^friston2023structure]: Friston, K. J., Da Costa, L., Tschantz, A., Kiefer, A., Salvatori, T., Neacsu, V., Koudahl, M., Heins, C., Sajid, N., Markovic, D., Parr, T., Verbelen, T., & Buckley, C. L. (2023). Supervised structure learning. *arXiv preprint*.

<!-- ================= Predictive Coding, Precision, Valence & Games ================= -->
[^rao1999]: Rao, R. P. N., & Ballard, D. H. (1999). Predictive coding in the visual cortex: A functional interpretation of some extra-classical receptive-field effects. *Nature Neuroscience*, 2(1), 79–87.
[^feldman2010]: Feldman, H., & Friston, K. J. (2010). Attention, uncertainty, and free-energy. *Frontiers in Human Neuroscience*, 4, 215. https://doi.org/10.3389/fnhum.2010.00215
[^joffily2013]: Joffily, M., & Coricelli, G. (2013). Emotional valence and the free-energy principle. *PLoS Computational Biology*, 9(6), e1003094.
[^brielmann2022]: Brielmann, A. A., & Dayan, P. (2022). A computational model of aesthetic value. *Psychological Review*, 129(6), 1319–1337.
[^deterding2022]: Deterding, S., Andersen, M. M., Kiverstein, J., & Miller, M. (2022). Mastering uncertainty: A predictive processing account of enjoying uncertain success in video game play. *Frontiers in Psychology*, 13, 924953. https://doi.org/10.3389/fpsyg.2022.924953

<!-- ================= Math, Physics & ML Foundations ================= -->
[^jaynes1957]: Jaynes, E. T. (1957). Information theory and statistical mechanics. *Physical Review*, 106(4), 620–630.
[^feynman1972]: Feynman, R. P. (1972). *Statistical Mechanics: A Set of Lectures*. W. A. Benjamin.
[^crauel1994]: Crauel, H., & Flandoli, F. (1994). Attractors for random dynamical systems. *Probability Theory and Related Fields*, 100(3), 365–393.
[^dayan2001]: Dayan, P., & Abbott, L. F. (2001). *Theoretical Neuroscience: Computational and Mathematical Modeling of Neural Systems*. The MIT Press.
[^liberzon2012]: Liberzon, D. (2012). *Calculus of Variations and Optimal Control Theory: A Concise Introduction*. Princeton University Press.
[^ramsauer2021]: Ramsauer, H., Schäfl, B., Lehner, J., et al. (2021). Hopfield networks is all you need. *ICLR 2021* (arXiv:2008.02217).
[^murphy2022]: Murphy, K. P. (2022). *Probabilistic Machine Learning: An Introduction*. The MIT Press.
[^murphy2023]: Murphy, K. P. (2023). *Probabilistic Machine Learning: Advanced Topics*. The MIT Press.

<!-- ================= Essential External Classics ================= -->
[^friston2005]: Friston, K. (2005). A theory of cortical responses. *Philosophical Transactions of the Royal Society B: Biological Sciences*, 360(1456), 815–836.
[^clark2013]: Clark, A. (2013). Whatever next? Predictive brains, situated agents, and the future of cognitive science. *Behavioral and Brain Sciences*, 36(3), 181–204.
[^dacosta2020]: Da Costa, L., Parr, T., Sajid, N., Veselic, S., Neacsu, V., & Friston, K. (2020). Active inference on discrete state-spaces: A synthesis. *Journal of Mathematical Psychology*, 99, 102447.
[^heins2022pymdp]: Heins, C., Millidge, B., Demekas, D., Klein, B., Friston, K., Couzin, I. D., & Tschantz, A. (2022). `pymdp`: A Python library for active inference in discrete state spaces. *Journal of Open Source Software*, 7(73), 4098.