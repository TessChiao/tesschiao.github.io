---
type: posts
date: '2026-10-26T23:59:50+08:00'
draft: false 
title: 'Git初识'
slug: 'git-instroduction'
summary: '从基本流程到引用机制与对象模型'
description: '理解工作区与暂存区、提交、分支、Stash 与远程仓库的核心概念，掌握 commit、push、pull、stash 等日常操作，并简要了解 Git 底层的引用机制与对象模型——一篇帮你在动手之上"知其所以然"的入门笔记。'

# featuredImage: '/featured-image.png'

tags: ["git"]
categories: ["daily"]

lightgallery: true

---

## 一、Git 的基本使用流程

### 1. 前提准备

- Git 已安装并配置好用户信息（`user.name` 和 `user.email`）：

  ```powershell
  PS git config --global user.name "Your Name"
  PS git config --global user.email "your.email@example.com"
  ```
- 初始化仓库：

  ```powershell
  PS git init
  ```

  初始化完成后，当前目录下会生成一个 `.git` 文件夹，其中包含了 Git 仓库的所有信息。

  默认情况下，Git 会创建一个初始分支，旧版本为 `master`，新版本为 `main`。

### 2. 标准开发流程

1. **新建分支**：为新功能或修复创建一个独立分支。
2. **在工作区开发**：编辑、新增或删除文件。
3. **添加到暂存区**：选择需要提交的更改。
4. **提交更改**：将暂存区的更改记录到版本历史中。
5. **合并分支**：开发完成后，将功能分支合并回主分支。
6. **推送到远程仓库**：将本地更改同步到远程服务器，供他人访问。

---

## 二、提交（Commit）

每次提交都会生成一个**不可变的快照**，它包含：

- 当前工作目录中所有文件的状态；
- 作者、提交者、时间等元数据；
- 指向父提交的指针（首次提交无父节点）；

提交使用 **40 位 SHA-1 哈希值** 作为唯一标识符，例如：

```bash
d3e4f8a9201c5d3f1e4b3d1a2c5e6f7a8b9c0d1e
```

你可以通过 `git log` 查看提交历史。

```bash
git log --oneline
```

---

## 三、工作区与暂存区

### 工作区（Working Directory）

即你本地可见的文件目录，所有文件的修改都从这里开始。

### 暂存区（Staging Area / Index）

暂存区是介于工作区和版本库之间的缓冲区。你需要使用 `git add` 命令将修改添加到暂存区，然后才能提交。

```bash
git add <file>     # 添加指定文件到暂存区
git add .          # 添加所有修改到暂存区
```

提交命令：

```bash
git commit -m "提交说明"
```

> 注意：只有在暂存区中的修改才会被提交。

---

## 四、分支（Branch）

### 什么是分支？

分支本质上是一个**可移动的指针**，指向某个提交对象。

创建分支时：

```bash
git branch feature
```

此时 `feature` 分支指向当前提交。

当你在该分支上提交新内容时，分支指针会向前移动。

```bash
提交A ← 提交B ← 提交C (feature分支)
```

当切换到其他分支时，工作区的文件会自动更新为该分支指向的提交状态。

---

## 五、Git Stash（储藏）

在开发过程中，你可能会遇到需要临时切换分支但又不想提交当前未完成工作的场景。这时 `git stash` 就派上用场了。

### 什么是 Stash？

`git stash` 可以将当前工作区和暂存区的修改临时保存起来，让你的工作目录变得干净，便于切换分支或执行其他操作。

### 常用命令

```bash
# 储藏当前修改
git stash

# 储藏并添加描述信息
git stash save "修复登录bug"

# 查看储藏列表
git stash list

# 恢复最新的储藏并删除该储藏
git stash pop

# 恢复指定的储藏（通过 stash@{n} 指定）
git stash apply stash@{1}

# 删除指定的储藏
git stash drop stash@{0}

# 清空所有储藏
git stash clear
```

### 使用场景

1. **紧急修复**：正在开发新功能，突然需要修复一个紧急 bug
2. **代码审查**：需要切换到其他分支进行代码审查
3. **测试验证**：想要验证某个问题在干净状态下是否存在

### 注意事项

- `git stash` 只会储藏已跟踪文件的修改，新文件（未被 Git 跟踪）不会被储藏
- 如果要储藏新文件，使用 `git stash -u`（包含未跟踪文件）或 `git stash -a`（包含所有文件）
- 储藏的内容是栈结构，后进先出

