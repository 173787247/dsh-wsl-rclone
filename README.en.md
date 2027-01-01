# dsh-wsl-rclone

> **DSH 0.4.1-alpha.2:** verified against DeepSeek Harness `0.4.1-alpha.2` (`engines.dsh: ^0.4.1-alpha.2`).

> **Languages:** [中文（首页）](./README.md) · **English** (this file)

Read-only rclone listremotes / lsf / about.

| | |
|---|---|
| Version | **0.1.0** |
| Kit | Optional companion to [dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit); not in `install.sh` |

## Install

```sh
dsh plugin --profile web add github:173787247/dsh-wsl-rclone
```

Batch link (optional): `bash dsh-wsl-kit/scripts/link-linux-plugins.sh`

## Tools

| Tool | Role |
|------|------|
| `rclone_status` | rclone on PATH |
| `rclone_listremotes` | list remotes |
| `rclone_lsf` | list remote files |
| `rclone_about` | about/quota |

## Config

`allowedRemotes / timeoutMs`

No copy/sync/delete. Prefer `allowedRemotes`. Never paste rclone.conf secrets.

## Compatibility

| Field | Value |
|-------|-------|
| **Plugin** | `dsh-wsl-rclone` **0.1.1** |
| **Minimum dsh** | ≥ **0.4.1-alpha.2** (web UI one-shot `?token=` on Windows relay `:3081`) |
| **Latest verified** | See [dsh-wsl-kit Compatibility](https://github.com/173787247/dsh-wsl-kit#compatibility-2026-09) (currently **`0.4.1-alpha.2`**) — single source of truth for the suite |
| **Kit set** | optional (not in `install.sh` / `KIT_SET=daily` by default) |

## License

MIT
