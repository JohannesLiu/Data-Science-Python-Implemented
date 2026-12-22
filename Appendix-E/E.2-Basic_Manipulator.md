# E.2 Docker 基本操作

## E.2.1 基本概念

Docker 有三个基本概念：镜像、容器和仓库。

**镜像**（Image）类似于虚拟机镜像，包含运行某个应用所需的全部文件。镜像是只读的，由若干层叠加而成，不同的镜像可以共用相同的层，从而节省空间。

**容器**（Container）是镜像的一个运行实例，用来运行和隔离应用。容器从镜像启动时，Docker 会在镜像的最上面增加一个可写层，容器中的修改都保存在这一层，镜像本身保持不变。同一个镜像可以启动多个容器。镜像与容器的关系，类似于 Python 中类与实例的关系。

**仓库**（Repository）用来存放某一类镜像。同一个仓库中的镜像用**标签**（Tag）区分，标签通常表示版本。许多仓库集中存放在镜像仓库服务（Registry）上，如图 E.2 所示。

![镜像仓库服务中包含 python 和 ubuntu 两个仓库，每个仓库中有若干个用标签区分的镜像](media/docker-registry.png)

图 E.2 镜像仓库服务、仓库与镜像标签

镜像的完整名称由仓库名和标签组成，中间用冒号隔开，例如 `python:3.12-slim`。省略标签时，默认使用 `latest`。`latest` 只是一个普通的名字，它指向的内容会随时间变化，所以需要重现结果时，应当写明具体的版本。标签以后仍可能指向更新过的镜像，要求完全相同时，应当写镜像的摘要，形式为 `python@sha256:…`，摘要可以用 `docker images --digests` 查看。

图 E.3 概括了镜像、容器和仓库之间的关系，箭头上的文字是相应的 `docker` 子命令。

![用 run 从镜像创建容器，用 pause、stop 和 start 改变容器的状态，用 pull 和 push 与仓库交换镜像，用 save 和 load 在镜像与 tar 文件之间转换](media/docker-lifecycle.png)

图 E.3 镜像、容器与仓库的关系

## E.2.2 镜像操作

### 搜索镜像

```bash
docker search python
```

