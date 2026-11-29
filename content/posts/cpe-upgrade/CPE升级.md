---
type: posts # 使用 LoveIt 的文章模板 (目录 / 分享 / 字数统计)
date: "2026-11-29T22:44:08+08:00"
draft: true
title: "CPE 升级"
slug: "index" # URL 用英文，文件名可保留中文
# 特色图片：图片放到 assets/images/<英文名>/featured-image.png，这里填相对 assets/ 的路径
# featuredImage: 'images/example/featured-image.png'
summary: "一次 UDX710 5G CPE 的 OTA 升级实录：从 Arch mismatch 的红色报错开始，确认 glibc 2.27、备份程序与前端、在 /tmp 旁路试跑，再到正式升级和 init.sh 调优，顺带记下路上踩过的 14 个坑。"
description: "以第一人称记录 UDX710 CPE 的 OTA 升级过程：为什么 Arch mismatch 只是标签问题、为什么要坚持 musl 静态编译、怎么在 /tmp/ota_staging 里旁路验证新包再正式覆盖，以及 init.sh 里中断绑核与 RPS 的实际效果和验证方法。文末附踩坑速查表与升级检查清单。"
categories: ["IoT"]
tags: ["CPE", "UDX710", "OTA", "aarch64", "musl", "glibc", "性能调优"]
isCJKLanguage: true
---

上周终于把这台 UDX710 的 5G CPE 刷上了自己编译的 v3.4.0。整个过程比预想的曲折：包传上去先被一行红字拦住，后面又在 `ldd`、`cd`、`/tmp` 这些小事上各摔了一跤。当时边做边记，事后整理成这篇，既是给自己留个档，也希望能让后来的人少走两步弯路。

设备信息先摆在这，方便对照：

| 项目   | 我这台的情况                               |
| ------ | ------------------------------------------ |
| 设备   | UDX710 平台 5G CPE，双核 Cortex-A55        |
| 系统   | 嵌入式 Linux，glibc 2.27（GCC 7.2.1 时代） |
| 入口   | Web 管理页 + ttyd Web 终端（7681 端口）    |
| 升级包 | GitHub Actions 构建的 OTA tar.gz           |
| 风险   | 中高，操作不当会失联，**备份不能省**       |

## 一、上传之后，红字先来了

包传上去，页面很配合地显示「待安装更新」，但顶部同时飘出一行红字：

```text
Arch mismatch: expected=aarch64-unknown-linux-gnu, actual=aarch64-unknown-linux-musl
```

第一反应是「架构不对，包白编了」。冷静下来翻了会儿设备端的代码才发现，它只是把包里 `meta.json` 的 `arch` 字段读出来，跟自己写死的期望值做了个**字符串比对**——纯粹的标签对不上，跟二进制能不能跑没关系。

我这份包是 `aarch64-unknown-linux-musl` 的静态二进制，扔到 glibc 系统上本来就能直接跑。想明白这层，三条路就摆出来了：

| 方案 | 做法                                    | 风险                              | 我的选择 |
| ---- | --------------------------------------- | --------------------------------- | -------- |
| A    | 打包时把 `meta.json` 的 arch 写成 `gnu` | 只改标签，不动二进制              | ✅ 采用  |
| B    | 真去构建 `aarch64-unknown-linux-gnu`    | 新系统 glibc 太高，老设备跑不起来 | ❌ 放弃  |
| C    | 改设备端校验逻辑                        | 要重新发固件                      | 暂不考虑 |

B 为什么直接放弃，后面第二节会讲清楚——先看怎么改 A。编辑 `.github/workflows/build-ota.yml`，找到 `Package OTA` 那一步：

```diff
- ARCH="aarch64-unknown-linux-musl"
+ ARCH="aarch64-unknown-linux-gnu"
```

重新构建，下载，先解包验一眼再上传：

```bash
mkdir -p /tmp/ota_inspect
tar -xzf udx710-ota-3.4.0.tar.gz -C /tmp/ota_inspect
cat /tmp/ota_inspect/meta.json
```

看到 `arch` 变成 `aarch64-unknown-linux-gnu`，这一步就算过了。

{{< admonition warning "坑 1：以为改 ARCH 会改变二进制" >}}

