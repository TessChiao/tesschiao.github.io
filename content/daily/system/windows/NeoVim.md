---
type: posts
date: "2026-12-06T12:00:00+08:00"
draft: true
title: "NeoVim"
slug: "neovim"
summary: "Windows 下 NeoVim + LazyVim 的安装与配置"
description: "整理 NeoVim、Lua、Luarocks 的安装，LazyVim 的前置要求与配置，以及 VSCode-Neovim 插件的集成方法和常用 Lua 配置。"
categories: ["daily"]
tags: ["Windows", "NeoVim"]
isCJKLanguage: true
---

## NeoVim

### 安装

[Install - Neovim](https://neovim.io/doc/install/)

根据官方网站安装就好了，很简单

## Lua

### 安装

两种安装方式可选

- #### [lua for windows](https://github.com/rjpcomputing/luaforwindows)

  安装 <kbd>Lua 5.1.5</kbd>​ 版本，安装程序会自动添加到环境变量 <kbd>Path</kbd> 。

  安装完成后就可以直接执行 <kbd>Lua</kbd> 了

- #### Chocolatey

  使用 <kbd>Chocolatey</kbd> 安装 lua for windows

  ```powershell
  PS choco install lua
  ```

## Luarocks

使用 <kbd>Lua for windows</kbd>​ 安装 <kbd>Lua</kbd>​ 也会自动安装 <kbd>luarocks</kbd> 包管理工具。

但是这里安装 <kbd>luarocks</kbd>​ 可执行文件是 <kbd>bat</kbd> 文件，导致在 NeoVim 中不可执行。

在NeoVim中一般是使用<kbd>vim.loop.spawn()</kbd>​执行命令不能执行 <kbd>bat</kbd> 文件。

‼️**如果还想使用Lua所自带的luarocks，那么就需要把bat转为exe文件**

使用choco自带的shimgen.exe工具可以把bat转为exe，在choco安装目录的tools文件夹中。

```powershell
# shimgen 的入参output必须是一个相对路径，而且是基于shimgen所在目录的相对路径
PS D:\ChocolateyInstall\tools\shimgen.exe --path="C:\Program Files (x86)\Lua\5.1\luarocks.bat" -output="../bin/luarocks.exe"
```

这时候就可以生成一个<kbd>D:\ChocolateyInstall\bin\luarocks.exe</kbd>​文件，这样在<kbd>neovim</kbd>中就可以使用了。

### 官网安装

- #### 独立安装 luarocks

  下载地址：[luarocks.github.io/luarocks/releases/](https://luarocks.github.io/luarocks/releases/)

  已经安装有Lua了直接下载单luarocks单文件版本，解压后里面有个luarocks.exe文件，把luarocks所在目录配置到PATH环境变量就可以了。

- #### 安装多合一版本（Lua+luarocks）

  安装配置文档：[luarocks/docs/installation_instructions_for_windows.md at main · luarocks/luarocks](https://github.com/luarocks/luarocks/blob/main/docs/installation_instructions_for_windows.md)

  ‼️安装多合一版本，则还需要一个C编译器，可以使用 [MSYS2](/daily/system/windows/msys2/) 安装

  已安装有Lua同样可以使用多合一版本安装luarocks

  ```powershell
  # /P 可以设置安装位置
  PS install.bat /P D:\LuaRocks
  ```

### Chocolatey安装

choco中只有v2.4.4版本，最新v3+

```powershell
PS choco install luarocks
```

这样安装luarocks也会生成shim luarocks.exe文件，neovim中可以使用

## LazyVim

LazyVim是一个由lazy. nvim提供支持的Neovim设置[💤](https://github.com/folke/lazy.nvim) 以便轻松自定义和扩展您的配置。

[🚀 Getting Started | LazyVim](https://www.lazyvim.org/)

⚠️ 不用预先安装lazy.nvim

🔥 将您的Neovim转变为成熟的IDE

💤 使用lazy. nvim轻松自定义和扩展您的配置

🚀 非常快

🧹 选项、autocmd和keymap的正常默认设置

📦 带有丰富的插件预配置和准备使用

### 前置要求

- Neovim \>\= **0.11.2** (needs to be built with ​**LuaJIT**)
- Git \>\= **2.19.0** (for partial clones support)
- a [Nerd Font](https://www.nerdfonts.com/)(v3.0 or greater) _**(optional, but needed to display some icons)**_

  ```powershell
  # chocolatey 安装
  PS choco install nerd-fonts-hack -y
  ```

- [lazygit](https://github.com/jesseduffield/lazygit) _**(optional)**_
- **tree-sitter-cli** and a **C** compiler for `nvim-treesitter`​. See [here](https://github.com/nvim-treesitter/nvim-treesitter/tree/main?tab=readme-ov-file#requirements)

  C compiler 可以使用 [MSYS2](/daily/system/windows/msys2/) 安装

  ```powershell
  # chocolatey 安装
  PS choco install tree-sitter -y
  # 或者 npm/pnpm/yarn 安装
  PS npm i -g tree-sitter
  ```

- **curl** for [blink.cmp](https://github.com/Saghen/blink.cmp) **(completion engine)**
- for [fzf-lua](https://github.com/ibhagwan/fzf-lua) _**(optional)**_

  - **fzf**: [fzf](https://github.com/junegunn/fzf) **(v0.25.1 or greater)**

    ```powershell
    # choco install
    PS choco install fzf -y
    ```

  - **live grep**: [ripgrep](https://github.com/BurntSushi/ripgrep)

    ```powershell
    # choco install
    PS choco install ripgrep -y
    ```

  - **find files**: [fd](https://github.com/sharkdp/fd)

    ```powershell
    # choco install
    PS choco install fd -y
    ```

- a terminal that support true color and ​*undercurl*:

  - [kitty](https://github.com/kovidgoyal/kitty) _**(Linux & Macos)**_
  - [wezterm](https://github.com/wez/wezterm) _**(Linux, Macos & Windows)**_
  - [alacritty](https://github.com/alacritty/alacritty) _**(Linux, Macos & Windows)**_
  - [iterm2](https://iterm2.com/) _**(Macos)**_
  - [ghostty](https://ghostty.org/) _**(Linux, Macos & Windows)**_

### 安装配置

[🛠️ Installation | LazyVim](https://www.lazyvim.org/installation)

官方的给的安装很简单，把github仓库拉下来覆盖本地nvim配置就完事了，重要是满足前置要求。

🌐 LazyVim配置文件，都在 <kbd>nvim/lua</kbd>文件夹下面

- ​<kbd>config/options.lua</kbd> 覆盖LazyVim配置
- ​<kbd>config/autocmds.lua</kbd> 自动执行配置
- ​<kbd>config/keymaps.lua</kbd> 按键配置

‍

✅ 在nvim中单独配置，C compiler 路径（我不想在Windows PATH 直接配置，指定Unix环境的bin路径，比如：<kbd>ucrt64</kbd>）

```lua
-- config/options.lua

-- options.lua 中配置 ucrt64 bin 目录到 vim $path 中，这里vim.env.ChocolateyToolsLocation为Windows环境变量ChocolateyToolsLocation，因为我msys2是用choco安装的
if vim.fn.has("win32") == 1 then -- 判断是否window环境
  -- 尝试从环境变量获取 MSYS2 路径
  local msys_root = vim.env.ChocolateyToolsLocation
  if not msys_root or msys_root == "" then
    -- 回退到默认路径
    msys_root = "C:\\tools"
  end
  local ucrt64_bin = msys_root .. "\\msys64\\ucrt64\\bin"
  vim.env.PATH = ucrt64_bin .. ";" .. vim.env.PATH
end
```

‍

⚠️如果在安装 <kbd>snacks.nvim</kbd> 的时候出错了，提示 git clone timeout，可以先关闭nvim再到nvim-data/lazy目录去用 git clone 下来重新打开nvim就可以了。

```powershell
PS cd "~/AppData/Local/nvim-data/lazy"
PS git clone https://github.com/folke/snacks.nvim.git
```

‍

‼️Nvim 在[Powershell](/daily/system/windows/powershell/)中执行的话，nerd-fonts 字体是不生效的。就是首页的图标不会展示，需要设置powershell的显示字体才行，如果是在Windows终端中运行就配置终端字体。

‍

```lua
-- config/options.lua

-- 配置默认字体，在Neovim GUI软件中可用到
vim.o.guifont = "Hack Nerd Font Mono:h12"
```

### 常用配置

#### options.lua

```lua
local opt = vim.opt
-- 不忽略大小写
vim.opt.ignorecase = false
-- 关闭智能大小写
vim.opt.smartcase = false
-- 关闭拼写检查
opt.spell = false
-- vim 没有中文拼写检查文件：https://ftp.nluug.nl/pub/vim/runtime/spell
-- opt.spelllang = { "zh_hans" }
```

#### keymaps.lua

```lua
-- local map = vim.keymap.set
local map = LazyVim.safe_keymap_set

map("i", "jj", "<esc>")

-- 模拟 replaceWithRegister 插件
local function replace_with_register()
  -- 基础替换映射
  local mappings = {
    -- 普通模式
    n = {
      ["grr"] = "VP",
      ["griw"] = "viwP",
      ["griW"] = "viWP",
      ["gris"] = "visP",
      ["grip"] = "vipP",
      ["gri["] = "vi[P",
      ["gri]"] = "vi]P",
      ["gri("] = "vi(P",
      ["gri)"] = "vi)P",
      ["gri{"] = "vi{P",
      ["gri}"] = "vi}P",
      ['gri"'] = 'vi"P',
      ["gri'"] = "vi'P",
      ["gri`"] = "vi`P",
      ["gri<"] = "vi<P",
      ["gri>"] = "vi>P",
      ["grit"] = "vitP",
      ["grib"] = "vibP",

      -- 包含边界
      ["graw"] = "vawP",
      ["graW"] = "vaWP",
      ["gras"] = "vasP",
      ["grap"] = "vapP",
      ["gra["] = "va[P",
      ["gra]"] = "va]P",
      ["gra("] = "va(P",
      ["gra)"] = "va)P",
      ["gra{"] = "va{P",
      ["gra}"] = "va}P",
      ['gra"'] = 'va"P',
      ["gra'"] = "va'P",
      ["gra`"] = "va`P",
      ["gra<"] = "va<P",
      ["gra>"] = "va>P",
      ["grat"] = "vatP",
      ["grab"] = "vabP",
    },

    -- 可视模式
    v = {
      ["gr"] = "P",
    },
  }

  -- 应用映射
  for mode, mode_mappings in pairs(mappings) do
    for lhs, rhs in pairs(mode_mappings) do
      map(mode, lhs, rhs, { noremap = true, silent = true })
    end
  end
end
replace_with_register()
```

## VSCode-Neovim

VSCode扩展商店中提供了[VSCode-Neovim](https://marketplace.visualstudio.com/items?itemName=asvetliakov.vscode-neovim)插件支持在VSCode中使用Neovim。

> [!TIP]
> VSCode 中也支持 Vim，但Vim的插件与Neovim插件运行原理不一样。
>
> Vim插件是在VSCode中提供一个Vim仿真器支持Vim，而VSCode-Neovim则是使用Nvim作为后端，实现了完整的Nvim与VSCode 功能（lsp/自动完成/snippets/多光标/等）完全集成，前端UI、插入模式还是由VSCode负责。

### 前置要求

💡 正常情况VSCode-Neovim插件只需要安装Neovim就好了，但LazyVim对nvim插件管理比较友好，所以前置直接就是LazyVim了

- LazyVim

### 安装配置

1. 打开LazyVim Extra插件管理，安装vscode插件

   此插件可以检测当在VSCode中打开时，自动禁用VSCode-Neovim中不可用的插件

2. 在VSCode中安装VSCode-Neovim插件
3. VSCode中配置Neovim插件

   ```json
   {
     // 配置neovim初始化配置文件路径
     "vscode-neovim.neovimInitVimPaths.win32": "C:\\Users\\bedla\\AppData\\Local\\nvim\\vscode.lua",
     "extensions.experimental.affinity": {
       "asvetliakov.vscode-neovim": 1
     },
     // 插入模式，keymap需要在这里配置，在neovim中配置不生效
     "vscode-neovim.compositeKeys": {
       "jj": {
         "command": "vscode-neovim.escape",
         "args": []
       }
     }
   }
   ```

4. VSCode Neovim配置

   > [!TIP]
   >
   > - Neovim使用LazyVim管理
   >
   >   ✅ 配置使用LazyVim后，LazyVim默认导入的配置也会生效，比如 <kbd>nvim/lua/config/keymaps.lua</kbd> ，vim.g.vscode 可以判断时候在vscode中运行
   >
   > - 自定义了一些keymaps
   >
   > - 配置打开文件时自动设置pwd路径（autocmds.lua中配置）
   > - Edit文件时以pwd路径计算文件真实路径（commands.lua中配置）

   nvim/vscode.lua

   ```lua
   -- vscode used

   -- disable lazyvim.config.options
   -- package.loaded["lazyvim.config.options"] = false

   -- bootstrap lazy.nvim, LazyVim and your plugins
   require("vscode_config.lazy")
   ```

   nvim/lua/vscode_config/lazy.lua

   ```lua
   local vscode = require("vscode")

   local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
   if not (vim.uv or vim.loop).fs_stat(lazypath) then
     local lazyrepo = "https://github.com/folke/lazy.nvim.git"
     local out = vim.fn.system({ "git", "clone", "--filter=blob:none", "--branch=stable", lazyrepo, lazypath })
     if vim.v.shell_error ~= 0 then
       vim.api.nvim_echo({
         { "Failed to clone lazy.nvim:\n", "ErrorMsg" },
         { out, "WarningMsg" },
         { "\nPress any key to exit..." },
       }, true, {})
       vim.fn.getchar()
       os.exit(1)
     end
   end
   vim.opt.rtp:prepend(lazypath)
   require("lazy").setup({
     spec = {
       -- add LazyVim and import its plugins
       { "LazyVim/LazyVim", import = "lazyvim.plugins" },
       -- import/override with your plugins
       { import = "vscode_plugins" },
     },
     defaults = {
       -- By default, only LazyVim plugins will be lazy-loaded. Your custom plugins will load during startup.
       -- If you know what you're doing, you can set this to `true` to have all your custom plugins lazy-loaded by default.
       lazy = false,
       -- It's recommended to leave version=false for now, since a lot the plugin that support versioning,
       -- have outdated releases, which may break your Neovim install.
       version = false, -- always use the latest git commit
       -- version = "*", -- try installing the latest stable version for plugins that support semver

       -- autocmds = false, -- lazyvim.config.autocmds
       -- keymaps = false, -- lazyvim.config.keymaps
       -- lazyvim.config.options can't be configured here since that's loaded before lazyvim setup
       -- if you want to disable loading options, add `package.loaded["lazyvim.config.options"] = true` to the top of your init.lua
     },
     install = { colorscheme = { "tokyonight", "habamax" } },
     checker = { enabled = true }, -- automatically check for plugin updates
     performance = {
       rtp = {
         -- disable some rtp plugins
         disabled_plugins = {
           "gzip",
           -- "matchit",
           -- "matchparen",
           -- "netrwPlugin",
           "tarPlugin",
           "tohtml",
           "tutor",
           "zipPlugin",
         },
       },
     },
   })

   -- 以下是自定义配置

   -- ---------------------
   -- autocmd configuration for vscode
   -- ---------------------
   require('vscode_config.autocmds').setup()

   -- ---------------------
   -- command configuration for vscode
   -- ---------------------
   require('vscode_config.commands').setup()

   -- ---------------------
   -- keymap configuration for vscode
   -- ---------------------
   local map = vim.keymap.set

   -- Bookmarks
   map("n", "mm", function()
     vscode.call("bookmarks.toggle")
   end)

   -- vscode navigate config
   map("n", "<C-o>", function()
     vscode.action("workbench.action.navigateBackInNavigationLocations")
   end)
   map("n", "<C-i>", function()
     vscode.action("workbench.action.navigateForwardInNavigationLocations")
   end)

   -- map("n", "<leader>l", function()
   --   vscode.action("workbench.action.toggleSidebarVisibility")
   -- end)

   map("n", "<leader>e", function()
     vscode.call("workbench.view.explorer")
   end)

   map("n", "<leader>f", function()
     vscode.call("workbench.view.search")
   end)

   map("n", "<leader>dl", function()
     vscode.action("workbench.action.closeEditorsToTheLeft")
   end)

   map("n", "<leader>dr", function()
     vscode.action("workbench.action.closeEditorsToTheRight")
   end)

   ```

   nvim/lua/vscode_config/commands.lua

   ```lua
   local vscode = require('vscode')
   local M = {}

   function M.setup()
     if not vim.g.vscode then
       return
     end

     --定义智能扩展函数
     local function expand_relative_path(path)
       if not path or #path == 0 then
         return path
       end

       -- 相对路径检测
       local is_absolute = path:match('^/')
         or path:match('^~')
         or path:match('^%$')
         or path:match('^%%')
         or path:match('^[a-zA-Z]:[/\\]')


       -- 如果是相对路径
       if not is_absolute then
         local current_dir = vim.fn.expand('%:p:h')

         -- 处理 ./ 和 ../
         if path:match('^%.%/') then
           return current_dir .. '/' .. path:sub(3)  -- 去掉 "./"
         elseif path:match('^%.%.%/') then
           return vim.fn.simplify(current_dir .. '/' .. path)
         else
           return current_dir .. '/' .. path
         end
       end

       -- 否则使用原生的 expand
       return vim.fn.expand(path)
     end

     -- 定义新的 Edit 函数，使得打开相对路径文件时，以当前所打开的文件所在目录计算路径
     local function smart_edit(opts)
       local path = opts.args
       local bang = opts.bang

       if not path or #path == 0 then
         if bang == '!' then
           vscode.call('workbench.action.files.revert')
         else
           vscode.call('workbench.action.quickOpen')
         end
       else
         local expanded_path = expand_relative_path(path)
         local close_previous = bang == '!' and 1 or 0
         vim.fn.VSCodeExtensionNotify('open-file', expanded_path, close_previous)
       end
     end

     -- 重新定义命令
     vim.api.nvim_create_user_command('Edit', smart_edit, {
       bang = true,
       nargs = '?',
       complete = 'file',
     })
     vim.api.nvim_create_user_command('Ex', smart_edit, {
       bang = true,
       nargs = '?',
       complete = 'file',
     })

   end

   return M

   ```

   nvim/lua/vscode_config/autocmds.lua

   ```lua
   local M = {}

   M.setup = function()

     local function augroup(name)
       return vim.api.nvim_create_augroup("lazyvim_vscode_" .. name, { clear = true })
     end

     -- 自动设置pwd目录为当前打开文件所在目录
     vim.api.nvim_create_autocmd("BufEnter", {
       group = augroup("auto_cd"),
       pattern = { "*" },
       callback = function(args)
         local bufname = vim.api.nvim_buf_get_name(args.buf)
         -- 排除条件
         if bufname == "" then return end
         if vim.bo[args.buf].buftype ~= "acwrite" then return end
         if vim.startswith(bufname, "neo-tree") then return end

         local dir = vim.fn.fnamemodify(bufname, ":h")
         if vim.fn.isdirectory(dir) == 1 and dir ~= vim.fn.getcwd() then
           vim.cmd("silent! cd " .. vim.fn.fnameescape(dir))
           -- 可选：显示当前目录
           -- vim.notify("切换到: " .. vim.fn.fnamemodify(vim.fn.getcwd(), ":~"), vim.log.levels.INFO)
         end
       end,
     })

   end

   return M
   ```

‍
