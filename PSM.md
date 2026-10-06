> Moved here from the [README](https://github.com/jinqians/snell.sh#readme) ｜ [Wiki home](Home) ｜ [中文](项目介绍)

If you need more than Snell, use the same author's
**[PSM — Proxy Stack Manager](https://github.com/jinqians/proxy-stack)**: a single `psm`
command that manages multi-protocol, multi-core proxy servers on Linux.

```bash
bash <(curl -fsSL https://psm.jinqians.com)
```

| Area | Details |
|------|---------|
| Protocols | VLESS Reality / Vision / XHTTP, Shadowsocks, Hysteria2, **Snell**, AnyTLS |
| Cores | Xray, sing-box and mihomo running in parallel |
| Port sharing | Nginx SNI routing, multiple protocols on port 443 |
| Certificates | Automatic issuance and renewal via acme.sh |
| Traffic | Accounting, monthly quotas, auto-suspend on overage |
| Notifications | Telegram bot |
| Hardening | SSH hardening, Fail2ban, honeypots |
| Extras | Multi-language UI (zh/en/ko/ru), Docker app management, backup & restore, node URI and QR export |

**Which one to use?**

| Scenario | Suggestion |
|----------|------------|
| Just spin up a Snell node quickly | This project's script or Docker image |
| Snell plus other protocols, 443 sharing, certs, quotas | [PSM](https://github.com/jinqians/proxy-stack) |
| VLESS Reality / traffic management in this menu | Already merged into PSM |
