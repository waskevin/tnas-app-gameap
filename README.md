# GameAP for TerraMaster TOS

GameAP  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

GameAP 是用于管理专用游戏服务器的自托管控制面板，支持服务器文件、任务和守护进程管理。

- 上游项目：https://gameap.com/
- Docker 镜像：gameap/gameap:4.5
- 官方 Docker 安装：https://docs.gameap.com/install/install_docker.html
- 项目仓库：https://github.com/waskevin/tnas-app-gameap

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 4.5，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

TOS 将面板 HTTP 端口 8025 映射为 10198，将守护进程 gRPC 端口 31718 映射为 10218。使用 SQLite 时，数据库、证书和面板文件均持久化在 `/var/lib/gameap`。

## 配置与数据

- 数据目录：`/var/lib/gameap`。
- 生产部署前必须替换 `AUTH_SECRET` 和 `ENCRYPTION_KEY` 占位值。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 GameAP 上游项目许可证为准。

## 相关链接

- 上游：https://gameap.com/
- 镜像：https://hub.docker.com/r/gameap/gameap


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
