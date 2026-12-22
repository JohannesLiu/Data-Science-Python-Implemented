# A.1 微积分

本节用 SymPy 核对公式。先导入库，并定义几个符号。这里假设 $$x$$ 和 $$a$$ 是正数，这样可以避免讨论对数和幂函数的定义域：

```python
import sympy as sp

x, a = sp.symbols('x a', positive=True)
```

## A.1.1 极限与连续

**定义（函数的极限）** 设函数 $$f(x)$$ 在点 $$x_0$$ 的某个去心邻域内有定义，$$A$$ 是一个常数。如果对任意 $$\varepsilon>0$$，总存在 $$\delta>0$$，使得当 $$0<\lvert x-x_0\rvert<\delta$$ 时，都有 $$\lvert f(x)-A\rvert<\varepsilon$$，就称 $$A$$ 是 $$f(x)$$ 当 $$x\to x_0$$ 时的极限，记作

$$
\lim_{x\to x_0}f(x)=A
$$

**定义（连续）** 如果 $$\lim\limits_{x\to x_0}f(x)=f(x_0)$$，就称 $$f(x)$$ 在点 $$x_0$$ 连续。

两个重要极限是

$$
\lim_{x\to 0}\frac{\sin x}{x}=1,\qquad
\lim_{x\to\infty}\left(1+\frac{1}{x}\right)^x=\mathrm{e}
$$

```python
print(sp.limit(sp.sin(x) / x, x, 0))
print(sp.limit((1 + 1 / x)**x, x, sp.oo))
```

```text
1
E
```

当 $$x\to x_0$$ 时，如果 $$f(x)$$ 和 $$g(x)$$ 都趋于 0，或者都趋于无穷大，并且二者在 $$x_0$$ 附近可导，$$g'(x)\ne 0$$，那么当下式等号右边的极限存在或为无穷大时，可以使用**洛必达法则**：

$$
\lim_{x\to x_0}\frac{f(x)}{g(x)}=\lim_{x\to x_0}\frac{f'(x)}{g'(x)}
$$

## A.1.2 导数

**定义（导数）** 设函数 $$y=f(x)$$ 在点 $$x_0$$ 的某个邻域内有定义。自变量在 $$x_0$$ 处产生增量 $$\Delta x$$ 时，函数值的增量是 $$\Delta y=f(x_0+\Delta x)-f(x_0)$$。如果当 $$\Delta x\to 0$$ 时，$$\Delta y$$ 与 $$\Delta x$$ 之比的极限存在，就称 $$f(x)$$ 在 $$x_0$$ 处可导，这个极限称为 $$f(x)$$ 在 $$x_0$$ 处的导数，也叫微商，记作 $$f'(x_0)$$ 或 $$\left.\dfrac{\mathrm{d}y}{\mathrm{d}x}\right|_{x=x_0}$$：

$$
f'(x_0)=\lim_{\Delta x\to 0}\frac{f(x_0+\Delta x)-f(x_0)}{\Delta x}
$$

从几何上看，$$f'(x_0)$$ 是曲线 $$y=f(x)$$ 在点 $$(x_0,f(x_0))$$ 处切线的斜率。函数在一点可导，则在该点一定连续；反过来不成立，例如 $$\lvert x\rvert$$ 在 0 处连续但不可导。

如果 $$f(x)$$ 在区间内每一点都可导，$$f'(x)$$ 就是一个新的函数，称为**导函数**，简称导数。

### 导数公式

表 A.1 常用导数公式

