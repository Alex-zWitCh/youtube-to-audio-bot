# Alpine migration log (branch `alpine-migration`)

> Privacy rule: no secrets, tokens, proxy credentials, private keys or literal
> IPs/hostnames of our machines in pushed content. Host mapping (`a1`, `prod`)
> lives only locally (ssh config, shell history) — never in the repo.
> Local (unpushed) notes may contain real addresses; pushes must not.

Target: `a1` — Alpine LAN VM, x86_64, 463 MB RAM, 7.6 GB disk.
Prod: `prod` — Ubuntu 24.04 VPS, bot + bgutil POT provider.

Rule: every step is committed + pushed only after verification.

## Step 1 — swap 1 GB on a1 ✅ verified 2026-12-09

Commands (as `zwitch` with passwordless sudo):

```sh
sudo dd if=/dev/zero of=/swapfile bs=1M count=1024 status=none
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Persistence check (proves fstab entry works, `swap` service is already in `boot` runlevel):

```sh
sudo swapoff /swapfile && sudo swapon -a && free -m && cat /proc/swaps
```

Result:

```text
Mem:  463 total
Swap: 1024 total, 0 used
/swapfile  file  1048572  0  -2
```

`/etc/fstab` now ends with:

```text
/swapfile none swap sw 0 0
```

## Step 2 — prod bot stopped ✅ verified 2026-12-09

Pre-stop snapshot (`romania`, was `active/running`, PID 63896):

- `bot.db`: 544K, `cookies.txt`: 24K (mtime 2026-12-08 17:59)
- DB counts: `cached_files=402`, `downloads=474`, `audio_ratings=69`
- Backups: `bot.db.pre-alpine-2026-12-09_1035`, `cookies.txt.pre-alpine-2026-12-09_1035`

Stop + verify:

```sh
sudo systemctl stop yt-audio-bot
systemctl is-active yt-audio-bot   # → inactive
```

`bgutil-pot-provider` intentionally left `active` (shared POT backend, reused later).

## Step 3 — base packages on a1 ✅ verified 2026-12-09

```sh
sudo apk update
sudo apk add ffmpeg python3 py3-pip py3-virtualenv py3-pillow nodejs npm \
  sqlite-libs sqlite ca-certificates curl util-linux-misc git
