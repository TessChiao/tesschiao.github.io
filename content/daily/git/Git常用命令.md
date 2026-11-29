---
type: posts
date: "2026-10-27T23:59:50+08:00"
draft: false 
title: "Git 常用命令"
slug: "git-commands"
summary: "从 CRLF 换行与用户配置，到 SSH 密钥、远程仓库、Stash 暂存、分支与合并/变基，再到 WorkTree、Log、RefLog 与 fsck 数据恢复。"
description: "一份覆盖 Git 配置、SSH 密钥、Remote 远程仓库、Fetch/Pull、Stash、Branch、Merge、Rebase、WorkTree、Log、RefLog 与 fsck 的常用命令速查手册，适合随写随查。"

# featuredImage: '/featured-image.png'

tags: ["git"]
categories: ["daily"]

lightgallery: true
---

## 配置不自动转换CRLF

```powershell
#提交检出均不转换
$ git config --global core.autocrlf false

#提交时转换为LF，检出时不转换
$ git config --global core.autocrlf input

#提交时转换为LF，检出时转换为CRLF
$ git config --global core.autocrlf true

#拒绝提交包含混合换行符的文件
git config --global core.safecrlf true

#允许提交包含混合换行符的文件
git config --global core.safecrlf false

#提交包含混合换行符的文件时给出警告
git config --global core.safecrlf warn
```

## 配置用户名、邮箱、密码

```powershell
# 查看配置
git config --list

# 查看全局配置
git config --global --list

# 用户名 user.name
# 邮箱 user.email
# 密码 user.password

# 设置、修改值
git config --global user.name <user_name>

# 删除值
git config -global --unset-all user.name
```

## Help 帮助文档

在浏览器打开对应命令文档

```powershell
git [command] --help

# eg:
git log --help
git commit --help
```

## Config 配置

```powershell
# 查看当前生效的配置
git config list
# or
git config --list

# 全局配置 ~/.gitconfig
git config list --global
# 系统配置 Git安装目录/etc/gitconfig
git config list --system
git config list --local

# 查看配置对应配置的文件路径
git config list --show-origin
git config --list --show-origin
```

## SSH 配置

> [!WARNING]
>
> ‼️git for windows 2.40.0 windows.1 默认使用 \~/.ssh/id\_rsa 进行认证，其他文件名需要进行文件名需要配置。
>
> ssh-add 添加秘钥，ssh -T也通了，但是git clone就是报没权限。

✅ 我发现 git 不需要 把key添加到 ssh-add 也可以使用，没试过不启动 ssh-agent 能不能用

```powershell
# 生成ssh密钥
# -t ed25519 （gitlab推荐使用此算法， github也可以使用，不用 -b）
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
# 生成ssh密钥，会提示输入密码可以不输，输入密码每次提交的时候都要输入密码
# Generating public/private rsa key pair.
# Enter passphrase (empty for no passphrase):

#  启动ssh-agent
ssh-agent -s
# eval $(ssh-agent -s)
# 启动失败：unable to start ssh-agent service, error :1058
# 查看服务名： Get-Service ssh-agent
# 打开服务：查看 OpenSSH Authentication Agent服务状态，启用

# 添加生成的SSH密钥到ssh-agent
ssh-add .\id_rsa

# 查看公钥，将公钥添加到GitHub账户
cat .\id_rsa.pub

# 删除SSH密钥
# 方法一：直接删除文件
rm ~/.ssh/<ssh_key_file>
rm ~/.ssh/id_rsa
# 方法二：使用ssh-add命令
# 首先，让我们使用以下命令列出当前加载到ssh-agent的所有SSH密钥（私钥）， 公钥用 -L 查看
ssh-add -l
# 要删除特定的SSH密钥，可以使用以下命令
ssh-add -d <ssh_key_file>
ssh-add -d ~/.ssh/id_rsa

# 测试链接
ssh -T git@github.com
```

### GitHub、GitLab 分别配置

1. 生成SSH秘钥对

   ```powershell
   # 生成ssh密钥
   ssh-keygen -t rsa -b 4096 -C "your_email@example.com" -f id_rsa_gitlab
   ssh-keygen -t rsa -b 4096 -C "your_email@example.com" -f id_rsa_github
   # 启动ssh-agent
   ssh-agent -s
   # 添加到ssh-add
   ssh-add ./id-rsa_gitlab
   ssh-add ./id-rsa_github
   ```

