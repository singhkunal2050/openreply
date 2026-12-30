# Running this OpenReply

How my own copy of OpenReply is hosted and how to look after it. It answers comment words on
my Instagram reels with a DM. For how the app itself works, see [README.md](README.md) and [docs/setup.md](docs/setup.md).

**This repo is public. Never put keys, passwords or `.env` in it.**

## Where everything is

| What | Where |
| --- | --- |
| Dashboard | https://reply.singhkunal2050.dev (login link by email) |
| Server | `ssh root@reply.singhkunal2050.dev` (needs my Mac's SSH key) |
| Files on the server | `/opt/openreply`: `docker-compose.yml`, `.env` (all secrets), `set-key` |
| Code | This fork, branch **`vps`**. `main` is the original project, unchanged |
| Built images | `ghcr.io/singhkunal2050/openreply`, one per commit, built by GitHub Actions |
| Original project | https://github.com/diwennee/openreply |
| Meta app | https://developers.facebook.com/apps, app "Kunal Reply" |
| Login emails | https://resend.com |
| Domain | Registered at Squarespace, DNS records at Netlify (`reply` A record) |

It runs next to Coolify, but Coolify does not manage it. In Coolify it only shows under
**Servers > localhost > Resources > Unmanaged**.

## How it works

```
Comment on a reel
      |
      v
Meta (app "Kunal Reply") --> openreply-web      dashboard, receives comments
                                  |
                                  v
                             openreply-redis    queue of DMs to send
                                  |
                                  v
                             openreply-worker   matches the word, sends the DM
                                                also checks for missed comments every 5 min

openreply-cron   links a waiting campaign to the next reel
openreply-db     campaigns, DM logs, the Instagram connection
```

## Add a comment word for a reel

1. Dashboard > **Campaigns** > **New Campaign**.
2. Choose the reel:
   - Not posted yet: **next post or reel**. Create it before posting, and only after the previous
     reel is up. Every waiting campaign attaches to the same next reel.
   - Already posted: **a specific post or reel**.
3. Enter the word and the DM text, then **Go Live**.
4. Test it by commenting from another account. My own account never gets a DM.

People who don't follow me get the DM in their Requests folder. YouTube comments are not covered.

## Everyday commands

Run these on the server, after `ssh root@reply.singhkunal2050.dev` and `cd /opt/openreply`.

| To | Run |
| --- | --- |
| See if it is running | `docker compose ps` |
| Watch the DM sender | `docker compose logs -f --since 1h openreply-worker` |
| Restart the app | `docker compose restart openreply-web openreply-worker openreply-cron` |
| Stop all DMs | `docker compose stop` |
| Start again, or apply `.env` changes | `docker compose up -d` |

Health check from anywhere: https://reply.singhkunal2050.dev/api/health

Never run `docker compose down -v`. The `-v` deletes the database.

## Change a key

From the Mac. It asks for the value and keeps it hidden:

```bash
ssh -t root@reply.singhkunal2050.dev /opt/openreply/set-key RESEND_API_KEY
ssh root@reply.singhkunal2050.dev "cd /opt/openreply && docker compose up -d"
```

It accepts `RESEND_API_KEY`, `META_APP_ID`, `FACEBOOK_APP_SECRET` and `META_LOGIN_CONFIG_ID`.

Other settings in `.env`:

| Setting | Meaning |
| --- | --- |
| `ALLOWED_EMAILS` | Who can log in |
| `IMAGE_TAG` | Which version is running (a commit from the `vps` branch) |
| `PUBLIC`, `APP_HOST` | Whether the site is reachable, and at which address |
| `WEBHOOK_VERIFY_TOKEN` | Must match the token in Meta > Configure webhooks |
| `ENCRYPTION_KEY` | Locks the saved Instagram access. If it is lost or changed, connect Instagram again |
| `DB_PASSWORD`, `DATABASE_URL`, `NEXTAUTH_SECRET`, `CRON_SECRET` | Generated once. Leave them alone |

## Back up

**There is no automatic backup.** From the Mac:

```bash
mkdir -p ~/Backups/openreply
ssh root@reply.singhkunal2050.dev "cd /opt/openreply && docker compose exec -T openreply-db pg_dump -U openreply openreply" \
  | gzip > ~/Backups/openreply/$(date +%F).sql.gz
```

Keep a copy of `.env` in a password manager too. A backup without its `ENCRYPTION_KEY` still has
the campaigns, but not the Instagram connection.

To restore (this replaces the current data):

```bash
# on the Mac
scp ~/Backups/openreply/DATE.sql.gz root@reply.singhkunal2050.dev:/opt/openreply/restore.sql.gz

# on the server, in /opt/openreply
docker compose stop openreply-web openreply-worker openreply-cron
docker compose exec -T openreply-db dropdb -U openreply openreply
docker compose exec -T openreply-db createdb -U openreply openreply
gunzip -c restore.sql.gz | docker compose exec -T openreply-db psql -q -U openreply openreply
docker compose up -d && rm restore.sql.gz
```

## Update to a new version

**Never build on the server.** It has little memory and runs other live apps. GitHub builds the image.

1. Back up first (above).
2. Bring in the original project's changes and push. The push starts the build:

   ```bash
   cd ~/Dev/code/openreply
   git checkout vps && git pull
   git fetch upstream && git merge upstream/main
   npm ci && npm test
   git push
   gh run watch -R singhkunal2050/openreply
   ```

3. When the build is green, switch the server to it:

   ```bash
   SHA=$(git rev-parse HEAD)
   ssh root@reply.singhkunal2050.dev "cd /opt/openreply && sed -i 's|^IMAGE_TAG=.*|IMAGE_TAG=$SHA|' .env && docker compose pull && docker compose up -d"
   ```

4. Open the health check, then test one comment.

To go back, do step 3 with the previous commit. If the update changed the database, restore the backup too.

If `deploy/docker-compose.vps.yml` changed, copy it over before step 3:
`scp deploy/docker-compose.vps.yml root@reply.singhkunal2050.dev:/opt/openreply/docker-compose.yml`

Commits with `[skip ci]` in the message are not built, so they can't be used as `IMAGE_TAG`.

## When something breaks

| Problem | Check |
| --- | --- |
| No DM after a comment | **DM Logs** in the dashboard. Is the campaign Active and on the right reel? Was the comment from another account? Is it in Requests? |
| Nothing arrives for any reel | Meta app is **Published**, and **Configure webhooks** has `comments` and `messages` on |
| "Webhook signature verification failed" in Diagnostics | `FACEBOOK_APP_SECRET` is wrong. Copy it again from Meta > App settings > Basic |
| Instagram disconnected | Dashboard > **Settings** > **Connect Instagram** |
| No login email | Check Resend's logs, then `RESEND_API_KEY` and `ALLOWED_EMAILS` |
| Site is down | `docker compose ps`, then `docker compose logs --tail 100 openreply-web` |

Instagram's own limits: one DM per comment, sent within 7 days of it.

## What differs from the original project

- `.github/workflows/vps-image.yml`: builds the image on every push to `vps`
- `deploy/docker-compose.vps.yml`: the server's compose file, with memory limits and no open ports
- `deploy/set-key`: the key helper
- `Dockerfile` on Node 22, and security updates in `package-lock.json`
- This file
