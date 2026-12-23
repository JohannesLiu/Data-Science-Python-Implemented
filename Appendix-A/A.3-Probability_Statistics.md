# A.3 概率统计

本节的公式用 NumPy 和 SciPy 核对。先导入库：

```python
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats
```

## A.3.1 随机事件与概率

一个试验如果可以在相同条件下重复进行，每次的结果不止一种，并且事先不能确定会出现哪一种，就称为**随机试验**。试验的所有可能结果组成的集合称为**样本空间**，记作 $$\Omega$$。由一部分可能结果组成的集合，即样本空间的子集，称为**随机事件**，简称事件。（样本空间为无限集合时，严格的理论只把其中能够定义概率的子集称为事件，本书遇到的子集都满足这个要求。）$$\Omega$$ 是必然事件，空集 $$\varnothing$$ 是不可能事件。

设 $$A$$、$$B$$ 是两个事件。事件之间的运算见表 A.4。

表 A.4 事件的运算

| 记号 | 名称 | 含义 |
| --- | --- | --- |
| $$A\cup B$$ | 和事件 | $$A$$ 与 $$B$$ 至少有一个发生 |
| $$A\cap B$$ 或 $$AB$$ | 积事件 | $$A$$ 与 $$B$$ 都发生 |
| $$A-B$$ | 差事件 | $$A$$ 发生而 $$B$$ 不发生 |
| $$\overline{A}$$ | 对立事件 | $$A$$ 不发生 |
| $$AB=\varnothing$$ | 互不相容 | $$A$$ 与 $$B$$ 不能同时发生 |

**定义（概率）** 设对样本空间 $$\Omega$$ 中的每一个事件 $$A$$，都有一个实数 $$P(A)$$ 与之对应。如果 $$P$$ 满足以下三个条件，就称 $$P(A)$$ 为事件 $$A$$ 的概率：

1. 非负性：$$P(A)\ge 0$$；
2. 规范性：$$P(\Omega)=1$$；
3. 可列可加性：设 $$A_1,A_2,\ldots$$ 两两互不相容，则 $$P(A_1\cup A_2\cup\cdots)=P(A_1)+P(A_2)+\cdots$$。

由定义可以推出：

$$
P(\varnothing)=0,\qquad 0\le P(A)\le 1,\qquad P(\overline{A})=1-P(A)
$$

$$
P(A\cup B)=P(A)+P(B)-P(AB)
$$

如果样本空间只有有限个结果，并且每个结果出现的可能性相同，这样的模型称为**古典概型**，这时 $$P(A)$$ 等于 $$A$$ 包含的结果数除以结果的总数。

## A.3.2 条件概率与贝叶斯公式

**定义（条件概率）** 设 $$A$$、$$B$$ 是两个事件，且 $$P(A)>0$$，称

$$
P(B\mid A)=\frac{P(AB)}{P(A)}
$$

为在事件 $$A$$ 发生的条件下，事件 $$B$$ 发生的条件概率。

一般地，$$P(B\mid A)\ne P(B)$$。条件概率 $$P(\cdot\mid A)$$ 也满足非负性、规范性和可列可加性，所以概率的性质对它同样成立。

由定义得到**乘法公式**：

$$
P(AB)=P(A)\,P(B\mid A)
$$

**定义（独立性）** 如果 $$P(AB)=P(A)P(B)$$，就称事件 $$A$$ 与 $$B$$ 相互独立。当 $$P(A)>0$$ 时，这等价于 $$P(B\mid A)=P(B)$$，即 $$A$$ 是否发生不影响 $$B$$ 的概率。注意，独立与互不相容是两个不同的概念。

**定义（样本空间的划分）** 设 $$B_1,B_2,\ldots,B_n$$ 是一组事件。如果

1. 对任意 $$i\ne j$$，都有 $$B_iB_j=\varnothing$$；
2. $$B_1\cup B_2\cup\cdots\cup B_n=\Omega$$，

就称 $$B_1,B_2,\ldots,B_n$$ 是样本空间 $$\Omega$$ 的一个**划分**，也称为一个**完备事件组**。

**定理（全概率公式）** 设 $$B_1,B_2,\ldots,B_n$$ 是样本空间 $$\Omega$$ 的一个划分，且 $$P(B_i)>0$$（$$i=1,2,\ldots,n$$），则对任一事件 $$A$$，有

