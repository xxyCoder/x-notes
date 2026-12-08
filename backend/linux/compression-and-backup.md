# Linux 文件压缩、打包与备份

## 8.1 压缩文件的用途与技术

### 1. 压缩、打包与备份

| 概念 | 作用 | 典型工具 |
| --- | --- | --- |
| 压缩 | 减少数据体积，节省存储空间和传输量 | `gzip`、`bzip2`、`xz` |
| 打包 | 将多个文件、目录合成一个归档文件 | `tar` |
| 备份 | 保存数据及必要属性，供以后还原 | `tar`、`xfsdump` |

```text
多个文件、目录 → tar 打包 → gzip 压缩 → backup.tar.gz
```

**打包不等于压缩；备份也不一定需要压缩。**

### 2. 压缩的基本原理与取舍

压缩通过更紧凑的编码减少数据体积；gzip、bzip2、xz 都是无损压缩工具，解压后恢复原始数据。

- 文本等重复较多的数据，通常容易压缩；已经压缩的数据，再次压缩的收益通常较小。
- 压缩效果需要与处理时间、资源消耗一起考虑。
- 若以“压缩后大小 ÷ 原始大小”表示压缩比，数值越小，压缩后的体积越小。
- 扩展名只是命名约定，修改扩展名不会转换文件格式。

## 8.2 Linux 常见的压缩命令

### 1. 格式与工具

| 工具或格式 | 常用扩展名 | 特点 |
| --- | --- | --- |
| `gzip` | `.gz` | 压缩较快，应用广泛 |
| `bzip2` | `.bz2` | 通常比 gzip 压得更小，但压缩较慢 |
| `xz` | `.xz` | 通常更省空间，但压缩耗时较长 |
| tar 归档 | `.tar` | 仅打包，没有压缩 |
| tar + gzip | `.tar.gz`、`.tgz` | 打包后使用 gzip 压缩 |
| tar + bzip2 | `.tar.bz2` | 打包后使用 bzip2 压缩 |
| tar + xz | `.tar.xz` | 打包后使用 xz 压缩 |

压缩效果和速度取决于数据及参数，表中是一般取舍，不是绝对排名。

`gzip`、`bzip2`、`xz` 主要处理单个文件；要把多个文件或整个目录合成一个压缩包，通常先用 tar 打包。

### 2. 常用参数

| 参数 | 含义 |
| --- | --- |
| `-d` | 解压缩 |
| `-c` | 将结果写到标准输出，不替换源文件 |
| `-t` | 检查压缩文件完整性 |
| `-v` | 显示处理信息 |
| `-1`～`-9` | 调整压缩等级，具体效果取决于工具 |
| `-k` | 保留源文件，例如 `bzip2 -k`、`xz -k` |

以 gzip 为例：`-1` 偏向速度，`-9` 偏向更小体积，默认 `-6`。

```bash
# 压缩：默认用 services.gz 替换源文件
gzip services

# 解压：默认用 services 替换压缩文件
gzip -d services.gz

# 保留源文件，将压缩结果保存到另一个文件
gzip -c services > services.gz

# 检查完整性
gzip -t services.gz

# bzip2、xz 保留源文件并压缩
bzip2 -k services
xz -k services

# 查看 xz 文件的压缩前后大小等信息
xz -l services.xz
```

**`-c` 输出的是压缩后的二进制数据流，`>` 将它保存到文件，不是把压缩结果转换成文字。**

### 3. 查看与搜索压缩文本

| 格式 | 查看全文 | 分页查看 | 搜索文本 |
| --- | --- | --- | --- |
| gzip | `zcat` | `zless`、`zmore` | `zgrep` |
| bzip2 | `bzcat` | `bzless`、`bzmore` | `bzgrep` |
| xz | `xzcat` | `xzless`、`xzmore` | `xzgrep` |

```bash
zless services.gz
zgrep -n 'http' services.gz
```

这些工具可以边解压边查看或搜索，不必先生成解压后的文件。

## 8.3 打包命令 tar

### 1. 核心参数

| 参数 | 含义 |
| --- | --- |
| `-c` | 创建归档 |
| `-t` | 列出归档成员 |
| `-x` | 解包 |
| `-f` | 指定归档文件 |
| `-v` | 显示文件名；列出归档时同时显示详细属性 |
| `-z` | 使用 gzip，对应 `.tar.gz` |
| `-j` | 使用 bzip2，对应 `.tar.bz2` |
| `-J` | 使用 xz，对应 `.tar.xz` |
| `-C` | 切换到指定目录后操作 |
| `-p` | 解包时按归档记录恢复权限 |
| `-P` | 允许保留、使用绝对路径 |
| `--exclude` | 排除匹配的文件或目录 |

- `c / t / x`：创建、查看、解开，三选一。
- `z / j / J`：选择压缩格式，最多选一个。
- `-f` 后紧跟归档文件名，单独写成 `-f 文件名` 更清楚。
- 不加压缩参数，得到的通常就是 `.tar` 文件。

