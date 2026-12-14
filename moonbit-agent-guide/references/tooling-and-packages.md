# 工具链与包配置

> 本文件保留既有指南中的示例，未在本次整理中逐个编译验证。命令、配置格式、语法和依赖 API 均须以项目使用的工具链与依赖版本核对；不要为了套用示例升级项目。

## 先确认版本与支持范围

检查项目配置、CI、锁定依赖及本机 `moon version` 输出；命令是否可用以 `moon help` 和具体子命令帮助为准。依赖版本取项目已有约束，下面的版本号仅为原有示例。

| 意图 | 常用入口（选项先查当前帮助） |
| --- | --- |
| 类型检查 | `moon check` |
| 编译或运行 | `moon build` / `moon run` |
| 测试及筛选 | `moon test` |
| 格式化（会改写文件） | `moon fmt` |
| 生成公开接口 | `moon info` |
| 诊断解释 | `moon explain` |
| 查询 API / 引用 | `moon ide`，见 [IDE 示例](../ide.md) |

仅选择项目声明支持且本次变更相关的目标后端。诊断输出和 warning 编号会随版本变化，不固定要求某个编号。使用当前操作系统的命令行语法，不直接在 PowerShell 中粘贴 Bash heredoc。

## 版本兼容性检查

适用场景包括迁移工具链或 core、开始支持新版本、复现指定版本的构建失败。比赛和外部交付使用对方要求的版本；开发基线需要继续支持时，用另一套环境保留旧版回归。

1. 记录实际编译环境。在隔离目录安装目标版本，并在同一进程设置 `MOON_HOME` 和 `PATH`。用 `moon version --all` 核对实际可执行文件路径、moonc 版本及构建号。另核对已加载的 core 发行来源或标识和项目依赖解析结果。发行标识与 core 清单内的模块版本可能不同。版本要求包含 RC 或构建号时，优先取对应发行包并校验已安装版本，避免用滚动的 latest 替代。
2. 从待交付提交的干净副本构建。对声明支持的后端分别执行 `moon check`、`moon build`、`moon test`，并运行能进入核心逻辑的公开示例、CLI 或独立消费者。工具版本支持时关注弃用和隐式 trait 方法诊断。相同源提交上，工具链、core 或依赖组合变动后重新运行受影响的验证。
3. 定位 API 迁移时，用最小示例在目标版本确认接收者类型、包导入、方法与 trait 实现是否还可用。先看对应版本的官方更新、源码或接口，再试编译器给出的替代。审查 `moon fix` 生成的差异，复测公开 API 和输出语义，避免批量替换不相关的调用。

### 已知迁移案例：数组 JSON 序列化

MoonDTA v0.5.0（`3f3a2b1`）的共享代码将二进制字段的 `Array[Int]` 和导出行的 `Array[Json]` 用 `.to_json()` 转换。旧版 CI 固定使用 `0.10.13+cbb11c36f`。按十一月验收反馈，用官方 `1.0.0-rc1+3c0520448` 编译器和同版 core 构建原提交，JS 与 Wasm GC 均在 `exchange.mbt` 第 74、125 行报 `[4015]`。官方 0.10.19 更新已说明 `Json`、`ToJson` 移入 `moonbitlang/core/json`，部分内置类型退出方法式调用。[出错源码](https://github.com/trail-it/moondta/blob/v0.5.0/exchange.mbt) · [官方兼容性说明](https://www.moonbitlang.com/updates/2026/11/05/index)

隔离副本仅将这两处改为 `ToJson::to_json(...)`。旧版与 RC1 的两个后端均能构建并各通过 30 项测试，RC1 的 JS 命令行还通过了流式读取和导出回归。RC1 的 `moon check --target js --deny-warn` 仍会因旧式 `derive(...)` 和已弃用的 `Buffer::write_bytes` 等警告失败。若交付要求零警告，也要处理这些迁移并在对应版本重跑严格检查。

其他项目遇到同类诊断时，确认目标版本是否支持显式 `ToJson::to_json(x)` 或 `Json(x)`，核对导入及类型。用非空数组、二进制字段和行导出检查 JSON 结构是否一致。

## Package Management

### Adding Dependencies

```sh
moon add moonbitlang/x@<compatible-version> # Choose a compatible version
moon add moonbitlang/x@0.4.6  # Add specific version
```

### Updating Dependencies

```sh
moon update                   # Update package index
```

### Browsing Third-Party Source (`moon fetch`)

`moon fetch <author>/<module>[@<version>]` downloads a package's source into `.repos/<author>/<module>/<version>/` for offline reading (examples, internals, generated `.mbti`). It does NOT add the package to `moon.mod` — use `moon add` for that. Add `.repos/` to `.gitignore`.

```sh
moon fetch moonbitlang/async@0.18.1   # browse source/examples without taking a dependency
```

### Typical Module configurations (`moon.mod`)
```
name = "username/hello"
version = "0.1.0"
readme = "README.mbt.md"
repository = ""
license = "Apache-2.0"
keywords = []
description = "..."

import {
  "moonbitlang/x@0.4.6",
}

options(
  // source: "src", // Optional; default is "."
  "preferred-target": "native",
)
```

Use `moon add moonbitlang/x@0.4.6` and `moon remove moonbitlang/x` to manage the `import` block instead of editing dependency versions by hand.

### Typical Package configuration (`moon.pkg`)

moon.pkg for simplicity
```
import {
  "username/hello/liba",
  "moonbitlang/x/encoding" @libb,
}
import {
  "username/hello/test_helpers",
} for "test"
import {
  "username/hello/internal_test_helpers",
} for "wbtest"
options(
  "is-main": true,
)
```

Use `supported_targets = "native"` or another target-set expression at top level when the whole package only supports selected backends.

```
supported_targets = "native"
options(
  "is-main": true,
)
```

Packages are per directory and packages without a `moon.pkg` file are not recognized.

### Package Importing (used in moon.pkg)

- **Import format**: `"module_name/package_path"`
- **Usage**: `@alias.function()` to call imported functions
- **Default alias**: Last part of path (e.g., `liba` for `username/hello/liba`)
- **Package reference**: Use `@packagename` in test files to reference the
  tested package

**Package Alias Rules**:

- Import `"username/hello/liba"` → use `@liba.function()` (default alias is the last path segment)
- Import with custom alias `import { "moonbitlang/x/encoding" @enc}` → use `@enc.function()`
  (Note that this is unnecessary when the last path segment is identical to the alias name.)
- In `_test.mbt` or `_wbtest.mbt` files, the package being tested is auto-imported

Example:

```mbt nocheck
///|
/// In main.mbt after importing "username/hello/liba" in `moon.pkg`
fn main {
  println(@liba.hello()) // Calls hello() from liba package
}
```

### Using the Standard Library (moonbitlang/core)

The `moonbitlang/core` module is always available without adding it to `moon.mod` dependencies. Ordinary core packages still need explicit `moon.pkg` imports for package aliases such as `@utf8`, `@json`, or `@strconv`; add imports like `"moonbitlang/core/encoding/utf8"` when the compiler reports a missing or implicit core package.


### Creating Packages

To add a new package `fib` under `.`:

1. Create directory: `./fib/`
2. Add `./fib/moon.pkg`
3. Add `.mbt` files with your code
4. Import in dependent packages:

   ```
     import {
       "username/hello/fib",
     }
   ```

For more advanced topics like `conditional compilation`, `link configuration`, `warning control`, and `pre-build commands`, see [advanced build](advanced-moonbit-build.md).
