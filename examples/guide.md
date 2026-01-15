# Phoenix 项目 Docker 开发环境指南

本指南介绍如何使用 Docker 容器化你的 Phoenix 开发环境，彻底解决 Windows/WSL 路径问题、原生依赖编译问题（如 NIFs），并实现环境的一致性。

## 适用场景

*   Windows 用户开发 Elixir/Phoenix 项目，希望避免 WSL 的文件系统性能问题或权限问题。
*   需要编译 Rust NIFs (如 Explorer, MDEx 等) 但本地环境配置困难。
*   团队成员使用不同的操作系统，需要统一开发环境。
*   **需要打包桌面应用** (使用 Burrito/Tauri) 并希望构建环境与生产一致。

## 核心架构

该方案包含三个核心组件：

1.  **基础镜像 (`Dockerfile.base`)**: 包含系统级依赖（Elixir, Erlang, Rust, Node.js, CMake, NSIS 等）。这个镜像构建一次，很久不用变。
2.  **开发镜像 (`Dockerfile.dev`)**: 基于基础镜像，配置开发所需的工具（如 inotify-tools 用于热重载）。
3.  **Docker Compose (`docker-compose.yml`)**: 编排服务，并处理**文件挂载**和**隔离**。

### 关键技术点：Volume 隔离

在 Windows/WSL 上使用 Docker 最头疼的是 `_build` 和 `deps` 目录。Linux 容器编译出来的二进制文件无法在 Windows 上运行，反之亦然。如果不隔离，本地 Mix 命令和容器内 Mix 命令会互相打架。

我们的 `docker-compose.yml` 使用了 Volume 挂载技术，将容器内的以下目录屏蔽（隔离）于宿主机之外：

*   `/app/_build`
*   `/app/deps`
*   `/app/assets/node_modules`

这意味着：**容器内的依赖和编译产物完全独立存在于 Docker Volume 中，不会出现在你的本地项目文件夹里。**

## 1. 准备文件

### A. Dockerfile.base (构建基础环境)

这是最重的一步，包含了所有工具链。

```dockerfile
# Dockerfile.base
ARG ELIXIR_VERSION=1.17.3
ARG OTP_VERSION=27.2.3
ARG DEBIAN_VERSION=bookworm-20250203-slim

FROM node:20-bookworm-slim AS node-source

FROM docker.io/hexpm/elixir:${ELIXIR_VERSION}-erlang-${OTP_VERSION}-debian-${DEBIAN_VERSION} AS base

# 安装系统依赖 (根据项目需要调整)
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential git curl gnupg p7zip-full ca-certificates \
    inotify-tools clang lld llvm pkg-config libssl-dev \
    && rm -rf /var/lib/apt/lists/*

# 安装 Node.js
COPY --from=node-source /usr/local/bin /usr/local/bin
COPY --from=node-source /usr/local/lib/node_modules /usr/local/lib/node_modules

# (可选) 安装 Rust - 如果你的项目包含 Rust NIFs
ENV RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/usr/local/cargo \
    PATH=/usr/local/cargo/bin:$PATH 
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain stable

# Elixir 基础配置
WORKDIR /app
RUN mix local.hex --force && mix local.rebar --force
```

### B. Dockerfile.dev (开发定义)

```dockerfile
# Dockerfile.dev
# 引用刚才构建的 base 镜像
FROM my_project_base:latest

ENV MIX_ENV=dev
WORKDIR /app

# 暴露 Phoenix 端口
EXPOSE 4000

# 默认启动命令
CMD ["mix", "phx.server"]
```

### C. docker-compose.yml (运行编排)

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    container_name: my_project_dev
    ports:
      - "4000:4000"
    environment:
      - MIX_ENV=dev
      - PHX_SERVER=true
      - PHX_HOST=0.0.0.0 # 必须监听 0.0.0.0
    volumes:
      # 1. 挂载代码：本地修改实时同步到容器
      - .:/app
      
      # 2. 隔离依赖：这些目录仅存在于容器内，不映射回宿主机
      # 防止 Windows/Linux 二进制冲突
      - app_build:/app/_build
      - app_deps:/app/deps
      - app_node_modules:/app/assets/node_modules
      
    # 启动时自动安装依赖
    command: >
      sh -c "mix deps.get && 
             mix ecto.migrate && 
             npm install --prefix assets && 
             mix phx.server"
    
    # 允许交互
    tty: true
    stdin_open: true

volumes:
  app_build:
  app_deps:
  app_node_modules:
```

## 2. 使用指南

### 第一步：构建基础镜像 (一次性)

```powershell
# 将 my_project_base 替换为你喜欢的名字
docker build -f Dockerfile.base -t my_project_base:latest .
```

### 第二步：启动开发环境

```powershell
docker-compose up
```

首次运行时，Docker 会自动：
1.  构建 `Dockerfile.dev`
2.  拉取 Hex 依赖 (`mix deps.get`)
3.  编译项目
4.  运行数据库迁移
5.  启动 Phoenix 服务器

等待看到 `ExampleWeb.Endpoint http://0.0.0.0:4000` 字样后，即可在浏览器访问。

