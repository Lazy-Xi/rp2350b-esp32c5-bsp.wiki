# RP2350B + ESP32-C5 开发指南

这个 BSP 让 ESP32-C5 通过 SPI 访问 RP2350B 上的外设，也支持 RP 主动上报消息。C、C++ 和 Rust 应用共用同一套通信协议。

## 第一次使用

1. 准备 [Windows](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Windows) 或 [macOS](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Build#macos-构建) 工具链。只运行主机测试时，无需开发板和嵌入式 SDK。
2. 在项目根目录运行[回环测试](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Quick-Start#运行回环测试)。默认应有 3 项通过，启用 Rust 后为 4 项。
3. 核对 [PCB6_1 接线](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Hardware)，用两端相同的 `link` 配置[构建并烧录](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Quick-Start#首次上板)。ESP 日志中应出现递增的 `RP sample`。
4. 如果没有收到消息，先看[故障排查](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Quick-Start#故障排查)，再按[通信时序](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Communication)检查 READY 和 SPI。

## 按任务查阅

| 任务 | 入口 |
| --- | --- |
| 选择 CMake 预设、配置 VS Code、安装库 | [构建与安装](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Build) |
| 在现有项目使用 C ABI、C++ 或 Rust | [语言接入](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Languages) |
| 实现 RP 主动上报和 ESP 事件轮询 | [收发示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Quick-Start#收发消息) · [通信与恢复](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Communication) |
| 使用 SPI、I²C、RS485、CAN 和 GPIO | [外设示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Quick-Start#使用外设) · [API 参考](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/API) |
| 排查版本、能力和返回值 | [能力协商](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/API#能力协商) · [错误码](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/API#返回值) · [协议设计](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Protocol) |

[源码](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp) · [示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/tree/main/examples) · [原始文档](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/tree/main/docs) · [持续集成](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/actions)