$$
P(A)=\sum_{i=1}^{n}P(B_i)\,P(A\mid B_i)
$$

**定理（贝叶斯公式）** 在全概率公式的条件下，如果 $$P(A)>0$$，则

$$
P(B_i\mid A)=\frac{P(AB_i)}{P(A)}=\frac{P(B_i)\,P(A\mid B_i)}{\sum\limits_{j=1}^{n}P(B_j)\,P(A\mid B_j)}
$$

$$P(B_i)$$ 是观察到 $$A$$ 之前对 $$B_i$$ 的判断，称为**先验概率**；$$P(B_i\mid A)$$ 是观察到 $$A$$ 之后修正的判断，称为**后验概率**。

例：某种疾病的患病率为 1%。一种检测方法对患者的检出率为 95%，对健康人的误报率为 5%。某人检测结果为阳性，他患病的概率是多少？

设 $$B$$ 表示患病，$$A$$ 表示检测结果为阳性，则

$$
P(B\mid A)=\frac{0.01\times 0.95}{0.01\times 0.95+0.99\times 0.05}=\frac{0.0095}{0.059}\approx 0.161
$$

用公式计算，再用模拟的方法核对：

```python
prior, hit, false_alarm = 0.01, 0.95, 0.05
posterior = prior * hit / (prior * hit + (1 - prior) * false_alarm)

rng = np.random.default_rng(0)
sick = rng.random(1_000_000) < prior
positive = rng.random(1_000_000) < np.where(sick, hit, false_alarm)
print(round(posterior, 4), round(sick[positive].mean(), 4))
```

```text
0.161 0.1604
```

虽然检测方法比较准确，但阳性者真正患病的概率只有约 16%。原因是患病率很低，健康人中的误报人数远多于患者人数。

## A.3.3 随机变量及其分布

**定义（随机变量）** 设随机试验的样本空间为 $$\Omega$$。如果对每个结果 $$\omega\in\Omega$$，都有一个实数 $$X(\omega)$$ 与之对应，并且对任意实数 $$x$$，$$X\le x$$ 都是一个有概率的事件，就称 $$X$$ 是**随机变量**。随机变量的取值随试验的结果而定，试验之前不能预先知道，但它取各个值或落在各个范围内有确定的概率。

**定义（分布函数）** 设 $$X$$ 是随机变量，函数 $$F(x)=P(X\le x)$$ 称为 $$X$$ 的分布函数。它单调不减，右连续，当 $$x\to-\infty$$ 时趋于 0，当 $$x\to+\infty$$ 时趋于 1，并且 $$P(a<X\le b)=F(b)-F(a)$$。

只取有限个或可列个值的随机变量称为**离散型随机变量**，用分布律 $$P(X=x_k)=p_k$$ 描述，其中 $$p_k\ge 0$$，$$\sum_k p_k=1$$。

如果存在非负函数 $$f(x)$$，使得对任意实数 $$x$$ 有

$$
F(x)=\int_{-\infty}^{x}f(t)\,\mathrm{d}t
$$

就称 $$X$$ 是**连续型随机变量**，$$f(x)$$ 称为 $$X$$ 的**概率密度函数**。它满足

$$
\int_{-\infty}^{+\infty}f(x)\,\mathrm{d}x=1,\qquad P(a<X\le b)=\int_a^b f(x)\,\mathrm{d}x
$$

概率密度的值本身不是概率，可以大于 1。连续型随机变量取任何一个指定值的概率都是 0。

### 常见分布

表 A.5 常见分布

