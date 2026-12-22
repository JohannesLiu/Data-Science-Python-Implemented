# C.2 Jupyter 内核操作

Jupyter 用 `jupyter kernelspec` 命令管理内核。本节的命令都在终端中执行，不要写进 Python 单元格。如果您使用虚拟环境或 conda 环境，请先激活 JupyterLab 所在的那个环境。

## C.2.1 查看内核

使用 `list` 子命令可以查看当前已安装的内核：

```bash
jupyter kernelspec list
```

输出分为两列，左边是内核的名称，右边是它的安装目录。例如：

```text
Available kernels:
  python3    /home/user/miniconda3/share/jupyter/kernels/python3
  py312      /home/user/.local/share/jupyter/kernels/py312
```

加上 `--json` 选项，会以 JSON 格式输出每个内核的详细信息，便于程序读取。

这里的**名称**供 Jupyter 内部和命令行使用，只能包含英文字母、数字、连字符、句点和下划线。界面上看到的是另一个名字，叫作**显示名称**，它可以是任意文字。

## C.2.2 内核装在哪里

安装一个内核，就是在约定的位置放一个目录，目录名就是内核的名称。Jupyter 按表 C.2 所列的位置寻找内核。

表 C.2 内核目录的位置

| 范围 | Linux | macOS | Windows |
|---|---|---|---|
| 当前用户 | `~/.local/share/jupyter/kernels` | `~/Library/Jupyter/kernels` | `%APPDATA%\jupyter\kernels` |
| 当前环境 | `<环境目录>/share/jupyter/kernels` | 同左 | `<环境目录>\share\jupyter\kernels` |
| 整个系统 | `/usr/local/share/jupyter/kernels`、`/usr/share/jupyter/kernels` | 同左 | `%PROGRAMDATA%\jupyter\kernels` |

执行 `jupyter --paths`，可以看到本机实际使用的全部目录。

## C.2.3 内核描述文件

内核目录中最重要的是 `kernel.json`，它告诉 Jupyter 怎样启动这个内核。Python 内核的 `kernel.json` 大致如下：

```json
{
  "argv": [
    "/home/user/miniconda3/envs/py312/bin/python",
    "-m",
    "ipykernel_launcher",
    "-f",
    "{connection_file}"
  ],
  "display_name": "Python 3.12",
  "language": "python"
}
```

各项的含义如下。

- `argv`：启动内核的命令行。启动时，`{connection_file}` 会替换为连接文件的路径，文件里记录了通信端口和密钥。
- `display_name`：界面上显示的名称。
- `language`：内核所用的语言。打开别人的笔记本时，如果本机没有同名的内核，Jupyter 会选用语言相同的内核。
- `env`：可选，启动内核时要设置的环境变量。

`argv` 的第一项决定了用哪一个解释器执行代码。在笔记本里导入某个库时提示找不到，而在终端里明明已经安装，多半是因为内核使用的是另一个 Python。在单元格中执行下面的代码，可以看到内核使用的解释器：

<!-- no-run: 结果取决于读者本机的安装位置 -->
```python
import sys

print(sys.executable)
```

把它与 `kernel.json` 中的路径对照，就能找到原因。需要给内核所在的环境安装软件包时，可以在单元格中执行 `%pip install 包名`。`%pip` 会使用当前内核的那个环境，比在单元格中写 `!pip install` 可靠。

## C.2.4 安装内核

多数内核自带安装命令，会替您写好 `kernel.json`，C.3 介绍了几个例子。如果手里已经有一个包含 `kernel.json` 的目录，可以用 `install` 子命令把它复制到 Jupyter 的内核目录：

```bash
jupyter kernelspec install ./mykernel --user --name mykernel
```

`--user` 表示只为当前用户安装，`--name` 指定内核的名称，省略时使用目录名。已有同名内核时，加上 `--replace` 才会覆盖。

安装之后，新内核会出现在 JupyterLab 的启动页中。已经打开的笔记本，可以单击右上角的内核名称来切换。如果没有看到新内核，刷新一下页面。

## C.2.5 删除内核

使用 `remove` 子命令可以删除指定的内核，`uninstall` 与它作用相同：

```bash
jupyter kernelspec remove py312
```

命令会先列出要删除的目录，输入 `y` 并回车后才会执行。

这条命令只删除内核的描述文件，并不删除对应的语言、环境或软件包。如果要把整个环境一起删掉，还要另外执行 `conda env remove -n py312` 之类的命令。反过来，如果先删了环境，内核仍会留在列表中，选用它时会启动失败，这时用上面的命令清理即可。

## C.2.6 中断、重启与关闭

内核运行起来以后，常用的操作都在 JupyterLab 的 Kernel 菜单里，如表 C.3 所示。

表 C.3 Kernel 菜单中的常用操作

| 菜单项 | 作用 | 变量是否保留 |
|---|---|---|
| Interrupt Kernel | 中断正在执行的单元格，相当于在终端按 Ctrl+C | 保留 |
| Restart Kernel | 重启内核 | 丢失 |
| Restart Kernel and Run All Cells | 重启后从头运行全部单元格 | 重新计算 |
| Shut Down Kernel | 关闭内核，释放它占用的内存 | 丢失 |
| Change Kernel | 换用另一个内核 | 丢失 |

把笔记本交给别人之前，建议执行一次 Restart Kernel and Run All Cells。如果单元格没有按顺序执行过，或者依赖已经删掉的单元格，这一步就会暴露出来。
