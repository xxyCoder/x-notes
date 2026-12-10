# Bash 操作环境

## 1. 命令的查找顺序

交互式 Bash 先进行别名展开，再查找展开后的命令。

```bash
alias ll='ls -l'
```

输入 `ll /etc`，先展开为 `ls -l /etc`，再查找 `ls`。

### 查找规则

1. **命令名包含 `/`**：直接按路径执行，不搜索 `PATH`；路径不存在或无法执行时报错。
2. **命令名不包含 `/`**：依次查找 Shell 函数、Bash 内建命令、外部程序。
3. 查找外部程序时，优先使用已缓存的程序路径；没有缓存时，按 `PATH` 中的目录从左到右搜索，使用先找到的可执行程序。
4. 全部找不到，报 `command not found`。

```text
别名展开
    ↓
命令名包含 / → 按路径执行
命令名不含 / → Shell 函数 → Bash 内建命令 → 外部程序（缓存 / PATH）
```

| 命令 | 执行方式 |
| --- | --- |
| `/bin/ls` | 使用绝对路径 |
| `./test` | 使用相对路径 |
| `tools/test` | 使用相对路径 |
| `cd` | 通常执行 Bash 内建命令 |
| `ls` | 可能先展开别名，再查找对应命令 |

- `PATH` 中的目录以 `:` 分隔。
- 当前目录不会自动参与 `PATH` 搜索；执行当前目录的程序通常写 `./程序名`。
- 同一个名称可以同时对应别名、函数、内建命令和外部程序。

```bash
type -a ls       # 查看同名命令的类型和位置
type -a echo
echo "${PATH}"   # 查看搜索目录及顺序
hash -r          # 清除外部命令路径缓存
```

## 2. Bash 的配置文件

配置文件保存变量、别名、函数等设置，Bash 启动时按规则读取并执行。命令行中的临时设置不会自动写入配置文件。

### 登录 Shell 与非登录 Shell

**区别在于 Bash 是否以登录模式启动，不取决于是否输入密码。**

- 登录 Shell：通常在用户登录后启动，用于初始化登录环境；也可以用 `bash --login` 或 `bash -l` 显式启动。
- 非登录 Shell：未以登录模式启动，例如在已有 Bash 中执行 `bash`。

| 场景 | 类型 |
| --- | --- |
| 在 Linux 文字终端登录后取得 Bash | 通常是登录 Shell |
| 通过 SSH 登录并进入交互式 Bash | 通常是登录 Shell，免密登录也一样 |
| 在已有 Bash 中执行 `bash` | 交互式非登录 Shell |
| 执行 `bash --login` | 登录 Shell |
| 在图形桌面打开终端 | 取决于终端是否配置为启动登录 Shell |
| 执行 `bash script.sh` | 非交互式非登录 Shell |

登录与交互是两个独立维度：

- 登录 / 非登录：Bash 的启动模式。
- 交互式 / 非交互式：是否交互读取用户输入的命令。

```bash
shopt login_shell   # on 表示登录 Shell，off 表示非登录 Shell
echo "$-"           # 包含 i 表示交互式 Shell
```

### 启动时的读取顺序

登录 Bash 先读取 `/etc/profile`，再依次检查以下个人配置文件，**只读取第一个存在且可读的文件**：

```text
/etc/profile
    ↓
~/.bash_profile
~/.bash_login
~/.profile
```

交互式非登录 Bash 通常读取 `~/.bashrc`。

普通的 `bash script.sh` 默认不自动读取上述配置文件；非交互式 Bash 可通过环境变量 `BASH_ENV` 指定启动文件。

| 文件 | 作用 |
| --- | --- |
| `/etc/profile` | 系统级登录配置 |
| `~/.bash_profile`、`~/.bash_login`、`~/.profile` | 个人登录配置，按优先级选一个 |
| `~/.bashrc` | 个人交互配置，常放别名、函数、提示符等 |

### 配置文件之间的调用

配置文件可以通过 `source` 或 `.` 加载其他文件。CentOS / RHEL 常见的调用关系：

```text
/etc/profile
    └─ /etc/profile.d/*.sh

~/.bash_profile
    └─ ~/.bashrc
          └─ /etc/bashrc
```

- 登录 Bash 能读到 `~/.bashrc`，是因为个人登录配置主动加载了它。
- `/etc/bashrc`、`/etc/profile.d/*.sh` 的加载依赖具体配置，不是所有发行版通用的 Bash 启动规则。
- 子 Bash 可以继承父进程导出的环境变量；有变量不代表重新读取过登录配置文件。

### source：在当前 Shell 中执行文件

```bash
source ~/.bashrc
. ~/.bashrc
```

两种写法等价，`.` 后需要空格。

`source` 读取文件中的命令，由当前 Shell 执行。变量赋值、别名、函数定义、目录切换等操作都会影响当前 Shell。

假设 `env.sh` 的内容为：

```bash
course="Linux"
alias ll='ls -l'
```

执行 `source ./env.sh` 后，当前 Shell 可以读取 `${course}`、使用 `ll`。

| 执行方式 | 执行环境 | 对变量、别名等的影响 |
| --- | --- | --- |
| `source ./env.sh` | 当前 Shell | 直接修改当前 Shell 的状态 |
| `bash ./env.sh` | 新启动的子 Bash | 修改留在子 Bash 中，通常不会传回父 Shell |

- 修改配置文件后，使用 `source` 可在当前 Shell 中立即加载，无须退出再登录。
- `source` 会执行文件里的命令，不只是读取变量；文件需要可读，不要求有执行权限。
- 只影响执行它的 Shell，不会自动更新其他已经打开的终端。

### 其他相关文件

| 文件 | 作用 |
| --- | --- |
| `~/.bash_history` | 默认的历史命令保存文件，实际路径由 `HISTFILE` 决定 |
| `~/.bash_logout` | 登录 Bash 退出时执行的个人配置 |
| `/etc/skel/` | 创建新用户家目录时使用的初始文件模板 |