2. 指定不同主机使用的秘钥

   > [!NOTE]
   >
   > 配置文件路径 `~/.ssh/config`
   >
   > 当使用ssh 命令或者相关的 SSH 工具（如 scp, sftp 或者 ssh-agent）时，这些工具会自动查找并读取此文件来获取配置信息。

   > [!TIP]
   >
   > **git clone git@gitlab.com:bedlamite.tang/git-tools.git**
   >
   > User git 对应 git@gitlab.com中的git
   >
   > Host gitlab.com 对应git@gitlab.com中的gitlab.com
   >
   > 如果Host gitlab 那么对应：git clone git@gitlab:bedlamite.tang/git-tools.git

   ~/.ssh/config 配置例子

   ```powershell
   Host example.com
     HostName example.com
     User your_username
     Port 22
     IdentityFile ~/.ssh/id_rsa_example
   ```

   如果没有config文件就创建一个

   ```powershell
   ni ~/.ssh/config
   ```

   为GitHub、GitLab分别配置

   ```plaintext
   # ~/.ssh/config

   # GitHub
   Host github.com
     HostName github.com
     User git
     IdentityFile ~/.ssh/id_rsa_github

   # GitLab
   Host gitlab.com
     HostName gitlab.com
     User git
     IdentityFile ~/.ssh/id_rsa_gitlab
   ```

## Init 初始化

```powershell
# 初始化git项目
git init
```

## Remote 远程仓库

远程仓库（remote）本质上是本地仓库给远端地址起的一个别名，克隆下来的仓库默认别名为 `origin`。

```powershell

# 查看别名及其 fetch / push 地址（-v 是 --verbose 的缩写）
git remote -v

# 查看某个远程仓库的详细信息
git remote show origin

# 获取远程仓库地址；--push 查看 push 地址（当 fetch/push 地址不同时）
git remote get-url origin
git remote get-url --push origin

# 新增远程仓库：git remote add <别名> <地址>
# 给本地 init 的仓库添加 origin；fork 后可再把源仓库加为 upstream
git remote add origin git@github.com:user/repo.git
git remote add upstream git@github.com:upstream/repo.git

# 修改远程仓库地址（HTTP <-> SSH 切换也用它）
git remote set-url origin git@github.com:user/repo.git

# 追加 / 删除额外的 push 地址（多地址推送）
git remote set-url --add origin https://gitee.com/user/repo.git
git remote set-url --delete origin https://gitee.com/user/repo.git

# 重命名、删除远程仓库（只删本地配置，不会删除服务器上的仓库）
git remote rename origin upstream
git remote remove upstream
git remote rm upstream

# 等价写法：直接改配置文件
git config remote.origin.url git@github.com:user/repo.git

# 克隆远程仓库：指定目录、浅克隆、指定分支、连同子模块一起克隆
git clone git@github.com:user/repo.git
git clone git@github.com:user/repo.git my-project
git clone --depth 1 git@github.com:user/repo.git
git clone -b <branch> git@github.com:user/repo.git
git clone --recurse-submodules git@github.com:user/repo.git

# 清理本地残留的远程分支引用
git remote prune origin

```

## Stash 暂存修改

```powershell
# 将工作目录中所有未提交的改动存入 stash，同时将工作目录恢复到上次提交的状态
git stash

# 明确保存当前工作目录的改动到 stash，并附带一条信息说明
git stash save [message]

# 显示所有已存储的 stash 列表，包括每次 stash 的 SHA-1 哈希值和描述信息
git stash list

# 将指定的 stash 内容应用到当前工作目录，如果不指定stash，默认应用最近的一个。应用后stash不会被删除
git stash apply [stash@{n}]
git stash apply 0

# 类似于 apply，但会同时从 stash 列表中移除应用的 stash
git stash pop

# 移除所有 stash
git stash clear

# 删除指定的 stash
git stash drop [stash@{n}]

# 创建一个新分支，并将当前 stash 的内容应用到这个新分支
git stash branch [branchname]

# 显示指定 stash 的差异，如果使用 -p 参数，则会显示补丁格式的差异
git stash show [-p] [stash@{n}]

# 删除最新的 stash
git stash drop

# 显示 stash 的差异，并通过指定的命令转换输出
git stash show [--textconv <command>] [stash@{n}]

# 附加参数
# --include-untracked: 除了已跟踪的文件外，还包括未跟踪的新文件。
# --patch: 交互式选择部分文件或文件的部分区域来 stash。
# --keep-index: 保留暂存区的修改，只 stash 工作目录的修改。
# --all: 包括暂存区的修改，这将包括所有修改，即使它们已经被添加到暂存区。
# --quiet 或 -q: 不显示任何输出信息。
```

