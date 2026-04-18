# STM32 F103 CMake 纯净工程模板

## 项目简介
这是一个基于 STM32F103C8T6 的标准化开发模板，彻底剥离了 Keil 环境，采用现代化的 CMake 构建系统与 VS Code 进行开发与调试。

## 开发环境 (Toolchain)
* **主控芯片**: STM32F103C8T6
* **配置工具**: STM32CubeMX
* **构建系统**: CMake + Ninja
* **编译器**: arm-none-eabi-gcc
* **烧录/调试**: ST-Link + OpenOCD

## 核心特性
* [x] 底层基于 HAL 库构建。
* [x] 配置了极简的 `.gitignore`，杜绝冗余编译文件上传。
* [x] 支持在 VS Code 中直接断点调试与外设寄存器查看。

## 如何使用
1. 克隆本项目：`git clone即可 `
2. 在 VS Code 中打开项目根目录。
3. 确保底部的 CMake 套件选择了 `GCC for arm-none-eabi`。
4. 点击“生成 (Build)”，生成的文件将自动归档在 `build/` 目录下。