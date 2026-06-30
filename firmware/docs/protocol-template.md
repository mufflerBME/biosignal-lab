# 固件数据协议模板

每组需要复制本文件并改名为 `protocol.md`，填写本组最终协议。

## 协议类型

- 文本协议 / 二进制协议：
- 波特率或 USB CDC：
- 波形发送频率：
- 参数发送频率：

## 字段定义

| 字段 | 类型 | 单位 | 说明 |
| --- | --- | --- | --- |
| `t_ms` | uint32 | ms | 统一时间戳 |
| `ecg` | int32 | raw | ECG 原始值或滤波值 |
| `ppg_ir` | uint32 | raw | PPG 红外通道 |
| `ppg_red` | uint32 | raw | PPG 红光通道 |
| `hr` | uint16 | bpm | 心率 |
| `pr` | uint16 | bpm | 脉搏率 |
| `spo2` | int16 | % | 血氧估计值，无效时使用 -1 |
| `rr_ms` | uint16 | ms | RR 间期 |
| `quality` | uint8 | 0-100 | 信号质量 |
| `status` | enum | - | OK/NO_FINGER/LEAD_OFF/SPO2_INVALID |

## 示例数据

```text
ECGPPG,123456,10234,532100,420880,72,73,98,833,86,OK
```

## 异常处理

- MAX30102 未连接：
- 手指未放置：
- PPG 饱和：
- SpO2 无效：
- ECG 导联脱落：
- 数据解析失败：