### 2. 创建、查看与解包

```bash
# 仅打包
tar -cv -f etc.tar /etc

# 打包并压缩
tar -zcv -f etc.tar.gz /etc
tar -jcv -f etc.tar.bz2 /etc
tar -Jcv -f etc.tar.xz /etc

# 查看归档中的文件名与属性
tar -ztv -f etc.tar.gz

# 解压到 /tmp
tar -zxv -f etc.tar.gz -C /tmp

# 仅解出其中一个文件
tar -zxv -f etc.tar.gz -C /tmp etc/hosts
```

**`-t` 查看的是归档成员列表，不是文件正文。**

仅解出一个文件时，必须使用归档中记录的路径。例如归档里是 `etc/hosts`，就不能写成 `/etc/hosts`。

### 3. -C：切换操作目录

**`tar -C 目录` 可以理解成 tar 自己临时执行一次 `cd`，不会改变终端当前所在的目录。目标目录需要提前存在。**

#### 解包：决定解到哪里

假设 `/tmp/backup.tar.gz` 中有：

```text
etc/hosts
etc/passwd
```

执行：

```bash
mkdir -p /tmp/restore
tar -zx -f /tmp/backup.tar.gz -C /tmp/restore
```

得到：

```text
/tmp/restore/etc/hosts
/tmp/restore/etc/passwd
```

路径关系：

```text
-C 指定的目录   + 归档内部的路径 = 解包后的路径
/tmp/restore/  + etc/hosts      = /tmp/restore/etc/hosts
```

**`-C` 不会去掉或替换归档路径中的 `etc`，所以结果不是 `/tmp/restore/hosts`。**

#### 打包：决定从哪里找文件

```bash
tar -zc -f /tmp/backup.tar.gz -C /etc hosts passwd
```

执行过程：

1. 将归档保存为 `/tmp/backup.tar.gz`。
2. tar 切换到 `/etc`。
3. 找到后面指定的 `hosts`、`passwd`，将它们打包。

归档内部记录的是：

```text
hosts
passwd
```

这个归档再解到 `/tmp/restore` 时，得到 `/tmp/restore/hosts`、`/tmp/restore/passwd`。

**打包时，`-C` 决定从哪里找后面的文件；解包时，`-C` 决定把文件解到哪里。**

### 4. 相对路径与绝对路径

打包 `/etc` 时，tar 默认移除成员路径开头的 `/`：

```text
原路径：/etc/hosts
归档中：etc/hosts
解压到 /tmp 后：/tmp/etc/hosts
```

`Removing leading '/' from member names` 通常只是说明移除了开头的 `/`，不代表打包失败。

相对路径便于将备份解到其他位置检查。普通备份通常不需要 `-P`，避免使用绝对路径还原时覆盖系统文件。

### 5. 排除文件与按时间筛选

```bash
# 打包 project，排除依赖目录和日志
tar -zcv -f project.tar.gz \
  --exclude='project/node_modules' \
  --exclude='*.log' \
  project

# 仅打包指定日期后内容修改过的文件
tar -zcv -f etc-new.tar.gz \
  --newer-mtime='2026-12-01' /etc
```

- 通配符模式加引号，避免被 shell 提前展开。
- `--newer-mtime`：依据内容修改时间 `mtime`。
- `--newer`：还考虑状态变更时间 `ctime`。
- 按时间筛选文件，不等于完整记录了删除、重命名等所有变化。
- 归档文件尽量放在被备份目录之外，避免把历史备份也打包进去。

### 6. 管道传递归档流

```bash
tar -c -f - -C / etc | tar -x -f - -C /tmp
```

```text
/etc → tar 归档流 → 管道 → 解包到 /tmp/etc
```

- 创建端的 `-f -`：将归档写到标准输出。
- 解包端的 `-f -`：从标准输入读取归档。
- `|` 连接两端，不生成中间归档文件。

### 7. 权限与 SELinux

**GNU tar 的 `-p` 主要用于解包时恢复归档中的权限，不能理解成“创建备份时加上它就保存了全部属性”。**

- ACL、扩展属性、SELinux 上下文分别有 `--acls`、`--xattrs`、`--selinux` 选项。
- 文件拥有者的恢复还受执行者权限及相关选项影响。
- 系统文件还原后，SELinux 标签不正确，可能导致普通权限正常但服务仍无法访问。

按系统策略恢复 `/etc` 下文件的 SELinux 标签：

```bash
restorecon -Rv /etc
```