| $$f(x)$$ | $$f'(x)$$ | $$f(x)$$ | $$f'(x)$$ |
| --- | --- | --- | --- |
| $$C$$（常数） | $$0$$ | $$x^a$$ | $$ax^{a-1}$$ |
| $$\mathrm{e}^x$$ | $$\mathrm{e}^x$$ | $$a^x$$（$$a>0$$） | $$a^x\ln a$$ |
| $$\ln x$$ | $$\dfrac{1}{x}$$ | $$\log_a x$$（$$a>0$$，$$a\ne 1$$） | $$\dfrac{1}{x\ln a}$$ |
| $$\sin x$$ | $$\cos x$$ | $$\cos x$$ | $$-\sin x$$ |
| $$\tan x$$ | $$\dfrac{1}{\cos^2x}$$ | $$\cot x$$ | $$-\dfrac{1}{\sin^2x}$$ |
| $$\arcsin x$$ | $$\dfrac{1}{\sqrt{1-x^2}}$$ | $$\arccos x$$ | $$-\dfrac{1}{\sqrt{1-x^2}}$$ |
| $$\arctan x$$ | $$\dfrac{1}{1+x^2}$$ | $$\mathrm{arccot}\,x$$ | $$-\dfrac{1}{1+x^2}$$ |

逐个求导，与表中的结果比较：

```python
derivatives = [
    (x**a, a * x**(a - 1)), (sp.exp(x), sp.exp(x)),
    (a**x, a**x * sp.log(a)), (sp.log(x), 1 / x),
    (sp.log(x, a), 1 / (x * sp.log(a))),
    (sp.sin(x), sp.cos(x)), (sp.cos(x), -sp.sin(x)),
    (sp.tan(x), 1 / sp.cos(x)**2), (sp.cot(x), -1 / sp.sin(x)**2),
    (sp.asin(x), 1 / sp.sqrt(1 - x**2)),
    (sp.acos(x), -1 / sp.sqrt(1 - x**2)),
    (sp.atan(x), 1 / (1 + x**2)), (sp.acot(x), -1 / (1 + x**2))]
all(sp.simplify(sp.diff(f, x) - g) == 0 for f, g in derivatives)
```

```text
True
```

### 求导法则

设 $$u=u(x)$$ 和 $$v=v(x)$$ 都可导，则

$$
(u\pm v)'=u'\pm v',\qquad (uv)'=u'v+uv',\qquad
\left(\frac{u}{v}\right)'=\frac{u'v-uv'}{v^2}\quad(v\ne 0)
$$

复合函数用**链式法则**求导。设 $$y=f(u)$$，$$u=g(x)$$，则

$$
\frac{\mathrm{d}y}{\mathrm{d}x}=\frac{\mathrm{d}y}{\mathrm{d}u}\cdot\frac{\mathrm{d}u}{\mathrm{d}x}=f'(g(x))\,g'(x)
$$

例：求 $$y=\mathrm{e}^{-x^2}$$ 的导数。令 $$u=-x^2$$，则 $$y'=\mathrm{e}^u\cdot(-2x)=-2x\,\mathrm{e}^{-x^2}$$：

```python
sp.diff(sp.exp(-x**2), x)
```

```text
-2*x*exp(-x**2)
```

## A.1.3 导数的应用

### 单调性与极值

设 $$f(x)$$ 在区间内可导。

* 如果 $$f'(x)>0$$，则 $$f(x)$$ 在该区间单调增加；如果 $$f'(x)<0$$，则单调减少。
* 可导函数如果在区间内部的点 $$x_0$$ 取得极值，那么 $$f'(x_0)=0$$，这样的点称为驻点。驻点不一定是极值点，例如 $$x^3$$ 在 0 处。
* 设 $$f'(x_0)=0$$。如果 $$f''(x_0)>0$$，则 $$x_0$$ 是极小值点；如果 $$f''(x_0)<0$$，则 $$x_0$$ 是极大值点。

### 微分中值定理

**定理（拉格朗日中值定理）** 如果 $$f(x)$$ 在 $$[a,b]$$ 上连续，在 $$(a,b)$$ 内可导，则存在 $$\xi\in(a,b)$$，使得

$$
f(b)-f(a)=f'(\xi)(b-a)
$$

### 泰勒公式

