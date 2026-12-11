# Bash 管线与文本处理

## 1. 管线 |

`|` 将左侧命令的标准输出连接到右侧命令的标准输入。

```bash
ls -al /etc | less
```

```text
ls 输出目录信息 → 管线 → less 读取并分页显示
```

- 普通 `|` 只传递 stdout，不自动传递 stderr；stderr 仍使用原来的去向。
- 右侧命令需要读取 stdin，才能处理传来的数据。
- 管线两侧的进程可以同时运行，不必等左侧全部执行完。
- `;`、`&&`、`||` 控制执行关系，`|` 连接数据流。

```bash
# 将标准输出、标准错误一起交给 less
find /etc -name '*.conf' 2>&1 | less
```

标准输入、输出及重定向见 [Bash 数据流重定向与命令条件执行](./bash-redirection.md)。

## 2. 提取与筛选：cut、grep

### cut：提取每行的字段或字符区间

| 选项 | 含义 |
| --- | --- |
| `-d ':'` | 指定字段分隔符，配合 `-f`；默认分隔符为 Tab |
| `-f 1` | 提取第 1 个字段 |
| `-f 1,3` | 提取第 1、3 个字段 |
| `-f 1-3` | 提取第 1～3 个字段 |
| `-c 12-` | 提取第 12 个字符到行尾 |
| `-c 12-20` | 提取第 12～20 个字符 |

```bash
cut -d ':' -f 1 /etc/passwd        # 提取账号名
printf '%s\n' "$PATH" | cut -d ':' -f 3,5
```

`cut -d ' '` 将每一个空格作为分隔符。连续空格会产生空字段，不会自动合并；按连续空白分列通常使用 `awk`。

### grep：筛选匹配的整行

```bash
grep -n 'root' /etc/passwd
grep -v 'nologin' /etc/passwd | cut -d ':' -f 1
```

| 选项 | 含义 |
| --- | --- |
| `-i` | 忽略大小写 |
| `-n` | 显示原输入中的行号 |
| `-v` | 输出不匹配的行 |
| `-c` | 统计匹配行数 |
| `-a` | 将二进制文件按文本处理 |

- 搜索条件默认按正则表达式解释，通常用单引号包围，避免 Shell 提前展开。
- 默认输出整行；`grep -c` 统计行数，同一行出现多次也只计一行。

## 3. 排序与统计：sort、uniq、wc

### sort：排序

| 选项 | 含义 |
| --- | --- |
| `-n` | 按数值排序 |
| `-r` | 反向排序 |
| `-f` | 比较时忽略大小写 |
| `-b` | 忽略行首空白 |
| `-M` | 按月份名称排序 |
| `-t ':'` | 指定字段分隔符 |
| `-k 3,3` | 仅以第 3 个字段作为排序键 |
| `-u` | 排序并合并比较结果相同的行 |

```bash
# 按 UID 数值升序排列
sort -t ':' -k 3,3n /etc/passwd
```

- 默认按整行文本排序；文本比较可能把 `10` 排在 `2` 前面。
- 未指定 `-t` 时，字段划分依据空白，不是只认 Tab。
- `-k 3` 的排序键从第 3 字段延伸到行尾；只比较第 3 字段用 `-k 3,3`。
- 排序受 locale 影响；需要固定规则时可用 `LC_ALL=C sort`。

### uniq：合并相邻重复行

| 选项 | 含义 |
| --- | --- |
| `-c` | 显示每组相邻重复行的数量 |
| `-i` | 比较时忽略大小写 |

```bash
# 统计各登录 Shell 的出现次数，按次数降序排列
cut -d ':' -f 7 /etc/passwd | sort | uniq -c | sort -nr
```

`uniq` 只处理相邻重复行。全局去重通常使用 `sort | uniq`，或直接使用 `sort -u`；需要计数时使用 `sort | uniq -c`。

### wc：统计行、词、字符与字节

| 选项 | 含义 |
| --- | --- |
| `-l` | 换行符数量，通常用于统计行数 |
| `-w` | 由空白分隔的词数，不是中文分词 |
| `-m` | 字符数 |
| `-c` | 字节数 |

```bash
wc -l /etc/passwd                 # 统计账号文件行数
printf 'hello\n' | wc -m          # 6 个字符，包含换行符
```

- 不加选项时，依次输出行数、词数、字节数。
- 字符数与字节数不一定相同，例如 UTF-8 中文字符通常占多个字节。
- `-l` 计数的是换行符；最后一行没有换行符时，不会为该行增加计数。

## 4. tee：保存并继续输出

`tee` 从 stdin 读取数据，同时写入文件和 stdout。

```text
stdin → tee → stdout → 后续命令或终端
         └→ 文件
```

```bash
last | tee last.list | cut -d ' ' -f 1
last | tee -a last.list
```

- `tee 文件`：覆盖文件。
- `tee -a 文件`：追加到文件。
- 文件中保存的是经过 `tee` 时的数据，后续 `cut` 不影响已保存的内容。
- `>` 将 stdout 重定向到文件；`tee` 写入文件后仍保留一份 stdout。

## 5. split：拆分文件

```bash
# 按大小拆分，每块最多 300 KiB
split -b 300k /etc/services services.part.

# 按行数拆分，每块最多 10 行
split -l 10 /etc/passwd passwd.part.

# 按分块顺序合并
cat services.part.?? > services.back
```

| 参数 | 含义 |
| --- | --- |
| `-b 大小` | 按字节大小拆分 |
| `-l 行数` | 按行数拆分 |
| 最后的前缀参数 | 指定输出文件名前缀 |