---

## 六、仓库类型

### 本地仓库（Local Repository）

通过 `git init` 创建，存储在本地计算机中。所有操作默认在本地仓库中完成。

### 远程仓库（Remote Repository）

远程仓库是托管在服务器上的 Git 仓库，如 GitHub、GitLab、Gitee 等。你可以通过以下命令与远程仓库交互：（一下的origin为远程仓库名，添加远程仓库时可以自定义的）

```bash
# 查看本地分支信息，包括上游分支、worktree等信息
git branch -vv
# 查看远程仓库信息
git remote -v
# 修改远程仓库地址
git remote set-url origin <url|ssh>

# 添加远程仓库origin
git remote add origin <url>
# 移除远程仓库
git remote remove origin
# 拉去远程仓库origin main分支合并到本地分支，pull = fetch + merge
git pull origin main
# 推送本地main分支到远程仓库 origin/main, <本地分支>:<远程分支> 
git push origin main:main
# 等价
git push origin main

# 设置上游: 设置本地分支上游分支（远程分支），本地仓库关联远程分支
# 设置上游分支后pull和push就可以省略远程仓库和分支名了

# 推送本地main分支到远程仓库并设置上游，设置本地main分支上游为origin/main
git push -u origin main
# main分支上，下次推送
git pull    # 等价 git pull origin main
# main分支上，下次拉取
git push    # 等价 git push origin main

# 其他设置上游方式
git branch --set-upstream-to=origin/<远程分支名> <本地分支名>
git branch --set-upstream-to=origin/main
```

远程仓库可以看作是本地仓库的"备份"或"共享版本"。

---

## 七、Git 引用机制（Refs）

Git 中的引用（Refs）是用于指向提交对象的指针，包括：

- **分支（Branches）** ：如 `main`、`feature`
- **标签（Tags）** ：轻量标签或注释标签
- **远程分支（Remote-tracking branches）** ：如 `origin/main`

引用信息存储在 `.git/refs/` 目录中。

例如：

```bash
.git/refs/heads/main       # 本地分支
.git/refs/remotes/origin/main # 远程分支
.git/refs/tags/v1.0        # 标签
```

### HEAD 引用

`HEAD` 是 Git 中一个特殊的引用，它始终指向当前工作区所在的提交。在正常情况下，`HEAD` 指向当前分支，而分支又指向某个具体的提交。

```bash
main分支（HEAD） → 提交D
                   ↓
                  提交C
```

当你切换分支时，`HEAD` 会指向新的分支：

```bash
feature分支（HEAD） → 提交E
                      ↓
                     提交D ← main分支
                      ↓
                     提交C
```

### 游离 HEAD 状态（Detached HEAD）

当你直接使用 `git checkout <commit-hash>` 切换到某个具体的提交时，`HEAD` 会直接指向该提交，而不是分支。这种状态称为**游离 HEAD 状态**。

```bash
提交D (main)
 ↓
提交C
 ↓
提交B（HEAD）
 ↓
提交A
```

在这种状态下创建的新提交是**孤儿提交**，因为没有分支指向它。当你切换回其他分支后，这些孤儿提交会被 Git 的垃圾回收机制清理掉。

```bash
main分支(HEAD) → 提交D
                 ↓
                提交C
                 ↓
                提交B ← 提交E（孤儿提交，将被回收）
                 ↓
                提交A
```

因此，在日常开发中，建议始终在分支上进行开发，避免在游离 HEAD 状态下提交更改。

---

## 八、Git 对象模型（简要介绍）

Git 内部使用对象模型来管理数据，主要包括：

1. **Blob 对象**：存储文件内容。
2. **Tree 对象**：存储目录结构，记录文件名和对应的 Blob。
3. **Commit 对象**：记录提交信息，包括 Tree、父提交、作者等。
4. **Tag 对象**：用于标记某个提交。

这些对象通过 SHA-1 哈希值相互链接，形成一个有向无环图（DAG）。

---

## 结语

Git 是一个功能强大的工具，掌握其基本使用只是入门的第一步。理解其内部机制（如引用、对象模型）有助于更高效地使用 Git，并在团队协作中避免常见问题。

`Stash` 作为一个实用的功能，能帮助我们在复杂的开发场景中更好地管理代码变更。