如果 $$f(x)$$ 在 $$x_0$$ 附近有 $$n+1$$ 阶导数，则

$$
f(x)=\sum_{k=0}^{n}\frac{f^{(k)}(x_0)}{k!}(x-x_0)^k+\frac{f^{(n+1)}(\xi)}{(n+1)!}(x-x_0)^{n+1}
$$

其中 $$\xi$$ 介于 $$x_0$$ 与 $$x$$ 之间。取 $$x_0=0$$，得到几个常用的展开式：

$$
\mathrm{e}^x=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\cdots
$$

$$
\sin x=x-\frac{x^3}{3!}+\frac{x^5}{5!}-\cdots,\qquad
\cos x=1-\frac{x^2}{2!}+\frac{x^4}{4!}-\cdots
$$

$$
\ln(1+x)=x-\frac{x^2}{2}+\frac{x^3}{3}-\cdots\quad(-1<x\le 1)
$$

前三个展开式对所有实数 $$x$$ 成立。用 SymPy 核对：

```python
for f in [sp.exp(x), sp.sin(x), sp.cos(x), sp.log(1 + x)]:
    print(sp.series(f, x, 0, 6))
```

```text
1 + x + x**2/2 + x**3/6 + x**4/24 + x**5/120 + O(x**6)
x - x**3/6 + x**5/120 + O(x**6)
1 - x**2/2 + x**4/24 + O(x**6)
x - x**2/2 + x**3/3 - x**4/4 + x**5/5 + O(x**6)
```

## A.1.4 积分

### 不定积分

如果 $$F'(x)=f(x)$$，就称 $$F(x)$$ 是 $$f(x)$$ 的一个**原函数**。$$f(x)$$ 的全体原函数称为它的**不定积分**，记作

$$
\int f(x)\,\mathrm{d}x=F(x)+C
$$

其中 $$C$$ 是任意常数。

表 A.2 常用不定积分公式（省略常数 C）

| $$f(x)$$ | $$\int f(x)\,\mathrm{d}x$$ | $$f(x)$$ | $$\int f(x)\,\mathrm{d}x$$ |
| --- | --- | --- | --- |
| $$x^a$$（$$a\ne -1$$） | $$\dfrac{x^{a+1}}{a+1}$$ | $$\dfrac{1}{x}$$ | $$\ln\lvert x\rvert$$ |
| $$\mathrm{e}^x$$ | $$\mathrm{e}^x$$ | $$a^x$$（$$a>0$$，$$a\ne 1$$） | $$\dfrac{a^x}{\ln a}$$ |
| $$\sin x$$ | $$-\cos x$$ | $$\cos x$$ | $$\sin x$$ |
| $$\tan x$$ | $$-\ln\lvert\cos x\rvert$$ | $$\ln x$$ | $$x\ln x-x$$ |
| $$\dfrac{1}{a^2+x^2}$$ | $$\dfrac{1}{a}\arctan\dfrac{x}{a}$$ | $$\dfrac{1}{\sqrt{a^2-x^2}}$$ | $$\arcsin\dfrac{x}{a}$$ |

最后一行的两个公式中 $$a>0$$，后一个公式还要求 $$\lvert x\rvert<a$$。对右边求导，应当得到左边：

```python
integrals = [
    (x**a, x**(a + 1) / (a + 1)), (1 / x, sp.log(x)),
    (sp.exp(x), sp.exp(x)), (a**x, a**x / sp.log(a)),
    (sp.sin(x), -sp.cos(x)), (sp.cos(x), sp.sin(x)),
    (sp.tan(x), -sp.log(sp.cos(x))), (sp.log(x), x * sp.log(x) - x),
    (1 / (a**2 + x**2), sp.atan(x / a) / a),
    (1 / sp.sqrt(a**2 - x**2), sp.asin(x / a))]
all(sp.simplify(sp.diff(F, x) - f) == 0 for f, F in integrals)
```

