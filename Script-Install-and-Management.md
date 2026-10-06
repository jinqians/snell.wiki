> Moved here from the [README](https://github.com/jinqians/snell.sh#readme) ｜ [Wiki home](Home) ｜ [中文](项目介绍)

## a. Auto-detect the system (easiest)

```bash
sh -c "$(curl -fsSL https://install.jinqians.com)"
```

## b. All-in-one menu (recommended on Debian / Ubuntu)

```bash
bash <(curl -fsSL https://menu.jinqians.com)
```

After installation, type `menu` to reopen it:

```
=== Install ===              === Uninstall ===        === System ===
1. Snell                     5. Remove Snell          8.  Update script
2. SS-2022                   6. Remove SS-2022        9.  Traffic mgmt (→ PSM)
3. VLESS Reality             7. Remove ShadowTLS      10. Mainland-China blocking
4. ShadowTLS
```

> Options 3 (VLESS Reality) and 9 (traffic management) are handled by PSM; selecting them
> guides you through installing PSM.

## c. Per-distro scripts

| System | Command |
|--------|---------|
| Debian / Ubuntu | `bash <(curl -fsSL https://snell.jinqians.com)` |
| CentOS / RHEL / Rocky / AlmaLinux | `bash <(curl -fsSL https://snell.jinqians.com)` (the same script as Debian; the old `snell-centos.jinqians.com` still works) |
| Alpine (local Docker build) | `sh -c "$(curl -fsSL https://snell-docker.jinqians.com)"` |
| Alpine 3.18 and older (native install) | `sh -c "$(curl -fsSL https://snell-alpine.jinqians.com)"` |

## Alpine version limits

The official Snell binaries need glibc, while Alpine ships musl, so a compatibility layer
([sgerrand/alpine-pkg-glibc](https://github.com/sgerrand/alpine-pkg-glibc)) is required.
That approach **stopped working on Alpine 3.19**, therefore:

| Alpine version | Native install (`snell-alpine.jinqians.com`) | Docker |
|----------------|-----------------------------------------------|--------|
| ≤ 3.18 | ✅ works | ✅ works |
| ≥ 3.19 | ❌ the script refuses and exits | ✅ works (recommended) |

When `install.jinqians.com` detects Alpine it **automatically uses the Docker path**
(`snell-docker.jinqians.com`), so Alpine 3.19+ still works — Snell just runs in a
container instead of directly on the host. If you need a host-level install on Alpine,
you have to stay on 3.18.

## Enabling Docker on Alpine

If you install Docker on Alpine yourself and use `docker run` / `docker compose` directly,
**the docker service must be in the `default` runlevel**:

```sh
apk add docker docker-cli-compose
rc-update add docker default    # not boot
rc-service docker start
```

Alpine's docker service declares `need net`, and on cloud Alpine images the networking service
lives in the `default` runlevel. With docker in the `boot` runlevel that dependency is not met,
so **dockerd does not come back after a reboot** — every container is offline, clients can't
connect, and `docker compose ps` reports `Cannot connect to the Docker daemon`.
To fix a machine that was set up this way (containers with `restart: unless-stopped` come back on their own):

```sh
rc-update del docker boot
rc-update add docker default
rc-service docker start
```

The `snell-docker.jinqians.com` script (v1.4+) applies this fix automatically.

## Snell script menu

Snell script menu:

```
1.  Install Snell      7.  Multi-user
2.  Uninstall Snell    8.  Version management (update / add channel / switch channel)
3.  Show config        9.  Update script
4.  Restart service    10. Service status
5.  ShadowTLS          11. v5/v6 egress control
6.  BBR                12. Rule-based routing (sing-box)
0.  Exit
```

Pick **3. Show config** after installing and the script prints a Surge config with a
country tag, ready to copy:

```text
=== Config ===
Installed channels: v4 v5 v6

Main user:
port: 57891
version: Snell v5
HK = snell, 1.2.3.4, 57891, psk = xxxxxxxxxxxx, version = 4, reuse = true, tfo = true
HK = snell, 1.2.3.4, 57891, psk = xxxxxxxxxxxx, version = 5, reuse = true, tfo = true

User (port 7000):
version: Snell v6
HK = snell, 1.2.3.4, 7000, psk = yyyyyyyyyyyy, version = 6, mode = default, reuse = true, tfo = true
```

## Running v4, v5 and v6 side by side

The Debian / Ubuntu script keeps **one binary per channel**, and each systemd unit
points at its own version, so ports never interfere with each other:

```
/usr/local/bin/snell-server-v4    # v4 channel
/usr/local/bin/snell-server-v5    # v5 channel
/usr/local/bin/snell-server-v6    # v6 channel
/usr/local/bin/snell-server       # symlink to whatever the main user runs
```

Each user config records its channel on the first line:

```ini
#version-choice = v6
[snell-server]
listen = ::0:7000
psk = ...
mode = default
```

**Pick a version for a new port**: `7. Multi-user` → `2. Add user`. After entering the
port you choose v4 / v5 / v6; a channel that is not installed yet is downloaded on the
spot, and no other port is touched.

**Change an existing port's version**: `7. Multi-user` → `4. Modify user` →
`4. Change Snell version`. Config keys are converted automatically (`ipv6` for v4/v5,
`mode` + `dns-ip-preference` for v6), and a failed switch rolls back by itself.

**Main menu `8. Version management`** offers three actions:

| Action | Notes |
|--------|-------|
| Update installed channels | Compares each channel against upstream, restarts only the services on that channel |
| Install another channel | Downloads the binary only; no existing user is modified |
| Switch a user's channel | Includes the main user; same as "Change Snell version" in the multi-user menu |

> **Upgrading an existing install**: just run the new script. It migrates the single
> `snell-server` binary into the per-channel layout and stamps every config with its
> version, without interrupting the running services. The migration is idempotent.

> **Update the client too**: v4 uses `version = 4`, v5 accepts `4` or `5`, and v6 needs
> `version = 6` plus a `mode` matching the server.

Alpine / CentOS scripts and the Docker path do not support side-by-side versions on one
host — for containers, run one container per version instead.