## Branch 分支

```powershell
# 创建分支
git branch <branch_name>

# 切换分支
git switch <branch_name>

# 切换上一个分支
git switch -

# 查看分支
git branch

# 删除分支
git branch -d <branch_name>

# 强制删除分支
git branch -D <branch_name>
```

## Push 推送

推送本地分支到远程仓库

```powershell
# 推送本地分支到远程仓库同名分支
# origin - 远程仓库名
# fun/feature01 分支名
git push origin fun/feature01

# 推送本地分支到远程仓库同名分支，并设置本地分支上游分支为origin/fun/feature01
# -u - --set-upstream的缩写，建立本地分支和远程分支的关联
# 关联了之后，后续切换到fun/feature01后可以直接git push推送
git push -u origin fun/feature01

# 强制推送
git push --force-with-lease origin fun/feature01
```

## Checkout 检出

```powershell
# 简单使用
git checkout <hash | branch>

# 检出指定提交/分支的文件，不切换分支
git checkout master -- src/main.js  # 检出master分支的src/main.js到工作空间
git checkout master -- .            # 检出master分支相对于当前分支的更改到工作空间
```

## Tag 标签

```powershell
# 添加tag
git tag -a <tag_name> -m <message>

# 查看tag列表
git tag -i

# 查看tag列表带message
git tag -n<line>
# 显示一行message
git tag -n1

# 查看tag详情
git show <tag_name>
```

## Merge 合并

```powershell
# 合并分支并进行一次提交
git merge <branch>

# 合并代码不合并提交
# 分支的修改全部合并过来，这个时候，代码只是进行了合并，并没有实际commit
git merge --squash <branch>
```

## Rebase 变基

仅在本地分支使用，如果分支已经推送到远程不建议使用

> 把当前分支相对于目标分支新增的提交暂存起来，然后切换当前分支到目标分支，再逐个提交暂存起来的分支。
>
> **-i** 参数可以对重放的提交进行修改，比如暂存的提交有A、B、C、D四个提交，可以选择保留哪些提交或者保留提交不保留提交记录（合并多个提交为一个提交）

```powershell
# 变基
git rebase <hash | branch>

# 合并提交，会产生一次新的提交
# pick 的意思是要执行这个 commit
# squash 的意思是这个 commit 会被合并到前一个 commit
git rebase -i <hash | branch>

最早的一个用pick，后面的全用 squash
```

## WorkTree 工作目录

```powershell
# worktree 使用同一个仓库管理不同的目录，每个目录都可以指向不同的分支。想开发哪个分支就去那个目录开发就好了。

# 以commit：bsfl1h9v8创建分支feat-test，在./feat-test目录
git worktree add -b feat-test ./feat-test bsfl1h9v8

# 直接指定已存在的分支
git worktree add ./feat-test feat-test
```

## Log 提交日志

查询提交日志

```powershell
# 正常的，按提交时间节点一条条的记录
git log

# 常用的; 只展示当前指针路径提交记录
# -- oneline 单行
# --graph 分支图
# --decorate 展示标签信息（分支名、标签等）
git log --oneline --graph --decorate

# 展示全部指针引用提交记录
git log --oneline --graph --all --decorate

* d6152b2 (HEAD -> dev/local) 本地环境
* 479346e (fun/obj_undefind) 代码健壮性优化 1. object is undefined
* f48edf0 (tag: v20260331, origin/fun/ui4.0, fun/ui4.0) 

# 格式化展示
# --no-merges 非合并提交
# --author 作者
# --pretty 格式化
# --date 日期格式
# --since 开始时间
# egrep -v '^$' 相当于 grep -Ev '^$', -E 正则匹配， -v 取反；整体意思就是过滤空行
git log --no-merges --author="<$(git config user.email)>" --all --pretty=format:%ad,%h,%s,%b --date=short --since=2025-04-01 | egrep -v '^$'
# 如果要配置别名需转义，加!前缀(把命令放到git bash执行)；
[alias]
  lggn = !git log --no-merges --author=\"<$(git config user.email)>\" --all --pretty=format:%ad,%h,%s,%b --date=short --since=2025-04-01 | egrep -v '^$'
  # 别名可组合使用
  lggnrg = !git lggn | rg

2026-04-14,d6152b2,本地环境,
2026-04-09,479346e,代码健壮性优化 1. object is undefined,GN:[1132022614002193074]
2026-04-01,f48edf0,登录凭证页,GN:[1132022614002138709]
```

