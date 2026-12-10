# Bash 数据流重定向与命令条件执行

## 1. 标准输入、标准输出与标准错误

程序通常具有三个标准数据通道，编号称为文件描述符：

| 编号 | 名称 | 用途 | 交互式终端中的默认连接 |
| --- | --- | --- | --- |
| `0` | 标准输入 stdin | 读取输入 | 终端输入 |
| `1` | 标准输出 stdout | 输出处理结果 | 终端显示 |
| `2` | 标准错误 stderr | 输出错误、警告等诊断信息 | 终端显示 |

重定向由 Shell 处理，用来改变这些通道的数据来源或去向。

- stdout、stderr 是两个独立通道，虽然默认都显示在终端上。
- 输出到哪个通道由程序决定；stdout 不等于执行成功，stderr 也不等于执行失败。
- 命令是否成功通常根据退出状态判断，与是否输出文字是两回事。

## 2. 输出重定向

| 写法 | 作用 |
| --- | --- |
| `> file`、`1> file` | 将标准输出写入文件，覆盖原内容 |
| `>> file`、`1>> file` | 将标准输出追加到文件末尾 |
| `2> file` | 将标准错误写入文件，覆盖原内容 |
| `2>> file` | 将标准错误追加到文件末尾 |

- 文件不存在时，`>`、`>>` 都会尝试创建文件，但不会自动创建父目录。
- 默认情况下，`>` 在执行命令前就会清空已有文件，即使命令随后失败或没有输出。
- `2>` 中的编号与符号不能分开；`2 > file` 会把 `2` 当作普通参数。
- 只重定向 stdout 时，stderr 仍使用原来的输出位置，反之亦然。

```bash
ls /etc > files.txt                         # 保存结果，覆盖旧内容
ls /etc >> files.txt                        # 追加结果
find /home -name .bashrc > result.txt 2> error.log
```

最后一条命令将查找结果写入 `result.txt`，诊断信息写入 `error.log`。

不要对同一个文件直接进行读写重定向：

```bash
cat input.txt > input.txt   # 执行 cat 前，原文件就会被清空
```

## 3. 合并输出与重定向顺序

### 2>&1：复制标准输出当前的去向

```bash
find /home -name .bashrc > all.log 2>&1
```

按从左到右的顺序处理：

1. `> all.log`：让文件描述符 `1` 指向 `all.log`。
2. `2>&1`：让文件描述符 `2` 使用此时 `1` 的去向。

最终 stdout、stderr 都写入 `all.log`。

`2>&1` 中的 `1` 是文件描述符编号；`2>1` 则是把 stderr 写入名为 `1` 的文件。

### 顺序不同，结果不同

```bash
find /home -name .bashrc 2>&1 > result.txt
```

1. `2>&1`：stderr 使用 stdout 原来的去向，通常是终端。
2. `> result.txt`：只把 stdout 改为文件。

最终 stdout 写入 `result.txt`，stderr 仍输出到终端。**`2>&1` 复制的是当时的去向，不会随之后续对 stdout 的修改。**

### Bash 的简写

```bash
find /home -name .bashrc &> all.log     # 合并并覆盖
find /home -name .bashrc &>> all.log    # 合并并追加
```

分别等价于：

```bash
find /home -name .bashrc > all.log 2>&1
find /home -name .bashrc >> all.log 2>&1
```

不要使用 `> all.log 2> all.log` 合并输出：两个通道会分别打开同一个文件，写入位置独立，可能互相覆盖。

## 4. /dev/null：丢弃输出

写入 `/dev/null` 的数据会被丢弃；从中读取时立即得到输入结束（EOF）。

```bash
find /home -name .bashrc 2> /dev/null      # 丢弃标准错误
find /home -name .bashrc > /dev/null       # 丢弃标准输出
find /home -name .bashrc > /dev/null 2>&1  # 丢弃两种输出
```

丢弃错误信息不会把失败变成成功，退出状态仍由命令决定。

将一条消息写到 stderr：

