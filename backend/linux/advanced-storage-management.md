# Linux 存储管理

## 磁盘配额（Quota）

### 什么是 Quota

Quota 是文件系统提供的一种资源限制机制，用于限制用户、群组或指定目录能够使用的磁盘资源，防止某个用户或服务占满整个磁盘。

常见应用场景：

- 多人共用开发服务器，限制每个人的磁盘使用量。
- 限制应用日志目录的容量，防止异常日志撑爆磁盘。
- 多租户网站托管，限制每个客户的存储空间。

### 限制对象

| 类型 | 统计依据 | 应用场景 |
|---|---|---|
| User | 文件的 UID | 每个用户最多使用 100GB |
| Group | 文件的 GID | 整个开发组共用 500GB |
| Project | 文件的项目 ID | 日志目录最多使用 20GB |

**Quota 以文件系统为管理单位，无法跨文件系统统一统计。**

用户和群组配额会统计该文件系统内所有归属于它们的文件，无论文件存放在哪个目录。

Project 可以针对指定目录树进行限制，不受文件所有者的影响。

### 限制的资源

| 资源 | 限制内容 |
|---|---|
| block | 磁盘空间使用量 |
| inode | 文件、目录等占用的 inode 数量 |

两者独立限制。因此，即使磁盘容量还有剩余，也可能因为 inode 配额耗尽而无法创建文件。

### 限制规则

| 参数 | 含义 |
|---|---|
| soft | 软限制，允许临时超过 |
| hard | 硬限制，不能突破的上限 |
| grace time | 超过软限制后的宽限时间 |

假设 soft 为 80GB，hard 为 100GB，宽限时间为 7 天。

- **80GB 以内**：正常使用。
- **超过 80GB**：开始倒计时，仍可继续写入。
- **达到 100GB**：立即禁止继续增加用量。
- **7 天后仍超过 80GB**：软限制开始强制生效，无法继续增加用量。
- **降至 80GB 以下**：解除超额状态，宽限期重置。

超额不会自动删除已有文件。

### XFS 常用命令

`xfs_quota` 用于查看和管理 XFS 文件系统的磁盘配额。

基本语法：

```text
xfs_quota [选项] -c "命令 [选项] [参数]" 挂载点
```

例如，给用户 `zhangsan` 设置磁盘空间限制：

```bash
xfs_quota -x -c "limit -u bsoft=80G bhard=100G zhangsan" /home
```

- `xfs_quota -x -c` 控制工具如何运行。
- 引号里的 `limit -u bsoft=80G bhard=100G zhangsan` 给用户 `zhangsan` 设置 80GB 的软限制和 100GB 的硬限制。
- 末尾的 `/home` 是挂载点，指定这条命令作用于哪个文件系统。

#### 常用选项

**`xfs_quota` 选项**

| 选项 | 作用 |
|---|---|
| `-x` | 默认只能使用普通用户命令。加上后可以使用管理员命令，例如查看所有用户的配额、修改配额 |
| `-c` | 直接执行指定命令后退出，省去进入交互界面再输入命令的步骤 |

`-x` 不会提升当前用户的系统权限。

**常用内部命令**

| 命令 | 作用 |
|---|---|
| `quota` | 查看单个用户、群组或项目的配额 |
| `state` | 查看是否统计用量、是否强制执行配额限制 |
| `report` | 汇总显示各用户、群组或项目的用量和配额 |
| `limit` | 设置配额限制 |
| `project` | 建立目录与项目 ID 之间的关联 |

**内部命令的常用选项**

| 选项 | 作用 |
|---|---|
| `-u` | 指定用户配额 |
| `-g` | 指定群组配额 |
| `-p` | 在 `quota`、`state`、`report`、`limit` 中指定项目配额 |
| `-b` | 查看磁盘空间使用量 |
| `-i` | 查看 inode 使用量 |
| `-h` | 使用 K、M、G 等单位显示容量 |

**`limit` 常用参数**

| 参数 | 作用 |
|---|---|
| `bsoft` | 磁盘空间软限制 |
| `bhard` | 磁盘空间硬限制 |
| `isoft` | inode 数量软限制 |
| `ihard` | inode 数量硬限制 |

#### 例子说明

假设 `/home` 是 XFS 文件系统的挂载点，并已启用对应类型的配额。

**1. 查看配额**

```bash
# 查看当前用户的配额
xfs_quota -c "quota -h" /home

# 查看所有用户的磁盘空间用量和配额
xfs_quota -x -c "report -u -h" /home

# 查看所有用户的 inode 用量和配额
xfs_quota -x -c "report -u -i" /home

# 查看所有群组的配额
xfs_quota -x -c "report -g -h" /home

# 查看所有项目的配额
xfs_quota -x -c "report -p -h" /home
```

