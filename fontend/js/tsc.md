# tsc 与 tsconfig.json

## 1. tsc 做了什么？

TypeScript 在 JavaScript 语法上增加了类型标注。`tsc` 是 TypeScript 编译器的命令行入口，随 `typescript` 包一起安装。

示例使用 TypeScript 5.9.3。在空目录下执行以下命令，`npx tsc` 会调用本地安装的编译器。

```bash
npm init -y
npm install -D typescript@5.9.3
npx tsc --version
```

新建 `src/index.ts`，故意把名字写成数字。

```ts
function getName(user?: { name: string }) {
  return user?.name;
}

console.log(getName({ name: 123 }));
```

执行一次编译。

```bash
npx tsc src/index.ts --strict --target ES2020 --outDir dist
```

终端报错，`name` 要求传入字符串，实际传入了数字。

```text
error TS2322: Type 'number' is not assignable to type 'string'.
```

这时打开 `dist/index.js`，文件已经生成了。

```js
"use strict";
function getName(user) {
  return user?.name;
}

console.log(getName({ name: 123 }));
```

执行 `node dist/index.js`，输出 `123`。

同一次编译做了两件事。

- **类型检查**。根据函数签名检查调用处，发现 `123` 不能赋给 `string`。
- **转译并输出 JS**。移除参数的类型标注，按目标版本处理 JS 语法，写入 `dist/index.js`。生成的函数里没有检查 `name` 类型的代码。

