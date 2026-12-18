# RP2350B 与 ESP32-C5 API 参考

适用于 C ABI v1、板间协议 v2、能力表 schema 1。第一次使用请先看[使用指南](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Quick-Start)。本文按任务组织接口。查某个函数时可以搜索完整名称，例如 `rpesp_receive`、`rp::negotiate` 或 `start_push`。

[调用约定](#调用约定) · [返回值](#返回值) · [初始化](#初始化) · [消息收发](#消息收发) · [能力协商](#能力协商) · [事件与恢复](#事件与恢复) · [引脚与输出](#引脚与输出) · [SPI](#spi) · [I²C](#i2c) · [RS485](#rs485) · [CAN](#can) · [底层接口](#底层接口)

## 按任务查接口

| 任务                              | C                             | C++                                      | Rust                                 |
| --------------------------------- | ----------------------------- | ---------------------------------------- | ------------------------------------ |
| [启动](#初始化)                   | `rpesp_init`                  | `rpesp::init`                            | `Board::init`                        |
| [推进通信](#初始化)               | `rpesp_poll`                  | `rpesp::poll`                            | `board.poll()`                       |
| [发送与接收](#消息收发)           | `rpesp_send`、`rpesp_receive` | `rpesp::send_event`、`rpesp::next_event` | `board.send(...)`、`board.receive()` |
| [ESP 核对能力](#能力协商)         | `rpesp_get_capabilities`      | `rp::negotiate`                          | `board.capabilities()`               |
| [ESP 启动唤醒任务](#esp-后台任务) | `rpesp_start_events(ms, 1)`   | `rp::start_push(ms)`                     | `board.start_push(ms)`               |
| [ESP 获取链路事件](#事件与恢复)   | `rpesp_next_event`            | `rp::next_event`，参数为 `rp::Event`     | `board.next_event()`                 |
| [重新协商](#esp-故障处理)         | `rpesp_recover`               | `rp::recover`                            | `board.recover()`                    |

## 调用约定

| 语言  | 入口                                                                                         | 调用方式                                                                                                           |
| ----- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| C11   | [rpesp/bsp.h](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/shared/include/rpesp/bsp.h) · [适配实现](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/shared/src/abi.cpp)             | 使用 `#include <rpesp/bsp.h>`。每个固件只链接本端库，导出的符号同名                                                |
| C++23 | [RP 入口](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/rp2350/include/rpesp.hpp) · [ESP 入口](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/esp32c5/rp_esp_bsp/include/rpesp.hpp) | 包含本端 `rpesp.hpp`。`rpesp::` 是公共入口，`board::` 操作本机，ESP 的 `rp::` 访问 RP                              |
| Rust  | [rpesp](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/rust/rpesp/src/lib.rs) · [rpesp-sys](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/rust/rpesp-sys/src/lib.rs)                | 默认用 `rpesp::Board`。以下 Rust 签名省略 `pub fn`，除 `Message` 章节外均为 `Board` 方法。原始 FFI 函数名与 C 相同 |

- **所有权**。每块板由一个应用初始化一次。从任务上下文调用。RP 的轮询、消息与外设操作放在同一核心，避免在中断或另一核心重入。ESP 的链路事务串行执行。多步设备操作仍由应用协调，例如同一个 MCP2515 只交给一个任务管理。
- **指针**。除 I²C 长度为零的方向，调用者须提供有效、对齐的指针和足够的空间。收发缓冲区不能重叠，指针只借用到调用返回。先将输入结构体和保留字段清零。仅在成功时读取输出，C++ 诊断接口的例外见下文。
- **数据布局**。C 结构体使用自然对齐，不加 `packed`。Rust FFI 用 `#[repr(C)]`。不要直接把结构体的内存经 SPI 发送。协议层自行编码、校验和确认。
- **范围**。标记为 RP 或 ESP 专用的 C 接口在另一端返回 `RPESP_UNSUPPORTED`。Rust 对应 `Error::Unsupported`。C++ 按平台导出不同接口。C/C++/Rust 共用同一套队列、设备状态和协议序号。

## 返回值

`rpesp_result` 是 `int32_t`。除版本、平台、待确认数外，C 接口通过它返回状态。正数也有明确含义，不可仅用 `result < 0` 判断输出是否有效。

| 数值 | C                    | Rust 安全层        | 含义与处理                                                         |
| ---: | -------------------- | ------------------ | ------------------------------------------------------------------ |
|    0 | `RPESP_OK`           | `Ok(...)`          | 调用成功，具体完成阶段取决于接口                                   |
|    1 | `RPESP_EMPTY`        | `Ok(None)`         | 消息、事件或 CAN 接收队列暂无数据，稍后再读                        |
|    2 | `RPESP_FULL`         | `Err(Error::Full)` | 发件箱已满或 CAN TXB0 忙，保留待发内容，稍后再试                   |
|   −1 | `RPESP_INVALID`      | `Invalid`          | 参数、指针、长度、通道、帧格式或模式不合法                         |
|   −2 | `RPESP_UNSUPPORTED`  | `Unsupported`      | 平台不支持、配置关闭，或远端总线尚未就绪                           |
|   −3 | `RPESP_TIMEOUT`      | `Timeout`          | 链路或外设等待超时，先检查链路统计，不盲目重发                     |
|   −4 | `RPESP_INCOMPATIBLE` | `Incompatible`     | 协议或能力表版本不符，Rust 初始化也会检查 ABI                      |
|   −5 | `RPESP_STATE`        | `State`            | 状态不允许，例如重复启动任务、重复取得 Rust 句柄、CAN 模式切换失败 |
|   −6 | `RPESP_IO`           | `Io`               | 设备传输失败或无法细分的底层错误                                   |
|   −7 | `RPESP_NO_MEMORY`    | `NoMemory`         | 资源不足，例如无法创建 FreeRTOS 任务                               |
|   −8 | `RPESP_BAD_RESPONSE` | `BadResponse`      | 校验失败、响应内容异常、通道数或配置不一致                         |

Rust 的其余未知码保留在 `Error::Other(i32)`。`Stats.last_error` 和原始 FFI 中的错误字段仍是整数。C++ ESP 端主要返回 `esp_err_t`，成功为 `ESP_OK`，RP 端按函数返回 `void`、`bool` 或传输计数。不要把 `ESP_OK` 当作布尔真。

## 初始化

```c
uint32_t rpesp_abi_version(void);
uint32_t rpesp_platform(void);
rpesp_result rpesp_init(void);
rpesp_result rpesp_init_peripherals(void);
rpesp_result rpesp_poll(void);
```

**Rust**　`platform(&self) -> Platform` · `init() -> Result<Self>` · `init_peripherals(&mut self) -> Result<()>` · `poll(&mut self) -> Result<()>`

| C++ 入口                                                     | 行为                                                                                                                                                               |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 两端 `rpesp::init()`                                         | RP 返回 `void`，初始化板间 SPI0，按 `auto_init` 决定是否初始化外设。ESP 返回 `esp_err_t`，初始化链路，仅在 `auto_init && esp_i2c` 时初始化本地 I²C。无需等对端上线 |
| RP `rpesp::init_peripherals()`、`rpesp::peripherals_ready()` | 手动初始化已启用的总线，可重复调用。就绪表示初始化流程完成，不能据此判断某个功能已启用                                                                             |
| ESP `board::init_i2c()`                                      | 对应 ESP 的 `rpesp_init_peripherals`。只配置 ESP 本地 I²C，关闭时返回不支持。不会替 RP 初始化外设                                                                  |
| RP `rpesp::poll()`                                           | 返回 `void`，推进从机字节握手，可能同步执行外设命令。C 层返回成功只代表本次轮询已执行                                                                              |
| ESP `rpesp::poll()`、`rp::poll_events()`                     | 返回 `esp_err_t`，按需协商、采样状态并交换消息。可能阻塞，定时任务和主动唤醒模式可代替应用手动轮询                                                                 |

`rpesp_abi_version()` 应等于 `RPESP_ABI_VERSION`（1）。`rpesp_platform()` 返回 `RPESP_RP2350`（1）或 `RPESP_ESP32C5`（2），Rust 对应 `Platform::Rp2350` 和 `Platform::Esp32c5`。Rust 的 `Board::init()` 校验版本并取得唯一句柄，初始化失败会释放占用标志。成功后即使丢弃句柄也不能再次获取，句柄不能跨线程移动或共享。库没有通用反初始化接口。

## 消息收发

```c
rpesp_result rpesp_send(const rpesp_message *message);
rpesp_result rpesp_receive(rpesp_message *message);
uint32_t rpesp_pending(void);
```

**Rust**　`send(&mut self, m: &Message) -> Result<()>` · `receive(&mut self) -> Result<Option<Message>>` · `pending(&self) -> u32`

两端 C++ 均可调用 `rpesp::send_event(const rpesp::Message &msg)`、`rpesp::next_event(rpesp::Message &msg)`、`rpesp::pending_events()`。前两个返回 `bool`，后者返回 `unsigned`。C++ 发送返回 `false` 时先检查长度，再检查队列空间。ESP 另有 `rp::next_event(rp::Event &)`，它只取链路事件。

| C 的 `rpesp_message` 字段 | C++ 的 `rpesp::Message`           | Rust 的 `Message` | 约束                                            |
| ------------------------- | --------------------------------- | ----------------- | ----------------------------------------------- |
| `uint16_t type`           | `type`                            | `kind()`          | 应用自定义编号。示例使用 1 请求、2 回复、3 采样 |
| `uint32_t value`          | `value`                           | `value()`         | 计数器、请求号或业务值，零也有效                |
| `uint8_t size`            | `size`                            | `payload().len()` | 0–20，空载荷可用                                |
| `uint8_t payload[20]`     | `std::array<uint8_t, 20> payload` | `payload()`       | 只传前 `size` 字节，无字符串终止符约定          |
| `reserved`                | 无                                | 安全层隐藏        | 置零                                            |

Rust 构造函数为 `Message::new(kind: u16, value: u32, data: &[u8]) -> Result<Self>`，复制切片，超长返回 `Invalid`。读取方法 `kind(&self) -> u16`、`value(&self) -> u32`、`payload(&self) -> &[u8]` 不消费消息。C 与 C++ 结构体的字段顺序不同，不可强制转换。

每端有独立的收件箱和发件箱，各容纳 8 条。`send` 复制并排队，`receive` 从本地移除最早的一条，`pending` 统计本端尚未收到确认的发送项。一次消息交换每方向最多带一条队首消息。接收方队列满时暂缓确认，发送方保留原队首。即使发件数已归零，也只说明对端已入队。要确认业务执行，应用应另发带原请求号的回复。队列在 RAM 中，重启后无持久化保证。

## 能力协商

```c
rpesp_result rpesp_get_capabilities(rpesp_capabilities *caps);
```

**Rust**　`capabilities(&mut self) -> Result<Capabilities>`

RP 返回本地配置和就绪状态。ESP 执行信息检查和完整能力协商。C 与 Rust 只在成功时交付能力值。C++ 的 `rpesp::Capabilities` 把板级参数放在 `options`，C 的 `rpesp_capabilities` 与 Rust 的 `Capabilities` 将其展开。

| 字段                                          | 含义与默认值                                                                       |
| --------------------------------------------- | ---------------------------------------------------------------------------------- |
| `schema`、`version`                           | 能力表格式 1、板间协议 2；二者独立于 ABI 版本                                      |
| `max_transfer`、`spi_slots`                   | 远程单向传输上限 32 字节。扩展 SPI 开启时有 4 个普通槽，关闭时为 0，CAN 槽单独判断 |
| `ready`                                       | RP 外设初始化完成标志。它允许动态变化，也不同于每字节握手的 READY 引脚             |
| `features`                                    | 16 位位图。判断某项时做按位与，不要整值比较                                        |
| `link_hz`、`spi_hz`、`i2c_hz`                 | 板间 SPI、扩展 SPI、I²C 的配置频率，默认 500000、500000、100000 Hz                 |
| `baud`、`parity`、`stop_bits`                 | RS485 默认为 115200、0、1。校验 0 无、1 偶、2 奇，停止位为 1 或 2                  |
| `shunt_microohms`、`can_kbps`                 | 分流电阻默认 5000 µΩ，CAN 默认 500 kbit/s                                          |
| `hub_cs[4]`、`can_cs`、`can_irq`、`rs485_dir` | RP GPIO 编号，默认分别为 {6, 7, 9, 15}、5、29、14                                  |

`features` 的 C 常量使用 `RPESP_` 前缀，Rust 使用 `rpesp::feature::` 前缀。

|  位 | 常量后缀  |  位 | 常量后缀  |  位 | 常量后缀      |
| --: | --------- | --: | --------- | --: | ------------- |
|   0 | `SPI_HUB` |   4 | `ESP_I2C` |   8 | `GPIO`        |
|   1 | `CAN`     |   5 | `INA226`  |   9 | `AUTO_INIT`   |
|   2 | `RS485`   |   6 | `RELAYS`  |  10 | `LISTEN_ONLY` |
|   3 | `RP_I2C`  |   7 | `PWM`     |  11 | `REUSE_GPIO`  |

ESP 本地选项是两端共享的预期配置，RP 不能借此探测 ESP 上是否装有传感器。协商时除 `ready` 外的编码字段均须一致。配置差异见[板级配置](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Hardware#选项)。

### ESP 的 C++ 诊断接口

下表函数都返回 `esp_err_t`，声明见 [rp.hpp](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/esp32c5/rp_esp_bsp/include/rp.hpp)。

| 函数                                                      | 用途                                                                                                                   |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `rp::read_info(rp::Info &info)`                           | 只读取 `version`、`relays`、`pwm`、`i2c_buses`。正常启用时数量分别为 8、4、1，禁用项为 0                               |
| `rp::check_info(const rp::Info &info)`                    | 离线比对版本与通道数量，不发送帧                                                                                       |
| `rp::probe(rp::Info &info)`                               | 执行完整协商。收到有效信息帧后先写入 `info`，即使后续检查失败也可查阅该信息                                            |
| `rp::negotiate(rpesp::Capabilities &caps)`                | 读取并核对能力。若收到有效能力帧后配置不符，可比较 `caps.options` 与 `cfg::active`。传输失败时不能把默认值当作对端实测 |
| `rp::check_capabilities(const rpesp::Capabilities &caps)` | 离线比较。版本或 schema 不符返回 `ESP_ERR_INVALID_VERSION`，其余配置不符返回 `ESP_ERR_INVALID_RESPONSE`                |

## 事件与恢复

```c
rpesp_result rpesp_set_flags(uint32_t flags);
rpesp_result rpesp_read_status(rpesp_levels *levels);
rpesp_result rpesp_next_event(rpesp_event *event);
```

**Rust**　`set_flags(&mut self, flags: u32) -> Result<()>` · `read_status(&mut self) -> Result<Levels>` · `next_event(&mut self) -> Result<Option<Event>>`

只有 RP 写入状态位，只有 ESP 读取快照和链路事件。C++ 分别调用 `board::set_event_flags(uint32_t flags)`、`rp::read_status(rp::EventStatus &status)` 和 `rp::next_event(rp::Event &event)`。发布的是完整的 32 位值，新值覆盖旧值；读取不会清零。短时间多次变化可能只采到最后一次。必须逐条保留的业务数据请使用消息。

`rpesp_levels`、Rust `Levels` 和 C++ `rp::EventStatus` 均含 `ready`、`can_irq`、`rs485_rx`、`flags`。`read_status` 主动请求当前电平，不取走 CAN 帧、串口数据或应用消息，也不清空事件队列。

`rpesp_event` 的 `kind`、`value`、`error` 对应 Rust `Event` 的同名字段。Rust 安全层将错误转换为 `Option<Error>`。ESP 的 16 项链路事件队列先进先出，溢出时丢最旧一条并增加 `dropped_events`。断线后缓存电平回到零，重新连接后当前为高的状态可再次产生事件。

| C 事件编号与名称            | C++ `rp::EventKind` | Rust `EventKind` | `value` 与处理                          |
| --------------------------- | ------------------- | ---------------- | --------------------------------------- |
| 0 `RPESP_CONNECTED`         | `connected`         | `Connected`      | 协议版本。连接刚建立或恢复              |
| 1 `RPESP_DISCONNECTED`      | `disconnected`      | `Disconnected`   | 0，读取 `error` 查链路故障              |
| 2 `RPESP_INCOMPATIBLE_PEER` | `incompatible`      | `Incompatible`   | 0，核对协议、通道和配置                 |
| 3 `RPESP_READY`             | `ready`             | `Ready`          | 0/1，RP 外设初始化状态变化              |
| 4 `RPESP_CAN_IRQ`           | `can_irq`           | `CanIrq`         | 1 表示 CAN 中断有效，读取控制器确认原因 |
| 5 `RPESP_RS485_RX`          | `rs485_rx`          | `Rs485Rx`        | 1 表示有待读串口数据，不是字节数        |
| 6 `RPESP_FLAGS`             | `flags`             | `Flags`          | 变化后的完整 32 位应用标志              |

### ESP 后台任务

```c
rpesp_result rpesp_start_events(uint32_t interval_ms, uint8_t push);
rpesp_result rpesp_stop_events(void);
rpesp_result rpesp_events_running(uint8_t *running);
```

**Rust**　`start_events(&mut self, interval_ms: u32) -> Result<()>` · `start_push(&mut self, fallback_ms: u32) -> Result<()>` · `stop_events(&mut self) -> Result<()>` · `events_running(&self) -> Result<bool>`

| 模式 | C++                                   | 使用时机                                                        |
| ---- | ------------------------------------- | --------------------------------------------------------------- |
| 手动 | `rp::poll_events()`                   | 应用自行决定访问时机。不启动后台任务                            |
| 定时 | `rp::start_events(interval_ms = 100)` | C 的 `push = 0`。按周期采样状态和消息                           |
| 唤醒 | `rp::start_push(fallback_ms = 500)`   | C 的 `push = 1`。READY 上升沿、本端消息入队或兜底定时到期时唤醒 |

- 间隔范围 1–60000 ms，转换后至少一个 FreeRTOS tick。首次循环立即轮询。遇错后定时等待至少按 500 ms 退避，通知仍可能提前唤醒。任务执行时间另计，不能用这个间隔推算精确采样频率。
- 两种后台模式共用一个任务。重复启动返回 `RPESP_STATE`。`rp::stop_events()` 只发出停止请求，等 `rp::events_running()` 为假后才能切换模式。启动成功只表示任务已创建，不代表链路已通。
- RP 发送应用消息可唤醒 ESP。单独更新 `flags`、CAN 中断或 RS485 待读状态不会主动触发消息唤醒。需要更短的状态检测延迟时缩短兜底间隔。ESP 应用要持续取走收到的消息，收件箱满时会退回周期采样。

### ESP 故障处理

```c
rpesp_result rpesp_recover(void);
rpesp_result rpesp_get_stats(rpesp_stats *stats);
```

**Rust**　`recover(&mut self) -> Result<()>` · `stats(&self) -> Result<Stats>`

`rp::recover()` 立即重新协商，返回 `esp_err_t`。它不会重新初始化硬件、清空队列或重新执行上次业务命令。`rp::link_stats()` 按值返回 `rp::LinkStats`。C 的 `rpesp_stats` 和 Rust 的 `Stats` 对应下列字段。

| 字段                      | 如何解释                                                                   |
| ------------------------- | -------------------------------------------------------------------------- |
| `requests`、`faults`      | 尝试发送的协议帧数、未取得有效响应的次数。一次 API 调用可能发送多帧        |
| `retries`、`recoveries`   | 管理帧额外尝试次数、从离线或不兼容恢复成功的次数。首次正常连接不计恢复     |
| `dropped_events`          | 链路事件队列丢弃旧事件的次数。增加后用 `read_status` 补读状态              |
| `wake_errors`             | 事务结束后进入等待状态或重新使能唤醒失败次数                               |
| `connected`、`last_error` | 最近协商和失效记录。成功协商后错误清零。带有效响应的外设错误不一定造成断线 |
| `push_supported`          | 最近一次状态采样表明 RP 支持唤醒。与本机任务是否已启动是两件事             |

ESP 未连接时会在轮询或首次可用的远程业务请求前协商。每 32 次成功状态采样后再次核对配置。单帧的等待预算为 2 秒，一次协商可能涉及多帧。仅 `info`、`capabilities`、`events` 在无有效响应时自动额外尝试一次。对于写操作、可能清状态的读操作及串口取数，超时后先核实结果。详见[通信恢复](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Communication#故障恢复)。

## 引脚与输出

```c
rpesp_result rpesp_gpio(uint8_t pin, uint8_t mode, uint8_t *sample);
rpesp_result rpesp_relay(uint8_t channel, uint8_t high);
rpesp_result rpesp_pwm(uint8_t channel, uint16_t duty);
```

**Rust**　`gpio(&mut self, pin: u8, mode: PinMode) -> Result<bool>` · `relay(&mut self, channel: u8, high: bool) -> Result<()>` · `pwm(&mut self, channel: u8, duty: u16) -> Result<()>`

这三个接口都指向 **RP 的引脚**。RP 调用时直接操作，ESP 调用时通过链路发命令。配置关闭、未授权的复用引脚或越界参数会失败。引脚分配见[接线表](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Hardware)。

| 用途   | RP 本地 C++，成功返回 `true`                                                             | ESP 远程 C++，成功返回 `ESP_OK`                                    |
| ------ | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| GPIO   | `board::gpio_input(pin)`、`board::gpio_output(pin, high)`、`board::gpio_read(pin, high)` | `rp::gpio(pin, mode, sample)`                                      |
| 继电器 | `board::relay_level(channel, high)`                                                      | `rp::write_relay(channel, high)`、`rp::read_relay(channel, state)` |
| PWM    | `board::pwm_level(channel, duty)`                                                        | `rp::write_pwm(channel, duty)`、`rp::read_pwm(channel, state)`     |

- `pin` 使用物理 GPIO 号 0–47，默认通用范围为 GP31、GP33、GP35–47，仍需排除已分配给控制线的脚。可在 C++ 用 `cfg::gpio_allowed(pin)` 检查复用规则，并检查 `cfg::gpio` 开关。
- `mode` 取 `RPESP_GPIO_READ`、`RPESP_GPIO_INPUT`、`RPESP_GPIO_LOW`、`RPESP_GPIO_HIGH`（依次 0–3）。C++ 为 `rp::PinMode::{read,input,low,high}`，Rust 为 `PinMode::{Read,Input,Low,High}`。C 必须提供 `sample`。只有读取模式的采样值有意义，写入成功不能靠返回的布尔采样值判断。
- 继电器通道 0–7 对应 GP20–27。`high` 为物理电平 0 或 1，实际吸合极性取决于模块。PWM 通道 0–3 对应 GP28、30、32、34，`duty` 为 0–65535，周期为 65536 个系统时钟。
- ESP 的 C++ 读回接口输出 `rp::Output{configured, level}`，记录 RP 服务最后一次成功执行的远程写入。RP 本地直接写入不会同步这份记录。不能据此判断真实负载或接点状态。
- ESP 本机扩展脚仅提供 C++ 接口。`board::ExpansionPin` 可选 `io8`、`io9`、`io23`、`io24`。`board::valid_pin(pin)` 检查编号，`configure_input(pin)`、`configure_output(pin, initial_high)` 和 `write(pin, high)` 返回 `esp_err_t`。`board::read(pin)` 返回电平，禁用或编号无效也返回 `false`。以上函数均在 `board` 命名空间。

## SPI

```c
rpesp_result rpesp_spi(uint8_t slot, uint8_t mode, uint16_t khz, const uint8_t *tx, uint8_t *rx, size_t len);
```

**Rust**　`spi(&mut self, slot: u8, mode: u8, khz: u16, tx: &[u8], rx: &mut [u8]) -> Result<()>`

这里访问 RP 的 **SPI1 扩展设备**。板间 SPI0 用于协议传输。向 ESP 主动发数据应调用 `rpesp_send`。

- 槽 0–3 使用 `hub_cs`，`mode` 为 0–3，`khz` 为 0–65535 kHz，0 选板级默认频率。每次调用单独选中设备，事务结束后恢复 SPI 默认设置。槽 4 为 MCP2515 保留，`mode` 和 `khz` 必须同时为 0。
- C 与 Rust 每次全双工交换 1–32 字节，收发等长。C 的 `len` 同时约束两个缓冲区。只读时由应用发送填充字节，只写时仍须提供接收空间。
- RP 的 `board::expansion_exchange(slot, tx, rx)` 返回 `bool`，ESP 的 `rp::spi(slot, tx, rx)` 返回 `esp_err_t`。两者均可在槽 0–3 传入第四个参数 `rpesp::SpiSettings{mode, khz}`。不带设置的重载也可访问槽 4。
- `board::spi_device(slot, settings)` 或 `rp::spi_device(slot, settings)` 返回 [SpiDevice](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/shared/include/rpesp/spi.hpp)。`transfer(tx, rx)` 要求等长。`write_read(command, response, fill = 0xff)` 将命令和填充字节合并在一次片选内，丢弃命令阶段的返回字节。两段合计 1–32 字节。沿用本平台的成功值。

## I2C

```c
rpesp_result rpesp_i2c(uint8_t address, const uint8_t *tx, size_t ntx, uint8_t *rx, size_t nrx);
rpesp_result rpesp_local_i2c(uint8_t address, const uint8_t *tx, size_t ntx, uint8_t *rx, size_t nrx);
rpesp_result rpesp_read_power(rpesp_power *power);
```

**Rust**　`i2c(&mut self, address: u8, tx: &[u8], rx: &mut [u8]) -> Result<()>` · `local_i2c(&mut self, address: u8, tx: &[u8], rx: &mut [u8]) -> Result<()>` · `read_power(&mut self) -> Result<Power>`

| 接口               | 总线                         | 读写约定                                                |
| ------------------ | ---------------------------- | ------------------------------------------------------- |
| `rpesp_i2c`        | RP I²C1，SDA 18、SCL 19      | 两端均可用。ESP 经板间协议访问                          |
| `rpesp_local_i2c`  | ESP 本地 I²C，SDA 4、SCL 5   | 仅 ESP，不要求 RP 在线                                  |
| `rpesp_read_power` | ESP 本地 INA226，地址 `0x40` | 仅 ESP，需同时开启 `esp_i2c`、`ina226` 并完成本地初始化 |

使用未左移的 7 位地址 `0x08`–`0x77`。C ABI 和 Rust 的发送、接收每方向各最多 32 字节，不能两者都空。`ntx=0` 纯读，`nrx=0` 纯写，两者非零为写后重复起始读。C 长度为零的方向可以传 `NULL`，Rust 传空切片。

- RP 的 `board::i2c_write(bus, address, data)`、`i2c_read(bus, address, data)` 和 `i2c_write_read(bus, address, prefix, data)` 只支持 `board::I2c::bus1`。成功返回字节数，组合操作按读回字节数核对。错误返回负值。各底层读写调用的超时参数为 50000 µs。
- ESP 的 `rp::i2c(1, address, tx, rx)` 和 `board::local_i2c(address, tx, rx)` 返回 `esp_err_t`。`rpesp::I2cDevice(bus, address)` 通过 `I2cBus::local` 或 `I2cBus::remote` 选路。`transfer(tx, rx)` 发起一次事务，`read_register(reg, data)` 使用单字节寄存器地址，`write_register(reg, value)` 写两个字节。多字节寄存器地址用 `transfer`。
- `board::read_power(result, shunt_microohms)` 默认使用配置阻值，显式传 0 会失败。`board::Power`、`rpesp_power` 和 Rust `Power` 的 `volts`、`amps`、`watts` 分别为 V、A、W。电流由带符号分流电压和电阻计算，功率为电压乘电流，两个寄存器分次读取。

## RS485

```c
rpesp_result rpesp_rs485_write(const uint8_t *data, size_t len);
rpesp_result rpesp_rs485_read(uint8_t *data, size_t len, size_t *count);
```

**Rust**　`rs485_write(&mut self, bytes: &[u8]) -> Result<()>` · `rs485_read(&mut self, bytes: &mut [u8]) -> Result<usize>`

默认 115200、8N1。C 与 Rust 单次长度 1–32 字节。读取立即返回当前可用的字节，成功时 `count` 或 Rust 返回值为 0 表示当前没有数据。只处理接收缓冲区前 `count` 个字节。库不提供分帧或 Modbus 校验。

RP 的 `board::rs485_pending()` 判断是否可读，`board::rs485_read(data)` 返回实际字节数，`board::rs485_write(data)` 返回 `void`，发送时控制方向脚。ESP 的 `rp::rs485_write(bytes)` 和 `rp::rs485_read(bytes, count)` 返回 `esp_err_t`。持续高速接收时建议在 RP 端处理数据，减少远程往返。

## CAN

```c
rpesp_result rpesp_can_begin(uint16_t kbps, uint8_t listen_only);
rpesp_result rpesp_can_send(const rpesp_frame *frame);
rpesp_result rpesp_can_receive(rpesp_frame *frame);
```

**Rust**　`can_begin(&mut self, kbps: u16, listen_only: bool) -> Result<()>` · `can_send(&mut self, frame: &Frame) -> Result<()>` · `can_receive(&mut self) -> Result<Option<Frame>>`

默认硬件为 16 MHz MCP2515。RP 端 `board::can_controller()` 和 ESP 端 `rp::can_controller()` 构造同一物理设备的访问器。两端择一管理，避免交错改写寄存器。

- `begin(kbps, listen)` 重置并配置控制器。支持 125、250、500 kbit/s。C++ 默认使用 `cfg::can_kbps` 和 `cfg::listen_only`。C 和 Rust 明确传入值。首次接入可传 500 和只听模式，实际速率应与总线一致。
- `rpesp_frame`、`rpesp::Frame` 和 Rust `Frame` 的 `id` 在标准帧中最大 `0x7ff`，扩展帧最大 `0x1fffffff`。`extended`、`remote` 各取 0 或 1，`length` 为 0–8，`data` 容纳 8 字节。远程帧使用长度请求数据，没有有效数据载荷。
- `send(frame)` 成功表示已提交到 TXB0，不能据此确认总线 ACK。`receive(frame)` 每次取一帧，检查两个接收缓冲区。收到中断后可循环读取到空。C++ 的 `board::expansion_irq()` 返回中断是否有效，ESP 的 `rp::can_pending(bool &pending)` 读取该状态。
- C++ 的 `rpesp::CanResult` 依次可为 `ok`、`busy`、`empty`、`invalid`、`io`、`mode_error`，C 对应 `RPESP_OK`、`RPESP_FULL`、`RPESP_EMPTY`、`RPESP_INVALID`、`RPESP_IO`、`RPESP_STATE`。CAN 访问器把 SPI 传输失败归为 I/O 错误，链路原因另查统计。

## 底层接口

实现自定义驱动时使用 [RP 公共头](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/rp2350/include/board.hpp) 或 [ESP 公共头](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/esp32c5/rp_esp_bsp/include/board.hpp)。这些函数直接操作板间握手，不能与运行中的协议服务或后台任务交错使用。

| 平台 | C++ 函数                                    | 约束                                                                                                                  |
| ---- | ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| RP   | `board::link_selected()`                    | 返回 CS 当前是否有效                                                                                                  |
| RP   | `board::queue_reply(value)`                 | 尝试放入一个回复字节并拉高 READY。片选有效、已有回复或发送 FIFO 不可写时返回 `false`                                  |
| RP   | `board::take_request(value)`                | 有字节时读取并拉低 READY，成功为 `true`                                                                               |
| ESP  | `board::init_link()`、`board::peer_ready()` | 配置板间 SPI 与握手脚，读取 READY 电平                                                                                |
| ESP  | `board::exchange(request, reply)`           | 低有效 CS 内全双工交换一个字节；对端未准备好时返回 `ESP_ERR_INVALID_STATE`，等待 READY 拉低超时返回 `ESP_ERR_TIMEOUT` |

协议帧、序号、CRC、唤醒时序及队列确认规则见[协议设计](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Protocol)和[通信说明](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Communication)。`rp_wire`、`board::wake` 和 `rp::detail` 属于实现层，应用优先使用公开入口。