`quota` 属于普通用户命令，查看自己的配额时可以直接使用。`report` 能汇总整个文件系统的配额，属于管理员命令，因此需要加 `-x`。

**2. 查看配额状态**

```bash
xfs_quota -x -c "state" /home
```

- `Accounting`：是否统计资源使用量。
- `Enforcement`：是否强制执行配额限制。

如果 `Accounting` 为 `ON`，`Enforcement` 为 `OFF`，系统仍然统计使用量，但允许用户超过配额上限。

**3. 设置用户配额**

```bash
# 容量软限制 80GB，硬限制 100GB
xfs_quota -x -c "limit -u bsoft=80G bhard=100G zhangsan" /home

# inode 软限制 80000，硬限制 100000
xfs_quota -x -c "limit -u isoft=80000 ihard=100000 zhangsan" /home
```

**4. 设置群组配额**

```bash
# dev 组容量软限制 400GB，硬限制 500GB
xfs_quota -x -c "limit -g bsoft=400G bhard=500G dev" /home
```

假设 `zhangsan` 同时属于 `dev` 和 `test` 两个组，`/home` 文件系统中有以下三个文件。

| 文件 | 所有者 | 所属组 | 占用空间 |
|---|---|---|---:|
| a.txt | zhangsan | dev | 60GB |
| b.txt | zhangsan | test | 30GB |
| c.txt | lisi | dev | 40GB |

- **用户配额看文件所有者（UID）**。`zhangsan` 占用 60 + 30 = 90GB。
- **群组配额只看文件所属组（GID）**。`dev` 占用 60 + 40 = 100GB，`test` 占用 30GB。

**5. 设置目录配额**

假设需要限制 `/home/logs` 整个目录最多使用 20GB。

XFS 通过项目 ID 统计用量，因此先给目录分配一个项目 ID，再对这个 ID 设置配额。

```bash
# 将 /home/logs 目录关联到项目 42
xfs_quota -x -c "project -s -p /home/logs 42" /home

# 给项目 42 设置 16GB 的软限制和 20GB 的硬限制
xfs_quota -x -c "limit -p bsoft=16G bhard=20G 42" /home
```

第一条命令中：

- `-s`：给目录及其中已有的文件和目录设置项目 ID，以后在里面新建的文件和目录也会自动使用这个 ID。
- `-p /home/logs`：指定要关联的目录路径。
- `42`：项目 ID，选择一个尚未使用的 ID 即可。

第二条命令中的 `-p` 表示设置项目配额。不同用户写入该目录的日志共用这 20GB。

### 不同层次的磁盘容量限制

| 层次 | 实现方式 | 典型场景 |
|---|---|---|
| 块设备层 | 限制提供给操作系统的磁盘大小 | 云服务器的 100GB 云硬盘 |
| 文件系统层 | Quota | 限制用户、群组、目录的磁盘使用量 |
| 应用层 | 业务程序统计和限制 | 网盘会员的 1TB 存储空间 |

云硬盘的容量通常在块设备层就已经确定，操作系统在此基础上建立文件系统，再通过 Quota 进一步限制资源的使用。

**Quota 设置的是使用上限，不会预先分配或保留磁盘空间。**

## 磁盘阵列（RAID）

### 什么是 RAID

RAID（Redundant Array of Independent Disks）是一种将多块物理磁盘组合成一个逻辑磁盘的技术。

主要解决三个问题：

- **容量**：将多块磁盘的容量整合起来。
- **性能**：利用多块磁盘并行读写，提高 I/O 性能。
- **容错**：部分磁盘损坏后，仍能正常访问和恢复数据。

不同 RAID 等级在这三个方面有不同的取舍。

### RAID 0（条带化）

将数据按照固定大小（chunk）切分，交替写入不同磁盘。

```text
原始数据：A B C D E F

磁盘 1    磁盘 2
  A         B
  C         D
  E         F
```

- 多块磁盘可以并行读写。
- 磁盘容量可以全部利用。
- RAID 0 没有冗余，任意一块磁盘损坏，整个条带组就会失效。
- 剩余的正常磁盘可以用来组建新阵列，但**不能与其他组的磁盘搭配，让原阵列继续运行**，即使其他组恰好保存了缺失的数据。

适用于临时计算数据、缓存等可以重新生成的数据。

### RAID 1（镜像）

将同一份数据同时写入多块磁盘。

```text
原始数据：A B C D

磁盘 1    磁盘 2
  A         A
  B         B
  C         C
  D         D
```

- 每块磁盘都保存完整的数据。
- 读取请求可以分散到不同磁盘。
- 写入时需要同步更新所有副本。
- 只要还有一块磁盘正常，就可以继续访问数据。
- 可用容量取决于容量最小的磁盘。
- 无论镜像组有多少个成员，**重建时只能使用本组的有效镜像副本**。其他组的数据即使内容相同，也不能跨组使用。

