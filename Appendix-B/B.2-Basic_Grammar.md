# B.2 Markdown 基本语法

本节依次介绍各种语法。每一小节先给出源文本，再给出显示效果。不同软件的字体和颜色会有差别。

## B.2.1 标题

在文字前面加 `#` 表示标题。一个 `#` 是一级标题，两个 `#` 是二级标题，依此类推，最多六级。`#` 与文字之间要有一个空格，有些软件允许省略，但省略后在其他软件中可能无法识别。

```markdown
# 一级标题

## 二级标题

### 三级标题

#### 四级标题

##### 五级标题

###### 六级标题
```

效果如下：

![六级标题的显示效果](media/7908557e07e05e954ebe3ab3e7dd31be.png)

一篇文档通常只用一个一级标题，作为全文的标题。标题要逐级使用，不要从二级直接跳到四级。

## B.2.2 段落与换行

段落之间用**空行**分隔。源文本中只换行而不空行，显示时仍然是同一段。

如果要在段落内强制换行，在行尾加两个空格，或者加一个反斜杠 `\`。

```markdown
这是第一段。
这一行仍然属于第一段。

这是第二段。\
这里强制换行。
```

## B.2.3 强调与删除线

* 加粗：文字左右各用两个 `*` 包起来；
* 斜体：文字左右各用一个 `*` 包起来；
* 斜体加粗：文字左右各用三个 `*` 包起来；
* 删除线：文字左右各用两个 `~` 包起来，这是 GFM 的扩展语法。

```markdown
**这是加粗的文字**

*这是斜体的文字*

***这是斜体加粗的文字***

~~这是加删除线的文字~~
```

效果如下：

![加粗、倾斜、斜体加粗与删除线的显示效果](media/8c4a099ca01295d76e516fa6fa5d4e57.png)

`*` 与文字之间不能有空格，`** 文字 **` 不会显示为加粗。

## B.2.4 引用

在文字前加 `>` 表示引用。引用可以嵌套，`>>` 是第二层，`>>>` 是第三层，依此类推。层数没有限制，但层数太多时不便阅读，一般不超过两层。

```markdown
> 这是引用的内容

>> 这是引用的内容

>>>>>>>>>> 这是引用的内容
```

效果如下：

![一层、两层和十层引用的显示效果](media/db03f358262f556f419bb41dc1d25893.png)

## B.2.5 分隔线

单独一行写三个或三个以上的 `-` 或者 `*`，就得到一条分隔线：

```markdown
---

