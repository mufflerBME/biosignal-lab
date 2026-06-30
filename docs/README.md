# 讲义学习顺序

本目录按“学生真正怎么做项目”的顺序组织：先知道最终系统是什么，再看一条清晰实现路线；然后先做 PPG/SpO2，因为 MAX30102 的 I2C 调试相对直观；再做 ECG，因为 ADS1292R 涉及 SPI、DRDY 和人体安全；最后把模块组成 Demo，进入上位机、PCB、联调、验收和进阶任务。

## 第一部分：先知道要做什么

1. `01-system-overview.md`：最终系统功能、硬件组成、数据流和软件分层。
2. `02-implementation-roadmap.md`：从零开始一步一步实现的路线。
3. `03-cubemx-vscode-hal.md`：CubeMX、VS Code 和 HAL 开发环境。

## 第二部分：先调通 PPG/SpO2

4. `04-ppg-spo2-max30102-principle.md`：PPG、SpO2 和 MAX30102 原理。
5. `05-max30102-bringup.md`：MAX30102 如何与 STM32 开发板调通。

## 第三部分：再调通 ECG

6. `06-ecg-ads1292r-principle.md`：ECG 和 ADS1292R 原理。
7. `07-ads1292r-bringup.md`：ADS1292R 如何与 STM32 开发板调通。

## 第四部分：组成完整 Demo

8. `08-demo-wiring-and-integration.md`：插线 Demo 搭建与系统集成。
9. `09-data-protocol-and-pc-viewer.md`：串口数据协议与上位机显示。
10. `10-pcb-design.md`：系统原理图与 PCB 设计。

## 第五部分：规范、验收与进阶

11. `11-safety-and-ethics.md`：人体连接、电气安全和工程伦理。
12. `12-assessment.md`：验收与评分建议。
13. `13-github-workflow.md`：GitHub 协作流程。
14. `14-learning-resources.md`：学习资源索引。
15. `15-troubleshooting.md`：调试排错指南。
16. `16-advanced-bp-estimation.md`：进阶血压估计研究。
17. `17-technical-research-report.md`：技术实现研究报告。

