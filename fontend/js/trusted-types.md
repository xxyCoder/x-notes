# Trusted Types

Trusted Types 用专门的类型对象表示准备交给 HTML、脚本等敏感入口的内容。应用通过 policy 集中处理输入；浏览器依据对应执行环境的 CSP，在创建 policy 时检查允许的名称，在使用注入入口时约束输入类型。

## 1. 为什么需要 Trusted Types？

字符串本身只是数据，交给不同 API 后，才可能被解析为 HTML 或作为 JavaScript 执行。

```js
const code = "1 + 2";

console.log(code); // 输出字符串：1 + 2。
eval(code); // 把字符串作为代码执行，返回 3。
```

`eval()`、`innerHTML` 等会把输入交给代码或 HTML 解析器的入口，称为 injection sink（注入入口）。未经检查的外部输入进入这些位置，可能引入 DOM XSS。

普通字符串也能由应用校验，但检查分散在各个调用处，容易遗漏。Trusted Types 让输入集中经过 policy，并用类型对象表达处理后的用途；CSP 再约束受保护入口。[机制说明](https://web.dev/articles/trusted-types)

## 2. 三种类型

| 类型               | 保存的内容      | 典型用途              |
| ------------------ | --------------- | --------------------- |
| `TrustedHTML`      | HTML 内容       | `element.innerHTML`   |
| `TrustedScript`    | JavaScript 代码 | 支持该类型的 `eval()` |
| `TrustedScriptURL` | 脚本 URL        | `script.src`          |

`TrustedScript` 保存代码，`TrustedScriptURL` 保存代码所在的地址，二者不能互相替代。类型对象也不会因为创建完成就自动解析或执行内容。[类型定义](https://www.w3.org/TR/trusted-types/#trusted-types)

## 3. policy 如何创建 TrustedScript？

policy 是应用定义的处理规则。通过 `trustedTypes.createPolicy()` 注册，通常创建一次、重复使用；再通过 policy 的 `createScript()` 处理具体字符串。

```js
const allowedScripts = new Set(["1 + 2", "2 + 3"]);

const policy = trustedTypes.createPolicy("calculator", {
  createScript(code) {
    if (!allowedScripts.has(code)) {
      throw new TypeError("不允许执行这段代码");
    }

    return code;
  },
});

const script = policy.createScript("1 + 2");

typeof script; // "object"。
script.toString(); // "1 + 2"。
```

传给 `createPolicy()` 的 `createScript` 回调负责检查并返回字符串；调用 `policy.createScript()` 时，浏览器会用回调返回的字符串创建 `TrustedScript` 对象。上面的白名单是示例规则，不是 Trusted Types 内置的校验方式。[createScript API](https://developer.mozilla.org/en-US/docs/Web/API/TrustedTypePolicy/createScript)

```text
普通字符串
    ↓
policy.createScript(input)
    ↓
执行应用定义的回调
    ├─ 拒绝：抛出异常
    └─ 通过：返回字符串，由浏览器包装为 TrustedScript
                              ↓
                     交给对应入口使用
```

在浏览器支持 `eval(TrustedScript)`，且 CSP 允许动态代码执行时：

```js
eval(script); // 返回 3。
```

**TrustedScript 表示内容经过了某个 policy，不代表浏览器检查过代码是否安全。** 如果回调对所有输入直接放行，类型对象仍能创建，但没有完成有效的内容检查。应用负责规则是否安全，浏览器负责类型约束。[信任的含义](https://www.w3.org/TR/trusted-types/#trusted-types)

## 4. CSP 与页面执行环境

页面 HTML 响应可以下发：

```http
Content-Security-Policy: require-trusted-types-for 'script'; trusted-types calculator
```

- `require-trusted-types-for 'script'`：要求受保护入口使用对应类型，包含 HTML、脚本代码和脚本 URL 等入口。
- `trusted-types calculator`：只允许创建名为 `calculator` 的 policy；名称不限定它能生成哪种类型。

**关联靠的是页面的执行环境。**

浏览器收到 HTML 响应时，就把 CSP 保存到这个页面对应的环境中。页面加载的 `a.js`、`b.js` 都在这个环境里执行：

```text
index.html 的响应带有 CSP
    ↓
浏览器给这个页面保存 CSP
    ↓
页面加载 a.js、b.js
    ↓
它们调用浏览器 API 时，浏览器知道调用属于哪个页面环境
    ↓
使用该环境里的 CSP 检查
```

例如 `a.js` 调用：

```js
window.trustedTypes.createPolicy("calculator", rules);
```

浏览器既拿到了参数 `"calculator"`，也知道这是哪个 `window` 的 `trustedTypes`，所以能找到对应页面的 CSP，判断名称是否允许。无需通过文件名或 `TrustedScript` 上的名字建立关联。[规范中的 global 参数](https://www.w3.org/TR/trusted-types/#create-trusted-type-policy)

强制模式下，没有适用的 `default` policy 时，普通字符串会被受保护入口拒绝；有默认 policy 时会先交给它处理。

## 5. 使用边界

- Trusted Types 的目标是减少不可信输入进入 DOM 注入入口造成的 XSS，不能保证防住所有攻击。
- 它不会自动校验来源、清理 HTML 或判断代码是否安全；这些规则由应用或应用使用的处理库提供。
- 能创建 `TrustedScript`，不等于当前执行环境支持 `eval(TrustedScript)`。缺少相应支持时，`eval()` 可能直接返回对象而不执行内部代码；不能仅通过存在 `trustedTypes` 就判断整条执行链路可用。[执行支持说明](https://www.w3.org/TR/trusted-types/#dom-trustedtypepolicyfactory-emptyscript)