`ARCH` 只是打包时写进 `meta.json` 的一个字符串变量。真正决定「静态」的是 `cargo build --target aarch64-unknown-linux-musl` 这一句，改标签**不会**把静态二进制变成动态二进制。我第一次改完还真去 `file` 了一下，输出没变——这是对的，不是没生效。

{{< /admonition >}}

{{< admonition danger "坑 2：看到红字就直接点「应用更新」" >}}

旧版前端会弹个警告，但后端到底拦不拦，取决于具体实现。别拿自己的设备去赌这个「取决于」。我老老实实先做完旁路测试，才敢点正式升级。

{{< /admonition >}}

## 二、它到底有多老：确认 glibc

之所以不敢走方案 B，是因为我知道这台机器的底子很旧，但具体多旧得拿数据说话。查 glibc 版本的办法不少，我列了一下，实际能用上的只有一两个：

| 方法       | 命令                                    | 在精简系统上的实际情况      |
| ---------- | --------------------------------------- | --------------------------- |
| ldd        | `ldd --version`                         | 本质是 Shell 脚本，常被裁掉 |
| libc 本体  | `/lib/libc.so.6`                        | 直接执行，最可靠            |
| 发行版信息 | `cat /etc/os-release`                   | 只能看发行版，未必给版本号  |
| getconf    | `getconf GNU_LIBC_VERSION`              | 得先有 `getconf`            |
| 符号版本   | `objdump -T ./udx710 \| grep GLIBC`     | 看程序依赖的最高符号版本    |
| 包管理器   | `dpkg -l libc6` / `opkg list-installed` | 得先有包管理器              |

照例先敲最熟的：

```bash
ldd --version
# -sh: ldd: not found
```

当时心里咯噔一下，以为系统缺东西。其实 `ldd` 就是个 Shell 脚本，嵌入式系统为了省空间经常把它裁掉。绕过去，先找 libc，再直接执行它：

```bash
find / -name "libc.so*" 2>/dev/null
# /lib/libc.so.6

/lib/libc.so.6
# GNU C Library (GNU libc) stable release version 2.27.
```

2.27。2018 年的水平，GCC 7.2.1 那个年代。

这就把方案 B 彻底判了死刑：我构建机是 Ubuntu 24.04，glibc 2.39。真做出一个 gnu 动态包，扔到 2.27 上只会得到一句 `GLIBC_2.27 not found`，连启动的机会都没有。

**结论定下来：静态编译继续走 musl，只把 `meta.json` 的标签改成 `gnu`，编译目标一个字都不动。**

{{< admonition bug "坑 3：ldd not found 不是设备坏了" >}}

看到 `not found` 第一反应别是「系统残了」。换成 `find / -name "libc.so*"` 加直接执行，一样能拿到版本号，而且比 `ldd` 更接近真相。

{{< /admonition >}}

## 三、东西到底装在哪

包没问题了，接下来得知道要覆盖谁。不同批次的设备部署路径未必一样，我不太信文档，直接看运行中的进程：

```bash
# 1. 找到主程序进程
ps | grep udx710
#  1234 root  /home/root/udx710 -p 80

# 2. 找前端文件
find / -name "index.html" 2>/dev/null
# /home/root/www/index.html
```

和预期一致：主程序 `/home/root/udx710`，带 `-p 80` 监听 80 端口；前端在 `/home/root/www/`。

不过这段路上我犯了两个挺低级的错误，写下来示众：

{{< admonition bug "坑 4：把文件当目录，把目录当程序" >}}

- `cd /home/root/udx710` 报 `can't cd to ...`——`udx710` 是个**文件**，不是目录。想看它用 `ls -l`。
- 紧接着我又顺手敲了 `/home/root/`，报 `Permission denied`——它是个**目录**，当然不能执行。要跑程序得带文件名：`/home/root/udx710 -p 80`。

两个错加起来不到一分钟，但足够让人怀疑人生。

{{< /admonition >}}

## 四、备份，以及一处让我愣住的发现

这一步没有任何技术含量，却是全程最不能省的。

```bash
# 1. 备份二进制
cp /home/root/udx710 /home/root/udx710.bak

# 2. 备份整个前端目录
cp -r /home/root/www /home/root/www.bak
```

