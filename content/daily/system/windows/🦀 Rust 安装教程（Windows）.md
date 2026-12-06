---
type: posts
date: "2026-12-06T12:00:00+08:00"
draft: true
title: "🦀 Rust 安装教程（Windows）"
slug: "rust-install-windows"
summary: "Windows 下 Rust 工具链的安装与配置"
description: "说明 Rust 在 Windows 上需要链接器，介绍 rustup 安装、RUSTUP_HOME/CARGO_HOME 目录自定义及工具链配置。"
categories: ["daily"]
tags: ["Windows", "Rust"]
isCJKLanguage: true
---

> 适用环境：Windows 10 / 11，PowerShell 或 CMD
>
> **Rust 在 Windows 上编译时需要一个「链接器」来把目标文件拼成 exe/dll**，Windows 没有系统自带 C 链接器，所以 rustup 会提示你装 Visual Studio Build Tools 或 MinGW。**这是 Rust 借 C 工具链的链接器用，不是 Rust 依赖 C++ 语言**。

## 一、安装

默认安装会将 Rust 工具链和 Cargo 包管理器放在用户目录下：

- ​`C:\Users\<用户名>\.rustup`（工具链与配置）
- ​`C:\Users\<用户名>\.cargo`（Cargo 缓存与二进制文件）

### 1.1 指定安装目录

Rustup 允许在安装**之前**通过两个环境变量自定义所有文件的存放位置：

| 变量           | 作用                                        | 默认值                   |
| -------------- | ------------------------------------------- | ------------------------ |
| ​`RUSTUP_HOME` | Rust 工具链与 rustup 配置                   | ​`%USERPROFILE%\.rustup` |
| ​`CARGO_HOME`  | Cargo 缓存、配置及`cargo install`安装的程序 | ​`%USERPROFILE%\.cargo`  |

### 设置环境变量（PowerShell，临时生效）

```powershell
$env:RUSTUP_HOME = "D:\Rust\.rustup"
$env:CARGO_HOME = "D:\Rust\.cargo"
```

> ​**必须在运行** **​`rustup-init.exe`​**​ **之前设置**​，安装器才会使用这些路径。设置后​**不要关闭当前 PowerShell 窗口**，继续在其中执行后续安装命令。

#### 永久生效（可选）

如果希望以后每次打开终端都使用自定义路径，可以在“系统属性 → 环境变量 → 用户变量”中新建上述两个变量，值为你期望的路径。设置后​**重新打开终端**。

### 1.2 安装方式

#### 1.2.1 快速安装

安装`Visual Studio Community installer（Visual Studio MSVC Build Tools）`​、`RustUp`​、`Cargo`​， 如果`Visual Studio Community installer`已安装它会自动跳过

1. 官网下载 [rustup-init.exe](https://static.rust-lang.org/rustup/archive/1.29.1/x86_64-pc-windows-msvc/rustup-init.exe)文件
2. powershell中执行`rustup-init.exe`

   出现提示后输入

   ```powershell
   PS C:\Users\bedla\Downloads> .\rustup-init.exe

   Rust Visual C++ prerequisites

   Rust requires a linker and Windows API libraries but they don't seem to be
   available.

   These components can be acquired through a Visual Studio installer.

   1) Quick install via the Visual Studio Community installer
      (free for individuals, academic uses, and open source).

   2) Manually install the prerequisites
      (for enterprise and advanced users).

   3) Don't install the prerequisites
      (if you're targeting the GNU ABI).

   > 1
   ```

   ‍

   ‍

#### 1.2.2 自定义安装

仅安装Rustup、Cargo，不包含C连接器工具；

**前提：** 本地安装有`MSYS2`​，`Rust`​推荐使用`ucrt64`环境

1. 选3：Don't install the prerequisites (if you're targeting the GNU ABI)
2. 选2：Customize installation
3. 工具链使用：`x86_64-pc-windows-gnu`

