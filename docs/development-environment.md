# 开发环境

Linux x64；Git、Python 3.11、Docker／Compose、curl、tar。浏览器验收另需 Node.js／npm、Playwright 1.55.0 和 Chromium 1187。新主机独立核对权限、CPU、内存、磁盘、端口和运行预算，不沿用旧主机路径、账户或容器。

## 准备

在仓库根目录运行：

```bash
git status --short --branch
python3 scripts/check_governance.py
python3 scripts/development_environment.py sdk
```

SDK 10.0.401 由 [环境规格](../dev/environment-spec.json) 固定 URL 与 SHA-512；离线可传 `sdk --sdk-archive /path/to/official.tar.gz`。默认 Jellyfin 12.2.0 与媒体服务用 [公开镜像锁](../dev/images.lock.json)。先安装到本地忽略目录并按 digest 拉取，避免 `provision` 在缺锁时重新解析标签：

```bash
python3 - <<'PYENV'
from pathlib import Path
import json
import subprocess

source = Path('dev/images.lock.json')
lock = json.loads(source.read_text())
assert lock['spec'] == json.loads(Path('dev/environment-spec.json').read_text())
target = Path('artifacts/dev-env/images.lock.json')
target.parent.mkdir(parents=True, exist_ok=True)
if target.exists() and json.loads(target.read_text()) != lock:
    raise SystemExit('Existing image lock differs; inspect it before continuing')
if not target.exists():
    target.write_bytes(source.read_bytes())
for image in lock['images'].values():
    subprocess.run(['docker', '--host', 'unix:///var/run/docker.sock', 'pull',
                    '--platform', 'linux/amd64', image], check=True)
PYENV
python3 scripts/development_environment.py doctor
bash scripts/dotnet-local --info
```

浏览器工具：先运行 `python3 scripts/prepare_browser_tools.py --print-system-packages` 检查系统依赖，再运行 `python3 scripts/prepare_browser_tools.py`。

## 构建与隔离实例

```bash
bash scripts/dotnet-local restore Jellyfin.Plugin.StrmProbeOptimizer.sln --locked-mode
bash scripts/dotnet-local build Jellyfin.Plugin.StrmProbeOptimizer.sln --configuration Release --no-restore
bash scripts/dotnet-local test Jellyfin.Plugin.StrmProbeOptimizer.sln --configuration Release --no-restore
bash scripts/dotnet-local format Jellyfin.Plugin.StrmProbeOptimizer.sln --verify-no-changes --no-restore
python3 -m unittest discover -s tests -v
```

- **开发部署**：`python3 scripts/development_environment.py up`，默认回环端口 18096（`JF_PROBE_PORT`）。在新隔离向导中建 `/media/strm` 和 `/media/local` 临时库，关闭监控、远程提供器、写回与无关任务，清空测试仓库列表。使用合成 `fixture.mp4`、其逐字节副本和真实哈希／Size 的 `Environment Fixture.strm` 夹具。测试帐密放权限为 0600 的 `artifacts/dev-env/credentials.local.json`（`base_url`、`username`、`password`），不提交。
- **归档验收**：包工具使用独立回环端口（默认 18097，`JF_PROBE_PACKAGE_PORT`）和新归属目录，只消费指定 ZIP 与 sidecar；已有非空工作区不接管。默认 12.2；12.3 使用 [规格](../dev/environment-spec-12.3.json)及[锁](../dev/images-12.3.lock.json)，包入口 `--server-version 12.3 --scenario compatibility` 还需证据目录和合格的 `--upgrade-source-workspace`。12.4 使用 [规格](../dev/environment-spec-12.4.json)及[锁](../dev/images-12.4.lock.json)，见 [冒烟命令](../Task/jellyfin-12.4-compatibility.md#复现)。
- **大库**：核验已停止的现存准备库，复用全部 1004 项到隔离副本。使用 [大库命令](test-matrix.md#大库验证)，不清理原库。执行前后核对配置、触发器、媒体和基线，只停止或清理本轮有归属的实例。

环境健康检查不等于实机验收。换机不重设 Base，也不要求旧证据目录存在；必要时安全迁移并核对摘要，否则重跑对应检查。环境历史见 `1752e6c028e9fdcb57709eef5c4b2776ce59762a:docs/development-environment.md`。
