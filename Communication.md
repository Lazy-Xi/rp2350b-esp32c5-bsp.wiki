# 通信恢复、能力协商和事件

## 建立连接

两端使用同一份项目配置，分别包含本端的 `rpesp.hpp`。RP 初始化后持续调用 `rpesp::poll()`。若禁用了自动初始化，先调用 `rpesp::init_peripherals()` 再使用总线。C5 在创建业务任务前调用一次 `rpesp::init()`。

C5 的首次远程外设访问会自动协商。需要查看结果或排查兼容性时，主动调用以下接口。

```cpp
rpesp::Capabilities peer;
esp_err_t err = rp::negotiate(peer);
if (err == ESP_OK && peer.ready && peer.options.rs485) {
    // 现在可以访问 RP 的 RS485 总线。
}
```

| 接口                      | 作用                                                               |
| ------------------------- | ------------------------------------------------------------------ |
| `rp::read_info(info)`     | 只读取基础信息，适合诊断旧固件                                     |
| `rp::probe(info)`         | 执行完整协商，返回基础信息                                         |
| `rp::negotiate(peer)`     | 读基础信息及配置快照，检查两端配置是否一致                         |
| `rp::recover()`           | 重新同步并协商，返回操作状态                                       |
| `rp::read_status(status)` | 读取当前就绪、CAN 中断、RS485 待读和应用标志，不消耗外设数据       |
| `rp::link_stats()`        | 查看帧请求、通信故障、管理帧重试、恢复、事件丢弃计数及当前连接状态 |

协议和能力表版本不匹配返回 `ESP_ERR_INVALID_VERSION`。旧 RP 缺少能力查询时返回 `ESP_ERR_NOT_SUPPORTED`。字段不一致返回 `ESP_ERR_INVALID_RESPONSE`。收到有效能力帧后即使字段不符，也能查看 peer.options 排查差异。未收到有效能力帧时，不能将输出对象当作对端数据。

协议采用严格匹配。两端核对编译期设置，不在线修改时钟或引脚。C5 本地 I²C 和 INA226 字段反映共享配置。ready 是 RP 的动态初始化状态，不参与一致性比较。配置一致不能证明外设已接通，设备实测速率也可能有分频误差。

## 故障恢复

- C5 串行发送远程操作。每帧等待预算 2 秒，单字节另有握手时限。锁等待、管理帧重试和协商可能使一次 API 调用超过 2 秒。
- 断线、错序、CRC 或帧长度错误会使连接失效。新起始字节丢弃残帧。仅信息、能力、事件查询允许再试一次。外设返回的合法错误直接交给调用方。
- 下一次业务请求先重新协商。后台事件任务也会重连，并每 32 次成功采样重新核对配置。未启动任务时可自行调用 `rp::recover()`。未检测到的对端热重启不会立即触发重协商。
- 应答丢失时，写入、清标志寄存器读取、RS485 接收等操作可能已经完成。先核实设备状态。库不会自动重发这些操作，也不会复位 MCU 或重设输出。

## RP 主动上报

板间已有 READY 线（RP GP4 → C5 GPIO6）。在 SPI 空闲时由 RP 发出有数据的通知，C5 的后台任务响应中断并通过 SPI 读取消息。整个过程保持 C5 为时钟源。无需增加连线。双方都应更新固件。

RP 初始化后，在持续调用 `rpesp::poll()` 的同一核心发布消息。以下示例仅在采样完成时执行一次。

```cpp
rpesp::Message sample{.type = 3, .value = 1234, .size = 2, .payload = {0x12, 0x34}};
if (!rpesp::send_event(sample)) {
    // 发送队列满，保留本次采样或记录丢弃计数。
}
```

C5 在启动应用时调用一次以下代码。

```cpp
ESP_ERROR_CHECK(rpesp::init());
ESP_ERROR_CHECK(rp::start_push(2000));
```

在 C5 应用任务中读取本地队列。这里不会发起 SPI 事务。

```cpp
rpesp::Message sample;
while (rpesp::next_event(sample)) {
    if (sample.type == 3) {
        // 处理 sample.value 和 sample.payload 的前 sample.size 字节。
    }
}
```