确认一下都在：

```bash
ls -l /home/root/udx710.bak
ls -ld /home/root/www.bak
```

顺手还发现系统里另有一处 `www`，在 `/mnt/userdata/home/root` 下：

```bash
ls -ld /home/root /mnt/userdata/home/root
```

查了一下 inode，是绑定挂载的同一个物理目录。对当前跑着的后端来说，生效的就是 `/home/root` 下这份，不用重复备份。

{{< admonition warning "坑 5：只备份程序，不备份 www" >}}

只恢复二进制，很可能得到「后端起来了，页面一片白」。前端目录必须一起备。

{{< /admonition >}}

{{< admonition warning "坑 6：把备份扔在 /tmp" >}}

`/tmp` 重启就清空，等于没备份。要么放 `/home/root`，要么放 `/mnt/userdata`，总之得是能活过重启的地方。

{{< /admonition >}}

## 五、OTA 把包解到哪去了

我本来想先找到那个 tar.gz，结果 `find` 半天没有。后来才想明白：校验失败之后，后端可能已经把临时压缩包删掉了。别纠结压缩包，直接看解压目录：

```bash
ls -l /tmp/
# drwxr-xr-x  ota_staging

ls -l /tmp/ota_staging/
# meta.json
# udx710
# www
```

三项齐了。这个目录就是我后面旁路测试要用的「试验田」。

{{< admonition warning "坑 7：去 GitHub 仓库里翻 .tar.gz" >}}

仓库里只有源码，编译产物在 Actions 的 **Artifacts** 或 **Releases** 里。另外就是上面说的，失败后临时包可能已被清理——找不到包不代表升级没走到那一步。

{{< /admonition >}}

## 六、旁路测试：旧程序一个字节都不动

这是整篇里我最想强调的一步。原则很简单：**别碰 `/home/root` 下的任何东西**，让新程序在 `/tmp/ota_staging` 里单独跑一遍，跑通了再谈覆盖。

### 6.1 先确认杀掉主程序不会把终端也带走

```bash
ps | grep udx710
#  1234 root  /home/root/udx710 -p 80
```

Web 终端是 `ttyd`，占 7681；主程序占 80。两个独立进程。

{{< admonition question "坑 8：怕 killall udx710 把 Web 终端一起杀了" >}}

不会。杀掉主程序只会让 80 端口的页面断掉，7681 的终端还好好的——这也是我敢在终端里直接 `killall` 的底气。如果它们真是同一个进程，这套流程就得换一种做法了。

{{< /admonition >}}

### 6.2 后台拉起新版本

```bash
chmod +x /tmp/ota_staging/udx710
killall udx710
sleep 1
nohup /tmp/ota_staging/udx710 -p 80 > /tmp/new_ota.log 2>&1 &
```

`sleep 1` 是留给端口释放的，别省。

{{< admonition warning "坑 9：前台运行，终端一断程序就没了" >}}

Web 终端关掉、网络抖一下，前台进程就收到 `SIGHUP` 直接退。必须 `nohup ... &`，并且把日志重定向到文件——不然后面出问题连现场都没有。

{{< /admonition >}}

### 6.3 怎么判断「跑起来了」

```bash
cat /tmp/new_ota.log
# INFO Server listening addr=0.0.0.0:80 version="3.4.0"

ps | grep udx710
```

日志里有了监听记录，进程也还在，再用浏览器访问 `http://192.168.66.1` 看页面能不能正常打开。

我给这一步定了四条标准，全中才往下走：

{{< admonition success "旁路测试通过的四条标准" >}}

- 日志里没有 panic、没有 segmentation fault；
- 版本号是新版本（`version="3.4.0"`）；
- 页面能正常加载，不是白屏；
- 进程持续存活，不是起来就挂。

{{< /admonition >}}

### 6.4 测完怎么退回旧版

因为新程序是从 `/tmp` 启动的，`/home/root/udx710` 从头到尾没被碰过，所以退回只需要：

```bash
reboot
```

`/tmp` 重启即清空，系统自然回到旧版本。这种「什么都不用做就回滚了」的感觉，是旁路测试最大的好处。

万一测到一半就想立刻退，也不用等重启：

