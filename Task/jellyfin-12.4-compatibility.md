# Jellyfin 12.4.0 干净安装冒烟

**PASS，2026-11-21。** 在固定 Linux amd64 镜像中使用原 v0.1.0 ZIP；仅调整隔离测试工具和输入，未改插件或发布包。[环境锁](../dev/images-12.4.lock.json) · [官方源码标签](https://github.com/jellyfin/jellyfin/releases/tag/v12.4)

## 结果

- 手动安装和重启后 Active；八个部署文件摘要匹配。配置保存后可读回，原生任务唯一、默认无触发器，手动执行完成。
- MP4／MKV 原生 Web 有画面并推进。MP4 首次信任和未变复查均为零插件探测；同内容仅换 URL 后记录一次匹配原生调用并保存地址、主流和指纹。重启后先只读确认新状态，再请求 PlaybackInfo，零插件探测。
- 独立复验的 12.4 和默认 12.2 干净安装均通过。SDK 10.0.401 锁定还原、Release 构建、205 项 C# 测试和格式检查通过。Python 3.11.10 全量重跑 467 项、零跳过；首轮三项清理测试受并行运行的 12.2 容器影响，停止后重跑通过。
- 本次不覆盖网页仓库安装、跨版本迁移、完整播放矩阵、千项容量、音频 STRM 或代理联调。

## 复现

`package` 指原发布 ZIP（旁边有来源清单），`evidence` 为全新或空的本机证据目录；使用空闲回环端口和新工作区。

```bash
JF_PROBE_PACKAGE_PORT=18247 timeout 15m python3 scripts/run_isolated_package_integration.py \
  --server-version 12.4 --scenario clean --package "$package" --evidence-dir "$evidence" --keep-workspace
```

以本轮 Compose 文件及项目身份停止两项服务后记录退出状态。本轮实际复验均正常退出，无 OOM。完整报告、实际范围与本机索引见 `bafab81:Task/jellyfin-12.4-compatibility.md`。
