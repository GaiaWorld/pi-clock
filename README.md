# pi-clock

## 1. 目标、适用范围与支持条件

一轮处理有一万个任务，怎样让它们看到同一个时间？在开始时刷新一次，把得到的时间点（time point）交给所有任务。若要测出这一轮到底花了多久，分别在开始和结束时向平台（platform）采样。`pi-clock` 让这两种用法可以在同一个程序里并存。

先看 [选库表](#choose)，也可以直接试 [共享读数](#shared)、[测量耗时](#measure)、[检查是否到期](#due) 或 [定期刷新](#periodic)。

<a id="choose"></a>

### 1.1 按需要选择库（crate）

这是一个 Rust 工作区（workspace）。根目录没有名为 `pi-clock` 的可导入库（crate）。应用按需引入下表中的包（package），代码中把名称里的 `-` 写成 `_`。

| 你的目标 | 选择 | 开始使用 |
| --- | --- | --- |
| 在多个组件间传递标准时长（standard duration），或定义可替换的单调来源（monotonic source） | [`pi-clock-core`](crates/core/README.md) | `std_time` 提供标准类型（standard types），`source::MonotonicSource` 规定怎样采样和求差 |
| 测量一次请求、计算或一轮处理的实际耗时 | [`pi-clock-platform`](crates/platform/README.md) 和 `pi-clock-core` | `PlatformMonotonicSource::try_prepare()` 后，调用两次 `try_sample()` 和一次 `try_elapsed()` |
| 频繁查询同一个进程（process）内最近发布的时间 | [`pi-clock-manual`](crates/manual/README.md) | 应用调用一次 `global::try_init()`，负责推进的一方调用 `try_refresh()`，其余地方调用 `try_now()` |
| 由应用现有的异步任务（async task）决定刷新时机 | `pi-clock-manual` | 在既有循环中调用 `global::try_refresh_async().await` |
| 没有现成的推进循环，希望定期刷新 | `pi-clock-manual` 加 `auto-refresh` | 显式启动独占系统线程（dedicated OS thread），结束时停止与等待退出（stop and join） |

**选择的关键是读数可以有多旧。** 每次都要重新观测，请选择 `pi-clock-platform`。能接受最近一次刷新的结果，请选择 `pi-clock-manual`。需要日历上的日期时可以直接使用 `std_time::SystemTime`。这里的相对时间没有日历起点，不能直接用作跨机器的时间戳（timestamp）。

### 1.2 环境与平台（platform）

三个成员库（member crates）均为 `0.1.0`，使用 Rust 2021，最低支持 Rust 版本（MSRV）为 `1.95`，需要标准库（standard library）。`pi-clock-core` 本身没有特定系统取时要求。`pi-clock-manual` 还要求编译目标（compilation target）具备 `target_has_atomic = "64"`。

| 目标环境（target environment） | 真实取时的使用条件 | 系统休眠（system suspend）计入经过时间吗 | 谁能定期刷新 |
| --- | --- | --- | --- |
| Windows x86_64 | Windows 10 或 Windows Server 2016 及以上 | 计入 | 应用或 `auto-refresh` |
| GNU Linux x86_64 | 内核（kernel）3.2 及以上，glibc 2.17 及以上 | 不计入 | 应用或 `auto-refresh` |
| GNU Linux aarch64 | 内核（kernel）4.1 及以上，glibc 2.17 及以上 | 不计入 | 应用或 `auto-refresh` |
| Android aarch64 | Android API 21 及以上 | 不计入 | 应用或 `auto-refresh` |
| 浏览器（browser）`wasm32-unknown-unknown` | `browser`，可信的固定 JavaScript 域（JavaScript realm），单线程（single thread），无共享内存（shared memory），关闭 `atomics`，可调用 `performance.now()` | 由宿主（host）决定 | 应用或宿主（host） |
| WASI 预览 1（WASI Preview 1）`wasm32-wasip1` | 宿主（host）提供 `clock_time_get` 的单调取时能力 | 由宿主（host）决定 | 应用或宿主（host） |
| WASI 预览 2（WASI Preview 2）`wasm32-wasip2` | `wasi:clocks/monotonic-clock@0.2.12` 或经验证的兼容映射（compatible mapping） | 由宿主（host）决定 | 应用或宿主（host） |

Windows x86_64 和 GNU Linux x86_64 已有实际运行验证。表中的最低系统版本、其他架构（architectures）、Android 和各 WebAssembly 宿主（WebAssembly hosts）仍须在实际部署环境验证。为对应工具链（toolchain）安装目标标准库（target standard library），浏览器（browser）另需匹配的 `wasm-bindgen` 绑定（bindings）。目标可编译与宿主（host）具备取时能力要分别核实。

## 2. 使用前须了解的特性和术语

### 2.1 三种问题对应三种读数

| 想回答的问题 | 使用的值 | 怎样解释 |
| --- | --- | --- |
| 现在是哪一天、几点 | 系统日期时间（wall-clock time）`SystemTime` | 可能随系统设置向前或向后跳变 |
| 从开始到结束过了多久 | 单调来源（monotonic source）的两个不透明样本（opaque samples） | 同一计量基准（measurement basis）上的差得到非负 `Duration`，连续观测可相等 |
| 上次刷新到哪里了 | 全局手推时间点（global manual time point）`GlobalManualInstant` | 从成功初始化时的首个有效样本（first valid sample）起算，初值为零，只在采用更大读数时前进 |

- **手动刷新（manual refresh）** 由调用者选择何时采样。隔了约 20 毫秒才刷新，推进量取决于真实经过时间，调用者不能传入“增加 20 毫秒”。
- **缓存时间（cached time）** 在无人刷新时保持原值。仅反复调用 `try_now()` 等待期限（deadline）会让唯一能推进它的任务陷入空转。
- **休眠累计行为（suspend behavior）** 描述设备整体休眠期间怎样计时。程序暂时没有获得执行机会、线程休眠（thread sleep）和设备休眠是不同情况。
- **分辨率（resolution）与准确度（accuracy）** 都不能由纳秒单位推出。以纳秒表达的差值可以是零。底层系统仍可进行频率校正（frequency correction）。

### 2.2 谁负责时间轴（timeline）

进程（process）内由一个拥有者（owner）初始化并管理全局手推时钟（global manually refreshed clock）。各模块通过同一份 `pi-clock-manual` 访问它。独立动态库（dynamic libraries）、多个版本或多个 WebAssembly 实例（WebAssembly instances）各自保留的值可能完全不同，应让它们统一访问同一拥有者（owner）。

每个读取者都能得到一次查询期间成立过的值。若一批任务必须看到**完全相同**的时间，请传递同一个已读出的值。让每个任务分别查询，期间可能恰好发生刷新。

## 3. 公开特性（feature）及组合

### 3.1 在应用中添加依赖（dependencies）

只使用全局手推时钟（global manually refreshed clock）时，在应用的 `Cargo.toml` 里加入下面两行依赖（dependencies）。示例显式使用 `pi_result::Result`，因此直接声明 `pi_result`。

```toml
[dependencies]
pi-clock-manual = "0.1"
pi_result = "0.2"
```

若要运行下面**全部**原生示例（native examples），改用这一组。`pi-clock-core` 提供 `MonotonicSource`，要调用它提供的方法（methods）需把它引入作用域（scope）。

```toml
[dependencies]
pi-clock-core = "0.1"
pi-clock-platform = "0.1"
pi-clock-manual = { version = "0.1", features = ["auto-refresh"] }
pi_result = "0.2"
```

从本地源码（source code）接入时，若应用目录与 `pi-clock` 目录相邻，可将上面三个包（packages）改成下面的路径依赖（path dependencies）。混用多份来源可能得到互不兼容的类型（types）或彼此独立的全局时钟（global clocks）。

```toml
[dependencies]
pi-clock-core = { path = "../pi-clock/crates/core" }
pi-clock-platform = { path = "../pi-clock/crates/platform" }
pi-clock-manual = { path = "../pi-clock/crates/manual", features = ["auto-refresh"] }
pi_result = "0.2"
```

### 3.2 每个开关改变什么

| 库（crate） | 默认配置（default configuration） | 可选特性（optional features）与组合 |
| --- | --- | --- |
| `pi-clock-core` | 直接提供 `source` 与 `std_time` | 没有可选项 |
| `pi-clock-platform` | `default = []`，在支持的原生系统（native systems）和 WASI 上按目标取时 | `browser` 在适用的 `wasm32` 目标引入 `wasm-bindgen` 和 `js-sys` |
| `pi-clock-manual` | `default = []`，提供 `global` | `browser` 转发到 `pi-clock-platform/browser`。`auto-refresh` 仅在 Windows、Linux、Android 导出 `auto_refresh`，引入 `polling`、`arc-swap`、`atomic-take` 和 `oneshot` |

两项开关可以同时启用。启用 `auto-refresh` 只提供控制入口，仍须调用 `try_start`。在 WebAssembly 上不能导入 `auto_refresh`。浏览器（browser）只需使用手推能力时，可写成下面这样。

```toml
[dependencies]
pi-clock-manual = { version = "0.1", features = ["browser"] }
pi_result = "0.2"
```

WASI 使用默认配置（default configuration）。在没有合格来源（qualified source）的配置中，准备或初始化可能返回 `Unsupported`。缺失宿主导入（host imports）可能在实例化（instantiation）时就失败。

## 4. 能力、类型（type）与接口（API）

下列程序分别作为应用的 `src/main.rs`，在满足条件的原生环境（native environment）运行 `cargo run`。每次从新的进程（process）开始。示例用 `?` 保留原始错误报告（error report），用断言（assertions）说明可以依赖的结果。

<a id="shared"></a>

### 4.1 一轮工作共享一个读数

```rust
use pi_clock_manual::global::{self, GlobalManualInstant};

fn main() -> pi_result::Result<()> {
    // 应用启动时只做一次。此例还没有其他刷新者。
    global::try_init()?;
    assert_eq!(global::try_now()?, GlobalManualInstant::ZERO);

    // 由这一轮的负责人刷新一次，直接使用本次发布的时间点（time point）。
    let frame = global::try_refresh()?.published;
    for id in 1..=3 {
        // 把同一个值交给每个任务，避免在任务之间重新读取。
        println!("任务 {id} 的起始时间为 {:?}", frame.duration_since_origin());
    }

    // 没有其他刷新者，处理三个任务本身不会改动读数。
    assert_eq!(global::try_now()?, frame);
    Ok(())
}
```

成功的 `try_now()` 不取系统时间、不分配、不加锁。若只想看最近值，可直接在各模块调用它。`try_refresh()` 要访问真实来源（real source），并返回 `RefreshOutcome`。其中 `sampled` 是本次采到的相对时间，`published` 是本次决定时采用或保留的值，`advanced` 表示本次是否严格提高了读数。相等或迟到也可成功。

<a id="measure"></a>

### 4.2 直接测量耗时，顺便检查休眠规则

```rust
use pi_clock_core::source::MonotonicSource;
use pi_clock_core::std_time::Duration;
use pi_clock_platform::monotonic::PlatformMonotonicSource;

fn main() -> pi_result::Result<()> {
    // 先准备好单调来源（monotonic source），后续可重复使用。
    let source = PlatformMonotonicSource::try_prepare()?;
    println!("系统休眠（system suspend）规则为 {:?}", source.capabilities().suspend);

    let start = source.try_sample()?;
    let total: u64 = (1..=100).sum();
    let end = source.try_sample()?;

    // 先传较早的样本（sample）。这里不要求测量结果严格大于零。
    let elapsed = source.try_elapsed(&start, &end)?;
    assert_eq!(source.try_elapsed(&start, &start)?, Duration::ZERO);
    assert_eq!(total, 5050);
    println!("本次耗时 {elapsed:?}");
    Ok(())
}
```

`try_elapsed` 返回的就是 `std::time::Duration`。它描述两个观测之间的时间，不能直接告诉你全局手推时钟（global manually refreshed clock）已经运行多久。只有明确共享起点，才可以把相对时长解释为同一个时间点（time point）。

<a id="due"></a>

### 4.3 在异步循环（async loop）中检查期限（deadline）

```rust
use pi_clock_manual::global::{self, GlobalManualInstant};
use std::future::Future;
use std::pin::pin;
use std::task::{Context, Poll, Waker};
use std::time::Duration;

async fn due(deadline: GlobalManualInstant) -> pi_result::Result<bool> {
    // 在已有任务里可以直接等待这次刷新，随后检查是否已到期。
    let now = global::try_refresh_async().await?.published;
    Ok(now >= deadline)
}

fn main() -> pi_result::Result<()> {
    global::try_init()?;
    let deadline = global::try_now()?.try_add(Duration::from_millis(10))?;

    // 独立演示首次轮询（first poll）。实际应用通常由执行器（executor）完成。
    let mut check = pin!(due(deadline));
    let mut cx = Context::from_waker(Waker::noop());
    let Poll::Ready(result) = check.as_mut().poll(&mut cx) else {
        panic!("本例只等待一次同步完成的刷新");
    };
    let expired = result?;
    assert_eq!(expired, global::try_now()? >= deadline);
    Ok(())
}
```

`try_refresh_async()` 在首次轮询（first poll）中执行真实刷新，不会自行等待 10 毫秒。外部运行时（runtime）仍负责安排下一轮、管理定时队列（timer queue）和唤醒任务。若某次刷新跨过了期限（deadline），用 `>=` 仍能发现到期。

<a id="periodic"></a>

### 4.4 交给自动刷新（automatic refresh）并安全收尾

需启用 `pi-clock-manual/auto-refresh`，运行于支持的 Windows、Linux 或 Android 环境。

```rust
use pi_clock_manual::{auto_refresh, global};

fn main() -> pi_result::Result<()> {
    global::try_init()?;
    let interval = auto_refresh::try_start(None)?;

    // 先保存工作结果。即使读取失败，也要执行停止与等待退出（stop and join）。
    let reading = global::try_now();
    let joined = auto_refresh::try_stop_and_join();
    if let Err(error) = &joined {
        eprintln!("回收报告（error report）为 {error:?}");
    }
    let now = reading?;
    assert!(joined?); // 本例只有这一个控制者。
    assert_eq!(interval, auto_refresh::DEFAULT_INTERVAL);
    println!("读取到的相对时长为 {:?}", now.duration_since_origin());

    // 结束自动刷新（automatic refresh）后，仍能在同一条时间轴（timeline）上手动刷新。
    assert!(global::try_refresh()?.published >= now);
    Ok(())
}
```

`try_start(None)` 默认等待 1 毫秒。传入 `Some(Duration)` 时，100 微秒至 1 秒含两端均有效，超界采用默认值。第一轮先等，再刷新。刷新结束后再等一整段，晚醒只刷新一次。Windows 上不足 1 毫秒的正等待时长会向上取整到 1 毫秒。实际间隔还受执行和调度影响。

只需要发出停止请求（stop request）时调用 `try_request_stop()`。负责回收的一方仍须调用 `try_stop_and_join()`。启动与回收可能阻塞，请放在允许阻塞的上下文（context）。包括并发控制（concurrent control）、错误后的重启条件在内的完整示例见 [`pi-clock-manual` 使用说明](crates/manual/README.md)。

### 4.5 发现异常时先检查什么

| 现象或错误分类（error kind） | 首先检查 | 建议处理 |
| --- | --- | --- |
| `InvalidState` | 是否已成功调用 `global::try_init()` | 在应用启动阶段完成一次初始化，再放行读取者 |
| `AlreadyExists` | 是否重复初始化或上一轮自动刷新（automatic refresh）尚未回收 | 保留原时间轴（timeline），由原控制者完成回收 |
| `Unsupported`、`Dependency` | 目标配置、宿主（host）能力和错误报告（error report）中的原因 | 修正环境后显式重试，保留最后一次有效读数 |
| `InvalidInput` | 样本（samples）顺序、计量基准（measurement basis）、时间点（time point）范围 | 核实两个值能否比较，先判定是否已到期，再求剩余时长 |
| `ResourceExhausted` | 真实经过时间能否表示为 `u64` 纳秒，或能否构造等待期限（deadline） | 记录完整报告（report），避免无间隔地重复请求 |
| 刷新成功但时间相同 | 来源分辨率（source resolution）或并发刷新（concurrent refresh） | 查看 `advanced` 与 `published`，允许相等 |
| 自动刷新（automatic refresh）停止前进 | `auto_refresh::status()` 和控制者状态 | 取回退出结果，核对 `ControlEffects` 后决定能否重启 |

`pi_result::ErrorKind` 用于选择处理分支。使用 `error.current_context()` 读取当前分类，传播时保留原始报告（report）。标准库（standard library）原有时间方法的返回类型（return types）和失败条件保持不变。
