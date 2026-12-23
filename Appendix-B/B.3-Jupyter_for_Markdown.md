# B.3 使用 JupyterLab 运行 Markdown 格式的源码

Jupyter 笔记本默认保存为 `.ipynb` 文件。它是 JSON 格式，除了代码和文字，还包含输出结果、运行次数和内嵌的图片。用 Git 管理时，即使只是重新运行了一遍，文件也会有大量改动，很难看出真正修改了什么。

如果把笔记本保存为 Markdown 文件，这个问题就不存在了：文字部分是普通的 Markdown，代码单元是带有语言名称的代码块，不保存输出。本节使用 Jupytext 做到这一点。

第一版介绍的是 notedown 插件。它依赖旧版 Notebook 中的一个模块，从 Notebook 7 开始这个模块已经不存在，所以 notedown 不能在新版的 Notebook 和 JupyterLab 中使用，改用 Jupytext。

## B.3.1 安装

在安装了 JupyterLab 的环境中安装 Jupytext，下面两条命令选一条：

```bash
pip install jupytext
conda install -c conda-forge jupytext
```

安装后重新启动 JupyterLab，不需要修改配置文件。

## B.3.2 打开 Markdown 文件

新建一个文件 `demo.md`，写入以下内容：

    # 求平方和

    下面计算 1 到 10 的平方和。

    ```python
    sum(i**2 for i in range(1, 11))
    ```

在 JupyterLab 左侧的文件浏览器中，用鼠标右键单击该文件，选择以笔记本方式打开（Open With 菜单中的 Notebook 或 Jupytext Notebook）。文字会成为 Markdown 单元，代码块会成为代码单元，可以像普通笔记本一样运行。这个例子的输出是 385。

使用时需要注意：

* 只有写明了语言，并且 Jupyter 支持该语言的代码块才会成为代码单元。不想运行的代码可以去掉语言名称，或者用 `~~~` 代替三个反引号；
* 保存时只保存文字和代码，**关闭之后输出就会丢失**；
* 第一次保存时，Jupytext 会在文件开头加上一段用 `---` 包起来的信息，记录所用的内核和文件格式，不要删除。

## B.3.3 配对笔记本

如果既要保留输出，又要便于用 Git 管理，可以使用**配对笔记本**（paired notebook）：同一个笔记本同时保存为 `.ipynb` 和 `.md` 两个文件。前者保存输出，后者只有文字和代码，把后者提交到 Git 即可。

对单个笔记本，可以在 JupyterLab 的 Jupytext 菜单中选择配对的格式，或者在终端运行：

```bash
jupytext --set-formats ipynb,md demo.ipynb
```

要让一个文件夹中的所有笔记本都自动配对，在该文件夹中新建配置文件 `jupytext.toml`，写入：

```toml
formats = "ipynb,md"
```

此后在 JupyterLab 中保存笔记本时，两个文件会同时更新。如果用其他编辑器修改了 `.md` 文件，在 JupyterLab 中重新载入笔记本，就能看到修改后的内容。

## B.3.4 命令行转换

Jupytext 也可以在终端中转换格式：

```bash
jupytext --to md demo.ipynb        # 笔记本转换为 Markdown 文件
jupytext --to notebook demo.md     # Markdown 文件转换为笔记本，不含输出
jupytext --sync demo.ipynb         # 同步配对的两个文件，以较新的为准
```

加上 `--execute` 参数，可以在转换的同时运行代码，生成带有输出的笔记本：

```bash
jupytext --to notebook --execute demo.md
```

如果只需要把笔记本导出为 Markdown，并且希望包含输出和图片，使用 Jupyter 自带的 nbconvert：

```bash
jupyter nbconvert --to markdown demo.ipynb
```
