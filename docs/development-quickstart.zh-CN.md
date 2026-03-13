# New API 开发接入指南

## 1. 文档目标

这份文档面向第一次接触 New API 的开发者，重点回答两个问题：

- 如何最快把项目跑起来
- 本地开发时有哪些前提和坑需要提前知道

如果你只是想先看效果，优先用 Docker Compose。

如果你要改代码、调接口、联调页面，使用源码启动方式。

---

## 2. 先说结论

### 2.1 最快启动方式

推荐直接使用 Docker Compose：

```bash
git clone https://github.com/QuantumNous/new-api.git
cd new-api
docker-compose up -d
```

启动后访问：

```text
http://localhost:3000
```

### 2.2 源码开发前必须知道的两个前提

#### 前提 1：Go 版本要满足 `go.mod`

当前仓库要求：

```text
Go >= 1.25.1
```

如果本地 Go 版本过低，`go run .` 会直接失败。

#### 前提 2：后端启动前必须先有 `web/dist`

这个项目的 Go 主程序通过 `go:embed` 直接嵌入前端构建产物：

- 后端依赖 `web/dist`
- 当前仓库默认不提交 `web/dist`
- 所以源码首次启动前，必须先执行前端构建

也就是说，不能直接在仓库根目录裸执行 `go run .`。

---

## 3. 方式一：Docker Compose 快速启动

这是最快、最稳的方式，适合：

- 先把系统跑起来看看
- 不想先处理本地 Go / Bun 环境
- 希望顺手带上 PostgreSQL 和 Redis

### 3.1 启动命令

```bash
git clone https://github.com/QuantumNous/new-api.git
cd new-api
docker-compose up -d
```

### 3.2 默认会启动什么

`docker-compose.yml` 默认会启动这几个服务：

- `new-api`
- `postgres`
- `redis`

默认映射端口：

- Web/API 服务：`3000`

### 3.3 启动成功后如何验证

浏览器打开：

```text
http://localhost:3000
```

或者检查状态接口：

```bash
curl http://localhost:3000/api/status
```

如果返回中 `success` 为 `true`，说明服务已正常起来。

### 3.4 Docker 方式适合什么场景

- 体验项目
- 验证部署
- 本地联调 API
- 不需要频繁改源码

---

## 4. 方式二：源码本地启动

这是日常开发最常用的方式，适合：

- 改 Go 后端代码
- 改前端控制台
- 调试接口和页面行为

---

## 5. 本地开发环境要求

### 5.1 必需工具

- Go `1.25.1` 或更高版本
- Bun
- Git

### 5.2 可选工具

- Redis
- PostgreSQL 或 MySQL

### 5.3 本地最小依赖

最小可运行组合其实是：

- Go
- Bun
- SQLite

其中 SQLite 是默认数据库，不额外配置 `SQL_DSN` 也能启动。

Redis 在本地最小启动场景里不是强依赖：

- 不设置 `REDIS_CONN_STRING` 时，Redis 会被自动禁用
- 但正式联调或接近生产环境时，仍建议配上 Redis

---

## 6. 源码启动步骤

### 6.1 克隆代码

```bash
git clone https://github.com/QuantumNous/new-api.git
cd new-api
```

### 6.2 准备环境变量

建议先复制一份示例配置：

```bash
cp .env.example .env
```

如果只是本地快速启动，`.env` 可以先保持极简。

推荐最小配置如下：

```env
PORT=3000
DEBUG=true
SESSION_SECRET=local_dev_session_secret_change_me
```

如果你想启用 Redis，再补：

```env
REDIS_CONN_STRING=redis://127.0.0.1:6379/0
CRYPTO_SECRET=local_dev_crypto_secret_change_me
```

如果你想切换到 MySQL 或 PostgreSQL，再补：

```env
SQL_DSN=postgresql://root:123456@127.0.0.1:5432/new-api
```

如果不写 `SQL_DSN`，默认使用 SQLite。

### 6.3 安装前端依赖

项目约定前端优先使用 Bun。

```bash
cd web
bun install
cd ..
```

### 6.4 先构建前端产物

这是源码启动最容易漏掉的一步。

```bash
cd web
bun run build
cd ..
```

执行后会生成 `web/dist`，Go 后端才能正常编译和启动。

### 6.5 下载 Go 依赖

```bash
go mod download
```

### 6.6 启动后端

在仓库根目录执行：

```bash
go run . --log-dir ./logs
```

