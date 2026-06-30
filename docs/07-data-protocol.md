# 07 串口数据协议建议

上位机需要稳定解析 STM32 输出的数据。课程中推荐学生先设计简单、可调试的数据帧，再逐步优化。

## 文本协议

初期推荐使用文本协议，方便串口调试：

```text
ECGPPG,t_ms,ecg_raw,ppg_ir,ppg_red,hr,pr,pat_ms,bp_trend,quality
```

示例：

```text
ECGPPG,123456,10234,532100,420880,72,73,245,STABLE,86
```

优点：

- 人眼可读。
- Python 上位机容易解析。
- 适合教学调试。

缺点：

- 带宽占用较高。
- 数值格式错误时需要处理。

## 二进制协议

挑战拓展可设计二进制协议：

```text
Header  : 0xAA 0x55
Version : 1 byte
Length  : 1 byte
t_ms    : uint32
ecg     : int32
ppg_ir  : uint32
ppg_red : uint32
hr      : uint16
pr      : uint16
pat_ms  : int16
trend   : uint8
quality : uint8
crc     : uint8
```

## 学生需要完成

- 明确本组采用文本协议还是二进制协议。
- 在 `firmware/docs/protocol.md` 中写清字段含义。
- 在上位机中处理丢帧、空行、异常字段和串口断开。
- 在报告中给出至少一段真实数据样例。

