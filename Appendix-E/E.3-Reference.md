# 参考资料

**官方文档**

- [Docker 文档](https://docs.docker.com/)：包括入门教程、安装说明和全部参考手册。
- [Install Docker Engine](https://docs.docker.com/engine/install/)：各 Linux 发行版的安装步骤。
- [docker 命令参考](https://docs.docker.com/reference/cli/docker/)：每个子命令的选项和例子。
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)：Dockerfile 的全部指令。
- [Building best practices](https://docs.docker.com/build/building/best-practices/)：怎样写出体积小、构建快的 Dockerfile。
- [Storage](https://docs.docker.com/engine/storage/)：数据卷与绑定挂载的区别和用法。
- [Docker Compose](https://docs.docker.com/compose/)：Compose 的教程和文件格式。

**镜像与仓库**

- [Docker Hub](https://hub.docker.com/)：默认的公有镜像仓库服务。
- [Jupyter Docker Stacks](https://jupyter-docker-stacks.readthedocs.io/)：Jupyter 官方维护的一组镜像，说明了各镜像包含的软件包。
- [Distribution](https://distribution.github.io/distribution/)：`registry` 镜像所属的项目，E.2.7 搭建私有仓库时使用。

**中文资料**

- [Docker — 从入门到实践](https://yeasy.gitbook.io/docker_practice)：开源的中文电子书，内容持续更新。

**源代码与标准**

- [moby/moby](https://github.com/moby/moby)：Docker Engine 的源代码，原来的地址是 `docker/docker`。
- [docker/cli](https://github.com/docker/cli)：`docker` 命令行客户端的源代码。
- [Open Container Initiative](https://opencontainers.org/)：制定容器镜像与运行时标准的组织。依照这些标准制作的镜像，也可以用 Podman 等其他工具运行。