*****
```

效果如下：

---

`---` 与上面的文字之间要空一行。如果紧接在文字下面，那一行文字会变成二级标题。

## B.2.6 图片

语法：

```markdown
![图片说明](图片地址 "图片标题")
```

* 图片说明是对图片内容的文字描述，图片无法显示时会显示这段文字，读屏软件也会朗读它；
* 图片地址可以是网址，也可以是本地文件的路径，路径以当前 Markdown 文件所在的文件夹为起点；
* 图片标题在鼠标移到图片上时显示，可以省略。

示例：

```markdown
![CGCL 的标志](media/224a1d8071a01415579538af84631f4d.jpeg "CGCL")
```

效果如下：

![CGCL 的标志](media/224a1d8071a01415579538af84631f4d.jpeg "CGCL")

在 JupyterLab 中，也可以把图片文件直接拖到正在编辑的 Markdown 单元中，图片会作为附件保存在笔记本里。

## B.2.7 超链接

语法与图片相似，只是前面没有 `!`：

```markdown
[链接文字](链接地址 "链接标题")
```

链接标题可以省略。示例：

```markdown
[Python 官方网站](https://www.python.org/)
```

效果如下：

[Python 官方网站](https://www.python.org/)

Markdown 没有规定链接是否在新页面中打开。需要在新页面中打开时，可以使用 HTML 的 `a` 标签：

```html
<a href="https://www.python.org/" target="_blank" rel="noopener">Python 官方网站</a>
```

## B.2.8 列表

### 无序列表

每一项前面加 `-`、`+` 或 `*`，三者效果相同。符号与内容之间要有一个空格，同一个列表中应当使用同一种符号。

```markdown
- 列表内容
- 列表内容
- 列表内容
```

效果如下：

![无序列表的显示效果](media/f2500316e2d1805fa50b242b09731464.png)

### 有序列表

每一项前面加数字和英文句点，后面同样要有一个空格。

```markdown
1. 列表内容
2. 列表内容
3. 列表内容
```

效果如下：

![有序列表的显示效果](media/c6fd9d71945842c7715fae07e46ddf47.png)

### 列表嵌套

下一级要比上一级缩进，使下一级的符号与上一级的**文字**对齐。上一级是 `- ` 时缩进 2 个空格，上一级是 `1. ` 时缩进 3 个空格。有些软件要求缩进 4 个空格，如果嵌套没有生效，可以改用 4 个空格。

```markdown
- 一级无序列表
  - 二级无序列表
    - 三级无序列表
      - 四级无序列表
        - 五级无序列表
          - 六级无序列表
```

效果如下：

![六级嵌套无序列表的显示效果](media/a6531538237303c36b951289950f1463.png)

有序列表和无序列表可以互相嵌套：

```markdown
- 一级无序列表
  - 二级无序列表
    1. 三级有序列表
       - 四级无序列表
    2. 三级有序列表
       - 五级无序列表
         - 六级无序列表
```

最后两行的文字写的是“五级”和“六级”，按缩进计算，实际是第四级和第五级。

效果如下：

![有序列表与无序列表混合嵌套的显示效果](media/b18bb2ededaee9de871b8d1fb96d6b56.png)

### 任务列表

在无序列表的内容前加 `[ ]` 或 `[x]`，表示未完成和已完成的任务。这是 GFM 的扩展语法，在 GitHub 上会显示为复选框。

```markdown
- [x] 读取数据
- [ ] 处理缺失值
```

## B.2.9 表格

表格是 GFM 的扩展语法。用 `|` 分隔各列，第一行是表头，第二行分隔表头和内容，并决定对齐方式：

* `---` 或 `:---` 表示左对齐；
* `:---:` 表示居中；
* `---:` 表示右对齐。

```markdown
| 城市 | 所在省份 | 平均气温 |
| :--- | :---: | ---: |
| 郑州 | 河南 | 15.6 |
| 武汉 | 湖北 | 17.3 |
```

效果如下：

| 城市 | 所在省份 | 平均气温 |
| :--- | :---: | ---: |
| 郑州 | 河南 | 15.6 |
| 武汉 | 湖北 | 17.3 |

表中的气温是示例数据。第二行的 `-` 有三个就足够，源文本中的各列不需要对齐。表格前面要有空行。单元格中如果含有 `|`，要写成 `\|`。

## B.2.10 代码

### 行内代码

用一对反引号把代码包起来：

```markdown
使用 `import numpy as np` 导入 NumPy。
```

效果如下：

使用 `import numpy as np` 导入 NumPy。

### 代码块

在代码的前一行和后一行各写三个反引号，每一行的反引号单独占一行。开头的反引号后面写上语言的名称，软件就会按照该语言的语法给代码着色：

~~~markdown
```c
#include <stdio.h>

int main(void)
{
    /* 我的第一个 C 程序 */
    printf("Hello, World!\n");
    return 0;
}
```
~~~

效果如下：

```c
#include <stdio.h>

int main(void)
{
    /* 我的第一个 C 程序 */
    printf("Hello, World!\n");
    return 0;
}
```

也可以用三个 `~` 代替三个反引号。如果代码本身含有三个反引号，外层就使用 `~`，上面的示例就是这样写的。

常用的语言名称有 `python`、`bash`、`sql`、`json`、`html` 和 `text`，其中 `text` 表示不着色的普通文本。

## B.2.11 数学公式

Jupyter、GitHub 和很多博客平台支持用 LaTeX 语法书写数学公式。

* **行内公式**与文字混排，写在一对 `$` 之间，例如 `$E=mc^2$`；
* **独立公式**单独占一行，写在一对 `$$` 之间。

```markdown
$$
\int_{-\infty}^{+\infty} \mathrm{e}^{-x^2} \, \mathrm{d}x = \sqrt{\pi}
$$
```

效果如下：

$$
\int_{-\infty}^{+\infty}\mathrm{e}^{-x^2}\,\mathrm{d}x=\sqrt{\pi}
$$

不同平台的分隔符不完全相同。例如本书使用的 GitBook 对行内公式也要写成 `$$...$$`。

### 基本写法

表 B.1 列出了常用的结构。上标和下标的内容多于一个字符时，要用花括号括起来。

表 B.1 数学公式的基本写法

| 名称 | 代码 | 效果 |
| --- | --- | --- |
| 上标 | `x^{10}` | $$x^{10}$$ |
| 下标 | `a_{ij}` | $$a_{ij}$$ |
| 分数 | `\frac{a}{b}` | $$\frac{a}{b}$$ |
| 根式 | `\sqrt{x}`、`\sqrt[3]{x}` | $$\sqrt{x}$$、$$\sqrt[3]{x}$$ |
| 求和 | `\sum_{i=1}^{n} x_i` | $$\sum_{i=1}^{n}x_i$$ |
| 连乘 | `\prod_{i=1}^{n} x_i` | $$\prod_{i=1}^{n}x_i$$ |
| 积分 | `\int_a^b f(x) \, \mathrm{d}x` | $$\int_a^b f(x)\,\mathrm{d}x$$ |
| 极限 | `\lim_{x \to 0} f(x)` | $$\lim_{x\to 0}f(x)$$ |
| 向量 | `\vec{a}`、`\mathbf{a}` | $$\vec{a}$$、$$\mathbf{a}$$ |
| 平均值与估计值 | `\overline{x}`、`\hat{y}` | $$\overline{x}$$、$$\hat{y}$$ |
| 自动调整大小的括号 | `\left( \frac{a}{b} \right)` | $$\left(\frac{a}{b}\right)$$ |
| 函数名 | `\sin x`、`\ln x` | $$\sin x$$、$$\ln x$$ |

函数名前要加反斜杠，否则会被当作几个相乘的变量，显示为斜体的 $$sin x$$。

### 多行公式与矩阵

多行公式和矩阵要写在环境中，形式为 `\begin{环境名}` 和 `\end{环境名}`。在环境内，`\\` 表示换行，`&` 表示对齐的位置。

```markdown
$$
\begin{aligned}
(a+b)^2 &= (a+b)(a+b) \\
        &= a^2 + 2ab + b^2
\end{aligned}
$$

$$
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}
$$