适用于系统盘、重要业务数据等场景。

### RAID 10（RAID 1+0）

**先镜像，再条带化。** 每两块磁盘组成 RAID 1，再将多个镜像组组成 RAID 0。

```text
                  RAID 0
                /        \
             RAID 1      RAID 1
             /   \       /   \
           磁盘1 磁盘2  磁盘3 磁盘4
             A     A      B     B
             C     C      D     D
             E     E      F     F
```

每个镜像组至少保留一块正常磁盘，阵列就能继续运行。适合数据库、虚拟机等随机读写较多的场景。

### RAID 01（RAID 0+1）

**先条带化，再镜像。** 先组成两个 RAID 0，再将两个条带组组成 RAID 1。

```text
                  RAID 1
                /        \
             RAID 0      RAID 0
             /   \       /   \
           磁盘1 磁盘2  磁盘3 磁盘4
             A     B      A     B
             C     D      C     D
             E     F      E     F
```

任意一块磁盘损坏，所在的条带组就会失效。阵列至少要保留一个完整的条带组。

### RAID 10 与 RAID 01 对比

图中四块磁盘容量相同，两种阵列的可用容量都是总容量的一半。假设磁盘 1 先损坏，以下各行分别推演重建完成前的情况。

| 损坏的磁盘 | RAID 10 | RAID 01 |
|---|---|---|
| 仅 1 | 降级，磁盘 2 提供左组数据 | 降级，右组 3、4 提供全部数据 |
| 1、2 | 失效，左侧镜像组全部损坏 | 仍可用，右组 3、4 完整 |
| 1、3 | 仍可用，磁盘 2、4 分别提供两组数据 | 失效，两个条带组都不完整 |
| 1、4 | 仍可用，磁盘 2、3 分别提供两组数据 | 失效，两个条带组都不完整 |

**重建区别**：仅磁盘 1 损坏时，RAID 10 从磁盘 2 复制数据到替换盘即可。RAID 01 则需以右侧完整条带组为准，重新同步左侧条带组。

### RAID 5（分布式校验）

RAID 1 需要保存完整的数据副本，空间利用率较低。RAID 5 通过保存校验数据（Parity）实现容错。

```text
磁盘 1    磁盘 2    磁盘 3
  A         B         P1
  C         P2        D
  P3        E         F
```

其中 `P` 是通过数据计算得到的校验值，分散存储在不同磁盘上。

以第一行为例，使用异或运算（XOR）：

```text
P1 = A XOR B
```

如果磁盘 1 损坏，丢失了 A，就可以利用 B 和 P1 恢复：

```text
A = B XOR P1
```

因此，RAID 5 只需要牺牲一块磁盘的容量，就能够容忍任意一块磁盘损坏。

- 至少需要 3 块磁盘。
- 读取可以并行进行。
- 写入需要计算并更新校验数据，存在额外开销。
- 同时损坏两块磁盘，阵列失效。

适用于读取较多、写入相对较少且重视容量利用率的场景。

### RAID 6（双重校验）

RAID 6 在 RAID 5 的校验数据 P 之外增加了 Q。**当两个数据块同时丢失时，Q 提供第二个独立条件，配合 P 算出这两个数据块。**

```text
磁盘 1    磁盘 2    磁盘 3    磁盘 4
  A         B         P1        Q1
  C         P2        Q2        D
  P3        Q3        E         F
  Q4        G         H         P4
```

以第一行为例，`P1 = A XOR B`。交换 A、B 的位置，P1 仍然相同，所以仅凭 P1 无法确定两个原值。计算 Q1 时，A、B 所在的位置权重不同，交换两个不同的数据块，Q1 就会改变。

用二元一次方程组类比 P1 和 Q1 的作用（实际校验采用有限域运算）：

```text
A +  B = 10    ← P1 提供的条件
A + 2B = 16    ← Q1 提供的条件
```

只知道第一式，A、B 可以是 4 和 6，也可以是 3 和 7。把第一式抄两遍，仍然无法确定答案。用第二式减去第一式，得到 `B = 6`，再代回第一式，得到 `A = 4`。

| 第一行丢失的内容 | 恢复方式 |
|---|---|
| A 和 B | 联合 P1、Q1 算出 A 和 B |
| A 和 P1 | 用 B、Q1 恢复 A，再计算 P1 |
| A 和 Q1 | 用 B、P1 恢复 A，再计算 Q1 |
| P1 和 Q1 | A、B 都在，直接重新计算两份校验 |

- 至少需要 4 块磁盘。
- 牺牲两块磁盘的容量。
- 允许任意两块磁盘同时损坏。
- 写入时需要维护两组校验数据，开销比 RAID 5 更大。

