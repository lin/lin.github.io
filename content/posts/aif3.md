---
title: "拆解主动推理（三）：贝叶斯推理"
date: 2026-12-02
math: true
---

## 写在前面

在前两节中，为了更容易的理解，使用的是雅思这种相对离散的数据，这一节将使用2007年高考的真实历史数据[^zhinan08]，以及广告投放的复利投资作为案例，对如何求解贝叶斯后验建立更好的直觉，毫不夸张地说，**建立贝叶斯思维是在所有学习中，收益率最高的一个抽象概念**，但是人在做推理的时候，很容易产生偏见，常常忽略了先验（例如，在《Thinking, Fast and Slow》第十六章 Causes Trump Statistics 所提到的出租车问题），也会错算似然（例如，Monty Hall 问题）。

内化贝叶斯，至关重要，却并不是一件容易的事。我五年前在学习贝叶斯数据处理[^gelman2013]的时候，便写过两个文章，[《结婚要挑个吉日？》](./luckydate.md) 以及 [《贝叶斯公式和贝叶斯模型的关系》](./bayesmodel.md)，但直到最近，我才逐步建立了各个概念的类比直觉。

本节的目的就是希望能通过一个更加容易理解的方式，加深对各个概念（尤其是似然）的体会，建立贝叶斯直觉，并以此为依据，在接下来的文章中理解为什么要引入变分自由能，也就是证据下界（ELBO）。

本节既是对 2017年自由能原理教程论文《A tutorial on the free-energy framework for modeling perception and learning》[^bogacz2017] 中 2.1 小节的展开，也是前文所用教材《Fundamentals of Active Inference》[^namjoshi2026] 中 2.2 节的展开。

本文并不依赖这个系列的前两节文章，虽然数学上可能高中知识就够用，但是智力跃迁带来的阻力仍旧不小，我仍旧觉得这是一项回报率极高的认知投资。

## 升级版的技能测量

上两节中，我用了雅思成绩来推断一个人英语水平这个例子，但都是离散的四、五个数值的简单例子，因为今年我写了很多有关自己[中高考时期](./kao.md)的文章，很方便的就把自己参加过2007年高考全国II卷来分析。

从某种意义上来说，高考成绩是对一个人智力水平的粗糙测量，尤其是晶体智力，本节中测量值就是一个人的高考成绩 (同样用 $o$ 来表示)，而隐藏态是一个人的综合智力水平（可以粗糙的看成是 G 因子），而采用的量化方式就是综合认知水平在人群中的稀有度，我们采用均值 100、标准差 15 的高斯分布取近似这个稀有度，并粗糙的定义 IQ 值就是这个稀有度的数值表现，而不是严格的心理学测试得到的结果。

因为对晶体智力的测量，包含着很多教育资源多寡以及勤奋程度强弱的干扰，我们这里统一把 IQ 按照 0.7 的相关系数处理，对应高考测量的局限性，我们把这个关系记作 $g$，也就是 generative 的意思。

$$
o = g(\text{IQ})
$$

<figure>
  <img src="../img/aif/125.png" style="max-height: 500px">
  <figcaption>2007年黑龙江高考，等价 IQ 与 高考成绩的对应曲线 $g$（IQ为 124.5时）</figcaption>
</figure>

上图是根据真实的高考一分一段表绘制的对应曲线，那么 $g$ 函数的生成规则如下（为了示意，一分一段表用 Sigmoid 函数拟合）：

```python
def g(iq, r=0.70):
    """
    2007 黑龙江高考理科生成模型 g(IQ) -> 预期高考分
    z_o 表示在高考排名高出同龄人平均水平多少个标准差
    """
    z_o =  (iq - 100.0) / (r * 15.0)
    # 下面的函数是对2007年黑龙江高考理科的近似一分一段表的拟合
    return 727.51 / (1.0 + np.exp(-0.8358 * (z_o - 0.0621)))
```

## IQ 124.5 对应的高考分？

我们假设一个人智商 124.5，也就是每20人中有一个，大约每个小学班级（45人）有两个。

通过后天努力，在高考成绩上表现出来的稀有度是 135，也就是前1%，也就是每100个人中有一个，大约每两个小学班级有一个，那么这个人在2007年高考能考出多少分呢？ 

那一年黑龙江全省约有 55 万同龄人，前 1% 大约 5,400 人，考虑到约三成分流去了文科或者没有参加高考，落到理科大概是全省第 3,800 名左右，而这个排名在那一年，大约是高考 631 分，也就是哈工大那年在黑龙江的录取分数线。

