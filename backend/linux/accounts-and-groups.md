# Linux 账号与群组

```bash
$ id alice
uid=1000(alice) gid=1000(alice) groups=1000(alice),1001(projecta)
```

- `uid` 是用户 ID。用户 `alice` 的 UID 为 1000。
- `gid` 是主群组 ID。这里主群组也叫 `alice`，GID 恰好也是 1000。
- `groups` 列出所属群组。除了主群组，`alice` 还加入了 `projecta`（GID 1001）。

## 1. 本地账号、家目录与登录 Shell

### 本地账号文件

| 文件 | 每行记录 | 字段顺序 |
| --- | --- | --- |
| `/etc/passwd` | 一个用户的基本信息 | `用户名:密码占位符:UID:主群组GID:说明:家目录:登录Shell` |
| `/etc/shadow` | 一个用户的密码和有效期 | `用户名:密码哈希:上次改密日:最短天数:最长天数:提醒天数:宽限天数:账号到期日:保留` |
| `/etc/group` | 一个群组的 GID 和成员 | `组名:群组密码占位符:GID:成员列表` |
| `/etc/gshadow` | 一个群组的密码、管理员和成员 | `组名:群组密码哈希:管理员列表:成员列表` |

- `:` 分隔字段，空字段也占一列。`alice:x:1000:` 末尾的 `:` 表示第 4 列为空。列表内用逗号分隔，如 `alice,bob`。
- 两个用户文件按用户名关联，两个群组文件按组名关联。用户的主群组通过 GID 关联，附加群组通过成员列表里的用户名关联。
- 查文件格式用 `man 5 passwd`、`man 5 shadow`、`man 5 group`、`man 5 gshadow`。`man passwd` 通常查到的是修改密码的命令。

### 账号记录与 UID

```text
alice:x:1000:1000:Alice:/home/alice:/bin/bash
```

| 字段 | 示例 | 含义 |
| --- | --- | --- |
| 1 | `alice` | 用户名，按此名称查找 `/etc/shadow` 中的记录 |
| 2 | `x` | 密码占位符，密码哈希保存在 `/etc/shadow` |
| 3 | `1000` | UID |
| 4 | `1000` | 主群组 GID，按此编号在 `/etc/group` 中查找组名 |
| 5 | `Alice` | 用户说明，如姓名 |
| 6 | `/home/alice` | 家目录 |
| 7 | `/bin/bash` | 登录 Shell |

UID 0 对应超级用户身份，其余 UID 的大小与权限高低无关。CentOS 7 默认将 1～999 留给系统账号，普通用户的分配范围为 1000～60000。各发行版的默认范围有差异。

### 创建与修改账号

```text
useradd [-m | -M] [其他选项] 用户名
usermod 选项 用户名
```

方括号表示可省略，`|` 表示二选一，实际输入时不写这些符号。`useradd` 的 `-m` 强制创建家目录，`-M` 跳过创建，两者都省略时按默认配置处理。

| 常用写法 | 作用 |
| --- | --- |
| `-u UID` | 指定用户 ID |
| `-g 组名` | 指定一个已有群组作为主群组 |
| `-G 组名1,组名2` | 指定附加群组，逗号两侧不加空格 |
| `-c "用户说明"` | 设置说明，含空格时用引号括起来 |
| `-d 家目录路径` | 指定家目录的绝对路径 |
| `-s Shell路径` | 指定登录 Shell 的绝对路径 |

```bash
sudo useradd -m -s /bin/bash alice
sudo passwd alice
```

`-m` 不带参数，`-s` 后紧跟 Shell 路径 `/bin/bash`，最后的 `alice` 是用户名。新账号的密码字段通常为 `!` 或 `!!`，设置密码后才能用密码登录。

### useradd 的默认值与初始化过程

```text
useradd -m -s /bin/bash alice
    ├── 分配 UID，确定主群组 GID
    ├── 写入 /etc/passwd 和 /etc/shadow
    ├── 创建同名私有群组时，写入 /etc/group 和 /etc/gshadow
    └── 创建 /home/alice，复制 /etc/skel 的内容，设置归属和权限
```

| 来源 | 格式与示例 | 作用 |
| --- | --- | --- |
| `/etc/default/useradd` | `键=值`，如 `HOME=/home`、`SHELL=/bin/bash`、`SKEL=/etc/skel` | 家目录基础路径、登录 Shell、模板目录等，可用 `useradd -D` 查看 |
| `/etc/login.defs` | 键和值用空白分隔，如 `UID_MIN 1000`、`PASS_WARN_AGE 7` | UID/GID 分配范围、密码期限、家目录权限等 |
| `/etc/skel/` | 模板目录，包含 `.bashrc`、`.bash_profile` 等文件 | 创建家目录时复制其中的内容 |

启用私有群组时，未指定 `-g` 的新用户默认以同名群组为主群组。因此即使 `useradd -D` 显示 `GROUP=100`，`alice` 的主群组仍是 `alice`。

```bash
# UID 1500 尚未占用，users 群组已存在
sudo useradd -m -u 1500 -g users -c "Bob Chen" bob
```

对应的 `/etc/passwd` 记录中，第 3 列是 1500，第 4 列是 `users` 的 GID，第 5 列是 `Bob Chen`。

### 家目录路径与实际文件

| 操作 | `/etc/passwd` 第 6 列 | 磁盘上的目录 |
| --- | --- | --- |
| `useradd -m` | 记录家目录路径，可用 `-d` 指定 | 创建家目录，复制模板 |
| `useradd -M` | 仍记录路径 | 跳过创建 |
| `usermod -d` | 改为新路径 | 原文件留在原处 |
| `usermod -d` 配合 `-m` | 改为新路径 | 同时迁移原有内容 |

```bash
sudo usermod -d /data/alice -m alice
```

`/etc/skel/.bashrc` 只在初始化家目录时复制一次。以后修改模板，已有用户的 `~/.bashrc` 保持原样。

### 登录 Shell 与服务账号

```bash
sudo usermod -s /bin/bash alice
sudo useradd -r -M -s /sbin/nologin appuser
```

`-s` 指定 `/etc/passwd` 第 7 列。修改后，下次登录才会启动新的 Shell，当前 Shell 不变。

服务账号 `appuser` 从系统 UID 范围分配编号（`-r`），不创建家目录（`-M`）。`/sbin/nologin` 拒绝交互式登录，后台服务仍可用这个账号运行。

## 2. 主群组与附加群组

### 群组记录与成员列表

