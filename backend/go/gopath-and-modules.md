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

Go 使用 package 组织代码、划分可见性；module 划定一组 package 的范围，管理它们所依赖的其他模块及版本要求。这组 package 自己的发布版本，在使用 Git 时通常通过标签记录，不写在 `go.mod` 中。

### 5.1. 项目位置与依赖缓存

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

### 5.2. `require` 与实际版本选择

`go.mod` 中三个指令的作用：

| 指令 | 作用 |
|---|---|
| `require` | 声明依赖哪个模块，以及最低版本要求 |
| `replace` | 指定依赖实际改用哪里的源码 |
| `exclude` | 禁止使用某个模块的指定版本 |

以下模块路径和版本均为示意。先讨论没有 `replace`、`exclude` 的普通单模块项目。

```go
require github.com/alice/toolbox v1.0.0
```

这行声明依赖 `toolbox`，最低版本要求为 `v1.0.0`。

- 如果依赖关系中没有其他地方要求更高版本，实际选择 `v1.0.0`。
- 即使仓库已经发布 `v1.9.0`，也不会因为它更新就自动选择它。
- 如果其他依赖要求更高版本，则需要综合这些要求进行选择。

例如，商城直接使用 `toolbox` 和支付库 `payment`，商城的 `go.mod` 写着：

```go
require (
    github.com/alice/toolbox v1.0.0
    github.com/alice/payment v1.0.0
)
```

而 `payment v1.0.0` 的 `go.mod` 写着：

```go
require github.com/alice/toolbox v1.2.0
```

完整的要求是：

```text
商城
├── 要求 toolbox v1.0.0
└── 要求 payment v1.0.0
             └── 要求 toolbox v1.2.0
```

Go 最终选择 `toolbox v1.2.0`，因为它同时满足商城和支付库的最低版本要求。

**同一次构建中，同一个模块路径只选择一个版本。商城和支付库都会使用 `toolbox v1.2.0`，不会各用一个版本。**

这套规则叫最小版本选择（MVS）：对同一个模块路径，选择满足依赖关系中全部要求所需的最低版本。没有替换、排除规则时，可以理解为选择所有要求中的最高版本。

| 依赖关系中对 toolbox 的要求 | 最终选择 |
|---|---|
| 只有 `v1.0.0` | `v1.0.0` |
| `v1.0.0`、`v1.2.0` | `v1.2.0` |
| `v1.0.0`、`v1.1.0`、`v1.2.0` | `v1.2.0` |

**比较的是依赖关系中的版本要求，不是仓库中所有已发布版本，也不是本机缓存里有哪些版本。**

在上面的例子中，如果商城直接导入了 `toolbox` 和 `payment` 的包，执行 `go mod tidy` 整理后，商城中对应的依赖要求会更新为：

```go
require (
    github.com/alice/toolbox v1.2.0
    github.com/alice/payment v1.0.0
)
```

这行仍然表示最低要求。如果后来加入一个要求 `toolbox v1.3.0` 的依赖，实际选择仍可能升到 `v1.3.0`。

选中 `v1.2.0` 后，默认使用 `$GOPATH/pkg/mod/github.com/alice/toolbox@v1.2.0/` 中的源码；缺少时下载。缓存中同时存在其他版本，不会改变选择结果。

在项目目录中查看实际选中的模块版本：

```sh
go list -m all
```

Go 根据版本号满足要求，不会判断新版是否破坏了旧代码。升级后是否兼容，仍需要通过编译和测试验证。

### 5.3. v2 及更高大版本怎样选择

规范使用 Go Modules 时，从 v2 开始，模块路径需要带大版本后缀：

| 版本 | 模块路径 |
|---|---|
| `v1.0.0`、`v1.2.0` | `github.com/alice/toolbox` |
| `v2.0.0`、`v2.3.0` | `github.com/alice/toolbox/v2` |
| `v3.0.0` | `github.com/alice/toolbox/v3` |

因此，v1 与规范的 v2 使用不同的模块路径，可以在同一次构建中并存：

```go
require (
    github.com/alice/toolbox v1.2.0
    github.com/alice/toolbox/v2 v2.3.0
)
```

例如，商城使用 v1，支付库使用 v2：

```text
商城
├── 要求 toolbox v1.0.0
└── 依赖 payment
        └── 要求 toolbox/v2 v2.0.0
```

最终同时保留 `toolbox v1.0.0` 和 `toolbox/v2 v2.0.0`。如果另一个依赖要求 `toolbox/v2 v2.3.0`，则只把 `/v2` 这一路选择到 `v2.3.0`，不会替换商城使用的 v1。

商城自己升级到 v2 时，需要声明对 `/v2` 模块的依赖，并修改导入路径：

```go
// 使用 v1。
import "github.com/alice/toolbox/strutil"

// 使用 v2。
import "github.com/alice/toolbox/v2/strutil"
```

以上是两种独立写法。大版本可能包含不兼容的 API 变化，因此还需要相应调整调用代码。

旧仓库有一个兼容例外：

```go
require github.com/alice/toolbox v2.0.0+incompatible
```

这种版本对应尚无 `go.mod`、仍沿用原模块路径的旧仓库版本。它与 v1 属于同一个模块路径，会参与同一轮版本选择，可能选到 v2 并导致旧代码不兼容。它与带 `/v2` 的规范模块不同。

### 5.4. `replace`：改用指定源码

常见用途是本地联调：修改依赖后，让项目直接使用本地代码，不必先发布版本。

```text
projects/
├── shop/
│   ├── go.mod
│   └── main.go
└── toolbox/
    ├── go.mod
    └── strutil/
        └── strutil.go
```

在 `shop/go.mod` 中写：

```go
require github.com/alice/toolbox v1.0.0

replace github.com/alice/toolbox => ../toolbox
```

- `require` 声明依赖，`replace` 指定实际使用旁边 `toolbox` 目录中的源码。
- `../toolbox` 相对于 `shop/go.mod` 所在目录。
- 本地替换目录需要有自己的 `go.mod`，模块声明应与被替换的模块匹配；右侧不写版本号。
- 代码仍导入 `github.com/alice/toolbox/strutil`，不用改成本地文件路径。

也可以替换为另一个发布版本：

```go
replace github.com/alice/toolbox v1.0.0 => github.com/alice/toolbox v1.0.1
```

左侧带版本号，只有选中 `v1.0.0` 时才进行替换；如果实际选中了 `v1.2.0`，这条规则不生效。

```go
replace github.com/alice/toolbox => github.com/alice/toolbox v1.0.1
```

左侧不带版本号，表示该模块无论选中哪个版本，都改用右侧的源码。

**单独写 `replace` 不会添加依赖。当前模块或其他依赖还需要通过 `require` 引入它。**

### 5.5. `exclude`：排除指定版本

发现某个依赖版本有问题时，可以明确排除它：

```go
exclude github.com/alice/toolbox v1.1.0
```

这条规则只排除 `v1.1.0`，不会移除整个 `toolbox` 依赖，也不会排除所有更高版本。

例如：

```go
require github.com/alice/toolbox v1.2.0

exclude github.com/alice/toolbox v1.1.0
```

这里分别表达：最低要求为 `v1.2.0`，禁止使用 `v1.1.0`。

`exclude` 本身不指定替代版本。调整依赖时，需要选择其他允许的版本；替代版本是否兼容业务代码，仍需要验证。

**`replace`、`exclude` 以当前构建的主模块配置为准，不会随依赖自动传递。** 例如构建商城时，商城是主模块；支付库 `go.mod` 中的 `require` 会参与版本选择，但其中的 `replace`、`exclude` 不会自动对商城生效。