```

Verified versions:

```text
ffmpeg/ffprobe 8.0.1, encoders include libopus + opus
Python 3.12.16, pip 25.1.1
node v24.22.3 (>=22 required by bgutil), npm 11.11.0
ionice present (/bin/ionice; ioprio_set as non-root → EPERM, expected;
bot runs as root via OpenRC and already has a no-nice fallback)
sqlite 3.53.4 (lib + CLI), curl 8.23.0, git 2.52.1
Pillow 11.3.0 (apk, no musl build needed)
```

Disk: `1.6G used / 6.0G free` on `/dev/sda2` — within budget.
`deno`, `playwright`, `chromium`, `docker` intentionally NOT installed.

## Step 5 — bgutil POT server (native, no Docker) on a1 ✅ verified 2026-12-09

Findings first:

- Prod runs bgutil as a **native** systemd service (`node build/main.js --port 4416`,
  git clone in `/opt/bgutil-ytdlp-pot-provider`) — Docker already gone upstream.
- `canvas` is a hard runtime dep: prod's node maps it 140× (`/proc/<pid>/maps`).
  No prebuilt musl binary → must compile via node-gyp.
- `canvas` is NOT imported in `src/*.ts` (used internally by BotGuard flow);
  skipping it is not an option.

Build (as `zwitch`):

```sh
cd /opt && sudo git clone --depth 1 https://github.com/Brainicism/bgutil-ytdlp-pot-provider.git
sudo chown -R zwitch:zwitch /opt/bgutil-ytdlp-pot-provider
sudo apk add build-base pkgconf cairo-dev pango-dev libjpeg-turbo-dev giflib-dev
cd /opt/bgutil-ytdlp-pot-provider/server
npm ci --omit=dev --no-audit --no-fund        # compiles canvas, ~1 min on 1 vCPU
npm install --no-save typescript && ./node_modules/.bin/tsc   # produces build/
rm -rf node_modules/typescript
```

Gotcha (Alpine-specific): `apk del cairo-dev ...` also prunes the runtime `cairo`
(auto-dep orphan). Fix: mark runtime libs explicit BEFORE deleting the toolchain:

```sh
sudo apk add cairo pango giflib libjpeg-turbo   # explicit → survive apk del
sudo apk del build-base pkgconf cairo-dev pango-dev libjpeg-turbo-dev giflib-dev
node -e "require('.../node_modules/canvas')"     # → CANVAS_STILL_OK
```

Verified:

```text
canvas.node present, require('canvas') OK on musl
tsc build OK: build/{main,session_manager,utils,generate_once}.js
server start: "Started POT server (v2.0.2) on [::1]:4416, 127.0.0.1:4416"
E2E (no proxy, no cookies): venv yt-dlp + android client + POT base_url
  → "Rick Astley - Never Gonna Give You Up", duration 213s, 5 formats, audio OK
node RSS ≈ 127 MB (prod: 133 MB), swap use 0
server stopped after test; a1 back to baseline (47 MB used / 399 MB avail)
```

Sizes: `/opt/bgutil-ytdlp-pot-provider` = 189M (prod 190M incl. devDeps;
`canvas/build` intermediates only 6.2M — nothing to prune).
Disk on a1: `2.0G used / 5.6G free`.

## Step 6 — OpenRC services + cron on a1 ✅ verified 2026-12-09

Pushed files (`alpine/`, secret-free; secrets live ONLY in local
`/etc/conf.d/yt-audio-bot`, chmod 600, never in git):

- `alpine/etc-init.d-bgutil-pot-provider` — OpenRC service,
  `need net`, respawn, pidfile-managed (`command_background=yes`)
- `alpine/etc-init.d-yt-audio-bot` — OpenRC service,
  `need net bgutil-pot-provider`
- `alpine/etc-confd-yt-audio-bot.example` — secrets TEMPLATE
  (token/admin/paths/clients/POT/JS-runtime/limits; proxies empty =
  direct egress per decision)
- `alpine/crontabs-root.snippet` — 2 busybox-crond jobs (no user column):
  `.part` purge >15min, leftovers purge >60min, both `*/5`
  (matches prod's `yt-audio-cleanup` semantics; paths → `/var/tmp/...`)

Installed on a1 + verified:

```text
/etc/init.d/{bgutil-pot-provider,yt-audio-bot} → 755, both in `default` runlevel
/etc/crontabs/root → 2 bot lines appended; crond started (was stopped)
restart test: bgutil-pot-provider restart → started → yt-dlp E2E still OK (dur 213)
download/log dirs: /var/tmp/yt-audio-downloads, /var/log/yt-audio-bot (on disk, NOT tmpfs)
POT RSS ≈ 129 MB, swap use 0
```

## Step 4 — bot venv + pip deps on a1 ✅ verified 2026-12-09

```sh
sudo mkdir -p /opt/yt-audio-bot && sudo chown zwitch:zwitch /opt/yt-audio-bot
python3 -m venv --system-site-packages /opt/yt-audio-bot/venv
/opt/yt-audio-bot/venv/bin/pip install -U yt-dlp 'python-telegram-bot[job-queue]' \
  mutagen bgutil-ytdlp-pot-provider yt-dlp-ejs
