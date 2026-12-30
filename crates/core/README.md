# pi-clock-core

## 1. 目标、适用范围与支持条件

`pi-clock-core` 让一段代码能够接收不同的单调来源（monotonic source），同时继续使用 Rust 标准库（standard library）的时间类型（time types）。比如，测量一次请求需要保存开始和结束两次观测。业务代码只管在合适的时刻观测，由提供者（provider）判断两次观测能否相减。

按需查看 [标准时间类型（standard time types）](#standard-time)、[休眠规则](#suspend)、[接入真实来源（real source）](#source)、[精度与错误（precision and errors）](#precision) 或 [跨线程移交（cross-thread transfer）](#transfer)。

| 你要做什么 | 从哪里开始 |
| --- | --- |
| 接收或返回 `std::time` 的类型（types） | `pi_clock_core::std_time` 原样重导出（re-export）`Duration`、`Instant`、`SystemTime` |
| 写一份能接受多种单调来源（monotonic sources）的测量代码 | 用 `pi_clock_core::source::MonotonicSource` 约束参数 |
| 判断设备休眠期间是否继续累计 | 读取 `SourceCapabilities::suspend`，检查 `SuspendBehavior` |
| 直接取得可报告错误的平台读数（platform reading） | 搭配 `pi-clock-platform`，由它提供 `PlatformMonotonicSource` |
| 让许多调用者共享由应用刷新的读数 | 使用 `pi-clock-manual` 的 `global` 模块（module） |

本库（crate）不安装全局时钟（global clock），不缓存读数，也不创建线程（threads）。只需要传递 `Duration` 的程序无需准备任何取时资源。

- 版本 `0.1.0`，Rust 2021，最低支持 Rust 版本（MSRV）为 `1.95`。需要标准库（standard library），不提供 `no_std` 配置。
- `source` 和 `std_time` 没有按操作系统（operating system）关闭的公开项。使用它们不要求 64 位原子操作（64-bit atomic operations），也不要求特定异步运行时（async runtime）。
- Windows x86_64 与 GNU Linux x86_64 有实际运行记录。Linux aarch64、Android aarch64、浏览器（browser）及 WASI 上的使用仍须结合目标标准库（target standard library）、实际来源与宿主（host）验证。导入类型（types）成功不能证明 `Instant::now()` 或 `SystemTime::now()` 在该环境可用。
- 涉及真实取时的示例要求原生环境（native environment）可用 `std::time::Instant::now()`。其余纯值示例（value-only examples）无需系统取时。

## 2. 使用前须了解的特性和术语

### 2.1 时长、时间点与观测值

| 概念 | 含义 | 可以做什么 |
| --- | --- | --- |
| 时长（duration） | 两个时刻相隔多久，`Duration` 表示非负值 | 作为预算、间隔或经过时间传递，零也是有效值 |
| 单调时间点（monotonic instant） | `Instant` 表示标准库（standard library）的单调观测 | 在相容范围内求差或加减时长（duration），没有日历日期 |
| 系统日期时间（wall-clock time） | `SystemTime` 表示系统提供的日期时间 | 与 `SystemTime::UNIX_EPOCH` 等已知起点比较，系统调整可能使它回拨 |
| 不透明样本（opaque sample） | 一次 `try_sample()` 成功交给调用者的值，表示方式由提供者（provider）决定 | 保存并借给 `try_elapsed`，无需知道里面是数字还是其它数据 |
| 计量基准（measurement basis） | 解释和比较样本（samples）所依赖的共同条件 | 提供者（provider）确认相容后才能求差。类型相同或数值相近都不足以证明相容 |
| 来源间隔（source elapsed duration） | 同一计量基准（measurement basis）下，从前一个有效样本（sample）到后一个的非负经过量 | 成功返回标准 `Duration`，可以交给其它接收该类型的代码 |

例如，两个设备都报告“启动后 5 秒”，启动时刻却可能相差一天。只有时长（duration）这个数值，无法恢复它们在现实中分别对应哪个时刻。跨来源转换需要另有起点映射（origin mapping）、精度（precision）和范围检查（range checks）。

### 2.2 单调性的边界

单调来源（monotonic source）的计量基准（measurement basis）在有效使用期内固定。设置系统日期不应使读数跳变，允许底层系统进行频率校正（frequency correction）。连续两次观测可以相同。纳秒是表达单位，来源分辨率（source resolution）和实际准确度（accuracy）要另行判断。

系统休眠（system suspend）指设备整体进入休眠。应用没有获调度、暂停处理请求或主动让线程休眠（thread sleep）都不能单凭这一事实推断出设备休眠。

## 3. 公开特性（feature）及组合

`pi-clock-core` 没有可选特性（optional features），没有额外的默认开关。`source` 与 `std_time` 始终共同提供。`--no-default-features` 不会移除其中任何一个。`browser` 属于平台库（platform crate）和手推时钟库（manual clock crate），`auto-refresh` 只属于后者，均不能为 `pi-clock-core` 直接启用。

在应用的 `Cargo.toml` 中添加以下依赖（dependencies）。若只使用 `std_time`，可以省略对 `pi_result` 的直接声明。示例用它命名返回值和错误分类（error kind）。

```toml
[dependencies]
pi-clock-core = "0.1"
pi_result = "0.2"
```

若应用目录与本地 `pi-clock` 目录相邻，可将第一行依赖（dependency）改为 `pi-clock-core = { path = "../pi-clock/crates/core" }`。多个库（crates）之间交换样本（samples）或错误报告（error reports）时，要使用同一份对应的包（package）。本地路径和注册表（registry）即使版本号相同，也可能生成不同的类型（types）。

## 4. 能力、类型（type）与接口（API）

每个示例均可独立放入应用的 `src/main.rs`，用 `cargo run` 运行。先从不需要读取真实时间的操作开始。

<a id="standard-time"></a>

### 4.1 直接把标准时间类型（standard time types）交给已有代码

```rust
use pi_clock_core::std_time::{Duration, Instant, SystemTime};

// 两条路径指向完全相同的类型（type），可以直接返回参数。
fn pass_through(value: Instant) -> std::time::Instant {
    value
}

fn main() {
    let budget: std::time::Duration = Duration::from_millis(25);
    let used = Duration::from_millis(7);

    // 先检查预算，避免把负数当作无符号时长（unsigned duration）。
    assert_eq!(budget.checked_sub(used), Some(Duration::from_millis(18)));
    assert_eq!(used.checked_sub(budget), None);

    // 使用已知的两个日期时间点（system-time instants），无需读取系统时间。
    let epoch: std::time::SystemTime = SystemTime::UNIX_EPOCH;
    let later = epoch.checked_add(budget).expect("起点后 25 毫秒应可表示");
    assert_eq!(later.duration_since(epoch).expect("终点晚于起点"), budget);
    assert_eq!(epoch.duration_since(later).unwrap_err().duration(), budget);

    // 让编译器（compiler）核实函数两端的类型（types），无需构造当前时刻。
    let _: fn(std::time::Instant) -> Instant = pass_through;
}
```

`Duration` 可直接用于标准库（standard library）接收时长的地方。对可能超界的输入，优先选择 `checked_add`、`checked_sub`。若必须区分相等和逆序，`Instant` 用 `checked_duration_since`，`SystemTime` 用 `duration_since` 并检查 `SystemTimeError`。

原有方法（methods）、运算符（operators）、返回类型（return types）及恐慌（panic）条件均沿用 `std::time`。这些固有操作不会自动转换成 `pi_result::Result`。调用 `Instant::now()` 或 `SystemTime::now()` 会访问标准库（standard library）提供的时间，与手推时钟（manually refreshed clock）的缓存（cache）无关。

<a id="suspend"></a>

### 4.2 读懂来源能力（source capabilities）

`source::SourceCapabilities` 的公开字段（public field）`suspend` 使用 `source::SuspendBehavior`。先按应用需求决定哪些行为可接受。

| `SuspendBehavior` | 含义 | 示例决策 |
| --- | --- | --- |
| `Includes` | 系统休眠（system suspend）期间继续累计 | 适用于要求计算设备休眠期间经过量的场景 |
| `Excludes` | 系统休眠（system suspend）期间不累计 | 适用于明确排除这段时间的场景 |
| `Unspecified` | 取决于宿主（host）或缺少统一保证 | 对有硬性要求的场景，先拒绝或另行验证 |

```rust
use pi_clock_core::source::{SourceCapabilities, SuspendBehavior};

// 此应用只接受明确排除系统休眠（system suspend）的来源。
fn acceptable(caps: SourceCapabilities) -> bool {
    match caps.suspend {
        SuspendBehavior::Excludes => true,
        SuspendBehavior::Includes | SuspendBehavior::Unspecified => false,
        // 这个枚举（enum）允许将来增加成员，未知行为也须明确处理。
        _ => false,
    }
}

fn main() {
    let original = SourceCapabilities { suspend: SuspendBehavior::Excludes };
    let mut local = original;
    local.suspend = SuspendBehavior::Unspecified;

    // 修改描述值的副本不会改变原值，也不能配置真实来源。
    assert!(acceptable(original));
    assert!(!acceptable(local));
}
```

两个描述类型（description types）均可复制、判断相等和散列（hash）。`SuspendBehavior` 标注了 `#[non_exhaustive]`，在库外完整匹配时要保留通配分支（wildcard arm）。来源能力（source capabilities）不包含来源身份（source identity）、当前读数、唤醒准确度（wake-up accuracy）或线程安全（thread safety）证明。

<a id="source"></a>

### 4.3 用同一份测量代码接收不同来源

`source::MonotonicSource` 把三项相关操作放在一个特征（trait）里。把它引入作用域（scope）即可对具体实现调用这些方法（methods）。

| 项目 | 输入与返回 | 调用约定 |
| --- | --- | --- |
| `type Sample` | 由实现者选择的不透明样本（opaque sample） | 成功后调用者持有，可以移动、保存，求差时只需借用 |
| `try_sample(&self)` | `pi_result::Result<Self::Sample>` | 取得本次调用期间成立的真实观测。失败保留原始错误 |
| `try_elapsed(&self, earlier: &Self::Sample, later: &Self::Sample)` | `pi_result::Result<Duration>` | 先早后晚，验证相容性，不重新采样，不消耗两个参数 |
| `capabilities(&self)` | `SourceCapabilities` | 返回固定的来源能力（source capabilities），无需用读数推断休眠行为 |

下面的程序在可用 `Instant::now()` 的原生环境（native environment）运行。上半段的 `measure` 只使用公开契约（public contract）。下半段用同一进程（process）内的 `Instant` 提供一份最小示例，展示具体提供者（provider）怎样交付真实观测和受检差值（checked difference）。

```rust
use pi_clock_core::source::{MonotonicSource, SourceCapabilities, SuspendBehavior};
use pi_clock_core::std_time::{Duration, Instant};
use pi_result::{Error, ErrorKind, Result};

fn measure<S: MonotonicSource>(source: &S) -> Result<(u64, Duration)> {
    let start = source.try_sample()?;
    let sum = (1_u64..=100).sum();
    let end = source.try_sample()?;
    // 向来源借出两个样本（samples），无需复制或拆解其中的数据。
    let elapsed = source.try_elapsed(&start, &end)?;
    Ok((sum, elapsed))
}

// 本例仅用于能可靠调用 Instant::now() 的同一原生进程（native process）。
struct LocalSource;
struct Reading(Instant);

impl MonotonicSource for LocalSource {
    type Sample = Reading;

    fn try_sample(&self) -> Result<Reading> {
        Ok(Reading(Instant::now()))
    }

    fn try_elapsed(&self, earlier: &Reading, later: &Reading) -> Result<Duration> {
        // 保留相等时的零值，单独报告顺序颠倒的情况。
        later.0.checked_duration_since(earlier.0)
            .ok_or_else(|| Error::new(ErrorKind::InvalidInput))
    }

    fn capabilities(&self) -> SourceCapabilities {
        // 不依赖任何特定系统的休眠累计行为（suspend behavior）。
        SourceCapabilities { suspend: SuspendBehavior::Unspecified }
    }
}

fn main() -> Result<()> {
    let source = LocalSource;
    let (sum, elapsed) = measure(&source)?;
    assert_eq!(sum, 5050);
    println!("经过时间为 {elapsed:?}");

    // 同一个有效样本（sample）可以借用两次，无需实现 Copy 或 Clone。
    let start = source.try_sample()?;
    assert_eq!(source.try_elapsed(&start, &start)?, Duration::ZERO);
    assert_eq!(source.capabilities().suspend, SuspendBehavior::Unspecified);
    Ok(())
}
```

`Instant::now()` 没有普通失败返回值。示例中的 `Ok` 无法把宿主陷阱（host trap）或该调用的恐慌（panic）变成可恢复错误。要获得支持平台上可报告取时失败的实现，可将 `PlatformMonotonicSource::try_prepare()?` 取得的来源交给同一个 `measure`，并把 `pi-clock-platform = "0.1"` 加入应用依赖（dependencies）。

<a id="precision"></a>

### 4.4 编写提供者（provider）时如何处理失败与精度（precision）

遇到相同的计数值、不同的计量基准（measurement bases）或失败的系统调用时，处理方式不同。

| 条件 | 调用者可依赖的结果 |
| --- | --- |
| 同一份有效样本（sample）与自身求差 | 成功时为 `Duration::ZERO`，仍允许真实校验或底层依赖（dependency）失败 |
| 无法确认相容、先后顺序相反、差值超出 `Duration` 范围 | `pi_result::ErrorKind::InvalidInput` |
| 样本（sample）已失效 | `pi_result::ErrorKind::InvalidState` |
| 真实取时或依赖（dependency）失败 | 传播相应的错误报告（error report），不可用零、模拟增量或日期时间代替 |
| 同时有多项拒绝理由 | 可报告任一已核实的原因，调用者不依赖校验顺序 |

需要换算单位时，先求原始差值，再向下取整（round down）到整数纳秒。假设每个计数代表 0.5 纳秒，从 1 到 2 的差为 0.5 纳秒，结果取 0。若先把两个端点分别取整再相减，反而会得到 1 纳秒。下面只演示计数差的检查和换算，不能拿任意两台设备的数字直接相减。

```rust
use pi_clock_core::std_time::Duration;
use pi_result::{Error, ErrorKind, Result};

// 调用前已核实两个计数同源，每个计数代表半纳秒。
fn difference(earlier: u64, later: u64) -> Result<Duration> {
    let ticks = later.checked_sub(earlier)
        .ok_or_else(|| Error::new(ErrorKind::InvalidInput))?;
    Ok(Duration::from_nanos(ticks / 2))
}

fn main() -> Result<()> {
    // 两个短区间分别取整会丢掉两次余量，整段只取整一次。
    assert_eq!(difference(1, 2)?, Duration::ZERO);
    assert_eq!(difference(2, 3)?, Duration::ZERO);
    assert_eq!(difference(1, 3)?, Duration::from_nanos(1));
    assert_eq!(difference(3, 1).unwrap_err().current_context(), &ErrorKind::InvalidInput);
    Ok(())
}
```

因此分段结果相加可能与整段测量不同。关心总耗时就保留最初的样本（sample）和最后的样本（sample），直接求整段间隔。对外传递错误时用 `?` 保留报告（report）中的原因与附件（attachments）。

<a id="transfer"></a>

### 4.5 保存与共享样本（samples）

`MonotonicSource` 没有统一要求 `Send`、`Sync`、`Copy`、`Clone` 或 `'static`。仅在调用者实际需要时增加约束（bounds）。下面延续 4.3 的用法，在支持原生线程（native threads）的环境，把起点移交给另一个线程（thread）。

```rust
use pi_clock_core::std_time::Instant;

// 这个示例类型（type）没有实现 Copy 或 Clone。
struct Reading(Instant);

fn main() {
    let start = Reading(Instant::now());
    std::thread::scope(|scope| {
        // move 把起点移交给工作线程（worker thread），无需复制。
        let worker = scope.spawn(move || {
            let owned = start;
            let end = Instant::now();
            end.checked_duration_since(owned.0)
        });
        // 先确认线程退出，再分别处理时刻顺序和测得的间隔。
        let elapsed = worker.join().expect("工作线程应正常退出");
        println!("测量结果为 {elapsed:?}");
    });
}
```

`Sample` 可以持有独立资源或来源类型已有的外部借用（borrow），不能依赖本次 `&self` 的临时借用而继续存活。跨线程（cross-thread）移动某个值时检查 `Send`，共享引用时检查 `Sync`，非限定作用域的线程（unscoped threads）还可能要求 `'static`。仅在当前线程调用的代码可以保留更宽松的约束（bounds）。

三个方法（methods）都同步执行。具体提供者（provider）需说明阻塞（blocking）、分配（allocation）、回调（callbacks）、同步（synchronization）、资源持有期和耗时。接入异步任务（async task）前要先确认这些成本，特征（trait）本身不保证无锁（lock-free）、固定耗时或异步取消（async cancellation）。