```text
/etc/passwd    alice:x:1000:1000:Alice:/home/alice:/bin/bash
/etc/group     alice:x:1000:
               projecta:x:1001:alice,bob
/etc/gshadow   projecta:!:teacher:alice,bob
```

- **主群组**（Primary Group，也叫初始群组）每个账号只有一个。用 `/etc/passwd` 第 4 列的 GID 去匹配 `/etc/group` 第 3 列。这里 1000 对应 `alice`，所以 `alice:x:1000:` 的成员列表可以为空。
- **附加群组**（Supplementary Groups）可以有多个。按用户名查 `/etc/group` 第 4 列，成员之间用逗号分隔。`alice` 和 `bob` 都在 `projecta` 的成员列表里。

| 字段 | `/etc/group` | `/etc/gshadow` |
| --- | --- | --- |
| 1 | 组名 `projecta` | 组名 `projecta` |
| 2 | 群组密码占位符 `x` | 群组密码哈希，`!` 表示没有可用的群组密码 |
| 3 | GID `1001` | 群组管理员 `teacher` |
| 4 | 成员列表 `alice,bob` | 成员列表 `alice,bob` |

`/etc/group` 与 `/etc/gshadow` 按组名关联。`teacher` 可以通过 `gpasswd` 管理 `projecta` 的成员。群组密码与管理员分别配置，禁用群组密码不影响管理员身份。

### 修改成员关系

```text
usermod -g 主群组 用户名
usermod [-a] -G 附加群组列表 用户名
gpasswd -d 用户名 组名
```

`usermod` 修改账号，用户名放最后。`gpasswd` 管理群组，组名放最后。`-aG` 是 `-a -G` 的合写，`-a` 需要配合 `-G` 使用。

假设 `alice` 的主群组是 `alice`，附加群组是 `wheel` 和 `projecta`。下表每行都从这个状态开始，目标群组均已存在。

| 命令 | 修改后的主群组 | 修改后的附加群组 |
| --- | --- | --- |
| `sudo usermod -g users alice` | users | wheel、projecta |
| `sudo usermod -G projectb alice` | alice | projectb |
| `sudo usermod -aG projectb alice` | alice | wheel、projecta、projectb |
| `sudo gpasswd -d alice projecta` | alice | wheel |

`-g` 改主群组 GID，`-G` 重新指定整个附加群组列表。只想追加 `projectb` 时用 `-aG`。直接写 `-G projectb` 会移除原有的 `wheel` 和 `projecta`。

### 群组的创建、改名与删除

```text
groupadd [-g GID] 组名
groupmod -n 新组名 原组名
groupdel 组名
```

`sudo groupadd projecta` 自动分配 GID。指定编号时写成 `sudo groupadd -g 1001 projecta`，前提是 1001 尚未占用。

如果只需改名，直接用 `sudo groupmod -n backend legacy`。GID 不变，已有文件仍属于这个组。

**只要还有用户把该组作为主群组，`groupdel` 默认就会拒绝删除。** 主群组记录在 `/etc/passwd` 第 4 列，单看 `/etc/group` 的成员列表会漏掉这些用户。

```bash
$ getent group legacy
legacy:x:2000:
$ awk -F: '$4 == 2000 {print $1}' /etc/passwd
carol
```

`getent group 组名` 查询群组记录。`awk -F:` 按冒号分列，`$4 == 2000` 筛选主群组 GID 为 2000 的账号，`print $1` 输出用户名。

`legacy` 的成员列表为空，但 `carol` 的主群组 GID 仍是 2000。若准备停用 `legacy`，先将 `carol` 的主群组改为已有的 `users`，再检查旧 GID 的使用情况。

```bash
sudo usermod -g users carol
awk -F: '$4 == 2000 {print $1}' /etc/passwd
sudo find / -gid 2000
```

确认没有本地用户再以它为主群组，处理好仍归该组的文件后，再执行 `sudo groupdel legacy`。删除组名不会改写文件 inode 中的 GID。

## 3. 密码认证与有效期

### 密码校验、修改与锁定

`/etc/passwd` 通常所有用户都能读，方便程序查询账号信息。密码哈希单独保存在访问受限的 `/etc/shadow` 中，两个文件按用户名关联。验证密码时，按保存的算法和盐值对输入的密码做同样的哈希运算，再比较结果。

```text
passwd [用户名]
passwd -S [用户名]
passwd -l 用户名
passwd -u 用户名
```

```bash
passwd                 # 修改自己的密码，通常需要验证旧密码
sudo passwd alice      # 管理员重设 alice 的密码，无需旧密码
sudo passwd -S alice   # 查看密码状态
sudo passwd -l alice   # 锁定密码
sudo passwd -u alice   # 解锁密码
```

普通用户没有 `/etc/shadow` 的写权限。常见配置下，`passwd` 属于 root 且设置了 SUID，程序执行时取得 root 的有效 UID。PAM 验证身份、检查新密码，随后更新密码哈希和修改日期。调用它的 Shell 权限不变。

管理员重设密码时直接生成新哈希，无需知道旧密码。锁定密码则在原哈希前加上 `!`，解锁时移除标记。锁定不会结束已有会话，也未必能阻止 SSH 密钥登录。

### /etc/shadow 字段与 chage 参数

```text
chage -l 用户名
chage [-m 最短天数] [-M 最长天数] [-W 提醒天数] [-I 宽限天数] 用户名
chage -d 上次改密日期 用户名
chage -E 账号到期日期 用户名
```

日期可写成 `YYYY-MM-DD`，间隔直接写天数。`-l` 是小写 L，表示查询，`-I` 是大写 i，设置宽限天数。

```bash
man 5 shadow         # 查字段顺序和含义
chage -l "$USER"     # 查看自己的密码有效期和账号到期日
sudo chage -l alice  # 查看指定用户的有效期
```

```text
alice:密码哈希:16559:5:60:7:5:16679:
```

| 字段 | 示例 | 含义 | 修改方式 |
| --- | --- | --- | --- |
| 1. Login name | `alice` | 用户名 | — |
| 2. Encrypted password | 密码哈希 | 以 `!` 开头或值为 `*` 时不能用于密码认证 | `passwd` |
| 3. Date of last password change | `16559` | 上次修改密码的日期 | `chage -d` |
| 4. Minimum password age | `5` | 至少等 5 天才能再改，`0` 表示随时可改 | `chage -m` |
| 5. Maximum password age | `60` | 密码最长使用 60 天，常见的 `99999` 约为 274 年 | `chage -M` |
| 6. Password warning period | `7` | 提前 7 天提醒 | `chage -W` |
| 7. Password inactivity period | `5` | 密码过期后的宽限天数 | `chage -I` |
| 8. Account expiration date | `16679` | 账号到期日期 | `chage -E` |
| 9. Reserved field | 空 | 保留字段 | — |

