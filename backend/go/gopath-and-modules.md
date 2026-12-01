# GOROOT、GOPATH 与 Go Modules

## 1. 为什么早期需要 GOPATH

`package` 用于组织代码，`import` 指定包的导入路径。Go 工具还需要知道：这个包的源码在本机哪里？

早期 Go 通过 GOPATH 和固定的目录约定，把导入路径对应到本机源码目录，方便查找、下载、构建和安装。

| 名称 | 含义 |
|---|---|
| `GOROOT` | Go 自身的安装目录，包含标准库源码和工具链等 |
| `GOPATH` | 旧模式下的工作区位置，可以存放自己的项目和第三方源码 |

`GOROOT` 中包含 `src/fmt`、`bin/go`，以及编译器、链接器等工具。

## 2. GOPATH 怎样对应 import

假设：

```text
GOPATH=/Users/alice/go
```

代码中导入：

```go
import "github.com/alice/toolbox/strutil"
```

在旧 GOPATH 模式的共享源码查找规则下，对应目录为：

```text
/Users/alice/go/src/github.com/alice/toolbox/strutil
```

即：

```text
源码目录 = GOPATH + "/src/" + import 路径
```

- GOPATH 指定本机工作区位置，`import` 写的是包的导入路径，不是本机绝对路径。
- `src` 是旧模式约定的固定目录层级。GOPATH 应设为 `/Users/alice/go`，不要设为 `/Users/alice/go/src`。
- 标准库由 GOROOT 提供。

旧工作区的三个主要目录：

| 目录 | 用途 |
|---|---|
| `$GOPATH/src` | 自己的项目和第三方源码 |
| `$GOPATH/pkg` | 安装后的包编译产物 |
| `$GOPATH/bin` | 安装后的可执行程序，设置 `GOBIN` 可以改变安装位置 |

## 3. 多个项目怎样开发

GOPATH 是放多个项目的总目录，每个项目仍有自己的目录和代码，也可以各自是独立的 Git 仓库。

```text
/Users/alice/go/src/
├── example.com/
│   ├── shop/
│   │   └── main.go
│   └── blog/
│       └── main.go
└── github.com/
    └── alice/
        └── toolbox/
            └── strutil/
                └── strutil.go
```

- 开发商城时进入 `shop`，开发博客时进入 `blog`，分别构建和运行。
- 两个项目可以都有 `main.go`、`package main` 和 `func main()`。它们位于不同目录，属于不同的包，不冲突。
- 两个项目都导入 `github.com/alice/toolbox/strutil` 时，会使用上面同一份依赖源码。

旧 GOPATH 模式下，按正常导入路径组织和查找包时，自己的项目也应放在 `$GOPATH/src/导入路径` 下。简单程序可以在工作区外通过 `go run main.go` 等方式运行，因此不是任何 Go 文件都必须放进去。

## 4. 旧模式怎样管理依赖版本

**旧 GOPATH 模式没有内置的依赖版本选择机制，实际使用的代码取决于本地依赖目录当前的源码状态。**

例如，`$GOPATH/src/github.com/alice/toolbox`：

| 目录的源码状态 | 实际使用的代码 |
|---|---|
| Git 检出到 `v1.0.0` 标签 | `v1.0.0` |
| Git 检出到 `v1.2.0` 标签 | `v1.2.0` |
| Git 检出到某个提交 | 那个提交的代码 |
| 又进行了本地修改 | 修改后的代码 |

所以，不能只看最初下载的版本，还要看之后是否更新、切换或修改过。`import` 本身看不出版本，需要查看依赖仓库的 Git 提交、标签，或者额外维护的依赖记录。

商城需要旧版本、博客需要新版本时，如果它们直接使用同一个共享目录，就无法分别选择版本。可以通过以下方式隔离：

1. **使用不同 GOPATH**：两个工作区分别放不同版本，构建各项目时使用对应配置，可以由终端或 IDE 分别设置。
2. **使用项目内的 `vendor`**：各项目保存自己的依赖副本，导入路径仍保持相同，版本的获取和维护需要手动处理或借助其他工具。

```text
$GOPATH/src/example.com/
├── shop/
│   ├── main.go
│   └── vendor/github.com/alice/toolbox/   ← 旧版本
└── blog/
    ├── main.go
    └── vendor/github.com/alice/toolbox/   ← 新版本
```

这里的 `vendor` 是项目内存放依赖源码的目录。两个项目仍然使用相同的导入写法，不需要在导入路径中加入 `vendor`：

```go
import "github.com/alice/toolbox/strutil"
```

**在旧 GOPATH 模式下，项目内 `vendor` 中的依赖优先于 `$GOPATH/src` 下的共享依赖。**

以上面的商城项目为例，如果这两个位置都有 `strutil` 包：

```text
$GOPATH/src/example.com/shop/vendor/github.com/alice/toolbox/strutil
$GOPATH/src/github.com/alice/toolbox/strutil
```

`shop/main.go` 会使用第一处，也就是商城自己的依赖。博客项目则使用 `blog/vendor` 中的依赖，不会使用 `shop/vendor` 中的依赖。这样两个项目可以分别保存旧版本和新版本，也不需要切换 GOPATH。

`go run` 会先编译再运行，旧模式下编译阶段需要按对应 GOPATH 查找源码。执行已经编译好的程序通常不需要 GOPATH，依赖的 Go 代码已经编译进程序。

## 5. Go Modules 改变了什么

Go Modules 让各模块声明自己的依赖要求，由 Go 根据 `go.mod` 和依赖关系选择版本，减少本地依赖状态不同造成的构建差异。

| 内容 | 存放位置 |
|---|---|
| 自己开发的项目 | 可以放在任意合适目录，不要求位于 GOPATH 下 |
| 模块身份、依赖及版本要求 | 项目中的 `go.mod` |
| 下载后的依赖源码 | `GOMODCACHE` 指定的目录，默认是 `$GOPATH/pkg/mod` |

例如，商城与博客分别选用 `toolbox` 的不同版本，下载后的目录可以是：

```text
/Users/alice/projects/
├── shop/
│   ├── go.mod
│   └── main.go
└── blog/
    ├── go.mod
    └── main.go

/Users/alice/go/pkg/mod/github.com/alice/
├── toolbox@v1.0.0/
└── toolbox@v1.2.0/
```

**依赖仍可共享缓存，但不同版本分别存放；多个项目使用同一版本时，可以复用同一份缓存源码。**

导入时仍然写：

```go
import "github.com/alice/toolbox/strutil"
```

`import` 中不用写版本号。Go 根据项目的依赖关系确定版本，再使用缓存中对应版本的源码；缺少时下载。因此不需要通过切换 GOPATH 来选择版本。

| 对比 | 旧 GOPATH 模式的共享源码 | Go Modules |
|---|---|---|
| 自己的项目位置 | 通常按导入路径放在 `$GOPATH/src` 下 | 可以放在任意合适目录 |
| 下载的依赖源码位置 | `$GOPATH/src/导入路径` | 默认 `$GOPATH/pkg/mod/模块路径@版本` |
| 使用哪个版本 | 依赖目录当前的源码状态 | 根据 `go.mod` 和依赖关系选择 |
| 独立项目使用不同版本 | 需要额外隔离或管理 | 可以分别声明依赖要求，共享多版本缓存 |

查看本机目录配置：

```sh
go env GOROOT GOPATH GOMODCACHE
```
