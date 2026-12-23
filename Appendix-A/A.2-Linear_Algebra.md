# A.2 线性代数

本节的公式用 NumPy 核对。先导入库，并准备几个随机矩阵：

```python
import numpy as np

rng = np.random.default_rng(2)
A = rng.integers(-5, 6, (3, 3)).astype(float)
B = rng.integers(-5, 6, (3, 3)).astype(float)
C = rng.integers(-5, 6, (3, 3)).astype(float)
print(A)
```

```text
[[ 4. -3. -4.]
 [-2. -1.  3.]
 [-1. -4. -2.]]
```

## A.2.1 向量

$$n$$ 个数组成的有序数组称为 $$n$$ 维向量。它可以写成一列，称为列向量；也可以写成一行，称为行向量。本书的向量默认为列向量，其中 $$x_1,x_2,\ldots,x_n$$ 称为向量的分量：

$$
\mathbf{x}=\begin{bmatrix}x_1\\x_2\\\vdots\\x_n\end{bmatrix},\qquad
\mathbf{x}^{\mathrm T}=\begin{bmatrix}x_1&x_2&\cdots&x_n\end{bmatrix}
$$

设 $$\mathbf{x}$$、$$\mathbf{y}$$ 是两个 $$n$$ 维向量，$$\lambda$$ 是一个数。

* **加法与数乘**：对应的分量相加，每个分量乘以 $$\lambda$$。
* **内积**：$$\mathbf{x}\cdot\mathbf{y}=\mathbf{x}^{\mathrm T}\mathbf{y}=\sum\limits_{i=1}^{n}x_iy_i$$。
* **长度**，也叫 2-范数：$$\lVert\mathbf{x}\rVert_2=\sqrt{\mathbf{x}^{\mathrm T}\mathbf{x}}=\sqrt{x_1^2+x_2^2+\cdots+x_n^2}$$。
* **1-范数**：$$\lVert\mathbf{x}\rVert_1=\sum\limits_{i=1}^{n}\lvert x_i\rvert$$。
* **∞-范数**：$$\lVert\mathbf{x}\rVert_\infty=\max\limits_i\lvert x_i\rvert$$。

两个非零向量的夹角 $$\theta$$ 满足

$$
\cos\theta=\frac{\mathbf{x}^{\mathrm T}\mathbf{y}}{\lVert\mathbf{x}\rVert_2\,\lVert\mathbf{y}\rVert_2}
$$

$$\cos\theta$$ 也称为**余弦相似度**，常用来衡量两个样本的相似程度。内积为 0 时，称两个向量**正交**。

```python
p, q = np.array([3, 4]), np.array([4, 3])
print(p @ q)
print(np.linalg.norm(p), np.linalg.norm(p, 1), np.linalg.norm(p, np.inf))
print(p @ q / (np.linalg.norm(p) * np.linalg.norm(q)))
```

```text
24
5.0 7.0 4.0
0.96
```

**线性相关与线性无关** 设有向量 $$\mathbf{a}_1,\mathbf{a}_2,\ldots,\mathbf{a}_m$$。如果存在不全为零的数 $$k_1,k_2,\ldots,k_m$$，使得 $$k_1\mathbf{a}_1+k_2\mathbf{a}_2+\cdots+k_m\mathbf{a}_m=\mathbf{0}$$，就称这组向量线性相关，否则称它们线性无关。

## A.2.2 矩阵

由 $$m\times n$$ 个数 $$a_{ij}$$ 排成的 $$m$$ 行 $$n$$ 列的数表称为 $$m$$ 行 $$n$$ 列的矩阵，简称 $$m\times n$$ 矩阵，记作

$$
\mathbf{A}=\begin{bmatrix}
a_{11}&a_{12}&\cdots&a_{1n}\\
a_{21}&a_{22}&\cdots&a_{2n}\\
\vdots&\vdots&\ddots&\vdots\\
a_{m1}&a_{m2}&\cdots&a_{mn}
\end{bmatrix}
$$

