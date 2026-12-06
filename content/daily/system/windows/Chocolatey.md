---
type: posts
date: "2026-12-06T12:00:00+08:00"
draft: true
title: "Chocolatey"
slug: "chocolatey"
summary: "Windows 包管理器 Chocolatey 的安装与包类型说明"
description: "介绍 Chocolatey 的作用，说明安装前需要配置的 ChocolateyInstall、ChocolateyToolsLocation 等环境变量，并整理安装型、便携式、元包等常见包类型。"
categories: ["daily"]
tags: ["Windows", "Chocolatey"]
isCJKLanguage: true
---

## 简介

[Chocolatey Software | Chocolatey - The package manager for Windows](https://chocolatey.org/)

🎉 一个Windows的包管理工具（软件管理），Chocolatey上面的包由社区提供，版权可能会发生改变。

Chocolatey 是 window 平台的包管理器，类似 node 的 npm 和 mac 的 brew，通过它，可搜索、安装、管理、更新各种各样的软件。特别适合管理一些小众、轻量的开源软件。最重要的是，有些软件需要设置环境变量才能用，而使用 chocolatey 安装，有些软件能自动设置环境变量。对开发者来说，使用一条命令就能搭建开发环境了。

## 配置安装路径

> [!TIP]
> **在安装Chocolatey之前需要先配置安装路径环境变量才可以生效**
>
> **ChocolateyInstall**： chocolatey安装位置
>
> **ChocolateyToolsLocation**： portable 或 shim 工具（如 git, nodejs, python, mysql 等）安装位置，默认为 C:\\tools
>
> **ChocolateyToolsRoot：** package 安装位置，默认：安装到 %ChocolateyInstall%/libs中，msi类的文件可能会安装到 Program Files 文件夹中。

一般地，我们配置 <kbd>ChocolateyInstall</kbd>​ 和 <kbd>ChocolateyToolsLocation</kbd> 环境变量就可以了

## 安装

✅ 个人安装 [Chocolatey Software | Installing Chocolatey](https://chocolatey.org/install?_gl=1*1sq055t*_ga*MjE0NDA2NzYwNS4xNzIxNTU2MjQ3*_ga_0WDD29GGN2*MTcyMTU1NjI0Ny4xLjEuMTcyMTU1NzU2OS4wLjAuMA..#individual)

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

✅ 安装成功提示，安装完成重启 powershell

```powershell
Installing Chocolatey on the local machine
Creating ChocolateyInstall as an environment variable (targeting 'Machine')
  Setting ChocolateyInstall to 'C:\ProgramData\chocolatey'
WARNING: It's very likely you will need to close and reopen your shell
  before you can use choco.
Restricting write permissions to Administrators
We are setting up the Chocolatey package repository.
The packages themselves go to 'C:\ProgramData\chocolatey\lib'
  (i.e. C:\ProgramData\chocolatey\lib\yourPackageName).
A shim file for the command line goes to 'C:\ProgramData\chocolatey\bin'
  and points to an executable in 'C:\ProgramData\chocolatey\lib\yourPackageName'.

Creating Chocolatey CLI folders if they do not already exist.

chocolatey.nupkg file not installed in lib.
 Attempting to locate it from bootstrapper.
PATH environment variable does not have C:\ProgramData\chocolatey\bin in it. Adding...
警告: Not setting tab completion: Profile file does not exist at
'C:\Users\Administrator\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1'.
Chocolatey CLI (choco.exe) is now ready.
You can call choco from anywhere, command line or powershell by typing choco.
Run choco /? for a list of functions.
You may need to shut down and restart powershell and/or consoles
 first prior to using choco.
Ensuring Chocolatey commands are on the path
Ensuring chocolatey.nupkg is in the lib folder
```

## 包类型

| **包类型**                          | **定义与特点**                                                                     | **安装方式**                                   | **卸载行为**                                           | **典型命名/标识**        | **适用场景**                                 | **示例包名**                         |
| ----------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------ | ------------------------ | -------------------------------------------- | ------------------------------------ |
| **安装型包**<br />(Installer-based) | 调用官方 `.exe`​ 或 `.msi` 安装程序，支持静默安装；依赖外部安装逻辑。              | 执行原生安装程序（如 `setup.exe /S`）          | 依赖原程序的卸载机制（通常调用 `msiexec` 或卸载脚本）  | 无特殊后缀（默认类型）   | 需完整功能、系统集成（如注册表、服务）的软件 | ​`googlechrome`​, `firefox`​, `7zip` |
| **便携式包**<br />(Portable)        | 软件为免安装版（绿色软件），解压即用；不写入注册表，不创建系统服务。               | 解压到 `tools\` 目录，可选添加 PATH 或快捷方式 | 直接删除文件夹，干净彻底                               | 常带 `.portable` 后缀    | 快速试用、U盘携带、最小化系统影响            | ​`git.portable`​, `vscode.portable`  |
| **元包**<br />(Meta-package)        | 本身不含软件，仅声明对其他包的依赖；用于批量安装一组相关工具。                     | 安装其依赖的所有子包                           | 卸载元包不影响子包（除非使用 `--remove-dependencies`） | 无固定命名规则，看描述   | 快速搭建开发/工作环境（如前端、数据科学栈）  | ​`web-development`​, `anaconda3`     |
| **扩展包**<br />(Extension)         | 提供 PowerShell 函数或 Chocolatey 内部增强功能，供其他包调用；不安装用户可见软件。 | 注册函数到 Chocolatey 环境                     | 通常保留（因被其他包依赖）                             | 常带 `.extension` 后缀   | 为其他包提供通用安装逻辑（如自动处理 PATH）  | ​`chocolatey-core.extension`         |
| **私有/内部包**<br />(Private)      | 由企业或个人在私有源（如本地文件夹、Nexus）中维护；可基于上述任一类型构建。        | 与对应类型一致（安装型/便携式等）              | 与对应类型一致                                         | 自定义命名（无统一规范） | 内部工具分发、合规软件部署、定制化安装脚本   | ​`company-internal-tool`​, `myapp`   |