第 3、8 列是从 1970-01-01 起经过的天数，代表具体日期。第 4～7 列是时间间隔。

创建账号时，`/etc/login.defs` 中的 `PASS_MIN_DAYS`、`PASS_MAX_DAYS`、`PASS_WARN_AGE` 分别写入第 4～6 列。修改默认值不会更新已有账号。

### 密码到期、宽限期与账号到期

第 4、5 列从上次修改密码的日期算起。第 6、7 列以密码到期日为基准，一个往前减，一个往后加。

```text
第  0 天  05-04  修改密码
第  5 天  05-09  允许再次修改                0 + 5
第 53 天  06-26  登录时开始提醒             60 − 7
第 60 天  07-03  密码到期                    0 + 60
第 65 天  07-08  宽限期结束                 60 + 5
```

`chage -l alice` 将同一条记录换算成日期。

| 输出项 | 示例值 | 含义 |
| --- | --- | --- |
| `Last password change` | 2015-05-04 | 上次修改密码的日期，5 天后可以再次修改 |
| `Password expires` | 2015-07-03 | 上次改密日加 60 天。提前 7 天提醒，过期后登录需先改密 |
| `Password inactive` | 2015-07-08 | 密码到期日加 5 天。宽限期结束后，不能再用旧密码登录并自行改密 |
| `Account expires` | 2015-09-01 | 账号到期后，即使密码仍有效也无法登录 |
| `Minimum number of days between password change` | 5 | 两次修改密码的最短间隔 |
| `Maximum number of days between password change` | 60 | 密码最长有效天数 |
| `Number of days of warning before password expires` | 7 | 提前提醒的天数 |

宽限期内，旧密码还能用于验证身份，但必须先改密才能进入 Shell。修改密码会更新第 3 列，提醒日期、密码到期日和宽限期结束日随之重算。第 8 列的账号到期日保持不变。

```bash
sudo chage -m 5 -M 60 -W 7 -I 10 alice
sudo chage -l alice
```

这次只把宽限期从 5 天改成 10 天。密码仍在第 60 天到期，宽限期结束日从第 65 天推迟到第 70 天。

```bash
sudo chage -d 0 alice           # 下次登录时强制修改密码
sudo chage -E 2027-12-31 alice  # 设置账号到期日
sudo chage -E -1 alice          # 取消账号到期日
```

管理员分配初始密码后，`chage -d 0` 将第 3 列设为特殊值 `0`。用户下次登录时先用初始密码验证身份，再设置自己的新密码。

## 4. 登录会话与进程身份

### 登录时如何确定进程身份

内核为每个进程维护**进程凭据**，其中包括 UID、GID 和附加群组列表。修改 `USER` 等环境变量不会改变进程凭据。

```text
alice 使用本地密码登录
    ↓
查 /etc/passwd，取得 UID、主群组 GID、家目录和登录 Shell
    ↓
查 /etc/shadow，验证密码，检查密码和账号是否到期
    ↓
查 /etc/group，找出成员列表包含 alice 的附加群组
    ↓
登录程序设置进程凭据
    UID 1000，有效 GID 1000（alice），附加群组 projecta
    ↓
进入 /home/alice，启动 /bin/bash
```

**有效群组**（Effective Group）是进程当前使用的群组。刚登录时，Shell 的有效群组通常是账号的主群组。普通子进程继承父进程的凭据。

### 为什么 `id` 和 `id alice` 的结果会不同

`alice` 登录后，管理员执行 `usermod -aG projectb alice`。这条命令更新了账号配置，已运行的 Shell 仍保留原来的进程凭据。

| 在原 Shell 中执行 | 查询来源 | 能否看到 `projectb` |
| --- | --- | --- |
| `id`、`groups` | 从 Shell 继承的进程凭据 | 不能 |
| `id alice`、`groups alice` | 账号数据库 | 能 |

在原 Shell 中执行 `bash`，子 Shell 仍会继承旧群组列表。重新登录后，新会话按最新配置初始化，原会话不受影响。

`id -g` 查看有效 GID，`id -G` 查看所有群组 ID。加 `-n` 显示组名，如 `id -gn`、`id -Gn`。

## 5. 文件归属与访问权限

### 从 inode 到用户名和组名

```text
/home/alice 的 inode                 本地名称解析
├── UID 1000 ──→ /etc/passwd 第 3 列匹配 1000 ──→ 用户 alice
└── GID 1000 ──→ /etc/group  第 3 列匹配 1000 ──→ 群组 alice
```

```bash
$ ls -ld /home/alice
drwx------ 2 alice alice 4096 May 4 10:00 /home/alice
$ ls -ldn /home/alice
drwx------ 2 1000 1000 4096 May 4 10:00 /home/alice
```

`ls -l` 把 inode 中的 UID、GID 解析为名称，`ls -ln` 直接显示数字。只改用户名、组名，编号不变，原有文件的归属也不变。

### 访问已有文件

普通用户访问文件时，内核根据进程凭据判断访问权限。按传统的九位权限，以下三类身份依次匹配，只取首个匹配项的权限，不累加。

1. 进程的用户 ID 匹配文件拥有者，使用拥有者权限。
2. 文件属组匹配进程的有效群组或任一附加群组，使用群组权限。
3. 其余情况使用其他人权限。

```text
-rw-r----- 1 bob projecta 128 May 4 10:00 report.txt
```

`alice` 的有效群组是 `alice`，附加群组中有 `projecta`。她可以按群组权限 `r--` 读取 `report.txt`，无需执行 `newgrp`。

### 新文件的属组与 newgrp 的工作原理

新建文件的拥有者通常取创建进程的有效 UID，属组通常取有效 GID。父目录设置 SGID 时，新文件继承父目录的属组。

`newgrp 组名` 为当前用户启动一个使用目标群组的新 Shell。在没有设置 SGID 的目录里，`alice` 可以用 `newgrp projecta` 让新建文件归 `projecta` 组。

```text
原 Shell（UID 1000，有效 GID 1000，组名 alice）
  │
  ├── touch a.txt          → a.txt 属于 alice:alice
  │
  ├── newgrp projecta
  │     │
  │     └── 新 Shell（UID 1000，有效 GID 1001，组名 projecta）
  │           ├── touch b.txt  → b.txt 属于 alice:projecta
  │           └── exit         → 新 Shell 结束
  │
  └── 原 Shell 继续执行，有效 GID 仍为 1000
```