这 $$m\times n$$ 个数称为矩阵 $$\mathbf{A}$$ 的元素，简称为元。数 $$a_{ij}$$ 位于第 $$i$$ 行第 $$j$$ 列，称为矩阵 $$\mathbf{A}$$ 的 $$(i,j)$$ 元。以 $$a_{ij}$$ 为 $$(i,j)$$ 元的矩阵可以记为 $$(a_{ij})$$ 或 $$(a_{ij})_{m\times n}$$，$$m\times n$$ 矩阵 $$\mathbf{A}$$ 也记作 $$\mathbf{A}_{m\times n}$$。

注意数学中的下标从 1 开始，NumPy 的下标从 0 开始，$$a_{ij}$$ 对应 `A[i-1, j-1]`。

行数和列数分别相等的两个矩阵称为**同型矩阵**。常用的特殊矩阵见表 A.3。

表 A.3 特殊矩阵

| 名称 | 定义 | NumPy |
| --- | --- | --- |
| 零矩阵 $$\mathbf{O}$$ | 所有元素为 0 | `np.zeros((m, n))` |
| 方阵 | 行数等于列数 | |
| 单位矩阵 $$\mathbf{E}$$ 或 $$\mathbf{I}$$ | 主对角线上的元素为 1，其余为 0 的方阵 | `np.eye(n)` |
| 对角矩阵 | 主对角线以外的元素为 0 的方阵 | `np.diag([1, 2, 3])` |
| 上三角矩阵 | 主对角线以下的元素为 0 的方阵 | `np.triu(A)` |
| 对称矩阵 | $$\mathbf{A}^{\mathrm T}=\mathbf{A}$$ | |
| 正交矩阵 | $$\mathbf{A}^{\mathrm T}\mathbf{A}=\mathbf{E}$$ | |

## A.2.3 矩阵的运算

### 加法

两个同型矩阵相加，就是把对应的元素相加，$$\mathbf{A}+\mathbf{B}=(a_{ij}+b_{ij})$$。设 $$\mathbf{A}$$、$$\mathbf{B}$$、$$\mathbf{C}$$ 是同型矩阵，加法满足下列运算律：

$$
\mathbf{A}+\mathbf{B}=\mathbf{B}+\mathbf{A}
$$

$$
(\mathbf{A}+\mathbf{B})+\mathbf{C}=\mathbf{A}+(\mathbf{B}+\mathbf{C})
$$

### 数乘

数 $$\lambda$$ 与矩阵 $$\mathbf{A}$$ 相乘，就是用 $$\lambda$$ 乘以每一个元素，$$\lambda\mathbf{A}=(\lambda a_{ij})$$。设 $$\lambda$$、$$\mu$$ 是数，数乘满足下列运算律：

$$
\lambda(\mu\mathbf{A})=\mu(\lambda\mathbf{A})=(\lambda\mu)\mathbf{A}
$$

$$
(\lambda+\mu)\mathbf{A}=\lambda\mathbf{A}+\mu\mathbf{A},\qquad
\lambda(\mathbf{A}+\mathbf{B})=\lambda\mathbf{A}+\lambda\mathbf{B}
$$

矩阵的加法、减法和数乘合称为矩阵的线性运算。

### 乘法

设 $$\mathbf{A}$$ 是 $$m\times s$$ 矩阵，$$\mathbf{B}$$ 是 $$s\times n$$ 矩阵，则 $$\mathbf{C}=\mathbf{A}\mathbf{B}$$ 是 $$m\times n$$ 矩阵，其中

$$
c_{ij}=\sum_{k=1}^{s}a_{ik}b_{kj}
$$

即 $$\mathbf{A}$$ 的第 $$i$$ 行与 $$\mathbf{B}$$ 的第 $$j$$ 列的内积。左边矩阵的列数必须等于右边矩阵的行数。在运算都有意义时，乘法满足：

$$
(\mathbf{A}\mathbf{B})\mathbf{C}=\mathbf{A}(\mathbf{B}\mathbf{C}),\qquad
\lambda(\mathbf{A}\mathbf{B})=(\lambda\mathbf{A})\mathbf{B}=\mathbf{A}(\lambda\mathbf{B})
$$

