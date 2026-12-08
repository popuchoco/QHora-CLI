# QHora-CLI

[繁體中文](README.md) | [English](README.en.md)

QHora-CLI 是供 QHora-301W 使用的只读 CLI 与 stdio MCP Server。它把 QuRouter Web API、固定 SSH 诊断命令与 Uptime Kuma 公开 Status Page 集成到同一组指令与 MCP tools。程序应运行在可信任的管理主机或 NAS；不安装到路由器固件中。

## 功能与限制

| 来源 | 功能 | 条件与目前限制 |
|---|---|---|
| QuRouter Web API | Overview、固件、CPU、内存、运行时间；Ports 与 WAN 区块逐项报告 | 登录后读固定 endpoint，再注销。已测试固件 2.7.2.121 的 Ports/WAN API 返回 HTTP 519、`-2`，故会显示 unavailable，不会猜测数据 |
| SSH | uptime、内存、接口、IP、路由、邻居、Wi-Fi、listener、文件系统与 mounts 摘要 | 需 OpenSSH client、key 与 pinned `known_hosts`。`admin` 无权读取 iptables |
| Uptime Kuma | 公开 Status Page 的 monitor 分组、状态、延迟与检查时间 | 不需 Kuma 管理账号凭据或 SSH；只读取已发布页面，不创建或修改 monitors |
| 第三方 API 状态 | 读取 Kuma 中以 HTTP monitor 设置的第三方 API 可用状态 | Kuma monitor 是健康探测，不是即时任意 API proxy；详细数据须由专用只读集成直接读取 |

程序不提供任意 shell、任意 URL fetch、路由器设置修改、重开机或 Kuma 管理操作。QuRouter Web API 登录使用 `force=false`，不会取代现有管理会话。

## 快速开始

需求：Python 3.11 以上。运行 CLI/MCP 核心程序不需要第三方 Python 运行时依赖；SSH 模式另需系统 OpenSSH client。

```powershell
cd E:\QHora-CLI
python -m qrouter_cli.cli --help
```

安装命令行入口（选用）：

```powershell
python -m pip install -e .
qurouter --help
```

### 只用 Web API：不装 Kuma、不启用 SSH

这是最少依赖的使用方式。只需路由器 Web API 账号与密码文件；不必设置 `KUMA_*` 或 `QROUTER_HOST`／SSH key。

```powershell
$env:QROUTER_WEB_BASE_URL = "https://192.168.100.1/miro/api"
$env:QROUTER_WEB_USERNAME = "monitor"
$env:QROUTER_WEB_PASSWORD_FILE = "C:\secrets\qhora_web_password"
$env:QROUTER_WEB_CA_FILE = "C:\secrets\qhora_ca.pem"
python -m qrouter_cli.cli router web-status
```

输出会逐项显示 API 区块状态。来源成功但某些固件 endpoint 失败时，整体状态会是 `partial`。MCP 对应工具为 `qrouter_web_status`。

### 读取 Uptime Kuma

Kuma 必须启用并发布 Status Page。此采集器不需要 Kuma 管理账号凭据，也不依赖 SSH。

```powershell
$env:KUMA_BASE_URL = "http://uptime-kuma:3001"
$env:KUMA_STATUS_SLUG = "home-network"
python -m qrouter_cli.cli kuma status
python -m qrouter_cli.cli kuma monitor --name "QuRouter Web"
```

默认缓存 15 秒；上游失败时，在 stale 上限内返回最近成功数据并标示 `stale`。可用 `KUMA_CACHE_TTL`（1–300 秒）及 `KUMA_STALE_MAX_AGE`（1–3600 秒）调整。

### SSH 诊断

SSH 只接受系统 OpenSSH client 的 key authentication 与 pinned host key。请先创建最低权限账号、可信任的 `known_hosts` 与专用私钥。

```powershell
$env:QROUTER_HOST = "192.168.100.1"
$env:QROUTER_PORT = "22200"
$env:QROUTER_USER = "monitor"
$env:QROUTER_KEY_FILE = "C:\secrets\qhora_ed25519"
$env:QROUTER_KNOWN_HOSTS = "C:\secrets\known_hosts"
python -m qrouter_cli.cli router status
python -m qrouter_cli.cli router interfaces
python -m qrouter_cli.cli router wifi
```

完整子命令可用 `python -m qrouter_cli.cli router --help` 查看。指令固定在程序 allowlist 中；调用端不能传任意远程命令。

## CLI 指令

