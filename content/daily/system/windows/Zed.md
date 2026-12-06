---
type: posts
date: "2026-12-06T12:00:00+08:00"
draft: true
title: "Zed"
slug: "zed"
summary: "从 VSCode 迁移到 Zed 的配置与快捷键整理"
description: "介绍 Zed 相比 VSCode 的插件与 Vim 支持差异，整理编辑器基础配置、原生 Vim 功能及常用快捷键。"
categories: ["daily"]
tags: ["Windows", "Zed"]
isCJKLanguage: true
---

一个更加轻量、高性能的编辑器，使用Rust编写。

Zed 是一款使用 Rust 编写的新一代轻量级、高性能代码编辑器。如果你正在考虑从 VSCode 迁移到 Zed，这篇文章为你整理了迁移过程中的注意事项、核心配置以及实用的快捷键设定，帮助你快速上手。

## 📌 从 VSCode 升级前的必读事项

在开始迁移之前，有几个核心差异你需要了解：

1. ​**插件生态差异**：VSCode 的插件无法直接复制到 Zed 中使用。Zed 目前的扩展生态还在完善中（约一千多个），主要侧重于语言支持和主题，与传统意义上的编辑器插件不同。
2. ​**Vim 用户无缝过渡**：如果你之前是在 VSCode 中使用 Neovim 插件，那么迁移到 Zed 会非常顺畅，快捷键习惯基本一致。
3. ​**原生支持 Vim**​：Zed 天生支持 Vim 模式（深度集成），但​**不能安装传统的 Vim 插件**。不过别担心，很多流行的 Vim 插件功能已被原生内置。

## 🧘 Vim 模式与原生集成插件

Zed 的 Vim 模式并非简单的模拟，它已经内置了许多在 Neovim 中非常流行的插件功能，开箱即用：

- ​**vim-surround**​：处理文本周围的括号、引号等符号。支持 `ys`​（添加）、`cs`​（替换）、`ds`​（删除）操作。例如 `cs"'`​ 可将双引号换成单引号，`ds[` 可删除外围的方括号。
- ​**vim-exchange**​：快速交换两段文本。默认快捷键是 `cx`​，配合文本对象使用（如 `cxiw`​ 交换两个单词）。`cxx`​ 交换当前行，`cxc` 清除交换选区。
- ​**vim-commentary**​：快速注释/取消注释。普通模式下 `gcc`​ 切换当前行，可视模式下 `gc` 切换选中区域。
- ​**tree-sitter text objects**​：利用语法树实现更智能的文本对象选择。`iw`​、`aw`​、`ip` 等操作能够感知代码的语法结构（如函数、类、参数），不仅仅是基于空格的文本块。
- ​**其他 Vim 特性**​：`!`​ 操作符（通过外部命令过滤文本）、`g/`​ 和 `v/` 命令（对匹配/不匹配的行执行操作）等也已全面支持。

## ⚙️ 编辑器基础配置

将以下配置加入你的 Zed `settings.json` 文件中。这套配置优化了字体大小、主题跟随系统、面板布局，并默认开启了 Vim 模式及智能大小写搜索。

> **注意**：Zed 的配置文件支持注释（JSONC 格式），你可以保留代码块中的注释。

```jsonc
{
  "ui_font_size": 16,
  "buffer_font_size": 15,
  "theme": {
    "mode": "system",
    "light": "One Light",
    "dark": "One Dark",
  },
  "icon_theme": {
    "mode": "system",
    "light": "Zed (Default)",
    "dark": "Zed (Default)",
  },
  // 面板布局：侧边栏靠左，AI Agent 靠右
  "project_panel": { "dock": "left" },
  "outline_panel": { "dock": "left" },
  "collaboration_panel": { "dock": "left" },
  "git_panel": { "dock": "left" },
  "agent": {
    "dock": "right",
    "favorite_models": [],
    "model_parameters": [],
  },
  // 默认信任所有打开的项目
  "session": {
    "trust_all_worktrees": true,
  },
  // 默认快捷键方案与 Vim 设置
  "base_keymap": "Zed",
  "vim_mode": true,
  "vim": {
    "use_smartcase_find": true, // 搜索智能大小写
    "toggle_relative_line_numbers": true, // 开启相对行号
  },
}
```

## ⌨️ 快捷键高阶配置 (keymap.json)

以下配置主要针对 Vim 模式进行了自定义优化，包括快速退出插入模式、可视模式下的插入调整，以及 Markdown 专属快捷键。

将以下内容加入你的 `keymap.json` 文件：

```jsonc
[
  {
    "context": "Workspace",
    "bindings": {
      // "shift shift": "file_finder::Toggle" // 按需开启
    },
  },
  // ============ 自定义 VIM 快捷键 ============
  {
    // 插入模式下：连按两次 j 快速回到普通模式
    "context": "Editor && vim_mode == insert",
    "bindings": {
      "j j": "vim::NormalBefore",
    },
  },
  {
    // 可视模式下：重新映射插入操作，避免与 Vim 原生按键冲突
    "context": "vim_mode == visual",
    "unbind": {
      "shift-a": "vim::InsertAfter",
      "shift-i": "vim::InsertBefore",
      "g shift-a": "vim::VisualInsertEndOfLine",
      "g shift-i": "vim::VisualInsertFirstNonWhiteSpace",
    },
    "bindings": {
      "m a": "vim::InsertAfter",
      "m i": "vim::InsertBefore",
      "m shift-a": "vim::VisualInsertEndOfLine",
      "m shift-i": "vim::VisualInsertFirstNonWhiteSpace",
    },
  },
  {
    // Markdown 文件非插入模式下：Ctrl+Shift+V 快速打开预览
    "context": "Editor && extension == md && vim_mode != insert",
    "bindings": {
      "ctrl-shift-v": "markdown::OpenPreview",
    },
  },
  // ============ 自定义 VIM 快捷键 ============
]
```

## 🚀 常用高频快捷键速查

为了提升操作效率，建议熟记以下 Zed 高频快捷键：

| 功能分类     | 操作说明                  | 快捷键 (Windows/Linux/Mac 通用) |
| ------------ | ------------------------- | ------------------------------- |
| **面板控制** | 切换标签页 (Tab)          | ​`Ctrl + Tab`                   |
|              | 打开文件管理面板          | ​`Ctrl + Shift + E`             |
|              | 打开 Git 面板             | ​`Ctrl + Shift + G`             |
|              | 打开命令面板              | ​`Ctrl + Shift + P`             |
|              | 打开终端面板              | ​`` Ctrl + ` ``​\|              |
| **文件操作** | 新建文件                  | ​`Ctrl + N`                     |
|              | 删除文件 (在侧边栏选中时) | ​`Delete`                       |
|              | 重命名文件                | ​`F2`                           |
| **搜索替换** | 搜索/替换当前文件         | ​`Ctrl + H`                     |
|              | 搜索项目全局内容          | ​`Ctrl + Shift + H`             |

## 🔌 必装扩展推荐

Zed 的插件（扩展）可以通过内置面板（`Ctrl + Shift + X`）搜索 ID 进行安装。以下是前端开发相关的高频扩展 ID 推荐：

- ​**基础增强**​：`html`​、`css-variables`​、`less`​、`emmet`
- ​**前端框架**​：`nextjs-react-snippets`​、`vue`
- ​**工具支持**​：`live-server`​（本地预览）、`tsgo`（TypeScript 相关支持）
