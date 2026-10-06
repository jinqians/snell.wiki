> 本页从 [README](https://github.com/jinqians/snell.sh#readme) 移来 ｜ [Wiki 首页](Home) ｜ [English](Overview)

镜像地址：[`jinqians/snell-server`](https://hub.docker.com/r/jinqians/snell-server)

**镜像标签**

| 标签 | 对应版本 | 说明 |
|------|----------|------|
| `latest` | Snell v5.0.1 | 固定跟随 v5 通道，不会自动升到 v6 |
| `v4` | Snell v4.1.1 | v4 通道最新 |
| `v5` | Snell v5.0.1 | v5 通道最新 |
| `v6` | Snell v6.0.0rc2 | v6 通道最新（预发布） |
| `v4.0.0` `v4.0.1` `v4.1.0` `v4.1.1` | Snell v4 | 固定版本 |
| `v5.0.0` `v5.0.1` | Snell v5 | 固定版本 |
| `v6.0.0b1` … `v6.0.0b4` `v6.0.0rc` `v6.0.0rc2` | Snell v6 | 固定版本（预发布） |

架构支持：v4 / v5 为 `amd64`、`arm64`、`armv7`；v6 上游未提供 armv7 构建，仅 `amd64`、`arm64`。

> **Alpine 宿主机**：先按 [在 Alpine 上启用 Docker](脚本安装与管理#在-alpine-上启用-docker) 把 docker 服务加到 `default` 运行级别，
> 否则重启后 dockerd 不会启动，容器全部离线。

## docker run

### 1. 仅 Snell

> 容器以非特权用户 `nobody`（uid 65534）运行，挂载的配置目录必须对其可写，
> 否则 entrypoint 无法生成配置。启动前执行一次：
> `mkdir -p ./snell-config && chown -R 65534:65533 ./snell-config`

```bash
docker run -d --name snell-server \
  --restart unless-stopped \
  -p 6160:6160/tcp \
  -p 6160:6160/udp \
  -e SNELL_VER=v5 \
  -e SNELL_PORT=6160 \
  -v ./snell-config:/etc/snell \
  jinqians/snell-server:v5

# 查看客户端配置
docker logs snell-server
```

### 2. Snell + ShadowTLS v3

Snell 后端只在容器内监听 `127.0.0.1`，对外仅暴露 ShadowTLS 端口，因此**不需要**映射 6160。

```bash
docker run -d --name snell-shadowtls \
  --restart unless-stopped \
  -p 8443:8443/tcp \
  -e SNELL_VER=v5 \
  -e SNELL_PORT=6160 \
  -e SNELL_LISTEN_HOST=127.0.0.1 \
  -e SHADOWTLS_ENABLE=1 \
  -e SHADOWTLS_PORT=8443 \
  -e SHADOWTLS_SNI=www.microsoft.com \
  -v ./snell-config:/etc/snell \
  jinqians/snell-server:v5

docker logs snell-shadowtls
```

### 3. 部署 Snell v6

v6 需要额外指定 `SNELL_MODE`，参数含义与选型见 [Snell v6 专属参数](协议介绍#snell-v6-专属参数)。
镜像用 `:v6` 标签，环境变量 `SNELL_VER=v6`，两者必须同时设置。

```bash
docker run -d --name snell-v6 --restart unless-stopped \
  -p 6160:6160/tcp -p 6160:6160/udp \
  -e SNELL_VER=v6 \
  -e SNELL_PORT=6160 \
  -e SNELL_MODE=default \
  -e SNELL_DNS_IP_PREFERENCE=default \
  -v ./snell-config:/etc/snell \
  jinqians/snell-server:v6

docker logs snell-v6
```

Docker Compose 写法：

```yaml
services:
  snell:
    image: jinqians/snell-server:v6
    container_name: snell-v6
    restart: unless-stopped
    ports:
      - "6160:6160/tcp"
      - "6160:6160/udp"
    environment:
      - SNELL_VER=v6
      - SNELL_PORT=6160
      - SNELL_MODE=default              # default / unshaped / unsafe-raw
      - SNELL_DNS_IP_PREFERENCE=default # default / prefer-ipv4 / prefer-ipv6 / ipv4-only / ipv6-only
      # - SNELL_DNS=1.1.1.1,8.8.8.8
    volumes:
      - ./snell-config:/etc/snell
```

几个常用组合（完整对照见 [建议组合](协议介绍#建议组合)）：

```bash
-e SNELL_MODE=default   -e SNELL_DNS_IP_PREFERENCE=default      # 常规使用，不确定时用这个
-e SNELL_MODE=unshaped  -e SNELL_DNS_IP_PREFERENCE=default      # 线路干净，追求吞吐（约 +10%）
-e SNELL_MODE=default   -e SNELL_DNS_IP_PREFERENCE=ipv4-only    # VPS 无 IPv6 出口
-e SNELL_MODE=default   -e SNELL_DNS_IP_PREFERENCE=ipv6-only    # IPv6 Only VPS
```

容器日志会直接输出带 `mode` 的客户端配置，**客户端 mode 必须与服务端一致**：

```text
Snell = snell, 1.2.3.4, 6160, psk = xxx, version = 6, mode = unshaped, reuse = true, tfo = true
```

> ⚠️ **修改 v6 参数时注意**：环境变量只在**首次生成配置文件时**生效。
> 挂载目录里已有 `snell-server.conf` 后，改 `SNELL_MODE` 重启容器不会生效，
> 容器会在日志里提示这一点。想修改有两种方式：
>
> ```bash
> # 方式一：直接改配置文件（保留 PSK，推荐）
> sed -i 's/^mode = .*/mode = unshaped/' ./snell-config/snell-server.conf
> docker restart snell-v6
>
> # 方式二：删除配置文件让容器重新生成（PSK 会变，客户端需同步更新）
> rm ./snell-config/snell-server.conf
> docker restart snell-v6
> ```

### 4. 切换 Snell 版本

需同时修改**镜像标签**和 `SNELL_VER`；删除旧配置文件会重新生成 PSK，保留则沿用原 PSK：

```bash
docker rm -f snell-server
rm -f ./snell-config/snell-server.conf     # 想保留原 PSK 就跳过这一步

docker run -d --name snell-server \
  --restart unless-stopped \
  -p 6160:6160/tcp -p 6160:6160/udp \
  -e SNELL_VER=v6 -e SNELL_PORT=6160 -e SNELL_MODE=default \
  -v ./snell-config:/etc/snell \
  jinqians/snell-server:v6
```

### 5. 本地构建镜像

```bash
./docker/build-docker-images.sh                      # 构建全部通道与版本
USE_BUILDX=1 PUSH=1 ./docker/build-docker-images.sh  # 多架构构建并推送
```

## Docker Compose

**仅 Snell** —— 创建 `compose.yml`：

```yaml
services:
  snell:
    image: jinqians/snell-server:v5
    container_name: snell-server
    restart: unless-stopped
    ports:
      - "6160:6160/tcp"
      - "6160:6160/udp"
    environment:
      - SNELL_VER=v5
      - SNELL_PORT=6160
      # - SNELL_PSK=自定义PSK        # 不填则首次启动随机生成
      # - SNELL_SERVER_IP=1.2.3.4    # 不填则容器自动探测公网 IP
      # - SNELL_NODE_NAME=HK         # 客户端配置里的节点名
    volumes:
      - ./snell-config:/etc/snell
```

**Snell + ShadowTLS**：

```yaml
services:
  snell-shadowtls:
    image: jinqians/snell-server:v5
    container_name: snell-shadowtls
    restart: unless-stopped
    ports:
      - "8443:8443/tcp"
    environment:
      - SNELL_VER=v5
      - SNELL_PORT=6160
      - SNELL_LISTEN_HOST=127.0.0.1
      - SHADOWTLS_ENABLE=1
      - SHADOWTLS_PORT=8443
      - SHADOWTLS_SNI=www.microsoft.com
    volumes:
      - ./snell-config:/etc/snell
```

常用命令：

```bash
docker compose up -d                  # 启动
docker compose logs snell-shadowtls   # 查看客户端配置
docker compose down                   # 停止并删除
```

## 查看客户端配置

容器**首次启动**（新生成配置时）会在日志中打印一份可直接粘贴到 Surge 的配置，无需手动拼接；后续重启不再在日志中打印明文 PSK：

```bash
docker logs snell-server              # docker run 启动
docker compose logs snell-shadowtls   # docker compose 启动
```

输出示例：

```text
==============================================================
  Snell 客户端配置 (Surge 格式)
==============================================================
  服务器          : 1.2.3.4
  端口            : 8443
  PSK             : duBN4HXibFaJejO2LC61/A==
  Snell 版本      : 5
  ShadowTLS       : v3, SNI = www.microsoft.com
  ShadowTLS 密码  : vwiOI52JPMPYhpTA/n/BKQ==
  Snell 后端端口  : 6160 (仅容器内监听)
--------------------------------------------------------------
Snell = snell, 1.2.3.4, 8443, psk = duBN4HXibFaJejO2LC61/A==, version = 5, reuse = true, tfo = true, shadow-tls-password = vwiOI52JPMPYhpTA/n/BKQ==, shadow-tls-sni = www.microsoft.com, shadow-tls-version = 3
--------------------------------------------------------------
```

同一份内容也会写入挂载目录，随时可查：

```bash
cat ./snell-config/client-config.txt      # 客户端配置
cat ./snell-config/snell-server.conf      # 服务端配置
cat ./snell-config/shadowtls-password     # ShadowTLS 密码
```

> - 服务器地址由容器自动探测公网 IP 得到；探测失败会显示为 `服务器IP`，可用 `SNELL_SERVER_IP` 手动指定。
> - 端口按容器内监听端口输出，若宿主机映射了不同端口请自行替换。
> - 首次启动的日志中含 PSK 与 ShadowTLS 密码，请勿公开分享；后续重启的日志不再含明文 PSK。
> - 任何时候都可以用 `docker exec <容器名> cat /etc/snell/client-config.txt` 查看完整客户端配置。

## 环境变量

**Snell 通用**

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `SNELL_VER` | 跟随镜像标签 | Snell 配置模式：`v4` / `v5` / `v6` |
| `SNELL_PORT` | `6160` | Snell 监听端口 |
| `SNELL_PSK` | 自动生成 | Snell PSK |
| `SNELL_LISTEN_HOST` | `0.0.0.0` | 监听地址；搭配 ShadowTLS 时用 `127.0.0.1` |
| `SNELL_IPV6` | `true` | v4 配置项；v6 下会转换为 `dns-ip-preference`（`false` → `ipv4-only`） |
| `SNELL_TFO` | `true` | v4 配置项，v5 / v6 不再写入 |

**仅 Snell v6**

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `SNELL_MODE` | `default` | 加密模式 `default` / `unshaped` / `unsafe-raw`，**客户端必须一致** |
| `SNELL_DNS_IP_PREFERENCE` | 跟随 `SNELL_IPV6` | `default` / `prefer-ipv4` / `prefer-ipv6` / `ipv4-only` / `ipv6-only` |
| `SNELL_DNS` | 未设置 | 自定义 DNS 服务器，多个用逗号分隔 |

**ShadowTLS**

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `SHADOWTLS_ENABLE` | `0` | 设为 `1` 启用 ShadowTLS v3 |
| `SHADOWTLS_PORT` | `8443` | ShadowTLS 对外监听端口 |
| `SHADOWTLS_PASSWORD` | 自动生成 | 生成后保存到 `/etc/snell/shadowtls-password` |
| `SHADOWTLS_SNI` | `www.microsoft.com` | TLS 伪装 SNI |

**客户端配置输出**

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `SNELL_NODE_NAME` | `Snell` | 输出配置中的节点名 |
| `SNELL_SERVER_IP` | 自动探测 | 手动指定服务器地址（IP 或域名） |
| `SNELL_IP_LOOKUP` | `1` | 设为 `0` 关闭公网 IP 自动探测 |