原 Shell 启动 `newgrp` 后等待。权限检查通过后，`newgrp` 设置群组身份并启动新 Shell。`touch` 继承新 Shell 的有效 GID，内核创建 `b.txt` 时把 1001 写入 inode。`a.txt` 的 GID 仍是 1000。

```bash
$ groups
alice projecta
$ id -gn
alice
$ touch a.txt
$ newgrp projecta
$ groups
projecta alice
$ id -gn
projecta
$ touch b.txt
$ ls -l a.txt b.txt
-rw-r--r-- 1 alice alice    0 May 4 10:00 a.txt
-rw-r--r-- 1 alice projecta 0 May 4 10:01 b.txt
$ exit
$ id -gn
alice
```

`exit` 结束新 Shell，原 Shell 继续执行。它的有效 GID 一直是 1000，`/etc/passwd` 里的主群组也没变。在新 Shell 里，`groups` 把 `projecta` 列在首位，`id -gn` 输出 `projecta`，而 `id alice` 查到的主群组仍是 `alice`。

### UID 与家目录归属不一致

以开头 UID 为 1000 的账号为例。假设只把 `/etc/passwd` 中 `alice` 的 UID 改成 2000，文件的 inode 没变。原来的 UID 1000 查不到用户名，GID 1000 仍能查到组名。

```bash
$ ls -ld /home/alice
drwx------ 2 1000 alice 4096 May 4 10:00 /home/alice
```

`alice` 重新登录后，进程的 UID 是 2000，匹配不上目录的拥有者 1000。虽然组名仍是 `alice`，但目录权限为 `700`，群组没有 `x` 权限，所以进不了家目录。

### 删除账号后的遗留文件

```text
userdel [-r] 用户名
find 起始目录 -user 用户名
find 起始目录 -uid UID
find 起始目录 -gid GID
```

```bash
id alice                  # 记录 UID，方便删除后查找遗留文件
sudo find / -user alice   # 删除前检查家目录以外的文件
```

| 命令 | 删除范围 |
| --- | --- |
| `sudo userdel alice` | 删除账号及相关群组成员记录，保留家目录 |
| `sudo userdel -r alice` | 同时删除家目录和个人邮箱 |

`-r` 不会清理 `/srv/projecta` 等目录下的个人文件。假设原 UID 为 1000，删除后仍可用 `sudo find / -uid 1000` 查找。以后复用这个 UID 的账号会取得遗留文件的拥有者身份。

## 6. 访问控制列表（ACL）

### 为什么需要 ACL

传统 Linux 权限模型只有三种身份。

| 身份 | 含义 |
| --- | --- |
| owner | 文件拥有者 |
| group | 文件所属群组 |
| others | 其他人 |

假设目录 `/srv/projecta` 的权限为 `770`。

- 拥有者和所属群组都有 `rwx` 权限。
- `myuser1` 不属于该群组，需要单独给他 `r-x` 权限。
- 其他人没有任何权限。

传统权限模型无法单独给 `myuser1` 分配权限。**ACL（Access Control List，访问控制列表）允许针对指定用户、指定群组，单独设置文件或目录的权限。**

常见的 ext4、XFS 文件系统通常默认支持 ACL。

### ACL 的基本操作

```text
getfacl 文件或目录
setfacl [选项] 权限规则 文件或目录
```

`getfacl` 查看 ACL，`setfacl` 设置 ACL。

| setfacl 参数 | 作用 |
| --- | --- |
| `-m` | 新增或修改 ACL 规则 |
| `-x` | 删除指定 ACL 规则 |
| `-n` | 禁止自动重新计算 `mask` |
| `-b` | 删除所有扩展 ACL，保留基础权限 |
| `-k` | 删除默认 ACL |
| `-R` | 递归设置已有文件和子目录 |
| `-d` | 设置默认 ACL，仅适用于目录 |

`-m` 后写 `[d:]类型:名称:权限`，`-x` 删除指定用户或群组的规则时写 `[d:]类型:名称`。`d:` 表示默认 ACL。`-b` 和 `-k` 后直接接路径。

| 权限规则 | 示例 | 含义 |
| --- | --- | --- |
| `u::权限` | `u::rwx` | 文件拥有者的权限 |
| `u:用户名:权限` | `u:vbird1:rx` | 指定用户 vbird1 的权限 |
| `g::权限` | `g::rw` | 文件所属群组的权限 |
| `g:群组名:权限` | `g:mygroup1:rx` | 指定群组 mygroup1 的权限 |
| `o::权限` | `o::r` | 其他人的权限 |
| `m::权限` | `m::rx` | 有效权限上限 |
| `d:u:用户名:权限` | `d:u:vbird1:rx` | 指定用户的默认继承权限 |
| `d:g:群组名:权限` | `d:g:mygroup1:rx` | 指定群组的默认继承权限 |

用户或群组名称留空，表示文件原本的拥有者或所属群组。

```bash
setfacl -m u:vbird1:rx acl_test1    # 给指定用户设置权限
setfacl -m g:mygroup1:rx acl_test1  # 给指定群组设置权限
setfacl -m u::rwx acl_test1         # 修改文件拥有者的权限
getfacl acl_test1                   # 查看 ACL
```

```text
# file: acl_test1
# owner: root
# group: root
user::rwx
user:vbird1:r-x
group::r--
group:mygroup1:r-x
mask::r-x
other::r--
```

### mask（有效权限上限）

#### mask 的作用范围

**文件所属群组也受 `mask` 限制。** 只有文件拥有者和其他人的权限不受限制，也不参与 `mask` 的计算。

| ACL 条目 | 是否受 mask 限制 |
| --- | --- |
| 文件拥有者 `user::` | 否 |
| 指定用户 `user:vbird1:` | 是 |
| 文件所属群组 `group::` | 是 |
| 指定群组 `group:mygroup1:` | 是 |
| 其他人 `other::` | 否 |

#### 没有指定 mask 时，默认值怎么算？

执行 `setfacl -m` 时，如果没有指定 `mask`，默认将文件所属群组、所有指定用户和指定群组的**设置权限取并集（按位或）**，得到新的 `mask`。

上面 `acl_test1` 的 `mask::r-x` 就是这样算出来的。

```text
group::r--           100
user:vbird1:r-x      101
group:mygroup1:r-x   101
------------------------ 按位或
mask::r-x            101
```

三个条目中只要有一个设置了 `x`，`mask` 就包含 `x`。文件拥有者虽然有 `w`，但这三个条目都没有 `w`，所以 `mask` 也没有 `w`。

