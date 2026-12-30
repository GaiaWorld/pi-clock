# pi-clock-manual

## 1. 目标、适用范围与支持条件

`pi-clock-manual` 提供一条进程（process）内共享的单调时间轴（monotonic timeline）。**刷新时采集真实时间，读取时复用最近发布的值。** 例如，一轮处理开始时刷新一次，随后几千次查询就可以共用这次观测。

第一次使用可从 [配置（configuration）](#setup) 和 [最小示例](#first-read) 开始。已有应用可直接查看 [时间运算](#arithmetic)、[并发刷新（concurrent refresh）](#concurrent)、[期限（deadline）](#deadline)、[异步刷新（async refresh）](#async-refresh)、[启动](#start)、[停止及重启](#stop) 或 [出错后的处理](#effects)。

| 使用场景 | 建议调用方式 | 谁决定下一次刷新 |
| --- | --- | --- |
| 游戏帧（game frame）、批处理（batch processing）或事件循环（event loop）各阶段需要共用一个时刻 | 每轮调用一次 `global::try_refresh()`，把 `published` 传给各阶段 | 负责本轮工作的应用代码 |
| 原生多线程（native multithreading）中许多读取者需要最近值 | 初始化后，各读取者直接调用 `global::try_now()` | 指定一个推进者或允许并发刷新（concurrent refresh） |
| 已有异步运行时（async runtime），希望结合自己的调度（scheduling）刷新 | 在既有任务中调用 `global::try_refresh_async().await` | 应用或运行时（runtime） |
| 没有现成的推进循环 | 启用 `auto-refresh` 并调用 `auto_refresh::try_start(None)` | 独占系统线程（dedicated OS thread），应用负责停止与等待退出（stop and join） |

若要测量两个调用之间的真实耗时，且中间可能无人刷新，请改用 `pi-clock-platform` 的真实单调来源（monotonic source）或适用的 `std::time::Instant`。若需要系统日期时间（wall-clock time），使用 `std::time::SystemTime`。本库（crate）不提供指定增量、回退、归零、替换已安装时钟或跨进程对时。

### 1.1 版本与平台（platform）

版本 `0.1.0`，Rust 2021，最低支持 Rust 版本（MSRV）为 `1.95`。需要标准库（standard library）及 `target_has_atomic = "64"`。不具备后者的目标会在编译时直接被拒绝，即使只想使用时间点（time point）运算也是如此。

| 编译目标（compilation target）及环境 | 真实单调取时的条件 | 休眠累计行为（suspend behavior） | `auto_refresh` |
| --- | --- | --- | --- |
| Windows x86_64 | Windows 10 或 Windows Server 2016 及以上，性能计数器（performance counter）可用 | `Includes` | 可选 |
| GNU Linux x86_64 | 内核（kernel）3.2 及以上，glibc 2.17 及以上，`CLOCK_MONOTONIC` 可用 | `Excludes` | 可选 |
| GNU Linux aarch64 | 内核（kernel）4.1 及以上，glibc 2.17 及以上，`CLOCK_MONOTONIC` 可用 | `Excludes` | 可选 |
| Android aarch64 | Android API 21 及以上，匹配的原生开发工具包（NDK），`CLOCK_MONOTONIC` 可用 | `Excludes` | 可选 |
| `wasm32-unknown-unknown` | `browser`、匹配的 `wasm-bindgen` 绑定（bindings）、可信的固定 JavaScript 域（JavaScript realm）与可调用的 `performance.now()` | `Unspecified` | 由应用或宿主（host）驱动 `global` |
| `wasm32-wasip1` | WASI 预览 1（WASI Preview 1）的 `clock_time_get` 支持单调取时 | `Unspecified` | 由应用或宿主（host）驱动 `global` |
| `wasm32-wasip2` | WASI 预览 2（WASI Preview 2）的 `wasi:clocks/monotonic-clock@0.2.12` 或经验证的兼容映射（compatible mapping） | `Unspecified` | 由应用或宿主（host）驱动 `global` |

Windows x86_64 与 GNU Linux x86_64 已实际运行过手动刷新（manual refresh）和自动刷新（automatic refresh）。表中最低系统版本、其他架构（architectures）、Android 与各 WebAssembly 宿主（WebAssembly hosts）仍需在实际部署环境验证。选择 `auto-refresh` 时，环境还要允许创建系统线程（OS thread）和使用内核等待（kernel wait）。

浏览器（browser）限单线程（single thread）、无共享内存（shared memory）、未启用 `atomics` 的 `wasm32` 配置。`target_has_atomic = "64"` 是 Rust 目标能力，`target_feature = "atomics"` 是另一项编译选项。不要为了前一个条件给浏览器（browser）启用后一个选项。缺失必要宿主导入（host imports）可能使程序在实例化（instantiation）时失败。

## 2. 使用前须了解的特性和术语

### 2.1 用一次处理过程理解读数

假设应用刚初始化，此后只有你负责刷新。为便于说明，表中使用整数毫秒。

| 操作 | 真实经过时间（elapsed time） | 调用者读到的缓存时间（cached time） |
| --- | --- | --- |
| 初始化成功 | 0 毫秒 | 0 毫秒 |
| 做了一些工作，只调用 `try_now()` | 7 毫秒 | 0 毫秒 |
| 调用 `try_refresh()`，采到 9 毫秒 | 9 毫秒 | 9 毫秒 |
| 继续工作，期间反复调用 `try_now()` | 12 毫秒 | 9 毫秒 |
| 再次调用 `try_refresh()`，采到 15 毫秒 | 15 毫秒 | 15 毫秒 |

手动刷新（manual refresh）让你决定**何时采样**。上表两次刷新分别增加了 9 和 6 毫秒，增量取决于真实观测。把刷新频率设为每毫秒一次，也不会保证每次恰好前进一毫秒。

### 2.2 读数可以怎样解释

- **全局手推时钟（global manually refreshed clock）** 由一个拥有者（owner）显式初始化（explicit initialization）。同一进程（process）内的所有使用者必须访问同一份实例（instance）。独立动态库（dynamic libraries）、多个包版本（package versions）或多个 WebAssembly 实例（WebAssembly instances）需统一转接到这个拥有者（owner）。
- **全局手推时间点（global manual time point）** 用 `GlobalManualInstant` 表达。成功安装者的首个有效样本（first valid sample）定义相对起点（relative origin）。从零开始，当前值不会回退。只比较同一拥有者（owner）同一进程生命周期（process lifetime）中的时间点（time points）。
- **单调时间（monotonic time）** 不随系统日期设置跳变，允许底层频率校正（frequency correction）。连续两次读数可以相同。纳秒表达范围与真实来源分辨率（source resolution）、准确度（accuracy）及刷新频率必须分开看。
- **系统休眠（system suspend）** 期间的经过时间，`Includes` 计入，`Excludes` 排除，`Unspecified` 取决于宿主（host）。应用线程休眠（thread sleep）与设备整体休眠是两回事。休眠后仍需刷新，读数才可能改变。
- **刷新结果（refresh outcome）** 记录本次采到什么、作决定时保留了什么，以及本次是否提高了缓存（cache）。另一个调用者可能在你收到结果之前就完成下一次刷新。

### 2.3 选好驱动责任

希望所有处理者看到同一时刻时，传递同一个已读出的值。要看各自查询时的最近值，再分别调用 `try_now()`。不要让唯一的推进者循环调用 `try_now()` 等时间前进。读数本身不负责等待、发出通知或同步业务数据。

## 3. 公开特性（feature）及组合

<a id="setup"></a>

### 3.1 只使用手动刷新（manual refresh）

在应用的 `Cargo.toml` 中添加以下依赖（dependencies）。`pi_result` 用于直接写出 `pi_result::Result` 和错误分类（error kind）。普通手动刷新（manual refresh）无需异步运行时（async runtime）。

```toml
[dependencies]
pi-clock-manual = "0.1"
pi_result = "0.2"
```

若应用目录和本地 `pi-clock` 目录相邻，可用 `pi-clock-manual = { path = "../pi-clock/crates/manual" }`。要按名称匹配 `SuspendBehavior`，再添加同一来源的 `pi-clock-core = "0.1"` 或 `pi-clock-core = { path = "../pi-clock/crates/core" }`。仅打印 `try_capabilities()?.suspend` 无需直接引入该包（package）。

### 3.2 添加自动刷新（automatic refresh）

仅使用固定原生配置（native configuration）的应用，最简单的方式是直接启用依赖特性（dependency feature）。

```toml
[dependencies]
pi-clock-manual = { version = "0.1", features = ["auto-refresh"] }
pi_result = "0.2"
```

若同一份程序还要支持纯手动模式，可改用下面的可切换配置。**第 4.7 至 4.9 节使用这一配置**，在原生应用中运行 `cargo run --features auto-refresh`。`#[cfg(feature = "auto-refresh")]` 检查的是当前应用自己的开关，因此这里明确向依赖（dependency）转发。若使用上一种固定配置，请只保留示例中启用自动刷新（automatic refresh）的分支，去掉该分支上的条件编译属性（conditional compilation attribute）。第 4.9 节末尾用于关闭开关的备用初始化也要一起删掉。

```toml
[features]
auto-refresh = ["pi-clock-manual/auto-refresh"]

[dependencies]
pi-clock-manual = "0.1"
pi_result = "0.2"
```

### 3.3 浏览器（browser）与组合规则

```toml
[dependencies]
pi-clock-manual = { version = "0.1", features = ["browser"] }
pi_result = "0.2"
```

| 选择 | 可调用的模块（modules） | 影响 |
| --- | --- | --- |
| 默认 `default = []`，或关闭默认项且不额外启用 | `global` | 提供同步和异步刷新（synchronous and asynchronous refresh）。原生目标（native targets）与 WASI 按环境选择来源 |
| `browser` | `global` | 转发 `pi-clock-platform/browser`，为合格的浏览器（browser）环境启用 `wasm-bindgen` 与 `js-sys`。不改变原生系统（native systems）的取时方式 |
| `auto-refresh` | `global`，Windows、Linux、Android 另有 `auto_refresh` | 上述三个系统会引入 `polling 3.11`、`arc-swap`（`>=1.9.5, <2`）、`atomic-take 1.1`、`oneshot 0.2`。启用后仍须显式启动 |
| 同时启用 `browser` 和 `auto-refresh` | 依然按目标导出 | 两项允许组合。WebAssembly 上没有 `auto_refresh`，在这些目标上导入它会编译失败 |

`browser` 关闭或浏览器（browser）条件不满足时，`wasm32-unknown-unknown` 上的真实来源准备可返回 `Unsupported`。WASI 无需 `browser`。外部宿主（host）应在每次希望更新时间时调用应用提供的入口，再由应用调用 `global::try_refresh()`。

## 4. 能力、类型（type）与接口（API）

每段示例可单独放到应用的 `src/main.rs`。涉及全局状态（global state）的例子每次都从新进程（fresh process）运行，不能把几个 `main` 的函数体（function bodies）直接拼在一起重复初始化。第 4.1 至 4.6 节默认用 `cargo run`。涉及原生多线程（native multithreading）的例子请在支持线程（threads）的环境运行。

<a id="first-read"></a>

### 4.1 初始化一次，读取多次

```rust
use pi_clock_manual::global::{self, GlobalManualInstant};

fn main() -> pi_result::Result<()> {
    // 在其他读取者启动前安装。成功后已经有一个可用的初值。
    global::try_init()?;
    let initial = global::try_now()?;
    assert_eq!(initial, GlobalManualInstant::ZERO);

    // 只读不会采样。此时没有其他刷新者，读数保持不变。
    assert_eq!(global::try_now()?, initial);

    // 每轮开始时刷新一次，本轮共用 published。
    let result = global::try_refresh()?;
    assert!(result.published >= initial);
    assert_eq!(global::try_now()?, result.published);
    println!("本轮从 {:?} 开始", result.published.duration_since_origin());
    Ok(())
}
```

| `pi_clock_manual::global` 的公开入口（public API） | 成功结果 | 何时调用 |
| --- | --- | --- |
| `try_init()` | `()` | 应用启动时。准备真实来源并取得起点，可能分配或短暂等待，不会创建维护线程（maintenance thread） |
| `try_now()` | `GlobalManualInstant` | 查询最近已发布值。普通成功读取耗费常数工作量，无系统取时、堆分配（heap allocation）、加锁、重试或队列扫描（queue scan） |
| `try_capabilities()` | `pi_clock_core::source::SourceCapabilities` | 查询已安装来源的固定行为。返回副本，不采样、不查询宿主（host） |
| `try_refresh()` | `RefreshOutcome` | 立即读取一次真实来源，计算从固定起点经过的时间，并尝试提高最近值 |
| `try_refresh_async().await` | `RefreshOutcome` | 在轮询（poll）时执行与同步入口相同的一次刷新 |

这些调用均通过 `pi_result::Result` 报告结果。成功读取保证返回本次调用期间成立过的缓存值（cached value）。无人刷新时，它可以任意久地保持不变。调用成本也没有固定纳秒上限。

### 4.2 在初始化前后处理错误

```rust
use pi_clock_manual::global;
use pi_result::ErrorKind;

fn main() -> pi_result::Result<()> {
    // 在尚未安装的独立进程（process）中，读取不会代替应用初始化。
    let early = global::try_now().unwrap_err();
    assert_eq!(early.current_context(), &ErrorKind::InvalidState);
    assert_eq!(global::try_capabilities().unwrap_err().current_context(),
               &ErrorKind::InvalidState);

    global::try_init()?;
    let before = global::try_now()?;
    let caps = global::try_capabilities()?;
    println!("系统休眠（system suspend）规则为 {:?}", caps.suspend);

    // 重复安装会被拒绝。已安装的时间轴（timeline）仍可使用。
    let duplicate = global::try_init().unwrap_err();
    assert_eq!(duplicate.current_context(), &ErrorKind::AlreadyExists);
    assert_eq!(global::try_now()?, before);
    Ok(())
}
```

安装成功前，读取、刷新和查询来源能力（source capabilities）都可能收到 `InvalidState`，不会等待另一方完成安装。若来源准备或首次采样失败，可在排除原因后显式重试。并发初始化（concurrent initialization）时只有一方能成功安装。另一方可能收到 `AlreadyExists` 或自己准备时的原始错误，不能据此撤销成功者的结果。

成功后没有关闭或重置入口。请让应用管理初始化，供下游使用的组件只读或按约定刷新。要测试尚未初始化的情况，请让每个相关场景在新的进程（process）中运行。

<a id="arithmetic"></a>

### 4.3 用标准时长（standard duration）构造和计算时间点（time points）

`GlobalManualInstant` 的表达范围为零到 `u64::MAX` 纳秒，约 584 年。可以复制、比较、排序和散列（hash）。以下运算都是纯值运算（value operations），无需先初始化，也不会推动实际读数。

```rust
use pi_clock_manual::global::GlobalManualInstant;
use pi_result::ErrorKind;
use std::time::Duration;

fn main() -> pi_result::Result<()> {
    // 显式把距离本时间轴（timeline）起点的时长解释为一个位置。
    let start = GlobalManualInstant::try_from_elapsed(Duration::from_millis(999))?;
    let step = Duration::from_millis(2);
    let end = start.try_add(step)?;
    assert_eq!(end.duration_since_origin(), Duration::from_millis(1001));
    assert_eq!(end.try_duration_since(start)?, step);
    assert_eq!(end.try_sub(step)?, start);

    // 上界本身有效，超过一纳秒或从零再减一纳秒都会被拒绝。
    let one = Duration::from_nanos(1);
    let max = GlobalManualInstant::MAX;
    assert_eq!(max.duration_since_origin(), Duration::from_nanos(u64::MAX));
    for error in [
        max.try_add(one).unwrap_err(),
        GlobalManualInstant::ZERO.try_sub(one).unwrap_err(),
        start.try_duration_since(end).unwrap_err(),
        GlobalManualInstant::try_from_elapsed(Duration::MAX).unwrap_err(),
    ] {
        assert_eq!(error.current_context(), &ErrorKind::InvalidInput);
    }
    Ok(())
}
```

| 常量（constant）或方法（method） | 结果与边界 |
| --- | --- |
| `ZERO`、`MAX` | 最小与最大可表示位置，包含两端 |
| `try_from_elapsed(duration)` | 受检构造（checked construction），超出范围返回 `InvalidInput` |
| `duration_since_origin()` | 无损返回距当前相对起点（relative origin）的 `std::time::Duration` |
| `try_add(duration)`、`try_sub(duration)` | 返回新位置，越过任一端点即报 `InvalidInput`，不回绕或静默截断 |
| `later.try_duration_since(earlier)` | 返回非负 `Duration`，相等为零，逆序返回 `InvalidInput` |

计算出未来时间点（time point）并不意味着时钟已经走到那里。`try_from_elapsed` 只绑定本时间轴（timeline）的相对距离，不会恢复另一个进程（process）的起点。没有与 `Instant`、`SystemTime` 或 Unix 时间戳（Unix timestamp）的直接等价转换。`Debug` 输出与内存布局（memory layout）都不能作为稳定通信编码（wire encoding）。

<a id="concurrent"></a>

### 4.4 看懂并发刷新（concurrent refresh）的结果

`RefreshOutcome` 是一次决定的描述值。假设缓存时间（cached time）为 10 毫秒，下面三行按顺序发生。最后一行是另一个刷新者较早采到、较晚才提交的观测。

| 本次采到的 `sampled` | 决定时的 `published` | `advanced` | 含义 |
| --- | --- | --- | --- |
| 12 毫秒 | 12 毫秒 | `true` | 本次严格提高了最近值 |
| 12 毫秒 | 12 毫秒 | `false` | 与已有值相等，正常成功 |
| 11 毫秒 | 12 毫秒 | `false` | 采样较早，保留已经发布的较大值 |

```rust
use pi_clock_manual::global::{self, RefreshOutcome};

fn check(result: RefreshOutcome) {
    // 对任意一个成功结果都成立，不要求每个刷新者都能提高读数。
    assert!(result.published >= result.sampled);
    if result.advanced {
        assert_eq!(result.published, result.sampled);
    }
}

fn main() -> pi_result::Result<()> {
    global::try_init()?;
    let before = global::try_now()?;
    let (left, right) = std::thread::scope(|scope| {
        // 两次刷新可以交错，先拿到返回值的一方未必先采样。
        let worker = scope.spawn(global::try_refresh);
        let local = global::try_refresh();
        (worker.join().expect("示例中的线程应正常退出"), local)
    });
    let (a, b) = (left?, right?);
    check(a);
    check(b);
    let after = global::try_now()?;
    assert!(after >= before);
    assert!(after >= a.published && after >= b.published);
    Ok(())
}
```

`sampled` 与 `published` 都是 `GlobalManualInstant`。`advanced` 是布尔值（boolean）。即使 `sampled == published`，本次也可能没有推进。三个字段（fields）仅描述这一次决定，复制或修改它们不会改变时钟。返回后再次读取可能已经更晚。

每次已初始化的刷新尝试采样一次。成功采样后按同一固定起点求差。若真实经过时间超过可表示范围，返回 `ResourceExhausted`。普通来源错误原样传递。本次失败不写入任何新值，其他并发刷新者仍可成功。刷新会产生取时和竞争成本，不承诺固定的完成时限。

<a id="deadline"></a>

### 4.5 用相对期限（relative deadline）计算剩余时间

```rust
use pi_clock_manual::global::{self, GlobalManualInstant};
use std::time::Duration;

fn remaining(deadline: GlobalManualInstant, now: GlobalManualInstant)
    -> pi_result::Result<Duration>
{
    // 业务把已到期统一解释为剩余零。只有尚未到期才计算正向差值。
    if now >= deadline {
        return Ok(Duration::ZERO);
    }
    deadline.try_duration_since(now)
}

fn main() -> pi_result::Result<()> {
    global::try_init()?;
    let start = global::try_refresh()?.published;
    let budget = Duration::from_millis(20);
    let deadline = start.try_add(budget)?;

    // 即使刷新一次越过期限（deadline），也能正确判定。
    assert_eq!(remaining(deadline, start)?, budget);
    assert_eq!(remaining(deadline, deadline)?, Duration::ZERO);
    let late = deadline.try_add(Duration::from_nanos(1))?;
    assert_eq!(remaining(deadline, late)?, Duration::ZERO);

    // 在下一次真实处理机会到来时刷新，避免只读等待。
    let now = global::try_refresh()?.published;
    println!("剩余时间为 {:?}", remaining(deadline, now)?);
    Ok(())
}
```

检查到期应使用 `>=`，只检查相等会漏掉已经越过的时刻。此处选择把过期解释为剩余零，是应用自己的规则。直接调用 `try_duration_since` 仍会拒绝逆序。

<a id="async-refresh"></a>

### 4.6 接入异步任务（async task）

```rust
use pi_clock_manual::global::{self, GlobalManualInstant};
use std::future::Future;
use std::pin::pin;
use std::task::{Context, Poll, Waker};

async fn on_tick() -> pi_result::Result<GlobalManualInstant> {
    // 应用已有的执行器（executor）可以直接调用 on_tick().await。
    Ok(global::try_refresh_async().await?.published)
}

fn main() -> pi_result::Result<()> {
    // 构造并丢弃未轮询的异步计算（Future），不会取时或安装时钟。
    drop(global::try_refresh_async());
    let mut task = pin!(on_tick());
    global::try_init()?;

    // 只为本例手动轮询一次。实际任务由已有的执行器（executor）轮询。
    let mut cx = Context::from_waker(Waker::noop());
    let Poll::Ready(result) = task.as_mut().poll(&mut cx) else {
        panic!("本例只执行一次真实刷新，应当同步完成");
    };
    assert_eq!(result?, global::try_now()?);
    Ok(())
}
```

创建 `try_refresh_async()` 返回的异步计算（Future）没有刷新副作用。首次轮询（first poll）时检查初始化情况并完整执行一次 `try_refresh()`，正常返回 `Poll::Ready`。它不主动让出执行权、不登记唤醒（wake-up）也没有中途异步取消点（async cancellation point）。取时可能耗时，实际成本与同步入口相同。已完成的异步计算（Future）不能再次轮询。

应用应把这一步放入**已有节奏**的任务中。只在无限循环里反复 `await` 本函数（function）可能持续占用执行器（executor）。若运行时（runtime）维护自己的定时队列（timer queue），要在合适的位置用 `published` 检查到期项，并由运行时（runtime）负责唤醒。同步刷新、异步刷新和自动刷新（automatic refresh）均不会替外部队列执行这一步。

<a id="start"></a>

### 4.7 启动自动刷新（automatic refresh）并回收

以下三节使用 3.2 的可切换配置。在 Windows、Linux 或 Android 上启用应用自己的 `auto-refresh`。关闭时，示例仍可执行 `global` 部分。`try_start` 与 `try_stop_and_join` 都可能阻塞，请在允许阻塞的线程（thread）调用。

```rust
use pi_clock_manual::global;

fn main() -> pi_result::Result<()> {
    global::try_init()?;
    let before = global::try_now()?;

    #[cfg(all(feature = "auto-refresh",
              any(target_os = "windows", target_os = "linux", target_os = "android")))]
    {
        use pi_clock_manual::auto_refresh;
        use std::time::Duration;

        // 传入 None 使用默认间隔。返回时线程曾经就绪，首次刷新可能还没发生。
        let actual = auto_refresh::try_start(None)?;
        std::thread::sleep(Duration::from_millis(3));
        let observed = global::try_now();

        // 读取失败也要先收回线程（thread），再处理两个结果。
        let joined = auto_refresh::try_stop_and_join();
        if let Err(error) = &joined {
            eprintln!("回收失败，完整报告（report）为 {error:?}");
        }
        let value = observed?;
        assert!(joined?); // 本例没有其他控制者。
        assert_eq!(actual, auto_refresh::DEFAULT_INTERVAL);
        assert!(value >= before); // 允许因调度延迟而仍未刷新。
    }

    // 有无自动刷新（automatic refresh），普通手动刷新（manual refresh）都可继续。
    assert!(global::try_refresh()?.published >= before);
    Ok(())
}
```

`try_start(interval: Option<Duration>)` 同步等待线程就绪（thread readiness），返回 `pi_result::Result<Duration>`。成功值表示选定的轮询间隔（polling interval），不保证该线程（thread）在调用者收到结果时仍在运行，也没有承诺第一轮已完成。

| 传入的值 | 选定的间隔 |
| --- | --- |
| `None`、`Some(Duration::ZERO)`、低于 100 微秒或高于 1 秒 | `DEFAULT_INTERVAL`，即 1 毫秒 |
| `Some(MIN_INTERVAL)` | 100 微秒，包含下端点 |
| `Some(Duration::from_millis(5))` | 5 毫秒 |
| `Some(MAX_INTERVAL)` | 1 秒，包含上端点 |

采用固定延迟（fixed delay）。先等待完整间隔，醒来后刷新一次，完成后再等待下一整段。迟到不会连续补跑多次。等待期间通过 `polling::Poller` 让出处理器（CPU），不持续空转。中断（interruption）或伪唤醒（spurious wakeup）不会被当作一次正常到期。

Windows 上小于 1 毫秒的正等待时长会向上取整到 1 毫秒，`try_start(Some(MIN_INTERVAL))` 仍返回 100 微秒。实际间隔还包括取时工作、系统调度和可能的延迟。请勿把选定间隔当作最大过时量或硬实时（hard real-time）承诺。

<a id="stop"></a>

### 4.8 查询状态、请求停止、确认退出后重启

| 控制入口（control API） | 返回与责任 |
| --- | --- |
| `status() -> AutoRefreshStatus` | 返回一次状态快照（status snapshot），不安装时钟、不采样、不取走退出结果 |
| `try_request_stop() -> pi_result::Result<bool>` | 首次提交停止请求（stop request）成功返回 `true`。未启动、重复请求或已在回收时可返回 `false`。不等待线程退出 |
| `try_stop_and_join() -> pi_result::Result<bool>` | 可直接停止并等待，取得唯一回收资格。实际成功回收返回 `true`，没有需要回收的运行返回 `false`。线程或通知错误通过 `Err` 交付 |

```rust
use pi_clock_manual::global;

fn main() -> pi_result::Result<()> {
    global::try_init()?;
    let first = global::try_now()?;

    #[cfg(all(feature = "auto-refresh",
              any(target_os = "windows", target_os = "linux", target_os = "android")))]
    {
        use pi_clock_manual::auto_refresh::{self, AutoRefreshPhase};
        use std::time::Duration;

        // 本例独占控制权。99 微秒小于下限，改用默认值。
        let selected = auto_refresh::try_start(Some(Duration::from_micros(99)))?;
        let snapshot = auto_refresh::status();
        let requested = auto_refresh::try_request_stop();

        // 即使通知出错，仍调用回收入口。分别保留请求与回收结果。
        let collected = auto_refresh::try_stop_and_join();
        if let Err(error) = &requested {
            eprintln!("停止请求（stop request）返回错误 {error:?}");
        }
        assert!(collected?);
        assert!(requested?);
        assert_eq!(selected, auto_refresh::DEFAULT_INTERVAL);
        assert_eq!(snapshot.interval, Some(selected));
        assert_eq!(auto_refresh::status().phase, AutoRefreshPhase::Stopped);
        assert_eq!(auto_refresh::status().interval, None);
        assert!(!auto_refresh::try_stop_and_join()?);

        // 回收完成后换一个间隔重启，无需再次初始化。
        let restart = auto_refresh::try_start(Some(auto_refresh::MAX_INTERVAL))?;
        assert!(auto_refresh::try_stop_and_join()?);
        assert_eq!(restart, auto_refresh::MAX_INTERVAL);
    }

    assert!(global::try_now()? >= first);
    Ok(())
}
```

`AutoRefreshStatus` 包含 `phase: AutoRefreshPhase` 和 `interval: Option<Duration>`。仅 `Stopped` 的 `interval` 为 `None`。其它阶段给出本次运行选定的间隔。快照（snapshot）只保证在本次查询期间成立过，接下来的控制调用仍要检查自己的返回值。

| `AutoRefreshPhase` | 当前观察到什么 | 调用者如何处理 |
| --- | --- | --- |
| `Stopped` | 没有待回收的自动刷新（automatic refresh） | 确认 `global` 已初始化后可以尝试启动 |
| `Starting` | 正在准备和等待就绪 | 让启动者完成。请求停止或回收可收到 `Busy` |
| `Running` | 已就绪且尚未观察到停止请求（stop request） | 可以读取、手动刷新或请求停止 |
| `StopRequested` | 已收到停止请求（stop request） | 已进入的一轮可能完成，仍要等待退出 |
| `Finished` | 工作主体已经结束或结果待领取 | 仍须回收。不能据此认定线程局部资源（thread-local resources）已经析构完毕 |
| `Joining` | 另一调用者正在回收 | 等原调用者交付结果，并发回收会收到 `Busy` |
| `ExitUnconfirmed` | 无法确认工作线程（worker thread）已经退出 | 保留诊断，禁止强制复位或重启。仍可单独使用 `global` |

启动前必须完成 `global::try_init()`。同一时刻只允许一次未回收的运行。哪怕工作主体已经停止，直接再次启动仍会收到 `AlreadyExists`。正常回收后可以重启，已保存的全局手推时间点（global manual time points）依然有效。

<a id="effects"></a>

### 4.9 处理失败时确认已发生的控制效果（control effects）

`try_start`、`try_request_stop` 和 `try_stop_and_join` 返回的错误报告（error report）附带 `ControlEffects`。使用 `downcast_ref::<ControlEffects>()` 查询，使用 `current_context()` 读取错误分类（error kind）。下例演示尚未初始化时启动，以及已启动时重复请求启动。两个错误都不应替另一次运行发出停止请求（stop request）。

```rust
use pi_clock_manual::global;

fn main() -> pi_result::Result<()> {
    #[cfg(all(feature = "auto-refresh",
              any(target_os = "windows", target_os = "linux", target_os = "android")))]
    {
        use pi_clock_manual::auto_refresh::{self, ControlEffects};
        use pi_result::ErrorKind;

        // 先核实错误没有隐式安装时钟，也没有替别人操作线程（thread）。
        let early = auto_refresh::try_start(None).unwrap_err();
        assert_eq!(early.current_context(), &ErrorKind::InvalidState);
        let none = ControlEffects { stop_requested: false, worker_joined: false };
        assert_eq!(early.downcast_ref::<ControlEffects>(), Some(&none));

        global::try_init()?;
        auto_refresh::try_start(Some(auto_refresh::MIN_INTERVAL))?;
        let second = auto_refresh::try_start(None);

        // 由原启动者回收，重复启动的调用者不拥有新的线程（thread）。
        let result = auto_refresh::try_stop_and_join();
        if let Err(error) = &result {
            if let Some(effects) = error.downcast_ref::<ControlEffects>() {
                eprintln!("已请求停止 {}，已确认退出 {}",
                          effects.stop_requested, effects.worker_joined);
            }
        }
        assert!(result?);
        let duplicate = second.unwrap_err();
        assert_eq!(duplicate.current_context(), &ErrorKind::AlreadyExists);
        assert_eq!(duplicate.downcast_ref::<ControlEffects>(), Some(&none));
    }

    // 在全新进程（fresh process）里，关闭开关时以上代码没有运行。
    #[cfg(not(all(feature = "auto-refresh",
                  any(target_os = "windows", target_os = "linux", target_os = "android"))))]
    global::try_init()?;

    let _current = global::try_now()?;
    Ok(())
}
```

| 报告中的字段（field） | 可以确认的事实 | 不能据此断定的事 |
| --- | --- | --- |
| `stop_requested == true` | 本次涉及的运行已有停止请求（stop request），即使通知发生错误 | 线程（thread）已退出，或最后一轮未再写入 |
| `worker_joined == true` | 该次运行的退出已经确认，即使最终交付的是错误 | 线程（thread）工作成功，或当前仍然没有别的运行 |
| 两者都是 `false` | 本次没有确认这些控制效果（control effects） | 系统中不存在其他活动，或可以跳过后续回收 |

处理异常时按实际发生的步骤决定下一步。

1. **启动失败。** `InvalidState` 先检查是否已初始化，`AlreadyExists` 交回原控制者。创建资源或等待就绪失败时查看原始原因，`Cancelled` 可表示就绪交接中断。确认可重新启动后再试。
2. **通知失败。** 已提交的停止请求（stop request）仍有效。单独请求的调用者应保留该错误，仍由负责回收的一方调用 `try_stop_and_join()`。在同一次停止与等待退出（stop and join）中，即使通知失败也继续回收，并保留同时发生的错误。线程（thread）本身的错误优先，诊断时请查看完整报告（report）。
3. **等待或刷新失败。** 非中断类等待错误、真实来源错误或计算等待期限（deadline）超界会结束该轮运行，保留最近有效读数。在回收时取回完整报告（report），修正原因后显式重启。可继续尝试手动刷新（manual refresh），其成功仍取决于来源是否可用。
4. **回收返回错误。** `Busy` 表示启动或回收正在进行。工作线程（worker thread）不能等待自身，遇到这种调用返回 `InvalidState`。若工作线程（worker thread）发生可捕获的恐慌（panic），回收可以返回 `Internal` 且 `worker_joined == true`。此时结果已经交付，无需为同一次运行重复回收。
5. **退出未确认（exit unconfirmed）。** 若状态为 `ExitUnconfirmed`，回收可返回 `Corrupted`。保存首次取得的完整诊断，停止自动重启。不得通过另起线程或更换时钟绕过限制。进程中止（process abort）和宿主陷阱（host trap）不保证能交付普通错误。

### 4.10 选择故障处理入口

| 看到的情况 | 先看哪一项 | 建议行动 |
| --- | --- | --- |
| 启动后一直读到零 | `try_init()` 的结果、是否实际调用了刷新、`status()` 是否为 `Finished` | 第一次等候尚未结束时零是合法读数。若需要立即取时，主动刷新一次 |
| 不同线程（threads）的连续结果不完全一致 | `RefreshOutcome::published` 与各次查询时机 | 要求一致时传递同一个值，避免分头查询 |
| `Unsupported` 或 `Dependency` | 编译目标（compilation target）、`browser`、宿主（host）能力及错误报告（error report） | 纠正真实来源条件再尝试，避免用猜测的增量代替采样 |
| `InvalidInput` 或 `ResourceExhausted` | 纯值运算（value operation）是否越界，或真实时间是否已超出可用范围 | 检查顺序、单位和起点。无法表示的结果应报告给上层，不能回绕 |
| 停止后无法再次启动 | `status().phase` 和上次回收的 `ControlEffects` | 请求停止后还要确认退出。仅在上一轮已经回收且没有新运行时尝试启动 |

应用关闭时先协调各刷新者，再由唯一控制者完成停止与等待退出（stop and join）。缓存（cache）本身随拥有者（owner）的进程生命周期（process lifetime）保留，不需要也没有全局重置操作。
