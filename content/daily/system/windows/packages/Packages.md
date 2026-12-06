---
type: posts
date: "2026-12-06T12:00:00+08:00"
draft: true
title: "Packages"
slug: "index" # URL 用英文，文件名可保留中文
summary: "Windows 常用命令行工具 ripgrep、tree、fd、fzf 的安装与用法"
description: "记录在 Windows 上通过 Chocolatey 安装 ripgrep、tree、fd、fzf 等命令行工具，并整理各自的常用命令，方便日常文件搜索与目录查看。"
categories: ["daily"]
tags: ["Windows", "Chocolatey"]
isCJKLanguage: true
---

## ripgrep

[BurntSushi/ripgrep: ripgrep
recursively searches directories for a regex pattern while respecting your
gitignore (github.com)](https://github.com/BurntSushi/ripgrep)

> [!NOTE]
> ripgrep 搜索的内容，fd 搜索的是文件

ripgrep是一个面向行的搜索工具，递归地搜索当前目录的正则表达式模式。默认情况下，ripgrep将尊重gitignore规则，并自动跳过隐藏文件/目录和二进制文件。（要禁用所有自动过滤，可使用 rg -uuu。）ripgrep在Windows、macOS和Linux上具有一流的支持，ripgrep类似于其他流行的搜索工具，如The Silver Searcher、ack和grep。

```powershell
choco install ripgrep
```

▶️ **Use**

```powershell
# 帮助
PS rg -h
# 文件名正则
PS rg --glob '!*.log'
# 搜索内容
PS rg <keyword>
```

## Tree for Windows 1.5.2.2

[Chocolatey Software | Tree for Windows 1.5.2.2](https://community.chocolatey.org/packages/tree#install)

同 Linux Tree命令

```powershell
choco install tree
```

▶️ **Use**

```powershell
# 限制目录层级（这里显示两层）
tree.exe -L 2
```

## fd

[Chocolatey Software | fd 10.2.0](https://community.chocolatey.org/packages/fd), [sharkdp/fd: A simple, fast and user-friendly alternative to 'find' (github.com)](https://github.com/sharkdp/fd)

文件、文件夹搜索，ls可以递归搜索

```powershell
# 安装
choco install fd

# 帮助
fd -h
# 使用
fd name
# 搜文件
fd name --type f
# 搜文件夹
fd name --type d
# 扩展名
fd -e md
# 查询隐藏文件
fd --hidden name
# 伴随命令查询
fd -e md --exec wc -l
```

‍

## fzf

fzf 是一个高效的文件路径搜索工具，有点类似文件vscode中 <kbd>Ctrl P</kbd> 快捷键唤出的搜索。

![PixPin_2026-04-10_14-39-51](./PixPin_2026-04-10_14-39-51-20260410143954-dzqtfgt.gif)