```bash
killall udx710
nohup /home/root/udx710 -p 80 > /tmp/udx710.log 2>&1 &
```

{{< admonition warning "坑 10：以为在 /tmp 跑起来就算升级完成" >}}

前面所有操作都只是「试穿」。真正的升级要写进 `/home/root/` 并重启验证。我见过有人看到版本号变了就去睡觉，第二天重启又回到旧版，白高兴一场。

{{< /admonition >}}

## 七、正式升级

到这一步反而最简单了：

1. 确认 `ARCH` 已改成 `gnu` 并重新构建、下载新包；
2. 在 Web 管理页上传；
3. 页面提示「待安装更新」，且不再有红字；
4. 点「应用更新」，等设备自己重启；
5. 按下面验证。

```bash
ps | grep udx710
ls -l /home/root/udx710
```

浏览器再走一遍：页面能开、版本号已更新、常用功能正常。

{{< admonition warning "坑 11：把「这次没改也能过」当成规范" >}}

实测旧版逻辑是「前端警告、后端放行」，不改 `ARCH` 其实也能升上去。但这是当前固件的实现细节，不是契约——哪天校验一收紧，就会被真的拦在门外。所以我仍然建议把 `ARCH` 改成 `gnu`，改一个字符串的成本太低了。

{{< /admonition >}}

真出问题，回滚脚本我也提前写好了：

```bash
killall udx710
cp /home/root/udx710.bak /home/root/udx710
cp -r /home/root/www.bak/. /home/root/www/
chmod +x /home/root/udx710
nohup /home/root/udx710 -p 80 > /tmp/udx710.log 2>&1 &
```

注意 `cp -r .../www.bak/.` 结尾那个点，别写成 `www.bak/*`——隐藏文件会漏。

## 八、升级完还不算完：init.sh 调优

v3.4.0 的 Web 界面里多了个「开机脚本」编辑器，对应 `init.sh`。这是作者留的安全入口，我这次就是用它把调优参数固定下来的。

{{< admonition danger "坑 12：直接改 loader.sh" >}}

`loader.sh` 是启动链的核心，写错一个字符设备就可能起不来。既然有 `init.sh` 就别碰它。顺便说一句，早期 PR 里建议写进 `loader.sh`，是因为那时候还没有 `init.sh` 这个功能，不是因为 `loader.sh` 更好。

{{< /admonition >}}

### 8.1 先拿到自己设备的真实值

```bash
# 查看 xhci 对应的 IRQ 号
cat /proc/interrupts | grep xhci

# 查看实际网卡名
ls /sys/class/net/
```

{{< admonition warning "坑 13：照抄脚本里的 97 和 sipa_eth0" >}}

IRQ 号和网卡名会随设备、内核版本变。更坑的是，写错的值会被 `2>/dev/null` 静默吞掉——脚本显示执行成功，实际一点没生效，你还以为调优没用。

{{< /admonition >}}

### 8.2 我最后用的脚本

```bash
#!/bin/sh

# 按实际设备修改：先用 cat /proc/interrupts | grep xhci 和 ls /sys/class/net/ 确认
XHCI_IRQ=97
IFACES="sipa_eth0 usb0"

tune_net() {
    # 1. 把 xhci 中断绑定到 CPU1（掩码 2 = 0b10）
    [ -w /proc/irq/$XHCI_IRQ/smp_affinity ] && \
        echo 2 > /proc/irq/$XHCI_IRQ/smp_affinity 2>/dev/null

    # 2. 网卡 RX 软中断分摊到 CPU0/CPU1（掩码 3 = 0b11）
    for d in $IFACES; do
        for q in /sys/class/net/$d/queues/rx-*/rps_cpus; do
            [ -w "$q" ] && echo 3 > "$q" 2>/dev/null
        done
    done

    # 3. 扩大 RPS 流表，降低高并发下的哈希冲突
    [ -w /proc/sys/net/core/rps_sock_flow_entries ] && \
        echo 32768 > /proc/sys/net/core/rps_sock_flow_entries 2>/dev/null
}

# 等接口完全就绪后执行两次，确保生效
( sleep 5; tune_net; sleep 10; tune_net ) > /dev/null 2>&1 &
```