```bash
printf '%s\n' '操作失败' >&2
```

`>&2` 等价于 `1>&2`，将本次命令的标准输出送到标准错误的去向。

## 5. 输入重定向

### <：从文件读取标准输入

```bash
cat < input.txt
cat < input.txt > output.txt
```

第一条从 `input.txt` 读取并输出到终端；第二条从 `input.txt` 读取并写入 `output.txt`。

- `< input.txt` 改变的是 stdin，不是给命令增加文件名参数。
- 输入文件必须存在且可读。
- 命令需要读取 stdin，才能使用重定向提供的数据。

`cat input.txt` 与 `cat < input.txt` 输出相同，读取方式不同：

| 写法 | 文件由谁打开 | cat 从哪里读取 |
| --- | --- | --- |
| `cat input.txt` | cat，根据文件名参数打开 | 指定文件 |
| `cat < input.txt` | Shell，打开后连接到 stdin | 标准输入 |

### <<：here-document，多行文本作为输入

```bash
cat > message.txt <<'EOF'
第一行
第二行
EOF
```

- `<<` 后的标记定义文本结束位置，标记名称可以自定。
- 最后的 `EOF` 必须单独占一行，前后不能带空白；结束标记本身不会写入文件。
- 内容提供给命令的 stdin，`> message.txt` 再把命令的 stdout 写入文件。
- `<<` 不是从名为 `EOF` 的文件读取内容。

开头 `<<` 后的结束标记是否加引号，决定中间正文是否展开。结尾仍写 `EOF`，不带引号。

| 写法 | 正文处理 |
| --- | --- |
| `<<EOF` | 进行变量展开、命令替换、算术展开 |
| `<<'EOF'`、`<<"EOF"` | 按字面保留正文，不进行上述展开 |

```bash
name="张三"

cat <<EOF
你好，${name}
EOF
```

输出：

```text
你好，张三
```

加引号后：

```bash
cat <<'EOF'
你好，${name}
EOF
```

输出：

```text
你好，${name}
```

引号写在结束标记上，控制的是正文的展开行为。这里单引号、双引号效果相同，`<<"EOF"` 也会保留字面文本 `${name}`。

## 6. 命令条件执行

### ;、&&、||

| 写法 | 执行规则 |
| --- | --- |
| `cmd1 ; cmd2` | 前一条结束后继续执行后一条，不依据前一条的退出状态判断 |
| `cmd1 && cmd2` | 前一条退出状态为 `0`，才执行后一条 |
| `cmd1 || cmd2` | 前一条退出状态非 `0`，才执行后一条 |

```bash
mkdir -p ./logs && touch ./logs/app.log
cd /not-exist || printf '%s\n' '进入目录失败' >&2
```

第一条在目录准备成功后创建日志文件；第二条在目录切换失败后输出提示。

`&&`、`||` 不传递命令输出，只根据退出状态决定是否继续；`|` 才用于连接前后命令的数据流。

### 混用时从左到右判断

`&&` 与 `||` 优先级相同，按从左到右结合；后一处判断使用前面命令列表的退出状态。

```bash
cmd1 || cmd2 && cmd3
```

相当于先判断 `cmd1 || cmd2` 的结果，再决定是否执行 `cmd3`：

- `cmd1` 成功：跳过 `cmd2`，执行 `cmd3`。
- `cmd1` 失败、`cmd2` 成功：执行 `cmd3`。
- `cmd1`、`cmd2` 都失败：不执行 `cmd3`。

```bash
cmd1 && cmd2 || cmd3
```

- `cmd1` 失败：跳过 `cmd2`，执行 `cmd3`。
- `cmd1` 成功、`cmd2` 失败：执行 `cmd3`。
- `cmd1`、`cmd2` 都成功：跳过 `cmd3`。

因此，`cmd1 && cmd2 || cmd3` 不能直接等同于 `if / else`：即使 `cmd1` 成功，`cmd2` 失败时仍会执行 `cmd3`。