参数行为参考：[GNU tar 手册](https://man7.org/linux/man-pages/man1/tar.1.html)。

## 8.4 XFS 文件系统的备份与还原

### 1. 工具与使用条件

| 工具 | 用途 |
| --- | --- |
| `xfsdump` | 备份 XFS 文件系统 |
| `xfsrestore` | 还原 xfsdump 生成的备份 |

**以分区为例，xfsdump 可以把某个采用 XFS 文件系统的分区中的文件、目录及其属性，备份成一个文件。XFS 描述的是文件系统格式，里面的普通文件并不叫“XFS 文件”。**

假设 `/dev/vda2` 格式化为 XFS，并挂载到 `/boot`：

```text
分区 /dev/vda2 → XFS 文件系统 → 挂载到 /boot
                                    │
                                    │ xfsdump
                                    ↓
                             /srv/boot.dump
```

- `/dev/vda2`：提供存储空间的分区。
- `/boot`：访问该文件系统的入口，也是备份命令中指定的来源。
- `/srv/boot.dump`：输出的备份文件。

**xfsdump 按文件及其属性进行备份，不会把整个分区连空闲空间都逐字节复制下来。**

- 备份源必须是已挂载的 XFS 文件系统，通常使用 root 权限。
- 一次备份针对一个文件系统，不会自动跨越到其他挂载的文件系统。
- 备份格式由 xfsrestore 解析，不能用 tar 解包。
- 本机备份记录位于 `/var/lib/xfsdump/inventory`。

### 2. 完整备份与增量备份

| 等级 | 含义 |
| --- | --- |
| level 0 | 完整备份 |
| level 1～9 | 相对于某次较低等级备份，保存发生变化的文件 |

**默认以最近一次等级低于当前等级的备份作为基准。备份等级不是压缩等级。**

```text
周一 level 0：完整备份
周二 level 1：相对周一的变化
周三 level 2：相对周二的变化
```

如果周三仍使用 level 1，它仍然相对周一的 level 0，包含周一以来的变化，而不是仅包含周二以来的变化。

还原必须按所需备份链的依赖顺序处理。上面的 level 0 → 1 → 2，需要先还原 0，再还原对应的 1、2。

### 3. 备份与查询

示例前提：`/boot` 是独立、已挂载的 XFS 文件系统，`/srv` 存在且不在该文件系统内。

```bash
# 完整备份
xfsdump -l 0 -L boot_all -M boot_all -f /srv/boot.dump /boot

# 增量备份
xfsdump -l 1 -L boot_inc -M boot_inc -f /srv/boot.dump1 /boot

# 查看本机备份记录
xfsdump -I
xfsrestore -I
```

| 参数 | 含义 |
| --- | --- |
| `-l` | 备份等级，小写 L |
| `-L` | 备份会话标签，标记“哪一次备份” |
| `-M` | 存储媒体标签，标记“哪一份存储媒体” |
| `-f` | 指定备份文件或设备 |
| `-I` | 查询本机备份清单，大写 i；不是列出归档内所有文件 |

#### -L 与 -M 的区别

假设一次 `/home` 备份的数据太多，需要两盒磁带：

```text
这次备份：home_20261208        ← -L，标记整次备份
    ├── 第一盒磁带：tape_01   ← -M，标记存储媒体
    └── 第二盒磁带：tape_02   ← -M，标记存储媒体
```

**一次备份会话可以涉及多份存储媒体，所以需要分别标记。**如果只是备份成一个普通文件，两种标签的区别不明显，可以像前面的例子一样取相同名字。

- `-L`、`-M` 都只是说明标签，不会创建目录、选择磁盘或决定文件名。
- 真正的保存位置由 `-f` 决定，备份来源是命令末尾的 `/boot`。
- 两个标签可以不写，但 xfsdump 通常会在运行时交互询问；提前写进命令可以避免这部分询问。
- 注意区分小写 `-l 0`（完整备份）和大写 `-L boot_all`（给本次备份命名）。

### 4. 完整还原与增量还原

```bash
# 将完整备份还原到另一目录
mkdir -p /tmp/boot
xfsrestore -f /srv/boot.dump /tmp/boot

# 再还原对应的增量备份
xfsrestore -f /srv/boot.dump1 /tmp/boot
```

**直接还原到已有目录，不等于精确回滚到旧状态：同名文件可能被覆盖，后来新增的文件可能仍然保留。**

需要检查备份内容时，可以先还原到单独目录，再与当前数据比较：

```bash
diff -r /boot /tmp/boot
```

### 5. 部分还原与交互模式

```bash
# 只还原备份中的 grub2 目录
mkdir -p /tmp/boot-partial
xfsrestore -f /srv/boot.dump -s grub2 /tmp/boot-partial

# 交互选择要还原的文件
mkdir -p /tmp/boot-interactive
xfsrestore -f /srv/boot.dump -i /tmp/boot-interactive
```

`-s` 后的路径相对于备份文件系统的根，例如 `grub2`，不是原系统中的 `/boot/grub2`。

| 交互命令 | 用途 |
| --- | --- |
| `ls`、`cd`、`pwd` | 浏览备份内容 |
| `add` | 加入还原列表 |
| `delete` | 从还原列表移除，不是删除磁盘文件 |
| `extract` | 开始还原 |
| `quit` | 退出 |

xfsdump 支持通过 `-s` 选择文件系统内的子目录，但这种子目录备份不能作为增量备份的基准。

备份等级与子目录限制参考：[xfsdump 手册](https://man7.org/linux/man-pages/man8/xfsdump.8.html)。
