## Windows 安装依赖


推荐使用 Scoop 管理依赖，安装来源包括 `main`、`extras` 和自定义 bucket `lazyxi`。

在 PowerShell 中使用 [Lazy-Xi 的 Scoop bucket](https://github.com/Lazy-Xi/scoop-bucket)。已添加的 bucket 可跳过对应的 `bucket add`。运行主机测试需要 CMake 3.22+、Ninja 和支持 C11、C++23 的编译器，`build.ps1` 支持 Windows 自带的 Windows PowerShell 5.1 和 PowerShell 7。

```powershell
scoop install main/git
scoop bucket add extras
scoop bucket add lazyxi https://github.com/Lazy-Xi/scoop-bucket
scoop update
scoop install main/cmake main/ninja main/mingw
```

**RP2350B** 使用自定义 bucket 打包的 Pico SDK 2.2.0，已包含配套的 TinyUSB，并自动设置 `PICO_SDK_PATH`。如果尚无 Python 3，可用 `scoop install main/uv` 和 `uv python install 3.12` 安装。

```powershell
scoop install extras/gcc-arm-none-eabi lazyxi/pico-sdk
```

**ESP32-C5** 使用 EIM 管理 ESP-IDF。首次安装时运行以下命令。已有 v6.1 环境可跳过 `eim install`，用 `eim list` 确认版本。

```powershell
scoop install lazyxi/eim
eim install --idf-versions v6.1 --target esp32c5 --non-interactive true
eim list
```

在已激活 ESP-IDF 的终端构建，或让脚本从 `IDF_TOOLS_PATH` 下读取 `eim_idf.json`。若未设置该变量，可向 `build.ps1` 传入 `-EimConfig` 指定 EIM 配置文件。使用上述 bucket 按用户安装时，该文件位于 Scoop 根目录下的 `persist/eim/tools/eim_idf.json`。详见[构建配置](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Build)。

**Rust 可选**。已有 Rust 工具链时跳过安装。两个目标分别用于 RP2350B 和 ESP32-C5。

```powershell
scoop install main/rustup
rustup default stable
rustup target add thumbv8m.main-none-eabi riscv32imac-unknown-none-elf
```


依赖准备好后，继续[构建与运行回环测试](https://github.com/Lazy-Xi/rp2350b-esp32c5-bsp/wiki/Quick-Start#运行回环测试)。
