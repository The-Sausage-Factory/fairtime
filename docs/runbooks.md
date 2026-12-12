# Runbooks

Routine jobs, step by step. Commands run in Terminal on a Mac unless stated.

## Log in to the server

```bash
ssh fairtime@46.224.29.186
```

`fairtime` has sudo without a password. Services live in `/srv/fairtime`:

```bash
cd /srv/fairtime
sudo docker compose ps              # what's running
sudo docker compose logs -f tunnel  # follow a service's log (db, web, tunnel)
sudo docker compose restart web
```

## Add a new computer

1. On the new Mac: `ls ~/.ssh/id_ed25519.pub || ssh-keygen -t ed25519 -C "ross-<machine>"`
2. `pbcopy < ~/.ssh/id_ed25519.pub`, then github.com → Settings → SSH and GPG keys → New SSH key.
3. From a computer that can already log in:
   ```bash
   ssh fairtime@46.224.29.186 'ssh-import-id-gh The-Sausage-Factory && sudo ssh-import-id-gh The-Sausage-Factory'
   ```
   Or from the Hetzner web console as root: `ssh-import-id-gh The-Sausage-Factory` and
   `sudo -u fairtime ssh-import-id-gh The-Sausage-Factory`.
4. Test from the new Mac: `ssh fairtime@46.224.29.186`.

To remove a computer, delete its key on GitHub and its line from
`~/.ssh/authorized_keys` for both `fairtime` and `root` on the server.

## Locked out of SSH

1. Hetzner Cloud → `fairtime-1` → **Console** (`>_`). Log in as root with the root password
   (Rescue → Reset root password if forgotten).
2. `fail2ban-client unban --all` if repeated failures blocked you.
3. `ssh-import-id-gh The-Sausage-Factory` to reload your keys (the console types `;` for `:`).

## Re-run or rebuild the server

Both stages are safe to re-run on the existing server. To rebuild from nothing: create a new
server (see [Hetzner setup](setup/hetzner.md)) with your SSH key, then run stage 1 and stage 2
from the [fairtime-server](https://github.com/The-Sausage-Factory/fairtime-server) README. Once the
loader exists, the database reloads from R2; until then it holds nothing that isn't in R2.

## Rotate the tunnel token

1. Cloudflare → Networking → Tunnels → `fairtime-1` → refresh or rotate the token, and copy it.
2. Re-run stage 2 with the new token (the `read -rs` command in the fairtime-server README).
   Without a new token, stage 2 keeps the saved one.

## Rotate the R2 token

1. Cloudflare → R2 → API Tokens: create a new Object Read & Write token for bucket `fairtime`.
2. Update `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY` in **both** fairtime-capture and
   fairtime-schedules (Settings → Secrets and variables → Actions).
3. Run Archive EPG by hand and check its **Copy to R2** step says "… copied, … already there".
4. Delete the old token.

## Renew the CAPTURE_TOKEN

Daily status reads capture's releases with `CAPTURE_TOKEN`, a fine-grained GitHub token. When it
expires the job fails.
1. github.com → Settings → Developer settings → Fine-grained tokens → regenerate (read-only
   *Contents*, repository fairtime-capture only).
2. Update the `CAPTURE_TOKEN` secret in fairtime-schedules.

## Check R2 has everything

Each workflow's **Copy to R2** step prints `R2 fairtime/<prefix>: N copied, M already there` in its
log and summary. A run where everything says "already there" means R2 and Releases match.

## Run a workflow by hand

GitHub → repo → **Actions** → choose the workflow → **Run workflow**. Archive EPG triggers Episode
guide automatically when it succeeds.

## Give someone else access to the app

Cloudflare → Zero Trust → Access controls → Applications → Fairtime → policy `Ross` → add their
email under Include → Emails (or make a second policy). They sign in with an emailed code.
