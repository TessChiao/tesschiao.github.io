---
type: posts # 使用 LoveIt 的文章模板 (目录 / 分享 / 字数统计)
date: "2026-12-06T01:10:02+08:00"
draft: false
title: "Mi-R3g内网穿透"
slug: "index" # URL 用英文，文件名可保留中文
# 特色图片：图片放到 assets/images/<英文名>/featured-image.png，这里填相对 assets/ 的路径
# featuredImage: 'images/example/featured-image.png'
summary: "路由器中配置内网穿透到WAN口"
description: "路由器中配置内网穿透到WAN口"
categories: ["IoT"]
tags: ["Mi-R3G", "花生壳", "Padavan"]
isCJKLanguage: true
---

在路由器中配置内网穿透，穿透到WAN口，这样就可以在外面访问通讯壳了

设备信息：通讯壳(UDX710 v3.4.0) + Mi-R3G(Padavan 固件版本：3.4.3.9-099_25-06-1)

> [!Warning] 注意安全
> 如果不是对外开放的页面，使用完一定要关闭内网穿透

## 反向代理

路由管理地址：192.168.123.1

通讯壳地址：192.168.66.1

建立反向代理把 192.168.66.1 代理到 192.168.123.1 的某个端口

```caddyfile
# 此脚本路径：/etc/storage/app_11.sh
{ # 全局配置
order cgi before respond # 启动 cgi 模块 # 全局配置
order webdav before file_server # 启动 webdav 模块 # 全局配置
admin off # 关闭 API 端口 # 全局配置
} # 全局配置

# 代理到 12321 端口
:12321 {
 reverse_proxy 192.168.66.1:80
}
```

![caddyfile](./04.jpg)

## 花生壳配置

1. 登录路由管理页 -> 扩展功能 -> 内网穿透 -> 花生壳内网版

   ![PHDDNS](./01.png)

2. 打开管理页面，使用SN码登录绑定自己的账号

   **SN码默认密码为admin**

   ![SN Login](./02.jpg)

3. 在花生壳管理平台创建内网穿透配置
   内网主机只能配置和路由管理端同一网段的主机

## 路由器 DDNS 配置

![DDNS Config](./03.png)

**配置成功后就可以在外网访问内网的页面了**
