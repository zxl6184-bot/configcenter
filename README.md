# configcenter 开发工作区

第三方接入文档：[公网地址后缀模式与 Go SDK 接入指南](wiki/公网地址后缀模式与Go-SDK接入指南.md)。

> SDK 对外发布库：[configcenter-go-sdk（Azure DevOps）](https://dev.azure.com/Advantech-EBO/WISE-IoT_ProductTeam_B/_git/configcenter-go-sdk)。本地 SDK 开发完成后，分支与 tag 会同步推送到该仓库，供外部使用。

> 本目录是一个 **开发管控工作区**，用于在 Claude Code 中管理 configcenter 服务与 SDK 的开发、构建和发布。本工作区本身不是代码仓库，代码存放在下方两个关联项目中。

---

## 1. 关联项目

| 项目                              | 本地路径                                                   | Git 远端                                                                          | Go Module                                                                     | 说明                                                 |
| --------------------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------- |
| **configcenter（服务端）**  | `/home/wh8199/xiaolin.zhang/gopath/src/configcenter`      | `https://Advantech-EBO@dev.azure.com/Advantech-EBO/IoTSuite/_git/configcenter`  | `configcenter`                                                              | 配置中心服务，负责服务注册与发现、数据库实例统一分配 |
| **configcenter-sdk（SDK）** | `/home/wh8199/xiaolin.zhang/gopath/src/configcenter-sdk` | `https://dev.azure.com/Advantech-EBO/IoTSuite-Core-Component/_git/configcenter` | `dev.azure.com/Advantech-EBO/IoTSuite-Core-Component/_git/configcenter.git` | Go SDK，供各微服务接入配置中心使用                   |
| **configcenter-go-sdk（SDK 对外发布库）** | 同 SDK                                            | `https://dev.azure.com/Advantech-EBO/WISE-IoT_ProductTeam_B/_git/configcenter-go-sdk` | 同上                                                                          | 对外发布库，SDK 的分支与 tag 会同步推送到此仓库      |

### 1.1 版本对应关系

| 维度     | configcenter（服务端）               | configcenter-sdk |
| -------- | ------------------------------------ | ---------------- |
| 本地构建版本 | `2.1.7-alpha11`（Makefile `TAG`） | `v0.18.0` |
| Helm 默认镜像标签 | `2.1.7-alpha12` | — |
| Compose 示例镜像标签 | `2.1.7-alpha12` | — |
| 依赖关系 | 服务端 go.mod 引用 SDK`v0.18.0`    | —               |
| Go 版本  | 1.25.0                               | 1.22             |

> 版本号遵循 Semantic Versioning 2.0.0，管理细则见 `.claude/rules/版本管理规范.md`。

---

## 2. 环境准备

### 2.1 Git 凭据

配置 git 保存账密，克隆/推送时触发一次登录即可：

```bash
git config --global credential.helper store
```

### 2.2 Go 私仓访问

SDK 模块托管在 Azure DevOps 私仓，需要设置 `GOPRIVATE`：

```bash
go env -w GOPRIVATE=dev.azure.com
```

### 2.3 本工作区的 Claude Code 能力

- **规则（rules）**：`.claude/rules/` 下的规范会自动注入每次会话：
  - `git提交规范.md`：提交信息必须英文、遵循 Conventional Commits、一个提交只包含一个功能/修复
  - `多语言规范.md`：README/API 文档/思维链输出用中文，代码注释与 git 提交用英文
  - `版本管理规范.md`：SemVer 2.0.0，版本发布流程、CHANGELOG 维护
  - `知识库规范.md`：团队知识文档维护，`knowledge-doc-standards` skill 的触发入口
- **技能（skills）**：`speckit-*`（规范驱动开发工作流）、`knowledge-doc-standards`（知识库）、`session-handoff`（会话交接）、`weekly-report`（周报）等
- **命令（commands）**：`spec`、`superpowers`

### 2.4 QA 测试环境（SSH）

QA 测试机的 SSH 登录信息（同一份信息也记录在本地 `.env` 中）：

| 项目    | `.env` 变量          | 值                          |
| ------- | -------------------- | --------------------------- |
| 主机 IP | `QA_SSH_HOST`      | `172.21.92.10`            |
| 用户名  | `QA_SSH_USER`      | `ubuntu`                  |
| 密码    | `QA_SSH_PASSWORD`  | `Cherry@123`              |

```bash
set -a; source .env; set +a   # 加载 QA_SSH_* 变量

ssh "${QA_SSH_USER}@${QA_SSH_HOST}"
# 密码：${QA_SSH_PASSWORD}
```

> ⚠️ 上述凭据属于敏感信息，仅限内网测试使用。`.env` 目前未被 `.gitignore` 忽略，提交前请确认不要把本地凭据文件加入版本库。

---

## 3. configcenter 服务端（`/home/wh8199/xiaolin.zhang/gopath/src/configcenter`）

### 3.1 功能简介

解决不同平台（k8s / docker / windows）数据库管理方式不一致、以及微服务地址分散在环境变量中的痛点，提供：

1. 服务注册与发现
2. 跨平台统一管理各服务数据库实例，支持：**Postgres、InfluxDB、MongoDB、RabbitMQ、Redis(Valkey)、Minio、NATS、IoTDB**
3. 支持 SDK 动态注册服务，也支持通过 `services` 配置文件静态注册

### 3.2 目录结构

| 路径                                            | 说明                                        |
| ----------------------------------------------- | ------------------------------------------- |
| `cmd/configcenter`                            | 服务主程序（`main.go` + `config.toml`） |
| `cmd/network`                                 | 网络相关工具                                |
| `pkg/config`                                  | 配置加载                                    |
| `pkg/configcenter`                            | 服务核心逻辑（注册、实例分配等）            |
| `pkg/dotconfig` / `pkg/utils`               | 工具库                                      |
| `charts/` `docker-compose/` `dockerfile/` | 各平台部署编排                              |
| `ip_monitor/`                                 | 主机 IP 监控                                |
| `static/`                                     | 静态资源                                    |

### 3.3 关键配置

- `config.toml`：服务端口（当前 `10087`）、各数据库连接信息、`globalIP`、`dataCenter`、`cluster`、`runningOnLocal` 等
- `services`（JSON）：静态服务列表，含 `routers` 与 `serviceInstances`
- `resourcegroups`（JSON）：资源组，同组服务可共享数据库连线信息
- `publicconfig`：公共配置
- `internal_external_ports.xlsx`：内外网端口映射表
- `.env`：本地数据库连接信息（开发用）

#### Helm 和 Docker Compose 公网地址参数

| 参数 | Helm `values.yaml` | Compose `configcenter.command` | 说明 |
| --- | --- | --- | --- |
| 自动生成 | `values.autoGeneratePublic` | `--configCenter.autoGeneratePublic` | Helm 示例为 `true`，Compose 示例为 `false`。需要自动生成时设为 `true`，手动填写的 `publicAddress` 优先 |
| 地址模式 | `values.isSuffixMode` | `--configCenter.isSuffixMode` | 默认 `false` 为前缀模式，`true` 为后缀模式 |
| 协议 | `values.isSSL` | `--configCenter.isSSL` | 后缀模式中 `true` 使用 HTTPS，`false` 使用 HTTP |
| 网关公网端口 | `values.suffixPort` | `--configCenter.suffixPort` | 后缀模式优先使用显式端口。默认为 `0`，表示 HTTPS 443 或 HTTP 80，默认端口在 URL 中省略 |
| 公网域名 | `values.domain` | `--configCenter.domain`（示例未列出） | 填完整域名。Kubernetes 启动要求填写 |
| 公网 IP | 当前模板未传入 | `--configCenter.globalIP`（示例未列出） | 后缀模式未配置域名时使用，Docker 留空时由服务端探测本机 IP |

开启后缀模式时，将 `autoGeneratePublic` 和 `isSuffixMode` 设为 `true`。例如用 HTTPS 对外提供 8443 端口时，设置 `isSSL=true`、`suffixPort=8443`，并将 `domain` 设为网关域名。

后缀模式的网关公网端口由 `suffixPort` 和 `isSSL` 决定，无需 Excel。路径按 Router 的 `uriPrefix`、Excel 中的 `uriprefix`、Docker 上匹配的 Traefik `PathPrefix` 顺序查找。前缀模式下，Helm 使用 Ingress，Docker 优先取 Excel 的外部端口，缺少映射时查询 Docker 发布端口。

当前 Compose 示例的 `command` 内有一行 NATS 注释，`docker compose config` 解析时会截断其后的启动参数。上表中的 Compose 参数是服务端支持的启动参数。

### 3.4 本地运行

```bash
cd D:\gopath\src\configcenter
go run ./cmd/configcenter
```

> 本地运行前需准备依赖数据库（见 `config.toml` / `.env`），并按需设置 `runningOnLocal = true` 以仅允许 127.0.0.1 访问。

### 3.5 构建

通过 Makefile 构建，镜像仓库与版本号在其中定义：

```bash
cd D:\gopath\src\configcenter
make          # 构建镜像，参考 build.mk
```

当前 Makefile 使用 `TAG=2.1.7-alpha11`、`LIB_VERSION=1.1.7.1-develop` 和 `SDK_VERSION=v0.18.0`。

---

## 4. configcenter SDK（`/home/wh8199/xiaolin.zhang/gopath/src/configcenter-sdk`）

> 对外发布库：[configcenter-go-sdk（Azure DevOps）](https://dev.azure.com/Advantech-EBO/WISE-IoT_ProductTeam_B/_git/configcenter-go-sdk)。本地 SDK 开发完成后，分支与 tag 会同步推送到该仓库，供外部使用。

### 4.1 功能简介

SDK 降低微服务接入配置中心的整合难度，提供：

- **Module（模块）**：代表一个服务，可申请服务实例（数据库）与注册 Router（路由）
- **服务实例类型**：Postgres / MongoDB / Redis / InfluxDB / RabbitMQ / Minio / NATS / Valkey / IoTDB
- **Router**：普通、Dashboard 数据源（`isDashboard`）、Desk（`isPortal`）、MCPGateway（`isMCPServer`）四种
- **订阅服务上下线事件**：`SubscribeEvent` / `UnsubscribeEvent`

### 4.2 目录结构

| 路径                                                   | 说明                                        |
| ------------------------------------------------------ | ------------------------------------------- |
| `pkg/configcenter`                                   | gRPC / protobuf 生成代码                    |
| `pkg/module`                                         | Module 核心逻辑（注册、连接、配置获取）     |
| `dsn` / `connectstring` / `dccs` / `portrange` | DSN 解析、连接串、端口范围等工具            |
| `protos/configcenter`                                | protobuf 定义（`make protobuf` 重新生成） |
| `examples/`                                          | 各场景示例（注册、资源组、订阅、MCP 等）    |
| `wiki/`                                              | 设计文档（如 Redis 连接模式与 DSN 约定）    |

### 4.3 在业务服务中引入 SDK

```bash
go get -u dev.azure.com/Advantech-EBO/IoTSuite-Core-Component/_git/configcenter.git@{branch_or_tag}
go mod tidy
```

> branch_or_tag 为空表示 master；`GOPRIVATE` 需包含 `dev.azure.com`。

---

## 5. 常用开发流程

### 5.1 提交流程

遵循 `.claude/rules/git提交规范.md`：

```
<type>(<scope>): <subject>

[optional body]
```

示例：

```
feat(servicebroker): add NATS service instance support

fix(resourcegroup): prevent nil pointer on missing resource
```

### 5.2 版本发布流程

遵循 `.claude/rules/版本管理规范.md`：

```
1. 更新 CHANGELOG.md（服务端为 version_configcenter.md）
2. 更新 go.mod（如有必要）
3. git tag vX.Y.Z
4. git push origin vX.Y.Z
5. 触发 CI Release 流水线
```

### 5.3 protobuf 重新生成（仅 SDK）

```bash
cd D:\gopath\src\configcenter-sdk
make prepare
make protobuf
```

---

## 6. 常用链接

- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
- [Semantic Versioning 2.0.0](https://semver.org/)
- [Keep a Changelog](https://keepachangelog.com/)

---

## 7. 维护记录

| 日期       | 变更                                       |
| ---------- | ------------------------------------------ |
| 2026-08-18 | 初始化本工作区文档，梳理关联项目与环境准备 |
| 2026-10-21 | 补充 QA 测试环境访问信息（2.4 节）         |
