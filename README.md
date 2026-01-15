# Elixir-Rust Builder

> **High-Performance Build Environment for Elixir, Rust (NIFs/Tauri), and Node.js**

此镜像是一个通用的、功能强大的 **Elixir + Rust 混合开发/构建环境**。

它完美解决了 **Rust NIF (Native Implemented Functions)** 开发、**Tauri** 跨平台构建以及 **Phoenix** 全栈应用中的环境配置痛点。

## 1. 核心应用场景

### 🚀 Rust NIFs 开发 (Rustler)
如果你在 Elixir 项目中使用 **[Rustler](https://github.com/rusterlium/rustler)** 编写高性能 NIFs，此镜像是最佳伴侣：
- **预装 Rust Stable 工具链**：无需在 CI 中重复安装 Rust。
- **预装 C/C++ 编译链**：`clang`, `llvm`, `build-essential` 齐全，编译 Rust 依赖（如 polars, tokenizers）无压力。
- **开箱即用**：`mix compile` 自动触发 Rust 编译，无需额外配置系统库。

### 🖥️ Linux 构建 Windows 应用 (Cross-Compilation)
这是此镜像最强悍的功能之一。它允许你在 Linux (Docker/CI) 环境中直接编译出 **Windows .exe / .msi**。
- **预装 `x86_64-pc-windows-msvc` target**
- **预装 `cargo-xwin`**：处理 MSVC 链接的复杂性。
- **预装 `NSIS`**：Tauri 打包 Windows 安装程序的必选工具。

### ⚡ 全栈 Web & 桌面 (Phoenix + Tauri)
- **Elixir & OTP**：最新的 BEAM 虚拟机环境。
- **Node.js**：处理前端静态资源 (Vite, Webpack, Tailwind)。
- **Zig**：作为强大的 C 交叉编译器，是 Elixir **Burrito** (单文件发布工具) 的核心依赖。

## 2. 包含的工具链详情

该镜像基于轻量级的 `debian:bookworm-slim`，但在工具链上**毫不妥协**：

| 分类 | 组件 | 版本/说明 |
| :--- | :--- | :--- |
| **BEAM** | **Elixir** | 默认 1.17.x (可构建时指定) |
| | **Erlang/OTP** | 默认 27.x (可构建时指定) |
| **Rust** | **Rustc / Cargo** | Stable 最新版 |
| | **Target** | `x86_64-unknown-linux-gnu` (原生)<br>`x86_64-pc-windows-msvc` (Windows 交叉编译) |
| | **Utils** | `cargo-xwin` (MSVC 链接), `cargo-binstall` |
| **Web** | **Node.js** | 默认 v20 (LTS) |
| **Cross** | **Zig** | C/C++ 交叉编译器 (Burrito 依赖) |
| **System** | **NSIS** | Windows Installer 制作工具 (makensis) |
| | **LLVM/Clang** | 现代 C++ 编译环境 |

## 3. 使用方法

### 场景 A: 构建使用 Rust NIF 的 Elixir 项目

```dockerfile
# 替换 <username> 为你的 Docker Hub 用户名
FROM <username>/elixir-rust-builder:latest AS builder

WORKDIR /app

# 缓存依赖
COPY mix.exs mix.lock ./
COPY native/my_nif/Cargo.toml native/my_nif/Cargo.lock ./native/my_nif/

# 下载依赖 (Mix + Cargo)
RUN mix deps.get
# 可以在这里预编译 Rust 依赖以利用缓存

# 编译项目 (自动编译 NIFs)
COPY . .
RUN mix release
```

### 场景 B: 跨平台构建 Tauri/Windows 应用

```dockerfile
# ... 前端构建步骤 ...

# 后端/打包构建
FROM <username>/elixir-rust-builder:latest AS bundler
# ... 
# 使用 cargo-xwin 或 tauri build --target x86_64-pc-windows-msvc
Run cargo tauri build --target x86_64-pc-windows-msvc
```

## 4. 获取与构建

### 只有我可以用吗？
不！此镜像是通用的。你可以直接拉取使用，或者 Fork 本仓库修改 `workflows/build_base_image.yml` 里的版本号来构建适合你团队的版本。

### 自动化构建
本仓库配置了 **GitHub Actions**。
只要在 GitHub Settings 中配置好 `DOCKERHUB_USERNAME` 和 `DOCKERHUB_TOKEN`，手动触发 Workflow 即可生成属于你的 Base Image。

---
*Powerful enough for any Elixir+Rust endeavor.*
