# 最近一次运行

- 时间：2026-12-20T17:55:11Z
- 触发：schedule
- 运行号：50659620960

```
[DMIT 新公告] 🔴 LAX 区域 I/O 异常   严重故障 · 观察中 · 2026-12-2
  公告 | dmitnews | 2026-12-20T14:40:16+00:00
🔴 LAX 区域 I/O 异常 
 严重故障 · 观察中 · 2026-12-20 14:37 UTC 

DMIT 已观测到 LAX 区域出现 I/O 异常。根据当前数据规模评估，预计约 12% 的客户受到影响。引发 I/O 异常的节点已由 Ceph 自动执行隔离并完成恢复。DMIT 正在排查此次故障的根本原因，后续将公布更多信息。
https://t.me/dmitnews/501

  公告 | DMIT_INC | 2026-12-20T14:37:10+00:00
🟢 LAX region I/O anomalies 
 Critical · Resolved · 2026-12-20 16:07 UTC 

 Resolved 2026-12-20 16:07 UTC 
A kernel AMD IOMMU switching fault bug triggered a Page Fault in the network card driver. During recovery, the Mellanox mlx5 driver restored only a single queue rather than all queues, causing a large number of TX errors and triggering repeated OSD restarts. These frequent OSD restarts caused data replication issues, ultimately resulting in an I/O interruption.

 Monitoring 2026-12-20 14:37 UTC 
DMIT has observed I/O anomalies in the LAX region. Based on current data volume estimates, appr
https://t.me/DMIT_INC/1303

[mail] sent as yan***@qq.com -> liu***@gmail.com
```