#### 每个条目的有效权限怎么算？

对受限制的条目，取该条目的设置权限与 `mask` 的**交集（按位与）**。`mask` 只能限制权限，不能给条目增加权限。

```text
实际有效权限 = 设置的权限 ∩ mask
```

| 设置权限 | mask | 实际有效权限 |
| --- | --- | --- |
| `rwx` | `rwx` | `rwx` |
| `rwx` | `r-x` | `r-x` |
| `r-x` | `r--` | `r--` |
| `rw-` | `r-x` | `r--` |
| `rwx` | `---` | `---` |

把 `acl_test1` 的 `mask` 手动收紧为 `r--`。

```bash
setfacl -m m:r acl_test1
getfacl acl_test1
```

```text
user::rwx
user:vbird1:r-x       #effective:r--
group::r--
group:mygroup1:r-x    #effective:r--
mask::r--
other::r--
```

`vbird1` 和 `mygroup1` 的设置权限仍是 `r-x`，实际生效的权限只有 `r--`。`getfacl` 用 `#effective` 标出受限后的有效权限。

#### 手动设置的 mask 会一直保留吗？

即使上次手动设置过 `mask`，下次执行 `setfacl -m` 时默认仍会重新计算。假设要给文件所属群组增加写权限，下面三种做法都从上面的 `mask::r--` 开始。

| 命令 | 修改后的 mask | 文件所属群组的有效权限 | vbird1 和 mygroup1 的有效权限 |
| --- | --- | --- | --- |
| `setfacl -m g::rw acl_test1` | `rwx` | `rw-` | `r-x` |
| `setfacl -n -m g::rw acl_test1` | `r--` | `r--` | `r--` |
| `setfacl -m g::rw,m::rw acl_test1` | `rw-` | `rw-` | `r--` |

- **自动计算**时，`rw- ∪ r-x ∪ r-x = rwx`。虽然只改了文件所属群组，`vbird1` 和 `mygroup1` 原先被限制的执行权限也恢复了。
- **加 `-n`** 保留已有的 `mask::r--`，文件所属群组新设置的写权限也无法生效。
- **显式指定 `m::rw`** 允许文件所属群组写入，同时继续限制 `vbird1` 和 `mygroup1` 的执行权限。

#### ls -l 显示的权限

以调整 `mask` 之前的 `acl_test1` 为例。

```bash
$ ls -l acl_test1
-rwxr-xr--+ 1 root root 0 Jul 21 17:33 acl_test1
```

```text
-  rwx  r-x  r--  +
   │    │    │    └── 扩展访问控制信息
   │    │    └─────── others
   │    └──────────── mask
   └───────────────── owner
```

权限末尾的 `+` 表示存在扩展访问控制信息。**存在 ACL mask 时，中间三位显示的是 mask。** 这里 `mask::r-x`，文件所属群组的权限只有 `group::r--`。完整权限用 `getfacl` 查看。

此时执行 `chmod g-x acl_test1` 会把 `mask` 从 `r-x` 改为 `r--`，`vbird1` 和 `mygroup1` 都会失去执行权限。没有 `mask` 时，`ls -l` 的中间三位和 `chmod g` 修改的权限才直接对应 `group::`。

### 默认 ACL 与权限继承

#### 普通 ACL 不会自动继承

```bash
setfacl -m u:myuser1:rx /srv/projecta
```

这条规则只作用于 `/srv/projecta` 目录本身。

- `r` 允许查看目录中的文件名。
- `x` 允许进入目录。
- 没有 `w`，无法在该目录下创建、删除或重命名文件。

能否读取、修改已有文件的内容，还要看文件自身的权限。新建的文件和子目录不会自动继承这条 ACL。

#### 使用默认 ACL 实现继承

```bash
setfacl -m d:u:myuser1:rx /srv/projecta
getfacl /srv/projecta
```

```text
user::rwx
user:myuser1:r-x
group::rwx
mask::rwx
other::---
default:user::rwx
default:user:myuser1:r-x
default:group::rwx
default:mask::rwx
default:other::---
```

- **父目录没有默认 ACL** 时，从程序请求的权限中去掉 `umask` 屏蔽的位。例如，`touch` 请求 `666`，`umask` 为 `077`，新文件权限为 `600`。
- **父目录有默认 ACL** 时，新文件和子目录继承它作为普通 ACL，`umask` 不参与计算。上例中，请求权限的三组位分别限制 `user::`、`mask::` 和 `other::`。

假设 root 在 `/srv/projecta` 下创建文件和子目录。两者都继承了 `user:myuser1:r-x`，但请求权限的中间三位限制了 ACL 的 `mask`。

| 操作 | 请求权限 | ACL mask | `myuser1` 的有效权限 |
| --- | --- | --- | --- |
| `touch test.txt` | `666` | `rw-` | `r-x ∩ rw- = r--` |
| `mkdir logs` | `777` | `rwx` | `r-x ∩ rwx = r-x` |

子目录 `logs` 还会保留一份默认 ACL，供下一级继承。

#### -R 与 default 的区别

| 操作 | 当前目录 | 已有子文件和子目录 | 未来新建文件和子目录 |
| --- | --- | --- | --- |
| 普通 ACL | 生效 | 不影响 | 不影响 |
| `-R` 递归设置普通 ACL | 生效 | 生效 | 不影响 |
| 默认 ACL | 不改变自身访问权限 | 不影响 | 生效 |

### 删除权限与禁止访问

#### 删除指定 ACL 规则

```bash
setfacl -x u:myuser1 /srv/projecta    # 删除指定用户的普通 ACL
setfacl -x d:u:myuser1 /srv/projecta  # 删除指定用户的默认 ACL
setfacl -x g:mygroup1 /srv/projecta   # 删除指定群组的 ACL
```

删除规则时不填写权限字段。

#### 删除全部扩展 ACL 或默认 ACL

```bash
setfacl -b /srv/projecta  # 删除全部扩展 ACL
setfacl -k /srv/projecta  # 仅删除默认 ACL
```

#### 禁止指定用户访问

假设 `pro3` 属于 `projecta` 群组，该群组拥有 `rwx` 权限。

| 操作 | 结果 |
| --- | --- |
| `setfacl -x u:pro3 /srv/projecta` | 删除专属规则，仍然可以通过群组获得权限 |
| `setfacl -m u:pro3:--- /srv/projecta` | 明确指定该用户无权限，无法再通过群组获得权限 |

### ACL 权限判断顺序

