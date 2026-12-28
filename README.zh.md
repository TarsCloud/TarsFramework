[Click to View English](README.md)

[查看Tars整体介绍文文档](https://tarscloud.github.io/TarsDocs)


该工程是Tars框架的基础服务，是承载TARS各个语言的服务运行的基础框架。


目录名称 |功能
----------------------|----------------
protocol              |定义各个基础服务定义的通信接口文件
RegistryServer        |名字服务路由
NodeServer            |管理服务
AdminRegistryServer   |与前台进行交互的接入管理服务
PatchServer           |发布服务
ConfigServer          |配置服务
LogServer             |日志服务
StatServer            |模调数据统计服务
PropertyServer        |属性统计服务
NotifyServer          |异常上报统计服务
deploy                |核心基础服务的模版配置和工具脚本
tarscpp               |Tars RPC框架C++语言的源代实现

### 安装 IDL 编译器

构建或生成代码时默认按需安装锁定版本的编译器。设置环境变量 `TARSC_AUTO_INSTALL=0` 可仅使用已安装的工具。手动安装可执行 `sh tarscpp/scripts/install-tarsc.sh`，Windows PowerShell 执行 `.\tarscpp\scripts\install-tarsc.ps1`。脚本按 `tarsc.lock` 校验并安装当前主机的编译器。各项目共享 `~/.tars/versions` 或 `TARSC_CACHE_DIR`。离线时追加 `--assets 目录`（PowerShell 用 `-Assets 目录`），提供同批 ZIP。

将环境变量 `TARSC_ASSETS_DIR` 设为宿主机 ZIP 所在目录的绝对路径。CNB 原文件名和锁文件中的名称均可使用。缺包时默认尝试下载，设置 `TARSC_OFFLINE=1` 可禁止联网。校验失败会停止安装。
