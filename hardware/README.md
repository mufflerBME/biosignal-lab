# 硬件设计说明

本项目 3 周集中实训建议以模块载板作为 PCB 目标。学生需要完成可检查、可打样的立创EDA工程，不强制要求在实训周期内完成打样焊接。

## 模块载板目标

模块载板用于连接：

- STM32 开发板或核心板。
- ADS1292R 模块。
- MAX30102 模块。
- OLED。
- UART/USB 调试接口。
- ECG 电极接口。
- 电源和测试点。

## 推荐硬件目录

```text
hardware/
├── README.md
├── lceda/
│   └── export-placeholder.md
├── bom/
│   └── bom-template.csv
├── gerber/
│   └── README.md
└── bringup-checklist.md
```

## 原理图检查要点

- 电源电压是否匹配各模块要求。
- I2C 是否有合适上拉。
- SPI 片选、时钟、MISO、MOSI 是否连接正确。
- ADS1292R DRDY 是否连接到可中断 GPIO。
- RESET、START、PWDN 等控制脚是否有明确电平。
- 人体 ECG 接口是否有安全说明和保护设计。
- 每个关键网络是否有测试点。

## PCB 检查要点

- 接口方向和丝印清晰。
- 模块插针间距正确。
- 模拟输入区域远离高速数字线。
- 电源线宽合理。
- 测试点容易接触。
- 固定孔和机械尺寸合理。