$$
\mathbf{A}(\mathbf{B}+\mathbf{C})=\mathbf{A}\mathbf{B}+\mathbf{A}\mathbf{C},\qquad
(\mathbf{B}+\mathbf{C})\mathbf{A}=\mathbf{B}\mathbf{A}+\mathbf{C}\mathbf{A}
$$

**矩阵乘法一般不满足交换律**，即 $$\mathbf{A}\mathbf{B}$$ 与 $$\mathbf{B}\mathbf{A}$$ 一般不相等。由 $$\mathbf{A}\mathbf{B}=\mathbf{O}$$ 也不能推出 $$\mathbf{A}=\mathbf{O}$$ 或 $$\mathbf{B}=\mathbf{O}$$。

NumPy 用 `@` 表示矩阵乘法，`*` 是对应元素相乘：

```python
print(np.allclose((A @ B) @ C, A @ (B @ C)))
print(np.allclose(A @ (B + C), A @ B + A @ C))
print(np.allclose(A @ B, B @ A))
```

```text
True
True
False
```

### 转置

把矩阵 $$\mathbf{A}$$ 的行和列互相交换，得到的矩阵称为 $$\mathbf{A}$$ 的**转置矩阵**，记作 $$\mathbf{A}^{\mathrm T}$$。转置满足：

$$
(\mathbf{A}^{\mathrm T})^{\mathrm T}=\mathbf{A},\qquad
(\mathbf{A}+\mathbf{B})^{\mathrm T}=\mathbf{A}^{\mathrm T}+\mathbf{B}^{\mathrm T}
$$

$$
(\lambda\mathbf{A})^{\mathrm T}=\lambda\mathbf{A}^{\mathrm T},\qquad
(\mathbf{A}\mathbf{B})^{\mathrm T}=\mathbf{B}^{\mathrm T}\mathbf{A}^{\mathrm T}
$$

注意最后一式中两个矩阵的次序要交换：

```python
np.allclose((A @ B).T, B.T @ A.T)
```

```text
True
```

## A.2.4 行列式与逆矩阵

### 行列式

每个 $$n$$ 阶方阵 $$\mathbf{A}$$ 对应一个数，称为它的**行列式**，记作 $$\det\mathbf{A}$$ 或 $$\lvert\mathbf{A}\rvert$$。二阶和三阶行列式的计算公式是

$$
\begin{vmatrix}a_{11}&a_{12}\\a_{21}&a_{22}\end{vmatrix}=a_{11}a_{22}-a_{12}a_{21}
$$

$$
\begin{aligned}
\begin{vmatrix}a_{11}&a_{12}&a_{13}\\a_{21}&a_{22}&a_{23}\\a_{31}&a_{32}&a_{33}\end{vmatrix}
={}&a_{11}a_{22}a_{33}+a_{12}a_{23}a_{31}+a_{13}a_{21}a_{32}\\
&-a_{13}a_{22}a_{31}-a_{12}a_{21}a_{33}-a_{11}a_{23}a_{32}
\end{aligned}
$$

高阶行列式可以按第 $$i$$ 行展开：

$$
\det\mathbf{A}=\sum_{j=1}^{n}(-1)^{i+j}a_{ij}M_{ij}
$$

其中 $$M_{ij}$$ 是去掉第 $$i$$ 行和第 $$j$$ 列之后剩下的 $$n-1$$ 阶行列式，称为 $$a_{ij}$$ 的余子式。

设 $$\mathbf{A}$$、$$\mathbf{B}$$ 都是 $$n$$ 阶方阵，行列式有以下性质：

$$
\det\mathbf{A}^{\mathrm T}=\det\mathbf{A},\qquad
\det(\lambda\mathbf{A})=\lambda^n\det\mathbf{A},\qquad
\det(\mathbf{A}\mathbf{B})=\det\mathbf{A}\,\det\mathbf{B}
$$

