# 固件架构说明

本目录用于存放学生创建的 STM32CubeMX HAL 工程。教师不提供完整答案代码，学生需要根据实验要求自行实现。

## 推荐目录结构

学生在 CubeMX 生成工程后，可在 `Core/Inc` 和 `Core/Src` 基础上增加以下模块：

```text
firmware/stm32_ecg_ppg_spo2/
├── STM32_ECG_PPG_SPO2.ioc
├── Core/
│   ├── Inc/
│   │   ├── app_main.h
│   │   ├── bsp_time.h
│   │   ├── ads1292r.h
│   │   ├── max30102.h
│   │   ├── oled_ui.h
│   │   ├── signal_process.h
│   │   ├── spo2_algorithm.h
│   │   └── serial_protocol.h
│   └── Src/
│       ├── app_main.c
│       ├── bsp_time.c
│       ├── ads1292r.c
│       ├── max30102.c
│       ├── oled_ui.c
│       ├── signal_process.c
│       ├── spo2_algorithm.c
│       └── serial_protocol.c
└── README.md
```

## 模块职责

| 模块 | 职责 |
| --- | --- |
| `app_main` | 系统初始化后的主任务调度 |
| `bsp_time` | 毫秒/微秒时间戳，供同步采样使用 |
| `ads1292r` | ADS1292R 复位、寄存器读写、采样读取 |
| `max30102` | MAX30102 初始化、FIFO 读取、手指检测 |
| `oled_ui` | OLED 页面刷新和状态显示 |
| `signal_process` | ECG/PPG 滤波、峰值检测、HR/PR/RR 计算 |
| `spo2_algorithm` | 红光/红外 AC/DC 计算、SpO2 估算和有效性判断 |
| `serial_protocol` | 数据帧编码和串口发送 |

## CubeMX 外设建议

- I2C: OLED 和 MAX30102。
- SPI: ADS1292R。
- GPIO EXTI: ADS1292R DRDY。
- USART 或 USB CDC: 上位机通信。
- TIM: 周期任务或统一时间戳。

## HAL 实现顺序

1. 建立 CubeMX 工程，确认可编译、可下载。
2. 实现串口日志，所有模块先能输出调试信息。
3. 实现 `bsp_time`，提供 `millis()` 或等价时间戳。
4. 调通 OLED，显示系统状态。
5. 调通 MAX30102 I2C 读写。
6. 读取 MAX30102 FIFO，输出红光和红外原始数据。
7. 实现 PR 和 SpO2 计算。
8. 调通 ADS1292R SPI 读写。
9. 使用 DRDY 中断读取 ECG。
10. 整合 ECG、PPG、SpO2 和串口协议。

## 学生需要设计的关键接口

以下是接口思路，不是可直接提交的完整代码：

```c
// ADS1292R
bool ads1292r_init(void);
bool ads1292r_read_id(uint8_t *id);
bool ads1292r_read_sample(int32_t *ecg_ch1, int32_t *ecg_ch2);

// MAX30102
bool max30102_init(void);
bool max30102_read_fifo(uint32_t *red, uint32_t *ir);
bool max30102_has_finger(void);

// Signal processing
void signal_process_push_ecg(uint32_t t_ms, int32_t ecg);
void signal_process_push_ppg(uint32_t t_ms, uint32_t red, uint32_t ir);
void signal_process_get_params(/* students define result type */);

// SpO2
void spo2_push_sample(uint32_t red, uint32_t ir);
bool spo2_get_result(uint8_t *spo2_percent, uint8_t *quality);

// Protocol
void protocol_send_sample(/* students define sample frame type */);
```

学生需要自行定义结构体、错误码和状态机。

## 中断和主循环建议

- DRDY 中断只设置标志位，不在中断中做复杂计算。
- MAX30102 FIFO 可以在主循环或定时任务中读取。
- 串口发送可以先用阻塞方式，稳定后再考虑 DMA。
- OLED 不需要每个样本刷新，建议 5-10 Hz 刷新。
- 上位机波形数据可以高频发送，参数可以低频发送。

## 不建议的做法

- 不要把所有逻辑都写在 `main.c`。
- 不要在中断中做大量计算或串口打印。
- 不要在没有时间戳的情况下直接混合 ECG 和 PPG 样本。
- 不要把滤波和 SpO2 参数写死而不记录。
- 不要把血压估计写成主线必做功能。