### 常用操作

**Q: 如何运行 mix 命令？(比如创建 Migration)**

A: 不要直接在本地终端运行，要进入容器运行，或者通过 `exec` 运行。

```powershell
# 方式 1: 直接执行命令
docker-compose exec app mix ecto.gen.migration add_posts_table

# 方式 2: 进入 shell (推荐)
docker-compose exec app bash
# 现在你在容器里了，可以随意运行：
# mix compile
# mix test
# iex -S mix phx.server
```

**Q: 我安装了新的 Hex 包，但提示找不到？**

A: 因为依赖在容器里。如果 mix.exs 变了，容器虽然会尝试自动安装，但有时为了稳妥，你可以重启一下：
```powershell
docker-compose restart
```
或者手动更新：
```powershell
docker-compose exec app mix deps.get
```

**Q: VS Code 还是满屏报错怎么办？**

A: 这是唯一的副作用。因为 `deps` 文件夹在本地是空的（都在容器 Volume 里），VS Code 的 Elixir LS 插件扫描不到代码，就会报错。
**解决方案**：
推荐使用 **VS Code Remote - Containers (Dev Containers)** 插件。
1.  安装插件。
2.  在项目根目录创建 `.devcontainer/devcontainer.json`。
3.  使用 "Reopen in Container"。
这样 VS Code 也就运行在容器里了，完美识别所有依赖。

## 3. 进阶：打包与发布

如果你还想利用这套环境进行打包（如 Burrito/Tauri），可以参考 `Dockerfile.quick` 模式：

1.  使用 `Dockerfile.base` 作为环境。
2.  COPY 代码进去。
3.  执行 `mix release`。
4.  COPY 产物出来。


这保证了你的发布包和你的开发环境是完全一致的 OS 环境。

## 4. 进阶：多版本环境管理

`Dockerfile.base` 设计为通用的，支持通过构建参数 (`--build-arg`) 指定 Elixir、OTP 和 Node.js 的版本。这对于需要在本地维护多个项目（旧项目用旧 Elixir，新项目用新 Elixir）非常有用。

### 构建特定版本的镜像

你可以构建并打上带有版本的 tag，方便区分：

```powershell
# 构建 Elixir 1.17 + OTP 27 + Node 20
docker build -f Dockerfile.base \
  --build-arg ELIXIR_VERSION=1.17.3 \
  --build-arg OTP_VERSION=27.2.3 \
  --build-arg NODE_VERSION=20 \
  -t phoenix_base:e1.17-otp27-n20 .

# 构建 Elixir 1.14 + OTP 25 + Node 18 (用于旧项目)
docker build -f Dockerfile.base \
  --build-arg ELIXIR_VERSION=1.14.5 \
  --build-arg OTP_VERSION=25.3.2.2 \
  --build-arg NODE_VERSION=18 \
  -t phoenix_base:e1.14-otp25-n18 .
```

### 在项目中使用指定版本

在项目的 `Dockerfile.dev` 中，你可以直接引用刚才构建的特定 tag：

```dockerfile
# Dockerfile.dev
FROM phoenix_base:e1.14-otp25-n18

ENV MIX_ENV=dev
# ...
```


这样你就可以在同一台机器上轻松切换和管理不同技术栈组合的开发环境，而互不干扰。

## 5. 云端构建与共享 (GitHub Actions)

为了避免在每台新机器上都编译 10 分钟的基础镜像，我们增加了一个 GitHub Action 流程来自动构建并推送到 GitHub Container Registry (GHCR)。这是免费且公开的。

### 1. 触发构建

1.  进入 GitHub 仓库页面 -> **Actions**。
2.  选择 **Build & Push Base Image**。
3.  点击 **Run workflow**。
4.  你可以输入指定的 Elixir/Node 版本。
5.  构建完成后，镜像会出现在 GitHub 首页右侧的 Packages 栏目中。

### 2. 本地使用云端镜像

构建完成后，你不需要 `docker build -f Dockerfile.base ...` 了，直接修改 `Dockerfile.dev` 或 `Dockerfile.quick`：

```dockerfile
# 将 my_project_base 替换为你的云端镜像地址
# 注意：GitHub 用户名和项目名必须小写
FROM ghcr.io/你的用户名/你的项目名_base:latest

# 或者指定具体版本
# FROM ghcr.io/你的用户名/你的项目名_base:e1.17-otp27-n20
```

### 3. 拉取镜像

```powershell
docker pull ghcr.io/你的用户名/你的项目名_base:latest
```

这样，无论你换到哪台机器（Windows, Mac, Linux），只要有 Docker，几秒钟就能拉取好完整的开发/构建环境。
