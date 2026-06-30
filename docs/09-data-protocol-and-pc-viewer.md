# 09 数据协议与上位机显示

上位机需要稳定解析 STM32 输出的数据。课程中推荐学生先设计简单、可调试的数据帧，再逐步优化。

## 文本协议

初期推荐使用文本协议，方便串口调试：

```text
ECGPPG,t_ms,ecg_raw,ppg_ir,ppg_red,hr,pr,spo2,rr_ms,quality,status
```

示例：

```text
ECGPPG,123456,10234,532100,420880,72,73,98,833,86,OK
```

字段说明：

| 字段 | 单位 | 说明 |
| --- | --- | --- |
| `t_ms` | ms | 统一时间戳 |
| `ecg_raw` | raw | ECG 原始值或滤波值 |
| `ppg_ir` | raw | 红外 PPG |
| `ppg_red` | raw | 红光 PPG |
| `hr` | bpm | ECG 心率 |
| `pr` | bpm | PPG 脉搏率 |
| `spo2` | % | 血氧估计值，无效时可输出 0 或 -1 |
| `rr_ms` | ms | RR 间期 |
| `quality` | 0-100 | 综合信号质量 |
| `status` | - | OK、NO_FINGER、LEAD_OFF、SPO2_INVALID 等 |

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
spo2    : uint8
rr_ms   : uint16
quality : uint8
status  : uint8
crc     : uint8
```

## 学生需要完成

- 明确本组采用文本协议还是二进制协议。
- 在 `firmware/docs/protocol.md` 中写清字段含义。
- 在上位机中处理丢帧、空行、异常字段和串口断开。
- 在报告中给出至少一段真实数据样例。