```text
是否为文件拥有者？
    是 → 使用 owner 权限
    否 ↓

是否存在该用户专属的 ACL？
    是 → 使用指定用户权限，受 mask 限制
    否 ↓

是否匹配文件所属群组或指定群组？
    是 → 检查匹配的群组权限，受 mask 限制
    否 ↓

使用 others 权限
```

**匹配到对应身份后，即使权限不足，也不会继续向下寻找其他身份来补充权限。**

```text
user::rwx
user:pro3:---
group::rwx
mask::rwx
other::r-x
```

`pro3` 已经匹配到专属用户规则 `user:pro3:---`，即使属于文件所属群组，也无法获得任何权限。

## 7. 使用者身份切换

Linux 日常操作通常使用普通用户，需要管理员权限时再切换身份。

主要有两种方式：

| 命令 | 作用 | 默认需要的密码 |
| --- | --- | --- |
| `su` | 切换到其他用户身份 | 目标用户的密码 |
| `sudo` | 以其他用户的身份执行指定命令 | 当前用户自己的密码 |

两者未指定目标用户时，默认都是 root。

### 一、su（切换用户身份）

#### 1. 基本语法

```bash
su [选项] [用户名]
su [选项] -c "命令" [用户名]
```

| 参数 | 作用 |
| --- | --- |
| `-` | 使用 Login Shell，加载目标用户的登录环境 |
| `-l` | 与 `-` 作用相同 |
| `-m`、`-p` | 保留当前环境变量 |
| `-c` | 执行指定命令，完成后自动退出 |

```bash
su                  # 切换为 root
su -                # 切换为 root 并加载登录环境
su - vbird1         # 切换为 vbird1 并加载登录环境
su -l vbird1        # 同上
su -m vbird1        # 切换身份，保留当前环境变量
exit                # 退出当前 Shell
```

普通用户切换身份通常需要输入目标用户的密码，root 切换到其他用户通常不需要密码。

#### 2. su 与 su - 的区别

**用户身份和 Shell 环境是两个独立的概念。**

假设当前用户是 `dmtsai`，所在目录为 `/home/dmtsai`。

执行：

```bash
su
```

可能得到：

```text
UID=0
USER=dmtsai
PWD=/home/dmtsai
LOGNAME=dmtsai
```

虽然 UID 已经变成 0，拥有 root 权限，但仍保留了部分原用户的环境变量。

执行：

```bash
su -
```

```text
UID=0
USER=root
PWD=/root
HOME=/root
LOGNAME=root
```

| 对比项 | `su` | `su -` |
| --- | --- | --- |
| 用户身份 | root | root |
| Shell 类型 | Non-login Shell | Login Shell |
| 当前工作目录 | 保持原目录 | 切换到目标用户家目录 |
| 环境变量 | 保留部分原有环境 | 重新初始化目标用户环境 |
| 登录配置文件 | 不按登录流程读取 | 按登录流程读取 |

具体保留哪些环境变量受系统配置影响。

完整切换用户环境时使用 `su -`。

#### 3. 只执行一次命令

```bash
su - -c "head -n 3 /etc/shadow"
```

执行过程：

```text
dmtsai 的 Shell
    ↓
输入 root 密码
    ↓
以 root 身份执行指定命令
    ↓
命令执行结束
    ↓
返回 dmtsai 的 Shell
```

无需手动执行 `exit`。

#### 4. 多次切换身份

```bash
su - vbird1
su -
```

实际形成了多层 Shell。

```text
dmtsai Shell
    └── vbird1 Shell
            └── root Shell
```

每次执行 `exit` 只退出当前这一层。

```text
root → exit → vbird1 → exit → dmtsai
```

#### 5. 无法切换到某些系统账号

```bash
su - sshd
```

```text
This account is currently not available.
```

原因是该账号的登录 Shell 设置为：

```text
/sbin/nologin
```

它拒绝交互式登录，但系统仍然可以使用该账号的身份运行程序。

---

### 二、sudo（以其他用户身份执行命令）

#### 1. 基本语法

```bash
sudo [-b] [-u 用户名] 命令 [参数]
```

| 参数 | 作用 |
| --- | --- |
| `-u` | 指定执行命令的用户，默认 root |
| `-b` | 在后台执行命令 |
| `-l` | 查看当前用户被允许执行的命令 |
| `-i` | 启动目标用户的 Login Shell |
| `-k` | 使当前 sudo 认证缓存失效 |

```bash
sudo id                # 以 root 身份执行
sudo -u vbird1 id      # 以 vbird1 身份执行
sudo -l                # 查看自己的 sudo 权限
```

#### 2. 以系统账号身份执行命令

```bash
sudo -u sshd touch /tmp/mysshd
ls -l /tmp/mysshd
```

```text
-rw-r--r-- 1 sshd sshd 0 Jul 21 23:37 /tmp/mysshd
```

虽然 `sshd` 的登录 Shell 是 `/sbin/nologin`，仍然可以通过 `sudo` 直接以它的身份执行 `touch`。

新文件的拥有者也是 `sshd`。

#### 3. 执行多条命令

```bash
sudo -u vbird1 sh -c '
    mkdir -p /home/vbird1/www
    cd /home/vbird1/www &&
    echo "This is index.html file" > index.html
'
```

`sh -c` 启动一个 Shell，执行后面的命令字符串。

```text
sudo
    └── 以 vbird1 身份启动 sh
            ├── mkdir
            ├── cd
            └── echo 及输出重定向
```

整段命令都由 `vbird1` 身份执行，包括重定向操作。

#### 4. sudo 的执行流程

```text
用户执行 sudo
    ↓
根据 sudoers 规则检查授权
    ↓
按配置验证当前用户身份
    ↓
以目标用户身份执行命令
    ↓
命令结束，返回原 Shell
```

能否使用 `sudo` 取决于授权配置。知道自己的密码并不代表拥有 sudo 权限。

---

### 三、/etc/sudoers 权限配置

#### 1. visudo

`/etc/sudoers` 用于配置哪些用户可以通过 sudo，以什么身份执行哪些命令。

```bash
sudo visudo
```

`visudo` 在保存时会检查配置语法，避免语法错误导致 sudo 无法正常使用。

#### 2. 基本语法

```text
用户或群组  主机=(目标用户)  允许执行的命令
```

例如：

```text
vbird1 ALL=(ALL) ALL
```

| 字段 | 示例 | 含义 |
| --- | --- | --- |
| 用户或群组 | `vbird1` | 谁可以执行 sudo |
| 主机 | `ALL` | 规则适用于哪些执行命令的主机 |
| 目标用户 | `(ALL)` | 可以使用哪些用户的身份 |
| 命令 | `ALL` | 可以执行哪些命令 |

