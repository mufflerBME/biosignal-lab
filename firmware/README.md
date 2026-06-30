# 固件架构说明

本目录用于存放学生创建的 STM32CubeMX HAL 工程。教师不提供完整答案代码，学生需要根据实验要求自行实现。

## 推荐目录结构

学生在 CubeMX 生成工程后，可在 `Core/Inc` 和 `Core/Src` 基础上增加以下模块：

```text
firmware/stm32_ecg_ppg/
├── STM32_ECG_PPG.ioc
├── Core/
│   ├── Inc/
│   │   ├── app_main.h
│   │   ├── bsp_time.h
│   │   ├── ads1292r.h
│   │   ├── max30102.h
│   │   ├── oled_ui.h
│   │   ├── signal_process.h
│   │   └── serial_protocol.h
│   └── Src/
│       ├── app_main.c
│       ├── bsp_time.c
│       ├── ads1292r.c
│       ├── max30102.c
│       ├── oled_ui.c
│       ├── signal_process.c
│       └── serial_protocol.c
└── README.md
```

## 模块职责

| 模块 | 职责 |
| --- | --- |
| `app_main` | 系统初始化后的主任务调度 |
| `bsp_time` | 毫秒/微秒时间戳，供同步采样使用 |
| `ads1292r` | ADS1292R 复位、寄存器读写、采样读取 |
| `max30102` | MAX30102 初始化、FIFO 读取、状态判断 |
| `oled_ui` | OLED 页面刷新和状态显示 |
| `signal_process` | 滤波、峰值检测、参数计算 |
| `serial_protocol` | 数据帧编码和串口发送 |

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
void signal_process_push_ppg(uint32_t t_ms, uint32_t ppg_ir);
void signal_process_get_params(/* students define result type */);

// Protocol
void protocol_send_sample(/* students define sample frame type */);
```

学生需要自行定义结构体、错误码和状态机。

## CubeMX 外设建议

- I2C: OLED 和 MAX30102。
- SPI: ADS1292R。
- GPIO EXTI: ADS1292R DRDY。
- USART 或 USB CDC: 上位机通信。
- TIM: 周期任务或统一时间戳。

## 不建议的做法

- 不要把所有逻辑都写在 `main.c`。
- 不要在中断中做大量计算或串口打印。
- 不要在没有时间戳的情况下直接混合 ECG 和 PPG 样本。
- 不要把滤波参数写死而不记录。

