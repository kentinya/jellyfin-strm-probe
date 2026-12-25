# 参考来源

- Jellyfin 官方：[12.2](https://github.com/jellyfin/jellyfin/releases/tag/v12.2)（`ca0f16eb7c195f720a1493ed469a27c4657db0c6`）、[12.3](https://github.com/jellyfin/jellyfin/releases/tag/v12.3)（`06de749d435e2d0be0c5119a41f2300fdd7143e5`）、[12.4](https://github.com/jellyfin/jellyfin/releases/tag/v12.4)（`83d0d0e7f76e23e2e085c8ff67d28b772d35967d`）。镜像与 SDK 来源见 [环境](development-environment.md)；源码定位不代表实测通过。
- 12.2 原生接入：[`MediaSourceManager`](https://github.com/jellyfin/jellyfin/blob/ca0f16eb7c195f720a1493ed469a27c4657db0c6/Emby.Server.Implementations/Library/MediaSourceManager.cs#L177-L198) · [`ProbeProvider`](https://github.com/jellyfin/jellyfin/blob/ca0f16eb7c195f720a1493ed469a27c4657db0c6/MediaBrowser.Providers/MediaInfo/ProbeProvider.cs#L234-L332) · [取消与权限](compatibility.md#播放与批量取消语义)。
- 首版发布参考 [STRM-Generator-GO 工作流](https://github.com/kentinya/STRM-Generator-GO/blob/main/.github/workflows/release.yml)，本项目不包含其生成器。其他调研原文见 `1752e6c028e9fdcb57709eef5c4b2776ce59762a:docs/references.md`。

<a id="retired-plans"></a>
## 历史快照

| 内容 | `git show` 读取位置 |
|---|---|
| 旧 V3.0 方案与合同 | `4b1d0468c1e43e6e9034ef98e99b6cc44ea59485` |
| 旧 V4.2 方案 | `fdcd3fc5576a1eba7835c9e9ff261ac6844a2e96` |
| Slice 4 交付设计 | `e09fef919ff82048f84ff9f1d5b486d7660f8217:docs/slice-4-delivery-plan.md` |
| Slice 5 视频播放／ColorRange／CI 设计 | `e09fef919ff82048f84ff9f1d5b486d7660f8217:docs/slice-5-playback-test-plan.md` |

V4.3 原方案只在本地按需参考；不要求恢复任何旧文档或重新执行旧计划。实际结果见 [进度](progress.md)。
