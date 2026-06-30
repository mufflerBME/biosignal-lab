# 上位机程序架构说明

上位机用于实时显示 ECG/PPG 波形、参数和血压趋势，并保存实验数据。教师不提供完整实现代码，学生需要根据协议自行实现。

## 推荐技术路线

- Python 3。
- 串口通信：`pyserial`。
- 实时绘图：`pyqtgraph` 或 `matplotlib`。
- 数据保存：CSV。

## 推荐模块

```text
pc_software/viewer/
├── README.md
├── requirements.txt
├── serial_reader.py
├── protocol_parser.py
├── data_buffer.py
├── main_window.py
└── csv_logger.py
```

## 模块职责

| 模块 | 职责 |
| --- | --- |
| `serial_reader` | 打开串口、读取原始字节或文本行 |
| `protocol_parser` | 将数据帧解析为样本对象 |
| `data_buffer` | 保存最近一段时间的 ECG/PPG/参数 |
| `main_window` | 绘图和界面状态显示 |
| `csv_logger` | 保存实验数据 |

## 界面建议

上位机至少包含：

- 串口选择、波特率选择、连接/断开按钮。
- ECG 波形窗口。
- PPG 波形窗口。
- HR、PR、PAT、趋势、信号质量显示。
- 开始/停止保存按钮。
- 串口状态和错误提示。

## 学生需要完成

- 根据本组固件协议实现解析。
- 处理空行、坏帧、串口断开。
- 限制绘图窗口长度，避免长时间运行卡顿。
- 保存 CSV，并在报告中展示一段真实数据。

