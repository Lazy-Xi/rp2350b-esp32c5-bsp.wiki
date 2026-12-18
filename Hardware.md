# PCB6_1 配置与接线

来源为当前嘉立创工程“主板”，UUID 4d9a09b7d4885698。原“主板 废” PCB2 不适用。插座按 1 对 N 的反序排线推导，实物通电前检查导通。

| 连接             | 信号与引脚                              | 说明                                               |
| ---------------- | --------------------------------------- | -------------------------------------------------- |
| U3 与 C5         | C5 MOSI 2、MISO 3、CLK 0、CS 1、READY 6 | RP GP0、3、2、1、4 依次对应                        |
| J1 ↔ SPI 分线 J5 | SCK 10、MISO 8、MOSI 11、CS 6/7/9/15    | 槽号 0–3，未选中从机必须释放 MISO                  |
| J2 ↔ CAN J6      | 共享 SPI1，CS 5、INT 29                 | 槽 4，中断低有效                                   |
| J11 ↔ RS485 J5   | TX 12、RX 13、DIR 14                    | 默认 115200 8N1，默认接收。外部 5V 供电需另核对 H5 |
| J3–J6            | RP SDA 18、SCL 19                       | 同一 I²C1                                          |
| J7、J8、U9       | C5 SDA 4、SCL 5、ALERT 10               | 同一 I²C，GPIO10 保留                              |
| J9、J10          | RELAY0–7 对应 GP20–27                   | 每组 IN1 到 IN4，按跳帽确认物理电平                |
| H2、H3           | PWM0–3 对应 GP28、30、32、34            | 周期 65536 个系统时钟，比较值 0–65535              |
| J12、J14         | 36/37、47/46/45/44                      | 默认通用 GPIO                                      |
| H2/H3/H4         | RP 31、33、35–47，C5 8、9、23、24       | C5 GPIO15 保留，检查启动绑带和上下拉               |
| J13、H5          | SWD、供电                               | 不由库驱动                                         |

PCB6_1 用插座接 RP 模块，网名只能确认模块外部连接。模块内的 SPI0、I²C1、继电器与 PWM 引脚沿用已有固件映射，需对照模块或通断实测。不可将 J12、J14 的 GPIO 默认视为某种协议。

## 选项

| 字段                    | board | link | custom |
| ----------------------- | ----- | ---- | ------ |
| spi_hub、can、rs485     | 开    | 关   | 关     |
| rp_i2c、esp_i2c、ina226 | 开    | 关   | 开     |
| relays、pwm             | 开    | 关   | 关     |
| gpio、auto_init         | 开    | 关   | 开     |
| reuse_disabled_gpio     | 关    | 关   | 关     |

完整字段见 [Options](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/shared/include/rpesp/config/settings.hpp)。先套预设再执行下级项目的 rpesp_config。link_hz 控制两端链路，spi_hz 控制共享 SPI1，baud、parity、stop_bits 控制串口速率、校验和停止位，i2c_hz 同时作用于两端。shunt_microohms 是电阻微欧数。can_kbps 和 listen_only 是调用 begin 时的缺省值。关闭 ina226 只关专用读取接口，保留普通总线访问。

hub_cs、can_cs、can_irq、rs485_dir 可以重排到 GP5/6/7/9/14/15/29/31/33/35–47。启用的功能不能重叠。重排不会改变 PCB 铜线。双芯片 SPI、UART 数据线、I²C、PWM 和继电器映射固定。reuse_disabled_gpio 仅适用于 RP，启用后允许 GPIO 接管停用功能的脚，两个 SPI 设备组都关闭才释放共用数据线。gpio 总开关也必须开启。ESP 保留板载 I²C 和 ALERT 引脚。关闭功能不会自动解除已连接模块的电气影响。

## 首次联调

1. 断开外部负载，用 link 预设检查 READY、CS 和协议版本。确认 RP 模块 Flash、时钟和接线。
2. 使用 board 预设，先读电源和外设寄存器，核对 I²C 上拉和分流阻值。
3. 分槽回环 SPI，确认没有 MISO 冲突。CAN 先只听，核对晶振、位速和终端。RS485 先测 DIR 和收发时序。
4. 负载保持断开，用示波器核对输出极性、频率和占空比。固件启动前状态取决于实际上下拉。