## RefLog 操作日志

> 查询`Git`操作日志。
>
> eg：删除错了分支可通过查看`RegLog`重新检出游离提交然后再重建分支拉回来，如果找不到看`Git fsck`

```powershell
# 查询日志
git reflog

1a93baa HEAD@{24}: rebase (finish): returning to refs/heads/dev/local
1a93baa HEAD@{25}: rebase (pick): UI 4.0
cead97f HEAD@{26}: rebase (pick): 本地开发环境
42f42c3 HEAD@{27}: rebase (start): checkout fun/ui4_not_gn
960fa70 HEAD@{28}: checkout: moving from fun/ui4_not_gn to dev/local
42f42c3 HEAD@{29}: commit: UI 4.0 优化

# 查看 提交更改
git show < hash >

# 检出对应提交
git checkout < hash >
```

## Fsck 文件系统检测

`git fsck`（File System Check）是 Git 的底层维护工具，用于**校验仓库对象库的完整性、检查损坏 / 丢失的对象、查找悬空提交 / 文件、恢复丢失数据**

| 参数             | 作用                              |
| ---------------- | --------------------------------- |
| `--full`         | 完整检查所有对象Git               |
| `--unreachable`  | 显示所有不可达对象Git             |
| `--no-reflogs`   | 忽略 reflog，只显示彻底丢失的提交 |
| `--dangling`     | 仅显示悬空对象（默认）Git         |
| `--no-dangling`  | 不显示悬空对象Git                 |
| `--strict`       | 严格校验Git                       |
| `--lost-found`   | 导出悬空对象到 lost-foundGit      |
| `--verbose`/`-v` | 详细输出Git                       |

**dangling vs unreachable 区别：**

unreachable 包含 dangling；dangling：没有任何其他对象引用它（没有父、没有子、没被任何树 / 提交指向）

示例：

- 你 `git commit --amend` 改写了最近提交

  - 旧的原提交：变成 **unreachable**
  - 如果没有任何分支 /reflog 指向它、也没别的对象挂着它 → 同时变成 **dangling**

- 有一串提交：A → B → C你硬重置回 A，B、C 都不可达：

  - B、C 都是 **unreachable**
  - C 没有子节点、无引用 → **dangling**
  - B 还指向 C，被下级关联着 → 一般**不算 dangling**，只算 unreachable

### 找回Drop State

```powershell
# 1. 查找不可达提交hash
# 查找所有不可达hash
git fsck --unreachable --no-reflogs | Select-String "commit" | ForEach-Object { $_.Line.Split()[2] }
#or 查找所有不可达hash且非reflogs
git fsck --unreachable --no-reflogs | Select-String 'commit' |  more

# 2. 查看不可达的hash中，哪个是目标提交
# 一般可使用 git show --stat 查看，或者 git show HASH | rg '' 检索

# 3. 找到目标hash后，新建分支或直接git merge --squash,git checkout hash -- . 都可以 picker也行都可以恢复
```

### 基础检测

```powershell
git fsck
# or 分页
git fsck | more

# 正常输出
Checking ref database: 100% (1/1), done.
Checking object directories: 100% (256/256), done.
Checking objects: 100% (141/141), done.
dangling blob 2a606a8393e79e29ad6f022a434a33b5b83919e4
dangling blob 2ba0831f66e81cf1dbde38d1619dac4353127a95
dangling blob 85605da18df6a0c691acb6bc8408e1a1a7eda4a0
dangling commit fb20373d0ebe1c112e9ebe19bcd01f416e8ecb62
...

# 非正常 示例
error: sha1 mismatch 8a3f...
error: unable to unpack 8a3f... header
error: inflate: data stream error (incorrect data check)
corrupt blob 8a3f...
dangling commit a1b2c3...
```