```text
True
```

计算不定积分的两种基本方法是：

* **换元积分法**：设 $$x=\varphi(t)$$ 单调、可导，则 $$\int f(x)\,\mathrm{d}x=\int f(\varphi(t))\,\varphi'(t)\,\mathrm{d}t$$，积分后再换回 $$x$$；
* **分部积分法**：$$\int u\,\mathrm{d}v=uv-\int v\,\mathrm{d}u$$。

### 定积分

**定义（定积分）** 设 $$f(x)$$ 在 $$[a,b]$$ 上有界。把 $$[a,b]$$ 任意分成 $$n$$ 个小区间，第 $$i$$ 个小区间的长度为 $$\Delta x_i$$，在其中任取一点 $$\xi_i$$，作和式 $$\sum f(\xi_i)\Delta x_i$$。如果当最长的小区间的长度 $$\lambda$$ 趋于 0 时，和式的极限存在，并且与区间的分法和点的取法都无关，就称 $$f(x)$$ 在 $$[a,b]$$ 上**可积**，这个极限称为 $$f(x)$$ 在 $$[a,b]$$ 上的定积分，记作

$$
\int_a^b f(x)\,\mathrm{d}x=\lim_{\lambda\to 0}\sum_{i=1}^{n}f(\xi_i)\,\Delta x_i
$$

其中 $$f(x)$$ 称为被积函数，$$x$$ 称为积分变量，$$[a,b]$$ 称为积分区间。这样定义的积分叫做黎曼积分。当 $$f(x)\ge 0$$ 时，定积分等于曲线 $$y=f(x)$$、$$x$$ 轴与直线 $$x=a$$、$$x=b$$ 围成的面积。在闭区间上连续的函数一定可积。

**定理（牛顿—莱布尼茨公式）** 如果 $$f(x)$$ 在 $$[a,b]$$ 上连续，$$F(x)$$ 是它的一个原函数，则

$$
\int_a^b f(x)\,\mathrm{d}x=F(b)-F(a)
$$

积分区间为无穷区间，或者被积函数在区间内无界时，称为**反常积分**，它定义为定积分的极限。概率论中常用的一个反常积分是

$$
\int_{-\infty}^{+\infty}\mathrm{e}^{-x^2}\,\mathrm{d}x=\sqrt{\pi}
$$

```python
t = sp.symbols('t', real=True)
print(sp.integrate(sp.sin(t), (t, 0, sp.pi)))
print(sp.integrate(sp.exp(-t**2), (t, -sp.oo, sp.oo)))
```

```text
2
sqrt(pi)
```

很多函数的原函数不能用初等函数表示，例如 $$\mathrm{e}^{-x^2}$$。这时可以用 8.3 节的数值积分求近似值。

## A.1.5 多元函数

### 偏导数与梯度

设 $$z=f(x,y)$$。固定 $$y$$，把 $$f$$ 看作 $$x$$ 的函数求导，得到 $$f$$ 对 $$x$$ 的**偏导数**：

$$
\frac{\partial f}{\partial x}=\lim_{\Delta x\to 0}\frac{f(x+\Delta x,y)-f(x,y)}{\Delta x}
$$

对 $$y$$ 的偏导数同理。$$n$$ 元函数 $$f(x_1,\ldots,x_n)$$ 的全体偏导数组成的向量称为**梯度**：

$$
\nabla f=\left(\frac{\partial f}{\partial x_1},\ldots,\frac{\partial f}{\partial x_n}\right)
$$

$$f$$ 可微并且梯度不为零时，梯度的方向是函数值增加最快的方向，梯度的长度是沿这个方向的变化率。机器学习中的梯度下降法沿梯度的反方向更新参数，使损失函数逐步减小：

$$
\mathbf{x}_{k+1}=\mathbf{x}_k-\eta\,\nabla f(\mathbf{x}_k)
$$