也就是入学时，每两个小学班级，大约只有一个能最终考到哈工大这一档及以上，两个班级里，另外三个智力同样达到 124.5 门槛的人，但是因为教育资源缺乏或者后天努力不足，而没有在高考兑现。

这只是稀有度的对应关系，也就是打到 631分的概率是最高的，但是实际上，一个智商 124.5 的考生，在高考上有很多随机性，比如临时考场发挥，这里假设考试的时候有标准差为 1.6% 的噪音（也就是高考分数偏差的一个标准差为12分）。

那如果让这个 124.5 智商的考生参加十次考试，预期分 $\mu = g(\text{IQ} = 124.5) = 631.1$ 分，考场噪声 $\sigma = 12$ 分，即 $\mathcal{N}(631.1, 12^2)$，也就是：

$$p(o \mid \text{IQ} = 124.5) = \frac{1}{\sqrt{2\pi}\times 12}\exp\!\left(-\frac{(o - g(\text{IQ} = 124.5))^2}{2 \times 12^2}\right)$$

用 Python 随机模拟 10 次考试，他的成绩可能会是：

| 考分 | 省排名 | 院校 |
| :--- | :--- | :--- |
| **636** | 3,078 | 哈工大 (631)  |
| **648** | 1,761 | 北航 (644) |
| **648** | 1,761 | 北航 (644) |
| **612** | 7,644 | 大连海事 (612) |
| **641** | 2,471 | 同济 (638) |
| **618** | 6,222 | 哈工程 (615) |
| **628** | 4,272 | 北理 (627)  |
| **620** | 5,798 | 中山 (620)  |
| **624** | 4,987 | 华北电力 (623) |
| **629** | 4,107 | 北理 (627)  |

可以看到，同样一个 IQ = 124.5 的考生，仅仅因为 $\pm 12$ 分的正常考场噪声，省排名就会在 第 1,761 名（北师大/北航） 到 第 7,644 名（大连海事） 之间剧烈摇摆。

因为 IQ 是我们的隐藏态，这个分布是我们已知的，也就是 $p(\hat{o}|\text{IQ})$ 是很容易计算的。但是如果知道了高考分去算 IQ 就是算后验，就没那么简单了。

## 高考646分对应的IQ？

如果问题反过来，如果我们知道了高考分数是 646分，怎么去推算一个人的IQ呢？也就是求：

$$p(\text{IQ} \mid \hat{o}=646)$$

根据贝叶斯定理：

$$p(\text{IQ} \mid \hat{o}=646) = \frac{p(\hat{o}=646\mid \text{IQ})\cdot p(\text{IQ})}{p(\hat{o}=646)}$$

也就是，虽然我不知道这个学生的 IQ 具体是多少，但是你给我一个 IQ，我可以给你算算概率：

$$p(\text{IQ} = 125 \mid \hat{o}=646) = \frac{p(\hat{o}=646\mid \text{IQ} = 125)\cdot p(\text{IQ}= 125)}{p(\hat{o}=646)}$$


对于 $p(\hat{o}=646\mid \text{IQ} = 125)$，上面刚刚提到，


$$p(o \mid \text{IQ}) = \frac{1}{\sqrt{2\pi}\times 12}\exp\!\left(-\frac{(o - g(\text{IQ}))^2}{2 \times 12^2}\right)$$


这样的数值很容易算，带入数值，先算 IQ 等于125的，然后再把所有 IQ 对应的值都算出来，挑软柿子先捏着，算出一点是一点。

## 似然曲线

<figure>
  <img src="../img/aif/127.png" style="max-height: 500px">
  <figcaption>2007年黑龙江高考，等价 IQ 与 高考成绩的对应曲线（高考分为 646 分时）</figcaption>
</figure>

如果我们假设学生的 IQ 是 125，他能打到 646分的概率是多少呢？首先，我们通过一分一段表，找到对应的期望分数，直接查上面的曲线125对应的 $g(\text{IQ}=125)$，得到 $634.17$ 分，也就是在 IQ 为 125时，其分数分布为：

$$o \sim \mathcal{N}(634.17,\; 12^2)$$

而依此，那么恰好是 646分的概率为  $p(\hat{o}=646 \mid \text{IQ}=125)$：

$$p(646 \mid 125) = \frac{1}{\sqrt{2\pi}\times 12}\exp\!\left(-\frac{(646 - 634.17)^2}{2 \times 12^2}\right) \approx \mathbf{0.0204}$$

同理，如上图中所示，当蓝色虚线确定的时候，我们求出对每一个 IQ 的概率是很好求的，例如：

$$p(\hat{o}=646 \mid \text{IQ}=123) =  0.0041$$

