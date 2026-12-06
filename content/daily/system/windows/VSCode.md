---
type: posts
date: "2026-12-06T12:00:00+08:00"
draft: true
title: "VSCode"
slug: "vscode"
summary: "VSCode 字体、插件与常用配置整理"
description: "整理 VSCode 的 Monaspace 字体、常用与前端插件、ESLint/NeoVim/Vim/Live Server 等配置，以及一份完整的 settings.json。"
categories: ["daily"]
tags: ["Windows", "VSCode"]
isCJKLanguage: true
---

## 字体

### Monaspace

💡[Monaspace](https://github.com/githubnext/monaspace)

GitHub推出的开源等宽字体家族，包含五种风格可选。分别为“Neon（现代风格字体）”、“Argon（人文风格字体）”、“Xenon（衬线风格字体）”、“Radon（手写风格字体）”、“Krypton（机械风格字体）”。

```json
{
  "editor.fontFamily": "Monaspace Xenon Var", // github 等宽字体
  "editor.fontLigatures": "'calt', 'ss01', 'ss02', 'ss03', 'ss04', 'ss05', 'ss06', 'ss07', 'ss08', 'ss09', 'ss10', 'liga'", // 启用变体
  "editor.fontWeight": "400"
}
```

## 插件

### 常用

- **EditorConfig for VS Code**
- **VSCode Neovim**
- **Git Graph**
- Fitten Code : Faster and Better AI Assistant
- TONGYI Lingma

### H5

- **Live Server**
- **CSS Navigation**
- **JavaScript (ES6) code snippets**
- **ESLint**
- Vue (Official)
- UnoCSS
- Tailwind CSS IntelliSense
- Iconify IntelliSense
- WXML - Language Service

## 常用配置

### ESLint

```json
{
  // 保存自动 eslint format
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  }
}
```

### NeoVim

```json
{
  // 开启VIM或者NVIM的时候需要关闭此选项，不然中文输入会有问题，vscode v1.101.0 开始引起的
  // "editor.experimentalEditContextEnabled": false,  // 后面变正式属性了 editContext
  "editor.editContext": false,
  // Neovim
  // disabled neovim plugins (调试是否是插件引起的时候使用)
  // "vscode-neovim.neovimClean": true,
  "vscode-neovim.neovimInitVimPaths.win32": "C:\\Users\\bedla\\AppData\\Local\\nvim\\vscode.lua",
  "extensions.experimental.affinity": {
    "asvetliakov.vscode-neovim": 1
  },
  "vscode-neovim.compositeKeys": {
    "jj": {
      "command": "vscode-neovim.escape",
      "args": []
    }
  }
}
```

### Vim

```json
{
  // 开启VIM或者NVIM的时候需要关闭此选项，不然中文输入会有问题，vscode v1.101.0 开始引起的
  // "editor.experimentalEditContextEnabled": false,  // 后面变正式属性了 editContext
  "editor.editContext": false,
  // vim 配置
  "vim.easymotion": true,
  "vim.incsearch": true,
  "vim.ignorecase": false,
  "vim.useSystemClipboard": true,
  "vim.useCtrlKeys": true,
  "vim.hlsearch": true,
  "vim.replaceWithRegister": true,
  "vim.leader": "<space>",
  "vim.insertModeKeyBindings": [
    {
      "before": ["j", "j"],
      "after": ["<Esc>"]
    }
  ],
  "vim.normalModeKeyBindings": [
    {
      "before": ["<leader>", "%"],
      "commands": ["editor.emmet.action.matchTag"]
    },
    {
      "before": ["<C-k>"],
      "after": ["g", "T"]
    },
    {
      "before": ["<C-j>"],
      "after": ["g", "t"]
    },
    {
      "before": ["Z", "Z"],
      "commands": [":wq"]
    }
  ],
  "vim.handleKeys": {
    "<C-a>": false,
    "<C-f>": false
  },
  "vim.visualModeKeyBindings": [
    {
      "before": [">"],
      "commands": ["editor.action.indentLines"]
    },
    {
      "before": ["<"],
      "commands": ["editor.action.outdentLines"]
    }
  ]
}
```

### Live Server

```json
{
  // Live Server
  "liveServer.settings.proxy": {
    "baseUri": "/extraClient",
    "enable": true,
    "proxyUri": "http://tangfj.csair.com/extraClient"
  },
  "liveServer.settings.root": "/dist",
  "liveServer.settings.useLocalIp": true
}
```

### WXML - Language Service

```json
{
  // Mini Program
  "files.associations": {
    "*.cjson": "jsonc",
    "*.wxss": "css",
    "*.wxs": "javascript"
  },
  "emmet.includeLanguages": {
    "wxml": "html"
  },
  "minapp-vscode.disableAutoConfig": true
}
```

### settings.json

```json
{
  // 禁用AI特性
  "chat.disableAIFeatures": true,
  // 主题配置
  "workbench.iconTheme": "material-icon-theme",
  "workbench.colorTheme": "Default Dark+",
  // 文件删除确认
  "explorer.confirmDelete": false,
  // 默认信任工作区
  "security.workspace.trust.untrustedFiles": "open",
  // 编辑器配置
  "editor.fontSize": 14,
  "editor.fontFamily": "Monaspace Neon Var", // github 等宽字体 /// == -->
  "editor.fontLigatures": "'calt', 'ss01', 'ss02', 'ss03', 'ss04', 'ss05', 'ss06', 'ss07', 'ss08', 'ss09', 'ss10', 'liga'",
  "editor.fontWeight": "400",
  "editor.tabSize": 2,
  "editor.unicodeHighlight.allowedLocales": {
    "zh-hant": true
  },
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "editor.accessibilitySupport": "off",
  // Debug
  "debug.inlineValues": "on",
  // Git
  "git.branchProtection": ["master"],
  "git.autofetch": true,
  "diffEditor.ignoreTrimWhitespace": true,
  // 开启VIM或者NVIM的时候需要关闭此选项，不然中文输入会有问题，vscode v1.101.0 开始引起的
  // "editor.experimentalEditContextEnabled": false,  // 后面变正式属性了 editContext
  "editor.editContext": false,
  // vim 配置
  "vim.easymotion": true,
  "vim.incsearch": true,
  "vim.ignorecase": false,
  "vim.useSystemClipboard": true,
  "vim.useCtrlKeys": true,
  "vim.hlsearch": true,
  "vim.replaceWithRegister": true,
  "vim.leader": "<space>",
  "vim.insertModeKeyBindings": [
    {
      "before": ["j", "j"],
      "after": ["<Esc>"]
    }
  ],
  "vim.normalModeKeyBindings": [
    {
      "before": ["<leader>", "%"],
      "commands": ["editor.emmet.action.matchTag"]
    },
    {
      "before": ["<C-k>"],
      "after": ["g", "T"]
    },
    {
      "before": ["<C-j>"],
      "after": ["g", "t"]
    },
    {
      "before": ["Z", "Z"],
      "commands": [":wq"]
    }
  ],
  "vim.handleKeys": {
    "<C-a>": false,
    "<C-f>": false
  },
  "vim.visualModeKeyBindings": [
    {
      "before": [">"],
      "commands": ["editor.action.indentLines"]
    },
    {
      "before": ["<"],
      "commands": ["editor.action.outdentLines"]
    }
  ],
  // Neovim
  // disabled neovim plugins (调试是否是插件引起的时候使用)
  // "vscode-neovim.neovimClean": true,
  "vscode-neovim.neovimInitVimPaths.win32": "C:\\Users\\bedla\\AppData\\Local\\nvim\\vscode.lua",
  "extensions.experimental.affinity": {
    "asvetliakov.vscode-neovim": 1
  },
  "vscode-neovim.compositeKeys": {
    "jj": {
      "command": "vscode-neovim.escape",
      "args": []
    }
  },
  // Vue - Official
  "[vue]": {
    "editor.defaultFormatter": "Vue.volar"
  },
  // Fittencode
  "fittencode.languagePreference.displayPreference": "zh-cn",
  "fittencode.languagePreference.commentPreference": "zh-cn",
  "fittencode.selection.showCodeLens": false,
  // Mini Program
  "files.associations": {
    "*.cjson": "jsonc",
    "*.wxss": "css",
    "*.wxs": "javascript"
  },
  "emmet.includeLanguages": {
    "wxml": "html"
  },
  "minapp-vscode.disableAutoConfig": true,
  // C++ Evn
  "C_Cpp.default.compilerPath": "c:\\tools\\msys64\\mingw64\\bin\\gcc.exe",
  // Live Server
  "liveServer.settings.proxy": {
    "baseUri": "/extraClient",
    "enable": true,
    "proxyUri": "http://my.csair.com/extraClient"
  },
  "liveServer.settings.root": "/dist",
  "liveServer.settings.useLocalIp": true
}
```

‍
