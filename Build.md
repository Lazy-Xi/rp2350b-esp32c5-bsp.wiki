# 构建与接入

## 目录

| 路径                                                     | 内容                                       |
| -------------------------------------------------------- | ------------------------------------------ |
| `CMakeLists.txt`、`CMakePresets.json`                    | 顶层构建入口和常用预设                     |
| `cmake/`                                                 | 配置传递、工具链调度、安装与包配置         |
| `shared/include/rpesp/`                                  | 两端共用的纯头文件，配置位于 `config/`     |
| `rp2350/include/`、`rp2350/src/`                         | Pico SDK 静态库                            |
| `esp32c5/rp_esp_bsp/include/`、`esp32c5/rp_esp_bsp/src/` | ESP-IDF 组件，`include/detail/` 为内部实现 |
| `examples/include/`                                      | 两端共享的应用配置示例                     |
| `examples/rp/include/`、`examples/rp/src/`               | Pico 板型定义和示例源码                    |
| `examples/c5/main/src/`                                  | ESP-IDF 示例的 main 组件源码               |
| `shared/src/abi.cpp`、`shared/include/rpesp/bsp.h`       | C ABI 适配与公开接口                       |
| `rust/rpesp-sys/`、`rust/rpesp/`                         | Rust 原始绑定与安全接口                    |
| `examples/c/`、`examples/rust/`                          | C 和 Rust 双端示例                         |
| `tests/include/`、`tests/src/`                           | 测试配置、模拟 SDK 和测试源码              |

C 和 Rust 见[三语言接入](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Languages)。C++ 应用包含本端的 `rpesp.hpp`。公共协议头使用 `#include <rpesp/message.hpp>` 等形式。请让 CMake 目标传递头文件搜索路径，避免同时引入两套同名平台头。

## 本地开发

顶层 CMake 最低版本为 3.22。预设使用 Ninja。主机测试需要支持 C11 和 C++23 的编译器，无需安装任一嵌入式 SDK。RP 固件使用 Pico SDK 2.2 和 arm-none-eabi 工具链。ESP32-C5 使用 ESP-IDF 6.1 及其配套的 CMake、Python 和 RISC-V 工具链。

```sh
cmake --preset default
cmake --build --preset check
cmake --build --preset rp2350
cmake --build --preset esp32c5
```

| 配置预设  | 构建预设         | 结果                                                                                  |
| --------- | ---------------- | ------------------------------------------------------------------------------------- |
| default   | default          | 编译主机测试，运行时用 `ctest --preset default`                                       |
| default   | check            | 编译并运行 wire、peripherals、loop                                                    |
| default   | rp2350 / esp32c5 | 单独构建对应平台的库与示例                                                            |
| default   | firmware         | 构建两端的库与示例                                                                    |
| default   | all              | 主机测试和双端固件                                                                    |
| debug     | debug            | 构建并运行 Debug 主机测试。要调试 RP 可用 `cmake --build build/debug --target rp2350` |
| libraries | libraries        | 在 `build/libraries` 下仅构建双端静态库及 SDK 依赖，无需主机 C++ 编译器               |

切换配置预设时先执行 `cmake --preset <配置预设>`。主机、Pico 和 IDF 分别使用顶层构建目录、其下的 rp 和 esp32c5 三份缓存。固件目标会调用相应 SDK 子工程重新配置，继而增量编译。ESP 的优化和调试选项由 sdkconfig 控制。只构建库时仍要通过 SDK 配置步骤。

同一目录中切换配置会更新产物。需要并存的构建可直接指定新目录，例如只构建自定义配置的 RP 库：

```sh
cmake -S . -B build/my-rp -G Ninja -DBUILD_TESTING=OFF -DRPESP_BUILD_EXAMPLES=OFF -DRPESP_CONFIG_FILE:FILEPATH=examples/include/project_config.hpp
cmake --build build/my-rp --target rp2350
```

## macOS 构建

以下命令在项目根目录的 zsh 中执行。只运行主机测试时完成第一步即可。只编译一端时，选装对应的 SDK，并使用该端的构建预设。

### 主机工具与回环测试