$$p(\hat{o}=646 \mid \text{IQ}=127) =  0.0332$$ 

$$p(\hat{o}=646 \mid \text{IQ}=129) =  0.0219$$ 

$$p(\hat{o}=646 \mid \text{IQ}=131) =  0.0070$$

如果我们同时求解 $\text{IQ}=100$ 到 $\text{IQ}=150$ 的每一个值，就得到了一个似然曲线，似然也叫做 测量模型 / 观测模型（Measurement / Observation Model），也就是似然的本质就是描述测量过程的，这次的测量结果是什么（峰值位置），测得准不准（峰值宽度），什么区间准，什么区间虚。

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

如第一篇文章所说，似然曲线不是概率分布，所有概率相加并不是 1，假如我们让这些高三学生参加小学三年级数学考试，而得到满分的概率都是接近于1，如下图所示：

<figure>
  <img src="../img/aif/grade-3.png" style="max-height: 350px">
  <figcaption>2007年高考考生去参加小学三年级数学考试， 分数为 100 分时， IQ 的似然可信度</figcaption>
</figure>

总结来说，每一个似然曲线，对应着一次测量（高考）中的每一个测量值（高考分），似然曲线的形状，带来的信息增益，就是一个实验设计的好不好，在某个区间内，测量出来的值准不准。

<figure>
  <img src="../img/aif/likelihood-3d.png" style="max-height: 500px">
  <figcaption>2007年黑龙江高考，等价 IQ 与 高考成绩的似然曲线地形图</figcaption>
</figure>

如果我们把整个区间的所有似然曲线都画出来，就得到了一个3D的似然立体图，z轴的高度就是似然的可信度，下面的这个俯视图更容易看出，不同分数段的峰值宽度是不一样的，也就是测量的精度不同，可以说似然函数就是用来描述某个测量的精准度、灵敏度的，是对一个测量仪器质量优劣的评价。

<figure>
  <img src="../img/aif/likelihood.png" style="max-height: 500px">
  <figcaption>2007年黑龙江高考，等价 IQ 与 高考成绩的似然地形图</figcaption>
</figure>

可以看到对于2007年高考理科全国II卷这个测量仪器或者尺子，在IQ 110左右的还是测的很准的，但是在IQ 140之后就误差变得很大。

## 精度

在统计中，最重要的两个数值就是均值和方差，而精度是方差的倒数：

$$
\gamma = \frac{1}{\sigma^2} = \frac{n}{\sum_i(x_i-\bar{x})^2}
$$

一般精度用 $\pi$ 表示，但是因为策略（policy）接下来会占用 $\pi$ 符号，所以精度就用 $\gamma$ 表示了。

例如，如果一个学生，四次模拟考试的成绩为：640分，620分，638分，658分，四次考试的平均分是：

$$
\bar{x} = \frac{640+620+638+658}{4} = 639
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

虽然没有引入额外的噪音，2007年的高考题也不是一个好的高考卷，该精度高的地方，精度太低，我们假设高考成绩是一个测量 IQ 的尺子，从下图中就可以看到，本来应该起到区分度的区域，精度不高，挤到了一起，对应着上面的 $g'$：


<figure>
  <img src="../img/aif/ruler-2007.png" style="max-height: 500px">
  <figcaption>2007年黑龙江高考，刻度更密集的尺子</figcaption>
</figure>

上面是2007年，下面是我中考那年、2004年的黑龙江高考，从图中可以看到，对于高考想区分的群体，这把尺子看起来要好用很多。

<figure>
  <img src="../img/aif/ruler-2004.png" style="max-height: 500px">
  <figcaption>2004年黑龙江高考，刻度更均匀的尺子</figcaption>
</figure>

但是考试噪音这一项也可以由试卷的质量来决定，以及随着主观阅卷评分而波动，也就是，如果一个智力水平固定的学生群体，可以看到分数是比较集中，还是比较分散。2007年高考题，就因为超纲、出错题[^dong07]以及奇怪的评分标准导致考试的噪音很大，测量波动大。

我们这里假设一个更加极端的情况，命题人像是在会考中一样，简单题目出了100道题，一个题0.5分，中档题，出了30道题，一个题1分，而高难度题目只有一个，分值20分。因为一个题目的难度、知识点存在随机，样本数量少，就会出现大量的波动，让一个学生答10次这样的考卷会出现十个分数，而如果是100道基础题，因为样本大，可以降低随机造成的误差，那么按照这样的假设，2007年高考的似然立体图，可能如下：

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

