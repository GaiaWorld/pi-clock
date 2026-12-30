# pi-clock-platform

## 1. 目标、适用范围与支持条件

需要知道一次请求从开始到结束实际花了多久，可以在两端各采样一次，把两个值交给 `pi-clock-platform` 求差。遇到系统或宿主（host）取时失败时，调用者可以通过 `pi_result` 得知原因。

直接查看 [最小示例](#first-sample)、[选择休眠规则](#suspend)、[多次测量共用起点或终点](#shared-samples)、[原生线程（native threads）](#thread)、[排查取时错误](#errors) 或 [验证宿主（host）](#host)。

本库（crate）负责真实单调取时（monotonic sampling）。应用选择何时采样、哪一次作为起点，以及怎样使用结果。同一个已准备的来源（source）可以同时为多项测量服务。若许多读取者只想反复查看最近一次发布的时间，请使用 `pi-clock-manual`。需要日历日期时请使用 `std::time::SystemTime`。

版本 `0.1.0`，Rust 2021，最低支持 Rust 版本（MSRV）为 `1.95`，需要相应目标的标准库（standard library）。本库（crate）不要求特定异步运行时（async runtime），也不会创建后台线程（background thread）。

### 1.1 选择部署环境

| 平台（platform）和支持配置（support profile） | 真实取时条件 | `capabilities().suspend` |
| --- | --- | --- |
| Windows x86_64，Windows 10 或 Windows Server 2016 及以上 | 系统提供 `QueryPerformanceCounter` 与有效的 `QueryPerformanceFrequency` | `Includes` |
| GNU Linux x86_64，内核（kernel）3.2 及以上，glibc 2.17 及以上 | 可读取 `CLOCK_MONOTONIC` | `Excludes` |
| GNU Linux aarch64，内核（kernel）4.1 及以上，glibc 2.17 及以上 | 可读取 `CLOCK_MONOTONIC` | `Excludes` |
| Android aarch64，Android API 21 及以上 | 可读取 `CLOCK_MONOTONIC`，构建应用需匹配的 Android 原生开发工具包（NDK） | `Excludes` |
| `wasm32-wasip1`，WASI 预览 1（WASI Preview 1） | 宿主（host）提供 `clock_time_get`，支持单调时钟（monotonic clock） | `Unspecified` |
| `wasm32-wasip2`，WASI 预览 2（WASI Preview 2） | 提供 `wasi:clocks/monotonic-clock@0.2.12` 或经验证的兼容映射（compatible mapping） | `Unspecified` |
| `wasm32-unknown-unknown`，浏览器（browser） | `browser`、匹配的 `wasm-bindgen` 绑定（bindings）、可信且固定的 JavaScript 域（JavaScript realm）及可调用的 `performance.now()` | `Unspecified` |

Windows x86_64、GNU Linux x86_64 有真实运行验证。表中的最低系统版本、其他架构（architectures）、Android 和各 WebAssembly 宿主（WebAssembly hosts）仍需在相应环境验证。其他目标若缺少合格实现，准备会返回 `Unsupported`。仅凭操作系统名称或成功编译，不能推断运行条件全部满足。

### 1.2 浏览器（browser）和 WASI 的额外条件

- 浏览器（browser）限定在单线程（single thread）、无共享内存（shared memory）、未启用 `atomics` 的 `wasm32` 配置中。所有调用必须留在同一个 JavaScript 域（JavaScript realm）。不能把页面和工作线程（worker）各自的计数直接相减。
- 初次成功准备后，使用同一 `Performance` 对象及其 `now` 函数（function）。应用应在准备前完成宿主（host）装配。之后替换全局属性不会让已准备的来源（source）改用新对象。
- WASI 使用宿主（host）提供的单调计数。缺失必要导入（imports）可能让模块（module）或组件（component）无法实例化（instantiate）。宿主陷阱（host trap）和进程中止（process abort）无法靠检查 `Result` 恢复。

## 2. 使用前须了解的特性和术语

| 名称 | 在本库（crate）中怎样使用 |
| --- | --- |
| 单调来源（monotonic source） | 提供真实观测，调整系统日期不会令其相应跳变。底层频率校正（frequency correction）仍可能影响经过时间 |
| 计量基准（measurement basis） | 规定怎样解释并比较两个读数。在同一部署作用域（deployment scope）成功准备后固定 |
| 来源句柄（source handle） | `PlatformMonotonicSource`，让调用者访问该计量基准（measurement basis）。复制它不会重新计时 |
| 不透明样本（opaque sample） | `PlatformMonotonicSample`，由 `try_sample()` 实际取得，保存后可用于多次求差 |
| 来源间隔（source elapsed duration） | `try_elapsed(&earlier, &later)` 成功返回的非负 `Duration` |
| 来源能力（source capabilities） | `SourceCapabilities`，当前通过 `suspend` 描述休眠累计行为（suspend behavior） |

### 2.1 决定用哪一个起点

例子中请求甲先到，请求乙晚到。两者可共用同一个来源句柄（source handle），分别保留自己的开始样本（start sample）。两者也可共用同一个结束样本（end sample）。准备成功的瞬间不会被自动指定为任何请求的起点。

同一个进程（process）中的同一份本库，或同一受支持的 WebAssembly 实例（WebAssembly instance）内，重复准备和复制得到的句柄（handles）共享已固定的计量基准（measurement basis）。**只在这个范围内交换样本（samples）。** 独立链接的库副本、系统重启前后、不同机器或不同 WebAssembly 实例（WebAssembly instances）之间没有这样的保证。

### 2.2 先确定设备休眠后希望看到什么

`SuspendBehavior::Includes` 表示计入系统休眠（system suspend），`Excludes` 表示排除，`Unspecified` 表示行为取决于宿主（host）或缺少统一保证。线程休眠（thread sleep）不会自动等同于设备休眠。

例如，任务执行期间设备休眠了十分钟，同样一段业务在上述两种明确规则下可能相差十分钟。若业务需要统一规则，先检查 `capabilities()`，明确处理未知情况。仅凭两次观测无法补出被排除的休眠时长（suspend duration）。

## 3. 公开特性（feature）及组合

### 3.1 原生系统（native systems）或 WASI

应用的 `Cargo.toml` 可使用以下配置。`try_prepare()` 是 `PlatformMonotonicSource` 自带的方法（inherent method），另外三个方法（methods）来自 `pi-clock-core` 的 `MonotonicSource`。示例直接使用该特征（trait）和 `pi_result`，因此把两者也列在依赖（dependencies）中。

```toml
[dependencies]
pi-clock-core = "0.1"
pi-clock-platform = "0.1"
pi_result = "0.2"
```

若本地应用与 `pi-clock` 目录相邻，可把两个时钟包（clock packages）同时改为路径依赖（path dependencies）。从不同来源各引入一份 `pi-clock-core`，可能导致名称相同的特征（traits）无法匹配。

```toml
[dependencies]
pi-clock-core = { path = "../pi-clock/crates/core" }
pi-clock-platform = { path = "../pi-clock/crates/platform" }
pi_result = "0.2"
```

### 3.2 启用浏览器（browser）来源

```toml
[dependencies]
pi-clock-core = "0.1"
pi-clock-platform = { version = "0.1", features = ["browser"] }
pi_result = "0.2"
```

| 选择 | 对程序的影响 |
| --- | --- |
| `default = []` 或 `default-features = false` 且不启用其它项 | Windows、Linux、Android 和 WASI 按编译目标（compilation target）选择来源。`wasm32-unknown-unknown` 没有默认的真实取时实现 |
| `browser` | 唯一的可选特性（optional feature）。在 `wasm32` 且 `target_os = "unknown"` 时启用 `wasm-bindgen 0.2` 与 `js-sys 0.3`。在原生目标（native targets）或 WASI 上不改变取时方式 |
| `browser` 加 `target_feature = "atomics"` | 不满足浏览器（browser）使用条件，`try_prepare()` 返回 `Unsupported`。关闭该选项后仍要核实宿主（host）条件 |

不用为 Windows、Linux、Android 或 WASI 单独声明同名特性（features）。原生目标（native targets）分别使用 `windows-sys 0.61` 或 `rustix 1.1`，两个 WASI 目标分别使用 `wasip1 1.0` 和 `wasip2 2.0`。`auto-refresh` 由 `pi-clock-manual` 提供。

## 4. 能力、类型（type）与接口（API）

以下程序相互独立。在符合第 1 节条件的 Windows 或 Linux 应用中，将任一段放到 `src/main.rs` 后运行 `cargo run`。涉及线程（threads）的例子限支持该能力的原生环境（native environment）。浏览器（browser）与 WASI 的验证方式见 4.6。

<a id="first-sample"></a>

### 4.1 从两次真实采样得到标准时长（standard duration）

```rust
use pi_clock_core::source::MonotonicSource;
use pi_clock_platform::monotonic::{PlatformMonotonicSample, PlatformMonotonicSource};
use std::time::Duration;

fn main() -> pi_result::Result<()> {
    // 程序启动时准备一次。此时还没有为业务请求设置起点。
    let source = PlatformMonotonicSource::try_prepare()?;
    let start: PlatformMonotonicSample = source.try_sample()?;

    let bytes = b"pi-clock";
    let count = bytes.iter().filter(|&&n| n == b'c').count();
    let finish = source.try_sample()?;

    // 起点在前，终点在后，直接取得标准库（standard library）的 Duration。
    let elapsed: Duration = source.try_elapsed(&start, &finish)?;
    assert_eq!(count, 2);
    assert_eq!(source.try_elapsed(&start, &start)?, Duration::ZERO);
    println!("处理 {} 个字节耗时 {elapsed:?}", bytes.len());
    Ok(())
}
```

两个连续读数可能相同。即使真实执行了一些工作，也不能要求 `elapsed > Duration::ZERO`。若要知道**下一次**读取时已经过了多久，用原来的 `start` 和一次新的 `try_sample()` 求差。

| 公开入口（public API） | 成功返回 | 调用成本和作用 |
| --- | --- | --- |
| `PlatformMonotonicSource::try_prepare()` | `PlatformMonotonicSource` | 首次准备可能访问系统或 JavaScript、分配资源并短暂等待。会探测真实读数，探测值不交给应用。已就绪时复用原基准，不再探测 |
| `source.try_sample()` | `PlatformMonotonicSample` | 每次访问真实来源，不缓存前一次的读数。调用和错误处理耗时由平台（platform）决定 |
| `source.try_elapsed(&earlier, &later)` | `std::time::Duration` | 借用两个样本（samples）计算来源间隔（source elapsed duration），不重新取时，不修改参数 |
| `source.capabilities()` | `pi_clock_core::source::SourceCapabilities` | 直接返回描述值的副本，不取时、不查询宿主（host）、不分配 |

前三项会返回 `pi_result::Result`，第四项直接返回描述值。准备成功不保证以后的每次采样也成功。

<a id="suspend"></a>

### 4.2 对休眠累计行为（suspend behavior）作出选择

```rust
use pi_clock_core::source::{MonotonicSource, SuspendBehavior};
use pi_clock_platform::monotonic::PlatformMonotonicSource;

fn main() -> pi_result::Result<()> {
    let source = PlatformMonotonicSource::try_prepare()?;
    let caps = source.capabilities();

    // 此业务要求设备休眠期间也计时，未知情况需另行处理。
    match caps.suspend {
        SuspendBehavior::Includes => println!("满足本业务的要求"),
        SuspendBehavior::Excludes => println!("设备休眠时不计时，不能按此规则结算"),
        SuspendBehavior::Unspecified => println!("先验证实际宿主（host）的行为"),
        _ => println!("遇到新规则，先核对含义"),
    }
    assert_eq!(source.capabilities(), caps);
    Ok(())
}
```

`SuspendBehavior` 是非穷尽枚举（non-exhaustive enum），调用者要给未知成员保留分支。复制或修改 `caps` 不会改变取时规则。能力相同也不足以证明来自不同部署的两份样本（samples）相容。

<a id="shared-samples"></a>

### 4.3 共用一次结束观测，分别测量两项工作

```rust
use pi_clock_core::source::MonotonicSource;
use pi_clock_platform::monotonic::PlatformMonotonicSource;

fn main() -> pi_result::Result<()> {
    let first = PlatformMonotonicSource::try_prepare()?;
    let a = first.try_sample()?;
    let same = first; // 复制来源句柄（source handle），不采样。
    let b = same.try_sample()?;

    // 再次准备仍能解释较早的两个样本（samples）。
    let again = PlatformMonotonicSource::try_prepare()?;
    let end = again.try_sample()?;
    let elapsed_a = again.try_elapsed(&a, &end)?;
    let elapsed_b = first.try_elapsed(&b, &end)?;
    assert!(elapsed_a >= elapsed_b);
    assert_eq!(same.try_elapsed(&a, &end)?, elapsed_a);
    Ok(())
}
```

`PlatformMonotonicSource` 与 `PlatformMonotonicSample` 均实现 `Copy` 和 `Clone`。复制它们不会触发采样。丢弃单个来源句柄（source handle）不会让已有样本（samples）失效。共用的计量基准（measurement basis）保留到这一部署作用域（deployment scope）结束，无需调用关闭函数（function），也没有更换基准或重置入口。

样本（sample）没有公开的原始数值构造、排序、序列化（serialization）或稳定的外部编码（wire encoding）。`Debug` 输出只适合诊断。需要跨组件传递测量结果时，优先传递已算出的 `Duration` 和其含义。

<a id="thread"></a>

### 4.4 在原生线程（native threads）之间传递测量结果

```rust
use pi_clock_core::source::MonotonicSource;
use pi_clock_platform::monotonic::PlatformMonotonicSource;

fn main() -> pi_result::Result<()> {
    let source = PlatformMonotonicSource::try_prepare()?;
    let before = source.try_sample()?;

    // 由工作线程（worker thread）取得自己的两个观测值。
    let pair = std::thread::scope(|scope| {
        let worker = scope.spawn(move || -> pi_result::Result<_> {
            let start = source.try_sample()?;
            let end = source.try_sample()?;
            Ok((start, end))
        });
        worker.join().expect("示例中的线程应正常退出")
    })?;
    let after = source.try_sample()?;

    // 在调用方求差。两个区间分别以同一线程中的调用顺序为依据。
    let inside = source.try_elapsed(&pair.0, &pair.1)?;
    let total = source.try_elapsed(&before, &after)?;
    println!("工作区间为 {inside:?}，含创建及回收的区间为 {total:?}");
    Ok(())
}
```

支持的原生配置（native configurations）允许并发采样。两个工作线程（worker threads）先后交还结果的顺序可能与取时顺序不同。需要可靠的先后关系时，由应用安排交接，再交给 `try_elapsed` 检查。示例将线程恐慌（thread panic）与普通采样错误分开处理，不以读数替代线程间同步（inter-thread synchronization）。

<a id="errors"></a>

### 4.5 区分错误、零值与精度损失（precision loss）

```rust
use pi_clock_core::source::MonotonicSource;
use pi_clock_platform::monotonic::PlatformMonotonicSource;
use pi_result::ErrorKind;

fn main() -> pi_result::Result<()> {
    let source = match PlatformMonotonicSource::try_prepare() {
        Ok(ready) => ready,
        Err(error) => {
            if error.current_context() == &ErrorKind::Unsupported {
                eprintln!("请检查编译目标（compilation target）与宿主（host）能力");
            }
            return Err(error); // 保留完整报告（report），不伪造一个读数。
        }
    };

    let earlier = source.try_sample()?;
    let later = source.try_sample()?;
    let elapsed = source.try_elapsed(&earlier, &later)?;
    if !elapsed.is_zero() {
        // 已确认存在正差值，再检查颠倒参数确实被拒绝。
        let err = source.try_elapsed(&later, &earlier).unwrap_err();
        assert_eq!(err.current_context(), &ErrorKind::InvalidInput);
    }
    Ok(())
}
```

| 结果 | 常见原因 | 如何继续 |
| --- | --- | --- |
| `Unsupported` | 缺少合格来源（qualified source）、未启用适用的 `browser`、浏览器（browser）无有效 `performance.now` | 核对目标、编译配置（build configuration）和宿主（host）能力后再准备 |
| `Dependency` | 系统取时失败，JavaScript 属性访问或调用抛出同步异常（synchronous exception），返回了无效计数等 | 保留报告（report），处理外部原因。已准备的来源（source）可重试采样，失败不会触发换源 |
| `InvalidInput` | 顺序颠倒、载荷（payload）不相容或结果超过 `Duration` 的表达范围 | 核对起止顺序和归属，避免靠交换参数或归零掩盖问题 |
| 成功返回零 | 相同观测、来源分辨率（source resolution）有限或换算后不足 1 纳秒 | 接受结果，必要时选择更长的测量区间 |

失败的准备不会永久阻止后续尝试。并发准备（concurrent preparation）中，一方失败也不会撤销另一方的成功。已发布的计量基准（measurement basis）不随普通失败改变。

时间换算以原始差值为准。Windows 的计数差按频率换算并向下取整（round down）到纳秒。Linux、Android 和 WASI 保留整数差值。浏览器（browser）先对原始浮点毫秒数（floating-point milliseconds）求差，再换算为整数纳秒，仍受浮点舍入（floating-point rounding）和浏览器降精度（precision coarsening）影响。测量整段时用同一起点直接求差，多个短区间分别取整后相加可能得到不同结果。

<a id="host"></a>

### 4.6 在 WebAssembly 宿主（WebAssembly host）中核实装配

将以下检查放到应用已有的启动入口中，在完成宿主绑定（host bindings）后调用。它只验证当前环境能准备、能采样、能解释同一个样本（sample）。在原生环境（native environment）也可直接运行这段程序。

```rust
use pi_clock_core::source::MonotonicSource;
use pi_clock_platform::monotonic::PlatformMonotonicSource;
use std::time::Duration;

fn check_clock() -> pi_result::Result<()> {
    let source = PlatformMonotonicSource::try_prepare()?;
    let mark = source.try_sample()?;
    assert_eq!(source.try_elapsed(&mark, &mark)?, Duration::ZERO);
    Ok(())
}

fn main() -> pi_result::Result<()> {
    check_clock()
}
```

对浏览器（browser），在固定 JavaScript 域（JavaScript realm）中运行 `check_clock`，错误由应用的绑定层（binding layer）转达。对 WASI，先用实际宿主（host）实例化，再运行入口并处理退出结果。若在进入 Rust 前就失败，应先核对导入（imports）和接口版本（interface version）。实际系统休眠（system suspend）行为、跨环境相容性和可达精度（precision）需要独立验证。