首次使用时运行 `xcode-select --install`，等待 Apple 命令行工具安装完成。按 [Homebrew 安装说明](https://brew.sh/)安装并按提示配置 `brew shellenv`。已配置的终端可直接运行以下命令。

```sh
brew install cmake ninja
xcrun clang++ --version
cmake --preset default -DRPESP_TEST_RUST=OFF
cmake --build --preset check
```

默认应有 3 项测试通过。若 CMake 提示 Apple Clang 不支持 C++23，先更新 Xcode 或 Command Line Tools。主机测试使用 Mac 编译器，交叉编译器由各自 SDK 选择。

### RP2350B 与 TinyUSB

先运行 `uname -m` 确认终端架构。Apple Silicon 使用原生 `arm64` 终端安装 [Arm GNU 工具链](https://formulae.brew.sh/cask/gcc-arm-embedded)。

```sh
brew install --cask gcc-arm-embedded
```

Intel Mac 若没有匹配的 cask，可从 [Arm 官方发行包](https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain)选择支持 macOS `x86_64` 的 `arm-none-eabi` 版本，将其 `bin` 目录加入 `PATH`。两种架构都要能运行 `arm-none-eabi-g++`。

如果已有可用的 `python3`，可跳过前两行。首次安装时将 SDK 放在项目外，并签出该版本指定的 TinyUSB。已有独立 SDK 时跳过克隆，设置 `PICO_SDK_PATH` 指向实际目录。

```sh
brew install uv
uv python install 3.12
export PICO_SDK_PATH="$HOME/Developer/pico-sdk-2.2.0"
git clone --branch 2.2.0 --depth 1 https://github.com/raspberrypi/pico-sdk.git "$PICO_SDK_PATH"
git -C "$PICO_SDK_PATH" submodule update --init --depth 1 lib/tinyusb
```

如果 `uv` 安装后仍找不到 `python3`，可运行 `export PATH="$(dirname "$(uv python find 3.12)"):$PATH"`。新终端中重新设置 `PICO_SDK_PATH`，或把上面的 `export` 行加入 `~/.zshrc`。首次配置或切换 SDK 时显式传入路径，覆盖主机测试留下的 CMake 缓存。

```sh
python3 --version
arm-none-eabi-g++ --version
test -f "$PICO_SDK_PATH/lib/tinyusb/src/tusb.h"
cmake --preset default -DPICO_SDK_PATH:PATH="$PICO_SDK_PATH"
cmake --build --preset rp2350
```

### ESP32-C5 与 ESP-IDF

只构建 ESP32-C5 的 C 或 C++ 示例时，准备好上面的 Apple 命令行工具和 Homebrew 即可从这里开始。无需安装 Pico SDK、Arm GCC 或 Rust。安装期间无需连接开发板。

#### 1. 安装系统依赖和 EIM

按 [Espressif 的 macOS 安装说明](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c5/get-started/macos-setup.html)准备依赖。Homebrew 负责系统库、构建工具和 ESP-IDF 安装管理器（EIM）。以下命令只需首次安装时执行。

```sh
xcode-select -p
brew --version
brew install cmake ninja python libgcrypt glib pixman sdl2 libslirp dfu-util
brew tap espressif/eim
brew install eim
eim --version
```

如果前两条命令失败，先完成[主机工具安装](#主机工具与回环测试)。Apple Silicon 建议在原生终端中执行，`uname -m` 应显示 `arm64`。

#### 2. 安装 ESP-IDF v6.1 和 C5 工具链

先运行 `eim list` 查看已有版本。已安装 v6.1 且包含 ESP32-C5 工具链时，直接进入第 3 步。首次安装执行以下命令。

```sh
eim install --idf-versions v6.1 --target esp32c5 --non-interactive true
eim list
```

EIM 下载指定版本的 ESP-IDF、C5 所用的 `riscv32-esp-elf` 工具链并创建独立的 Python 环境。无需向系统 Python 手动安装 IDF 的包。若希望交互选择安装目录，可改用 `eim wizard`，版本选 `v6.1`，目标选 `esp32c5`。详见 [EIM 命令参考](https://docs.espressif.com/projects/idf-im-ui/en/latest/cli_commands.html)。

#### 3. 每次新开终端时激活

在 BSP 根目录执行下面的命令。它会打开已激活的子 Shell。等新提示符出现后，在其中继续执行第 4 步。完成构建、烧录或监控后用 `exit` 返回原终端。

```sh
eim shell v6.1
```

如果需要留在当前 zsh 中，可改用 `source` 加载 [EIM 生成的激活脚本](https://docs.espressif.com/projects/idf-im-ui/en/latest/after_installing.html)。可用下面的命令在默认目录下查找脚本。若安装时指定了其他目录，将 `$HOME/.espressif` 换成该目录。

```sh
find "$HOME/.espressif" -name 'activate_idf_v6.1.sh' -print
```

如果结果位于默认的 `tools` 目录，执行下面的命令。否则用查到的实际路径替换引号中的路径。

```sh
source "$HOME/.espressif/tools/activate_idf_v6.1.sh"
```

#### 4. 验证环境并单独构建 ESP32-C5

```sh
idf.py --version
riscv32-esp-elf-g++ --version
python -c 'import sys; print(sys.executable)'
printf 'IDF_PATH=%s\n' "$IDF_PATH"
test -f "$IDF_PATH/tools/cmakev2/idf.cmake" && echo "ESP-IDF CMake OK"
```

确认 IDF 版本为 v6.1、编译器输出版本号、Python 来自 IDF 环境，并且终端显示 `ESP-IDF CMake OK`。示例已在 [CMakeLists.txt](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/examples/c5/CMakeLists.txt) 中指定 `esp32c5`。在 BSP 根目录执行以下命令即可构建默认 C++ 示例。

```sh
cmake --preset default -DRPESP_EXAMPLE_LANGUAGE=cpp -DRPESP_TEST_RUST=OFF
cmake --build --preset esp32c5
ls -lh build/esp32c5/rpesp_esp32c5.bin build/esp32c5/flash_args
```

构建不会写入设备。首次烧录还需要引导程序和分区表，参见[识别 Mac 串口与烧录](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Quick-Start#2-构建基础通信固件)。

| 现象                                                | 处理方法                                                                                                |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `eim` 可以运行，`idf.py` 找不到                     | 用 `eim list` 确认版本，在当前终端执行 `eim shell v6.1`。若使用自定义版本名，传入列表中的名称。         |
| `idf.py` 正常，找不到 `riscv32-esp-elf-g++`         | 确认所选版本安装了 `esp32c5` 目标。可用 `eim fix -i v6.1 --target esp32c5` 修复该版本，完成后重新激活。 |
| CMake 提示激活 ESP-IDF 或找不到 `cmakev2/idf.cmake` | 检查第 4 步的版本和路径。若仅 VS Code 失败，完全退出后在已激活的终端运行 `code .`。                     |

### 双端构建与 Rust 示例

在同一终端确认 `PICO_SDK_PATH` 已设置且 ESP-IDF 已激活。首次联调使用 `link` 配置，构建完成后按[首次上板](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Quick-Start#首次上板)检查产物、查找串口和烧录。

```sh
cmake --preset default -DPICO_SDK_PATH:PATH="$PICO_SDK_PATH" -DRPESP_PROFILE=link -DRPESP_EXAMPLE_LANGUAGE=cpp
cmake --build --preset firmware
```

使用 Rust 时，已有 `rustup` 的用户可跳过前三行。通过 [Homebrew 安装 rustup](https://formulae.brew.sh/formula/rustup) 后，建议将 `export PATH` 这一行加入 `~/.zshrc`。

```sh
brew install rustup
export PATH="$(brew --prefix rustup)/bin:$PATH"
rustup default stable
rustup target add thumbv8m.main-none-eabi riscv32imac-unknown-none-elf
cmake --preset default -DRPESP_PROFILE=link -DRPESP_TEST_RUST=ON -DRPESP_EXAMPLE_LANGUAGE=rust
cmake --build --preset all
```

`all` 同时运行主机测试和构建固件。恢复 C++ 示例或切换到 C 时参见[三语言构建示例](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Languages#构建示例)。

## VS Code

打开 BSP 根目录，按工作区提示安装推荐扩展。首次使用时选择 CMake 的 `default` 配置预设，执行一次 **Ctrl+Shift+B**（macOS 使用 **⇧⌘B**），让三套工具链生成各自的编译数据库。

| 入口            | 行为                                                                     |
| --------------- | ------------------------------------------------------------------------ |
| Ctrl+Shift+B    | 配置默认构建目录，构建两个平台并运行主机测试                             |
| 终端 → 运行任务 | 单独构建 RP2350B、ESP32-C5 或运行主机测试                                |
| 测试视图        | 通过 CMake Tools 运行三个默认用例和可选 Rust 回环                        |
| F5              | 选择通信回环、协议与 CAN 或 RP 外设模拟，自动编译 Debug 程序并在入口暂停 |

clangd 提供补全、跳转和格式化，Microsoft C/C++ 扩展负责 GDB 调试。测试及共享头读取 `build/compile_commands.json`，RP 与 C5 的源码和示例分别读取 `build/rp/clangd`、`build/esp32c5/clangd` 中的编译数据库。切换其他构建目录时编辑器仍跟随这三份默认数据库。更新 SDK 或配置后，重新构建对应目标，必要时运行 `clangd: Restart language server`。

首次打开或更换工具链后，运行 `cmake --build --preset firmware`，也可单独构建 `rp2350` 或 `esp32c5`。构建时，`cmake/firmware_clangd.py` 按 Pico SDK 的 Arm 架构和浮点选项、ESP-IDF 的 `toolchain/cxxflags` 分别查询交叉编译器的系统头文件路径，写入各自的 clangd 数据库。原始编译数据库和固件参数保持不变。单独打开 `examples/rp/include/rpesp.h` 时，`.clangd` 补充 Pico SDK 在 `pico.h` 中定义的空宏 `pico_board_cmake_set`。

macOS 上建议在已激活 ESP-IDF 且设置好 `PICO_SDK_PATH` 的终端从根目录运行 `code .`。若 VS Code 已在运行，请先完全退出再重新打开。仓库中的 F5 调试配置面向 Windows，Mac 可在终端用 `ctest --preset default` 运行主机测试。

主机 MinGW 的查询路径使用 Windows 环境变量 `SCOOP`。更换工具链布局时同步调整 `.vscode/settings.json` 的 `--query-driver` 和 `.vscode/launch.json` 的 GDB 路径。调试入口只运行本地主机程序，无需连接或烧写开发板。

## 顶层选项

| CMake 变量                              | 默认值                     | 作用                                                               |
| --------------------------------------- | -------------------------- | ------------------------------------------------------------------ |
| BUILD_TESTING                           | ON                         | 启用主机测试与 check 目标                                          |
| RPESP_WARNINGS_AS_ERRORS                | ON                         | 主机测试启用严格警告                                               |
| RPESP_BUILD_RP2350、RPESP_BUILD_ESP32C5 | OFF                        | 将相应固件加入默认构建。显式平台目标始终可用                       |
| RPESP_BUILD_EXAMPLES                    | ON                         | 关闭时只编译静态库                                                 |
| RPESP_EXAMPLE_LANGUAGE                  | cpp                        | 选择 cpp、c 或 rust 示例，Rust 需 Cargo 和对应目标                 |
| RPESP_TEST_RUST                         | OFF                        | 启用 Rust 跨语言主机回环测试                                       |
| RPESP_PROFILE                           | board                      | board、link 或 custom                                              |
| RPESP_CONFIG_FILE                       | 空                         | 自定义配置头，优先使用绝对路径                                     |
| RPESP_JOBS                              | 8                          | 每个固件子工程的并行度                                             |
| CMAKE_BUILD_TYPE、RPESP_RP_BUILD_TYPE   | default 预设下均为 Release | 分别控制主机和 RP 编译类型                                         |
| PICO_SDK_PATH                           | 同名环境变量               | Windows 未设置时尝试 Scoop 的 pico-sdk/current                     |
| RPESP_EIM_CONFIG                        | 检测本机 EIM               | Windows 下由独立 PowerShell 进程激活 v6.1。手动激活 IDF 后可传空值 |

在 Windows PowerShell 5.1 或 PowerShell 7 中运行 `.\build.ps1 all`，也可将 `all` 换成 `rp`、`c5` 或 `test`。脚本转调同一组 CMake 目标，支持 `-ProfileName`、`-ConfigFile`、`-Sdk`、`-EimConfig`、`-Jobs` 和 `-LibrariesOnly`。单端脚本关闭主机测试。再次执行 `cmake --preset default` 可恢复测试和默认板型。

## 下游工程

直接使用源码时，在 Pico 工程的 `pico_sdk_init()` 之后添加 BSP 根目录并链接 `rpesp::bsp`。原有 `add_subdirectory(.../rp2350)` 和目标名 `rp_esp_bsp` 仍可使用。只用共用头的 C++23 工程可以添加根目录并链接 `rpesp::shared`。ESP-IDF 工程继续将 `esp32c5/rp_esp_bsp` 加入 EXTRA_COMPONENT_DIRS，组件依赖名称保持为 `rp_esp_bsp`。参见 [README](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/blob/main/README.md)。

也可安装一份独立的源码包。安装内容为两个平台的源码、共享头、板型头和 CMake 包文件，交由下游 SDK 根据芯片、配置和编译选项生成静态库。

```sh
cmake --preset default
cmake --install build --prefix ./build/stage
```

在下游配置命令中传入 `-Drpesp_DIR=<安装目录>/lib/cmake/rpesp`，使用绝对路径。Pico 交叉工具链可能限制 CMAKE_PREFIX_PATH 的搜索范围。若需要使用本库的 RP2350B 板型，在引入 Pico SDK 前设置 PICO_BOARD 为 rpesp，PICO_BOARD_HEADER_DIRS 为 `<安装目录>/share/rpesp/boards`。

```cmake
# Pico SDK 初始化后
find_package(rpesp 1.0 CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE rpesp::bsp)
```

ESP-IDF 工程在引入 IDF 前将 `<安装目录>/share/rpesp/esp32c5/rp_esp_bsp` 添加到 EXTRA_COMPONENT_DIRS。安装后的组件需要与 shared 和 cmake 目录保留相对位置。