| 分布 | 分布律或概率密度 | 期望 | 方差 |
| --- | --- | --- | --- |
| 两点分布 $$B(1,p)$$ | $$P(X=k)=p^k(1-p)^{1-k}$$，$$k=0,1$$ | $$p$$ | $$p(1-p)$$ |
| 二项分布 $$B(n,p)$$ | $$P(X=k)=\dbinom{n}{k}p^k(1-p)^{n-k}$$，$$k=0,1,\ldots,n$$ | $$np$$ | $$np(1-p)$$ |
| 泊松分布 $$P(\lambda)$$ | $$P(X=k)=\dfrac{\lambda^k}{k!}\mathrm{e}^{-\lambda}$$，$$k=0,1,2,\ldots$$ | $$\lambda$$ | $$\lambda$$ |
| 几何分布 $$G(p)$$ | $$P(X=k)=(1-p)^{k-1}p$$，$$k=1,2,\ldots$$ | $$\dfrac{1}{p}$$ | $$\dfrac{1-p}{p^2}$$ |
| 均匀分布 $$U(a,b)$$ | $$f(x)=\dfrac{1}{b-a}$$，$$a<x<b$$ | $$\dfrac{a+b}{2}$$ | $$\dfrac{(b-a)^2}{12}$$ |
| 指数分布 $$E(\lambda)$$ | $$f(x)=\lambda\mathrm{e}^{-\lambda x}$$，$$x>0$$ | $$\dfrac{1}{\lambda}$$ | $$\dfrac{1}{\lambda^2}$$ |
| 正态分布 $$N(\mu,\sigma^2)$$ | $$f(x)=\dfrac{1}{\sqrt{2\pi}\,\sigma}\mathrm{e}^{-\frac{(x-\mu)^2}{2\sigma^2}}$$ | $$\mu$$ | $$\sigma^2$$ |

表中的参数应当满足：$$0<p<1$$，$$\lambda>0$$，$$a<b$$，$$\sigma>0$$，$$n$$ 为正整数。概率密度在表中所列范围之外为 0。取一组参数，把 SciPy 给出的期望和方差与表中的公式比较：

```python
n, p, lam, a, b, mu, sigma = 10, 0.3, 2.5, 1, 4, 5, 2
table = {
    'bernoulli': (stats.bernoulli(p), p, p * (1 - p)),
    'binom': (stats.binom(n, p), n * p, n * p * (1 - p)),
    'poisson': (stats.poisson(lam), lam, lam),
    'geom': (stats.geom(p), 1 / p, (1 - p) / p**2),
    'uniform': (stats.uniform(a, b - a), (a + b) / 2, (b - a)**2 / 12),
    'expon': (stats.expon(scale=1 / lam), 1 / lam, 1 / lam**2),
    'norm': (stats.norm(mu, sigma), mu, sigma**2)}
for key, (dist, mean, var) in table.items():
    print(key, np.isclose(dist.mean(), mean), np.isclose(dist.var(), var))
```

```text
bernoulli True True
binom True True
poisson True True
geom True True
uniform True True
expon True True
norm True True
```

SciPy 的参数与教材的写法有几处不同：`uniform` 的两个参数是起点和区间长度，`expon` 的 `scale` 是 $$1/\lambda$$，`norm` 的第二个参数是标准差 $$\sigma$$，不是方差。

设 $$X\sim N(\mu,\sigma^2)$$，则 $$Z=\dfrac{X-\mu}{\sigma}\sim N(0,1)$$，这个变换称为**标准化**。$$X$$ 落在 $$\mu$$ 两侧 1 倍、2 倍、3 倍标准差以内的概率约为 68.27%、95.45%、99.73%：

```python
k = np.array([1, 2, 3])
print((stats.norm.cdf(k) - stats.norm.cdf(-k)).round(4))
```

```text
[0.6827 0.9545 0.9973]
```

## A.3.4 期望、方差与协方差

**数学期望**是随机变量以概率为权的平均值。设求和或积分绝对收敛，离散型和连续型随机变量的期望分别是

$$
E(X)=\sum_k x_kp_k,\qquad
E(X)=\int_{-\infty}^{+\infty}xf(x)\,\mathrm{d}x
$$

**方差**衡量随机变量偏离期望的程度，它的算术平方根 $$\sigma(X)=\sqrt{D(X)}$$ 称为**标准差**：

$$
D(X)=E\left[(X-E(X))^2\right]=E(X^2)-[E(X)]^2
$$

**协方差**反映两个随机变量共同变化的方向，它的大小与变量的单位有关。两个变量的方差都不为 0 时，把协方差除以各自的标准差，得到**相关系数**，它没有单位，用来衡量线性关系的强弱：

$$
\mathrm{Cov}(X,Y)=E\left[(X-E(X))(Y-E(Y))\right]=E(XY)-E(X)E(Y)
$$

$$
\rho_{XY}=\frac{\mathrm{Cov}(X,Y)}{\sqrt{D(X)}\sqrt{D(Y)}},\qquad -1\le\rho_{XY}\le 1
$$

