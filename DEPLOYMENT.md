# GROW — Hostinger Deployment Guide (free tier, $0)

## Production today: growcdx.com — deploy by archive until GitHub is reconnected

> **State on 2026-12-29 — read this first.**
> - **Live build:** commit `97d81ce`, deployed by archive (`grow-deploy40.zip`,
>   Hostinger build `01a2c233-…`), verified with `/api/health`, `/api/health/db` and
>   the 200/307 sweep.
> - **A push to `main` still starts no build.** Hostinger's API lists no GitHub
>   connection for the hosting account (`GET /api/hosting/v1/git/installations` is
>   empty for active, pending and suspended), and the connection the September
>   builds used (`019eeac9-…`) answers "Git installation not found". To restore
>   push-to-deploy, reconnect GitHub in hPanel (Websites → growcdx.com → Manage →
>   Advanced → Git, or the website's Node.js deployment settings), select
>   `Oudoo/Grow` / `main`, and **check the dialog still says app type "Other" and
>   entry file `server.js`** before saving, because reconnecting can re-run
>   auto-detection. Until then, deploy by archive (below).
> - **A deploy empties `public_html` of everything that is not a subdomain folder.**
>   The 2026-12-29 deploy deleted the hand-uploaded static mini-site
>   `public_html/theater/` (19 files); `public_html/dawak/` (the `dawak.growcdx.com`
>   subdomain) survived. `theater/` was restored from a copy taken beforehand — its
>   16 images are the CDN's recompressed versions, so re-upload the originals if
>   they matter. **Before every deploy, download anything in `public_html` that is
>   not in this repo, and upload it again afterwards**, or move it into
>   `apps/grow/public/` so the build owns it.

With GitHub connected, pushing to `main` builds and deploys growcdx.com through
Hostinger's GitHub integration. The website's stored Node.js build settings must
stay as below — they are what a git build runs with:

| Setting | Value |
| :-- | :-- |
| Node | 20 |
| App type | **`other`** — not `next` |
| Entry file | **`server.js`** (repo root) — Passenger's pinned startup file |
| Output directory | *(empty)* |
| Build script | `build` (`npm run build`) |
| Package manager | npm |
| Secrets | `.grow.env`, kept **outside** the deploy directory so redeploys preserve it |

> **Why app type `other`, and what broke before.** From 2026-08-24 to 2026-12-29
> every git deploy compiled and then failed with
> `ERROR: Next.js build produced no standalone server or static output`. That line
> comes from Hostinger's post-build check for app type `next`, which expects
> `.next/standalone` or a static export. This app boots through our own root
> `server.js` and produces neither, so the check can never pass. It is not raised by
> `scripts/publish-to-passenger.mjs`, which always exits 0. The stored settings had
> been auto-detected as `next` with output directory `.next` and no entry file;
> archive uploads worked only because they were detected as `other` + `server.js`.
> On 2026-12-29 the stored settings were set to those same values, so git builds
> now take the path the archive builds always took. If a git deploy ever fails with
> that error again, the settings have been re-detected: put them back (hPanel →
> the website's Node.js deployment settings, or `PUT …/nodejs/builds/settings` in
> the Hostinger API). Do not "fix" it with `output: 'standalone'` in
> `next.config.ts` — that replaces `server.js`, which loads `.grow.env`, runs the
> database bootstrap and starts the in-process workers.

**Archive upload.** Same build, same result, and the only working route while the
GitHub link is missing:

```bash
# from the repo root: build a source-only archive (tracked files, ~8MB)
git archive HEAD | tar -x -C /tmp/grow-pkg
rm -rf /tmp/grow-pkg/{Fonts,docs} "/tmp/grow-pkg/apps/grow/User Assets" \
       /tmp/grow-pkg/apps/{engine-web,producer}
( cd /tmp/grow-pkg && zip -rq /tmp/grow-deploy.zip . -x '*.DS_Store' )
```

Then upload it with the Hostinger MCP tool `hosting_deployJsApplication`
(`domain: growcdx.com`, `archivePath: /tmp/grow-deploy.zip`). It installs, runs
`npm run build` server-side, runs our publish step, and restarts Passenger. Watch
with `hosting_listJsDeployments`; ~3 min. Never include `.next`, `node_modules`,
or `src/generated` — the server rebuilds them, and the 50MB cap is real.

> **The host stopped syncing the app root — the build does it.** Hostinger builds in
> `<domain>/hbuilds/source/repository` and copies the output into `public_html`, but
> nothing writes to `<domain>/nodejs`, which is what Passenger actually runs. That
> directory was last written **2026-06-24** by a one-off archive upload, so roughly
> twenty "successful" git deploys never reached the live site. `scripts/publish-to-passenger.mjs`
> runs at the end of every build: it points `nodejs/server.js` at the freshly built
> repo and touches `nodejs/tmp/restart.txt` so Passenger restarts onto it. The
> previous file is preserved once as `nodejs/server.js.pre-publish.bak`.
> The proper long-term fix is to have the Node.js app re-provisioned in hPanel so the
> platform owns that sync again; until then this step is what makes a deploy real.
> `scripts/deploy-doctor.mjs` prints the server-side layout if this needs re-diagnosing.

> **Never delete or rename `server.js`.** The document root's `.htaccess` pins
> `PassengerAppRoot .../nodejs` and `PassengerStartupFile server.js`. The repo had no
> such file, so Passenger kept booting a leftover `server.js` from an old deployment —
> builds published fine while the process serving traffic never changed. That is the
> bug behind "the deploy worked but the site didn't update". `apps/grow/scripts/start.mjs`
> is still the entry for hosts that run `npm start`; `server.js` is the one Passenger uses
> and it serves Next in-process (Passenger owns the socket, so it must not spawn
> `next start`).

> **The production build uses webpack, not Turbopack (`next build --webpack`).** Since late
> 2026 Hostinger's build sandbox refuses loopback TCP connections: a process that listens on
> `127.0.0.1` cannot connect to its own port (`ECONNREFUSED`, measured in a build on
> 2026-12-29). Turbopack runs PostCSS (Tailwind) in a pool of Node helper processes that
> connect back to it over exactly such a socket, so every build died at `globals.css` with
> `TurbopackInternalError … node process exited before we could connect to it`. The same
> commit had built there in September. webpack runs PostCSS in-process and is unaffected.
> `next dev` still uses Turbopack locally. Two things keep the webpack build working:
> the `--webpack` flag in `apps/grow/package.json`, and the **positive**
> `NEXT_RUNTIME === "nodejs"` block around the worker import in
> `apps/grow/src/instrumentation.ts` — with an early `return` instead, webpack follows the
> import into the Edge bundle and fails on `http`/`net`/`tls`. If Hostinger restores loopback
> in the sandbox, dropping the flag goes back to Turbopack with no other change.

> **Never commit `.next`.** Hostinger genuinely runs `next build` on the server — its
> build logs show it emitting all 68 routes. A committed build was checked out and then
> built over, leaving the app serving a mix of two builds: `/portfolio` and `/engine`
> 404'd while the homepage loaded chunks that existed in no build in the repo. Build
> output is ignored in `.gitignore` and must stay that way.

Useful checks: `hosting_listJsDeployments` for status, `hosting_getNodeJSBuildLogsV1`
for build output, `hosting_restartNode_jsApplicationV1` to reboot the process. Note the
`dawak.growcdx.com` subdomain lives at `growcdx.com/public_html/dawak` — deleting the
growcdx.com website in hPanel would take it with it.

---

## The multi-repo split (historical / other apps)

> The layout below describes splitting each app into its own deploy repo. `growcdx.com`
> does **not** use it — it deploys the monorepo root as described above. Kept for the
> Producer and Engine apps, which are still deployed as separate sites.

Hostinger Node.js hosting deploys **one app per website**, from a **repository root**. This
monorepo is your development source of truth; each app also lives in its own **deploy repo**
(the app at the root) so Hostinger auto-detects it. You create one Hostinger Node.js website
per deploy repo.

| App | Deploy repo | Hostinger framework | Database | Cost |
| :-- | :-- | :-- | :-- | :-- |
| GROW Hub | `Oudoo/Grow-Hub` | Next.js (auto) | Hostinger **MySQL** | $0 |
| Growees Producer | `Oudoo/Grow-Producer` | Next.js (auto) | SQLite file (seeded on boot) | $0 |
| Grow Engine — Web | `Oudoo/Grow-Engine-Web` | Next.js (auto) | **Supabase** Postgres + **Upstash** Redis | $0 |
| Grow Engine — Worker | `Oudoo/Grow-Engine-Worker` | **Other** (entry `dist/main.js`) | same Supabase + Upstash | $0 |

> Node version for every site: **20.x** (or 22.x).

---

## 0. One-time: free external services for the Engine

The Engine needs Postgres + Redis, which Hostinger shared Node hosting doesn't provide. Both
have free tiers:

### Supabase (Postgres + pgvector) — free
1. Create a project at **supabase.com** (free plan).
2. In **Project Settings → Database → Connection string → URI**, copy the connection string
   (looks like `postgres://postgres:[PASSWORD]@db.xxxx.supabase.co:5432/postgres`).
   Use the **"Session"/direct** connection (port 5432), not the pooled 6543 one, for migrations.
3. In **SQL Editor**, run once: `create extension if not exists vector;`
   (Supabase supports pgvector — the Engine uses it.)
4. This URL is your `DATABASE_URL`.

### Upstash (Redis) — free
1. Create a database at **upstash.com** (free plan, choose a region near your Hostinger server).
2. Copy the **Redis connection string** (`rediss://default:[PASSWORD]@xxxx.upstash.io:6379`).
3. This is your `REDIS_URL`. (BullMQ requires `maxRetriesPerRequest=null`; the Engine sets that.)

### Generate two secrets (run locally)
```bash
openssl rand -base64 32   # → AUTH_SECRET
openssl rand -hex 32      # → CREDENTIAL_ENCRYPTION_KEY
```

---

## 1. GROW Hub → Hostinger (Next.js + MySQL)

**Repo:** `Oudoo/Grow-Hub`

1. **hPanel → Websites → Add Website → Node.js Apps → Import Git Repository** → pick `Grow-Hub`.
2. Framework auto-detects **Next.js**. Build command `npm run build`, start handled by Hostinger.
3. **Create the database:** the site's **Databases** tab → create a MySQL database + user; note host, db, user, password.
4. **Environment Variables** (Settings → Environment Variables):
   ```
   DATABASE_URL = mysql://USER:PASSWORD@HOST:3306/DBNAME
   ADMIN_PASSWORD = GrowDemo2026         # or set ADMIN_PASSWORD_HASH (preferred)
   AUTH_SECRET = <openssl rand -base64 32>
   GROW_ENGINE_URL = https://<your-engine-web>.hostingersite.com
   GROWEES_PRODUCER_URL = https://<your-producer>.hostingersite.com
   ```
   (Set the two URLs after you deploy those apps in steps 2–3; then redeploy the hub.)
5. **Deploy.** On boot the hub runs `prisma db push` automatically (creates all tables) — no manual migration.
6. Seed the catalog + demo data: in the site's terminal/console, or locally pointed at the same DB:
   `npm run seed && node scripts/demo-seed.mjs`.

Admin login: `/admin/login` → **GrowDemo2026**.

---

## 2. Growees Producer → Hostinger (Next.js + SQLite)

**Repo:** `Oudoo/Grow-Producer`

1. Add Website → Node.js Apps → Import `Grow-Producer`. Framework: **Next.js**.
2. Environment Variables:
   ```
   DATABASE_URL = file:./production.db
   NODE_ENV = production
   ```
3. **Deploy.** On boot `scripts/start.mjs` runs `prisma db push` and **seeds demo data if the DB is empty** — so the site comes up populated.

> Note: the SQLite file lives in the app's `nodejs` directory and is re-seeded after a redeploy.
> For data that must persist across redeploys, point `DATABASE_URL` at a MySQL database instead
> (the schema is portable) — optional, not needed for the demo.

---

## 3. Grow Engine — Web → Hostinger (Next.js + Supabase + Upstash)

**Repo:** `Oudoo/Grow-Engine-Web` (engine web with `core`+`db` vendored in, so it's a standalone Next.js app)

1. Add Website → Node.js Apps → Import `Grow-Engine-Web`. Framework: **Next.js**.
2. Environment Variables:
   ```
   NODE_ENV = production
   APP_URL = https://<your-engine-web>.hostingersite.com
   DATABASE_URL = <Supabase URI from step 0>
   REDIS_URL = <Upstash URI from step 0>
   AUTH_SECRET = <openssl rand -base64 32>           # same value as the worker
   CREDENTIAL_ENCRYPTION_KEY = <openssl rand -hex 32> # same value as the worker
   AI_PRIMARY_PROVIDER = anthropic
   ANTHROPIC_API_KEY =                                # optional — enables AI features
   ```
3. **Migrate + seed the database once** (locally, pointing at Supabase):
   ```bash
   git clone https://github.com/Oudoo/Grow-Engine-Web && cd Grow-Engine-Web
   npm install
   DATABASE_URL="<supabase>" npm run db:migrate --prefix packages/db
   DATABASE_URL="<supabase>" npm run db:seed   --prefix packages/db
   ```
   (Creates the `demo-agency` workspace and demo metrics.)
4. **Deploy.**

Login: workspace `demo-agency` · `admin@demo.growengine.app` / `DemoAdmin2026!`.

---

## 4. Grow Engine — Worker → Hostinger (Other)

**Repo:** `Oudoo/Grow-Engine-Worker`

1. Add Website → Node.js Apps → Import `Grow-Engine-Worker`. Framework: **Other**.
   - **Build command:** `npm run build`
   - **Entry file:** `dist/main.js`
2. Environment Variables: the **same** `DATABASE_URL`, `REDIS_URL`, `AUTH_SECRET`,
   `CREDENTIAL_ENCRYPTION_KEY`, AI keys as the Engine web (step 3).
3. **Deploy.** It connects to Upstash and processes the Engine's background jobs.

> The worker and web must share the same Redis (Upstash) and Postgres (Supabase).

---

## 5. Wire the admin consoles

After the Engine web and Producer are live, set in the **Hub**'s env:
```
GROW_ENGINE_URL = https://<engine-web>.hostingersite.com
GROWEES_PRODUCER_URL = https://<producer>.hostingersite.com
```
…and redeploy the hub. Admin → **Grow Systems** then shows both as Operational and embeds them.

---

## Keeping deploy repos in sync (when you add tools later)

From the monorepo root, re-split and force-push the changed app:
```bash
# Hub
git subtree split --prefix=apps/grow -b deploy/hub
git push https://github.com/Oudoo/Grow-Hub.git deploy/hub:main --force

# Producer
git subtree split --prefix=apps/producer -b deploy/producer
git push https://github.com/Oudoo/Grow-Producer.git deploy/producer:main --force
```
The Engine repos are vendored (core+db copied in); re-run `scripts/stage-engine.sh` (in the repo)
to regenerate them after changing engine packages, then push. Hostinger redeploys on push.

**Total monthly cost: $0** (Hostinger plan + Supabase free + Upstash free).

---

## Email notifications — one-time setup

The project board sends email on @mentions, task assignment, comments on your
tasks, and due-date reminders. **The app runs fine without any of this**:
notifications appear in-app under `/admin/notifications`, and each one is queued
for email. The queue drains automatically the moment SMTP credentials exist —
nothing is lost while it is unconfigured.

Check the current state at `/api/health/mail` (needs an admin session). It
reports whether SMTP is configured, whether the credentials actually work, and
how many messages are sitting in the outbox.

### 1. Create the mailboxes

`growcdx.com` is ours, with **10 mailboxes** on the plan. Hostinger Email is
already wired in DNS — MX to `mx1`/`mx2.hostinger.com`, SPF, three DKIM CNAMEs
and autodiscover — so mail works the moment a mailbox exists. Nothing in DNS
needs touching.

hPanel → **Emails** → `growcdx.com` → **Create email account**, for each of:

| Mailbox | Who | Why this address |
| --- | --- | --- |
| `mahmoud.hassan@growcdx.com` | Mahmoud | already his IAM login |
| `hana.mohamed@growcdx.com` | Hana | already her IAM login |
| `ahmed.alaa@growcdx.com` | Dr. Ahmed Alaa | already his IAM login |
| `danya.mohamed@growcdx.com` | Danya | already her IAM login |
| `shennawy@growcdx.com` | Dr. Shennawy | already his IAM login |
| `seif.mohammed@growcdx.com` | Seif | now his IAM login (renamed 2026-09-02) |
| `basem@growcdx.com` | Basem | now his IAM login (renamed 2026-09-02) |
| `info@growcdx.com` | shared | public contact address |
| `internal@growcdx.com` | the system | SMTP sender, below |

All nine exist as of 2026-09-02. The first five were not optional extras: those
addresses are **already** the login and notification address on their IAM
accounts, so until each mailbox existed every email the system sent them bounced.

Seif and Basem were on personal Gmail addresses and have been **renamed** onto
the company ones by `scripts/seed-staff.mjs` (see `renameAccount()`): the account
row is updated in place, so its id — and therefore every task, message,
membership and notification attached to it — is preserved, and each signs in at
the new address with the password they already had. Anyone else who needs moving
goes the same way: add `renamedFrom` to their entry, or use **IAM Portal → the
account → change the email**. Never change `email` alone in the seed; without
`renamedFrom` that creates a *second* account rather than renaming one.

`internal@growcdx.com` is a separate mailbox from `info@` on purpose: system mail
should not land replies in a mailbox people read, and a leaked SMTP password then
costs a robot account rather than the company's public address.

Keep each password Hostinger gives you; the sender's is the one needed below.

### 2. Add the settings to `.grow.env`

`.grow.env` lives **outside** the deploy directory so redeploys preserve it, and
`server.js` loads it authoritatively.

**It is the only place runtime configuration works.** hPanel → Node.js →
Environment variables looks like the obvious home for these, but that panel is
*build* settings: the API route behind it is `nodejs/builds/settings/env`, and
values set there are not in the app process's environment. Proven on 2026-09-02 —
`CRON_SECRET` was set there, saved (which restarts the process), then an explicit
restart was issued as well, and `/api/notifications/dispatch` still rejected the
matching secret with 401. The panel was put back to empty. Do not spend time
there; if a value must reach the running app, it goes in this file.

**Which file.** Two copies can exist: `/home/u454713534/domains/growcdx.com/.grow.env`
(the domain folder, one level ABOVE `public_html`) and `/home/u454713534/.grow.env`.
Since 2026-09-12 `server.js` reads both — the domain-level one is authoritative,
the home one fills only keys it lacks — and `/api/health` reports `envSource`
plus `envSecondary`/`envSecondaryKeys`. A `.grow.env` created *inside*
`public_html/` or `nodejs/` is never read: those are siblings of the app, not
ancestors. On 2026-09-12 the home copy was verified absent and the domain copy
held only the six original keys, so this block has not been written anywhere
the app looks yet.

In hPanel's File Manager a dotfile is hidden until you enable **Show hidden
files** (Settings, top right). Append:

```
SMTP_HOST=smtp.hostinger.com
SMTP_PORT=465
SMTP_USER=internal@growcdx.com
SMTP_PASS=<the internal@ mailbox password>
MAIL_FROM=GROW <internal@growcdx.com>
APP_URL=https://growcdx.com
CRON_SECRET=<must match the cron job's x-cron-secret header>
```

`CRON_SECRET` is **not** a free choice: a cron job already exists carrying a
value in its command, and the two must be identical or the dispatcher 401s.
Read it from hPanel → Advanced → Cron Jobs. It is deliberately not written into
this file — a repository is not a secret store.

To rotate it (or to generate one from scratch), take a new value from:

```
node -e "console.log(require('crypto').randomBytes(24).toString('base64url'))"
```

and put it in **both** `.grow.env` and the cron command.

Then restart the Node app (hPanel → Website → Node.js → Restart) so the new
values are read.

### 3. The dispatcher cron — already created

Created on 2026-09-02, uid `gInR3iY0TW`, every 15 minutes. Nothing to do unless
you are rebuilding this from scratch, in which case see below.

It carries the shared secret **literally** in the command rather than grepping it
out of `.grow.env` as the older instructions did — the file's path differs per
host (`~/.grow.env` or `~/domains/growcdx.com/.grow.env`) and a grep that misses
yields an empty header, i.e. a cron that 401s silently forever. The cost is that
the secret exists in two places: **rotating `CRON_SECRET` means changing both the
file and the cron command**, or the dispatcher goes quiet.

Running it before SMTP is configured is harmless: `dispatchPendingEmails()`
returns immediately when mail is unconfigured, specifically so queued rows keep
their attempts instead of burning through `MAX_EMAIL_ATTEMPTS` against a mail
server that was never going to answer.

### 3b. Scheduling it from scratch

The dispatcher does two things on each run: sweeps due dates (queueing reminders
for tasks that are due soon or already late) and drains the email outbox.
Without it, mentions and assignments still email — those trigger an immediate
background send — but **due-date reminders never fire**, and any message that
failed its first send is never retried.

hPanel → **Advanced** → **Cron Jobs**, every 15 minutes (`*/15 * * * *`):

```
curl -fsS -H "x-cron-secret: $(grep -m1 '^CRON_SECRET=' /home/u454713534/.grow.env | cut -d= -f2-)" https://growcdx.com/api/notifications/dispatch > /dev/null
```

Adjust the `.grow.env` path if it lives elsewhere — `server.js` logs the path it
loaded at boot (`Loaded persistent secrets from …`).

### Verifying

| Check | What it tells you |
| :-- | :-- |
| `/api/health/mail` | SMTP configured? credentials valid? outbox depth? |
| `/api/health/db` | database reachable, and whether the notification tables exist |
| `/admin/notifications` | your own inbox; warns inline when SMTP is unset |

An admin with `projects:manage` can also trigger a dispatch run from the browser
by opening `/api/notifications/dispatch` — the session is accepted in place of
the cron secret, and the JSON response reports exactly what was swept and sent.

---

## Maya — the meeting agent (Google Meet + Microsoft Teams)

Maya is a participant named "Maya" that joins a call, transcribes it with speaker
names, listens for anything said to her ("Maya, note that…", "Maya, action
item…", "Maya, prepare a proposal for…"), and after the call writes the minutes,
a summary, drafts the documents that were promised, and proposes action items
that a person approves into the project board. The bot itself is
[Vexa](https://github.com/vexa-ai/vexa) (Apache-2.0); the hosted service and a
self-hosted one speak the same API, so the app only needs a URL and a key.

### 0. Who can see the Developer console

`/admin/developer` shows for SUPER_ADMIN accounts whose email is on
`DEVELOPER_EMAILS` in `.grow.env` (comma-separated). Unset, it is the owner's
login only. Its switches (AI on/off, model, Maya, email, workers, scheduler,
banner) act within 15 seconds with no restart.

### 1. Keys — a few lines in `.grow.env`, then restart

The AI provider is Gemini by decision of 2026-09-14 (funded by the Google
Developer Program cloud credit that comes with Google AI Pro); Claude stays
wired as the alternative. Any one key is enough — the routing rule is
Developer-console override → `AI_PRIMARY_PROVIDER` → first key present.

```
GEMINI_API_KEY=AIza…                  # see "Getting the Gemini key" below — PAID tier
AI_PRIMARY_PROVIDER=gemini
GEMINI_MODEL=gemini-2.5-pro           # or gemini-3.8-flash / gemini-2.5-flash (cheaper)
VEXA_API_KEY=…                        # vexa.ai → sign in → API key ($5 free bot credit, ~16 h)
VEXA_WEBHOOK_SECRET=<openssl rand -hex 24>
```

Optional: `ANTHROPIC_API_KEY` + `ANTHROPIC_MODEL` (Claude as fallback or via
the console's model switch), `MAYA_BOT_NAME` (default Maya), `MAYA_LANGUAGE=ar`
or `en` (default: auto-detected per window), `VEXA_API_URL` for a self-hosted
Vexa, `GEMINI_EMBEDDING_MODEL` (default `gemini-embedding-001`, 1536 dims).

`/api/health` reports `geminiKey`, `anthropicKey` and `maya` presence flags once
the process has restarted; the Developer console's "Test Gemini key" makes one
real call and shows the answer.

**Getting the Gemini key — the paid tier, not the free one.** Google's terms
say content sent to *unpaid* Gemini API quota is used to improve its products
and may be read by human reviewers; client meeting transcripts must not go
there. Paid tier content is not used. Steps:

1. In your Google AI Pro account, activate the **Google Developer Program
   Premium** benefit (developers.google.com/program). It carries a monthly
   Google Cloud credit ($10 with AI Pro on the Program page; the AI Pro plan
   page says $40 — check which your account shows).
2. Create a Google Cloud project, attach the billing account the credit lands
   on, and enable the Gemini API for it.
3. In AI Studio (aistudio.google.com) create an API key **on that project** —
   the key is then paid-tier and the credit pays for it.

A one-hour meeting costs about $0.09 on gemini-2.5-pro and $0.02 on
gemini-2.5-flash, so the credit covers far more than the demo phase.

### 2. Register the webhook — once per Vexa account

Polling every 20 s covers everything; the webhook only makes minutes arrive
sooner after the call ends. From the repo root:

```bash
VEXA_API_KEY=… VEXA_WEBHOOK_SECRET=… node scripts/maya-webhook.mjs https://growcdx.com/api/webhooks/vexa
```

Deliveries are HMAC-signed; `/api/webhooks/vexa` rejects anything unsigned,
mis-signed, or older than five minutes.

### 3. Using her

1. Create the meeting under Engine → Meetings (client, title, optional link).
2. On the meeting page: paste the Google Meet link, or a `teams.live.com/meet/…`
   link, or the **Meeting ID + passcode** printed in the Teams invite (the long
   `meetup-join` link does not carry them), then **Invite Maya**.
3. Someone in the call **admits** her when she knocks — the page shows
   "awaiting admission" until then, "in the meeting" after.
4. Talk to her by name. Everything after "Maya" is kept and classified: note,
   action, decision, document, summary.
5. When the call ends (or you click **Dismiss Maya**) the transcript goes through
   the existing analysis, then minutes + summary + document drafts are written,
   and the action items wait for a person to tick them into a project.

Drafts land in the knowledge base (Engine → AOM) tagged `maya`/`draft` and are
never sent anywhere by themselves.

### Cost (one hour-long call ≈ 25k input / 6k output tokens)

| Model | Analysis + minutes | Each drafted document |
| --- | --- | --- |
| gemini-2.5-flash | $0.02 | $0.01 |
| gemini-2.5-pro | $0.09 | $0.03 |
| claude-sonnet-5 | $0.11 | $0.04 |
| claude-opus-5 | $0.28 | $0.10 |

Plus Vexa bot time, $0.30/h on the hosted plan.

### Self-hosting Vexa instead

`make all` on a box with Docker (8 vCPU / 16 GB for a dev build); transcription
runs on a GPU box or Vexa's hosted STT token. The shared Hostinger plan cannot
run it — a Hostinger VPS can. Point `VEXA_API_URL` at it; nothing else changes.

---

## Database remote access

The app reaches MySQL from the web node over **IPv6**, at
`2a02:4780:3f:1234::39`. Grants are per-host, which is why adding IPv4
addresses never helped and a `%` (any-host) grant was the only thing that
worked. As of 2026-08-28 the grants are that IPv6 address plus `2.57.91.212`;
the `%` wildcard has been removed.

**If the console ever fails to log in** and `/api/health/db` reports an
authentication error, the node's address has probably changed. To recover:

1. hPanel → **Databases** → **Remote MySQL** → temporarily add `%`.
2. From a laptop, connect with the repo's gitignored `apps/grow/.env`
   credentials, rewriting the host to `srv1808.hstgr.io`, and run
   `SHOW PROCESSLIST` — the host with ~10 pooled connections is the web node.
3. Grant that address, then remove `%` again.

The marketing site keeps working throughout: public pages fall back to bundled
data on any database error. Only the admin console and the engine/producer
modules go down, which is exactly why a database fault used to be invisible.

---

## Uptime monitoring

**Watch `/api/health/db`, never `/api/health`.** The latter is deliberately
dependency-free: it stayed green through a total login outage on 2026-09-01 while
the database was unreachable. Only `/api/health/db` issues a real query, and it
returns **503** when the database cannot be reached — so any monitor can treat a
non-200 as an incident with no response parsing.

It also reports which host the connection uses:

```json
{"ok":true,"host":"127.0.0.1","adminUsers":7,"ms":4}
```

`host` should read `127.0.0.1`. If it ever reads `srv1808.hstgr.io`, the app has
fallen back to the remote path and is once again exposed to a routing change or a
revoked grant — the exact cause of that outage.

### What is set up on the server

A cron every five minutes:

```
curl -fsS -m 20 -o /dev/null https://growcdx.com/api/health/db || echo "GROW-DB-UNREACHABLE at $(date -u +%F_%H:%M)"
```

Silent while healthy; prints a line when not. Read it in hPanel → Advanced →
Cron Jobs → output.

**This detects but does not alert.** Nobody watches cron output, and there is no
transport on the box to notify with: SMTP is unconfigured until the sender
mailbox above is created, and cron has no `node`, so
`scripts/monitor-health.mjs` — which does know how to alert over Twilio
WhatsApp — cannot be scheduled here. Verified: no node binary
on cron's PATH, nor at /usr/bin, /usr/local/bin, ~/nodevenv, ~/.nvm or
/opt/alt/alt-nodejs*.

### What still needs doing — 2 minutes, and it is the part that matters

An **off-host** monitor, which is strictly better than anything on this server:
it keeps working when the server does not, and it actually pages someone.

1. Create a free account at uptimerobot.com (or Better Stack / Healthchecks.io).
2. Add monitor → **HTTP(s)**.
3. URL: `https://growcdx.com/api/health/db`
4. Interval: 5 minutes.
5. Alert contact: your email, and WhatsApp/SMS if you want it to wake you.

Nothing else is required — the endpoint already returns the right status codes.

Once SMTP is configured (see the email section above), `monitor-health.mjs` can
also be run from anywhere that has Node and will alert over WhatsApp directly.