```powershell
PS C:\Users\bedla\Downloads> .\rustup-init.exe

Rust Visual C++ prerequisites

Rust requires a linker and Windows API libraries but they don't seem to be
available.

These components can be acquired through a Visual Studio installer.

1) Quick install via the Visual Studio Community installer
   (free for individuals, academic uses, and open source).

2) Manually install the prerequisites
   (for enterprise and advanced users).

3) Don't install the prerequisites
   (if you're targeting the GNU ABI).

>3


Welcome to Rust!

This will download and install the official compiler for the Rust
programming language, and its package manager, Cargo.

Rustup metadata and toolchains will be installed into the Rustup
home directory, located at:

  D:\Rust\.rustup

This can be modified with the RUSTUP_HOME environment variable.

The Cargo home directory is located at:

  D:\Rust\.cargo

This can be modified with the CARGO_HOME environment variable.

The cargo, rustc, rustup and other commands will be added to
Cargo's bin directory, located at:

  D:\Rust\.cargo\bin

This path will then be added to your PATH environment variable by
modifying the PATH registry key at HKEY_CURRENT_USER\Environment.

You can uninstall at any time with rustup self uninstall and
these changes will be reverted.

Current installation options:


    default host tuple: x86_64-pc-windows-msvc
     default toolchain: stable (default)
               profile: default
  modify PATH variable: yes

1) Proceed with standard installation (default - just press enter)
2) Customize installation
3) Cancel installation
>2

I'm going to ask you the value of each of these installation options.
You may simply press the Enter key to leave unchanged.

Default host tuple? [x86_64-pc-windows-msvc]
x86_64-pc-windows-gnu

Default toolchain? (stable/beta/nightly/none) [stable]


Profile (which tools and data to install)? (minimal/default/complete) [default]


Modify PATH variable? (Y/n)
y


Current installation options:


    default host tuple: x86_64-pc-windows-gnu
     default toolchain: stable
               profile: default
  modify PATH variable: yes

1) Proceed with selected options (default - just press enter)
2) Customize installation
3) Cancel installation
>

info: profile set to default
info: setting default host tuple to x86_64-pc-windows-gnu
info: syncing channel updates for stable-x86_64-pc-windows-gnu
info: latest update on 2026-10-15 for version 1.99.1 (58cf8f9c3 2026-10-13)
info: downloading 7 components
        cargo installed                       11.95 MiB                                                                        clippy installed                        4.78 MiB                                                                     rust-docs installed                       23.18 MiB                                                                    rust-mingw installed                        5.24 MiB                                                                      rust-std installed                       27.08 MiB                                                                         rustc installed                       98.55 MiB                                                                       rustfmt installed                        3.16 MiB                                                                 info: default toolchain set to stable-x86_64-pc-windows-gnu

  stable-x86_64-pc-windows-gnu installed - rustc 1.99.1 (58cf8f9c3 2026-10-13)


Rust is installed now. Great!

To get started you may need to restart your current shell.
This would reload its PATH environment variable to include
Cargo's bin directory (D:\Rust\.cargo\bin).

Press the Enter key to continue.
```

‍

#### 1.2.3 仅安装Rust（默认工具链）

仅安装Rustup、Cargo，不包含C链接器工具；默认工具链：`x86_64-pc-windows-msvc`

**前提：** 本地安装有`Visual Studio Community installer`​且已安装`C++`工具

安装命令：

```
winget install Rustlang.Rustup
```

> ⚠️ **注意**：`winget`​ 安装过程会自动弹出 CMD 窗口并初始化 Rustup。由于 Rustup 默认从境外服务器下载，国内网络环境下**速度可能极慢甚至超时**。建议先 `Ctrl+C` 中断安装，配置网络加速后再继续。
>
> 后续安装，因为`stable-x86_64-pc-windows-msvc`前面安装失败了，需要先卸载再重新安装
>
> ```powershell
> # 1. 卸载损坏的 stable 工具链
> rustup toolchain uninstall stable-x86_64-pc-windows-msvc
>
> # 2. 重新安装
> rustup toolchain install stable-x86_64-pc-windows-msvc
>
> # 3. 重新设为默认
> rustup default stable
> ```

### 网络加速