设 $$a$$、$$b$$、$$c$$ 是常数，常用性质如下：

$$
E(aX+bY+c)=aE(X)+bE(Y)+c,\qquad D(aX+b)=a^2D(X)
$$

$$
D(X\pm Y)=D(X)+D(Y)\pm 2\,\mathrm{Cov}(X,Y)
$$

当 $$X$$ 与 $$Y$$ 相互独立时，$$E(XY)=E(X)E(Y)$$，$$\mathrm{Cov}(X,Y)=0$$，$$D(X\pm Y)=D(X)+D(Y)$$。反过来，$$\rho_{XY}=0$$ 只说明没有线性关系，不能说明相互独立。例如 $$X\sim N(0,1)$$ 时，$$X$$ 与 $$X^2$$ 的相关系数为 0，但 $$X^2$$ 完全由 $$X$$ 决定：

```python
rng = np.random.default_rng(0)
x = rng.standard_normal(1_000_000)
print(round(abs(np.corrcoef(x, x**2)[0, 1]), 2))
```

```text
0.0
```

## A.3.5 大数定律与中心极限定理

设 $$X_1,X_2,\ldots$$ 相互独立，服从同一分布，期望为 $$\mu$$，方差为 $$\sigma^2$$（$$\sigma>0$$），前 $$n$$ 个的平均值为 $$\overline{X}_n=\frac{1}{n}\sum\limits_{i=1}^{n}X_i$$。

**定理（大数定律）** 对任意 $$\varepsilon>0$$，有

$$
\lim_{n\to\infty}P\left(\lvert\overline{X}_n-\mu\rvert<\varepsilon\right)=1
$$

样本足够多时，样本平均值接近期望。这是用平均值估计期望、用频率估计概率的依据。

**定理（中心极限定理）** 当 $$n\to\infty$$ 时，$$\dfrac{\overline{X}_n-\mu}{\sigma/\sqrt{n}}$$ 的分布趋于标准正态分布 $$N(0,1)$$。

也就是说，不论 $$X_i$$ 服从什么分布，只要 $$n$$ 足够大，$$\overline{X}_n$$ 就近似服从 $$N(\mu,\sigma^2/n)$$。下面从指数分布中每次抽取 50 个数求平均，重复 10000 次。指数分布本身很不对称，但平均值的直方图已经接近正态分布：

```python
rng = np.random.default_rng(0)
means = rng.exponential(1, (10_000, 50)).mean(axis=1)
grid = np.linspace(0.4, 1.7, 200)

fig, ax = plt.subplots(figsize=(6, 4))
ax.hist(means, bins=50, density=True, alpha=0.5, label='sample means')
ax.plot(grid, stats.norm.pdf(grid, 1, 1 / np.sqrt(50)), label='N(1, 1/50)')
ax.set_xlabel('mean of 50 samples')
ax.set_ylabel('density')
ax.legend();
```

![50 个指数分布随机数的平均值的直方图与正态分布的概率密度](../media/generated/A.3-central_limit.png)

## A.3.6 数理统计基础

### 样本与统计量

研究对象的全体称为**总体**，从总体中抽取的一部分称为**样本**，样本中个体的数目 $$n$$ 称为样本容量。设 $$X_1,X_2,\ldots,X_n$$ 是来自总体的样本，它们相互独立，并且与总体同分布。最常用的统计量是样本均值和样本方差：

$$
\overline{X}=\frac{1}{n}\sum_{i=1}^{n}X_i,\qquad
S^2=\frac{1}{n-1}\sum_{i=1}^{n}(X_i-\overline{X})^2
$$

设总体的期望为 $$\mu$$，方差为 $$\sigma^2$$，则

$$
E(\overline{X})=\mu,\qquad D(\overline{X})=\frac{\sigma^2}{n},\qquad E(S^2)=\sigma^2
$$

样本方差的分母是 $$n-1$$ 而不是 $$n$$，这样它的期望才恰好等于总体方差，称为 $$\sigma^2$$ 的**无偏估计**。NumPy 默认以 $$n$$ 为分母，需要用 `ddof=1` 改为 $$n-1$$；Pandas 默认以 $$n-1$$ 为分母。

```python
rng = np.random.default_rng(0)
samples = rng.normal(0, 2, (100_000, 5))
print(round(samples.var(axis=1).mean(), 2), round(samples.var(axis=1, ddof=1).mean(), 2))
```