适用于大容量存储、文件服务器等场景。

### RAID 等级对比

假设有 `N` 块容量均为 `S` 的磁盘，RAID 10 采用传统的两两镜像结构。

| 等级 | 最少磁盘数 | 可用容量 | 容错数量 | 主要特点 |
|---|---:|---:|---|---|
| RAID 0 | 2 | N × S | 0 | 高性能、高利用率 |
| RAID 1 | 2 | S | N − 1 | 完整镜像 |
| RAID 10 | 4 | N / 2 × S | 1～N / 2 | 高性能、重建快 |
| RAID 5 | 3 | (N − 1) × S | 1 | 容量利用率较高 |
| RAID 6 | 4 | (N − 2) × S | 2 | 容错能力较强 |

例如使用 4 块 1TB 的磁盘：

| 等级 | 可用容量 |
|---|---:|
| RAID 0 | 4TB |
| RAID 1（四份镜像） | 1TB |
| RAID 10 | 2TB |
| RAID 5 | 3TB |
| RAID 6 | 2TB |

RAID 的等级代表不同的数据组织方式，数字越大并不意味着性能越好。

### 备用磁盘（Spare Disk）

备用磁盘平时不参与阵列的数据存储，当成员磁盘损坏时，可以自动加入阵列并开始重建数据。

假设有 5 块 1TB 的磁盘，其中 4 块组成 RAID 5，另外 1 块作为备用磁盘。

```text
正常状态

磁盘 1    磁盘 2    磁盘 3    磁盘 4    磁盘 5
正常      正常      正常      正常      备用
```

```text
磁盘 2 损坏

磁盘 1    磁盘 2    磁盘 3    磁盘 4    磁盘 5
正常      损坏      正常      正常      重建中
```

重建完成后，磁盘 5 正式成为阵列成员，更换下来的新磁盘可以作为新的备用磁盘。

实际可用容量：

```text
(4 - 1) × 1TB = 3TB
```

**备用磁盘可以缩短故障后的等待时间，但不会直接提高 RAID 本身的容错数量。** RAID 5 在重建完成前，如果再损坏一块成员磁盘，仍可能导致数据丢失。

### Linux 常用管理命令

Linux 内核的 MD 模块负责运行软件 RAID，`mdadm` 用来创建和管理阵列。

#### 创建 RAID 5

确认以下 5 块磁盘均为空盘后，用前 4 块组成 RAID 5，最后一块作为备用盘。

```bash
mdadm --create /dev/md0 --level=5 --raid-devices=4 --spare-devices=1 \
  /dev/sdb /dev/sdc /dev/sdd /dev/sde /dev/sdf
```

`--level` 指定 RAID 等级，`--raid-devices` 和 `--spare-devices` 分别指定成员盘和备用盘数量。创建文件系统时使用阵列设备 `/dev/md0`。

#### 查看阵列状态

```bash
# 查看磁盘、阵列和挂载点的关系
lsblk

# 查看所有软件 RAID 的状态和重建进度
cat /proc/mdstat

# 查看 md0 的容量、成员盘和故障盘
mdadm --detail /dev/md0
```

`/proc/mdstat` 由内核提供。初始化同步完成后，简化输出如下：

```text
md0 : active raid5 sdf[4](S) sde[3] sdd[2] sdc[1] sdb[0]
      [4/4] [UUUU]
```

| 输出 | 含义 |
|---|---|
| `sdf[4](S)` | `sdf` 是备用盘，不计入 4 个成员位置 |
| `[4/4] [UUUU]` | 4 个成员位置均已同步 |
| `[4/3] [U_UU]` | 只有 3 个位置已同步，第二个位置缺失或尚未完成重建 |

#### 磁盘故障与重建

假设 `/dev/sdc` 出现故障但仍在线。先用 `mdadm --detail /dev/md0` 核对故障盘。若已标记为 `faulty`，跳过 `--fail`。

```bash
# 将 sdc 标记为故障
mdadm /dev/md0 --fail /dev/sdc

# 将故障盘 sdc 移出阵列
mdadm /dev/md0 --remove /dev/sdc
```

备用盘 `/dev/sdf` 会自动接替故障盘。`cat /proc/mdstat` 可查看 `recovery` 进度，`mdadm --detail /dev/md0` 的 `State` 会显示 `degraded, recovering`（降级、重建中）。

等阵列恢复为 `[4/4] [UUUU]`，此时 `/dev/sdf` 已是正式成员。假设换上的空盘经核对为 `/dev/sdg`，容量足够：

```bash
# 加入新盘，补充备用盘
mdadm /dev/md0 --add /dev/sdg

# 确认 sdg 的状态为 spare
mdadm --detail /dev/md0
```

`--stop` 会停止整个阵列，正常换盘无需执行。

### RAID 与备份的区别

