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
