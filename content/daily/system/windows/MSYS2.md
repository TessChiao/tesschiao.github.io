---
type: posts
date: "2026-12-06T12:00:00+08:00"
draft: true
title: "MSYS2"
slug: "msys2"
summary: "Windows 上的 MSYS2 开发环境安装与配置"
description: "介绍 MSYS2 的作用，使用 Chocolatey 安装，并说明 msys2、mingw64、ucrt64、clang64 等子系统的区别与包安装方式。"
categories: ["daily"]
tags: ["Windows", "MSYS2"]
isCJKLanguage: true
---

## 简介

MSYS2（Minimal SYStem 2）是一个为 Windows 平台设计的开发环境，旨在提供类 Unix 的工具链和软件包管理功能。它结合了 Cygwin 的 POSIX 兼容层、Arch Linux 的 _pacman_ 包管理器以及 MinGW-w64 的编译工具链，支持原生 Windows 应用的开发和跨平台项目的构建。

## 安装

使用的chocolatey安装工具安装

```powershell
PS choco install msys2
```

安装完成将会在 <kbd>msys2</kbd> 安装目录下看到如下内容：

```powershell
PS D:\ChocolateyTools\msys64> tree.exe -L 1
.
|-- autorebase.bat
|-- clang64
|-- clang64.exe
|-- clang64.ico
|-- clang64.ini
|-- clangarm64
|-- clangarm64.exe
|-- clangarm64.ico
|-- clangarm64.ini
|-- dev
|-- etc
|-- home
|-- mingw32
|-- mingw32.exe
|-- mingw32.ico
|-- mingw32.ini
|-- mingw64
|-- mingw64.exe
|-- mingw64.ico
|-- mingw64.ini
|-- msys2.exe
|-- msys2.ico
|-- msys2.ini
|-- msys2_shell.cmd
|-- opt
|-- tmp
|-- ucrt64
|-- ucrt64.exe
|-- ucrt64.ico
|-- ucrt64.ini
|-- update.log
|-- usr
`-- var
```

## 配置

​<kbd>MSYS2</kbd>​ 包含了<kbd>clang</kbd>​、<kbd>mingw</kbd>​、<kbd>msys2</kbd>​、<kbd>ucrt64</kbd>​ 多个不同的子系统（subsystem）或环境（environment）的 shell 快捷方式，它们代表了 <kbd>MSYS2 </kbd>提供的不同编译工具链和运行时目标。每种环境使用不同的 C 运行时库（CRT）、编译器和 ABI，适用于不同场景。

| 环境名                 | 编译器 | 目标架构 | CRT              | 依赖DLL                              | 是否原生 | 适用场景                     |
| ---------------------- | ------ | -------- | ---------------- | ------------------------------------ | -------- | ---------------------------- |
| ​<kbd>msys2</kbd>      | GCC    | x86_64   | MSYS2<br />POSIX | ​<kbd>msys-2.0.dll</kbd>             | ❌       | 构建脚本、Unix工具           |
| ​<kbd>mingw64</kbd>    | GCC    | x86_64   | MSVCRT           | 无（系统自带）                       | ✅       | 兼容老Windows                |
| ​<kbd>ucrt64</kbd>     | GCC    | x86_64   | UCRT             | ​<kbd>ucrtbase.dll</kbd>(Win10+自带) | ✅       | 现代Windows应用              |
| ​<kbd>clang64</kbd>    | Clang  | x86_64   | UCRT             | ​<kbd>ucrtbase.dll</kbd>             | ✅       | 用Clang编译Windows程<br />序 |
| ​<kbd>clangarm64</kbd> | Clang  | ARM64    | UCRT             | ​<kbd>ucrtbase.dll</kbd>             | ✅       | WindowsARM64应用             |

**可以自行选择在哪个环境里面安装包，每个环境里面都独立自带包管理器**

```powershell
# 在 ucrt64 shell 中
PS pacman -S mingw-w64-ucrt-x86_64-gcc

# 在 clang64 shell 中
PS pacman -S mingw-w64-clang-x86_64-clang
```

**每个环境都有自己的文件夹**：clang64 ****、**** clangarm64 ****、**** mingw32 ****、**** mingw64 ****、**** ucrt64。

✅ **ucrt64**​******环境中安装了******​**gcc**​ ******，那么******​**ucrt64/bin**​******文件夹中就会有******​**gcc可执行文件。**

## 使用

在对应环境安装依赖包后，正常情况下要到对应环境中才可以执行。比如在ucrt64中装了gcc，那么就需要先打开ucrt64.exe 才能执行 gcc命令。

✅ **如果要在powershell中执行，那么就需要添加对应的 bin 目录到环境变量PATH中。**

‍
