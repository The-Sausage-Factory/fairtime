# Cloudflare setup

Account: signed up with **GitHub sign-in** (11 Dec 2026). Cloudflare renames its menus often; the
names below are as they were in December 2026.

## 1. R2 storage (11 Dec 2026)

1. **Storage & databases → R2 → Overview**: complete the checkout to add R2. It asks for a payment
   card even on the free tier (10 GB-month storage, free downloads).
2. **Create bucket**: name `fairtime`, location Automatic, default storage class Standard. No
   jurisdiction (EU etc.), because jurisdictional buckets use different endpoints.
3. **R2 → Account Details → API Tokens → Manage → Create Account API token**:
   - Permission **Object Read & Write**, limited to bucket `fairtime`.
   - Copy the **Access Key ID** and **Secret Access Key** at once; the secret is shown only once.
   - The **Token value** shown alongside is for Cloudflare's own API and isn't used.
4. The **Account ID** is the 32-character part of the S3 endpoint
   `https://<account id>.r2.cloudflarestorage.com` (use the **Default** endpoint, not EU).
5. These three values went into GitHub as `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID` and
   `R2_SECRET_ACCESS_KEY` in both fairtime-capture and fairtime-schedules
   ([GitHub setup](github.md#secrets)).

The first workflow runs copied everything archived so far (8–11 Dec). The bucket layout is in
[architecture](../architecture.md#r2-layout).

### Read-only token for the server loader (12 Dec 2026)

The server only reads R2, so it has its own token that can't change the archive
([D-21](../decisions.md#d-21--the-loader-runs-on-the-host-from-a-systemd-timer-12-dec-2026)).

1. **R2 → Account Details → API Tokens → Manage → Create Account API token**, named
   `fairtime-1 loader (read-only)`.
2. Permission **Object Read only**, **Apply to specific buckets only** → `fairtime`. TTL: forever.
3. Copy the **Access Key ID** and **Secret Access Key** (shown once) straight into the stage 3
   command's prompts ([fairtime-server README](https://github.com/The-Sausage-Factory/fairtime-server#stage-3-the-r2-loader-stage3-loadersh-loader)),
   never into a file or chat. The Account ID is the same as above.
4. Stage 3 checks the token: it must list the bucket and must fail to write a test object.

It lives only in `/srv/fairtime/r2-read.env` on the server (root only).

### Backup bucket and its token (12 Dec 2026)

Backups go to their own bucket, because R2 tokens can be limited to buckets but not to folders
([D-22](../decisions.md#d-22--nightly-database-backup-to-its-own-r2-bucket-12-dec-2026)).

1. **R2 → Create bucket**: `fairtime-backups`, location Automatic, Standard, no jurisdiction.
2. **R2 → Account Details → API Tokens → Manage → Create Account API token**, named
   `fairtime-1 backup`: permission **Object Read & Write**, **Apply to specific buckets only** →
   `fairtime-backups` (only). TTL: forever.
3. Copy the **Access Key ID** and **Secret Access Key** (shown once) straight into the stage 4
   prompts ([fairtime-server README](https://github.com/The-Sausage-Factory/fairtime-server#stage-4-nightly-backup-and-alerts-stage4-backupsh-backup)).
4. Stage 4 checks it can write and delete in `fairtime-backups` and can't write to `fairtime`.

It lives only in `/srv/fairtime/r2-backup.env` on the server (root only). The backup job deletes
old copies itself, so no R2 lifecycle rule is needed.

## 2. Domain fairtime.org.uk (12 Dec 2026)

1. **Domain Registration → Register Domains**, searched for `fairtime`; chose `fairtime.org.uk`
   ([D-17](../decisions.md#d-17--domain-fairtimeorguk-via-cloudflare-registrar-12-dec-2026)).
2. Registrant contact: country **United Kingdom** with a UK address. The list of registrant types
   depends on the contact's country; with a non-UK country only "Non-UK" types appear.
3. **Organisation:** Ross's own full name (the field is required for .uk; for an individual the
   registrant is the person, not "Fairtime", which isn't a legal entity).
4. **Registrant type:** UK Individual (representing self).
5. Auto-renew on. WHOIS details are redacted by Cloudflare.

Registered through Cloudflare, so the DNS zone was active straight away (no nameserver change).

## 3. Zero Trust (Cloudflare One) (12 Dec 2026)

1. Open **Zero Trust**. Team name **`fairtime`** (team domain `fairtime.cloudflareaccess.com`),
   **Free** plan.
2. **Login method — One-time PIN:** add it as an identity provider (Integrations → Identity
   providers, or Settings → Authentication → Add new → One-time PIN). Without it, the sign-in page
   only offered "Cloudflare" (Cloudflare account login), which refused Ross because the policy's
   email didn't match.

### Access application

**Zero Trust → Access controls → Applications → Create new application → Self-hosted and private
→ Add public hostname**

| Setting | Value |
|---|---|
| Name | `Fairtime` |
| Public hostname | `app` . `fairtime.org.uk` |
| Policy | `Ross`: Action **Allow**, Include **Emails** = Ross's address. Nothing under Require or Exclude. |
| Authentication | Accept all available identity providers: on (One-time PIN is the only one besides Cloudflare) |
| Apply instant authentication / Cloudflare One Client | off |

Access denies everyone not matched by an Allow policy. The application was created **before**
the tunnel route, so the address was never reachable without sign-in.

### Tunnel

**Networking → Tunnels → Create a tunnel → Cloudflared**

1. Name **`fairtime-1`** → Create Tunnel.
2. From the install command (Docker), copy only the token after `--token`. Don't run the command:
   the server's `stage2-tunnel.sh` runs cloudflared in Docker with that token
   ([Hetzner setup](hetzner.md), [fairtime-server](https://github.com/The-Sausage-Factory/fairtime-server)).
3. Run stage 2 on the server; the tunnel shows **Healthy**; select **Continue**.
4. **Routes → Add route → Published application** (on some screens: the **Public Hostname** tab →
   Add a public hostname): subdomain `app`, domain `fairtime.org.uk`, service
   **`http://web:80`** (or type HTTP, URL `web:80`).
   - Not "Tunnel hostname" or "Private hostname": those need Cloudflare's device client.

Tested end to end on 12 Dec 2026: sign-in by emailed code, then the server's placeholder page.

## Tidy-ups

- The sign-in page shows Cloudflare's generated organisation name `little-resonance-f7c3`.
  It's cosmetic; rename it to Fairtime when the setting is found (likely under Settings or
  Access settings, "organization name" / login page appearance).

## Troubleshooting notes

| Symptom | Cause |
|---|---|
| Only "Cloudflare" offered at sign-in; then Forbidden | No One-time PIN provider yet; Cloudflare login email didn't match the policy |
| Sign-in URL ends `state=otp_expired` | Code too old, or opened in another browser. Request a new code and type it in the same window. |
| Plain "403 Forbidden … nginx" page after sign-in | Sign-in worked; the server's web container couldn't read its page (file permissions). Fixed in stage 2 script. |
