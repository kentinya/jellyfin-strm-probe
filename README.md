# Jellyfin STRM Probe Optimizer

为版本化视频 STRM 减少重复媒体探测。未变化时复用已有媒体流；URL 改变时调用 Jellyfin 原生探测，成功后保存新地址与媒体信息。首次检查默认信任已有主流，不触发全库重探测。

**v0.1.0 · Linux x64**：Jellyfin 12.2.0 完整验收，12.3.0 针对性回归，12.4.0 干净实例手动安装冒烟。[实测范围](docs/compatibility.md)

## 安装

在 Jellyfin **控制台 → 插件 → 管理仓库**添加：

```text
https://raw.githubusercontent.com/kentinya/jellyfin-strm-probe/main/manifest.json
```

在插件目录找到 **STRM Probe Optimizer**，确认安装 `0.1.0.0`，重启并检查状态为 **Active**。也可从 [v0.1.0 Release](https://github.com/kentinya/jellyfin-strm-probe/releases/tag/v0.1.0) 下载 Linux x64 ZIP 手动安装。[校验、安装与恢复](docs/package-installation.md)

## 使用

继续从 Jellyfin 原生界面播放。批量检查在 **控制台 → 计划任务 → STRM 媒体信息检查**，可手动运行、停止或设定时，默认不自动触发。停止仅撤销未开始的工作。

[配置页](docs/core-configuration.md)可设置启用、播放自动检查、媒体库范围、并发（默认 2，允许 1～8，重启生效）与详细日志。

版本 1 的 STRM 示例（SHA-1 和 Size 可选）：

```text
# strm-probe-version:1
# strm-probe-sha1:aabbccddeeff0011223344556677889900112233
# strm-probe-size:10737418240
https://media.example.invalid/video/movie.mkv
```

插件不生成或改写 STRM。同 URL、同大小且无可比内容 SHA-1 时，远程替换可能无法识别。音频 STRM、JellyfinProxy、OpenList 专有行为不在已验证范围内。

## 开发

C#／.NET 10，SDK 10.0.401。插件代码在 `src/`，测试在 `tests/`，环境和隔离工具在 `dev/` 与 `scripts/`。

- 使用：[用户旅程](docs/product-experience.md) · [安装](docs/package-installation.md) · [配置](docs/core-configuration.md)
- 实现：[需求](docs/requirements.md) · [范围](docs/scope.md) · [架构](docs/architecture.md)
- 验证：[开发环境](docs/development-environment.md) · [测试矩阵](docs/test-matrix.md) · [兼容性](docs/compatibility.md)
- 维护：[开发流程](docs/development-workflow.md) · [进度](docs/progress.md) · [发布](docs/release-process.md)

许可证：[GPL-3.0](LICENSE)。