于是，似然曲线中可信度最高点，就由这个 $\sigma_\text{考试噪音}$决定，$\sigma_\text{考试噪音}$大的时候因为宽度大而高度低。具体怎么理解似然曲线的高度，后面我们通过商业类比来理解。

<figure>
  <img src="../img/aif/likelihood-low-sigma-x.png" style="max-height: 500px">
  <figcaption>2007年高考，如果难度越大，考题数量越多，形成的似然立体图</figcaption>
</figure>

这种情境下，可以看到一个有趣现象，因为考题数量变少，低难度区间的学生，虽然曲线斜率比较高，但是考试噪音增加，导致整体的似然精度下降，从而看到上图中，不同 IQ 区间，似然精度几乎相近，因为宽度差不多，但是高度却差别很大，再一次说明了似然不是概率分布，积分之后不等于 1。

<figure>
  <img src="../img/aif/likelihood-bread.png" style="max-height: 500px">
  <figcaption>形似榴莲千层的似然地形图</figcaption>
</figure>

我们可以在此回顾一下似然曲线是如何画出来的，生成模型知道怎么生产 $p(o \mid \text{IQ} = 124.5)$，也就是很容易做出上图中的每一个饼皮切片，然后我们把大量的这样的小饼皮叠放到一起，观察就是垂直于榴莲千层的方向切了一刀，那么截面的外轮廓就是这个观测值的似然曲线。而且，每一个小饼皮的面积都是一样，成本是一样的。

因为测量值是由隐藏态决定的，所以似然就是我们认为环境处于不同隐藏态的概率打分。在没有观测前，似然立体图包含的信息就是智能体对测量仪器属性的估计。而这个估计是根据你的多年经验，轻易是不会变动的，是一个稳定的状态，类似于大模型训练之后，就不太改变参数，和大模型不一样的是，大脑还会微调似然，同时出现的频率比较高，neurons that fire together wire together，这一部分要到后面讲学习的时候展开。

我们现在看到的例子是单峰，这意味着这类似然，给的是智能体在进行某次观测后（高考），对于一个观测值（高考分数），对隐藏态（智力水平）的期望值推断，以及对这个期望值的把握程度（精度）。

虽然似然也可以有很多峰，贝叶斯定理并不在乎几个峰，但智能体会选择性地避开那些多峰似然的测量方式，认为这种测量效率太低，从而逐步避开这种测量，也就是说，如果高考数学题用英语或者法语考察，就对智力水平的评价失真，从而失去大家对高考信任度，从而更换其他的测量形式（改变策略和行为，例如，在黑暗的房间里开灯），来收集其他的测量值，从而更容易的估算智能体在乎的一个隐藏态。

## 双峰

2007年高考题就出现了这种逆向测量的问题，比如那年的 [物理压轴题出错](./irresponsible.md)，导致更加严谨、反应更快学生反而受到惩罚，也就是说，可能出现你的智力水平越高，反而分数不高的可能。

我们这里假设，那年高考出现了一个更奇葩的情况，判卷机器出错了，数学压轴题和物理压轴题如果做对了，不仅不给分，反而扣分，得多少分就扣多少分，本来打700分的考生，因为50分全对，在650基础上，扣掉了50分，导致只能打600。会发生什么？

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
  <figcaption>2007年高考压轴题倒扣时，等价 IQ 与 高考成绩的似然曲线地形图</figcaption>
</figure>

我们画出全部的似然曲线，也就上面的这个地形图，其实就是在看这张高考卷测量的有多靠谱，对于高考分 500分的学生，一般也不看压轴题，不靠这三个题拿分，所以高考分数仍能算作一个好的测量方式。

看到这个成绩后，学校老师肯定会奇怪，一个人毕竟不能同时有两个 IQ 值，那么如果 615分 这个成绩是平时年组第一的，大概率老师觉得这个学生 IQ 在 135附近，而学生以前成绩的这个信息，就是先验。

## 先验

似然只是一个测量工具的操作手册，是隐藏态的一个代理指标。而我们手里有的测量工具是很多的，不应该依赖一个工具的一次测量，而是珍惜自己拥有的其他测量过的指标。

比如说，平时常常年组第一，几次高考模拟，都能打680分的学生，高考打了600分，并不应该因为一次高考失利，而就此压低了这个学生的学习能力。对于这样的学生，口语中常称为学霸，那么在智能体眼里智力分布可能是高度集中在 130左右，也就是10个班级里能出一个这样的人：

<figure>
  <img src="../img/aif/lord.png" style="max-height: 350px">
  <figcaption>一个熟人学霸的先验曲线</figcaption>
</figure>

