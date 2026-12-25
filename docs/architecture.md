# 架构

## 当前实现

播放与原生计划任务共用「解析 → 判断 → 协调 → 原生执行与验证 → 条件提交」。播放器仍按原生用户／选源权限得到 PlaybackInfo。

| 模块 | 责任 |
|---|---|
| `ServiceRegistrator` / `Interceptors` | 包装 Jellyfin 的媒体源、编码、媒体流和项目持久化服务，保留原生委托与生命周期；接入层集中处理版本差异 |
| `StrmManifestReader` / `ProbeDecisionService` | 有界只读解析、纯决策；不访问网络、数据库或发起刷新 |
| `StrmPlaybackOptimizer` / `ProbeExecutionContext` | 取得执行许可后重读源／Manifest／配置／基线；关联同次编码、原生保存、返回源、地址与主流，检查文件未变后提交 |
| `ProbeCoordinator` | 以项目＋媒体源管理实际运行中的共享、开始竞态与全局许可；默认 2、范围 1～8，排队不共享 |
| `StrmProbeScheduledTask` / `BatchCheckRunner` | 用原生 `GetItemIds` 固定去重候选，`GetItemList` 每批最多 128 个完整对象、最多 8 个消费者；重核范围，停止后等待已开始工作结算 |
| `SqliteStrmFingerprintRepository` | 主键 `(item_id, source_key)`，只存 `url_hash`、`sha1`、`file_size`；按基线条件提交，不存完整 URL、流或状态机 |
| `PluginConfiguration` / `IHasWebPages` | 配置写入临时文件再原子替换；用 Jellyfin 标准配置页与原生任务 UI，不自建调度 |

实际开始信号来自匹配的 `IMediaEncoder.GetMediaInfo` 调用；保存信号只在原生 `SaveMediaStreams`／`SaveItems` 成功返回后确认。当前适配保留同次编码与成功保存的完整身份匹配；固定版本的原生重读若仅丢失 `ColorRange`，只允许该字段为 null 的有界差异，不忽略非空冲突或其他字段差异。[证据](progress.md#slice-5-closed)

候选 ID 与去重／排序和原生查询临时分配为 O(N)，不承诺总内存恒定。禁用或 SQLite 异常停止优化并尽可能保留原生委托；启动核心注册失败不保证总能回退。详见 [规则](requirements.md)。

## 接入与交付边界

改动 Jellyfin 接入组合前先实证 DI、真正探测信号与原生地址持久化。插件使用 Jellyfin 自带 FFmpeg／ffprobe。打包、安装和扫描／大库验收工具不是插件运行时组件。[环境](development-environment.md) · [兼容性](compatibility.md)

自动扫描后触发、独立调度、热调整并发、自动修复状态库及跨版本通用二进制都未交付，不是待启动工作。
