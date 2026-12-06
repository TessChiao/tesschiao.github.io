---
type: posts
date: "2026-12-06T12:00:00+08:00"
draft: true
title: "Ctrl Space 被占用"
slug: "ctrl-space-occupied"
summary: "通过注册表禁用 Ctrl+Space 切换输入法"
description: "记录 Ctrl+Space 被输入法占用的问题，通过新建并导入注册表文件，禁用中英文输入法的切换快捷键。"
categories: ["misc"]
tags: ["Windows", "输入法"]
isCJKLanguage: true
---

## 禁用Ctrl_Space切换输入法

新建 xxx.reg 文件写入一下内容，管理员执行

```reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Control Panel\Input Method\Hot Keys\00000010]
"Key Modifiers"=hex:00,c0,00,00
"Virtual Key"=hex:ff,00,00,00

[HKEY_CURRENT_USER\Control Panel\Input Method\Hot Keys\00000070]
"Key Modifiers"=hex:00,c0,00,00
"Virtual Key"=hex:ff,00,00,00

[HKEY_USERS\.DEFAULT\Control Panel\Input Method\Hot Keys\00000010]
"Key Modifiers"=hex:02,c0,00,00
"Target IME"=hex:00,00,00,00
"Virtual Key"=hex:ff,00,00,00

[HKEY_USERS\.DEFAULT\Control Panel\Input Method\Hot Keys\00000070]
"Key Modifiers"=hex:02,c0,00,00
"Target IME"=hex:00,00,00,00
"Virtual Key"=hex:ff,00,00,00
```

‍