```python
det = np.linalg.det
by_formula = (A[0, 0] * A[1, 1] * A[2, 2] + A[0, 1] * A[1, 2] * A[2, 0]
              + A[0, 2] * A[1, 0] * A[2, 1] - A[0, 2] * A[1, 1] * A[2, 0]
              - A[0, 1] * A[1, 0] * A[2, 2] - A[0, 0] * A[1, 2] * A[2, 1])
print(np.isclose(det(A), by_formula))
print(np.isclose(det(2 * A), 2**3 * det(A)), np.isclose(det(A @ B), det(A) * det(B)))
```

```text
True
True True
```

### 逆矩阵

设 $$\mathbf{A}$$ 是 $$n$$ 阶方阵。如果存在 $$n$$ 阶方阵 $$\mathbf{B}$$，使得 $$\mathbf{A}\mathbf{B}=\mathbf{B}\mathbf{A}=\mathbf{E}$$，就称 $$\mathbf{A}$$ **可逆**，$$\mathbf{B}$$ 称为 $$\mathbf{A}$$ 的**逆矩阵**，记作 $$\mathbf{A}^{-1}$$。

$$\mathbf{A}$$ 可逆的充分必要条件是 $$\det\mathbf{A}\ne 0$$。二阶可逆矩阵的逆矩阵是

$$
\begin{bmatrix}a&b\\c&d\end{bmatrix}^{-1}=\frac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}
$$

设 $$\mathbf{A}$$、$$\mathbf{B}$$ 是同阶可逆矩阵，$$\lambda\ne 0$$，则

$$
(\mathbf{A}^{-1})^{-1}=\mathbf{A},\qquad
(\lambda\mathbf{A})^{-1}=\frac{1}{\lambda}\mathbf{A}^{-1},\qquad
(\mathbf{A}\mathbf{B})^{-1}=\mathbf{B}^{-1}\mathbf{A}^{-1},\qquad
(\mathbf{A}^{\mathrm T})^{-1}=(\mathbf{A}^{-1})^{\mathrm T}
$$

```python
inv = np.linalg.inv
print(np.allclose(A @ inv(A), np.eye(3)))
print(np.allclose(inv(A @ B), inv(B) @ inv(A)), np.allclose(inv(A.T), inv(A).T))
print(np.linalg.inv(np.array([[1, 2], [3, 4]])))
```

```text
True
True True
[[-2.   1. ]
 [ 1.5 -0.5]]
```

最后一个例子中 $$ad-bc=1\times 4-2\times 3=-2$$，与二阶公式的结果一致。

### 秩与迹

矩阵 $$\mathbf{A}$$ 的列向量组中，线性无关的向量最多有几个，$$\mathbf{A}$$ 的**秩**就是几，记作 $$R(\mathbf{A})$$ 或 $$\mathrm{rank}(\mathbf{A})$$。用行向量组计算，结果相同。$$n$$ 阶方阵可逆的充分必要条件是它的秩等于 $$n$$。

方阵主对角线上的元素之和称为**迹**，记作 $$\mathrm{tr}(\mathbf{A})$$，它满足 $$\mathrm{tr}(\mathbf{A}\mathbf{B})=\mathrm{tr}(\mathbf{B}\mathbf{A})$$。

```python
M = np.array([[1, 2, 3], [2, 4, 6], [1, 0, 1]])
print(np.linalg.matrix_rank(M), np.trace(M))
print(np.isclose(np.trace(A @ B), np.trace(B @ A)))
```

```text
2 6
True
```

矩阵 `M` 的第二行是第一行的 2 倍，而第三行与第一行线性无关，所以秩是 2。

## A.2.5 线性方程组与最小二乘

$$m$$ 个方程、$$n$$ 个未知数的线性方程组可以写成 $$\mathbf{A}\mathbf{x}=\mathbf{b}$$，其中 $$\mathbf{A}$$ 是 $$m\times n$$ 的系数矩阵，$$(\mathbf{A},\mathbf{b})$$ 称为增广矩阵。解的情况由秩决定：

* $$R(\mathbf{A})<R(\mathbf{A},\mathbf{b})$$ 时，方程组无解；
* $$R(\mathbf{A})=R(\mathbf{A},\mathbf{b})=n$$ 时，有唯一解；
* $$R(\mathbf{A})=R(\mathbf{A},\mathbf{b})<n$$ 时，有无穷多解。

