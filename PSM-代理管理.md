> 本页从 [README](https://github.com/jinqians/snell.sh#readme) 移来 ｜ [Wiki 首页](Home) ｜ [English](Overview)

如果你的需求不止 Snell，推荐使用同作者的
**[PSM — Proxy Stack Manager](https://github.com/jinqians/proxy-stack)**：
一个用单条 `psm` 命令统一管理多协议、多内核的 Linux 代理服务端工具。

```bash
bash <(curl -fsSL https://psm.jinqians.com)
```

| 维度 | 内容 |
|------|------|
| 支持协议 | VLESS Reality / Vision / XHTTP、Shadowsocks、Hysteria2、**Snell**、AnyTLS |
| 并行内核 | Xray、sing-box、mihomo 三套内核可同时运行 |
| 端口复用 | Nginx SNI 分流，多协议共用 443 端口 |
| 证书管理 | 基于 acme.sh 自动申请与续期 |
| 流量管理 | 流量统计、月度限额、超限自动暂停 |
| 通知 | Telegram Bot 推送 |
| 安全加固 | SSH 加固、Fail2ban、蜜罐 |
| 其他 | 多语言界面（中/英/韩/俄）、Docker 应用管理、备份还原、节点 URI 与二维码导出 |

**怎么选？**

| 场景 | 建议 |
|------|------|
| 只想快速起一个 Snell 节点 | 用本项目的一键脚本或 Docker 镜像 |
| 需要 Snell + 其他协议、443 复用、证书、流量限额 | 用 [PSM](https://github.com/jinqians/proxy-stack) |
| 本项目菜单里的 VLESS Reality / 流量管理 | 均已整合进 PSM |
