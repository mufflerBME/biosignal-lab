# Lab05 同步采集与数据协议

## 目标

将 ECG、红光 PPG、红外 PPG 和 SpO2 参数统一到同一时间轴，并发送给上位机。

## 学生任务

- 设计统一时间戳。
- 为 ECG、红光 PPG、红外 PPG 添加采样时间。
- 设计文本或二进制数据协议。
- 输出包含 ECG、PPG、HR、PR、SpO2 和状态的数据帧。
- 在 `docs/09-data-protocol-and-pc-viewer.md` 基础上写出本组协议说明。

## 验收

- 上位机能同时显示 ECG、红光 PPG 和红外 PPG。
- 数据帧字段含义清楚。
- 能处理传感器未连接、PPG 信号弱、SpO2 无效和 ECG 导联异常。