| C5 模式                | 触发条件                             | 适合场景              |
| ---------------------- | ------------------------------------ | --------------------- |
| `rpesp::poll()`        | 应用显式调用                         | 自行调度通信          |
| `rp::start_events(ms)` | 定时任务                             | 固定间隔采样          |
| `rp::start_push(ms)`   | READY 上升沿、本地发送入队或定时到期 | RP 主动上报、双向消息 |

两种后台模式共用一个任务，不能同时启动。切换前调用 `rp::stop_events()`，等待 `rp::events_running()` 为假。start_push 参数范围 1–60000 ms，默认 500 ms，决定兜底采样周期。只有应用消息能主动唤醒，CAN 中断、RS485 待读和 flags 仍在每次通信采样时更新。需要快速感知这些状态时请缩短该周期。

状态查询完成后可用 `rp::link_stats().push_supported` 判断对端是否声明支持唤醒。旧版 RP 若支持消息队列但没有唤醒能力，会继续定时采样。wake_errors 统计进入空闲监听失败次数。GPIO6 由 BSP 独占，GPIO 中断服务可与其他引脚共用。ISR 只通知后台任务，SPI 操作由任务串行完成。接收队列已满时退回定时检查，避免持续中断。实际响应延迟取决于两端调度、SPI 占用和应用取队列频率。

### 实板验证步骤

1. 同时烧录 [RP 上报示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/rp/src/main.cpp) 和 [C5 接收示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/c5/main/src/main.cpp)，观察 C5 日志中连续递增的 RP sample 序号。
2. 用逻辑分析仪同时观察 READY、CS、SCLK。无消息时进入空闲监听，READY 应保持低电平。等待下一次 RP 采样，确认 READY 上升在 CS 断言及首个 SCLK 之前。仅看日志无法区分中断和兜底采样。
3. 空闲时从 C5 调用 `rp::read_info()`，确认先出现无时钟的 CS 唤醒脉冲，再恢复正常逐字节传输。分别重启两端，观察通信恢复和队列是否按预期清空。

## 板间事件轮询

`rpesp::Message` 携带 16 位 type、32 位 value 和可选的 0–20 字节 payload。size 指明有效长度。应用在两端约定类型编号和字节含义，例如 1 为请求、2 为响应。同一类型或相同内容的多次发送各占一个队列位置。

| 调用                      | RP2350B                                          | ESP32-C5                                       |
| ------------------------- | ------------------------------------------------ | ---------------------------------------------- |
| `rpesp::send_event(msg)`  | 将消息复制到本地发送队列                         | 同左                                           |
| `rpesp::poll()`           | 推进 SPI 从机握手，返回 void，主循环需要频繁调用 | 发起一次状态查询，按需交换消息，返回 esp_err_t |
| `rpesp::next_event(msg)`  | 立即取出一条已收到的消息，无消息时返回 false     | 同左                                           |
| `rpesp::pending_events()` | 尚未收到对端确认的发送条数                       | 同左                                           |

两端初始化后，按需发送。队列满或 size 大于 20 时返回 false，调用方自行决定何时再试。

```cpp
rpesp::Message request{.type = 1, .value = 42, .size = 2, .payload = {0xaa, 0x55}};
bool queued = rpesp::send_event(request);
```

C5 在应用循环中定期执行下列逻辑。失败后保留队首，继续轮询即可，不要将原消息再次入队。通信失败时可延长轮询间隔。

```cpp
const auto result = rpesp::poll();
rpesp::Message msg;
while (rpesp::next_event(msg)) {
    if (msg.type == 2) {
        // 使用 msg.value 关联请求，按 msg.size 读取 msg.payload。
    }
}
```

RP 在运行 poll 的同一核心收发消息。每次处理应尽量短，避免延误下一字节握手。完整示例见 [RP 上报](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/rp/src/main.cpp) 和 [C5 接收](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/c5/main/src/main.cpp)。

- 每端独立的发送、接收队列各容纳 8 条消息。接收队列满时暂停确认，已排队的数据不会被新消息覆盖。即使发送积压也要继续轮询并消费接收队列。
- SPI 时钟由 C5 提供。每次 C5 轮询每个方向最多传递一条新消息，RP 发出的消息通常在下一轮轮询得到确认。启用 start_push 后，RP 可通过 READY 通知 C5 立即发起传输。
- 确认表示对端已入队。业务执行结果需要另发响应。传输期间使用消息编号去重，丢失确认时会再次传送同一队首。队列和去重记录仅保存在 RAM，重启后可能丢失或重复。重要操作应加业务编号并自行确认。
- C5 的 poll 会等待 SPI 事务和必要的重连。对延迟敏感的应用可用 `rp::start_events(interval_ms)` 代替手动 poll，应用只需收发本地消息。各模式共用同一组队列。RP 始终需要轮询。上述接口都供普通任务或主循环使用。
- 旧 RP 不支持应用队列时，C5 在有消息待发时返回 `ESP_ERR_NOT_SUPPORTED`。请同时更新两端。状态通知使用单独的 `rp::Event` 队列，与 `rpesp::Message` 分开消费。