这条命令在 Docker Hub 中搜索名称包含 `python` 的镜像。加上 `--no-trunc`，可以完整显示说明文字；加上 `--filter is-official=true`，则只显示官方镜像。`docker search` 不显示标签，要了解有哪些版本，请在 [Docker Hub](https://hub.docker.com/) 的网页上查看。

### 下载镜像

```bash
docker pull python:3.12-slim
```

### 查看与删除镜像

表 E.2 列出了相关的命令。尖括号中的内容要换成实际的名称或编号。

表 E.2 查看与删除镜像

| 命令 | 作用 |
|---|---|
| `docker images` | 列出本地的镜像 |
| `docker images -a` | 列出所有镜像，包括构建过程中产生的中间镜像 |
| `docker rmi <image>` | 删除一个或多个镜像 |
| `docker image prune` | 删除没有标签、也没有被使用的镜像 |

如果有容器正在使用某个镜像，即使容器已经停止，也要先删除容器才能删除镜像。

### 存出和载入镜像

没有网络的机器，可以用文件传递镜像。先把镜像存成 `.tar` 文件：

```bash
docker save -o python-3.12.tar python:3.12-slim
```

把文件复制到另一台机器后，再载入：

```bash
docker load -i python-3.12.tar
```

### 上传镜像

在 Docker Hub 注册之后，就可以上传自己制作的镜像。镜像的名称必须以您有权上传的用户名或组织名开头，所以通常要先用 `docker tag` 另取一个名称：

```bash
docker login
docker tag myapp:1.0 <用户名>/myapp:1.0
docker push <用户名>/myapp:1.0
```

上传到公开仓库的镜像，任何人都可以下载并查看其中的文件，制作时不要把密码或未公开的数据放进去。

## E.2.3 容器操作

### 创建并启动容器

使用 `docker run` 从镜像创建并启动容器：

```bash
docker run -it --rm python:3.12-slim
```

执行后会进入 Python 的交互环境，用 `exit()` 退出。这时使用的是容器里的 Python，与本机是否安装 Python 无关。

`docker run` 相当于先执行 `docker create`，再执行 `docker start`。执行它时，Docker 在后台依次完成以下工作：

1. 检查本地是否有指定的镜像，没有就从仓库下载；
2. 利用镜像创建一个容器，并在只读的镜像层上面增加一个可写层；
3. 为容器建立虚拟网络接口，并分配 IP 地址；
4. 运行镜像指定的程序，或者用户在命令中指定的程序。

程序结束后，容器随之停止。停止的容器仍然保留在磁盘上，直到被删除。

表 E.3 列出了 `docker run` 的常用选项。选项要写在镜像名称之前，写在后面的内容会被当作容器中要执行的命令。

表 E.3 `docker run` 的常用选项

| 选项 | 作用 |
|---|---|
| `-i` | 让容器的标准输入保持打开 |
| `-t` | 分配一个伪终端，常与 `-i` 合写为 `-it` |
| `-d` | 在后台运行 |
| `--rm` | 容器停止后自动删除 |
| `--name <名称>` | 为容器指定名称，省略时随机生成 |
| `-p <主机端口>:<容器端口>` | 把容器的端口映射到主机 |
| `-v <主机目录>:<容器目录>` | 把主机的目录挂载到容器中 |
| `-w <目录>` | 设置容器中的工作目录 |
| `-e <变量>=<值>` | 设置环境变量 |

### 查看和控制容器

表 E.4 列出了相关的命令，其中 `<container>` 可以是容器的名称，也可以是它的编号。编号不必写全，只要不产生歧义即可。

表 E.4 查看和控制容器

| 命令 | 作用 |
|---|---|
| `docker ps` | 列出正在运行的容器 |
| `docker ps -a` | 列出所有容器，包括已经停止的 |
| `docker logs <container>` | 查看容器的输出，加 `-f` 可持续显示 |
| `docker stop <container>` | 停止容器 |
| `docker start <container>` | 启动已经停止的容器 |
| `docker restart <container>` | 重启容器 |
| `docker stats` | 持续显示各容器占用的处理器和内存 |
| `docker cp <container>:<路径> <主机路径>` | 从容器中复制文件，两个参数对调则是复制到容器中 |

### 进入容器

在正在运行的容器里再启动一个终端：

```bash
docker exec -it <container> bash
```

有些精简的镜像没有安装 `bash`，这时把它换成 `sh`。

另一条命令 `docker attach <container>` 会连接到容器的**主程序**，与 `exec` 不同。多个窗口同时连接到一个容器时，看到的是同样的内容。在其中按 Ctrl+C，会把中断信号发给主程序，很可能使容器停止。对于用 `-it` 启动的容器，依次按 Ctrl+P 和 Ctrl+Q，可以断开连接而不停止它。平时调试应当使用 `exec`，只想看输出则使用 `docker logs`。

### 删除容器

```bash
docker rm <container>
```

删除时可以加上以下选项。

- `-f`：强制删除，正在运行的容器也会被终止并删除。
- `-v`：同时删除容器的匿名数据卷。

删除所有已停止的容器，使用：

```bash
docker container prune
```

较早的教程常用 `docker rm $(docker ps -a -q)` 删除全部容器。它会尝试删除本机上的每一个容器，在与别人共用的机器上不要使用。

### 由容器生成镜像

`docker commit` 把容器当前的状态固化为一个新的镜像：

```bash
docker commit <container> myapp:test
```

这种方法适合临时保存现场，挂载的数据卷不会包括在内。由于没有记录每一步做了什么，别人无法重现，正式的镜像应当用 E.2.5 介绍的 Dockerfile 来构建。

### 导出和导入容器

`docker export` 把容器的文件系统导出为文件，不管容器是否处于运行状态：

```bash
docker export <container> > snapshot.tar
```

再用 `docker import` 导入为镜像：

```bash
cat snapshot.tar | docker import - myapp:snapshot
```

它们与 `docker save`、`docker load` 容易混淆。`save` 处理的是镜像，会保留各层以及启动命令等设置。`export` 处理的是容器，只留下一层文件，启动命令、环境变量等设置都会丢失。

## E.2.4 数据的保存

容器中的修改保存在可写层里，**删除容器，数据也随之消失**。需要保留的数据应当放在容器之外，常用的方法有两种。

**绑定挂载**把主机上的一个目录直接映射到容器中，两边看到的是同一份文件，适合存放代码和分析结果。下面用 Jupyter 官方提供的镜像启动 JupyterLab，其中已经装好了 NumPy、SciPy、pandas、Matplotlib 等常用的库：

```bash
docker run -it --rm -p 127.0.0.1:8888:8888 -v "${PWD}":/home/jovyan/work quay.io/jupyter/scipy-notebook:2026-07-28
```

启动后，终端会显示一个带有 `token` 的网址，用浏览器打开即可。当前目录对应 JupyterLab 中的 `work` 目录，保存在其中的笔记本，在容器删除后仍然留在主机上，保存在其他位置的则会丢失。这里的标签是镜像发布的日期，写明它，以后就能得到基本相同的环境。

端口前面的 `127.0.0.1` 表示只允许本机访问。如果只写 `-p 8888:8888`，同一网络中的其他机器也能连接到这个端口。

**数据卷**（Volume）由 Docker 管理存放的位置，适合存放数据库等不需要直接查看的文件：

```bash
docker volume create mydata
docker run --rm -v mydata:/data python:3.12-slim python -c "open('/data/a.txt', 'w').write('hello')"
docker run --rm -v mydata:/data python:3.12-slim python -c "print(open('/data/a.txt').read())"
```

第一个容器写入文件后就被删除了，第二个容器仍然能够读到 `hello`。使用 `docker volume ls` 可以列出全部数据卷，`docker volume rm mydata` 用来删除它。

## E.2.5 用 Dockerfile 构建镜像

Dockerfile 是一个文本文件，逐行写明怎样制作镜像。它可以与代码一起放进版本库，别人用它就能得到基本相同的环境。依赖的版本要在 `requirements.txt` 中写明，否则以后构建时会装上更新的版本。

假设项目目录中有分析脚本 `analysis.py`，以及列出依赖的 `requirements.txt`。在同一目录中新建名为 `Dockerfile` 的文件：

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "analysis.py"]
```

各条指令的含义如表 E.5 所示。

表 E.5 Dockerfile 的常用指令

| 指令 | 作用 |
|---|---|
| `FROM` | 指定基础镜像，后面的步骤都在它的基础上进行 |
| `WORKDIR` | 设置工作目录，不存在时自动创建 |
| `COPY` | 把文件从项目目录复制到镜像中 |
| `RUN` | 在构建时执行命令，结果保存在镜像里 |
| `ENV` | 设置环境变量 |
| `EXPOSE` | 说明容器使用哪个端口，实际映射仍要用 `-p` |
| `CMD` | 指定容器启动时默认执行的命令 |

然后构建并运行：

```bash
docker build -t myanalysis:1.0 .
docker run --rm myanalysis:1.0
```

`-t` 指定镜像的名称和标签，末尾的句点表示使用当前目录中的文件，不能省略。

这个文件分两次使用 `COPY`，是为了利用缓存。Docker 逐条执行指令，如果某一条及其之前的内容都没有变化，就直接使用上次的结果。只修改了代码时，前面安装依赖的步骤不必重新执行，构建就快得多。

此外，应当在项目目录中建立 `.dockerignore` 文件，列出不需要复制的内容，写法与 `.gitignore` 相近：

```text
.git
.venv
__pycache__
.ipynb_checkpoints
.env
data
```

密码等不能通过 `COPY` 或 `ENV` 写进镜像，否则得到镜像的人都能读出它们。

## E.2.6 用 Compose 管理多个容器

一个应用常常由几个容器组成，例如 JupyterLab 加上一个数据库。逐个输入很长的 `docker run` 命令既麻烦又容易出错，可以把这些设置写进 `compose.yaml`：

```yaml
services:
  notebook:
    image: quay.io/jupyter/scipy-notebook:2026-07-28
    ports:
      - "127.0.0.1:8888:8888"
    volumes:
      - ./work:/home/jovyan/work
    depends_on:
      - db
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: change-me    # 仅供演示，实际使用时换成随机的强密码
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