假设使用 RAID 1，两个磁盘都保存了相同的数据。

如果其中一块磁盘损坏，可以从另一块磁盘恢复。但如果执行了误删除操作，两块磁盘上的数据都会同步删除。

| 故障场景 | RAID 冗余保护 | 独立的历史备份 |
|---|---|---|
| 磁盘损坏 | 可以，在容错范围内 | 可以 |
| 误删除文件 | 不可以 | 可以 |
| 程序错误覆盖数据 | 不可以 | 可以 |
| 勒索病毒加密数据 | 不可以 | 可以，前提是备份未受影响 |

**RAID 主要解决硬件故障下的数据可用性问题，备份解决数据丢失后的恢复问题。两者不能互相替代。**

## 逻辑卷管理（LVM）

### LVM 解决什么问题

假设 `/data` 所在的磁盘已经分满，又加了一块新盘。

- `/data` 直接使用普通分区时，无法把另一块磁盘的空间直接追加到这个分区。
- `/data` 使用逻辑卷时，可以把新盘加入卷组，再扩大逻辑卷和文件系统，原来的文件和挂载点都能保留。

### PV、VG、LV

```text
/dev/sdb            /dev/sdc
   PV                  PV
    └────────┬─────────┘
         VG datavg
        ┌────┴─────┐
     LV data    未分配空间
        ↓
       XFS
        ↓
      /data
```

| 名称 | 作用 |
|---|---|
| PV（Physical Volume，物理卷） | 交给 LVM 管理的块设备，可以是整块磁盘、分区或 RAID 设备 |
| VG（Volume Group，卷组） | 汇集一个或多个 PV 的空间，供逻辑卷分配 |
| LV（Logical Volume，逻辑卷） | 从 VG 中划出的逻辑设备，路径通常为 `/dev/卷组名/逻辑卷名` |

### 为什么 LV 可以跨磁盘扩容

PV 按物理区段（PE）划分，LV 按逻辑区段（LE）划分。同一 VG 中两者大小相同，通常为 4MiB。

普通线性 LV 的每个 LE 对应一个 PE。假设原来的 3 个 LE 都在 PV1，扩容时从 PV2 分到 2 个空闲 PE：

```text
逻辑顺序      LE0      LE1      LE2   │  LE3      LE4
               ↓        ↓        ↓    │   ↓        ↓
实际位置    PV1:PE0  PV1:PE1  PV1:PE2 │ PV2:PE5  PV2:PE6
                 原有 12MiB           │   新增 8MiB
```

LVM 维护这张映射表。文件系统看到的是一块连续的 20MiB 设备，原来的 12MiB 无须搬动。

| 数据分布方式 | 读写方式 |
|---|---|
| Linear（线性，默认） | 将一段段物理空间按顺序接到 LV 上 |
| Striped（条带化） | 按固定大小把连续数据交替分布到多个 PV，可以并行读写 |

这两种方式都不提供冗余。一个 LV 跨两块盘时，坏一块就可能导致整个文件系统不可用。

### 创建和查看 LVM

#### 基本语法

命令前缀表示操作对象，后缀表示动作。例如 `vgcreate` 创建卷组，`lvextend` 扩大逻辑卷。下表中 `[]` 表示可选，`...` 表示可指定多个设备。

| 创建 | 查看 | 关注的字段 |
|---|---|---|
| `pvcreate [选项] 块设备...` | `pvs [物理卷路径]` | `PSize` 总容量、`PFree` 未分配空间 |
| `vgcreate [选项] 卷组名 物理卷...` | `vgs [卷组名]` | `VSize` 总容量、`VFree` 可分给 LV 的空间 |
| `lvcreate [选项] 卷组名` | `lvs [卷组名或逻辑卷路径]` | `LSize` 逻辑卷容量 |

`pvs`、`vgs`、`lvs` 不指定对象时列出相应的卷。`lvs datavg` 查看组内各卷，`lvs /dev/datavg/data` 只看 `data`。

#### 常用选项

| 命令 | 选项 | 作用 |
|---|---|---|
| `vgcreate` | `-s 4M` | 设置每个 PE 为 4MiB |
| `lvcreate` | `-n data` | 将新逻辑卷命名为 `data` |
| `lvcreate`、`lvextend` | `-L`（`--size`） | 按容量指定大小，`1G` 表示 1GiB |
| `lvcreate`、`lvextend` | `-l`（`--extents`） | 指定逻辑区段数或百分比。`extents` 指区段，`extend` 指扩容 |
| `pvs`、`vgs`、`lvs` | `-o` | 选择显示的列。用 `pvs -o help`、`vgs -o help`、`lvs -o help` 查看可选字段 |

假设每个 LE 为 4MiB，VG 总容量为 200GiB，其中 100GiB 未分配。下表各行独立计算。