Rust 安装慢的根源有两个：​**Rustup 工具链下载慢**​，以及​**Cargo 依赖（**​**[crates.io](https://crates.io/)**​ **）下载慢**。需要分别处理。

#### 方式一：使用代理（已有可用的代理服务）

Rustup 支持标准代理环境变量，在 PowerShell 中设置后立即生效：

```powershell
# HTTP 代理
$Env:http_proxy="http://127.0.0.1:7890";$Env:https_proxy="http://127.0.0.1:7890"
# $Env:all_proxy="socks5://127.0.0.1:7890"
```

然后**在同一个 PowerShell 窗口**中执行 Rust 安装或修复命令。

> 如果遇到 SSL 协议错误，可以尝试去掉 `http://`​ 或 `https://` 前缀，只保留主机和端口。

#### 方式二：使用国内镜像（无代理时的首选）

#### Rustup 镜像（加速工具链下载）

```
# 使用 rsproxy.cn（实测速度较好）[reference:3]
$env:RUSTUP_DIST_SERVER = "https://rsproxy.cn"
$env:RUSTUP_UPDATE_ROOT = "https://rsproxy.cn/rustup"
```

备选镜像：

```
# 中科大
$env:RUSTUP_DIST_SERVER = "https://mirrors.ustc.edu.cn/rust-static"
$env:RUSTUP_UPDATE_ROOT = "https://mirrors.ustc.edu.cn/rust-static/rustup"

# 清华 TUNA
$env:RUSTUP_DIST_SERVER = "https://mirrors.tuna.tsinghua.edu.cn/rustup"
$env:RUSTUP_UPDATE_ROOT = "https://mirrors.tuna.tsinghua.edu.cn/rustup/rustup"
```

#### Cargo 镜像（加速 `cargo install` 和项目依赖下载）

创建或编辑文件 `%USERPROFILE%\.cargo\config.toml`（如果自定义了 `CARGO_HOME`，则放在 `$CARGO_HOME\config.toml`）：

```toml
[net]
git-fetch-with-cli = true

[source.crates-io]
replace-with = "rsproxy-sparse"

[source.rsproxy-sparse]
registry = "sparse+https://rsproxy.cn/index/"
```

## 二、验证安装

​**关闭当前终端，重新打开一个新的 PowerShell**（确保 PATH 生效），然后运行：

```powershell
rustc --version
cargo --version
```

均能正常输出版本号即表示安装成功。如果使用自定义目录，还可以确认：

```powershell
echo $env:RUSTUP_HOME
echo $env:CARGO_HOME
```

测试工具链是否生效：

1. cargo new hello_ucrt
2. cd hello_ucrt
3. cargo build --verbose
4. .\target\debug\hello_ucrt.exe

```powershell
PS E:\WorkSpaces> cargo new hello_ucrt
    Creating binary (application) `hello_ucrt` package
note: see more `Cargo.toml` keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html
PS E:\WorkSpaces> cd hello_ucrt
PS E:\WorkSpaces\hello_ucrt> cargo build --verbose
   Compiling hello_ucrt v0.1.0 (E:\WorkSpaces\hello_ucrt)
     Running `D:\Rust\.rustup\toolchains\stable-x86_64-pc-windows-gnu\bin\rustc.exe --crate-name hello_ucrt --edition=2024 src\main.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,future-incompat --diagnostic-width=119 --crate-type bin --emit=dep-info,link -C embed-bitcode=no -C debuginfo=2 --check-cfg cfg(docsrs,test) --check-cfg "cfg(feature, values())" -C metadata=95ded07f550cabfc -C extra-filename=-84bdfd5884e69dcc --out-dir E:\WorkSpaces\hello_ucrt\target\debug\deps -C incremental=E:\WorkSpaces\hello_ucrt\target\debug\incremental -L dependency=E:\WorkSpaces\hello_ucrt\target\debug\deps`
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.41s
PS E:\WorkSpaces\hello_ucrt> .\target\debug\hello_ucrt.exe
Hello, world!
```

## 三、卸载

推荐使用官方卸载命令，它会清理工具链并尝试移除 PATH 中的相关条目：

```powershell
rustup self uninstall
```

> 直接删除 `.rustup`​ 和 `.cargo`​ 文件夹虽然“有效”，但会遗留 PATH 环境变量，且 `.cargo\bin`​ 中可能包含通过 `cargo install`​ 安装的其他工具（如 `omena-lsp-server`），删除前请确认是否还需要保留。

‍
