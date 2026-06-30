# 10 GitHub 仓库协作流程

本项目要求学生使用 GitHub 或等价 Git 平台管理工程资料。仓库不是只在最后上传结果，而是记录整个工程过程。

## 仓库命名

推荐使用英文仓库名：

```text
ecg-ppg-spo2-training
```

如果每组单独建仓库，可以加组号：

```text
ecg-ppg-spo2-training-group01
```

GitHub 仓库名建议使用小写英文、数字和连字符，避免空格和中文字符，方便链接、克隆和跨平台使用。

## 推荐提交节奏

每完成一个可验证的小目标就提交一次，例如：

- 工具链工程可编译。
- OLED 显示成功。
- MAX30102 能读寄存器。
- PPG 波形能显示。
- ADS1292R ID 读取成功。
- ECG 波形能显示。
- 数据协议确定。
- 上位机能解析数据。
- 立创EDA原理图完成。
- PCB DRC 检查完成。

## 推荐提交信息

使用简短、可理解的中文或英文：

```text
docs: add safety notes
firmware: configure i2c and oled display
firmware: read max30102 fifo
pc: parse text protocol
hardware: add module carrier schematic
report: add ppg waveform result
```

## 分支建议

简单小组可以只使用 `main` 分支。能力较强的小组可以使用：

- `main`: 稳定版本。
- `firmware`: 固件开发。
- `pc-viewer`: 上位机开发。
- `hardware`: 立创EDA设计。

合并前需要确认工程能打开、文档能阅读、关键截图存在。

## 每组 README 必须包含

- 项目名称。
- 小组成员和分工。
- 硬件清单。
- 引脚连接表。
- 软件运行方法。
- 当前完成状态。
- 已知问题。
- 安全声明。

## 不建议提交

- 未脱敏的人体实验数据。
- 大量临时串口日志。
- 编译输出文件。
- 与本项目无关的视频、压缩包或软件安装包。
- 从网络下载但未注明来源的资料。
