---
type: posts
date: "2026-12-06T12:00:00+08:00"
draft: true
title: "PowerShell"
slug: "powershell"
summary: "Windows PowerShell 5.1 的版本、模块与包管理"
description: "说明 Windows PowerShell 5.1 与 CMD、PowerShell 7+ 的区别，并整理 PackageProvider、Module 的安装卸载命令和 Pscx 扩展。"
categories: ["daily"]
tags: ["Windows", "PowerShell"]
isCJKLanguage: true
---

这里的 PowerShell 指的是 **Windows PowerShell 5.1，** 也就是Windows 10+系统自带的 Windows PowerShell，不是真正的 PowerShell 7+

```powershell
PS C:\Users\bedla> $PSVersionTable.PSVersion

Major  Minor  Build  Revision
-----  -----  -----  --------
5      1      26100  7462
```

| 特性               | CMD              | Windows PowerShell   | PowerShell (7+)            |
| ------------------ | ---------------- | -------------------- | -------------------------- |
| 类型               | 命令行解释器     | Shell + 脚本语言     | Shell + 脚本语言（跨平台） |
| 基础               | DOS/Win32 API    | .NET Framework       | .NET (Core/5+)             |
| 输出格式           | 纯文本           | .NET 对象            | .NET 对象                  |
| 跨平台             | ❌ 仅 Windows    | ❌ 仅 Windows        | ✅ Windows/Linux/macOS     |
| 脚本扩展名         | ​`.bat`​, `.cmd` | ​`.ps1`              | ​`.ps1`                    |
| 现代化程度         | 低               | 中（已停止功能更新） | 高（活跃开发）             |
| 是否推荐新项目使用 | ❌               | ⚠️ 仅限维护旧脚本    | ✅ 强烈推荐                |

## PackageProvider

用于安装和管理 PowerShellGet 包（包括模块）的基础组件

**查看所有已安装的 provider**

```powershell
PS Get-PackageProvider
```

**安装 provider**

```powershell
PS Install-PackageProvider -Name
```

**卸载已安装的 provider**

```powershell
# -Name: 指定要卸载的 PackageProvider 名称。
# -Force: 强制卸载 PackageProvider，即使它正在被使用。
PS Uninstall-PackageProvider -Name NuGet -Force
```

## Module

[PowerShell Gallery | Packages:](https://www.powershellgallery.com/packages) 可以搜索packages下载安装

**查看已安装模块**

```powershell
PS Get-InstalledModule
```

**安装模块**

```powershell
# -AllowClobber 允许覆盖现有命令
PS Install-Module -Name Pscx -AllowClobber
```

**卸载已安装模块**

```powershell
# -Name Pscx: 指定要卸载的模块名称。
# -Force: 强制卸载模块，即使模块正在使用也会卸载。
PS Uninstall-Module -Name Pscx -Force
```

## Packages、Modules

- ### Pscx Module

  [Pscx/Pscx: PowerShell Community Extensions module repository (github.com)](https://github.com/Pscx/Pscx)

  Pscx-PowerShell社区扩展，此PowerShell模块旨在为社区成员表示感兴趣的PowerShell提供一组广泛有用的附加cmdlet、提供程序、别名、过滤器、函数和脚本

  1. show-tree

     ```powershell
     # 类似 tree.exe, 类似
     PS show-tree ./ -Depth 1
     ```

‍