$$\mathbf{A}$$ 是可逆方阵时，唯一解为 $$\mathbf{x}=\mathbf{A}^{-1}\mathbf{b}$$。实际计算时应当使用 `np.linalg.solve()`，它不计算逆矩阵，速度更快，误差也更小。

例：解方程组 $$2x+y=5$$，$$x-3y=-1$$。

```python
np.linalg.solve(np.array([[2, 1], [1, -3]]), np.array([5, -1]))
```

```text
array([2., 1.])
```

方程的个数多于未知数的个数时，方程组往往无解。这时可以求使误差平方和 $$\lVert\mathbf{A}\mathbf{x}-\mathbf{b}\rVert_2^2$$ 最小的 $$\mathbf{x}$$，称为**最小二乘解**，它满足正规方程

$$
\mathbf{A}^{\mathrm T}\mathbf{A}\mathbf{x}=\mathbf{A}^{\mathrm T}\mathbf{b}
$$

线性回归就是最小二乘问题。例如用直线 $$y=kx+c$$ 拟合四个点：

```python
px = np.array([0, 1, 2, 3])
py = np.array([1, 3, 4, 8])
design = np.column_stack([px, np.ones(4)])
solution = np.linalg.lstsq(design, py)[0]
normal = np.linalg.solve(design.T @ design, design.T @ py)
print(solution.round(4), np.allclose(solution, normal))
```

```text
[2.2 0.7] True
```

拟合的直线是 $$y=2.2x+0.7$$。

## A.2.6 特征值与矩阵分解

### 特征值与特征向量

设 $$\mathbf{A}$$ 是 $$n$$ 阶方阵。如果数 $$\lambda$$ 和**非零**向量 $$\mathbf{x}$$ 满足

$$
\mathbf{A}\mathbf{x}=\lambda\mathbf{x}
$$

就称 $$\lambda$$ 是 $$\mathbf{A}$$ 的**特征值**，$$\mathbf{x}$$ 是对应于 $$\lambda$$ 的**特征向量**。特征值是特征方程 $$\det(\mathbf{A}-\lambda\mathbf{E})=0$$ 的根。$$n$$ 阶方阵有 $$n$$ 个特征值（重根按重数计算），它们的和等于 $$\mathrm{tr}(\mathbf{A})$$，积等于 $$\det\mathbf{A}$$。

如果 $$\mathbf{A}$$ 有 $$n$$ 个线性无关的特征向量，以它们为列组成矩阵 $$\mathbf{P}$$，则 $$\mathbf{A}$$ 可以**对角化**：

$$
\mathbf{P}^{-1}\mathbf{A}\mathbf{P}=\mathrm{diag}(\lambda_1,\lambda_2,\ldots,\lambda_n)
$$

**实对称矩阵**的特征值都是实数，并且可以取到一组两两正交、长度为 1 的特征向量。这时 $$\mathbf{P}$$ 是正交矩阵 $$\mathbf{Q}$$，$$\mathbf{A}=\mathbf{Q}\mathbf{\Lambda}\mathbf{Q}^{\mathrm T}$$。

例：求 $$\begin{bmatrix}2&1\\1&2\end{bmatrix}$$ 的特征值。特征方程是 $$(2-\lambda)^2-1=0$$，解得 $$\lambda_1=1$$，$$\lambda_2=3$$：

```python
S = np.array([[2, 1], [1, 2]])
values, Q = np.linalg.eigh(S)
print(values)
print(np.allclose(Q @ np.diag(values) @ Q.T, S), np.allclose(Q.T @ Q, np.eye(2)))
print(np.isclose(values.sum(), np.trace(S)), np.isclose(values.prod(), det(S)))
```

```text
[1. 3.]
True True
True True
```

`eigh()` 用于实对称矩阵，特征值从小到大排列；一般的方阵使用 `eig()`。

### 正定矩阵

