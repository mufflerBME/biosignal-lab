# 13 技术实现研究报告

*生成日期：2026-06-30。用途：为本实训教材提供技术依据和实现取舍。*

## 研究问题

本项目围绕以下问题整理资料：

- ADS1292R 如何用于 ECG 采集？
- MAX30102 如何用于 PPG 与 SpO2？
- STM32CubeMX + HAL + VS Code 如何降低入门难度？
- 上位机如何稳定接收和显示串口波形？
- 血压估计为什么应作为进阶任务？

## ADS1292R ECG 采集

TI 的 ADS1292R 是面向生物电测量的双通道低功耗模拟前端，包含高分辨率 ADC、PGA、参考和生物电测量相关功能。教学中应重点关注 SPI 寄存器配置、DRDY 数据就绪信号、通道配置、增益、采样率和补码数据转换。官方资料见 TI ADS1292R 产品页和数据手册。

工程取舍：

- 主线只要求单导联 ECG 波形、R 峰和 HR。
- 不要求学生完整实现所有 ADS1292R 功能。
- 人体连接前必须完成安全检查。

## MAX30102 PPG 与 SpO2

Analog Devices 的 MAX30102 集成红光/红外 LED、光电探测器、低噪声模拟前端、环境光抑制和 FIFO，适合教学中讲解 PPG 和脉搏血氧。官方数据手册描述了 FIFO、LED 脉冲幅度、采样率、ADC 量程和工作模式。

工程取舍：

- 主线要求红光和红外 PPG 同时采集。
- SpO2 使用 AC/DC 比值法完成教学闭环。
- 未经标定的 SpO2 只作为课程估计值。
- 学生必须实现无手指、饱和、信号弱等异常状态。

## STM32CubeMX、HAL 和 VS Code

ST 官方提供 STM32CubeMX 用于图形化配置 MCU 外设并生成初始化代码，STM32CubeCLT 和 STM32 VS Code Extension 支持命令行构建和 VS Code 开发调试。对于有标准库经验但 HAL 经验较少的学生，最关键的是理解外设句柄、CubeMX 代码生成边界和 `USER CODE` 区域。

工程取舍：

- 教材不直接给完整工程答案。
- 每个实验都要求学生提交 `.ioc` 文件。
- 驱动代码按模块组织，避免所有逻辑堆在 `main.c`。

## 上位机实时显示

上位机建议使用 Python。`pyserial` 可用于串口读写，`pyqtgraph` 适合较高刷新率的实时曲线显示。教学中先使用文本协议，便于串口调试；后续能力较强的小组可升级为二进制协议。

工程取舍：

- 主线先实现串口读取、文本解析、波形缓存和绘图。
- 长时间运行时只保留最近 5-10 秒窗口，避免绘图卡顿。
- CSV 保存是标准任务，回放是拓展任务。

## 血压估计作为进阶任务

基于 ECG 和 PPG 的血压估计通常依赖 PAT/PTT、个体标定、稳定测量条件和参考血压。PAT 不只包含脉搏波传播时间，还受心脏射血前期、测量位置、姿态和运动影响。因此它适合作为进阶研究，不适合作为主线教学验收。

工程取舍：

- 主线不要求血压估计。
- 进阶任务可输出 PAT、趋势和与袖带血压计的对比。
- 报告必须写明该功能不能作为医疗血压计使用。

## 参考资料

- TI ADS1292R 产品页：https://www.ti.com/product/ADS1292R
- ADS1292R 数据手册：https://www.ti.com/lit/ds/symlink/ads1292r.pdf
- Analog Devices MAX30102 产品页：https://www.analog.com/en/products/max30102.html
- MAX30102 数据手册：https://www.analog.com/media/en/technical-documentation/data-sheets/MAX30102.pdf
- STM32CubeMX：https://www.st.com/en/development-tools/stm32cubemx.html
- STM32CubeCLT：https://www.st.com/en/development-tools/stm32cubeclt.html
- STM32 VS Code Extension：https://marketplace.visualstudio.com/items?itemName=stmicroelectronics.stm32-vscode-extension
- pySerial 文档：https://pyserial.readthedocs.io/
- pyqtgraph 文档：https://pyqtgraph.readthedocs.io/
- EasyEDA Pro 文档：https://prodocs.easyeda.com/

