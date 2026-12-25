# 兼容性

以下均为同一 v0.1.0 ZIP、Linux x64。实播样本是 MP4／MKV（H.264／AAC）、Jellyfin 原生 Web；不是封装白名单，也不承诺未测格式、客户端或平台。

| Jellyfin | 实测范围 |
|---|---|
| 12.2.0 | 完整验收：播放决策、失败恢复、重启、配置、原生批量、同包安装、全扫描和全部 1004 项大库。[安装／扫描／大库](progress.md#slice-4-closed) · [视频与 CI](progress.md#slice-5-closed) |
| 12.3.0 | 针对性回归：网页安装、非空 12.2 升级、八类代表实播、三类 ColorRange、失败恢复、重启选源、小库批量／权限。未重跑全矩阵、完整扫描或大库。[证据](progress.md#slice-6-closed) |
| 12.4.0 | 干净实例手动安装冒烟：Active、配置重启读回、手动任务、MP4／MKV 实播、MP4 仅换 URL 后的探测与持久化。不覆盖网页安装、升级、全矩阵或大库。[证据](../Task/jellyfin-12.4-compatibility.md) |

发布包的 Controller／Model 为 12.2.0，目标 net10.0、SDK 10.0.401、最低 `targetAbi=12.2.0.0`。ABI 门槛不是任意新版本的实测支持证明。未验证 JellyfinProxy、OpenList 专有行为、其他系统或 CPU 架构，也未实机注入 Jellyfin 内部数据库保存故障或证明通用性能。

## 播放与批量取消语义

在固定 12.2 源码，[`MediaInfoHelper`](https://github.com/jellyfin/jellyfin/blob/ca0f16eb7c195f720a1493ed469a27c4657db0c6/Jellyfin.Api/Helpers/MediaInfoHelper.cs#L148) 的 PlaybackInfo 传允许探测与 `CancellationToken.None`；[`StreamingHelpers`](https://github.com/jellyfin/jellyfin/blob/ca0f16eb7c195f720a1493ed469a27c4657db0c6/Jellyfin.Api/Helpers/StreamingHelpers.cs#L129) 的实际流入口传调用 token 和 `allowMediaProbe=false`。不使用虚构的 PlaybackInfo 参数验证 false 权限。

客户端退出不取消已启动的探测；原生执行自身取消异常保留旧基线并传播。批量停止只撤销未实际开始的工作并等待收尾。新版本须重新核对实际入口和行为。

接口、历史候选及原型记录见 [参考来源](references.md) 和 [Slice 1](progress.md#slice-1-closed)。
