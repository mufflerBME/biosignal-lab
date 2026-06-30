# 05 STM32CubeMX + VS Code + HAL 入门

本项目要求学生使用 STM32CubeMX 生成 HAL 工程，并在 VS Code 中编写、构建和调试。学生已经学习过标准库开发，因此本节重点说明迁移思路。

## 标准库到 HAL 的变化

| 标准库思路 | HAL/CubeMX 思路 |
| --- | --- |
| 手写外设初始化 | 在 CubeMX 中配置外设并生成初始化代码 |
| 直接操作结构体和寄存器 | 使用 HAL 句柄和 HAL API |
| 工程模板由教师提供 | 学生根据 `.ioc` 配置生成工程 |
| 调试流程依赖具体 IDE | VS Code + STM32 扩展 + CubeCLT 或 CMake |

## 推荐安装

- STM32CubeMX。
- STM32CubeCLT。
- VS Code。
- STM32 VS Code Extension。
- ST-Link 驱动或开发板对应下载工具。
- 串口调试工具，或 VS Code 串口插件。

## CubeMX 配置建议

根据开发板型号选择 MCU 或 Board。至少配置：

- System Core: RCC、SYS、NVIC。
- Debug: Serial Wire。
- USART 或 USB CDC: 上位机通信。
- I2C: OLED 和 MAX30102。
- SPI: ADS1292R。
- GPIO EXTI: ADS1292R DRDY。
- Timer: 统一时间戳或周期任务。

## 工程生成建议

在 Project Manager 中：

- Toolchain / IDE 可选择 CMake 或 STM32CubeIDE，再根据本机工具链导入 VS Code。
- 勾选生成独立 `.c/.h` 文件，便于模块化。
- 每次重新生成代码后，只在 `USER CODE BEGIN` 和 `USER CODE END` 区域内保留手写代码。

## VS Code 调试检查表

1. 能打开工程目录。
2. 能识别编译工具链。
3. 能成功构建空工程。
4. 能通过 ST-Link 下载。
5. 能设置断点并停在 `main()`。
6. 能查看变量和外设寄存器。
7. 能通过串口看到日志输出。

## 学生常见问题

- CubeMX 重新生成后代码丢失：检查是否写在 USER CODE 区域外。
- I2C 没有 ACK：检查地址是否左移、上拉电阻和供电电压。
- SPI 读数异常：检查 CPOL、CPHA、片选时序和 ADS1292R 启动流程。
- DRDY 中断不进：检查 GPIO 模式、NVIC 和触发沿。
- 串口乱码：检查波特率和时钟配置。