在这个文件所在的目录中，使用表 E.6 中的命令管理整组容器。

表 E.6 Compose 的常用命令

| 命令 | 作用 |
|---|---|
| `docker compose up -d` | 创建并在后台启动全部容器 |
| `docker compose ps` | 查看各容器的状态 |
| `docker compose logs -f` | 持续显示输出 |
| `docker compose down` | 停止并删除容器和网络，保留数据卷 |
| `docker compose down -v` | 同上，并删除数据卷，**其中的数据会丢失** |

同一个文件中的容器处在同一个网络里，可以用服务名互相访问。例如，在笔记本中连接数据库时，主机名写 `db`，端口写 5432。

较早的教程使用带连字符的 `docker-compose` 命令，那是用 Python 编写的旧版本，已经停止维护。现在的写法是 `docker compose`，中间是空格。另外，旧文件的第一行常有 `version: "3"`，这一项已经废弃，应当删去。

## E.2.7 搭建私有仓库

仓库服务分为公有和私有两类。Docker Hub 是 Docker 官方维护的公有服务，前面的例子都从它或 Quay.io 下载镜像。如果镜像不便公开，或者需要在内部网络中快速分发，可以自己搭建私有仓库。

### 启动仓库服务

官方提供了 `registry` 镜像，一条命令就能启动：

