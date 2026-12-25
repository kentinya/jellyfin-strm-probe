# 路线图

| Slice | 目标 | Status | 依赖 |
|---|---|---|---|
| 1 — 核心接入 | 验证派发、探测与原生持久化 | PASS / CLOSED | — |
| 2 — 播放与指纹 | 播放决策、SQLite、多源与并发 | PASS / CLOSED | 1 |
| 3 — 批量检查 | 原生任务、配置、分批与停止 | PASS / CLOSED | 2 |
| 4 — 安装与大库 | 安装恢复、扫描、全部 1004 项 | PASS / CLOSED | 3 |
| 5 — 播放回归 | 视频矩阵、ColorRange 与 CI | PASS / CLOSED | 4 |
| 6 — 12.3 验证 | 同包定向兼容回归 | PASS / CLOSED | 5 |

没有待启动的 Slice。[关闭记录](progress.md) · [版本兼容性](compatibility.md)