```

`--system-site-packages` reuses apk `py3-pillow` (Pillow resolves to
`/usr/lib/python3.12/site-packages/PIL`, no musl rebuild).

Verified:

```text
yt-dlp 2026.12.06, ptb 22.8, mutagen 1.48.1, Pillow 11.3.0 (system),
APScheduler 3.11.3, yt-dlp-ejs 0.9.0, bgutil plugin 2.0.2
venv size: 52.1M (prod: 150M — no playwright/browser-cookie3/pip-pinned pillow)
```

Tests (repo `tests/`, run on a1 with venv python): **14/14 OK**.
ffmpeg smoke test with bot flags
(`-ac 1 -ar 16000 -c:a libopus -b:a 12k -application voip -threads 1`):
10s sine → 15.7K `.opus`, ffprobe duration `10.0065s` ✅

Fix found during step 8 (kept here for context): OpenRC auto-sources
`/etc/conf.d/<svc>` but does NOT export to the daemon — the bot died with
`YT_AUDIO_BOT_TOKEN not set`. `alpine/etc-init.d-yt-audio-bot` now has an
explicit `export` block (names only, no secrets).

## Step 7 — data migration (bot.db + cookies) ✅ verified 2026-12-09

`bot.db` (SQLite is portable):

- Prod snapshot `*.pre-alpine-2026-12-09_1035` → local `/tmp/prod-bot.db`
  → `a1:/tmp/staged-bot.db` → `install -m 644 /opt/yt-audio-bot/bot.db`
- Counts match on both ends: `cached_files=402, downloads=474, audio_ratings=69`
- `PRAGMA integrity_check` → `ok` before AND after install

`cookies.txt` (fresh export from Mac, 2026-12-09 — old prod cookies from
08.12 are useless on the new egress IP):

- Filtered file (119 lines): auth cookies present
  (`SAPISID`×5, `__Secure-1PSID`×9, `LOGIN_INFO`, `SID`), 26× `youtube.com`
- Installed as `/opt/yt-audio-bot/cookies.txt`, mode `400`, root-owned
  (bot runs as root under OpenRC, same as prod; yt-dlp rewrites the jar on
  close, so the file must be writable by the service user)
- Local staging copies shredded (`shred -u`) on all hops after install

Verified with cookies + POT, no proxy:

- android client: 5 formats, media OK
- mweb/ios/web/tv: storyboard-only, graceful (bot skips them by design)
- Full download: 11.3 MB mp4 → ffmpeg bot flags → 317 KB opus, 213.05 s ✅

`yt-dlp` version decision (recorded in `alpine/requirements.txt`):

- `2026.12.6` (latest at install time) crashes on the `web` client with an
  internal `new_player_ytcfg` error — with AND without cookies. Prod's
  `2026.08.19` handles the same video gracefully.
- Pinned a1 to `yt-dlp==2026.08.19`: the 5-client matrix on a1 now matches
  prod 1:1 (android OK, rest storyboard-only, no crashes).
- Do not bump without re-running the matrix.

## Step 8 — bot live on a1, real-user E2E ✅ verified 2026-12-09

- `getMe` → `ok:true` (token valid, Telegram reachable directly, no proxy)
- `rc-service yt-audio-bot start` → `started`; `🤖 Bot started!`,
  scheduler + webhook guard jobs up, `Application started`
- Live request from a real user arrived seconds after start (polling works):
  2:46:22 video → extract (2 client rounds retried, then OK) →
  download 346 MB → ffmpeg convert in ~2 min → single part (<36 MB) →
  `Cache saved: parts=1` → `Completed OK` → temp files removed
- Memory during/after: ~87 MB used, swap untouched
- Both services `started`; both in `default` runlevel (autostart on boot);
  swap persists via fstab (`swap` service is in `boot` runlevel)

Cutover note: prod `yt-audio-bot` is `inactive` (step 2), a1 polls with the
same token — Telegram delivers updates to exactly one consumer, and a1 is
already receiving them. The migration is effectively LIVE on a1.

## Step 9 — old prod excluded from autostart; a1 reboot-tested ✅ 2026-12-09

Old prod (`romania`): `systemctl disable yt-audio-bot`
(`enabled → disabled`, wants-symlink removed, service `inactive`).
Pre-alpine backups (`bot.db`/`cookies.txt` `.pre-alpine-2026-12-09_1035`)
left in place on the old host.

Pre-reboot catch on a1: `crond` was running but NOT in any runlevel.
Fixed: `rc-update add crond default`.
`ntpd` intentionally left manual (clock already synced by the hypervisor).

Reboot test result (uptime reset `1:40 → 0 min`, then verified at +1 min):

```text
bgutil-pot-provider: started
yt-audio-bot:        started (DB init, scheduler, Application started, polling)
crond:               started
swap:                /swapfile 1024 MB active (fstab + boot-runlevel swap svc)
getMe → ok:true (YTAudioBook_bot)
post-reboot yt-dlp+POT E2E → dur 213 ✅
mem: 167 MB used / 263 MB avail
```

Both bot services autostart via `default` runlevel; swap via `boot`;
cron via `default`. From here a1 is the sole production host.

## Step 10 — updates + second snapshot ✅ 2026-12-09

Updates on a1:

- `apk`: system fully current (`apk upgrade --simulate` → nothing to do)
- venv periphery updated: `pip, certifi, urllib3, requests, attrs, packaging,
  platformdirs, filelock, distlib, virtualenv, setuptools, pyyaml`
- `httpx` briefly went to 0.29.0 → conflict with `ptb 22.8` (`httpx<0.29`) →
  pinned back to 0.28.1, `pip check` clean
- NOT touched (deliberate): `yt-dlp==2026.8.19` (see Step 7 pin),
  `ptb 22.8`, `mutagen 1.48.1`, `bgutil plugin 2.0.2`, system `Pillow 11.3.0`
- Post-update: `py_compile` OK, both services restarted → `started`

Second snapshot (host: srv5, LXD `VIRTUAL-MACHINE`):

- Existing: `clean-base` (2026/12/09 09:55 UTC, pre-migration pristine Alpine)
- New: `lxc snapshot a1 migrated-bot-live` (2026/12/09 12:25 UTC)
  — fully configured host: swap, apk stack, venv, bgutil build, OpenRC,
  cron, logrotate, data (db + fresh cookies), secrets in conf.d,
  running + reboot-tested services
- Rollback: `lxc restore a1 clean-base` (factory) or
  `lxc restore a1 migrated-bot-live` (this state)

## Step 11 — repo synced to prod (update-check feature) ✅ 2026-12-11

Prod-side changes picked up into `alpine-migration`:

- `bot.py`: daily dependency update check (`check_updates_job` 09:30 +
  startup run-once). Polls PyPI JSON first, GitHub latest-tag fallback
  (direct egress to pypi.org is flaky from the target network).
  Notifies admin on newer `yt-dlp` / `bgutil-ytdlp-pot-provider`.
  New env: `YT_AUDIO_UPDATE_CHECK=1`, `YT_AUDIO_UPDATE_PACKAGES`.
- `alpine/requirements.txt`: `yt-dlp==2026.12.6` (matrix re-run 2026-12-11:
  mweb client returns format 18 and full download verified OK; `web`
  client crashes with upstream `new_player_ytcfg` error but is 4th in
  order `android,mweb,ios,web,tv`, so mweb wins first — do NOT downgrade
  to 2026.8.19 where mweb is storyboard-only and nothing works).
- `alpine/etc-init.d-yt-audio-bot` (+example conf.d, `install.sh`,
  `yt-audio-bot.service`): export/document the two new vars.
- `README.md` / `TECH.md`: env table + queue/update-check docs.

Verified before commit: local `bot.py` md5 == prod `/opt/yt-audio-bot/bot.py`,
prod venv `yt-dlp 2026.12.6`, prod init script carries the new exports,
prod log shows `check_updates_job` scheduled + executed OK, new
`_is_newer`/package helpers sanity-checked, repo suite 14/14 OK.
Literal public IP from the matrix notes scrubbed (push hygiene).

## Step 12 — dependency review 2026-12-13: yt-dlp 2026.12.12 rejected ✅

PyPI check: only `yt-dlp 2026.12.06 → 2026.12.12` matters
(`httpx 0.29.0` blocked by `ptb 22.8` requirement `httpx<0.29`;
`pillow 13` is system-managed via apk, stays 11.3.0).

Tested 2026.12.12 on a1 (no proxy, fresh-enough cookies):

- android: 5 formats, media OK (unchanged)
- mweb/ios/web/tv: storyboard-only (4 formats, no media) — mweb LOST
  its format-18 fallback vs 2026.12.6; web `new_player_ytcfg` crash persists
- Full pipeline via android verified: 11.3M mp4 → 317K opus, 213.05s ✅
- Verdict: 2026.12.12 is WORSE (single working client). ROLLED BACK.
- Cleanup: removed `~t_dlp*` pip leftovers, `--force-reinstall` 2026.12.6,
  re-ran 14/14 tests OK, services restarted → both `started`.

Venv periphery updated: pip, distlib, filelock, idna, jsonpatch/jsonpointer,
jsonschema, MarkupSafe, pyparsing, python-discovery, rpds-py, virtualenv.
`pip check` clean.
