# ecg-ppg-spo2-training

ECG + PPG + SpO2 Biomedical Signal Training Project

本仓库用于生物医学工程专业本科生集中实训。项目使用 STM32、ADS1292R 和 MAX30102 构建 ECG、PPG 与 SpO2 采集原型系统，完成 OLED 显示、上位机显示、主要生理参数计算和工程化文档整理。

推荐 GitHub 仓库名：`ecg-ppg-spo2-training`。

本项目是教学与工程训练原型，不是医疗器械。SpO2 结果用于课程实验和算法学习，不用于医学判断。血压估计只作为进阶研究任务，不作为主线验收要求。

## 主线目标

学生完成本项目后应能：

- 解释 ECG、PPG、脉搏血氧 SpO2 的测量原理和局限。
- 使用 STM32CubeMX 配置 HAL 工程，并在 VS Code 中构建、下载和调试。
- 分别调通 OLED、MAX30102 和 ADS1292R 模块。
- 搭建 ECG + PPG/SpO2 同步采集原型系统。
- 计算 HR、PR、SpO2、RR 间期和基础信号质量指标。
- 设计串口/USB 数据帧，将波形和参数发送到上位机。
- 实现上位机实时波形显示、参数显示和 CSV 保存。
- 使用立创EDA完成模块载板原理图、PCB、BOM 和调试说明。
- 使用 GitHub 管理工程文档、实验记录、代码和硬件资料。

## 进阶目标

能力较强的小组可以继续完成：

- ECG R 峰到 PPG 特征点的 PAT/PTT 类指标提取。
- 基于 ECG + PPG 的血压变化趋势或血压估计研究。
- SpO2 标定曲线、抗运动干扰和数据回放分析。
- PCB 布局优化和完整调试报告。

## 推荐实训组织

周期约 3 周，采用弹性里程碑制，不按固定日程硬性推进。

| 阶段 | 目标 | 最低完成线 |
| --- | --- | --- |
| 阶段 1：入门与单模块验证 | 完成工具链、安全规范、OLED/串口/MAX30102/ADS1292R 单模块验证 | 能采集并显示 PPG 或 ECG 中至少一种稳定波形 |
| 阶段 2：系统集成与参数计算 | 完成 ECG + PPG 同步采集、HR/PR/SpO2 计算、OLED 和上位机显示 | 能同时显示 ECG、PPG、HR、PR 和 SpO2 |
| 阶段 3：工程化与答辩 | 完成立创EDA电路设计、BOM、调试文档和项目报告 | 完成可讲清楚的系统原理图、PCB 初版和 GitHub 项目归档 |

## 分层要求

| 档位 | 要求 |
| --- | --- |
| 基础达标 | 跑通 MAX30102 或 ADS1292R，能显示真实波形，能说明测量原理和安全注意事项 |
| 标准完成 | ECG + PPG 同步采集，HR/PR/SpO2 计算，OLED 和上位机显示，完成立创EDA模块载板 |
| 挑战拓展 | 优化滤波、R峰检测、PPG特征点检测、SpO2 稳定性、数据保存回放、血压估计进阶研究和 PCB 布局 |

## 仓库结构

```text
.
├── docs/          # 教程讲义、技术研究和工程说明
├── labs/          # 分阶段实验任务
├── firmware/      # STM32 HAL 工程架构说明，学生自行创建 CubeMX 工程
├── pc_software/   # 上位机程序架构说明
├── hardware/      # 立创EDA、BOM、Gerber、硬件调试资料
├── assignments/   # 作业和验收要求
├── data/          # 示例数据、采集数据和回放数据
└── reports/       # 报告模板
```

## 推荐学习顺序

讲义顺序按学生实际做项目的习惯组织：先知道最终要做一个什么系统，再看完整实现路线；然后先调通 PPG/SpO2，再调通 ECG；随后用插线方式组成 Demo 系统，完成上位机显示、PCB 设计、系统联调和进阶任务。

1. `docs/01-system-overview.md`
2. `docs/02-implementation-roadmap.md`
3. `docs/03-cubemx-vscode-hal.md`
4. `docs/04-ppg-spo2-max30102-principle.md`
5. `docs/05-max30102-bringup.md`
6. `docs/06-ecg-ads1292r-principle.md`
7. `docs/07-ads1292r-bringup.md`
8. `docs/08-demo-wiring-and-integration.md`
9. `docs/09-data-protocol-and-pc-viewer.md`
10. `docs/10-pcb-design.md`
11. `docs/11-safety-and-ethics.md`
12. `docs/12-assessment.md`
13. `docs/13-github-workflow.md`
14. `docs/14-learning-resources.md`
15. `docs/15-troubleshooting.md`
16. `docs/16-advanced-bp-estimation.md`
17. `docs/17-technical-research-report.md`
18. `labs/README.md`
19. `firmware/README.md`
20. `pc_software/README.md`
21. `hardware/README.md`

也可以直接打开 `docs/README.md` 查看讲义目录。

## 关键参考资料

- TI ADS1292R: https://www.ti.com/product/ADS1292R
- ADS1292R datasheet: https://www.ti.com/lit/ds/symlink/ads1292r.pdf
- Analog Devices MAX30102: https://www.analog.com/en/products/max30102.html
- MAX30102 datasheet: https://www.analog.com/media/en/technical-documentation/data-sheets/MAX30102.pdf
- STM32CubeMX: https://www.st.com/en/development-tools/stm32cubemx.html
- STM32CubeCLT: https://www.st.com/en/development-tools/stm32cubeclt.html
- STM32 VS Code Extension: https://marketplace.visualstudio.com/items?itemName=stmicroelectronics.stm32-vscode-extension
- EasyEDA Pro / 立创EDA专业版文档: https://prodocs.easyeda.com/
