---
type: posts
date: "2026-12-06T12:00:00+08:00"
draft: true
title: "Windows 安装"
slug: "windows-install"
summary: "Windows 系统下载、安装与激活"
description: "整理 Windows 镜像下载渠道、PE/UltraISO/Rufus/Ventoy 等安装方式，以及使用 MAS 激活的说明。"
categories: ["daily"]
tags: ["Windows", "系统"]
isCJKLanguage: true
---

## 下载

- 官方下载：[Windows 10 (microsoft.com)](https://www.microsoft.com/zh-cn/software-download/windows10)
- MSDN，I tell you 下载： [MSDN, 我告诉你 - 做一个安静的工具站](https://msdn.itellyou.cn/)

- massgravel渠道下载：[Microsoft Activation Scripts | MAS](https://massgrave.dev/)

- 系统库下载：[MSDN系统库－致力于原版windows生态服务](https://www.xitongku.com/)

‍

## 安装

使用PE镜像安装：

- [微PE工具箱 - 超好用的装机维护工具](https://www.wepe.com.cn/)
- [HotPE - 一个纯净、强大、优雅的PE工具箱](https://www.hotpe.top/)
- [FirPE Project - 也许是最适合年轻人使用的第三方WinPE](https://www.firpe.cn/?sid=U3FOqN)

直接刻录ISO镜像文件到U盘安装

- [UltraISO - The Ultimate ISO CD/DVD Image Utility](https://www.ultraiso.com/)
- [Rufus - 轻松创建 USB 启动盘](https://rufus.ie/zh/)

使用Ventoy构建多种安装方式

- [Ventoy](https://www.ventoy.net/cn/)

  简单来说，Ventoy是一个制作可启动U盘的开源工具。  
  有了Ventoy你就无需反复地格式化U盘，你只需要把 ISO/WIM/IMG/VHD(x)/EFI 等类型的文件直接拷贝到U盘里面就可以启动了，无需其他操作。  
  你可以一次性拷贝很多个不同类型的镜像文件，Ventoy 会在启动时显示一个菜单来供你进行选择 (参见 [截图](https://www.ventoy.net/cn/screenshot.html))。  
  你还可以在 Ventoy 的界面中直接浏览并启动本地硬盘中的 ISO/WIM/IMG/VHD(x)/EFI 等类型的文件。  
  Ventoy 安装之后，同一个U盘可以同时支持 x86 Legacy BIOS、IA32 UEFI、x86\_64 UEFI、ARM64 UEFI 和 MIPS64EL UEFI 模式，同时还不影响U盘的日常使用。  
  Ventoy 支持大部分常见类型的操作系统 （Windows/WinPE/Linux/ChromeOS/Unix/VMware/Xen ...）

‍

## 激活

建议使用MAS激活。

[massgravel/Microsoft-Activation-Scripts: Open-source Windows and Office activator featuring HWID, Ohook, TSforge, and Online KMS activation methods, along with advanced troubleshooting.](https://github.com/massgravel/Microsoft-Activation-Scripts)

‍