| 写法 | 计算方式 | 分配容量 |
|---|---|---|
| `-L 1G` | 直接指定容量 | 1GiB |
| `-l 256` | 256 个 LE × 4MiB | 1GiB |
| `-l 50%VG` | 200GiB × 50% | 100GiB |
| `-l 50%FREE` | 100GiB × 50% | 50GiB |

#### 例子说明

用两块各 100GiB 的空盘创建 50GiB 的 `data`。先核对设备和用途，确认没有需要保留的数据。仅凭文件系统或挂载点为空，无法判断磁盘是否为空盘。

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,FSTYPE,MOUNTPOINTS
```

```bash
# 初始化两块空盘，组成卷组 datavg
pvcreate /dev/sdb /dev/sdc
vgcreate datavg /dev/sdb /dev/sdc

# 从 datavg 分配 50GiB，创建普通逻辑卷 data
lvcreate -L 50G -n data datavg

# 只在新建的空卷上创建文件系统
mkfs.xfs /dev/datavg/data
mkdir -p /data
mount /dev/datavg/data /data
```

即使还没存文件，普通 LV 也已占用 50GiB。再建一个卷要看 `vgs datavg` 的 `VFree`（约 150GiB），往 `/data` 写文件要看 `df -h /data` 的 `Avail`。

需要开机自动挂载时，在 `/etc/fstab` 中配置下面一行，用 `findmnt --verify --verbose` 检查配置。

```text
/dev/datavg/data /data xfs defaults 0 0
```

**条带化示例**。另一个卷组 `testvg` 有两块独立磁盘，`-i 2` 指定使用两块 PV，`-I 64K` 指定每 64KiB 交替存放。总容量 20GiB，每块盘分配 10GiB。

```bash
lvcreate --type striped -i 2 -I 64K -L 20G -n scratch testvg
# 按段查看布局类型和实际使用的设备
lvs --segments -o lv_name,segtype,devices testvg
```

### LVM 扩容

#### 基本语法

| 命令 | 什么时候用 |
|---|---|
| `pvresize 物理卷路径` | 已有磁盘或分区变大，让 PV 使用新增空间 |
| `vgextend 卷组名 新物理卷...` | 加入新盘，增加 VG 的可分配空间 |
| `lvextend [-r] -L [+]容量 逻辑卷路径` | 把 VG 的空闲空间分给已有 LV |
| `xfs_growfs 挂载点` | 扩大已挂载的 XFS 文件系统 |
| `resize2fs 设备路径 [目标容量]` | 调整 EXT4 文件系统，省略容量时扩到设备大小 |

#### 常用选项

以原来 50GiB 的 `data` 为例，以下写法分别独立计算。

| 写法 | 含义 | 扩容后 |
|---|---|---|
| `-L +30G` | 追加 30GiB | 80GiB |
| `-L 80G` | 指定最终容量 | 80GiB |
| `-l +100%FREE` | 追加 VG 的全部剩余空间 | 约 200GiB |
| `-r -L 80G` | 一并扩大文件系统（`-r` 即 `--resizefs`） | 80GiB |

#### 例子说明

**1. 先看 `vgs datavg` 的 `VFree`。** 本例还有约 150GiB，直接执行第 2 步。若不足 30GiB，根据空间来源选择一种方式：

| 空间来源 | 操作 |
|---|---|
| 已经扩大了整盘 PV `/dev/sdb` 的底层磁盘 | `pvresize /dev/sdb` |
| 新增空盘 `/dev/sdd` | 先执行 `pvcreate /dev/sdd`，再执行 `vgextend datavg /dev/sdd` |

**2. 扩大 LV。** 先确认挂载的设备和文件系统类型。

```bash
findmnt -o SOURCE,FSTYPE,TARGET /data
lvextend -L +30G /dev/datavg/data
```

**3. 扩大文件系统。** XFS 执行 `xfs_growfs /data`。如果同一设备使用 EXT4，则执行 `resize2fs /dev/datavg/data`。两者都支持在线扩容。

| 执行阶段 | `vgs` 的 VFree | `lvs` 的 LSize | `df -h /data` 的 Size |
|---|---:|---:|---:|
| 扩容前 | 约 150GiB | 50GiB | 约 50GiB |
| 执行 `lvextend` 后 | 约 120GiB | 80GiB | 约 50GiB |
| 执行 `xfs_growfs` 后 | 约 120GiB | 80GiB | 约 80GiB |

上面的 `lvextend` 没有加 `-r`，只扩大了底层设备，XFS 还没把新增的 30GiB 纳入管理，所以第二步执行完，`df` 看到的容量仍然没变。

也可以用 `lvextend -r -L 80G /dev/datavg/data` **代替第 2、3 步**。如果 LV 已经是 80GiB，文件系统仍是 50GiB，只补做第 3 步。

### LVM 缩容

扩容先扩大 LV，缩容先缩小文件系统。直接截短 LV 可能切掉文件系统仍在使用的数据。**XFS 不支持常规缩容，EXT4 需要卸载后缩容。**

#### 基本语法与选项

| 命令 | 作用 |
|---|---|
| `umount 挂载点` | 卸载文件系统 |
| `e2fsck -f 设备路径` | 即使上次正常卸载，也完整检查 EXT4 文件系统 |
| `resize2fs 设备路径 目标容量` | 缩小文件系统，LV 容量暂时不变 |
| `lvreduce -L 目标容量 逻辑卷路径` | 缩小 LV，释放的空间归还给 VG |

`-L 50G` 表示缩到 50GiB，`-L -50G` 表示减少 50GiB。

#### 例子说明

单独用 EXT4 卷 `/dev/archivevg/archive` 演示从 80GiB 缩到 50GiB。先用 `findmnt /archive` 和 `df -h /archive` 核对设备、类型和用量，确认已用空间明显小于 50GiB，备份可恢复，再停止访问该目录的服务。

```bash
# 先卸载并检查，修复过错误则重新检查至通过
umount /archive && e2fsck -f /dev/archivevg/archive
```

```bash
# 检查通过后，先将文件系统缩到 50GiB
resize2fs /dev/archivevg/archive 50G
```

**确认上一步成功后才能缩小 LV。** 如果空间不足或报错，立即停止，保留原卷容量。

```bash
lvreduce -L 50G /dev/archivevg/archive
```

LV 缩容成功后，重新检查和挂载。核对文件、`df -h /archive` 及 `vgs archivevg`，确认卷组多出 30GiB 可用空间。

```bash
e2fsck -f /dev/archivevg/archive && mount /dev/archivevg/archive /archive
```

### Thin Provisioning（精简配置）

普通 LV 创建时就从 VG 分配空间。Thin LV 先指定虚拟容量，写入新数据块时再向 Thin Pool 申请空间。

```text
VG 划出 100GiB 数据空间给 Thin Pool
├── LV1  虚拟 100GiB，池内已分配 10GiB
├── LV2  虚拟 100GiB，池内已分配 20GiB
└── LV3  虚拟 100GiB，池内已分配  5GiB
```

三个卷合计提供 300GiB 虚拟容量，超过池的实际容量，称为**超额分配**。池内已分配 35GiB，剩余 65GiB 仍属于池，不能直接分给普通 LV。这里忽略元数据开销。

#### 基本语法与选项

| 操作 | 写法 |
|---|---|
| 从 VG 创建存储池 | `lvcreate -L 实际容量 -T 卷组名/新池名` |
| 从已有池创建 Thin LV | `lvcreate -V 虚拟容量 -T 卷组名/池名 -n 卷名` |

`-T` 表示使用精简配置。创建时 `-L` 指定池的实际数据空间，`-V` 指定逻辑卷对外显示的容量。

#### 例子说明

另用有足够空闲空间的 `thinvg` 创建一个 100GiB 的池。单个 Thin LV 也能超过池的容量。

```bash
lvcreate -L 100G -T thinvg/pool
lvcreate -V 200G -T thinvg/pool -n thin_data
lvs -o lv_name,lv_size,pool_lv,data_percent,metadata_percent thinvg
```

假设只有 `thin_data` 一个卷，已分配 20GiB 数据块，输出示意如下：

```text
LV          LSize    Pool   Data%   Meta%
pool        100.00g         20.00   1.20
thin_data   200.00g  pool   10.00
```

池的 `Data%` 为 20 ÷ 100 = 20%，卷的 `Data%` 为 20 ÷ 200 = 10%。`Meta%` 表示记录数据块位置等信息的元数据空间使用率。**即使 `df` 显示有空闲空间，池的数据或元数据空间耗尽也可能导致写入失败。**

| 哪一层不足 | 扩容示例 |
|---|---|
| 池的 `Data%` 接近 100% | `lvextend -L +50G thinvg/pool` |
| 池的 `Meta%` 接近 100% | `lvextend --poolmetadatasize +128M thinvg/pool` |
| 池有空间，卷的虚拟容量不够 | `lvextend -L +50G thinvg/thin_data` |

扩池前用 `vgs thinvg` 确认 VG 有空闲空间。扩大 Thin LV 只增加虚拟容量，卷上已有的文件系统仍需扩容。

### LVM 快照（Snapshot）

传统 LVM 快照通过写时复制（COW）保留某一时刻的内容。第一次覆盖 A 前，先把旧的 A 保存到快照区。

```text
                  原卷           快照区       读取快照
