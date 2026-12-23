# 拓展阅读

**官方文档**

- [Jupyter kernels](https://github.com/jupyter/jupyter/wiki/Jupyter-kernels)：社区维护的内核列表，比 C.1 中的表格完整得多。部分内核已停止维护，选用前请查看项目主页。
- [Installing the IPython kernel](https://ipython.readthedocs.io/en/stable/install/kernel_install.html)：为不同的 Python 版本和环境注册内核。
- [Making kernels for Jupyter](https://jupyter-client.readthedocs.io/en/stable/kernels.html)：内核目录的位置、`kernel.json` 的全部字段以及连接文件的格式。
- [Making simple Python wrapper kernels](https://jupyter-client.readthedocs.io/en/stable/wrapperkernels.html)：不借助 MetaKernel，直接在 ipykernel 的基础上编写内核。
- [Messaging in Jupyter](https://jupyter-client.readthedocs.io/en/stable/messaging.html)：前端与内核之间的消息协议。

**编写内核的工具**

- [MetaKernel 文档](https://calysto.github.io/metakernel/)：包括编写新内核的完整步骤和魔法命令的说明。
- [echo_kernel](https://github.com/jupyter/echo_kernel)：Jupyter 官方的示例，内核只是原样返回输入，适合用来了解怎样把内核打包发布。
- [xeus 文档](https://xeus.readthedocs.io/)：Jupyter 协议的 C++ 实现，适合为能从 C 或 C++ 调用的语言编写内核。

**各语言的内核**

- [WolframLanguageForJupyter](https://github.com/WolframResearch/WolframLanguageForJupyter)：Wolfram 语言的官方内核。
- [MATLAB Integration for Jupyter](https://github.com/mathworks/jupyter-matlab-proxy)：MATLAB 的官方内核，说明中列出了支持的操作系统、Python 版本和 MATLAB 版本。
- [IRkernel](https://irkernel.github.io/)：R 语言内核的安装说明。
- [IJulia](https://ijulia.org/stable/)：Julia 语言内核的安装说明。