## 异步状态事件

```cpp
// ESP32-C5，初始化后启动一次
ESP_ERROR_CHECK(rp::start_events(100));

// 在应用循环中消费
rp::Event event;
while (rp::next_event(event)) {
    if (event.kind == rp::EventKind::rs485_rx && event.value) {
        // 由唯一的接收任务读取并处理数据。
    }
}
```

可选择手动调用 `rp::poll_events()` 代替后台任务。两者共用采样状态和队列。后台任务每次采样完成后等待配置的毫秒数，按 FreeRTOS 节拍取整，失败时至少等待约 500 ms。停止用 `rp::stop_events()`，等待 `rp::events_running()` 为假后可重新启动。正在进行的事务会先结束。以上接口供任务调用，不能从中断调用。

| EventKind                   | value 或 error                                                      |
| --------------------------- | ------------------------------------------------------------------- |
| connected                   | 已通过协商的协议版本                                                |
| disconnected / incompatible | 通信错误或配置不兼容的 ESP 错误码                                   |
| ready / can_irq / rs485_rx  | 新电平 0 或 1，CAN 为低有效引脚的逻辑有效值                         |
| flags                       | RP 同一核心调用 `board::set_event_flags(mask)` 发布的 32 位应用状态 |

状态事件按变化入队，连接后从全零基线开始采样。队列保留最新 16 项，溢出时丢弃最旧项并累计 dropped_events。队列读取不等待 SPI。状态采样可能遗漏短脉冲，持续有效也不会重复报告。发现积压或丢事件时使用 read_status 核对并排空数据。高频计数、连续串口接收和 CAN 满载处理应放在 RP 本地。

## 接入其他驱动

| 通道        | RP2350B 本地接口                                  | ESP32-C5 接口                                               | 扩展边界                                                                                                         |
| ----------- | ------------------------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| SPI         | `board::spi_device`、`board::expansion_exchange`  | `rp::spi_device`、`rp::spi`                                 | 槽 0–3，8 位 MSB 优先，模式 0–3。槽 4 由 CAN 使用                                                                |
| I²C         | `board::i2c_write/read/write_read` 对应三个函数   | `rpesp::I2cDevice::transfer`、`board::local_i2c`、`rp::i2c` | 7 位地址，支持重复起始，可自定义寄存器地址和帧格式                                                               |
| RS485       | `board::rs485_write/read`、`board::rs485_pending` | `rp::rs485_write/read`、`rp::read_status`                   | 半双工、8 数据位，校验 none/even/odd，1 或 2 停止位。上层负责帧边界、CRC 和应答时限                              |
| CAN         | `board::can_controller()`                         | `rp::can_controller()`                                      | MCP2515 经典 CAN 原始帧，支持标准、扩展和远程帧。传输和等待函数可注入 [Mcp2515](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/shared/include/rpesp/can.hpp) |
| 双 MCU 链路 | `board::queue_reply/take_request`                 | `board::peer_ready/exchange`                                | 字节握手由 BSP 独占。自定义链路时不要同时运行原协议服务或后台任务                                                |

SPI 示例使用模式 3、目标 1 MHz。请按器件手册设置实际参数。

```cpp
auto device = rp::spi_device(0, {.mode = 3, .khz = 1000});
uint8_t command[]{0x80}, data[2]{};
esp_err_t err = device.write_read(command, data, 0xff);
```

RP 改用 `board::spi_device`，返回 bool。transfer 是等长全双工，write_read 在一次片选内发送命令再用填充字节读数据，命令与读数据共计最多 32 字节。khz 为 0 时沿用板级速率。硬件按可用分频生成时钟，事务结束恢复默认配置。远程 RS485 每次最多 32 字节，不能把分次写入当作一次连续的总线帧。