```text
qurouter router web-status
qurouter router integrated-status
qurouter router status
qurouter router interfaces|addresses|routes|neighbors|wifi|listeners|filesystems
qurouter kuma status
qurouter kuma monitor --name "QuRouter Web"
```

`router integrated-status` 将 QuRouter Web API 与 Kuma 的 `QuRouter Web` heartbeat 合并；若没有设置 Kuma，请用 `router web-status`。`router status` 和 `router <section>` 使用 SSH。

## MCP Server

Server 使用 stdio JSON-RPC，提供下列只读 tools：

| Tool | 依赖 | 用途 |
|---|---|---|
| `qrouter_web_status` | QuRouter Web 账号凭据 | 直接读路由器 Overview／Ports／WAN API |
| `qrouter_integrated_status` | QuRouter Web 账号凭据 + Kuma Status Page | 交叉检查 Web API 与 `QuRouter Web` heartbeat |
| `qrouter_router_status` | SSH key + pinned host key | 收集固定命令的系统摘要 |
| `qrouter_router_read` | SSH key + pinned host key | 读取 allowlist 中的单一诊断区块 |
| `qrouter_kuma_status` | Kuma Status Page | 列出 monitor 状态 |
| `qrouter_kuma_monitor` | Kuma Status Page | 依完全相符的名称筛选 monitor |

无 Kuma、无 SSH 的 MCP Host 范例：

```json
{
  "mcpServers": {
    "qhora-web-only": {
      "command": "uv",
      "args": ["run", "--directory", "E:/QHora-CLI", "python", "-m", "qrouter_cli.mcp_server"],
      "env": {
        "QROUTER_WEB_BASE_URL": "https://192.168.100.1/miro/api",
        "QROUTER_WEB_USERNAME": "monitor",
        "QROUTER_WEB_PASSWORD_FILE": "C:/secrets/qhora_web_password",
        "QROUTER_WEB_CA_FILE": "C:/secrets/qhora_ca.pem"
      }
    }
  }
}
```

完整设置请只提供实际启用的来源。不要把密码、API token 或私钥直接写进 MCP 配置文件。

## 安全与传输

QuRouter API 将密码以 Base64 放入登录请求；Base64 不是加密。程序默认拒绝 HTTP，HTTPS 会验证凭证，可用 `QROUTER_WEB_CA_FILE` 指定私有 CA。只有在可信任且隔离的管理 LAN 上，才以 `QROUTER_WEB_ALLOW_INSECURE_HTTP=1` 明确允许 HTTP；这会让密码以明文发送。此设备 HTTPS 凭证若未受主机信任，请先部署／信任正确 CA，不要关闭验证。

`QROUTER_WEB_BASE_URL` 必须明确设置，程序不会套用任何 HTTP 默认网址。请优先用 `QROUTER_WEB_PASSWORD_FILE` 搭配操作系统 ACL 或 secret manager；避免设置 `QROUTER_WEB_PASSWORD`，因为环境变量可能被同机具权限的进程查看。可设置 `QROUTER_LOG_LEVEL=INFO`（或 `DEBUG`、`WARNING`、`ERROR`）启用 stderr JSON 日志；默认关闭。记录固定包含 `timestamp`、`level`、`event`，可选字段仅有 `component`、`operation`、`source`、`status`、`error_type`、`error_code`、`http_status`、`duration_ms`；MCP 成功耗时只在 DEBUG 级别记录。集成状态默认查找 Kuma monitor `QuRouter Web`，可用 `QROUTER_KUMA_MONITOR_NAME` 覆盖。SSH 原始解析诊断默认关闭；设 `QROUTER_INCLUDE_RAW_ON_PARSE_ERROR=1` 才会返回最多 10 行、每行 200 字符的片段，其中可能含 SSID、IP 或 MAC。

细节见 [Security Policy](SECURITY.md) 与 [docs/SECURITY.md](docs/SECURITY.md)。

## 文档

- [产品架构](docs/PRODUCT_ARCHITECTURE.md)
- [Software Design（SD）](docs/SD.md)
- [安全性设计](docs/SECURITY.md)
- [English README](README.en.md)

## 开发与验证

```powershell
python -m unittest discover -v
python -m compileall -q qrouter_cli tests
```

可用 `python -m qrouter_cli.mcp_server` 启动 MCP stdio server。CLI/MCP 不会修改路由器或 Kuma 设置；登录与注销会创建并清除短期 Web API session。

## License

本项目采用 MIT License，详见 [LICENSE](LICENSE)。
