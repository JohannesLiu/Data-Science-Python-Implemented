# C.4 MetaKernel

MetaKernel 是一个用 Python 编写的 Jupyter 内核**基类**。前面提到的 iwolfram 和 matlab_kernel 都建立在它的基础上，此外还有 Octave 内核、SAS 内核等。

## C.4.1 为什么需要基类

从头编写一个内核，要处理与前端的通信、执行编号、历史记录、错误信息和代码补全等许多细节，而这些工作对每种语言几乎都一样。ipykernel 已经实现了通信部分，MetaKernel 在它之上又补充了一批公共功能：

- 所有内核通用的魔法命令；
- 魔法命令和文件路径的自动补全；
- 用 `?` 或 Shift+Tab 查看帮助；
- 输出图片、HTML 等内容。

因此，编写新内核的人只需要说明“怎样执行一段代码”。

由于这些魔法命令来自基类，它们在每个基于 MetaKernel 的内核中用法都相同。表 C.4 列出了常用的几个。以一个百分号开头的是行魔法，作用于一行；以两个百分号开头的是单元格魔法，作用于整个单元格。

表 C.4 MetaKernel 提供的部分魔法命令

| 命令 | 作用 |
|---|---|
| `%lsmagic` | 列出全部魔法命令 |
| `%cd` | 切换工作目录 |
| `%shell`、`%%shell` | 执行 Shell 命令 |
| `%python`、`%%python` | 执行 Python 代码 |
| `%%file` | 把单元格的内容写入文件 |
| `%plot` | 设置绘图方式 |
| `%%time` | 统计执行时间 |

## C.4.2 安装与使用

通常不需要单独安装 MetaKernel。安装基于它的内核时，它会作为依赖一并装好。以 Octave 内核为例，先安装 [GNU Octave](https://octave.org/)，再执行：

```bash
pip install octave_kernel
```

如果要自己编写内核，则直接安装它：

```bash
pip install metakernel
```

## C.4.3 编写一个最小的内核

下面编写一个后缀表达式计算器的内核，用来说明基本的步骤。后缀表达式把运算符写在两个操作数之后，例如 `3 4 +` 表示 $$3+4$$，`3 4 + 5 *` 表示 $$(3+4)\times 5$$。

### 第一步：编写执行代码的函数

这一步与 Jupyter 无关，可以先单独编写和测试。计算时用一个列表充当栈：遇到数就压入，遇到运算符就取出两个数，算完再压回去。

```python
import operator

OPERATORS = {
    '+': operator.add,
    '-': operator.sub,
    '*': operator.mul,
    '/': operator.truediv,
}

def evaluate(expression):
    """计算后缀表达式的值。"""
    stack = []
    for token in expression.split():
        if token in OPERATORS:
            if len(stack) < 2:
                raise ValueError('操作数不足')
            right = stack.pop()
            left = stack.pop()
            stack.append(OPERATORS[token](left, right))
        else:
            stack.append(float(token))
    if len(stack) != 1:
        raise ValueError('表达式不完整')
    return stack[0]

for text in ['3 4 +', '3 4 + 5 *', '10 2 8 * + 3 -']:
    print(text, '=', evaluate(text))
```

```text
3 4 + = 7.0
3 4 + 5 * = 35.0
10 2 8 * + 3 - = 23.0
```

最后一个式子相当于 $$10+2\times 8-3$$。出栈时先取出的是右操作数，这对减法和除法很重要。

### 第二步：编写内核类

新建文件 `rpn_kernel.py`，把上面的 `OPERATORS` 和 `evaluate` 放进去，再加上内核类。内核类继承 `MetaKernel`，填写几项说明，并实现 `do_execute_direct` 方法。这个方法接收单元格中的代码，它的返回值就是单元格的输出。

<!-- no-run: 需要安装 metakernel，并由 Jupyter 启动 -->
```python
from metakernel import ExceptionWrapper, MetaKernel

class RPNKernel(MetaKernel):
    implementation = 'RPN'
    implementation_version = '1.0'
    language = 'rpn'
    language_version = '1.0'
    banner = 'RPN: a postfix calculator'
    language_info = {
        'name': 'rpn',
        'mimetype': 'text/plain',
        'file_extension': '.rpn',
    }

    def do_execute_direct(self, code):
        if not code.strip():
            return None
        try:
            return evaluate(code)
        except (ValueError, ZeroDivisionError) as error:
            return ExceptionWrapper(type(error).__name__, str(error), [])

if __name__ == '__main__':
    RPNKernel.run_as_main()
```

表达式有错误时，返回 `ExceptionWrapper` 对象，Jupyter 就知道这个单元格执行失败，并显示错误信息。如果只用 `self.Error` 输出一行文字，Jupyter 仍会认为执行成功，“全部运行”也不会停下来。

### 第三步：编写描述文件并安装

新建目录 `rpn`，在其中写入 `kernel.json`：

```json
{
  "argv": ["python", "-m", "rpn_kernel", "-f", "{connection_file}"],
  "display_name": "RPN",
  "language": "rpn"
}
```

其中的 `python` 是启动 Jupyter 时能找到的第一个 Python。如果 MetaKernel 装在别的环境中，要把它换成那个环境中 Python 的完整路径。然后注册这个内核：

```bash
jupyter kernelspec install ./rpn --user
```

启动内核时，Python 必须能够导入 `rpn_kernel` 模块。试验时，可以在 `rpn_kernel.py` 所在的目录中启动命令行界面：

```bash
jupyter console --kernel rpn
```

输入 `3 4 + 5 *`，应当得到 35.0；输入 `%lsmagic`，可以看到基类自带的魔法命令。要长期使用或分发给别人，应当把它做成一个 Python 软件包，具体做法见 MetaKernel 文档中的 Creating a New Kernel 一节。

如果某种语言只有命令行解释器，没有可以直接调用的 Python 接口，可以改为继承 `ProcessMetaKernel`。它会在后台启动解释器，把代码送进去，再读回输出。Octave 内核就是这样实现的。
