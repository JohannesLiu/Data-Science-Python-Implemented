# D.2 Git 常用命令表

表 D.2 对 Git 的常用命令进行了归纳总结。尖括号中的内容要换成实际的名称，输入时不带尖括号。例如 `git add <file>` 应写成 `git add hello.py`。

表 D.2 Git 常用命令

| 类别 | 命令 | 描述 |
|---|---|---|
| 创建版本库 | `git clone <url>` | 克隆远程版本库 |
| | `git init` | 把当前目录初始化为本地版本库 |
| 修改和提交 | `git status` | 查看状态 |
| | `git diff` | 查看尚未暂存的改动 |
| | `git diff --staged` | 查看已经暂存、尚未提交的改动 |
| | `git add <file>` | 暂存指定的文件 |
| | `git add .` | 暂存当前目录及其子目录中的全部改动 |
| | `git mv <old> <new>` | 文件改名 |
| | `git rm <file>` | 删除文件，并暂存这次删除 |
| | `git rm --cached <file>` | 停止跟踪文件，但不删除它 |
| | `git commit -m "<message>"` | 提交已经暂存的改动 |
| | `git commit -am "<message>"` | 暂存所有已跟踪文件的改动并提交 |
| | `git commit --amend` | 修改最后一次提交 |
| 查看提交历史 | `git log` | 查看提交历史 |
| | `git log --oneline --graph` | 每个提交显示一行，并画出分支 |
| | `git log -p <file>` | 查看指定文件的历次改动 |
| | `git show <commit>` | 查看某次提交的内容 |
| | `git blame <file>` | 逐行显示最后一次修改它的提交和作者 |
| 撤销 | `git restore <file>` | 放弃工作区中尚未暂存的改动 |
| | `git restore --staged <file>` | 取消暂存，保留改动 |
| | `git reset --hard HEAD` | 放弃已跟踪文件的所有未提交改动 |
| | `git revert <commit>` | 新建一个提交，抵消指定提交的改动 |
| 暂时搁置 | `git stash` | 把已跟踪文件的未提交改动暂时收起来 |
| | `git stash pop` | 恢复最近一次收起的改动 |
| 分支 | `git branch` | 显示所有本地分支 |
| | `git switch <branch>` | 切换到指定分支 |
| | `git switch -c <new-branch>` | 创建新分支并切换过去 |
| | `git branch -d <branch>` | 删除已经合并的本地分支 |
| 标签 | `git tag` | 列出所有本地标签 |
| | `git tag <tagname>` | 基于当前提交创建标签 |
| | `git tag -d <tagname>` | 删除本地标签 |
| 合并与变基 | `git merge <branch>` | 把指定分支合并到当前分支 |
| | `git rebase <branch>` | 把当前分支变基到指定分支上 |
| 远程操作 | `git remote -v` | 查看远程版本库的名称和地址 |
| | `git remote show <remote>` | 查看指定远程版本库的详细信息 |
| | `git remote add <remote> <url>` | 添加远程版本库 |
| | `git fetch <remote>` | 从远程版本库取得更新，不改动当前分支 |
| | `git pull <remote> <branch>` | 取得更新，并整合到当前分支，默认为合并 |
| | `git push <remote> <branch>` | 把本地分支推送到远程版本库 |
| | `git push <remote> --delete <name>` | 删除远程分支或标签 |
| | `git push <remote> <tagname>` | 推送指定的标签 |
| | `git push --tags` | 推送所有标签 |

任何命令的完整说明都可以用 `git help <命令>` 查看，例如 `git help commit`。只想看选项的简要列表时，使用 `git commit -h`。

## D.2.1 几组容易混淆的命令

### `restore`、`reset` 与 `revert`

这三个命令都与撤销有关，作用的对象不同。

- `git restore` 针对文件，恢复工作区或暂存区中的内容，不改变历史。
- `git reset <commit>` 针对分支，把当前分支移到另一个提交。它会改写历史，只适合还没有推送的提交。后面写的是文件名时，`git reset <file>` 只把文件从暂存区中取出，不移动分支，作用与 `git restore --staged <file>` 相同。
- `git revert` 不改动已有的历史，而是新增一个内容相反的提交。已经推送给别人的提交，应当用它来撤销。

`git restore <file>` 和 `git reset --hard` 会丢弃没有提交的改动，**无法用 Git 找回**。执行之前，先用 `git status` 和 `git diff` 看清楚要丢弃的内容。拿不准时，用 `git stash` 代替。

### `merge` 与 `rebase`

两者都能把一个分支的改动并入另一个分支。

- `git merge` 保留两条线的原貌，必要时新增一个合并提交。
- `git rebase` 把当前分支的提交逐个搬到目标分支的末端，得到一条直线，历史更整洁，但这些提交的编号都会改变。

变基会改写历史，因此不要对别人正在使用的分支变基。**变基**早期也译作“衍合”。

### `fetch` 与 `pull`

`git fetch` 只下载更新，不改动您的文件，可以随时执行。`git pull` 在下载之后，还会把更新整合到当前分支。想先看一看别人改了什么再合并，可以分成两步：

```bash
git fetch origin
git log --oneline main..origin/main
git merge origin/main
```

第二条命令列出远程有而本地没有的提交。

### `commit` 与 `push`

`git commit` 只把改动保存到本地的版本库，别人看不到。`git push` 才会把提交发送到远程。换电脑之前，或者需要备份时，别忘了推送。

## D.2.2 遇到问题时

表 D.3 列出了几种常见的情况。

表 D.3 常见问题的处理

| 情况 | 处理办法 |
|---|---|
| 提交说明写错了，尚未推送 | `git commit --amend` |
| 漏提交了一个文件，尚未推送 | `git add <file>`，再执行 `git commit --amend --no-edit` |
| 撤销最后一次提交，保留改动，尚未推送 | `git reset --soft HEAD~1` |
| 撤销一次已经推送的提交 | `git revert <commit>`，再推送 |
| 合并时发生冲突，想放弃合并 | `git merge --abort` |
| 不小心删掉了已提交过的文件 | `git restore <file>` |
| 用 `git rm` 删除后又想恢复，尚未提交 | `git restore --staged --worktree <file>` |
| 想取回某个旧版本的文件 | `git restore --source=<commit> <file>` |
| 推送被拒绝，提示远程有新的提交 | 先执行 `git pull`，解决冲突后再推送 |
| `reset` 之后找不到原来的提交 | 用 `git reflog` 查到编号，再执行 `git switch -c <new-branch> <commit>` |

`git reflog` 记录了 `HEAD` 近期指向过的每一个提交。只要提交过，即使分支已经删除，一般也能找回来。这也是建议勤提交的原因。