每行在干什么：

| 配置                            | 作用                                       |
| ------------------------------- | ------------------------------------------ |
| `echo 2 > smp_affinity`         | 位掩码 `0b10`，把 IRQ 绑到 CPU1，避开 CPU0 |
| `echo 3 > rps_cpus`             | 位掩码 `0b11`，RX 软中断摊到 CPU0 和 CPU1  |
| `rps_sock_flow_entries=32768`   | 扩大 RPS 流表，减少哈希冲突                |
| `sleep 5` / `sleep 10` 执行两次 | 等接口就绪，重复执行兜住时序               |

### 8.3 验证真的生效了

```bash
cat /proc/irq/97/smp_affinity
cat /sys/class/net/sipa_eth0/queues/rx-0/rps_cpus
cat /proc/sys/net/core/rps_sock_flow_entries
```

三个值都要和脚本里的一致，别只看「脚本没报错」。

{{< admonition tip "什么时候值得做这套调优" >}}

UDX710 是双核 A55。实测网速超过约 **300–500 Mbps（37.5–62.5 MB/s）** 之后，单核软中断开始成为瓶颈，表现是跑不满带宽，或者后台页面一测速就卡。

这套调优能把中断和软中断摊到两个核上、把 load average 压下来，但它不会突破硬件上限。带宽本身受制于基带和射频，别指望调完从 500 跑到 900。

{{< /admonition >}}

## 事后复盘

整条路走下来，真正需要「技术判断」的其实只有两处：一是想明白 `Arch mismatch` 只是标签问题，二是想明白 glibc 2.27 决定了必须走静态编译。其余全是细心活。

所以我把它压成一句话：**先确认环境，再备份，旁路测试通过才正式升级，最后用 `init.sh` 收尾。**

| 现象                                 | 原因                                      | 解决办法                                       |
| ------------------------------------ | ----------------------------------------- | ---------------------------------------------- |
| `ldd: not found`                     | 精简系统裁掉了 `ldd` 脚本                 | 直接执行 `/lib/libc.so.6`                      |
| `can't cd to /home/root/udx710`      | 把可执行文件当成了目录                    | `cd /home/root/`，用 `ls -l` 看文件            |
| `/home/root/` 报 `Permission denied` | 试图执行一个目录                          | 带上文件名：`/home/root/udx710 -p 80`          |
| 杀进程后 Web 终端也断了              | 误以为两者是同一进程                      | 它们独立：ttyd 7681，业务 80                   |
| 找不到 `udx710-ota-3.4.0.tar.gz`     | 校验失败后后端删除了临时包                | 直接看 `/tmp/ota_staging/`                     |
| 重启后新版本消失                     | 新程序是从 `/tmp` 跑的                    | 预期行为，正式升级才会覆盖                     |
| 担心改 `ARCH` 会破坏静态编译         | `ARCH` 只是写进 `meta.json` 的字符串      | 静态与否由 `--target ...-musl` 决定            |
| 调优脚本执行了但没效果               | IRQ 号或网卡名写错，被 `2>/dev/null` 吞掉 | 先确认 `/proc/interrupts` 和 `/sys/class/net/` |

## 升级检查清单

下次再刷，我就照这张表走：

- [ ] 已确认设备 glibc 版本（`/lib/libc.so.6`）
- [ ] 已备份 `/home/root/udx710` 和 `/home/root/www`
- [ ] 已把 `ARCH` 改为 `gnu` 并重新构建（推荐）
- [ ] 已确认 `meta.json` 里的 `arch`
- [ ] 已在 `/tmp/ota_staging/` 旁路测试通过
- [ ] 日志无 panic，页面可访问，版本正确
- [ ] 测试后 `reboot` 能回到旧版本
- [ ] 正式升级后再次验证页面和版本
- [ ] `init.sh` 里的 IRQ 号和网卡名已按设备确认
- [ ] 调优后观察 load average 与吞吐变化

最后一句私心话：这套流程里最容易出问题的从来不是技术本身，而是「想当然」——想当然地直接点应用更新、想当然地照抄 IRQ 号、想当然地只备份二进制。把上面这些坑挨个对一遍，八成以上的故障其实都能提前避开。