设 $$\mathbf{A}$$ 是实对称矩阵。如果对任意非零向量 $$\mathbf{x}$$ 都有 $$\mathbf{x}^{\mathrm T}\mathbf{A}\mathbf{x}>0$$，就称 $$\mathbf{A}$$ 是**正定矩阵**；如果都有 $$\mathbf{x}^{\mathrm T}\mathbf{A}\mathbf{x}\ge 0$$，就称为半正定矩阵。实对称矩阵正定的充分必要条件是它的特征值都大于 0。协方差矩阵总是半正定的。

### 奇异值分解

特征值只对方阵有定义。对任意 $$m\times n$$ 实矩阵 $$\mathbf{A}$$，都存在**奇异值分解**（singular value decomposition，SVD）：

$$
\mathbf{A}=\mathbf{U}\mathbf{\Sigma}\mathbf{V}^{\mathrm T}
$$

其中 $$\mathbf{U}$$ 是 $$m$$ 阶正交矩阵，$$\mathbf{V}$$ 是 $$n$$ 阶正交矩阵，$$\mathbf{\Sigma}$$ 是 $$m\times n$$ 矩阵，只有主对角线上的元素可以不为 0，它们非负，从大到小排列，称为**奇异值**。非零奇异值的个数等于 $$\mathbf{A}$$ 的秩，非零奇异值的平方就是 $$\mathbf{A}^{\mathrm T}\mathbf{A}$$ 的非零特征值。

只保留最大的 $$k$$ 个奇异值，得到的矩阵是所有秩不超过 $$k$$ 的矩阵中与 $$\mathbf{A}$$ 最接近的（用差的弗罗贝尼乌斯范数，即各元素平方和的平方根来衡量）。主成分分析、图像压缩和推荐系统都用到了这个性质。

```python
W = np.array([[3., 0.], [4., 5.], [0., 0.]])
U, s, Vt = np.linalg.svd(W, full_matrices=False)
print(s**2)
print(np.allclose(U @ np.diag(s) @ Vt, W))
print(np.linalg.eigvalsh(W.T @ W))
```

```text
[45.  5.]
True
[ 5. 45.]
```

`W` 是 3 行 2 列的矩阵，`full_matrices=False` 使 `U` 只保留前 2 列，去掉重构时用不到的部分，`Vt` 是 $$\mathbf{V}^{\mathrm T}$$。奇异值的平方 45 和 5 正是 $$\mathbf{W}^{\mathrm T}\mathbf{W}$$ 的特征值，只是排列顺序相反。

## A.2.7 矩阵求导

机器学习中经常需要对向量求导。设 $$\mathbf{a}$$ 是常向量，$$\mathbf{A}$$ 是常矩阵，$$\mathbf{x}$$ 是自变量，梯度写成列向量，则

$$
\nabla(\mathbf{a}^{\mathrm T}\mathbf{x})=\mathbf{a},\qquad
\nabla(\mathbf{x}^{\mathrm T}\mathbf{A}\mathbf{x})=(\mathbf{A}+\mathbf{A}^{\mathrm T})\mathbf{x}
$$

$$
\nabla\lVert\mathbf{A}\mathbf{x}-\mathbf{b}\rVert_2^2=2\mathbf{A}^{\mathrm T}(\mathbf{A}\mathbf{x}-\mathbf{b})
$$

令最后一式等于零，就得到 A.2.5 节的正规方程。用数值差分核对后两式：

```python
def gradient(f, x, h=1e-6):
    """用中心差分计算 f 在 x 处的梯度。"""
    return np.array([(f(x + h * e) - f(x - h * e)) / (2 * h) for e in np.eye(len(x))])


x0, b = np.array([1., -2., 0.5]), np.array([1., 2., 3.])
print(np.allclose(gradient(lambda x: x @ A @ x, x0), (A + A.T) @ x0, atol=1e-6))
print(np.allclose(gradient(lambda x: np.sum((A @ x - b)**2), x0),
                  2 * A.T @ (A @ x0 - b), atol=1e-6))
```

```text
True
True
```

## 参考资料

* 同济大学数学系.《工程数学 线性代数》. 第六版. 高等教育出版社, 2014.
* Gilbert Strang. *Introduction to Linear Algebra*. 5th ed. Wellesley-Cambridge Press, 2016.
