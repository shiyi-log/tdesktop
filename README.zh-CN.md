# Telegram Desktop 中文说明

## 项目定位
Telegram Desktop 的 C++/Qt 桌面客户端下游源码，覆盖 Windows、macOS 和 Linux；当前分支的定制补丁以本仓库为准。

## 目录结构
`Telegram/` 为客户端核心，`cmake/` 和 `CMakeLists.txt` 为构建配置，`lib/` 为基础库，`docs/` 为开发资料，`.github/` 为 CI。

## 构建提示
仓库含子模块，必须递归克隆；先按 README 和 docs 配置 Qt、CMake、编译器、平台 SDK 及 API 凭据，再执行 `cmake -S . -B build && cmake --build build --parallel`。发布时遵守 GPLv3、OpenSSL 例外和第三方通知要求。
