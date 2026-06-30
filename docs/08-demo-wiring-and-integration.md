# 08 插线 Demo 搭建与系统集成

本阶段目标是把已经单独调通的 MAX30102、ADS1292R 和 OLED 通过插线方式组合成可工作的 Demo 系统。不要在两个模块都没调通前直接做整机联调。

## 推荐连接

实际引脚由所选 STM32 开发板决定。学生应在报告中给出本组最终引脚表。

| 模块 | 信号 | STM32 外设 | 说明 |
| --- | --- | --- | --- |
| OLED | SCL/SDA | I2C | 可与 MAX30102 共用 I2C 总线 |
| MAX30102 | SCL/SDA | I2C | 注意供电电压和上拉 |
| ADS1292R | SCLK/MISO/MOSI/CS | SPI | 注意 SPI 模式和片选时序 |
| ADS1292R | DRDY | GPIO EXTI | 用于采样数据就绪中断 |
| ADS1292R | START/RESET/PWDN | GPIO | 视模块引脚而定 |
| 上位机 | TX/RX 或 USB | USART/USB CDC | 推荐先用 UART |

## 调试顺序

1. 点亮板载 LED，确认工程能下载。
2. 串口输出 `system boot`，确认时钟和日志。
3. OLED 显示测试文字。
4. I2C 扫描，确认 OLED 和 MAX30102 地址。
5. 读取 MAX30102 状态寄存器。
6. 输出 PPG 原始数据。
7. 读取 ADS1292R ID。
8. 配置 ADS1292R 并读取 ECG 原始数据。
9. 同步输出 ECG 和 PPG 数据帧。

## 记录要求

每组需要维护 `reports/lab-notes.md` 或等价实验记录，至少包含：

- 实际引脚连接表。
- 每次关键调试的现象、判断和处理。
- 能证明模块调通的截图或波形。
- 遇到的问题和最终解决方法。
