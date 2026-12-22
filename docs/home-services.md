# 🏠 Home services: what runs where

> The map of everything self-hosted at home, across both machines.
> **Back after a few months? Start at [Coming back](#coming-back-after-a-few-months).**
>
> **Updated:** 2026-12-17. NAS facts were read from Container Manager on 2026-12-16.
> Mac mini facts come from [deployment.md](deployment.md) and were not re-checked.
> No secrets in this file. `_fill in_` marks something nobody has written down yet.

## The two machines

| | Mac mini | Synology NAS |
|---|---|---|
| **Runs** | Public web apps + their shared Postgres | Home Assistant, Immich, [Synology's own apps](#synology-packages) |
| **Admin page** | Coolify: https://ccc.zebraproject.org | DSM: _fill in_ · Portainer: _fill in_ (usually `https://<nas-ip>:9443`) |
| **LAN address** | `192.168.50.139` (DHCP, Wi-Fi) | _fill in_ |
| **Location / power** | Basement, on a UPS (since 2026-12-22) | _fill in_ |
| **Docker runs in** | A Colima VM, managed by Coolify | Container Manager 24.0.2-1606, plus Portainer |
| **How updates happen** | Push to `main`, Coolify deploys | By hand. Nothing updates itself. |
| **Full details** | [deployment.md](deployment.md), [hardening.md](hardening.md) | This page |

## Services

Status legend: 🟢 fine · 🟡 needs attention · ⛔ don't touch without a plan

| Service | What it is | Machine | Open it | State (2026-12-17) |
|---|---|---|---|---|
| **Home Assistant** | Smart home, air monitoring → [project](../projects/home-monitoring/readme.md) | NAS | _fill in_ (default port 8123) | 🟢 On 2026.12.2. Two small repairs left, see [todo](../projects/home-monitoring/todo.md). [How to update](#update-home-assistant). |
| **Immich** | Photo library (server + machine learning) | NAS | _fill in_ (default port 2283) | ⛔ On a September 2024 build. [Read this first](#immich-do-not-re-pull). |
| redis + Postgres (`pgvecto-rs`) | Almost certainly Immich's cache and database | NAS | none | ⛔ Leave alone, same reason |
| **Portainer** | Container admin page | NAS | _fill in_ | 🟡 Update available, not urgent |
| **The Rose Light** | News site + worker | Mac mini | https://theroselight.org | See [deployment.md](deployment.md) |
| **cookthebooks** | Recipe site + API | Mac mini | https://cookthebooks.app | See [deployment.md](deployment.md) |
| **Tennis Workout** | Workout builder | Mac mini | https://tennis.zebraproject.org | See [deployment.md](deployment.md) |
| **Homepage** | Personal site | Mac mini | https://home.zebraproject.org | See [deployment.md](deployment.md) |

## Coming back after a few months

1. **NAS:** open Container Manager → **Container**. Everything should be running.
2. **Home Assistant:** check the version in **Settings → About**, and look at **Settings → System → Repairs**.
3. **Security notices:** skim https://alerts.home-assistant.io for anything urgent.
4. **Update Home Assistant** with the steps below.
5. **Don't** update Immich, redis or `pgvecto-rs` along the way.
   Package Center updates are fine, but read [this](#synology-packages) first.
6. **Mac mini:** open Coolify. If an app isn't healthy, go to [deployment.md](deployment.md).
   If everything on it is down after a power loss, go to [Host gotchas](deployment.md#host-gotchas--failure-modes).
7. **Write it down:** add a line to [home-monitoring notes](../projects/home-monitoring/notes.md), and fix the table and date above.

## Update Home Assistant

| Fact | Value |
|---|---|
| Container name | `homeassistant` |
| Image | `ghcr.io/home-assistant/home-assistant:stable` |
| Config on the NAS | `/volume1/docker/homeassistant/config` (mapped to `/config`, so it survives updates) |
| Auto-restart | Yes |
| Container Manager project | None. It's a standalone container, so update it in Portainer. |

⚠️ **Container Manager won't tell you an update exists.** It shows no "Update available"
for any `ghcr.io` image here, even ones that are years old. Trust **Settings → About** instead.

1. **Back up.** Home Assistant → **Settings → System → Backups** → create one. Download it and the emergency kit to another computer.
2. **Note the current version** from **Settings → About**. You need it to roll back.
3. **Read "Backward-incompatible changes"** in the release notes for each month you skipped: https://www.home-assistant.io/blog/categories/release-notes/
4. **Portainer → Containers → `homeassistant` → Recreate.** Turn on **Re-pull image**, then confirm. Without that switch you get the same old version back.
5. **Wait.** The image is over 2 GB, and the first start can take several extra minutes while the database upgrades. Don't restart it. Progress is in the container's **Log** tab.
6. **Check.** Look at the version in **Settings → About**, then **Repairs**, then **Settings → System → Logs**.

**Roll back:** in Portainer, open the container → **Duplicate/Edit**, change the image tag from
`stable` to the old version (like `2026.6.3`), and deploy. Then restore the backup from step 1.
The order matters: restoring a backup doesn't change the version.

**"invalid tar header" error:** Docker is too old. Home Assistant images need Docker 23+. This NAS
has 24.0.2, so it's fine today.

## Immich: do not re-pull

Immich is on the `release` tag, built 2024-09-12. Re-pulling jumps straight to the newest version.
**Immich v3 dropped support for `pgvecto.rs`, the database extension this install uses**
(`tensorchord/pgvecto-rs:pg16-v0.2.0`), so it would stop working.

Updating it is its own job:

1. Back up the database **and** the photo folder.
2. Move to a pre-v3 version that supports both extensions, and migrate to VectorChord.
3. Only then go to v3.

Immich's guide assumes Postgres 14. This install is on **16**, so adjust the image tags.

- Upgrade guide: https://docs.immich.app/install/upgrading
- What v3 changed: https://immich.app/blog/v3-migration

Leave redis alone until then too, even though Container Manager offers an update for it.

## Synology packages

Updated from DSM → **Package Center**, separately from the containers above.
Seen there on 2026-12-17 (partial list): Cloud Sync, Synology Drive Server, Synology Office,
Synology Photos, Storage Analyzer, OAuth Service, Node.js v18 and v20.

- **Synology Drive Server 4.x** needs Synology Drive Client **4.0 or newer** on every computer that syncs. Update the computers first, or they stop syncing.
- **Node.js v18 and v20** no longer get security fixes from the Node.js project. They're usually only there because another Synology app needs them. Don't build anything of your own on them.
- **Container Manager** updates restart every container, so expect Home Assistant and Immich to drop out briefly.

## Outstanding

Home Assistant tasks live in [its todo](../projects/home-monitoring/todo.md). Everything else:

- [ ] Fill in the NAS address and the Home Assistant, Immich, Portainer and DSM links above
- [ ] 🔒 Plan the Immich upgrade (over two years of missed updates)
- [ ] Confirm what backs up the NAS: Home Assistant config, Immich database, photos
- [ ] Confirm whether famfam and wallacecourts run on the Mac mini. [hardening.md](hardening.md) lists them as Coolify projects, but [deployment.md](deployment.md) has no entry for either.
- [ ] Merge GitHub `main` into this branch. It has Rose Light planning changes from July that aren't here yet, and `projects/roselight/todo.md` will conflict.
- [ ] See if Node.js v18 can be uninstalled from the NAS
