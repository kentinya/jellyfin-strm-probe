# 发布

当前正式版为 [v0.1.0](https://github.com/kentinya/jellyfin-strm-probe/releases/tag/v0.1.0)。发布与推送需要明确授权；不覆盖已公开的标签或附件。

1. 验收指定 Linux x64 ZIP，固定源提交、SDK／依赖、输入与包摘要，记录实际支持范围。
2. [发布工作流](../.github/workflows/release.yml) 由 `v*` 标签触发，目前只批准 `v0.1.0`。核对标签祖先、固定构建输入，完成锁定还原、质量检查和回归。首版用 `PathMap` 和固定 SourceLink 重现构建路径；ZIP、DLL、来源清单摘要不符即停止。
3. 上架 ZIP、来源清单、`.zip.sha256`、`SHA256SUMS.txt` 四个附件。先上传草稿，再下载逐字节比对，成功后才公开。
4. 自托管 [manifest.json](../manifest.json) 指向同一已验收 ZIP；目录校验用 MD5，来源与验收用 SHA-256。运行 `python3 scripts/check_plugin_repository.py`（或传 `--package`），再验证原生网页安装与重启。未申请官方收录。

新发行版须更新批准的源码、构建输入与产物身份，不沿用首版摘要。凭据、运行库、私有证据和本地 V4.3 方案不随发布上传。
