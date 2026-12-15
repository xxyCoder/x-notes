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

### 本地密码登录流程

```text
alice 使用本地密码登录
    ↓
按用户名查 /etc/passwd，取得 UID、主群组 GID、家目录和 Shell
    ↓
按用户名查 /etc/shadow，验证密码，检查密码和账号是否到期
    ↓
验证通过，从 /etc/group 中查找成员列表包含 alice 的附加群组
    ↓
初始化登录进程的身份
    UID 1000，主群组 alice，附加群组 projecta
    ↓
进入 /home/alice，启动 /bin/bash
    ↓
普通子进程继承 Shell 的用户和群组身份
```

账号的主群组保存在配置里。**有效群组**（Effective Group）是进程当前使用的群组。刚登录时，Shell 的有效群组通常是账号的主群组。同一用户的两个 Shell 可以有不同的有效 GID。

### 账号配置与当前进程的群组列表

```text
id [选项] [用户名]
groups [用户名]
```

省略用户名时查当前进程，指定用户名时查账号数据库。`id -g` 只取有效 GID，`id -G` 取所有群组 ID，配合 `-n` 显示名称。

```bash
id          # 当前进程的用户和群组身份
id -gn      # 当前有效群组名
id -Gn      # 当前进程的所有群组名
groups      # 当前进程所属的群组
id alice    # 从账号数据库查询 alice 的主群组和附加群组
```

假设 `alice` 已经登录，管理员随后把她加入 `projectb`。

```text
usermod -aG projectb alice
    ├── 账号数据库已更新       → id alice 能查到 projectb
    └── 已运行的 Shell 未更新  → 在原 Shell 执行 id 仍看不到 projectb
```

原 Shell 保留登录时取得的群组列表，从它启动的普通子 Shell 也继承这份列表。重新登录后，新会话才会按最新配置初始化。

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

普通用户按传统的九位权限访问文件时，依次匹配以下三类身份，匹配后只使用对应的权限，三类权限不累加。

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