但如果另一个高三学生是你在坐火车上遇到的，之前没有任何了解，那么这个人就是高中生人群中的正常一员，那么这个智能体可能对这样一个人的等效 IQ 可能是：

<figure>
  <img src="../img/aif/normal.png" style="max-height: 350px">
  <figcaption>一个陌生高三考生的先验曲线</figcaption>
</figure>

二者对比，我们不仅看到了均值的变化，也有着精度的变化，因为第一个学生是你的同学，你了解的信息多，你对这个信息的精度比较高，而另外一个人因为从来没接触过，你的精度就要低很多。先验就是在你没用一个测量手段前（例如，高考），你对一个隐藏态（智力水平）的估算，似然是你对这个测量手段的使用手册，后验是测量之后、得到测量值，你对一个隐藏态（智力水平）估算的更新。

前面我们讨论似然的目的是为了解决，如果我们知道了高考分数是 646分，怎么去推算一个人的IQ呢？也就是求：

$$p(\text{IQ} \mid \hat{o}=646)$$

根据贝叶斯定理：

$$p(\text{IQ} \mid \hat{o}=646) = \frac{p(\hat{o}=646\mid \text{IQ})\cdot p(\text{IQ})}{p(\hat{o}=646)}$$

现在我们知道了，如果给定一个 IQ，如何求似然 $p(\hat{o}=646\mid \text{IQ})$ 以及 先验 $p(\text{IQ})$，在解分母 $p(\hat{o}=646)$ 之前，我们把分子作为一个整体，研究一番。

## 生成模型

似然和先验相乘，也就是 $p(o \mid \text{IQ})\cdot p(\text{IQ})$ 叫做生成模型，也就是测量值和隐藏态的联合概率分布：

$$
p(o,\, \text{IQ})
$$

之前我们画了似然榴莲千层的每一层的曲线，如果对于每一个薄饼曲线按照先验的权重整体降低高度，就得到了一条新的联合概率曲线，例如：

<figure>
  <img src="../img/aif/gm-both.png" style="max-height: 500px">
  <figcaption>似然地形图按照先验的形状降低权重得到生成模型</figcaption>
</figure>

可以看到左侧的似然榴莲千层，每一层的高度，被背景里的先验给削减，变成了右侧的抹茶千层。左侧的似然地形图原本上峰都是一样高的，而右侧的生成模型里，峰高完全由先验的轮廓所决定。

<figure>
  <img src="../img/aif/gm-both-2.png" style="max-height: 500px">
  <figcaption>似然地形图按照先验的形状降低权重得到生成模型</figcaption>
</figure>

上图是另一个，方差比较大的先验，而且这次的层数更多，看起来更加连续。

<figure>
  <img src="../img/aif/gm-union.png" style="max-height: 500px">
  <figcaption>似然地形图和一个均匀分布得到的生成模型</figcaption>
</figure>

如果先验是一个均匀分布，也就是没有任何额外的信息，完全按照这次测量来，那么得到的就是似然地形图本身。

<figure>
  <img src="../img/aif/gm.png" style="max-height: 500px">
  <figcaption>2007年高考成绩和等效IQ的生成模型</figcaption>
</figure>

生成模型就是一个三维的概率分布图，对于给定的任何一个等效IQ和高考成绩后，生成模型可以告诉你这个点发生的概率多大。

可以看到先验曲线轮廓（隐藏态的边缘分布）是生成模型沿高考分$o$轴方向压扁到 IQ 墙上，而证据（边缘似然）曲线轮廓是生成模型沿IQ方向压扁到高考分$o$墙上。而如果我们沿着一个测量成绩去切我们的抹茶千层，得到的就是后验的曲线轮廓。和似然的榴莲千层类似，生成模型这个抹茶千层，每一层我们都知道怎么制作，但是只有叠出来整个千层，才能横切出我们想要的似然或者后验。

生成模型就是测量之前大脑对这次观测所拥有的全部知识。生成模型包含了测量对象大概率是什么（先验），也知道尺子有多准（似然），还知道看到什么成绩出来之后，智能体有多惊讶。

## 证据与后验

现在我们开始研究贝叶斯定理的分母，也就是 $p(\hat{o}=646)$：

$$p(\text{IQ} \mid \hat{o}=646) = \frac{p(\hat{o}=646\mid \text{IQ})\cdot p(\text{IQ})}{p(\hat{o}=646)}$$

注意到这个值没有随着 IQ 变化，说明当测量值一定时，这是一个常数。

