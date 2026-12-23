# B.1 初识 Markdown

Markdown 是一种纯文本格式的标记语言。它用少量符号标明标题、列表、强调等格式，再由软件转换为排好版的网页或 PDF。例如，在一行文字前面加上 `#` 和一个空格，这一行就成为一级标题。

Markdown 有以下几个优点：

* 语法简单，常用的只有十几种，很快就能学会；
* 文件是纯文本，用任何文本编辑器都能打开，不依赖特定的软件；
* 可以用 Git 比较不同版本的差别，便于多人协作（见附录 D）；
* 可以与代码和数学公式混排，适合撰写技术文档。

在数据科学领域，Markdown 的用途很广。Jupyter 笔记本用它写说明文字，GitHub 用它显示项目首页的 `README.md`，很多电子书和技术博客也用它写作。

## 语法规范与扩展

Markdown 由 John Gruber 在 2004 年发布，最初的说明有些地方不够明确，不同软件的处理结果并不一致。为了统一，后来出现了 CommonMark 规范。GitHub 又在它的基础上增加了表格、删除线和任务列表，称为 GitHub Flavored Markdown（GFM）。

本附录介绍的语法以 CommonMark 和 GFM 为准，数学公式除外：它不属于这两个规范，由各个软件自行支持。

## 编辑工具

完成本附录的练习，可以选用以下任意一种工具：

* **JupyterLab**：新建笔记本后，把单元的类型由 Code 改为 Markdown，输入内容，按 Shift+Enter 就能看到效果，双击可以重新编辑。安装方法见第二章。也可以直接打开 `.md` 文件，在右键菜单中选择 Show Markdown Preview 预览。
* **Visual Studio Code**：打开 `.md` 文件后，按 Ctrl+Shift+V 预览，macOS 上为 Command+Shift+V。
* **Typora**：专门的 Markdown 编辑器，输入后立即显示排版效果。它是收费软件，可以试用。
