# 运行环境与异步

> 本文件保留既有指南中的示例，未在本次整理中逐个编译验证。命令、配置格式、语法和依赖 API 均须以项目使用的工具链与依赖版本核对；不要为了套用示例升级项目。

## 宿主边界

把可独立验证的算法与宿主 I/O、FFI 适配分开。记录实际依赖的系统工具、动态库及平台行为；不能把外部程序完成的能力声称为 MoonBit 实现。

系统相关功能在目标环境测试真实成功与失败行为，并核对资源释放。远程验证使用已授权环境，记录工具链、依赖、系统版本和可复现步骤；普通纯逻辑修改无需额外上服务器。

## 本机 Linux 验证入口

公开版省略了原环境的 SSH 别名和本机校验逻辑。需要 Linux 实机验证时，使用当前用户已授权的主机和本地 SSH 配置。先以只读命令核对操作系统、工具链和工作目录。以下示例中的 `SSH_ALIAS` 应替换为用户指定的别名。

```sh
ssh -o BatchMode=yes -o ConnectTimeout=8 -o StrictHostKeyChecking=yes SSH_ALIAS 'uname -s'
```

连接失败时记录原因，保留主机密钥检查。仅同步必要的源码和测试资料。未实际在 Linux 主机运行时，明确说明验证范围。

## Async IO

Async and I/O capabilities depend on the compiler, runtime version, and backend. Check the installed runtime's support before selecting a target. The following examples were written for the native backend and use an explicit historical dependency version; they do not establish current cross-backend support.

User-facing subpackages: `@async` (core: tasks, timers, cancellation), `@async/aqueue`, `@async/fs`, `@async/stdio`, `@async/websocket`, ..etc.
Each must be imported separately in `moon.pkg`.

1. Add the dependency and pin the native target in `moon.mod`:
   ```
   import {
     "moonbitlang/async@0.18.1",
   }

   options(
     "preferred-target": "native",
   )
   ```
2. In the executable's `moon.pkg`, set `is-main`, restrict to native, and import what you need:
   ```
   import {
     "moonbitlang/async",
     "moonbitlang/async/stdio",
   }
   supported_targets = "native"
   options(
     "is-main": true,
   )
   ```
3. Define `async fn main` (not `fn main`). Spawn concurrent tasks via `with_task_group` for structured concurrency:
   ```mbt nocheck
   ///|
   async fn main {
     @async.with_task_group(group => {
       group.spawn_bg(() => {
         @async.sleep(50)
         @stdio.stdout.write("A\n")
       })
       group.spawn_bg(() => {
         @async.sleep(20)
         @stdio.stdout.write("B\n")
       })
     })
   }
   ```

- Async functions have a raising effect by default. Write `async fn main { ... }` or `async fn f(...) { ... }`, not `async fn main raise { ... }`.
- Use `async fn f(...) noraise { ... }` only when the async body must not raise. A `noraise` async function cannot call fallible APIs unless it handles their errors locally.

**Structured-concurrency contract for `with_task_group`:**

- When `with_task_group` returns, every task spawned in the group is guaranteed to have terminated ; still verify cleanup of files, sockets, subprocesses, and other resources owned by the application.
- If any spawned task fails (and was spawned without `allow_failure=true`), the whole group fails: every other task in the group is cancelled, and the error propagates out of `with_task_group`.
- Cancelled tasks are not considered failures; they raise a cancellation error but don't trigger peer cancellation.

**Closure syntax for `spawn_bg` / `spawn`:**

- ✅ `() => { ... }` — idiomatic; async-ness is inferred from context.
- ✅ `async fn() { ... }` — explicit annotation; equivalent to the arrow form.
- ⚠️ `fn() { ... }` — triggers `Warning [0027] deprecated_syntax`: "this `fn` is asynchronous but not annotated with `async`". Don't use.
- ❌ `async () => ...`, `fn() async { ... }`, `fn(args) async { ... }` — all parse errors. `async` only goes before `fn`, never before an arrow lambda or after a parameter list.

### Async tests

Use `async test` for tests that call async functions. The package containing the test must import `moonbitlang/async` for the test mode; import any async subpackages used by the test in the same `for "test"` block.

```
import {
  "moonbitlang/async",
  "moonbitlang/async/stdio",
} for "test"
```

```mbt nocheck
///|
async test "sleep completes" {
  @async.sleep(1)
  inspect("done", content="done")
}
```

- There is no `await` keyword (similar to functions that raise errors). Inside an `async test`, call async functions normally.
- `async test` also has the async raising effect by default; do not add `raise`.
- Async tests run in parallel by default. Avoid shared ports, files, environment variables, and global mutable state unless each test isolates its resources.
- Run with `moon test --target native` unless `moon.mod` sets `"preferred-target": "native"`. Use `moon test -v` when checking test names or async scheduling behavior.
- In `README.mbt.md` and docstrings, `mbt check` blocks may contain `async test` blocks; make sure the package imports `moonbitlang/async` for the relevant test mode.
