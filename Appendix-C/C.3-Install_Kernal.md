# C.3 安装 Jupyter 内核

不同内核的安装方式不尽相同，但步骤大体一致：先装好语言本身，再装内核程序，最后向 Jupyter 注册。本节选取三种典型的情况：另一套 Python 环境、Wolfram 语言和 MATLAB。安装完成后，都可以用 `jupyter kernelspec list` 确认结果。

## C.3.1 为另一套 Python 环境安装内核

不同的项目常常需要不同版本的 Python 或软件包，这时应当为每个项目建立单独的环境，再把各个环境注册为内核。JupyterLab 只需要安装一次，不必装进每个环境。

以 conda 为例，下面的命令建立一个使用 Python 3.12 的环境，并把它注册为内核：

```bash
conda create -n py312 python=3.12 ipykernel
conda activate py312
python -m ipykernel install --user --name py312 --display-name "Python 3.12"
```

使用 `venv` 建立的环境，做法相同（在 Windows 的命令提示符中，激活环境的命令是 `myenv\Scripts\activate`；在 PowerShell 中是 `.\myenv\Scripts\Activate.ps1`）：

```bash
python -m venv myenv
source myenv/bin/activate
python -m pip install ipykernel
python -m ipykernel install --user --name myenv --display-name "Python (myenv)"
```

其中：

- `ipykernel` 必须装在目标环境里，最后一条命令也必须用目标环境中的 `python` 执行。注册时写进 `kernel.json` 的，就是执行这条命令的解释器。
- `--name` 是内核的名称。重名时会直接覆盖原有的内核，所以每个环境要用不同的名称。
- `--display-name` 是界面上显示的名称，可以包含空格和中文。
- `--user` 表示注册到当前用户的目录，这样无论 JupyterLab 装在哪个环境里都能找到它。

刷新 JupyterLab 后，启动页上就会多出一个名为 Python 3.12 的图标。

本书第一版在这里介绍的是 Python 2 内核。Python 2 已于 2020 年 1 月 1 日停止维护，现行版本的 ipykernel 也不再支持它，新的项目不应再使用。

## C.3.2 安装 Wolfram 语言内核

Wolfram 语言是 Mathematica 使用的语言。Wolfram 公司提供了官方的内核 [WolframLanguageForJupyter](https://github.com/WolframResearch/WolframLanguageForJupyter)。安装之前，机器上要有可用的 Wolfram Engine，安装 Mathematica 或 Wolfram Desktop 时会包含它。同时建议安装命令行工具 `wolframscript`。

首先用 Git 取得代码，Git 的用法见附录 D：

```bash
git clone https://github.com/WolframResearch/WolframLanguageForJupyter.git
cd WolframLanguageForJupyter
```

然后执行其中的配置脚本。在 Linux 和 macOS 上：

```bash
./configure-jupyter.wls add
```

在 Windows 的 PowerShell 中：

```powershell
.\configure-jupyter.wls add
```

以后如果 Wolfram Engine 的安装位置变了，要重新执行一次这条命令。执行 `./configure-jupyter.wls help` 可以查看其他选项。

如果没有 Mathematica，可以考虑 Mathics，它是一个与 Wolfram 语言兼容的开源实现。mmatera 编写的 [iwolfram](https://github.com/mmatera/iwolfram) 内核同时支持 Mathematica 和 Mathics，它基于下一节介绍的 MetaKernel。作者说明这个项目仍处于概念验证阶段。安装时需要先下载代码：

```bash
git clone https://github.com/mmatera/iwolfram.git
cd iwolfram
pip install -e .
```

## C.3.3 安装 MATLAB 内核

MathWorks 提供了官方的 [jupyter-matlab-proxy](https://github.com/mathworks/jupyter-matlab-proxy)。它要求 MATLAB R2020b 或更高版本，并且 `matlab` 命令位于系统的 `PATH` 中。可以先在终端里检查（Windows 上使用 `where matlab`）：

```bash
which matlab
```

然后在 JupyterLab 所在的环境中执行：

```bash
python -m pip install jupyter-matlab-proxy
install-matlab-kernelspec
```

在 Linux 上，建议再安装虚拟显示程序 Xvfb，绘图等图形功能需要它，例如在 Ubuntu 上执行 `sudo apt install xvfb`。

这个软件包本身不包含 MATLAB。要执行代码，仍需另外安装 MATLAB 并取得许可。

本书第一版介绍的是社区编写的 [matlab_kernel](https://github.com/Calysto/matlab_kernel)。它通过 MATLAB Engine API for Python 调用 MATLAB，因此分两步安装：

```bash
python -m pip install matlabengine
python -m pip install matlab_kernel
```

`matlabengine` 的版本必须与本机的 MATLAB 对应。例如，26.2.5 版对应 R2026b。不指定版本时安装的是最新版，如果您的 MATLAB 不是最新版本，要写成 `matlabengine==版本号`，具体的版本号可以在它的 [PyPI 页面](https://pypi.org/project/matlabengine/)上查到。旧教程中进入 MATLAB 安装目录执行 `python setup.py install` 的做法已经过时。

`matlab_kernel` 的最新版本发布于 2022 年。如果没有特别的理由，建议使用官方的内核。

## C.3.4 其他语言

R 和 Julia 的内核在各自的语言环境中安装。R 的做法是在 R 的命令行中执行：

```r
install.packages('IRkernel')
IRkernel::installspec()
```

Julia 的做法是启动 `julia`，按 `]` 键进入包管理模式，然后输入：

```text
add IJulia
```

这两种方式都会向 Jupyter 注册内核。如果提示找不到 `jupyter` 命令，请先激活 JupyterLab 所在的环境，再从同一个终端启动 R 或 Julia。