```bash
docker run -d -p 127.0.0.1:5000:5000 --restart=always --name registry -v registry-data:/var/lib/registry registry:3
```

其中，`--restart=always` 使它在 Docker 重启后自动运行，`-v` 把镜像数据保存在名为 `registry-data` 的数据卷中。

### 上传和下载

镜像名称的第一部分如果是服务器的地址，Docker 就会到那台服务器上存取。因此，先用 `docker tag` 为镜像另取一个包含地址的名称，再上传：

```bash
docker pull busybox
docker tag busybox localhost:5000/busybox
docker push localhost:5000/busybox
```

仓库提供了 HTTP 接口，可以查看其中有哪些镜像：

```bash
curl http://localhost:5000/v2/_catalog
```

```text
{"repositories":["busybox"]}
```

删除本地的镜像，再从私有仓库下载，可以确认上传成功：

```bash
docker rmi localhost:5000/busybox
docker pull localhost:5000/busybox
```

### 供其他机器使用

上面的服务只能在本机访问。要让其他机器使用，除了去掉端口前面的 `127.0.0.1`，还要考虑安全。Docker 默认只通过 HTTPS 访问仓库，本机地址是例外。正式使用时，应当为服务器配置 TLS 证书，并设置用户名和密码，步骤见 Distribution 项目的[部署说明](https://distribution.github.io/distribution/about/deploying/)。

如果只是在隔离的内部网络中做试验，可以让 Docker 接受不加密的连接。在**每一台**客户端的 `/etc/docker/daemon.json` 中加入仓库的地址，然后重启 Docker：

```json
{
  "insecure-registries": ["registry.example.com:5000"]
}
```

这样做没有任何加密和身份验证，网络中的其他人可以窃听或篡改镜像，官方文档明确不建议用于正式环境。

需要网页界面、用户权限和漏洞扫描等功能时，可以使用开源的 [Harbor](https://goharbor.io/)。

## E.2.8 清理磁盘空间

镜像、停止的容器和构建缓存会逐渐占用大量空间。先查看占用的情况：

```bash
docker system df
```

再清理不用的内容：

```bash
docker system prune
```

它会删除已停止的容器、没有使用的网络、没有标签的镜像，以及不再使用的构建缓存。执行前会列出要删除的种类并要求确认，默认不删除数据卷。加上 `-a` 后，所有没有被容器使用的镜像也会被删除，以后使用时要重新下载。
