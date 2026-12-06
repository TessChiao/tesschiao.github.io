---
type: posts
date: "2026-12-06T12:00:00+08:00"
draft: true
title: "Clash 代理"
slug: "clash-proxy"
summary: "Clash 等代理工具及 Windows 命令行代理设置"
description: "记录 Clash for Windows、FlClash 等代理工具，以及 WinHTTP、WinINet、PowerShell、CMD 下配置命令行代理的方法与生效范围。"
categories: ["daily"]
tags: ["Windows", "Clash", "代理"]
isCJKLanguage: true
---

- [Clash for windows](https://clashforwindows.org/)

  Clash 内核，GitHub删库了，停止更新。作者啥原因没说，有人说去喝茶了。

  本地代理端口默认 7890。

- [FlClash](https://flclash.org/official/)

  本地代理端口默认 7890。

- [v2rayN](https://github.com/2dust/v2rayN)

  V2Ray/Xray 内核的 Windows 图形化客户端，本地代理端口默认 10808。

## 命令行代理

### WinHttp

设置后持久生效（写入系统 WinHTTP 配置）

```bash
# 设置 WinHTTP 代理
netsh winhttp set proxy http://127.0.0.1:10808

# 查看当前代理
netsh winhttp show proxy

# 清除 WinHTTP 代理（如果需要）
netsh winhttp reset proxy
```

### WinINet

修改注册表，重启不会失效（慎用）

```bash
# 设置 WinINet 代理
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v ProxyServer /t REG_SZ /d "http=127.0.0.1:10808;https=127.0.0.1:10808" /f
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v ProxyOverride /t REG_SZ /d "<local>" /f
```

### PowerShell

只对当前窗口生效

```powershell
$Env:http_proxy="http://127.0.0.1:10808";$Env:https_proxy="http://127.0.0.1:10808"
# $Env:all_proxy="socks5://127.0.0.1:10808"
```

### CMD

只对当前窗口生效

```bash
set http_proxy=http://127.0.0.1:10808 & set https_proxy=http://127.0.0.1:10808
# all_proxy="socks5://127.0.0.1:10808"
```

‍
