# D.1 Git 概述

## D.1.1 Git 是什么

Git 是一个开源的分布式版本控制系统，可以有效、高速地处理从很小到非常大的项目的版本管理。它最初由 Linus Torvalds 在 2005 年开发，用来管理 Linux 内核的源代码。

版本控制系统记录文件的历次修改。没有它的时候，人们常常把文件存成“论文终稿”“论文终稿 2”“论文真终稿”，时间一长，就说不清每个版本改了什么。使用 Git 之后，文件始终只有一份，每次修改的内容、时间、作者和原因都保存在版本库里。

“分布式”的意思是，每个人的电脑上都有一份完整的版本库，包含全部历史。查看历史、提交修改都在本地完成，不需要联网，只有与他人交换修改时才需要网络。

Git 与 GitHub 不是一回事。Git 是安装在自己电脑上的软件；GitHub、GitLab、Gitee 是提供版本库托管服务的网站，它们在 Git 之外还提供问题讨论、代码评审等功能。

## D.1.2 安装 Git

各个系统的安装程序和说明都可以从 [Git 官方网站](https://git-scm.com/downloads)获取。

- Windows：下载安装程序，按默认选项安装。安装后会得到一个名为 Git Bash 的终端，本附录中的命令都可以在其中执行。
- macOS：在终端中执行 `git --version`。如果尚未安装，系统会提示安装命令行开发工具，其中包含 Git。使用 Homebrew 的读者，也可以执行 `brew install git`。
- Linux：使用系统的包管理器，例如在 Ubuntu 上执行 `sudo apt install git`。

安装后，用下面的命令确认：

```bash
git --version
```

## D.1.3 首次配置

每次提交都会记下作者的姓名和邮箱，所以第一次使用前，要先告诉 Git 您是谁。如果打算把项目公开，请注意这里填写的邮箱也会随着提交一起公开。

```bash
git config --global user.name "Zhang San"
git config --global user.email "zhangsan@example.com"
```

再设置新建版本库时默认的分支名：

```bash
git config --global init.defaultBranch main
```

Git 自带的默认分支名是 `master`，按照官方文档，从 Git 3.0 起将改为 `main`。GitHub 等网站早已使用 `main`，提前设置好，可以避免本地与远程的名称不一致。

`--global` 表示对当前用户的所有版本库生效。执行 `git config --list`，可以查看现有的全部配置。

## D.1.4 基本概念

### 三个区域

一个文件的修改，要依次经过三个区域，如表 D.1 所示。

表 D.1 Git 的三个区域

| 区域 | 含义 | 进入的方式 |
|---|---|---|
| 工作区 | 电脑上看到的文件，可以直接编辑 | 用编辑器修改文件 |
| 暂存区 | 准备放进下一次提交的内容 | `git add` |
| 版本库 | 已经保存下来的历史，位于 `.git` 目录 | `git commit` |

初学者常常疑惑为什么要多出一个暂存区。它的用处在于挑选：同时改了五个文件，其中三个是为了修复一处错误，另外两个是无关的调整，就可以先暂存前三个并提交，再处理后两个。这样，每次提交只做一件事，日后查找和撤销都很方便。

### 提交

**提交**（Commit）是某一时刻全部文件的一份快照，附有作者、时间和说明。每个提交都有一个编号，默认由 40 位十六进制数字组成（采用 SHA-256 的版本库为 64 位），通常只写前七位左右，只要不产生歧义即可。除了第一个提交，每个提交都记得自己的上一个提交，称为父提交，于是全部提交连成了历史。合并两个分支得到的提交有两个父提交，所以历史中可以有分叉和汇合。

### 分支与 HEAD

**分支**（Branch）是指向某个提交的名字。在一个分支上产生新的提交，这个名字就会自动移到新提交上。建立分支几乎不占空间，所以尝试新想法时，可以放心地新建一个分支，成功了就合并回来，失败了就删掉，原来的分支始终不受影响。

`HEAD` 表示当前所在的位置，通常指向当前分支。`HEAD~1` 是它的父提交，`HEAD~2` 是父提交的父提交，依此类推；遇到有两个父提交的合并提交时，取第一个。

## D.1.5 第一个版本库

下面用一个只有一个文件的小项目，走一遍完整的流程。命令的输出以英文版 Git 为例。您看到的提交编号会与书中不同，因为编号是根据内容、作者和时间计算出来的。

### 建立版本库并提交

首先新建目录，并把它变成版本库：

```bash
mkdir demo
cd demo
git init
```

然后在目录中新建文件 `hello.py`，内容只有一行 `print("hello")`。这时查看状态：

```bash
git status
```

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	hello.py

nothing added to commit but untracked files present (use "git add" to track)
```

Git 发现了新文件，但还没有跟踪它。把它放进暂存区，再提交：

```bash
git add hello.py
git commit -m "Add hello.py"
```

```text
[main (root-commit) a24accd] Add hello.py
 1 file changed, 1 insertion(+)
 create mode 100644 hello.py
```

`git status` 的输出里总会提示接下来可以使用的命令。不知道自己处在什么状态时，先执行它。

### 查看改动

把文件内容改为 `print("hello, world")`，然后查看改动：

```bash
git diff
```

```text
diff --git a/hello.py b/hello.py
index 11b15b1..9f69d32 100644
--- a/hello.py
+++ b/hello.py
@@ -1 +1 @@
-print("hello")
+print("hello, world")
```

以减号开头的是删去的行，以加号开头的是新增的行。确认无误后，再次暂存和提交，然后查看历史：

```bash
git add hello.py
git commit -m "Greet the world"
git log --oneline
```

```text
5f802ce Greet the world
a24accd Add hello.py
```

最新的提交排在最上面。

`git diff` 比较的是工作区与暂存区。文件暂存以后，它就不再显示这部分改动，这时要用 `git diff --staged` 查看即将提交的内容。

### 使用分支

新建并切换到分支 `feature`，在上面修改和提交，再切换回来：

```bash
git switch -c feature
# 把 hello.py 的内容改为 print("hello, data")
git commit -am "Greet data"
git switch main
```

切换回 `main` 之后，`hello.py` 又变回了 `print("hello, world")`，刚才的修改仍保存在 `feature` 分支里。选项 `-a` 表示提交前自动暂存所有已跟踪文件的改动，新建的文件不包括在内。

`git switch` 是 Git 2.23 引入的命令。较早的教程使用 `git checkout`，它既能切换分支，又能恢复文件，容易混淆。后来这两项功能分别交给了 `git switch` 和 `git restore`，`git checkout` 仍然可以使用。

### 合并与冲突

在 `main` 上执行 `git merge feature`，就会把 `feature` 的修改合并进来。如果两个分支改动的地方不同，Git 会自动完成合并。如果改动了同一处，就会产生**冲突**。假设我们在 `main` 上把同一行改成了 `print("hello, git")` 并提交，再执行合并：

```bash
git merge feature
```

```text
Auto-merging hello.py
CONFLICT (content): Merge conflict in hello.py
Automatic merge failed; fix conflicts and then commit the result.
```

此时 `hello.py` 的内容是：

```text
<<<<<<< HEAD
print("hello, git")
=======
print("hello, data")
>>>>>>> feature
```

等号上面是当前分支的内容，下面是要合并进来的内容。冲突只是说明 Git 无法替您决定保留哪一个，并不是出了错。解决的办法是编辑文件，保留需要的内容，并删掉三行标记，例如改为 `print("hello, git and data")`，然后：

```bash
git add hello.py
git commit -m "Merge branch 'feature'"
git log --oneline --graph
```

```text
*   92f7132 Merge branch 'feature'
|\
| * c7faacb Greet data
* | 8b19b9b Greet git
|/
* 5f802ce Greet the world
* a24accd Add hello.py
```

左侧的线条画出了历史的分叉与汇合。如果不想继续合并，在提交之前执行 `git merge --abort`，就会回到合并之前的状态。

## D.1.6 与远程版本库协作

**远程版本库**（Remote）是放在服务器上的版本库，用来备份和与他人共享。习惯上把主要的那个远程版本库命名为 `origin`。

参与已有的项目时，先把它克隆到本地：

```bash
git clone https://github.com/用户名/项目名.git
```

如果本地已有版本库，则先在网站上新建一个空的项目，再把两者关联起来，并推送第一次：

```bash
git remote add origin https://github.com/用户名/项目名.git
git push -u origin main
```

`-u` 会记住本地分支与远程分支的对应关系，以后直接执行 `git push` 和 `git pull` 即可。

日常工作通常按下面的顺序进行：

```bash
git pull                     # 取得他人的更新
git switch -c fix-typo       # 为这次修改新建分支
# 修改文件
git add 文件名
git commit -m "说明"
git push -u origin fix-typo  # 推送分支，然后在网站上发起合并请求
```

`git pull` 相当于先执行 `git fetch` 取得更新，再把更新整合到当前分支，整合的方式默认为合并，也可以设置为变基。如果本地和远程都有对方没有的提交，新版本的 Git 会停下来，要求您说明采用合并还是变基。可以用 `git pull --no-rebase` 或 `git pull --rebase` 逐次指定，也可以用 `git config --global pull.rebase false` 固定为合并。

推送时需要证明身份。GitHub 不接受用账户密码推送，要使用 SSH 密钥或个人访问令牌，设置方法见拓展阅读中 GitHub 文档的链接。

## D.1.7 数据科学项目的注意事项

### 哪些文件不应提交

在版本库的根目录建立名为 `.gitignore` 的文件，每行写一条规则，Git 就会忽略匹配的文件。Python 数据科学项目可以从下面的内容开始：

```text
# Python 的缓存与虚拟环境
__pycache__/
.venv/

# Jupyter 自动保存的副本
.ipynb_checkpoints/

# 原始数据与密钥
data/
.env
```

`.gitignore` 只对尚未跟踪的文件起作用。已经提交过的文件，要先用 `git rm --cached 文件名` 停止跟踪。

密码、访问令牌等绝不能提交。历史记录会保留每一个版本，后来再删除文件，别人仍然能从历史中找到它。如果不慎提交并推送了密钥，首先要做的是到相应的网站上作废它。

### 大文件

Git 会永久保存每一个版本，体积较大的数据和模型会使版本库迅速膨胀，GitHub 也会拒绝超过 100 MiB 的单个文件。数据应当放在别处，在说明文件里写清楚取得的方法。确实需要与代码一起管理时，可以使用 [Git LFS](https://git-lfs.com/)。

### Jupyter 笔记本

`.ipynb` 文件是 JSON 格式，代码、输出和执行编号混在一起。即使代码没有改，重新运行一遍也会产生大量差异，内嵌的图片还会使文件变大。常用的办法有三种：

- 提交之前，在 JupyterLab 中清除全部输出；
- 使用 [nbdime](https://nbdime.readthedocs.io/) 比较笔记本，它能按单元格显示差异；
- 使用 Jupytext 把笔记本与 Markdown 或 `.py` 文件配对，只提交后者，做法见附录 B.3。
