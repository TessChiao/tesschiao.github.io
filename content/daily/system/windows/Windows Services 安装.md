---
type: posts
date: "2026-12-06T12:00:00+08:00"
draft: true
title: "Windows Services 安装"
slug: "windows-services-install"
summary: "使用 WinSW 把程序安装为 Windows 服务"
description: "以 Nginx 为例，说明如何通过 WinSW 编写 xml 配置，把程序安装为 Windows 服务实现开机自启，并整理常用命令。"
categories: ["daily"]
tags: ["Windows", "WinSW"]
isCJKLanguage: true
---

安装指定启动项到 <kbd>Windows Services</kbd>​ 中，这里以 <kbd>Nginx</kbd> 为例

安装 <kbd>Nginx</kbd>​ 到 <kbd>Windows Services</kbd> 中实现开机自启

> [!TIP] 💡 常用方案
>
> - [WinSW](https://github.com/winsw/winsw)
> - [Servy](https://github.com/aelassas/servy) 截止20260409还在更新

‍

## WinSW 安装服务

版本：v3 aplth

1. 下载 WinSW 可执行文件
2. 给 WinSW 可执行文件改名
3. 新建xml文件与可执行文件同名

   eg：

   |-- nginx-service.exe  
   |-- nginx-service.xml

4. [配置WinSW](https://github.com/winsw/winsw/blob/v3/docs/xml-config-file.md)，nginx-service.xml

   ```xml
   <service>
     <!-- 基础配置 -->
     <id>nginx</id>
     <name>Nginx Web Server</name>
     <description>高性能HTTP和反向代理服务器</description>

     <!-- 核心参数 -->
     <workingdirectory>D:\nginx-1.29.0</workingdirectory>

     <!-- 启动模式：Automatic， Manual； default：Automatic -->
     <!-- <startmode>Automatic</startmode> -->

     <!-- 延迟启动 -->
     <!-- <delayedAutoStart>true</delayedAutoStart> -->

     <!-- 启动命令 -->
     <executable>nginx.exe</executable>
     <!-- <startarguments>-p</startarguments> -->

     <!-- 停止命令 -->
     <stopexecutable>nginx.exe</stopexecutable>
     <stoparguments>-s stop</stoparguments>

     <!-- 关闭自动刷新配置 -->
     <autoRefresh>false</autoRefresh>

     <!-- 日志管理 -->
     <logpath>D:\nginx-1.29.0\logs</logpath>
     <!-- mode: append, reset, none; default: append -->
     <!-- <log mode="append" /> -->
     <!-- 滚动模式，按文件大小滚动；keepFiles 最多保留几个文件 -->
     <log mode="roll-by-size">
       <sizeThreshold>10240</sizeThreshold>
       <keepFiles>8</keepFiles>
     </log>
     <!-- 更多模式查看：https://github.com/winsw/winsw/blob/v3/docs/logging-and-error-reporting.md -->

     <!-- 服务恢复策略 -->
     <onfailure action="restart" delay="10 sec"/>
     <!-- <onfailure action="reboot" /> -->

     <!-- 依赖 -->
     <!-- <depend>Eventlog</depend> -->
     <!-- <depend>W32Time</depend> -->
   </service>
   ```

5. 执行安装服务指令就可以了

   ```powershell
   # 安装
   nginx-service.exe install
   ```

‍

## WinSW 常用命令

- install
- uninstall

  如果卸载不了，则可以使用windows命令删除服务

  ```powershell
  # 直接删除服务
  sc.exe delete nginx

  # 卸载后还存在，需要清除注册表信息
  reg delete "HKLM\SYSTEM\CurrentControlSet\Services\nginx" /f
  ```

- start
- stop
- restart
- status
- refresh

  根据xml刷新服务属性

‍