启动成功后访问：

```text
http://localhost:3000
```

---

## 7. 首次启动后的初始化流程

首次启动后，系统通常会进入初始化向导。

你需要在页面中完成：

- 数据库状态确认
- 管理员账号创建
- 使用模式选择

入口地址通常就是首页：

```text
http://localhost:3000
```

后端对应的初始化接口为：

- `GET /api/setup`
- `POST /api/setup`

如果数据库里还没有初始化记录，前端会自动进入 Setup 流程。

---

## 8. 本地开发时的推荐工作流

### 8.1 后端开发

如果你主要修改 Go 代码，推荐流程：

1. 先执行一次前端构建，生成 `web/dist`
2. 在根目录执行 `go run .`
3. 修改 Go 代码后重启服务

命令示例：

```bash
cd web && bun run build && cd ..
go run .
```

### 8.2 前端开发

这个项目当前的运行形态是：

- Go 服务直接嵌入并提供 `web/dist`
- 后端不是运行时动态代理 Vite 开发产物

这意味着前端改动的最稳妥方式是：

1. 修改 `web/src`
2. 执行 `bun run build`
3. 重启 Go 服务
4. 刷新浏览器验证

命令示例：

```bash
cd web
bun run build
cd ..
go run .
```

如果你只是想单独调页面样式，也可以在 `web/` 目录执行：

```bash
bun run dev
```

但要注意：

- Vite 开发服务默认只代理 `/api`、`/mj`、`/pg`
- 后端主程序依然依赖 `web/dist`
- 当前仓库并没有现成的“后端源码热加载 + 前端 HMR + 主服务代理”的一体化开发脚本

所以从“稳定可用”的角度，仍建议采用“构建前端后再启动 Go 服务”的方式。

---

## 9. 常用运行命令

### 9.1 启动 Docker Compose

```bash
docker-compose up -d
```

### 9.2 停止 Docker Compose

```bash
docker-compose down
```

### 9.3 启动前端开发服务

```bash
cd web
bun run dev
```

### 9.4 构建前端

```bash
cd web
bun run build
```

### 9.5 启动后端

```bash
go run . --log-dir ./logs
```

### 9.6 检查服务状态

```bash
curl http://localhost:3000/api/status
```

---

## 10. 常见问题

### 10.1 `go run .` 直接失败

先看两件事：

- Go 版本是否满足 `1.25.1+`
- 是否已经生成 `web/dist`

这两个问题是最常见原因。

### 10.2 没配数据库能不能跑

可以。

如果不设置 `SQL_DSN`，默认使用 SQLite。

### 10.3 没配 Redis 能不能跑

可以。

如果不设置 `REDIS_CONN_STRING`，Redis 会自动禁用。

### 10.4 为什么我改了前端代码，页面没变化

因为后端读取的是已经构建好的 `web/dist`。

你需要：

1. 重新执行 `bun run build`
2. 重启 Go 服务

### 10.5 为什么前端 `bun run dev` 能打开，但和主服务行为不一致

因为 Vite 开发服务和 Go 主服务不是同一种运行方式：

- Vite 是前端开发服务器
- Go 主服务是实际生产运行入口

某些路由、初始化流程、嵌入资源和跳转行为，以 Go 主服务为准。

### 10.6 首次启动后看不到主页面

优先检查：

- 是否已经完成初始化向导
- `/api/status` 是否正常
- 浏览器是否打开的是 `http://localhost:3000`

---

## 11. 推荐的开发起步顺序

如果你是第一次接触这个项目，推荐按这个顺序来：

1. 先用 Docker Compose 跑起来，确认项目形态
2. 再切到源码方式启动，熟悉本地依赖
3. 阅读 `router/`、`controller/`、`service/`、`model/`、`relay/` 目录
4. 先从渠道管理、Token 管理、Relay 路由三个核心链路入手

---

## 12. 关键目录速览

- `main.go`：程序入口
- `router/`：路由定义
- `controller/`：接口处理层
- `service/`：业务逻辑层
- `model/`：数据库模型与访问
- `relay/`：上游渠道适配与中转核心
- `middleware/`：鉴权、限流、日志、分发
- `web/`：前端控制台
- `docs/`：项目文档

---

## 13. 一句话总结

如果你只想最快跑起来，用 Docker Compose。

如果你要本地开发，记住两件事：

- Go 版本要够新
- 先构建 `web/dist`，再启动 `go run .`