`ALL` 表示该字段不做限制。

这条配置允许 `vbird1` 以任意用户身份执行任意命令。

注意，主机字段指运行 sudo 的主机，不是 SSH 客户端的来源地址。

#### 3. 通过群组授权

在群组名前加 `%`，表示对整个群组授权。

```text
%wheel ALL=(ALL) ALL
```

将用户加入 `wheel` 群组：

```bash
sudo usermod -aG wheel pro1
```

重新登录后，`pro1` 即可获得该群组对应的 sudo 权限。

```text
/etc/sudoers
    └── %wheel ALL=(ALL) ALL
            ├── pro1
            ├── pro2
            └── pro3
```

后续只需要管理群组成员，无需为每个用户单独配置 sudoers。

`wheel` 群组具有管理员权限的原因，是 sudoers 中存在对应的授权规则。

#### 4. 免密码执行

```text
%wheel ALL=(ALL) NOPASSWD: ALL
```

| 关键字 | 含义 |
| --- | --- |
| `PASSWD:` | 执行时需要认证 |
| `NOPASSWD:` | 执行时免除密码认证 |

`NOPASSWD` 免除的是认证要求，命令仍然受到 sudoers 授权范围限制。

---

### 四、限制 sudo 可以执行的命令

#### 1. 限制命令

```text
myuser1 ALL=(root) /usr/bin/passwd
```

表示允许 `myuser1` 以 root 身份执行 `passwd`。

sudoers 中指定具体命令时，需要使用绝对路径。

#### 2. 限制命令参数

**只限制命令名称，默认仍然允许使用任意参数。**

例如上面的配置：

```bash
sudo passwd myuser3
```

可以修改 `myuser3` 的密码。

但执行：

```bash
sudo passwd
```

由于命令以 root 身份运行，未指定用户名时操作的是 root 自己的密码。

如果只允许修改 `myuser3` 的密码，可以明确限定参数：

```text
myuser1 ALL=(root) /usr/bin/passwd myuser3
```

| 配置中的命令字段 | 含义 |
| --- | --- |
| `/usr/bin/passwd` | 允许任意参数，包括无参数 |
| `/usr/bin/passwd myuser3` | 仅允许指定参数 |
| `/usr/bin/passwd ""` | 仅允许无参数执行 |
| `!/usr/bin/passwd` | 排除该命令 |

`!` 表示排除。涉及敏感命令时，应明确列出允许的参数，避免依赖宽泛的通配符和排除规则。

---

### 五、通过别名管理 sudoers

多个用户拥有相同权限时，可以使用别名集中管理。

#### 1. 别名类型

| 类型 | 作用 |
| --- | --- |
| `User_Alias` | 用户别名 |
| `Cmnd_Alias` | 命令别名 |
| `Host_Alias` | 主机别名 |
| `Runas_Alias` | 目标身份别名 |

#### 2. 基本语法

```text
别名类型 别名名称 = 成员1, 成员2, 成员3
```

别名名称使用大写字母开头，可以包含大写字母、数字和下划线。

#### 3. 示例

```text
User_Alias ADMPW = pro1, pro2, pro3, myuser1, myuser2
Cmnd_Alias ADMPWCOM = /usr/bin/passwd myuser3

ADMPW ALL=(root) ADMPWCOM
```

相当于为这五个用户分别配置相同的命令权限。

```text
ADMPW（用户集合）
    ↓
以 root 身份
    ↓
执行 ADMPWCOM（命令集合）
```

别名只在 sudoers 配置中生效，不会创建真实的 Linux 用户或群组。

---

### 六、sudo 的认证缓存

第一次执行 sudo 时，通常需要输入自己的密码。短时间内再次执行，可能无需重复输入。

原因是 sudo 会缓存认证成功的时间记录。

```bash
sudo -k    # 使认证缓存失效
sudo -v    # 验证身份并刷新认证缓存
```

缓存有效期由 `timestamp_timeout` 控制。

```text
Defaults timestamp_timeout=5
```

表示缓存有效期为 5 分钟。不同系统的默认值可能不同。

**缓存的是认证状态，sudo 每次执行命令仍然需要检查授权规则。**

---

### 七、sudo 搭配 su

需要连续执行多个管理命令时，可以进入 root Shell。

```bash
sudo su -
```

执行过程：

```text
普通用户
    ↓
sudo 验证当前用户的权限及密码
    ↓
以 root 身份执行 su -
    ↓
root 切换身份无需再次输入密码
    ↓
进入 root Login Shell
```

也可以直接使用：

```bash
sudo -i
```

退出时执行：

```bash
exit
```

允许用户启动 root Shell，实际上就赋予了该用户完整的 root 操作能力。

---

## 8. 特殊的 Shell —— `/sbin/nologin`

### 1. 作用

**禁止用户通过登录 Shell 进入系统，同时保留账号使用其他系统资源的能力。**

常用于不需要交互式登录的账号。

| 账号 | 用途 |
|---|---|
| `lp` | 管理打印任务 |
| `apache` | 运行 Web 服务 |
| 邮件账号 | 收发邮件 |

这些账号需要拥有自己的身份和权限，但无需登录主机执行命令。

### 2. 实现原理

`/etc/passwd` 的第七个字段决定用户登录时执行的程序。

```text
user1:x:1001:1001::/home/user1:/bin/bash
user2:x:1002:1002::/home/user2:/sbin/nologin
```

| 登录 Shell | 登录行为 |
|---|---|
| `/bin/bash` | 启动 Bash，进入交互式命令环境 |
| `/sbin/nologin` | 显示拒绝登录的提示，然后退出 |

即使用户输入了正确的密码，通过身份验证后，系统执行的也是 `/sbin/nologin`，因此无法获得交互式 Shell。

### 3. 相关操作

```bash
# 创建禁止登录的账号
useradd -s /sbin/nologin myuser3

# 修改已有账号的登录 Shell
usermod -s /sbin/nologin myuser3

# 测试登录
su - myuser3
```

默认提示：

```text
This account is currently not available.
```

可以通过编辑 `/etc/nologin.txt` 自定义拒绝登录的提示信息。

```bash
vim /etc/nologin.txt
```

该文件对使用 `/sbin/nologin` 的账号统一生效。

### 4. 核心理解

**账号身份、密码认证、登录 Shell 是三个独立的概念。**

