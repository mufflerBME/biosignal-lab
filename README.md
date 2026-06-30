# ECG + PPG 生理信号探测系统集中实训

本仓库用于生物医学工程专业本科生集中实训。项目使用 STM32、ADS1292R 和 MAX30102 构建 ECG 与 PPG 同步采集原型系统，完成 OLED 显示、上位机显示、主要生理参数计算，并基于 ECG 与 PPG 的时间关系推断血压变化趋势。

本项目是教学与工程训练原型，不是医疗器械。血压部分只做趋势判断，不输出临床血压测量结论。

## 实训目标

学生完成本项目后应能：

- 解释 ECG、PPG、PAT/PTT 与血压趋势推断的基本原理和局限。
- 使用 STM32CubeMX 配置 HAL 工程，并在 VS Code 中构建、下载和调试。
- 分别调通 OLED、MAX30102 和 ADS1292R 模块。
- 搭建 ECG + PPG 同步采集原型系统。
- 设计串口/USB 数据帧，将波形和参数发送到上位机。
- 实现上位机实时波形显示和数据保存。
- 使用立创EDA完成模块载板原理图、PCB、BOM 和调试说明。
- 使用 GitHub 管理工程文档、实验记录、代码和硬件资料。

## 推荐实训组织

周期约 3 周，采用弹性里程碑制，不按固定日程硬性推进。

| 阶段 | 目标 | 最低完成线 |
| --- | --- | --- |
| 阶段 1：入门与单模块验证 | 完成工具链、安全规范、OLED/串口/MAX30102/ADS1292R 单模块验证 | 能采集并显示 ECG 或 PPG 中至少一种稳定波形 |
| 阶段 2：系统集成与算法 | 完成 ECG + PPG 同步采集、参数计算、OLED 和上位机显示 | 能同时显示 ECG、PPG 和 HR/PR 等核心参数 |
| 阶段 3：工程化与答辩 | 完成立创EDA电路设计、BOM、调试文档和项目报告 | 完成可讲清楚的系统原理图、PCB 初版和 GitHub 项目归档 |

## 分层要求

| 档位 | 要求 |
| --- | --- |
| 基础达标 | 跑通一个传感器，能显示波形，能说明测量原理和安全注意事项 |
| 标准完成 | ECG + PPG 同步采集，上位机显示，OLED 显示核心参数，完成立创EDA模块载板 |
| 挑战拓展 | 优化滤波、R峰检测、PPG足点检测、血压趋势置信度、数据保存与回放、PCB布局 |

## 仓库结构

```text
.
├── docs/          # 教程讲义和工程说明
├── labs/          # 分阶段实验任务
├── firmware/      # STM32 HAL 工程架构说明，学生自行创建 CubeMX 工程
├── pc_software/   # 上位机程序架构说明
├── hardware/      # 立创EDA、BOM、Gerber、硬件调试资料
├── assignments/   # 作业和验收要求
├── data/          # 示例数据、采集数据和回放数据
└── reports/       # 报告模板
```

## 推荐阅读顺序

1. `docs/00-safety-and-ethics.md`
2. `docs/01-system-overview.md`
3. `docs/02-ecg-ads1292r-principle.md`
4. `docs/03-ppg-max30102-principle.md`
5. `docs/04-bp-trend-from-ecg-ppg.md`
6. `docs/05-cubemx-vscode-hal.md`
7. `docs/06-prototype-wiring.md`
8. `docs/09-github-workflow.md`
9. `docs/10-learning-resources.md`
10. `docs/11-troubleshooting.md`
11. `labs/README.md`
12. `firmware/README.md`
13. `pc_software/README.md`
14. `hardware/README.md`

## 关键参考资料

- TI ADS1292R: https://www.ti.com/product/ADS1292R
- ADS1292R datasheet: https://www.ti.com/lit/ds/symlink/ads1292r.pdf
- Analog Devices MAX30102: https://www.analog.com/en/products/max30102.html
- STM32CubeMX: https://www.st.com/en/development-tools/stm32cubemx.html
- STM32CubeCLT: https://www.st.com/en/development-tools/stm32cubeclt.html
- STM32 VS Code Extension: https://marketplace.visualstudio.com/items?itemName=stmicroelectronics.stm32-vscode-extension
- EasyEDA Pro / 立创EDA专业版文档: https://prodocs.easyeda.com/
