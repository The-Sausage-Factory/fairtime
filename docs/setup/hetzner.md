# Hetzner setup

## Account and server (12 Dec 2026)

1. Signed up at hetzner.com/cloud; project **`fairtime`**.
2. **Create a server:**

| Setting | Chosen | Note |
|---|---|---|
| Location | Nuremberg (nbg1) | |
| Image | Ubuntu 26.04 LTS | |
| Type | **Regular Performance → CPX12**: 1 vCPU AMD, 2 GB, 40 GB, 20 TB traffic, €13.79/month incl. 20% VAT | Cost-Optimized (CX23, CAX11) showed "Temporarily not available". CPX02 (1 GB, €7.19) too small. See [D-15](../decisions.md#d-15--server-hetzner-cpx12-12-dec-2026). |
| Networking | IPv4 and IPv6 | Address **46.224.29.186** |
| SSH key | (missed at creation) | Hetzner then emails a root password, and asks for a new one at first login |
| Volumes, Firewalls, Backups, Placement groups, Labels, Cloud config | none | The server runs its own firewall; database backups go to R2 |
| Name | `fairtime-1` (shows as `ubuntu-2gb-nbg1-1` as the machine's own hostname) | |

## Getting SSH keys onto the server

Because the key was missed at creation, it was added afterwards. Two ways that work:

- **With the root password over SSH:** `ssh-copy-id -i ~/.ssh/id_ed25519.pub root@46.224.29.186`
  (only while password logins are still allowed, i.e. before stage 1 finishes).
- **From the Hetzner web console** (server → `>_` Console), logged in as root with its password:
  `ssh-import-id-gh The-Sausage-Factory` fetches every key on the GitHub account.
  - The web console types `;` for `:` (keyboard layout), so use `ssh-import-id-gh`, not `gh:`.
  - Repeated failed SSH logins get blocked by fail2ban; `fail2ban-client unban --all` clears it.

Keys in place: MacBook Air (`ross-macbook`) and Mac Studio.

## Building the server

Done with the scripts in
[fairtime-server](https://github.com/The-Sausage-Factory/fairtime-server), run from a Mac:

| Stage | Script | Run as | Sets up |
|---|---|---|---|
| 1 | `bootstrap.sh` | `ssh root@46.224.29.186 'bash -s' < bootstrap.sh` | Updates, swap, admin user `fairtime`, keys-only SSH, firewall (SSH only), fail2ban, Docker, PostgreSQL 17 |
| 2 | `stage2-tunnel.sh` | see below | Cloudflare tunnel, placeholder web page, kernel update and restart |
| 3 | `stage3-loader.sh` + `loader/` | see the fairtime-server README | R2 read-only token, the loader in `/opt/fairtime-loader`, its systemd timer, a first full load |
| 4 | `stage4-backup.sh` + `backup/` | see the fairtime-server README | Backup-bucket token, Healthchecks ping URLs, nightly backup timer, a first backup |

Stage 2, from zsh, so the tunnel token never lands in a file or shell history:

```bash
read -rs "T?Tunnel token: " && echo
ssh fairtime@46.224.29.186 "sudo TUNNEL_TOKEN='$T' bash -s" < stage2-tunnel.sh; unset T
```

What went wrong on the way, now fixed in the scripts:
- **Stage 1 stopped after starting Postgres.** A script fed in with `bash -s` arrives on stdin, and
  `docker compose exec` read the rest of it. Commands that read stdin now get `</dev/null`.
- **Stage 1's safeguard:** it stops before turning off password logins if root has no SSH key,
  so it can't lock you out.
- **Ubuntu's rclone (1.60) failed against R2** (stage 4, 12 Dec): uploads got "501 Not
  Implemented" once and only succeeded on retry, and `rclone rcat` always failed, which made the
  stages' write checks wrong (a working token looked read-only). Stage 3 now installs rclone's own
  latest release from GitHub, checked against its SHA256SUMS, and the write checks upload a file.
- **Stage 2's page gave 403.** The `umask 077` used for the token file carried on to the web page.
  The token is now written in a subshell and the page made readable.

After both stages: `ssh fairtime@46.224.29.186` (no password), and https://app.fairtime.org.uk
shows the placeholder page after sign-in.

After stage 3: `systemctl list-timers fairtime-loader` shows the next runs (07:25 and 19:00 UTC),
and `/srv/fairtime/r2-read.env` holds the read-only R2 token (root only).
