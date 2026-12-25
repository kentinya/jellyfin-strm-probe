# 安装与恢复

先核对 [兼容性](compatibility.md)。发布包仅为 Linux x64，不包含 Jellyfin 核心库或 FFmpeg。

## 网页安装

在 **控制台 → 插件 → 管理仓库**增加自托管仓库：

```text
https://raw.githubusercontent.com/kentinya/jellyfin-strm-probe/main/manifest.json
```

在“全部／可用”（旧界面“目录”）选 **STRM Probe Optimizer** `0.1.0.0`，确认安装，重启后检查 Active。服务器须能访问 GitHub 下载及重定向地址。Release 附件的来源清单不是仓库索引。12.4.0 的实测路径是手动安装。

## 手动安装

1. 从 [v0.1.0 Release](https://github.com/kentinya/jellyfin-strm-probe/releases/tag/v0.1.0) 下载 Linux x64 ZIP、来源清单和校验文件。在下载目录运行 `sha256sum -c SHA256SUMS.txt`。
2. 停止目标 Jellyfin；升级前先备份。把 ZIP 内的完整 `Jellyfin.Plugin.StrmProbeOptimizer_0.1.0.0/` 放入插件目录（容器中通常为 `/config/plugins/`）。不要用源码压缩包或单独复制 DLL。
3. 启动并确认插件 Active，打开 [配置页](core-configuration.md)。

损坏、不匹配或含越界路径、符号链接的归档不应安装；不要覆盖原有效安装。

## 备份与恢复

停止 Jellyfin 后备份以下配置和指纹；恢复时在停机状态放回原路径，再启动确认：

- `config/plugins/configurations/Jellyfin.Plugin.StrmProbeOptimizer.xml`
- `config/data/plugins/b061643ed17d4c6e8ba26b57e286bd20/strm-fingerprints.db`

如需回到原生处理，在插件管理禁用后重启；移除时停机后移除插件版本目录并重启。重装原 ZIP 并重启，保留的配置和历史指纹会继续使用。媒体探测失败时先修复媒体或 STRM 再重试；启动核心注册失败不保证自动回退。

## 本地打包

用 [固定 SDK 和 Release 构建](development-environment.md#构建与隔离实例)，工作区的已跟踪文件须干净。生成归档与两个同名 sidecar：

```bash
python3 scripts/package_plugin.py --configuration Release --runtime linux-x64 --output-dir artifacts/releases
python3 scripts/package_plugin.py --verify artifacts/releases/Jellyfin.Plugin.StrmProbeOptimizer_linux-x64.zip
```

`--verify` 核对旁边的来源清单、归档及逐文件摘要、依赖与元数据。其他提交的本地包不等于正式附件。[发布流程](release-process.md)
