> 本页从 [README](https://github.com/jinqians/snell.sh#readme) 移来 ｜ [Wiki 首页](Home) ｜ [English](Overview)

仓库内提供一份可参考的 Surge 完整配置：[surge.conf](https://github.com/jinqians/snell.sh/blob/main/surge.conf)

```
https://raw.githubusercontent.com/jinqians/snell.sh/refs/heads/main/surge.conf
```

包含的内容：

| 段落 | 内容 |
|------|------|
| `[General]` | DNS、跳过代理、日志级别等基础参数 |
| `[Proxy]` | Snell v4 / v5、Snell + ShadowTLS、VMess 等节点写法示例 |
| `[Proxy Group]` | 策略组划分示例 |
| `[Rule]` | 常用分流规则 |
| `[URL Rewrite]` / `[MITM]` | 重写与 MITM 示例 |

> 配置中的服务器地址与 PSK 均为示例，使用前请替换成你自己的节点信息。

**手搓 Snell 教程**：[Snell v4 部署教程](https://vps.jinqians.com/snell-v4%e9%83%a8%e7%bd%b2%e6%95%99%e7%a8%8b/)