证据，也就是边缘似然，可以通过对所有的 IQ 情景都考虑到加和求解，也就是我想知道打646分学生的总人数，我可以找到智商为130的，算出打646分的人数，再找到131的，再算出打出646分的人数，再找到132的算概率，反正我把所有能找到的 IQ 的都算一个人数，加一起就是所有打出646分的总人数，再除以全部考生，就是概率，也就是说：

$$p(\hat{o}=646) =  \sum_{\text{IQ}} p(\hat{o}=646,\, \text{IQ})$$

用条件概率表示就是：

$$p(\hat{o}=646) =  \sum_{\text{IQ}} p(\hat{o}=646\mid \text{IQ})\,p(\text{IQ})$$

其实就是似然和先验的乘积，也可以认为先验给似然提供了权重，把高度往下压。刚才证据的意思就是这个观测值下找到的总人数，也就是说，人数越多，说明这个事发生的概率越大，也就不奇怪。而如果证据不足，能找到的总人数很少，那么就是很令人惊讶，就是有很高的惊奇度。

而惊奇度是信息学里，可以被严格定义的概念，它的定义也很简单，就是：

$$-\ln{p(o)}$$

虽然这个定义简单，但是它是极为关键的概念，可以说，生命的本质就是最小化上面这个惊奇度。因为惊奇度和证据成反比，所以也可以说，生命的本质就是最大化自己存在的证据。

求出证据之后，就能组装出最后的后验：

$$p(\text{IQ} \mid \hat{o}=646) = \frac{p(\hat{o}=646\mid \text{IQ})\cdot p(\text{IQ})}{p(\hat{o}=646)}$$

后验很好理解，就是测量结果出来之后，对先验的更新，后验也是接下来处理观测数据的新先验。为了感受一下先验、似然还有后验的关系，我们可以用一些常见的场景来体会。

## 先验和似然拔河

<figure>
  <img src="../img/aif/tug-of-war-prior.png" style="max-height: 500px">
  <figcaption>先验精度高，似然精度低，后验更听先验的</figcaption>
</figure>

上面这个图，就是一个朝夕相处的同班学霸，平时都是年组前三，模考都是680分以上，但是高考考了520分，即使高考考的极差，你后验对其智力的评价依旧在 130 左右，测量带来的似然，虽然让其向更低的IQ估计移动，但是很小，所以你可能怪罪其他的因素，但是现在你只有高考成绩这一个信息的时候，这是你能做出的最不损失信息的结论。只不过，你的惊奇度极高，达到了 40 奈特，相当于抛硬币，连续 58 次全正面，理性的大脑只会跳出“考试过程很正常”这个默认假设，去质问背后的生成机制：是不是涂错答题卡了？是不是考场上突发急病？

<figure>
  <img src="../img/aif/tug-of-war-likelihood.png" style="max-height: 500px">
  <figcaption>先验精度低，似然精度高，后验更听似然的</figcaption>
</figure>

上面这个图，就是一个你不太认识的、哈三中尖子班的学生，但你不知道他在班级里的排名，后来聊天，知道这位同学高考也考了520分，因为你本来就不了解这个人，心理没底，这时候你就觉得大概率高考还是靠谱的，是这位同学平时成绩也不高，所以高考分数才低，也就是你后验对其智力的评价接近在似然给出的 119，哈三中尖子班这个信息让你对他的估计高了一点，但是高考在这个区间的测量精度，还是主导了后验的判断。

在高斯分布下，后验均值本质上就是先验均值和似然均值的精度加权平均，谁的精度高，谁的话语权就大。


## 投资与似然高度

我们使用高考成绩的例子，能够让我们更好的理解峰值位置和峰的宽度，但是对于峰值的高度，还是容易让人迷糊的。尤其，似然表示的高度和生成模型表示的高度并不一致。这里就用一个实际的情景，来理解似然和生成模型的高度。如果说前半篇的高考像一把尺子，帮我们看清了贝叶斯的‘测得准不准’（宽度与精度）；那么后半篇的广告投放就像一场押注，用来看清贝叶斯的‘押得中不中’（高度与面积）

现在我们假设有一家科技公司，他们做的软件费一个月要1000元，属于虽然用户总数少，但是单价高，所以推广部门很重要，推广部门根据用户类型分为五个小组，也就是商务组、白领组、潮流组、校园组和极客组，各自调研和针对性的进行广告开发和投放，而投放的渠道有微信、微博、抖音、小红书还有B站，这五个平台。

每一个小组有自己对平台的投放策略，也就是按照多大的比例去分配广告经费，这个多大比例，就是这个小组这么多年来对于大量产品经验总结出来的投放比例数值，这个数值就是似然函数的高度，**似然的高度指的就是对观测值的押注大小**。如果类比博彩市场，就是对一件事情发生的信心有多少，并量化成值得你下多大的注。

