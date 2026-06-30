# 01 系统总体设计：最终要做什么

## 系统功能

系统同时采集 ECG 和 MAX30102 光电信号，并输出：

- ECG 原始波形或滤波后波形。
- PPG 红光、红外原始波形或滤波后波形。
- 心率 HR、脉搏率 PR、RR 间期。
- 血氧饱和度 SpO2 估计值和信号质量。
- OLED 本地显示。
- 上位机实时波形显示、参数显示和 CSV 保存。

血压估计不属于主线功能。它只作为进阶研究任务，放在 `docs/16-advanced-bp-estimation.md` 和 `labs/lab10-advanced-bp-estimation/` 中。

## 系统框图

```text
ECG 电极
  │
  ▼
ADS1292R 模块 ── SPI + DRDY ──┐
                              │
                              ▼
                         STM32 MCU ── I2C ── OLED
                              │
                              ├── I2C ── MAX30102 模块 ── 红光/红外 PPG
                              │
                              └── UART/USB CDC ── 上位机实时显示与保存
```

## 数据流

1. ADS1292R 以固定采样率输出 ECG 数据。
2. MAX30102 通过 FIFO 输出红光和红外 PPG 数据。
3. STM32 为 ECG、红光 PPG、红外 PPG 添加统一时间戳。
4. STM32 计算 HR、PR、SpO2 和信号质量。
5. STM32 将波形和参数打包为数据帧发送到上位机。
6. OLED 显示少量核心参数和状态。
7. 上位机显示完整波形、参数曲线并保存数据。

## 推荐硬件

- STM32 开发板：任选课程已有型号，要求至少具备 SPI、I2C、UART 或 USB。
- ADS1292R ECG 模块。
- MAX30102 PPG/SpO2 模块。
- 0.96 寸或 1.3 寸 I2C OLED。
- ECG 电极片和导联线。
- 杜邦线、面包板、必要的限流和保护元件。

## 软件分层

STM32 端建议分为：

- `bsp`: 板级支持，封装 HAL 外设句柄、GPIO、延时和时间戳。
- `drivers`: ADS1292R、MAX30102、OLED 驱动。
- `signal`: 滤波、R峰检测、PPG峰值检测、SpO2 估算和质量评价。
- `protocol`: 串口数据帧编码。
- `app`: 任务调度和系统状态管理。

上位机建议分为：

- 串口接收。
- 数据帧解析。
- 波形缓存。
- 实时绘图。
- CSV 保存。
- 错误提示和调试日志。
