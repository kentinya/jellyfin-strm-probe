# 进度与历史

Slice 1～6 均已关闭，无活动实施任务。历史结果、Base、失败记录和验收决定保持原样；移除的是角色流程，不是测试记录。可用 `git show <关闭快照>:SLICE.md` 和同一快照的 `TASK.md` 查看完整合同、任务与证据索引。

| Slice | Base SHA | Implementation Head | 关闭快照 |
|---|---|---|---|
| [1](#slice-1-closed) | `8a6a955357a6fe7a6aea9dafead0ec33ffd203f3` | `2b1e1b5bcf77b06997fabed5a31147838db16b47` | `924816a84c74f5d79c107478f2d40e621cb8be8d` |
| [2](#slice-2-closed) | `924816a84c74f5d79c107478f2d40e621cb8be8d` | `59fd3f7e4b6623449a691574fb69b817db72c2ae` | `6da90ab6bd8995d8204ae0b7faf786c823699fe6` |
| [3](#slice-3-closed) | `6da90ab6bd8995d8204ae0b7faf786c823699fe6` | `7c64eb5dcad6e5f20fb7eb41819be2521f65484d` | `03169b07d110964562f7da31d2c3d7add82e5ff5` |
| [4](#slice-4-closed) | `03169b07d110964562f7da31d2c3d7add82e5ff5` | `8573dfbffebb785261668f9cd5c895be937e000e` | `020b05a6cb2026fbc5e6bcdf5e868345470594fb` |
| [5](#slice-5-closed) | `323a3f310100c38c373ce078767d50f4135e8cf1` | `cab2eb50dbb3d29a58b09d9c63128cbc87545636` | `c2ce9bd0ac0baf8d95bbc8c89c746907462ebf1b` |
| [6](#slice-6-closed) | `1379ff0e6f3e572d1d843c835a2d8af250c49ec7` | `947f70319ef290300814d1019875a65f42f39a74` | `e09fef919ff82048f84ff9f1d5b486d7660f8217` |

<a id="slice-1-closed"></a>
## Slice 1 · 2026-10-13
12.2 核心接入原型：未变零探测，换址探测与原生保存，失败／竞态保护基线及重启后正确地址。仅进程内原型。

<a id="slice-2-closed"></a>
## Slice 2 · 2026-10-14
完整解析、决策、首次信任、SQLite、多源与共享探测。关闭时不包含真实批量和完整配置页。

<a id="slice-3-closed"></a>
## Slice 3 · 2026-10-16
原生批量任务、配置页、分批读取、真实停止与收尾、播放共享。十万模拟候选仅验证有界分批，不是十万真实库。

<a id="slice-4-closed"></a>
## Slice 4 · 2026-10-20
12.2／Linux x64 安装包、扫描重叠、三源重启及全部 1004 项真实大库。旧代理计划按授权撤出，保持 NOT RUN；聚焦运行不算完整门槛。

<a id="slice-5-closed"></a>
## Slice 5 · 2026-10-23
12.2 的 MP4／MKV 八类决策、ColorRange 修正及干净检出 CI 修复。116 行义务按证据分层核验，不宣称单次跑完；音频 STRM 不在范围内。

<a id="slice-6-closed"></a>
## Slice 6 · 2026-10-24
同一 v0.1.0 ZIP 在 12.3.0／Linux x64 完成六组针对性回归；无新千项、扫描或全部子矩阵结果。Task 6.1 完整记录见 `3e1817206f388cf514b5be1d5fc80e55fef0dc86:TASK.md`。

## 后续兼容验证

[Jellyfin 12.4.0 手动安装冒烟](../Task/jellyfin-12.4-compatibility.md)独立于上述 Slice。后续支持声明以 [兼容性](compatibility.md) 为准。

整理前的完整账本见 `1752e6c028e9fdcb57709eef5c4b2776ce59762a:docs/progress.md`；其本机证据路径不是远程附件。