<figure>
  <img src="../img/aif/likelihood-budget.png" style="max-height: 500px">
  <figcaption>似然柱状图，并高亮了白领组的投放策略</figcaption>
</figure>

为什么当我们知道了隐藏态去切，得到的曲线是可以生成的，因为这个曲线是各个推广小组多年投放广告经验的总结，大脑里学习的就是这个曲线，这是必须有的业务能力。而且一般来说，公司管理层不会怀疑这个组的业务水平，因为新产品面世，必然面临着不确定性，而这些专业的团队是身经百战的。

<figure>
  <img src="../img/aif/likelihood-budget-douyin.png" style="max-height: 500px">
  <figcaption>似然柱状图，并高亮了抖音平台在各小组中的重视程度</figcaption>
</figure>

而当我知道了平台，横向切似然地形图的时候，我们得到的是对大量靠谱经验的临时观察，也就是我们想知道各个平台在各个小组中的权重。例如，除了极客组，看起来对抖音的重视程度都很高，当把投放比例相加，得到 113%，就是因为大家可以都重视，也可以都不重视，所以不用是 1。

## 投资与生成模型高度

虽然各个小组推广都很厉害，但是新出现一个产品的时候，并不确信目标客户真的就接纳，所以作为管理层需要按比例分配不同群体间的预算。例如，虽然大家对抖音很重视，但是如果新出的产品是一个极客产品，而极客不怎么看抖音，而喜欢看 B 站，那么管理层就不能对抖音给太多的经费，**先验就是针对一个具体产品，给各个推广小组分配的真金白银广告费**。如下图所示，**生成模型的高度就是具体某个小组在某个渠道投放的具体广告费**，也就是下注的大小。

<figure>
  <img src="../img/aif/gm-budget.png" style="max-height: 500px">
  <figcaption>生成模型柱状图，一个面向极客开发的软件</figcaption>
</figure>

上图中，可以看到，先验是如何压制似然的高度的，尤其是抖音这个渠道，本来抖音的似然高度很高，但因为极客这个先验，导致在抖音最后的投资总数不是很高，这个总数就是右侧墙上的高度，就是证据，**证据就是针对一个产品在各个平台投放广告的总金额**，这意味着管理层和各个推广小组综合建议之后，对在哪个平台出现订单的一个整体估计，下注情况，因为画在图像边缘的墙上，所以叫做“边缘”似然。

公司砸的钱越多，说明这个平台产出结果的信心最足、证据最多（结合了先验和似然之后），如果发生在这个平台就不那么让人奇怪。

<figure>
  <img src="../img/aif/gm-bilibili.png" style="max-height: 500px">
  <figcaption>生成模型柱状图，以及订单来自B站的后验</figcaption>
</figure>

刚才提到，这个公司的产品是单价高（一年上万，例如，我的钢铁网），客户量少的，成一单不容易，现在出现了第一单，虽不知道是哪个组投的广告起到的效果，但知道这个订单来自B站，大家并不那么惊讶，和预期差不多，看到了订单来自 B 站，更加坚信了管理层认为软件受到极客群体欢迎的信心，于是就要调整广告的投放比例，也就是改变先验，旧策略是先验，而新的策略叫做后验。**算出后验的目的就是为了下一次给各个推广小组分钱的时候复利更高**。

而最佳的策略，就是把按照上一次给B站43.4万的比例，去分下一个100万的广告经费，也就是说，后验是生成模型在观测值那一行的横切面，再按总投入比例拉长（归一化）到 100 万的结果。而为什么下一次采取后验的比例是最优的？这需要使用经济学的凯利公式[^kelly1956]来解释，而任何的仓位配错都会导致的复利磨损，在所有可能的更新规则里，贝叶斯公式是唯一做到“100% 信息无损”的规则[^zellner1988]。虽然解释这个最优解不是本文的重点，但可以说，一个生命体在自然界求生，跟一笔资金在市场里滚复利，面对的是同一个方程，在有限预算下满仓运转，不爆仓，用最小的信息磨损活到下一轮下注。而串通物理学、经济学、信息学、统计学以及神经科学的就是变分自由能。

## 无处不在的后验推断

为什么要去求解隐藏态？因为隐藏态更好用。隐藏态要比我们观测的数值有着更多的应用场景。可以不说一个人雅思是 7 分，但你说一个人英语是母语水平，那么这个人就可以胜任很多需要英语的工作，可以去美国、英国留学，可以一个人去美国旅游而没有语言障碍。

