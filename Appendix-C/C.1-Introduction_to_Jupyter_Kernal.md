# C.1 Jupyter 内核概述

本书主要使用 JupyterLab 完成数据科学实践。您可能一直把 JupyterLab 当作一个可以夹杂 Markdown 文字的 Python 集成开发环境。实际上，Jupyter 能做的远比这要多：只要安装了相应的内核，它就能运行其他计算机语言的代码。

我们之所以一开始就能在 JupyterLab 里写 Python 3 代码，是因为安装 JupyterLab 时，Python 内核 ipykernel 作为依赖一并装好了。

## C.1.1 界面、服务器与内核

Jupyter 由三部分组成。

- **前端**：浏览器里的 JupyterLab 或 Notebook 页面，负责编辑和显示。VS Code 等编辑器也可以充当前端。
- **服务器**：在终端里执行 `jupyter lab` 后启动的程序，负责读写 `.ipynb` 文件，并启动和管理内核。
- **内核**：一个独立的进程，负责执行代码并返回结果。

前端把单元格中的代码发给内核，内核执行后把输出送回来。双方按照公开的 Jupyter 消息协议通信，底层使用 ZeroMQ。任何程序只要实现了这个协议，就可以成为 Jupyter 的内核，与它用什么语言编写无关。

由此可以解释使用中常见的几个现象。

- 每个笔记本默认对应一个内核进程，不同笔记本中的变量互不影响。
- 变量保存在内核进程里，而不在 `.ipynb` 文件里。文件里只有代码、文字和上一次的输出，所以重新打开笔记本后，要重新运行单元格才能使用其中的变量。
- 关掉浏览器页面，内核并不会停止；重启内核，所有变量都会丢失。
- 单元格左侧的编号由内核给出，表示执行的先后顺序，与单元格在页面上的位置无关。

## C.1.2 常用的内核

表 C.1 列出了一些常用的内核。除特别说明外，使用某种语言的内核之前，要先在机器上装好这种语言本身。

表 C.1 常用的 Jupyter 内核

| 语言 | 内核 | 说明 |
|---|---|---|
| Python | [ipykernel](https://github.com/ipython/ipykernel) | 默认内核，随 JupyterLab 安装 |
| Python | [xeus-python](https://github.com/jupyter-xeus/xeus-python) | 用 C++ 实现协议部分的 Python 内核 |
| R | [IRkernel](https://github.com/IRkernel/IRkernel) | 在 R 中安装并注册 |
| Julia | [IJulia](https://github.com/JuliaLang/IJulia.jl) | 在 Julia 的包管理器中安装 |
| Octave | [octave_kernel](https://github.com/Calysto/octave_kernel) | 基于 MetaKernel，见 C.4 |
| MATLAB | [jupyter-matlab-proxy](https://github.com/mathworks/jupyter-matlab-proxy) | MathWorks 官方提供，见 C.3.3 |
| Wolfram 语言 | [WolframLanguageForJupyter](https://github.com/WolframResearch/WolframLanguageForJupyter) | Wolfram 官方提供，见 C.3.2 |
| SAS | [sas_kernel](https://github.com/sassoftware/sas_kernel) | 需要 SAS 9.4 或更高版本 |
| Bash | [bash_kernel](https://github.com/takluyver/bash_kernel) | 在笔记本中运行 Shell 命令 |
| C++ | [xeus-cling](https://github.com/jupyter-xeus/xeus-cling) | 基于 C++ 解释器 cling |
| Rust | [evcxr](https://github.com/evcxr/evcxr) | 同时提供命令行交互环境 |
| Go | [GoNB](https://github.com/janpfeifer/gonb) | 编译后执行单元格 |
| Java | [IJava](https://github.com/SpencerPark/IJava) | 基于 JShell，要求 Java 9 以上的 JDK |
| Kotlin | [kotlin-jupyter](https://github.com/Kotlin/kotlin-jupyter) | Kotlin 官方提供 |
| Scala | [Almond](https://github.com/almond-sh/almond) | 用于 Scala |
| Scala、Spark | [Apache Toree](https://github.com/apache/incubator-toree) | 用于连接 Spark |
| Ruby | [IRuby](https://github.com/SciRuby/iruby) | 以 gem 的形式安装 |
| JavaScript | [IJavascript](https://github.com/n-riesco/ijavascript) | 基于 Node.js |
| SQL | [xeus-sql](https://github.com/jupyter-xeus/xeus-sql) | 直接在单元格中写 SQL |
| 多种语言 | [SoS](https://github.com/vatlab/sos) | 在一个笔记本中混用多个内核 |

内核由各自的社区维护，更新的快慢相差很大。选用之前，请先到项目主页看一看它最近的发布时间，以及它支持的语言版本。Jupyter 社区在[内核列表](https://github.com/jupyter/jupyter/wiki/Jupyter-kernels)中登记了更多的内核，其中有一部分已经停止维护。

如果只是偶尔用到另一种语言，不一定要换内核。Python 内核提供了一些单元格魔法命令，例如 `%%bash` 用 Bash 执行整个单元格，`%%html` 直接显示一段 HTML。
