# Go package

## 1. 为什么需要 package

代码变多后，需要把相关代码组织起来，方便阅读、维护和复用。Go 使用 package（包）作为组织单位，同时划分访问边界。

- 组织代码：用户、订单、支付等功能分别放入不同的包。
- 区分名称：`user.Create()` 和 `order.Create()` 可以同时存在。
- 隐藏细节：只导出供其他包使用的能力，内部实现留在包内。

## 2. 目录决定包的边界

**Go 按文件夹划分包，`package` 声明包的名字；名字相同不代表是同一个包。**

```text
project/
├── customer/
│   ├── user.go       → package user
│   └── password.go   → package user
└── admin/
    └── user.go       → package user
```

- `customer` 中的两个文件属于同一个包，包名要一致。
- `admin` 中的文件属于另一个包，即使也叫 `user`，两者仍然独立。
- 同包文件可以直接使用彼此的包级函数、类型、变量和常量，无需相互导入；函数内的局部变量仍受其作用域限制。
- 子文件夹中的代码属于独立的包，不会自动归入父文件夹的包。

上述是普通源码的基本规则；测试文件的特殊规则见下文。

## 3. 基本语法

```go
package user

import "strings"

// ValidName 检查名称是否非空。
func ValidName(name string) bool {
    return strings.TrimSpace(name) != ""
}
```

- `package user`：声明当前文件属于名为 `user` 的包。
- `package` 放在文件开头，前面允许有注释；`import` 放在它之后、其他顶层声明之前。
- 包名必须是合法标识符，不能使用关键字或单独的 `_`。
- 包名通常简短、全小写，与目录名一致是惯例，并非硬性要求。

## 4. 导入路径、包名和 module

| 概念 | 作用 | 示例 |
|---|---|---|
| 包名 | 在代码中称呼这个包 | `user` |
| 包的导入路径 | 标识并定位具体的包 | `example.com/shop/user` |
| 模块路径 | 标识一组一起管理依赖和发布版本的包 | `example.com/shop` |

模块路径由 `go.mod` 中的 `module` 声明。模块内包的导入路径通常是：**模块路径 + 包所在的相对目录**。

导入的是包，不是某个 `.go` 文件。默认使用被导入包声明的包名，也可以设置别名。

以下是独立的导入写法：

| 写法 | 含义 |
|---|---|
| `import "net/http"` | 使用 `http.Get` 等导出名称 |
| `import h "net/http"` | 设置本文件中的别名，使用 `h.Get` |
| `import _ "net/http/pprof"` | 仅为包初始化产生的副作用而导入 |
| `import . "math"` | 直接使用 `Sqrt` 等导出名称，通常不建议 |

- 多个导入可以放在 `import (...)` 中。
- 导入只对当前文件生效；同包其他文件需要使用时，也要各自导入。
- 普通导入后必须使用，否则编译报错；`_` 导入除外。
- 不允许导入自身，也不允许循环依赖，例如 `order → payment → order`。
- 同时导入两个同名包时，可以用别名区分。

## 5. 导出与包内访问

Go 没有 `public`、`private` 关键字，通过名称首字母的大小写控制导出。

| 名称 | 其他包是否可以直接访问 |
|---|---|
| `Register` | 可以，大写开头，已导出 |
| `hashPassword` | 不可以，未导出，仅供包内使用 |

这套规则适用于包级函数、类型、变量、常量，以及结构体字段和方法。函数内的局部变量不会因为大写开头就变成导出名称。

**包内访问可以跨文件，不局限于定义它的那个文件。**

## 6. 几种特殊情况

| 机制 | 用途与规则 |
|---|---|
| `package main` | 可执行程序入口所在的包，入口函数是 `func main()`；文件名不必是 `main.go` |
| `func init()` | 包初始化时自动执行，无参数、无返回值，不能手动调用；一个包可有多个 |
| `internal` 目录 | 限制包的导入范围，只允许 `internal` 父目录对应的目录树内的代码导入 |
| 测试文件中的 `package user` | 测试属于被测包，可以访问未导出的名称 |
| 测试文件中的 `package user_test` | 独立测试包，需要导入被测包，通过其导出 API 测试 |

测试文件以 `_test.go` 结尾；`user_test` 是允许在同目录出现不同包名的特殊情况。

初始化顺序：**被依赖包先初始化 → 本包包级变量初始化 → 本包 `init()` → 最后执行入口包的 `main()`。** 包被多处导入，也只初始化一次；`import` 的书写顺序不决定初始化顺序。

### `internal` 示例

假设模块路径是 `example.com/shop`：

```text
shop/
├── go.mod
├── order/
│   ├── order.go
│   ├── service/
│   │   └── service.go
│   └── internal/
│       └── discount/
│           └── discount.go
└── user/
    └── user.go
```

要导入折扣包，使用 `import "example.com/shop/order/internal/discount"`。

`internal` 的父目录是 `order`，因此只有 `order` 及其子文件夹里的代码可以导入：

- `order/order.go`：可以。
- `order/service/service.go`：可以。
- `user/user.go`：不可以，虽然属于同一个模块，但在 `order` 文件夹之外。

## 7. 命名建议

- 包名简短、清晰、全小写，不使用下划线或驼峰。
- 缩写要容易理解，例如 `fmt`、`strconv`。
- 避免 `util`、`common`、`misc` 等含义宽泛的包名，按具体职责拆分。
- 包内导出名称避免重复包名，例如 `http.Server`，而不是 `http.HTTPServer`。
- 经常一起使用的包尽量采用不同的名字，减少调用方设置别名的需要。