在推理小说和漫画中，观测值就是破案的线索，似然是常识库，当侦探用似然处理线索、沙盘推演后，会得到一个洞察，这个洞察就是后验。侦探不会轻易更新自己的常识库，比如，氰化钾是剧毒物质。但是，判断凶手是侦探这次的一次临时的数据，可能处理完案件后，就不记得案情细节了。

一般来说，观测值是高维数据，而隐藏态是压缩后的低维数据。智慧即压缩，压缩即寻找隐藏态。观测值是放在一个山坡上的各种各样的小球，而隐藏态就是所有小球都要滑落到的谷底。隐藏态是PCA求出的关键维度，是被找到低维流形。隐藏态是统计意义上的高频信号，是和大量信号同时出现的中间代理商。

无论是感知、学习、规划还是行动，大脑都在无时无刻进行着后验推断，隐藏态可能是当下情景的触发源，也可能是世界运行的物理规律，甚至可以是智能体下一刻要执行的动作。

既然后验推断这么重要，本文能精确算出来，纯粹是因为隐藏态只有 1 个维度（IQ）或 5 个离散格子；而真实世界里，大脑同时面对光照、材质、物体姿态、运动速度等成千上万个连续且耦合的隐藏变量，分母上的积分 $p(o) = \int p(o, s)\,ds$ 会遭遇维度灾难，穷举求和彻底失效，使得精确的后验计算不可行，就必须使用变分自由能来处理。

<!-- ================= Textbooks & Tutorials ================= -->
[^namjoshi2026]: Namjoshi, S. V. (2026). *Fundamentals of Active Inference: Principles, Algorithms, and Applications of the Free Energy Principle for Engineers*. The MIT Press.
[^parr2022]: Parr, T., Pezzulo, G., & Friston, K. J. (2022). *Active Inference: The Free Energy Principle in Mind, Brain, and Behavior*. The MIT Press.
[^smith2022]: Smith, R., Friston, K. J., & Whyte, C. J. (2022). A step-by-step tutorial on active inference and its application to empirical data. *Journal of Mathematical Psychology*, 107, 102632.
[^bogacz2017]: Bogacz, R. (2017). A tutorial on the free-energy framework for modelling perception and learning. *Journal of Mathematical Psychology*, 76, 198–211. https://doi.org/10.1016/j.jmp.2015.11.003
[^buckley2017]: Buckley, C. L., Kim, C. S., McGregor, S., & Seth, A. K. (2017). The free energy principle for action and perception: A mathematical review. *Journal of Mathematical Psychology*, 81, 55–79.
[^gelman2013]: Gelman, A., Carlin, J. B., Stern, H. S., Dunson, D. B., Vehtari, A., & Rubin, D. B. (2013). *Bayesian Data Analysis* (3rd ed.). Chapman and Hall/CRC.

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
[^kelly1956]: Kelly, J. L., Jr. (1956). A new interpretation of information rate. *The Bell System Technical Journal*, 35(4), 917–926. https://doi.org/10.1002/j.1538-7305.1956.tb03809.x
[^zellner1988]: Zellner, A. (1988). Optimal information processing and Bayes's theorem. *The American Statistician*, 42(4), 278–280. https://doi.org/10.1080/00031305.1988.10475585

<!-- ================= Essential External Classics ================= -->
[^friston2005]: Friston, K. (2005). A theory of cortical responses. *Philosophical Transactions of the Royal Society B: Biological Sciences*, 360(1456), 815–836.
[^clark2013]: Clark, A. (2013). Whatever next? Predictive brains, situated agents, and the future of cognitive science. *Behavioral and Brain Sciences*, 36(3), 181–204.
[^dacosta2020]: Da Costa, L., Parr, T., Sajid, N., Veselic, S., Neacsu, V., & Friston, K. (2020). Active inference on discrete state-spaces: A synthesis. *Journal of Mathematical Psychology*, 99, 102447.
[^heins2022pymdp]: Heins, C., Millidge, B., Demekas, D., Klein, B., Friston, K., Couzin, I. D., & Tschantz, A. (2022). `pymdp`: A Python library for active inference in discrete state spaces. *Journal of Open Source Software*, 7(73), 4098.

<!-- ================= 2007年高考 ================= -->

[^zhinan08]: 赵振芳. 3+X ⾼考指南[M], 哈尔滨: 哈尔滨出版社, 2008-01.
[^dong07]: 董新军.对2007年全国高考理综卷Ⅱ最后一道物理题的辨析[J], 中学物理教学参考,2007,(9):27.
