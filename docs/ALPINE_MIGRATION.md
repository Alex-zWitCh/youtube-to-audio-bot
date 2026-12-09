# Alpine migration log (branch `alpine-migration`)

Target: `a1` (192.168.8.109) — Alpine 3.23.8, x86_64, 463 MB RAM, 7.6 GB disk.
Prod: `romania` (195.20.19.107) — Ubuntu 24.04, bot + bgutil POT provider.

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
