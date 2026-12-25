# 仓库开发约束

项目为 C# Jellyfin 插件 `Jellyfin.Plugin.StrmProbeOptimizer`。

## 开工与交付

1. 先运行 `git status --short --branch`，保留已有改动。开始实施前运行 `python3 scripts/check_governance.py`。
2. 按 [开发流程](docs/development-workflow.md) 工作。从 [SLICE.md](SLICE.md)、[TASK.md](TASK.md) 和 [进度](docs/progress.md) 确认当前授权；历史记录不启动新工作。需求、范围和架构分别见 [需求](docs/requirements.md)、[范围](docs/scope.md) 和 [架构](docs/architecture.md)。
3. 在授权范围内完成修改和验证。基于实际代码和可达的原生入口，不伪造入口或以不可达场景扩大范围。分别报告单元、真实 Jellyfin 和外部联调结果；未运行、阻塞、跳过均不算通过。
4. 不自动推送、改写历史、破坏性清理、操作生产媒体或运行中的生产 Jellyfin。不绕过只读 Git 边界。只有明确要求才委派代理。

## 产品与隐私边界

- [需求](docs/requirements.md) 中的探测决策、原生权限、首次信任、成功保存后提交、失败恢复、共享与批量停止规则不可弱化。播放正确性优先于跳过探测。
- 插件只读受支持的版本化 STRM，不开发生成器、不调用 OpenList 元数据 API、不下载媒体计算哈希、不改代理。以 Jellyfin 原生探测、媒体流存储和任务调度为准；SQLite 只存五字段历史指纹。
- 需要大库时复用现存全部 1004 项，门槛至少 1000 项真实原生候选；不截取、不另跑 3000 级或因阶段结束重建。按场景核验和恢复基线，准备数据复用不等于结果复用。
- 仅声明有证据的版本与范围。音频 STRM、JellyfinProxy 专属开发与验收不在范围内；视频音轨与通用规则保留。
- 日志不泄露签名 URL、token、Cookie 或私有路径。V4.3 原方案仅作可选本地参考，不跟踪、不上传、不作校验依赖；不上传凭据、运行数据库、忽略产物或原始私有证据。
