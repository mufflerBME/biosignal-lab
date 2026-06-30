# 数据目录

本目录用于保存课程示例数据和学生实验数据说明。

为保护隐私，默认不上传完整人体实验数据。确需上传时应满足：

- 文件名不包含姓名、学号等身份信息。
- 数据片段长度适中，只用于说明算法和结果。
- 报告中说明采集条件，例如静息、运动后、坐姿或站姿。

推荐 CSV 字段：

```text
t_ms,ecg,ppg_ir,ppg_red,hr,pr,spo2,rr_ms,quality,status
```

进阶血压估计任务可以额外增加：

```text
pat_ms,reference_sbp,reference_dbp,bp_trend
```

