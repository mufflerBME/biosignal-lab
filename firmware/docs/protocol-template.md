# 固件数据协议模板

每组需要复制本文件并改名为 `protocol.md`，填写本组最终协议。

## 协议类型

- 文本协议 / 二进制协议：
- 波特率或 USB CDC：
- 发送频率：

## 字段定义

| 字段 | 类型 | 单位 | 说明 |
| --- | --- | --- | --- |
| `t_ms` | uint32 | ms | 统一时间戳 |
| `ecg` | int32 | raw | ECG 原始值或滤波值 |
| `ppg_ir` | uint32 | raw | PPG 红外通道 |
| `ppg_red` | uint32 | raw | PPG 红光通道 |
| `hr` | uint16 | bpm | 心率 |
| `pr` | uint16 | bpm | 脉搏率 |
| `pat_ms` | int16 | ms | ECG-PPG 时间差 |
| `trend` | enum | - | UP/DOWN/STABLE/UNKNOWN |
| `quality` | uint8 | 0-100 | 信号质量 |

## 示例数据

```text
ECGPPG,123456,10234,532100,420880,72,73,245,STABLE,86
```

## 异常处理

- 传感器未连接：
- ECG 导联脱落：
- PPG 手指未放置：
- 数据解析失败：

