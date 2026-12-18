# 从构建到双板通信

首次联调建议使用 **C++ 示例和 `link` 预设**。这个组合不需要外接传感器。RP 每秒发送一次计数值，ESP 串口日志能直接显示收到了什么。确认板间通信后，再换成实际项目的外设配置。

[准备环境](#准备环境) · [运行回环测试](#运行回环测试) · [首次上板](#首次上板) · [接入应用](#接入应用) · [收发消息](#收发消息) · [使用外设](#使用外设) · [故障排查](#故障排查) · [API 参考](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/API)

## 准备环境

在仓库根目录执行命令。只跑主机测试时不需要嵌入式 SDK 或开发板。

| 目标     | 准备项                                             | 如何确认                                                                                                               |
| -------- | -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 主机     | CMake 3.22+、Ninja、支持 C11 和 C++23 的本机工具链 | `cmake --version`、`ninja --version`、`cmake --list-presets`                                                           |
| RP2350B  | 独立 Pico SDK 2.2、Arm GNU 工具链、SDK 所用 Python | `arm-none-eabi-g++ --version`，`PICO_SDK_PATH` 下有 `external/pico_sdk_import.cmake`。使用 USB 功能还需 SDK 的 TinyUSB |
| ESP32-C5 | ESP-IDF 6.1、配套 Python、RISC-V GCC               | 在已激活的 IDF 终端运行 `idf.py --version`。Windows 使用 EIM 时可由构建脚本单独激活                                    |
| Rust     | Cargo、rustc，编译固件时另装对应目标               | `cargo --version`、`rustup target list --installed`                                                                    |

macOS 请先按[macOS 构建说明](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Build#macos-构建)安装依赖。首次使用 ESP32-C5 时，先[安装 EIM、ESP-IDF 和 C5 工具链](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Build#esp32-c5-与-esp-idf)。之后每次新开终端运行 `eim shell v6.1`，在同一子 Shell 中完成构建、烧录和日志监控。

Windows 下可用 `-DPICO_SDK_PATH:PATH=...` 指定 SDK 根目录，用 `-DRPESP_EIM_CONFIG:FILEPATH=...` 指定 EIM 的 `eim_idf.json`。若已在 IDF 终端中，传空值 `-DRPESP_EIM_CONFIG:FILEPATH=`。路径包含空格时给整个参数加双引号。详见[构建配置](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Build)。

## 运行回环测试

### C 和 C++

```sh
cmake --preset default -DRPESP_TEST_RUST=OFF -DRPESP_EXAMPLE_LANGUAGE=cpp
cmake --build --preset check
```

正常时 CTest 报告三个用例通过。`rpesp.wire` 检查协议与帧处理，`rpesp.peripherals` 使用模拟硬件验证 RP 外设，`rpesp.loop` 运行 ESP 客户端和 RP 服务，包含 C 语言收发、错误恢复、队列和 READY 唤醒。失败时执行 `ctest --preset default --output-on-failure` 查看具体断言。

### 加入 Rust

```sh
cargo test --locked --workspace
cmake --preset default -DRPESP_TEST_RUST=ON
cmake --build --preset check
```

Cargo 测试覆盖消息边界、错误映射和 CRC 向量。CTest 应多出 `rpesp.rust`，验证 Rust 调用 C ABI 后经过模拟 SPI 往返，返回消息类型、载荷和待确认数符合预期。`RPESP_TEST_RUST` 控制主机回环，`RPESP_EXAMPLE_LANGUAGE` 控制固件语言，二者相互独立。

## 首次上板

### 1. 确认连线

按[硬件配置](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Hardware)核对板型。首次测试断开外部负载。对照下表检查两端同一信号的连接，尤其是 CS 和 READY。GPIO 编号不是排针序号。

| 信号  | ESP32-C5 | RP2350B | 方向                             |
| ----- | -------- | ------- | -------------------------------- |
| MOSI  | GPIO2    | GP0     | ESP → RP                         |
| MISO  | GPIO3    | GP3     | RP → ESP                         |
| SCLK  | GPIO0    | GP2     | ESP → RP                         |
| CS    | GPIO1    | GP1     | ESP → RP，低有效                 |
| READY | GPIO6    | GP4     | RP → ESP，用于字节握手和空闲唤醒 |

### 2. 构建基础通信固件

```sh
cmake --preset default -DRPESP_PROFILE=link -DRPESP_EXAMPLE_LANGUAGE=cpp -DRPESP_TEST_RUST=OFF
cmake --build --preset firmware
```

只构建一端时把 `firmware` 改成 `rp2350` 或 `esp32c5`。使用同一目录切换语言或配置会替换已有产物。需要保留多个版本时参考[独立构建目录](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Build#本地开发)。

| 平台 | 构建产物                                                           | 下载方式                                                                      |
| ---- | ------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| RP   | `build/rp/rpesp_rp2350b.elf` 和同名 `.bin`                         | 示例按 2 MiB Flash 布局。用匹配 RP2350B 的 SWD 调试器下载 ELF，复位并继续运行 |
| ESP  | `build/esp32c5/rpesp_esp32c5.bin`、引导程序、分区表和 `flash_args` | 首次下载使用完整烧录参数。单独写应用 bin 不会安装引导程序和分区表             |

在已激活且版本一致的 ESP-IDF 环境中，以下命令从仓库根目录启动。Windows 下将 `COM7` 换成实际的 ESP 串口。`flash` 会写入设备，先确认目标板与端口。只看日志时将 `flash monitor` 改为 `monitor`。

```sh
idf.py -C examples/c5 -B build/esp32c5 -p COM7 flash monitor
```

macOS 请在插入 ESP 板前后各运行一次 `ls /dev/cu.*`，对比新增的[串口设备](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c5/get-started/establish-serial-connection.html)。将下方端口替换为实际设备名。若尚未烧录，确认目标后将最后的 `monitor` 换为 `flash monitor`。

```sh
idf.py -C examples/c5 -B build/esp32c5 -p /dev/cu.usbserial-1401 monitor
```

### 3. 验证通信

1. 启动 [RP 示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/rp/src/main.cpp)，再启动 [ESP 示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/c5/main/src/main.cpp)。如果先启动 ESP，RP 上线后后台任务会继续协商。
2. 在 ESP 日志中查找 `RPESP` 和 `RP sample`。正常时计数递增。以下是预期内容，日志时间和初始数值可能不同。

```text
RPESP: RP sample 0
RPESP: RP sample 1
RPESP: RP sample 2
```

3. ESP 的 `start_push(2000)` 设置的是空闲兜底间隔。RP 每秒入队一次，正常时 READY 会提前唤醒 ESP。区分中断和定时兜底的方法见[实板验证步骤](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Communication#实板验证步骤)。
4. `link` 配置下 `ready` 可以为 0，应用消息仍能交换。不要把外设初始化状态当成板间通信指示灯。要使用外设，再将两端一起切到 `board` 或 `custom`。

### 4. 切换到 C 或 Rust 示例

```sh
cmake --preset default -DRPESP_PROFILE=link -DRPESP_EXAMPLE_LANGUAGE=c
cmake --build --preset firmware
```

```sh
rustup target add thumbv8m.main-none-eabi riscv32imac-unknown-none-elf
cmake --preset default -DRPESP_PROFILE=link -DRPESP_EXAMPLE_LANGUAGE=rust
cmake --build --preset firmware
```

[C 示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/c/src/main.c)和 [Rust 示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/rust/src/lib.rs)执行一次请求和回复。ESP 发送 `type=1, value=42`，RP 保留数值和载荷，把类型改为 2 并回传。两者没有默认串口打印。可在 ESP 的接收分支设置断点，观察类型 2 和数值 42。Rust 示例还会回传四字节 `ping`。需要连续串口输出时使用 C++ 示例。

## 接入应用

### 选择板级配置

| 预设     | 适用情况                         | 初始化行为                                  |
| -------- | -------------------------------- | ------------------------------------------- |
| `link`   | 先验证通信，或从最少功能开始     | 关闭扩展功能和自动初始化                    |
| `custom` | 需要两端 I²C、INA226 和通用 GPIO | 自动初始化启用的外设                        |
| `board`  | 启用板级预设中的全部外设         | 自动初始化总线。继电器与 PWM 需应用显式写入 |

修改配置时，在自己的工程中复制 [project_config.hpp](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/include/project_config.hpp)，两端使用同一份文件。即使应用使用 C 或 Rust，这个配置回调仍由 BSP 的 C++ 编译器执行。下例用仓库内的配置演示传参。该文件会禁用 RS485 与继电器、允许复用引脚并把 I²C 设置为 400 kHz，使用前核对实际电路。

```sh
cmake --preset default -DRPESP_PROFILE=board -DRPESP_CONFIG_FILE:FILEPATH=examples/include/project_config.hpp
cmake --build --preset firmware
```

换回默认配置可执行 `cmake --preset default -DRPESP_PROFILE=board -DRPESP_CONFIG_FILE:FILEPATH= -DRPESP_EXAMPLE_LANGUAGE=cpp -DRPESP_TEST_RUST=OFF`，再重新构建两端。配置是编译期选项，单独修改一端可能导致协商失败。

### 选择应用入口

- **Pico SDK**。在 `pico_sdk_init()` 后用 `add_subdirectory` 引入仓库根目录，应用链接 `rpesp::bsp`。板型配置必须早于 Pico SDK 导入。可对照 [RP 工程](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/rp/CMakeLists.txt)。
- **ESP-IDF**。在导入 IDF 前把 `esp32c5/rp_esp_bsp` 加入 `EXTRA_COMPONENT_DIRS`，应用组件声明 `PRIV_REQUIRES rp_esp_bsp`。保留仓库中的 `shared` 和 `cmake` 目录，不能只复制组件子目录。可对照 [ESP 工程](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/c5/CMakeLists.txt)。
- **Rust**。应用依赖 `rust/rpesp`，从 SDK 入口进入 Rust 的 `staticlib`。可复用 [C 入口](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/c/src/main.c) 和 [Cargo 链接步骤](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/cmake/rust.cmake)。RP 使用软浮点调用约定的 `thumbv8m.main-none-eabi`，ESP 使用 `riscv32imac-unknown-none-elf`。依赖和 panic handler 见[三语言接入](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Languages)。

## 收发消息

以下片段是放入应用的函数，完整启动代码见上面的示例。每端只初始化一次。RP 必须持续轮询，ESP 在手动轮询和后台任务中选一种。两端类型号与载荷编码由应用约定，建议用 `value` 传递请求编号。

### RP 用 C 发布采样值

在 RP 的 `main` 中检查 `rpesp_init()` 的结果。在每轮主循环都调用 `rpesp_poll()`，只在产生新样本时调用下列函数。若返回 `RPESP_FULL`，保留样本、继续轮询，等有空间后再试。不要在等待队列腾空时停止轮询。

```c
#include <rpesp/bsp.h>

rpesp_result publish_sample(uint32_t sequence, uint16_t raw) {
    const rpesp_message message = {
        .value = sequence,
        .type = 3,
        .size = 2,
        .payload = {(uint8_t)raw, (uint8_t)(raw >> 8)}
    };
    return rpesp_send(&message);
}
```

### ESP 用 C++ 接收

在 `app_main` 中先检查 `rpesp::init()`，再检查 `rp::start_push(500)`。从应用任务反复调用下列函数。两字节样本按小端还原。示例中的 `3` 和两字节载荷与上面的自定义发送函数配套，原仓库计数示例只使用 `value`。

```cpp
#include "rpesp.hpp"
#include "esp_log.h"

void drain_samples() {
    rpesp::Message m;
    while (rpesp::next_event(m)) {
        if (m.type == 3 && m.size == 2) {
            const unsigned raw = m.payload[0] | (unsigned(m.payload[1]) << 8);
            ESP_LOGI("sample", "seq=%lu raw=%u", static_cast<unsigned long>(m.value), raw);
        }
    }

    rp::Event event;
    while (rp::next_event(event)) {
        if (event.error != ESP_OK)
            ESP_LOGW("link", "%s", esp_err_to_name(event.error));
    }
}
```

例如 `publish_sample(7, 0x1234)` 对应载荷 `34 12`，接收结果应为 `seq=7 raw=4660`。若应用还有其他类型的消息，应在同一个循环内分发。取出的消息不会自动放回队列。

### ESP 用 Rust 手动轮询

在 SDK 启动后取得 `let mut board = Board::init()?;`，将 `&mut board` 传给下列函数。每次调用推进一次协议并取走当前消息。回调可用于记录或转交样本。需要链路通知时另用 `board.next_event()?` 消费。

```rust
use rpesp::{Board, Result};

pub fn poll_samples(board: &mut Board, mut on_sample: impl FnMut(u32, u16)) -> Result<()> {
    board.poll()?;
    while let Some(m) = board.receive()? {
        if let (3, [lo, hi]) = (m.kind(), m.payload()) {
            on_sample(m.value(), u16::from_le_bytes([*lo, *hi]));
        }
    }
    Ok(())
}
```

发生通信错误时，记录 `board.stats()?`，等待一段时间后调用 `board.recover()` 或继续轮询。若使用 `board.start_push(500)?`，从上面的函数中去掉 `board.poll()?`，只消费本地队列。Rust 句柄保留在创建它的任务中。

### 发送完成的判断

| 观察结果             | 已发生的事情               | 应用下一步                               |
| -------------------- | -------------------------- | ---------------------------------------- |
| `send` 成功          | 消息进入本地发送队列       | 两端继续推进通信，不要反复提交相同消息   |
| `pending()` 归零     | 已发队列没有待确认项       | 如果需要执行结果，继续等待业务回复       |
| 收到同一请求号的回复 | 对端应用按照约定返回了结果 | 检查回复类型和业务状态，将请求标记为完成 |

如果执行动作的设备可能重启，应用需自行决定如何持久化请求号和去重。链路恢复无法证明上次动作是否已经发生。

## 使用外设

先切换到启用目标外设的配置。下面的接口示例假定已经完成初始化。设备地址、寄存器和时序均应按实际设备选择。

### ESP 检查能力并读取 RP 的 I²C 设备

```c
#include <rpesp/bsp.h>

rpesp_result read_remote_pair(uint8_t address, uint8_t reg, uint8_t out[2]) {
    rpesp_capabilities caps;
    rpesp_result rc = rpesp_get_capabilities(&caps);
    if (rc != RPESP_OK)
        return rc;
    if (!(caps.features & RPESP_RP_I2C))
        return RPESP_UNSUPPORTED;
    if (!caps.ready)
        return RPESP_STATE;
    return rpesp_i2c(address, &reg, 1, out, 2);
}
```

发送一个寄存器地址后重复起始，读回两字节。设备在 ESP 本地时使用 `rpesp_local_i2c`，无需协商 RP。频繁采样可在连接建立和恢复时检查能力，避免每次采样都重新协商。读取 INA226 则直接用 `rpesp_read_power`。

### RP 在一个片选周期内发送 SPI 命令并读回数据

```cpp
#include "rpesp.hpp"

bool read_slot0(uint8_t command, uint8_t &value) {
    auto device = board::spi_device(0, {.mode = 0, .khz = 1000});
    uint8_t response[1]{};
    if (!device.write_read({&command, 1}, response))
        return false;
    value = response[0];
    return true;
}
```

该例使用槽 0、模式 0、1 MHz。第一个字节发送命令，第二个字节发送默认填充值 `0xff` 并接收数据。若在 ESP 端访问，改用 `rp::spi_device`，检查返回值是否为 `ESP_OK`。直接照搬 RP 的布尔检查会把成功判断反。

### 其他外设的操作顺序

| 需求         | 推荐顺序                                                                                                               |
| ------------ | ---------------------------------------------------------------------------------------------------------------------- |
| GPIO 输入    | 先选择已允许的 RP GPIO，配置 `RPESP_GPIO_INPUT`，再用 `RPESP_GPIO_READ` 采样                                           |
| CAN 监听     | 核实 16 MHz 晶振和总线速率，以只听方式调用 `rpesp_can_begin`，收到 CAN IRQ 后循环 `rpesp_can_receive` 到 `RPESP_EMPTY` |
| RS485 接收   | 在 `RS485_RX` 变化或定时采样时调用 `rpesp_rs485_read`，按实际返回长度拼接帧，读到 0 暂停                               |
| PWM 与继电器 | 先核对通道、极性和接线，使用 `rpesp_pwm` 或 `rpesp_relay`。远程写超时后先确认设备状态，避免重复执行                    |

## 故障排查

| 现象                              | 检查步骤                                                                                                                  |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| ESP 初始化成功，却没有应用消息    | 确认 RP 主循环持续运行，ESP 确实在轮询或后台任务运行。检查是否把 `next_event` 的链路事件当作应用消息                      |
| 协商返回 `INCOMPATIBLE`           | 核对两端协议版本和能力表 schema，重新构建并更新两端                                                                       |
| `BAD_RESPONSE` 稳定复现           | 比较两端 `RPESP_PROFILE`、配置头、时钟、引脚和通道数。C++ 用 `probe` 与 `negotiate` 区分信息帧和能力表错误                |
| `TIMEOUT` 或偶发校验错误          | 查看 `faults`、`retries` 是否增加。核对 READY、CS、SCLK 及 RP 轮询间隔。有效的外设超时不一定导致链路离线                  |
| `UNSUPPORTED`                     | 检查平台、功能位、手动初始化和总线号。`link` 预设默认关闭所有外设                                                         |
| `pending` 长期不降                | 检查接收端是否持续取走消息。队列满会暂缓确认，恢复空间后仍需继续交换                                                      |
| 消息只能按兜底间隔到达            | 检查 `push_supported`、`wake_errors` 和 READY 边沿。状态位变化本来就依赖轮询                                              |
| 事件有缺口                        | 检查 `dropped_events`，用 `read_status` 重新同步当前状态。缩短应用取事件的间隔                                            |
| Rust 找不到 `rpesp_*` 符号        | 核对链接的是相同架构的 BSP 和 Rust 静态库，确认最终链接由对应 SDK 执行                                                    |
| 编辑器缺头文件或找不到 Cargo 工程 | 从仓库根目录打开 VS Code。先生成[编译数据库](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Build#vs-code)，再检查 `cargo metadata --format-version 1` 能否找到工作区 |

进一步定位可查[错误码](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/API#返回值)、[时序与恢复规则](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Communication)和[配置、接线及板上验证](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Hardware)。