- 默认后缀从 `aa`、`ab` 依次生成，例如 `services.part.aa`。
- 按大小拆分可能切在一行中间。
- 合并时必须保持原顺序，输出文件不能被输入通配符匹配进去。
- 重新合并通常使用 `>`；使用 `>>` 会追加到已有文件，重复执行会重复内容。
- 此处拆分的是文件，与磁盘分区无关。

## 6. xargs：将输入转换为命令参数

`xargs` 从 stdin 读取数据，拆分为参数，追加到指定命令后执行。

### 标准输入与命令参数

```text
管线：  数据 → 命令的 stdin
xargs： 数据 → xargs 的 stdin → 拆分为参数 → 调用指定命令
```

```bash
ls -l /etc/passwd /etc/group
```

`/etc/passwd`、`/etc/group` 是 `ls` 的文件名参数，与 stdin 是不同的输入来源。

```bash
printf '/etc/passwd\n/etc/group\n' | ls -l
```

管线只连接 stdin，不会自动把文字转换成参数。`ls` 不从 stdin 读取文件名；没有文件名参数时，仍列出当前目录。

```bash
printf '/etc/passwd\n/etc/group\n' | xargs ls -l
```

`xargs` 读取两个文件名，将其追加到固定的 `ls -l` 后，执行：

```bash
ls -l /etc/passwd /etc/group
```

### 批量执行与 -n 1

默认尽量将多个输入项合并为一次调用；输入量较大时，会按命令行长度限制分批执行。

```bash
printf '/etc/passwd\n/etc/group\n' | xargs -n 1 ls -l
```

`-n 1` 限制每次调用最多使用一个来自输入的参数，因此分两次执行：

```bash
ls -l /etc/passwd
ls -l /etc/group
```

`ls -l` 是固定部分，不计入 `-n 1` 限制的输入参数数量。

### 常用选项

```bash
# 每次传入一个账号名，分别执行 id
cut -d ':' -f 1 /etc/passwd | head -n 3 | xargs -n 1 id

# 每次执行前询问
cut -d ':' -f 1 /etc/passwd | head -n 3 | xargs -p -n 1 id

# 遇到独立的 sync 行时，停止读取后续输入
cut -d ':' -f 1 /etc/passwd | xargs -E sync -n 1 id
```

| 选项 | 含义 |
| --- | --- |
| `-n 1` | 每次调用最多使用 1 个来自输入的参数 |
| `-p` | 每次执行前询问 |
| `-0` | 使用 NUL 字符分隔输入项 |
| `-E 标记` | 遇到独立的结束标记行时停止读取 |

- 默认按空白拆分输入，并处理引号、反斜杠；不能直接用来可靠传递任意文件名。
- 不指定命令时默认执行 `echo`。
- 不读取 stdin 的命令，也可能通过参数接收数据，因此可以由 `xargs` 调用。

### 文件名中的特殊字符

处理包含空格、换行等字符的文件名时，使用 NUL 分隔：

```bash
find /usr/sbin -type f -perm /7000 -print0 | xargs -0 ls -l
```

`find -print0` 输出 NUL 分隔的数据，`xargs -0` 按相同规则读取。`-0` 不会自动修复普通的换行分隔输入。

## 7. 单独的 -：标准输入或标准输出

文件名位置上的 `-`，常表示使用 stdin 或 stdout。具体含义由命令及其参数位置规定，与 `-l`、`-f` 这类选项不同。

### 默认输入与显式指定

许多命令在没有指定输入文件时，默认读取 stdin；`-` 用来显式指定。

```bash
printf 'hello\n' | cat
printf 'hello\n' | cat -
```

两条命令都输出 `hello`：

| 写法 | 读取规则 |
| --- | --- |
| `cat` | 没有文件参数，默认读取 stdin |
| `cat -` | 文件参数为 `-`，显式读取 stdin |
| `cat /etc/passwd` | 打开指定文件读取 |

`grep`、`sort`、`wc` 等也支持省略输入文件后读取 stdin。管线连接 stdin；命令是否读取 stdin，由命令自身决定，`-` 不是管线开关。

### 用 - 保留输入文件的位置

`split` 的参数顺序：

```text
split 选项 输入文件 输出文件名前缀
```

```bash
split -l 10 /etc/passwd part.
ls -al / | split -l 10 - part.
```

第二条命令用 `-` 替换输入文件名 `/etc/passwd`，表示读取管线数据；`part.` 仍是输出前缀。

如果写成 `split -l 10 part.`，`part.` 会被当作输入文件名。

`paste` 同样可以明确指定 stdin 在多个输入中的位置：

```bash
printf 'A\nB\n' | paste names.txt -
```

`names.txt` 为第一份输入，stdin 为第二份输入。

### tar 中的输入与输出

```bash
tar -cf backup.tar /home
```

`-f backup.tar` 指定归档文件为 `backup.tar`。将文件名换成 `-` 后，创建归档时写入 stdout，解包时从 stdin 读取。

```bash
mkdir -p /tmp/homeback
tar -cf - /home | tar -xf - -C /tmp/homeback
```

```text
/home → 创建归档 → stdout → 管线 → stdin → 解包到 /tmp/homeback
```

- 左侧 `-f -`：归档数据写到 stdout。
- 右侧 `-f -`：从 stdin 读取归档数据。
- 管线直接传递归档数据，不生成中间归档文件。
- `-` 是命令支持的文件名约定，不是 Shell 对所有命令统一提供的语法。