普通 `tsc` 编译默认允许在有类型错误时输出文件。要让错误阻止输出，可以加 [`--noEmitOnError`](https://www.typescriptlang.org/tsconfig/noEmitOnError.html)。要只检查类型，可以加 `--noEmit`。这两个选项都不会删除上一次生成的文件。

## 2. tsc 怎么读取 tsconfig.json？

`tsconfig.json` 保存一个 TypeScript 项目的文件范围和编译规则。它自己不会启动编译。

把 `123` 改成 `"Ada"`。上条命令里的 `src/index.ts` 放进 `files`，后面三个参数放进 `compilerOptions`，保存到根目录的 `tsconfig.json`。

```json
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2020",
    "outDir": "dist"
  },
  "files": ["src/index.ts"]
}
```

现在执行 `npx tsc` 就能按这份配置编译。再执行 `node dist/index.js`，输出 `Ada`。

```text
npx tsc
  → 从当前目录逐级向上查找 tsconfig.json
  → 根据 files 选中 src/index.ts
  → 解析 import，加载依赖和类型声明
  → 按 strict 等规则检查类型
  → 按 target 转换语法，写入 outDir
```

### 哪些命令会读取项目配置？

读取项目配置时，**命令行参数会覆盖 `tsconfig.json` 中的同名配置，仅本次执行生效。** 例如，即使配置文件中写了 `noEmit: false`，执行 `npx tsc --noEmit` 时也会按 `noEmit: true` 处理，配置文件本身不会被修改。

| 命令                             | TypeScript 5.9 的行为                                |
| -------------------------------- | ---------------------------------------------------- |
| `npx tsc`                        | 从当前目录开始向上找最近的 `tsconfig.json`           |
| `npx tsc -p .`                   | 使用当前目录的 `tsconfig.json`                       |
| `npx tsc -p tsconfig.build.json` | 使用指定配置文件                                     |
| `npx tsc --noEmit`               | 读取项目配置，本次关闭输出                           |
| `npx tsc src/index.ts`           | 直接指定输入文件，忽略项目配置，连 `outDir` 也不生效 |

执行最后一条命令，JS 会写到 `src/index.js`。从 [TypeScript 6.0](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html) 起，当前目录有 `tsconfig.json` 时，直接指定文件会报 TS5112。明确要跳过配置时用 `npx tsc --ignoreConfig src/index.ts`。

## 3. tsconfig.json 的常用配置

### 3.1 哪些文件参与检查？

把上面的 `files` 换成 `include` 和 `exclude`，后续放进 `src` 的声明文件也会一起加载。

```json
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2020",
    "outDir": "dist"
  },
  "include": ["src/**/*.ts"],
  "exclude": ["src/**/*.test.ts"]
}
```

- `files` 逐个列出文件路径。
- `include` 按模式匹配文件。`src/**/*.ts` 也能匹配 `src/user.d.ts`。
- `exclude` 从 `include` 的匹配结果中排除文件。如果 `index.ts` 又导入了某个被排除的文件，编译器仍会沿着 `import` 找到它。

### 3.2 类型检查有多严格？

在 `getName` 里把 `return user?.name` 改成 `return user.name`。

`user?` 表示调用时可以省略参数。开启 `strict` 后，其中的 `strictNullChecks` 会检查出 `user` 可能是 `undefined`。改回 `user?.name` 后，函数的返回类型推断为 `string | undefined`。

`strict` 是一组检查选项的总开关。第一章的 `number` 赋给 `string` 属于基本类型错误，关掉 `strict` 仍会报错。

`skipLibCheck: true` 跳过对 `.d.ts` 文件内部的类型检查。业务代码调用声明中的函数时，参数和返回值仍按声明检查。

### 3.3 target 和 lib 有什么区别？

同一句 `return user?.name`，由 `tsc` 输出 JS 时，[`target`](https://www.typescriptlang.org/tsconfig/target.html) 决定是否保留可选链。

```js
// ES2020
return user?.name;

// ES2017
return user === null || user === void 0 ? void 0 : user.name;
```

**`lib` 决定从 TypeScript 内置的类型声明中选用哪些。** 安装 `typescript` 时，这些文件就放在了 `node_modules/typescript/lib/` 下。

例如配置 `"lib": ["ES2022", "DOM"]`，`tsc` 会按名称找到对应的 `.d.ts` 文件，并继续加载它们引用的声明。这里只列出部分文件。

```text
ES2022 → lib.es2022.d.ts
         ├── lib.es2021.d.ts        引入前面版本的声明
         └── lib.es2022.array.d.ts  给数组补充 at() 的类型声明
DOM    → lib.dom.d.ts               声明 document、window 等浏览器对象
```

```ts
const names = ["Ada", "Lin"];
const last = names.at(-1);
const app = document.querySelector("#app");
```

固定 `target: "ES2017"`，只改 `lib`，对比两个 API 的检查结果。

| `lib`               | `names.at(-1)` | `document.querySelector("#app")` |
| ------------------- | -------------- | -------------------------------- |
| 省略                | 找不到 `at`    | 通过                             |
| `["ES2022"]`        | 通过           | 找不到 `document`                |
| `["ES2022", "DOM"]` | 通过           | 通过                             |

省略 `lib` 时，`tsc` 根据 `target` 选择默认声明。这里默认加载的 `lib.es2017.full.d.ts` 引用了 `DOM`，所以默认能识别 `document`。

**显式配置 `lib` 会替换默认列表。** 只选 `ES2022` 时，`DOM` 就不在列表里了。想沿用 ES2017 和 DOM 的声明，单独补上数组的 `at()`，可以选 `["ES2017", "DOM", "ES2022.Array"]`。

三种配置输出的 JS 都保留 `names.at(-1)`。`lib` 只提供类型声明，运行环境缺少 `at()` 时仍需补充实现或换一种写法。

### 3.4 import 怎么解析？

假设把 `getName` 移到 `src/user.ts` 并导出，`src/index.ts` 通过别名导入它。

```ts
import { getName } from "@/user";

console.log(getName({ name: "Ada" }));
```

使用打包工具时，常见的 `compilerOptions` 配置如下。

```json
{
  "module": "ESNext",
  "moduleResolution": "Bundler",
  "paths": {
    "@/*": ["./src/*"]
  }
}
```

**`moduleResolution` 选择 TypeScript 内置的模块解析方式。** 配置 `"Bundler"` 后，`tsc` 自己模拟常见打包工具的查找行为，但不会调用 Webpack 或 Vite。

以上面的 `import` 为例，`tsc` 需要找到 `getName` 的定义，才能检查调用处传入的参数。

```text
"@/user"
  → paths 匹配 "@/*"，* 对应 "user"
  → 代入 "./src/*"，得到 "./src/user"
  → Bundler 模式允许省略扩展名，tsc 找到 src/user.ts
  → 读取 getName 的函数签名，检查调用处
```

`module: "ESNext"` 让 `tsc` 在输出的 JS 中保留 `import` 语法。[`paths`](https://www.typescriptlang.org/tsconfig/paths.html) 不会改写导入路径，所以 JS 中仍然是 `from "@/user"`。Webpack 打包时也需要配置 `@` 到 `src` 的映射。

### 3.5 输出哪些文件？

| 配置                                         | 效果                                                                                  |
| -------------------------------------------- | ------------------------------------------------------------------------------------- |
| `outDir: "dist"`                             | 把编译产物写到 `dist`                                                                 |
| `jsx: "react-jsx"`                           | 把 TSX 中的 JSX 转成 JSX 运行时函数调用。设为 `preserve` 则保留 JSX，交给后续工具处理 |
| `declaration: true`                          | 额外生成描述类型的 `.d.ts` 文件                                                       |
| `noEmitOnError: true`                        | 发现错误时不输出 JS、声明文件等产物                                                   |
| `noEmit: true`                               | 无论检查结果如何，都不输出 JS、声明文件等产物                                         |
| `incremental: true`                          | 保存上次编译信息，下一次检查时复用                                                    |
| `tsBuildInfoFile: "./cache/app.tsbuildinfo"` | 指定增量缓存的位置。开启增量检查后，即使设置了 `noEmit`，也可能写入这个缓存           |

## 4. .d.ts 里的类型从哪里来？

假设 `src/user.ts` 导出了第一章的 `getName`。开启 `declaration` 后，生成的 `user.d.ts` 大致如下。

```ts
export declare function getName(user?: { name: string }): string | undefined;
```

有了这个函数签名，调用方就能检查参数、推断返回值。函数实现保存在 JS 文件里。

| 使用场景                   | 类型声明来源                                 |
| -------------------------- | -------------------------------------------- |
| `document.querySelector()` | TypeScript 自带的 `lib.dom.d.ts`             |
| `names.at(-1)`             | TypeScript 自带的 `lib.es2022.array.d.ts`    |
| 导入第三方包               | 包自身提供的类型，或单独安装的 `@types/包名` |
| JS 包没有可用声明          | 根据实际 API 在项目中补充 `.d.ts`            |

### 第三方 JS 包没有类型声明怎么办？

`src/index.ts` 已经从安装好的 `user-utils` 包中导入了 `getName`。

```ts
import { getName } from "user-utils";

getName({ name: 123 });
```

如果包里只有 JS 实现，也没有对应的 `@types` 包，严格模式下 `tsc` 会在 `import` 处报 TS7016，找不到 `user-utils` 的类型声明。

保留原来的 `import`，在 `src/vendor.d.ts` 中补上这个包的函数签名。

```ts
declare module "user-utils" {
  export function getName(user?: { name: string }): string | undefined;
}
```

`include: ["src/**/*.ts"]` 已经包含 `src/vendor.d.ts`，无需手动导入它。`tsc` 根据包名 `"user-utils"` 匹配到这份声明，就能检查出调用处的 `123` 应该是字符串。

还有两个容易和 `include` 混淆的选项。

- `types: ["node"]` 指定自动加入全局作用域的类型包，例如由 `@types/node` 提供 `process`。其他显式导入的模块仍可解析自身类型。
- `typeRoots` 指定从哪些目录查找这类类型包。显式配置后，要保留默认目录下的包，需把相应的 `node_modules/@types` 目录也列进去。

## 5. 前端工程里，谁执行了 tsc？

先看 `package.json` 的 `scripts`。以一个使用 SWC 转译的 Webpack 工程为例。

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "build": "npm run typecheck && webpack"
  }
}
```

执行 `npm run build`，先运行 `tsc --noEmit`。检查通过后，`&&` 才会继续执行 `webpack`。Webpack 读的是原始源码，这条命令里没有 `tsc` 生成的中间 JS 文件。

如果 `build` 只写了 `webpack`，单独定义的 `typecheck` 不会自动执行。接着看 `webpack.config.js` 的 `module.rules` 用了哪个 Loader，`plugins` 有没有注册类型检查插件。

| 入口                  | 类型检查在哪里发生？                                                                         |
| --------------------- | -------------------------------------------------------------------------------------------- |
| `tsc`                 | 命令行直接启动 TypeScript 编译器，默认检查并输出 JS                                          |
| Webpack + `ts-loader` | 直接调用编译器 API，默认检查类型。开启 `transpileOnly` 后跳过完整类型检查                    |
| Webpack + Babel / SWC | 只转译时不做类型检查。另查 `tsc --noEmit` 脚本或 `ForkTsCheckerWebpackPlugin`                |
| Next.js               | `next dev` 通常不做全项目类型检查。`next build` 默认单独做类型检查                           |
| VS Code               | 编辑器通过 TypeScript 语言服务读取项目配置，提供补全和错误提示。保存文件时无需运行一次 `tsc` |

[`ts-loader`](https://github.com/TypeStrong/ts-loader#transpileonly) 可以直接调用 TypeScript 提供的函数，无需启动 `tsc` 命令。所以在脚本中搜不到 `tsc`，也可能有类型检查。

再看 Next.js 的[生产构建](https://nextjs.org/docs/app/api-reference/config/next-config-js/typescript)。以 Next.js 16.3.1 的 App Router 为例，默认配置下执行 `next build --webpack`，调用顺序如下。

```text
Next.js 等待 Webpack 完成编译
  → startTypeChecking()
  → runTypeCheckCli()
  → 启动 tsc，主要参数为 --project tsconfig.json --noEmit
```

这次 `tsc` 由 Next.js 启动。即使 Webpack 已经编译成功，后面的类型错误仍会让整个构建失败。

### 交给 SWC 转译后，target 还有用吗？

有。[`noEmit`](https://www.typescriptlang.org/tsconfig/noEmit.html) 关闭了 TypeScript 的代码输出，检查源码时仍会用到 `target`。

例如设置 `target: "ES2017"`、`lib: ["ES2022", "DOM"]`，执行 `npx tsc --noEmit`。

```ts
const a = 1n; // TS2737，BigInt 字面量要求 target 至少为 ES2020
const b = BigInt(1); // 通过，ES2022 已包含 BigInt 的类型声明
```

此时 `tsc` 仍按 `include` 找文件、按 `paths` 解析别名、按 `strict` 和 `target` 等配置检查代码。至于浏览器最终拿到的 JS 是否还保留 `?.`，要看 SWC 实际采用的转译目标。

### 怎么确认配置生效了？

```bash
npx tsc --showConfig            # 查看解析后的项目配置
npx tsc --listFilesOnly         # 查看纳入项目的文件，包括 .d.ts
npx tsc --explainFiles --noEmit # 查看每个文件被纳入的原因
```