$$
|x| = \begin{cases}
x, & x \ge 0 \\
-x, & x < 0
\end{cases}
$$
```

效果如下：

$$
\begin{aligned}
(a+b)^2&=(a+b)(a+b)\\
&=a^2+2ab+b^2
\end{aligned}
$$

$$
\begin{bmatrix}1&2\\3&4\end{bmatrix}
$$

$$
\lvert x\rvert=\begin{cases}x,&x\ge 0\\-x,&x<0\end{cases}
$$

环境分为两类。表 B.2 中的环境本身就是独立公式，在 LaTeX 文档中直接使用，不写在 `$$` 之间；表 B.3 中的环境必须写在独立公式之内。在 Markdown 中优先使用表 B.3 的环境，支持它们的软件更多。

表 B.2 独立使用的环境

| 环境名称 | 说明 |
| --- | --- |
| `equation` | 单行公式，带编号 |
| `align` | 多行公式，在 `&` 处对齐，每行一个编号 |
| `alignat` | 与 `align` 相似，需要用参数指定列数，各列之间不自动加空白 |
| `flalign` | 与 `align` 相似，但第一列靠左，最后一列靠右 |
| `gather` | 多行公式，每行居中，不对齐 |
| `multline` | 把一个长公式拆成多行，第一行靠左，最后一行靠右 |
| `eqnarray` | 旧的多行公式环境，等号两侧的间距不正确，应当用 `align` 代替 |

名称后加 `*` 表示不编号，例如 `align*`。

表 B.3 写在公式之内的环境

| 环境名称 | 说明 |
| --- | --- |
| `aligned` | 与 `align` 相似，整体作为公式的一部分 |
| `alignedat` | 与 `alignat` 相似，同样需要用参数指定列数 |
| `gathered` | 与 `gather` 相似，整体共用一个编号 |
| `split` | 把一个公式拆成多行并对齐，整体共用一个编号 |
| `cases` | 分段函数 |
| `matrix`、`pmatrix`、`bmatrix`、`vmatrix` | 矩阵，依次为无括号、圆括号、方括号、竖线 |

### 常用符号

表 B.4 至表 B.6 列出了常用符号的代码。

表 B.4 希腊字母

| 符号 | 代码 | 符号 | 代码 | 符号 | 代码 |
| --- | --- | --- | --- | --- | --- |
| $$\alpha$$ | `\alpha` | $$\beta$$ | `\beta` | $$\gamma,\Gamma$$ | `\gamma`、`\Gamma` |
| $$\delta,\Delta$$ | `\delta`、`\Delta` | $$\epsilon,\varepsilon$$ | `\epsilon`、`\varepsilon` | $$\zeta$$ | `\zeta` |
| $$\eta$$ | `\eta` | $$\theta,\Theta$$ | `\theta`、`\Theta` | $$\vartheta$$ | `\vartheta` |
| $$\iota$$ | `\iota` | $$\kappa$$ | `\kappa` | $$\lambda,\Lambda$$ | `\lambda`、`\Lambda` |
| $$\mu$$ | `\mu` | $$\nu$$ | `\nu` | $$\xi,\Xi$$ | `\xi`、`\Xi` |
| $$\pi,\Pi$$ | `\pi`、`\Pi` | $$\rho$$ | `\rho` | $$\sigma,\Sigma$$ | `\sigma`、`\Sigma` |
| $$\tau$$ | `\tau` | $$\phi,\varphi,\Phi$$ | `\phi`、`\varphi`、`\Phi` | $$\chi$$ | `\chi` |
| $$\psi,\Psi$$ | `\psi`、`\Psi` | $$\omega,\Omega$$ | `\omega`、`\Omega` | | |

把表中代码的首字母大写，得到对应的大写希腊字母，例如 `\gamma` 与 `\Gamma`。大写的 $$\mathrm{A}$$、$$\mathrm{B}$$ 等与拉丁字母形状相同，没有专门的代码。小写的 omicron 也与拉丁字母 $$o$$ 相同，直接写 `o`。

表 B.5 运算符与关系符

| 符号 | 代码 | 符号 | 代码 | 符号 | 代码 |
| --- | --- | --- | --- | --- | --- |
| $$\times$$ | `\times` | $$\div$$ | `\div` | $$\pm$$ | `\pm` |
| $$\cdot$$ | `\cdot` | $$\ast$$ | `\ast` | $$\circ$$ | `\circ` |
| $$\le$$ | `\leq` | $$\ge$$ | `\geq` | $$\ne$$ | `\neq` |
| $$\approx$$ | `\approx` | $$\mid$$ | `\mid` | $$\parallel$$ | `\parallel` |
| $$\in$$ | `\in` | $$\notin$$ | `\notin` | $$\emptyset$$ | `\emptyset` |
| $$\subset$$ | `\subset` | $$\subseteq$$ | `\subseteq` | ⊄ | `\not\subset` |
| $$\cup$$ | `\cup` | $$\cap$$ | `\cap` | $$\bigcup$$ | `\bigcup` |
| $$\bigcap$$ | `\bigcap` | $$\bigvee$$ | `\bigvee` | $$\bigwedge$$ | `\bigwedge` |
| $$\bigoplus$$ | `\bigoplus` | $$\bigotimes$$ | `\bigotimes` | $$\coprod$$ | `\coprod` |
| $$\forall$$ | `\forall` | $$\exists$$ | `\exists` | $$\infty$$ | `\infty` |
| $$\partial$$ | `\partial` | $$\nabla$$ | `\nabla` | $$\iint,\oint$$ | `\iint`、`\oint` |
| $$\because$$ | `\because` | $$\therefore$$ | `\therefore` | $$\angle$$ | `\angle` |
| $$\triangle$$ | `\triangle` | $$\diamondsuit$$ | `\diamondsuit` | $$\heartsuit$$ | `\heartsuit` |
| $$\diamond$$ | `\diamond` | $$\cdots$$ | `\cdots` | $$\ldots$$ | `\ldots` |

表 B.6 箭头与上方的记号

| 符号 | 代码 | 符号 | 代码 | 符号 | 代码 |
| --- | --- | --- | --- | --- | --- |
| $$\uparrow$$ | `\uparrow` | $$\downarrow$$ | `\downarrow` | $$\leftarrow$$ | `\leftarrow` |
| $$\rightarrow$$ | `\rightarrow` | $$\Uparrow$$ | `\Uparrow` | $$\Downarrow$$ | `\Downarrow` |
| $$\Leftarrow$$ | `\Leftarrow` | $$\Rightarrow$$ | `\Rightarrow` | $$\Leftrightarrow$$ | `\Leftrightarrow` |
| $$\longleftarrow$$ | `\longleftarrow` | $$\longrightarrow$$ | `\longrightarrow` | $$\Longleftarrow$$ | `\Longleftarrow` |
| $$\nearrow$$ | `\nearrow` | $$\searrow$$ | `\searrow` | $$\rightleftharpoons$$ | `\rightleftharpoons` |
| $$\nwarrow$$ | `\nwarrow` | $$\swarrow$$ | `\swarrow` | $$\hat{y}$$ | `\hat{y}` |
| $$\check{y}$$ | `\check{y}` | $$\breve{y}$$ | `\breve{y}` | $$\dot{y}$$ | `\dot{y}` |

把 `\leftarrow`、`\rightarrow`、`\leftrightarrow` 等代码的首字母大写，得到双线箭头，例如 `\Rightarrow`；斜向的箭头没有这种写法。更完整的列表见本附录的参考文献。

## B.2.12 转义

如果要显示 `*`、`#`、`_`、`` ` `` 等有特殊含义的字符本身，在前面加一个反斜杠：

```markdown
\*这里不会倾斜\*
```

效果如下：

\*这里不会倾斜\*

行内代码和代码块中的字符都按原样显示，不需要转义。