创建快照          A  B C D         空          A B C D
第一次修改 A      A' B C D         A           A B C D
再次修改 A        A″ B C D         A           A B C D
```

快照从快照区读取旧的 A，从原卷读取 B、C、D。反复改写同一块只需保留最初的版本，所以空间主要取决于**改动过多少不同的块**。快照区耗尽会导致传统快照失效。

#### 基本语法与选项

`lvcreate -s -L 快照区容量 -n 快照名 原始逻辑卷路径`

`-s` 表示创建快照，`-L` 指定保存旧数据的空间。给 80GiB 的原卷创建 10GiB 的快照，仍能看到创建时的整个文件系统。

#### 例子说明

沿用前面扩容后的 XFS 卷 `data`。确认 VG 有足够空间后创建并挂载快照。

```bash
lvcreate -s -L 10G -n data_snap /dev/datavg/data
lvs -o lv_name,origin,lv_size,data_percent datavg
mkdir -p /mnt/snapshot
mount -o ro,nouuid /dev/datavg/data_snap /mnt/snapshot
```

- `Origin` 显示原卷，`Data%` 显示快照区已用比例。
- `mount -o` 指定挂载选项。`ro` 表示只读，`nouuid` 允许 XFS 快照和 UUID 相同的原卷同时挂载。

| 目的 | 操作 |
|---|---|
| 找回误删的文件 | `cp -i /mnt/snapshot/report.txt /data/report.txt`，目标已存在时先询问 |
| 保留当前数据，删除快照 | `umount /mnt/snapshot && lvremove /dev/datavg/data_snap` |
| 整卷回滚 | 保留快照，先备份后续要保留的修改，停止业务并卸载快照和原卷，再执行 `lvconvert --merge /dev/datavg/data_snap` |

**整卷回滚会丢弃快照创建后的修改。** 合并可能推迟到下次激活，用 `lvs -a datavg` 确认合并完成、快照消失后再挂载原卷。快照与原卷共享底层数据，不能替代独立备份。数据库还要保证快照时的应用一致性。

### 磁盘迁移与移除

**换盘，保留数据。** 假设 `movevg` 中的普通线性 LV 使用旧盘 `/dev/sde`，准备把数据迁到同组的 `/dev/sdf`。

```bash
pvs -o pv_name,vg_name,pv_used,pv_free /dev/sde /dev/sdf
```

`pv_used` 对应 `Used`，`pv_free` 对应 `PFree`。目标盘的 `PFree` 至少要能容纳源盘的 `Used`。例如源盘已分配 60GiB，即使文件只用了 10GiB，迁移仍需容纳这 60GiB。

| 顺序 | 命令 | 执行条件和结果 |
|---|---|---|
| 1 | `pvmove /dev/sde /dev/sdf` | 把旧盘已分配的 PE 迁到目标盘，LV 路径不变 |
| 2 | `vgreduce movevg /dev/sde` | 重新查看 `pvs`，确认旧盘 `Used` 为 0 后移出卷组 |
| 3 | `pvremove /dev/sde` | 确认旧盘已不属于任何 VG，且不再用作 PV 时清除标记 |

若只想缩小 PV，先迁走目标边界之外的 PE，再用 `pvresize --setphysicalvolumesize 目标容量 物理卷路径`。确认成功后才能缩小底层分区，否则可能截断数据。

**彻底删除测试卷组。** 以下独立示例会删除数据。假设 `labvg` 只有一个普通 LV `demo`、一块 PV `/dev/sdg`。先确认备份可恢复，用 `lvs -a labvg`、`pvs` 和 `findmnt /mnt/demo` 核对设备，停止服务并清理对应的自动挂载配置。

| 操作 | 命令 |
|---|---|
| 卸载文件系统 | `umount /mnt/demo` |
| 停用卷组中的 LV | `vgchange -an labvg` |
| 删除逻辑卷 | `lvremove /dev/labvg/demo` |
| 删除卷组 | `vgremove labvg` |
| 清除 PV 标记 | `pvremove /dev/sdg` |

每一步成功后再继续。`vgchange -an` 中 `-a` 控制激活状态，`n` 表示停用。停用后能用 `vgchange -ay labvg` 重新激活，已经删除的卷无法用它恢复。

### LVM 常用命令汇总

| 操作 | PV | VG | LV |
|---|---|---|---|
| 创建 | `pvcreate` | `vgcreate` | `lvcreate` |
| 简要查看 | `pvs` | `vgs` | `lvs` |
| 详细查看 | `pvdisplay` | `vgdisplay` | `lvdisplay` |
| 扫描 | `pvscan` | `vgscan` | `lvscan` |
| 扩展 | `pvresize` | `vgextend` | `lvextend` |
| 缩减 | `pvresize` | `vgreduce` | `lvreduce` |
| 删除 | `pvremove` | `vgremove` | `lvremove` |