```text
3.21 4.01
```

总体方差是 4，每个样本有 5 个数。分母为 $$n$$ 的估计平均只有 $$4\times\frac{4}{5}=3.2$$，分母为 $$n-1$$ 的估计平均为 4。

### 参数估计

**最大似然估计** 设总体的概率密度（或分布律）为 $$f(x;\theta)$$，$$\theta$$ 是未知参数。把样本值 $$x_1,x_2,\ldots,x_n$$ 代入，得到似然函数

$$
L(\theta)=\prod_{i=1}^{n}f(x_i;\theta)
$$

使 $$L(\theta)$$ 最大的 $$\hat\theta$$ 称为 $$\theta$$ 的最大似然估计。计算时通常求 $$\ln L(\theta)$$ 的最大值点，二者相同。例如，正态分布 $$N(\mu,\sigma^2)$$ 的最大似然估计是

$$
\hat\mu=\overline{x},\qquad \hat\sigma^2=\frac{1}{n}\sum_{i=1}^{n}(x_i-\overline{x})^2
$$

**置信区间** 估计值与真实值之间总有误差，置信区间给出参数的一个范围。总体服从正态分布，$$\sigma$$ 未知时，$$\mu$$ 的置信水平为 $$1-\alpha$$ 的置信区间是

$$
\left(\overline{X}-t_{\alpha/2}(n-1)\frac{S}{\sqrt{n}},\ \overline{X}+t_{\alpha/2}(n-1)\frac{S}{\sqrt{n}}\right)
$$

其中 $$t_{\alpha/2}(n-1)$$ 是自由度为 $$n-1$$ 的 $$t$$ 分布的上 $$\alpha/2$$ 分位点。置信水平 95% 的含义是：反复抽样，每次都按这个公式计算一个区间，其中约有 95% 的区间包含真实的 $$\mu$$。

### 假设检验

假设检验用样本判断关于总体的某个假设是否成立，步骤如下：

1. 提出原假设 $$H_0$$ 和备择假设 $$H_1$$；
2. 选定显著性水平 $$\alpha$$，常取 0.05 或 0.01；
3. 用样本计算检验统计量和 **p 值**。p 值是在 $$H_0$$ 成立时，检验统计量取得现有的值，或者取得更不利于 $$H_0$$ 的值的概率；
4. p 值小于 $$\alpha$$ 时拒绝 $$H_0$$，否则不能拒绝 $$H_0$$。

检验可能犯两类错误：$$H_0$$ 成立却被拒绝，称为第一类错误，概率不超过 $$\alpha$$；$$H_0$$ 不成立却没有被拒绝，称为第二类错误。不能拒绝 $$H_0$$ 只表示证据不足，并不证明 $$H_0$$ 成立。p 值也不是“$$H_0$$ 成立的概率”。

例：一台机器生产的零件标准长度为 10 毫米。抽取 8 个零件，测得长度如下，判断平均长度是否偏离标准（$$\alpha=0.05$$）。

原假设是 $$\mu=10$$，使用 $$t$$ 检验，统计量为 $$t=\dfrac{\overline{x}-10}{s/\sqrt{n}}$$：

```python
length = np.array([10.1, 9.9, 10.3, 10.2, 10.0, 10.4, 10.1, 10.2])
n = len(length)
mean, s = length.mean(), length.std(ddof=1)
t = (mean - 10) / (s / np.sqrt(n))
p_value = 2 * stats.t.sf(abs(t), n - 1)
half = stats.t.isf(0.025, n - 1) * s / np.sqrt(n)
print(round(t, 3), round(p_value, 4))
print(round(mean - half, 3), round(mean + half, 3))

result = stats.ttest_1samp(length, 10)
print(np.isclose(result.statistic, t), np.isclose(result.pvalue, p_value))
```

```text
2.646 0.0331
10.016 10.284
True True
```

p 值小于 0.05，所以在 0.05 的显著性水平下拒绝原假设，样本提供了平均长度偏离标准的证据。95% 置信区间不包含 10，两种方法的结论一致。

## 参考资料

* 盛骤, 谢式千, 潘承毅.《概率论与数理统计》. 第四版. 高等教育出版社, 2008.
* Larry Wasserman. *All of Statistics: A Concise Course in Statistical Inference*. Springer, 2004.