其中 $$\eta>0$$ 称为学习率。学习率过大时，损失函数可能不减反增。

如果 $$z=f(u,v)$$，而 $$u$$、$$v$$ 都是 $$x$$ 的函数，则链式法则为

$$
\frac{\mathrm{d}z}{\mathrm{d}x}=\frac{\partial f}{\partial u}\frac{\mathrm{d}u}{\mathrm{d}x}+\frac{\partial f}{\partial v}\frac{\mathrm{d}v}{\mathrm{d}x}
$$

二阶偏导数组成的矩阵称为**黑塞矩阵**（Hessian matrix），第 $$i$$ 行第 $$j$$ 列的元素为 $$\dfrac{\partial^2f}{\partial x_i\partial x_j}$$。二阶偏导数连续时，它是对称矩阵。这时，在梯度为零的点，如果黑塞矩阵正定，该点是极小值点；如果负定，则是极大值点。

例：求 $$f(x,y)=x^2+xy+y^2-3x$$ 的极值。

```python
u, v = sp.symbols('u v', real=True)
f = u**2 + u * v + v**2 - 3 * u
gradient = [sp.diff(f, s) for s in (u, v)]
point = sp.solve(gradient, [u, v])
hessian = sp.hessian(f, (u, v))
print(gradient, point)
print(hessian, hessian.is_positive_definite, f.subs(point))
```

```text
[2*u + v - 3, u + 2*v] {u: 2, v: -1}
Matrix([[2, 1], [1, 2]]) True -3
```

代码中用 `u`、`v` 表示 $$x$$、$$y$$。唯一的驻点是 $$(2,-1)$$，黑塞矩阵正定，所以它是极小值点，极小值为 -3。

### 重积分

二元函数 $$f(x,y)$$ 在平面区域 $$D$$ 上的二重积分记作

$$
\iint\limits_D f(x,y)\,\mathrm{d}\sigma
$$

其中 $$\mathrm{d}\sigma$$ 是面积元素，在直角坐标系中 $$\mathrm{d}\sigma=\mathrm{d}x\,\mathrm{d}y$$，在极坐标系中 $$\mathrm{d}\sigma=r\,\mathrm{d}r\,\mathrm{d}\theta$$。当 $$f(x,y)\ge 0$$ 时，它等于以 $$D$$ 为底、以曲面 $$z=f(x,y)$$ 为顶的曲顶柱体的体积。

如果 $$f$$ 连续，$$D$$ 由 $$a\le x\le b$$ 和 $$\varphi_1(x)\le y\le\varphi_2(x)$$ 确定，可以化为累次积分：

$$
\iint\limits_D f(x,y)\,\mathrm{d}x\,\mathrm{d}y=\int_a^b\mathrm{d}x\int_{\varphi_1(x)}^{\varphi_2(x)}f(x,y)\,\mathrm{d}y
$$

例：$$D$$ 是由 $$y=x$$、$$x=1$$ 和 $$x$$ 轴围成的三角形，计算 $$xy$$ 在 $$D$$ 上的积分。先对 $$y$$ 从 0 到 $$x$$ 积分，再对 $$x$$ 从 0 到 1 积分，结果为 $$\displaystyle\int_0^1\frac{x^3}{2}\,\mathrm{d}x=\frac18$$：

```python
sp.integrate(u * v, (v, 0, u), (u, 0, 1))
```

```text
1/8
```

积分的概念还可以推广。勒贝格积分用测度代替区间的长度，能够处理更多的函数，是现代概率论的基础；曲线积分和曲面积分则把积分区域推广到曲线和曲面。

## 参考资料

* 同济大学数学系.《高等数学》. 第七版. 高等教育出版社, 2014.
* 刘晓凯.《使用 Python 学习高等数学》：[源代码](https://github.com/JohannesLiu/Learning-Advanced-Mathematics-with-Python)。