- **账号身份**决定进程以谁的身份运行、拥有哪些权限。
- **密码认证**用于验证用户身份。
- **登录 Shell**决定登录后执行什么程序。

因此，设置 `/sbin/nologin` 后，账号依然存在，可以拥有文件、运行服务，也可以使用允许该账号认证的其他服务，只是无法通过默认登录 Shell 进入交互式命令环境。

---

## 9. Linux 主机上的用户信息传递

### 一、查询用户登录信息

| 命令 | 查看内容 | 数据来源（CentOS 7） |
|---|---|---|
| `who` | 当前有哪些用户登录，分别在哪个终端 | `/var/run/utmp` |
| `w` | 当前登录的用户及其正在运行的程序 | 登录记录和进程信息 |
| `last` | 历次登录和退出记录 | `/var/log/wtmp` |
| `lastlog` | 每个账号最近一次登录的时间 | `/var/log/lastlog` |

#### 1. who 与 w 查看的是谁？

**`who` 和 `w` 默认列出系统记录的所有当前登录会话，包括自己和其他用户。每个会话占一行。**

```text
$ who
alice    tty2     2015-07-22 08:00
vbird1   pts/0    2015-07-22 08:30 (192.168.1.100)
vbird1   pts/2    2015-07-22 09:00 (192.168.1.100)
```

`tty2` 是本地虚拟控制台，`pts/0` 和 `pts/2` 是伪终端，常见于 SSH 登录和终端模拟器。后面是登录时间和登录来源。

`vbird1` 同时登录了两个终端。从 `pts/0` 正常退出后，`who` 和 `w` 中只会消失这一行。等 `pts/2` 也退出后，列表中就看不到 `vbird1` 了。

```bash
whoami     # 当前执行命令的用户身份
who am i   # 当前终端对应的登录用户信息
```

#### 2. w 为什么能看到别人正在执行的命令？

假设 `vbird1` 在 `pts/2` 执行 `vim test.txt`。Shell 启动 Vim 进程，系统记录了进程所属的用户、关联终端和启动参数。`w` 根据终端找到对应的前台进程，将可见的命令及参数显示在 `WHAT` 列。

```text
$ w
 09:05:00 up 2 days,  3:34,  2 users,  load average: 0.00, 0.01, 0.05
USER     TTY     FROM           LOGIN@   IDLE   JCPU   PCPU  WHAT
alice    tty2    -              08:00    0.00s  0.31s  0.01s w
vbird1   pts/2   192.168.1.100  09:00    6.00s  0.12s  0.08s vim test.txt
```

第一行显示当前时间、系统运行时长、登录会话数及最近 1、5、15 分钟的平均负载。

| 字段 | 含义 |
|---|---|
| `USER`、`TTY`、`FROM`、`LOGIN@` | 用户名、终端、登录来源、登录时间 |
| `IDLE` | 终端空闲时间 |
| `JCPU` | 该终端关联进程累计使用的 CPU 时间 |
| `PCPU` | `WHAT` 所示进程使用的 CPU 时间 |
| `WHAT` | 当前运行的命令及参数 |

通过 `w` 能看到 `vim test.txt`，看不到用户在 Vim 里输入的文字、文件内容、终端输出或已经执行完的历史命令。

命令行参数可能被其他用户通过 `w`、`ps` 等命令看到，因此不要把密码直接写在命令行参数里。

#### 3. last 与 lastlog

```bash
last               # 查看历史登录和退出记录
last vbird1        # 查看 vbird1 的历次登录记录
lastlog            # 查看每个账号最近一次登录的时间
lastlog -u vbird1  # 只查看 vbird1 最近一次登录的时间
```

用户退出后，仍可用 `last` 查询保留下来的登录记录。能查到多久以前的记录取决于日志保留和轮替策略。`lastlog` 中的 `Never logged in` 表示没有该账号的登录记录。

---

### 二、向在线用户发送消息

#### 1. write 给指定用户发送消息

先用 `who` 确认对方所在的终端。同一用户登录了多个终端时，可以指定其中一个。

```bash
write vbird1 pts/2
```

输入消息后按 `Enter` 逐行发送，按 `Ctrl + D` 结束。消息直接显示在对方的 `pts/2` 终端上。

#### 2. mesg 控制当前终端是否接收消息

```bash
mesg      # 查看当前状态
mesg n    # 拒绝其他普通用户发送的消息
mesg y    # 允许接收消息
```

`mesg n` 只对当前终端生效，无法阻止 root 发送的消息。

#### 3. wall 广播消息

```bash
wall "The server will shut down in 10 minutes."
```

消息会显示在所有允许接收消息的在线终端上，发送者自己也能收到。

---

### 三、本地邮件信箱

`write` 和 `wall` 直接向在线终端发送消息。用户离线时，可以用 `mail` 留言，等对方下次登录后再读取。

在书中的 CentOS 7 环境下，每个用户有一个独立的邮箱文件，例如 `/var/spool/mail/vbird1`。

#### 1. 发送邮件

`-s` 指定邮件标题。发给本机用户时可以省略 `@localhost`。

```text
$ mail -s "nice to meet you" vbird1
Hello, vbird1.
Nice to meet you.
.
```

书中的 `mail` 可以单独输入一行 `.` 并回车，结束正文并发送。

也可以直接将文件内容或命令输出作为邮件正文。

```bash
# 通过输入重定向发送文件内容
mail -s "bashrc file content" dmtsai < ~/.bashrc

# 通过管道发送命令输出
ls -al ~ | mail -s "myfile" root
```

#### 2. 读取和管理邮件

```text
$ mail
"/var/spool/mail/vbird1": 1 message 1 new
>N  1 root  Wed Jul 22 02:09  20/671  "nice to meet you"
&
```

`>` 表示当前选中的邮件，`N` 表示新邮件，`1` 是邮件编号，`root` 是发件人。在 `&` 提示符后输入 `mail` 内部命令。

| 命令 | 作用 |
|---|---|
| `?` | 查看帮助 |
| `h` | 查看邮件列表 |
| `1` | 阅读第 1 封邮件 |
| `n` | 阅读下一封邮件 |
| `d 10` | 标记删除第 10 封邮件 |
| `d 20-40` | 标记删除第 20～40 封邮件 |
| `s 5 ~/mail.file` | 将第 5 封邮件保存到指定文件 |
| `x` 或 `exit` | 放弃对邮箱的修改并退出 |
| `q` | 应用对邮箱的修改并退出 |

执行 `d 10` 后，使用 `x` 退出会保留第 10 封邮件，使用 `q` 退出才会实际删除。

---
