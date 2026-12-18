# C、C++ 与 Rust 接入

[首次构建与收发示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Quick-Start) · [API 参考与返回值](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/API) · [README](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/README.md)

两端各链接一份 BSP。RP2350B 使用 Pico SDK，ESP32-C5 使用 ESP-IDF。两端应用可以选不同语言，需保持协议版本和板级配置一致。每端由一个应用负责初始化，禁止从多个语言入口重复初始化同一硬件。

| 入口                                                                               | 用途                                                           |
| ---------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| [rpesp/bsp.h](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/shared/include/rpesp/bsp.h)                                       | C ABI v1，使用定宽字段，缓冲区由调用方管理                     |
| [RP](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/rp2350/include/rpesp.hpp) / [ESP](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/esp32c5/rp_esp_bsp/include/rpesp.hpp) | C++23 原生接口，含模板设备封装                                 |
| [rpesp-sys](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/rust/rpesp-sys/src/lib.rs)                                          | Rust 原始 FFI，调用者负责指针和生命周期                        |
| [rpesp](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/rust/rpesp/src/lib.rs)                                                  | Rust `no_std` 封装，使用切片、`Result` 和 `Option`，无需堆分配 |

## 构建示例

先按[构建说明](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Build)准备两端 SDK。默认示例是 C++，只在选择 Rust 时才需要 Cargo 和对应目标。

```sh
cmake --preset default -DRPESP_EXAMPLE_LANGUAGE=c
cmake --build --preset firmware

rustup target add thumbv8m.main-none-eabi riscv32imac-unknown-none-elf
cmake --preset default -DRPESP_EXAMPLE_LANGUAGE=rust
cmake --build --preset firmware

cmake --preset default -DRPESP_EXAMPLE_LANGUAGE=cpp
cmake --build --preset firmware
```

语言选项保存在 CMake 缓存里。使用同一构建目录会替换原固件。单独构建一端可把 `firmware` 换成 `rp2350` 或 `esp32c5`。RP 使用 `thumbv8m.main-none-eabi` 匹配 Pico SDK 的 softfp 调用约定。ESP 使用 `riscv32imac-unknown-none-elf`，由 ESP-IDF 启动 FreeRTOS。

[C 示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/c/src/main.c)和 [Rust 示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/rust/src/lib.rs)中，ESP 启动 READY 中断任务并发送类型 1 的消息，RP 轮询并回复类型 2。Rust 示例沿用 C 入口提供的 SDK 启动和延时函数。

## C 项目

沿用 C++ 工程的[链接配置](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Build#下游工程)。RP 链接 `rpesp::bsp`，ESP 组件声明 `PRIV_REQUIRES rp_esp_bsp`。应用代码可以使用 C11，工程仍须启用 C++23 编译器和 SDK 链接步骤。头文件为 `<rpesp/bsp.h>`，与 Pico 板型头 `rpesp.h` 分开。

```c
#include <rpesp/bsp.h>

rpesp_result send_sample(uint32_t value) {
    const rpesp_message m = {.type = 3, .value = value};
    return rpesp_send(&m);
}
```

启动时先检查 `rpesp_abi_version() == RPESP_ABI_VERSION` 并调用 `rpesp_init()`。关闭自动外设初始化时可调用 `rpesp_init_peripherals()`。之后从同一个核心的任务上下文定期调用 `rpesp_poll()`。ESP 可改用后台任务。所有指针只在调用期间借用，发送时只拷贝有效载荷，接收时只在成功后读取输出。ABI 结构体用于本机调用，板间传输沿用原协议的编码和 CRC。

## Rust 项目

从相邻仓库引用，或将路径改成安装目录下的 `share/rpesp/rust/rpesp`。

```toml
[dependencies]
rpesp = { path = "../rp2350b-esp32c5-bsp/rust/rpesp" }

[lib]
crate-type = ["staticlib"]

[profile.release]
panic = "abort"
```

```rust
use rpesp::{Board, Message, Result};

fn send_sample(board: &mut Board, value: u32) -> Result<()> {
    board.send(&Message::new(3, value, b"sample")?)?;
    board.poll()
}
```

在 SDK 入口调用导出的 Rust 函数，通过 `Board::init()?` 取得唯一句柄。句柄不可跨线程移动，释放句柄不会反初始化硬件。应用的 `staticlib` 需要提供 panic handler。依赖 crate 提供 API，最终固件还需要链接对应 BSP、C++ 运行库和 SDK。参照 [CMake 集成](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/cmake/rust.cmake)用 Cargo 编译应用静态库，再交给 SDK 的链接脚本生成 ELF。外部项目请替换示例包名、归档名和工作目录。

## 行为约定

| 功能                   | C                                                          | Rust                                                            |
| ---------------------- | ---------------------------------------------------------- | --------------------------------------------------------------- |
| 消息                   | `rpesp_send/receive/pending`                               | `send/receive/pending`                                          |
| 能力                   | `rpesp_get_capabilities`                                   | `capabilities`                                                  |
| RP 发布状态位          | `rpesp_set_flags`                                          | `set_flags`                                                     |
| ESP 恢复与统计         | `rpesp_recover/get_stats/read_status`                      | `recover/stats/read_status`                                     |
| ESP 链路事件           | `rpesp_start_events/next_event/stop_events/events_running` | `start_events/start_push/next_event/stop_events/events_running` |
| RP 本地或 ESP 远程外设 | `rpesp_gpio/relay/pwm/spi/i2c/rs485_write/rs485_read`      | 同名去掉前缀                                                    |
| MCP2515                | `rpesp_can_begin/can_send/can_receive`                     | `can_begin/can_send/can_receive`                                |
| ESP 本地               | `rpesp_local_i2c/read_power`                               | `local_i2c/read_power`                                          |

- RP 的能力查询返回本地配置和就绪状态。ESP 发起完整协商，检查与当前配置的兼容性。特性位见 C 头文件和 Rust 的 `feature` 模块。
- 每条应用消息最多 20 字节，每方向队列深度 8。发送成功表示入队，`pending` 是待确认发件数。队满返回 `RPESP_FULL` 或 `Error::Full`，空队列返回 `RPESP_EMPTY` 或 `Ok(None)`。RP 必须持续轮询才能推进握手。
- ESP 用 `rpesp_start_events(ms, 0)` 定时轮询，或用 `rpesp_start_events(ms, 1)` 开启 READY 唤醒，间隔为 1–60000 ms。停止是异步的，重启前等运行状态变为假。链路事件与应用消息各有独立队列。恢复操作重新协商，避免重放结果不明的写操作。
- SPI 传输长度为 1–32 字节，收发等长。槽 0–3 支持模式 0–3，频率单位 kHz，0 采用默认值。槽 4 留给 CAN，模式和频率填 0。I²C 地址范围为 0x08–0x77，收发各至多 32 字节。CAN 使用 125、250 或 500 kbps。一次只由一个应用操作控制器。
- 在不支持的平台调用专用接口返回 `RPESP_UNSUPPORTED` 或 `Error::Unsupported`。C ABI 版本与板间协议版本独立。

## 主机验证

```sh
cargo test --workspace
cmake --preset default -DRPESP_TEST_RUST=ON
cmake --build --preset check
```

`rpesp.loop` 包含 C → C++ 模拟回环，`rpesp.rust` 通过 Rust → C ABI → C++ 模拟回环检查协商、恢复、消息内容和确认。主机测试不需要开发板。真实 READY 中断、SPI 时序和外设电气行为仍需[板上验证](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Communication)。
