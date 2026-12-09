# Certimate for TerraMaster TOS 7

## Overview

Certimate is a self-hosted SSL certificate manager. It requests certificates through ACME providers such as Let's Encrypt, deploys them to servers, CDNs and cloud services with visual workflows, and renews them automatically before they expire.

Certimate 是一款自托管的 SSL 证书管理工具。它通过 Let's Encrypt 等 ACME 服务申请证书，用可视化工作流把证书部署到服务器、CDN 和各类云服务，并在到期前自动续期。

This repository holds the TOS 7 App Center package (Docker application) of [Certimate](https://github.com/certimate-go/certimate): App ID `yyy-certimate`, package version 0.4.39, for x86_64 and aarch64.

## Features

- Request certificates from ACME certificate authorities such as Let's Encrypt, using DNS validation through many DNS providers
- Deploy certificates automatically to servers, CDNs, load balancers and other cloud services
- Visual workflows that chain request, deployment and notification steps
- Automatic renewal before expiry
- Notifications by e-mail, webhook and chat tools

## Installation

1. Requirements: TOS 7.0 or later on an x86_64 or aarch64 TNAS. Docker Engine is required; the App Center installs it automatically as a dependency.
2. Install **Certimate** from the TOS App Center.
3. Initial configuration: Sign in with the default administrator (admin@certimate.fun / 1234567890) and change the e-mail address and password under Settings. Then add the credentials of your DNS provider and create the first workflow.

用默认管理员（admin@certimate.fun / 1234567890）登录，并在设置里修改邮箱和密码。然后添加 DNS 服务商的授权信息，创建第一个工作流。

## Usage

1. Access URL: `http://<your-nas-ip>:18090` (the App Center icon opens it in a new browser tab).
2. Default credentials: administrator `admin@certimate.fun`, password `1234567890`. Change both right after the first login.
3. Key settings: see [Configuration](#configuration).

## Permissions

| Permission | Rationale |
|---|---|
| Network: port 18090/tcp | Serves the web UI to browsers on the local network |
| File system: `/Volume1/DockerAppData/yyy-certimate/data` | database with certificates, workflows and credentials (mounted at `/app/pb_data` in the container) |
| User: `yyy-certimate` (system user) | Isolated service execution; inside the container the app runs as the non-root UID:GID `1000:1000`, with no privileged mode, no host network and no added capabilities |
| Shared Folder: None | Docker application: no TNAS shared folder is created or mounted; all data stays in its own data folder |

## Configuration

| Setting | Value | Notes |
|---|---|---|
| Time zone | `TZ=${TZ:-Asia/Shanghai}` | Uses the TZ value when the environment provides one, otherwise Asia/Shanghai |
| Web port | `18090` | Fixed by the package; the App Center icon opens it in a new browser tab |
| Data location | `/Volume1/DockerAppData/yyy-certimate/` | Kept when the app is uninstalled, unless "delete data" is selected |
| Container image | `certimate/certimate:v0.4.39` | Official upstream image on Docker Hub, pinned tag |

## Ports

| Port | Protocol | Purpose |
|---|---|---|
| 18090 | TCP | Web UI (HTTP) |

## Runtime files

Everything the application writes on the NAS stays inside its own data folder. The table lists every file and directory it creates there.

| Path (relative to `/Volume1/DockerAppData/yyy-certimate/` unless noted) | Purpose | Format | Created When | Growth Bound / Rotation | Lifecycle |
|---|---|---|---|---|---|
| `data/data.db (plus -wal and -shm files)` | Accounts, workflows, provider credentials, issued certificates and their private keys | SQLite database | On first start | Grows with the number of certificates and workflow runs; usually below 100 MB | Persistent — contains secrets, back it up and keep it private |
| `data/auxiliary.db (plus -wal and -shm files)` | Request and workflow run logs | SQLite database | On first start | Old log entries are removed by the application | Persistent, self-pruning |
| `data/.notify/` | Working directory the application creates at start | Directory | On first start | Empty in normal operation | Regenerable |
| `data/storage/, data/backups/` | Uploaded files and database backups, if these functions are used | Files and ZIP archives | On demand | Only what you upload or back up | Persistent |

Files written inside the container outside these mounts (for example under its own `/tmp`) are discarded when the container is removed. Nothing is written to the NAS outside `/Volume1/DockerAppData/yyy-certimate/`.

## Package and verification

```
package/x86_64/     the four files of the x86_64 package
package/aarch64/    the four files of the aarch64 package
```

Each package is a `.tar.gz` with exactly four files: `config.ini`, `yyy-certimate.lang`, `yyy-certimate.svg`, `docker-compose.yml`.
The archives are attached to the [Releases](https://github.com/yxh-123666/tos7-certimate/releases). Before a release, both are checked with the official TOSAppSelfTestingTool and installed the way the App Center does it (pull, down, create, start) on x86_64 and on aarch64 (aarch64 through QEMU emulation): the container must report healthy, the web UI must load in a browser over plain HTTP, and the app must keep its data across a restart and a reinstall.

## Support

- Issue tracker for this package (installation, start-up, ports, data folders): https://github.com/yxh-123666/tos7-certimate/issues
- Documentation of Certimate: https://github.com/certimate-go/certimate
- Upstream project: https://github.com/certimate-go/certimate

## Changelog

### v0.4.39 (2026-12-09)

- Initial release for TOS 7: Certimate 0.4.39, x86_64 and aarch64.

## License

The packaging files in this repository are released under the MIT license (see `LICENSE`). Certimate itself is pulled from the upstream container image and stays under its own license, MIT; the full text is in `UPSTREAM-LICENSE`. This package is not affiliated with or endorsed by the upstream project. Names and logos belong to their owners; the icon is original artwork made for this package.
