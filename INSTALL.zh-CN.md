# OpenHands 中文安装与使用指南

这份文档面向想在本地运行 OpenHands 的开发者和体验者，重点覆盖两条最常见的路径：

- 从源码启动本地 GUI
- 使用 Docker 进入开发容器或直接运行

如果你需要更完整的英文开发说明，可以同时参考 [Development.md](./Development.md) 和 [containers/dev/README.md](./containers/dev/README.md)。

## 1. 运行方式怎么选

### 只想尽快跑起来

优先选择：

```bash
make docker-run
```

### 想改代码、调试前后端

优先选择：

```bash
make build
make run
```

### 不想在宿主机安装太多依赖，但又想开发

优先选择：

```bash
make docker-dev
```

进入容器后，再执行常规的 `make build` / `make run` 工作流。

## 2. 环境要求

源码运行通常需要下面这些依赖：

- Python 3.12 或 3.13
- Node.js 22 或更高版本
- Poetry 1.8 或更高版本
- Docker
- `make`

不同系统的详细安装方式请直接看 [Development.md](./Development.md)：

- macOS
- Linux（Ubuntu / Debian）
- Windows WSL

## 3. 从源码安装并运行

### 第一步：克隆仓库

```bash
git clone https://github.com/OpenHands/OpenHands.git
cd OpenHands
```

### 第二步：安装依赖并完成初始化

```bash
make build
```

这个命令会处理大部分初始化工作，包括：

- 检查 Python / Node.js / Poetry / Docker
- 安装后端依赖
- 安装前端依赖
- 安装 pre-commit hooks

### 第三步：启动应用

```bash
make run
```

如果你想分开启动，也可以使用：

```bash
make start-backend
make start-frontend
```

默认情况下：

- 后端在 `http://localhost:3000`
- 前端在 `http://localhost:3001`

## 4. 首次使用怎么配置模型

对于这个仓库里的 V1 Web App，推荐做法是在启动后直接进入网页的 Settings 页面配置模型和 API Key，而不是手改本地配置文件。

如果你在做无界面或 CLI 场景，也可以先生成本地默认配置：

```bash
make setup-config
```

更多模型兼容信息可参考官方文档：

- https://docs.openhands.dev/openhands/usage/llms/llms

## 5. 使用 Docker

## 5.1 直接在 Docker 中开发

```bash
make docker-dev
```

这会构建开发镜像并把当前仓库挂载进容器。进入容器后，你可以像在宿主机上一样执行：

```bash
make build
make run
```

## 5.2 仅用 Docker 运行 OpenHands

```bash
make docker-run
```

如果你没有安装 `make`，可以参考：

```bash
cd ./containers/dev
./dev.sh
```

更多细节见 [containers/dev/README.md](./containers/dev/README.md)。

## 6. 常用命令

```bash
# 完整初始化
make build

# 启动前后端
make run

# 仅启动后端
make start-backend

# 仅启动前端
make start-frontend

# 在 Docker 中开发
make docker-dev

# 使用 Docker 运行
make docker-run

# 生成本地配置
make setup-config
```

## 7. 常见问题

### 7.1 浏览器里打开后，设置接口返回 401

在某些本地或沙箱环境里，继承下来的 `SESSION_API_KEY` 会让 `/api/v1/settings` 请求返回 401。可以先执行：

```bash
unset SESSION_API_KEY
```

然后再重新运行 `make run`。

### 7.2 本地运行时报 `nc: command not found`

说明系统里缺少 `netcat`。在 Debian / Ubuntu 上可以安装：

```bash
sudo apt install -y netcat-openbsd
```

### 7.3 本地 runtime 启动失败，并提示 `duplicate session: test-session`

可以清理掉旧的 tmux 会话：

```bash
tmux -S /tmp/tmux-$(id -u)/default kill-session -t test-session
```

### 7.4 Playwright 浏览器没有装好

如果本地 runtime 需要浏览器支持，可以执行：

```bash
PLAYWRIGHT_BROWSERS_PATH=$HOME/.cache/playwright poetry run playwright install chromium
```

## 8. 推荐的上手顺序

如果你是第一次接触这个仓库，推荐按下面的顺序来：

1. 安装 Python、Node.js、Poetry、Docker
2. 运行 `make build`
3. 运行 `make run`
4. 打开前端页面
5. 在 Settings 页面配置模型(http://host.docker.internal:8327/v1)和 API Key
6. 创建一个简单对话确认服务已经正常工作

## 9. 进一步阅读

- [README.md](./README.md)
- [Development.md](./Development.md)
- [CONTRIBUTING.md](./CONTRIBUTING.md)
- https://docs.openhands.dev/openhands/usage/run-openhands/local-setup
