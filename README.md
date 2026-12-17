# 🧭 Hub

My markdown-centric command center for all ongoing projects. **Code lives in its own repos; this is the brain** — status, notes, ideas, and the cross-project task view.

- **Cross-project tasks:** [`todo.md`](todo.md) — the rollup
- **Quick capture:** [`inbox.md`](inbox.md) — dump now, sort later
- **Home services:** [`docs/home-services.md`](docs/home-services.md) — what runs on the Mac mini vs. the Synology NAS, and how to update it
- **Deployment:** [`docs/deployment.md`](docs/deployment.md) — shared Coolify + Cloudflare Tunnel infra
- **Archive:** [`docs/archive.md`](docs/archive.md) — retired & never-launched projects
- **Worklog convention:** [`docs/conventions/worklog.md`](docs/conventions/worklog.md) — every repo keeps a timestamped `WORKLOG.md` of agent activity
- **Start a project:** copy [`projects/_TEMPLATE/`](projects/_TEMPLATE) → `projects/<name>/`

Status legend: 🟢 active · 🟡 paused · ⚪ idea · ✅ done · ⚫ retired

## Projects

### 🟢 Active
| Project | What | Code |
|---|---|---|
| [The Rose Light](projects/roselight/readme.md) | Self-curating Portland news aggregator (React Router/Claude) | `~/dev/theroselight.org` |
| [Homepage](projects/homepage/readme.md) | Personal landing — "Greg's Workshop", Y2K/synthwave (Next.js) | `~/dev/homepage` |
| [Houseboard](projects/houseboard/readme.md) | Family task app — monorepo, Next.js web + SwiftUI iOS (was FamilyHub) | `~/dev/Houseboard` |
| [famfam](projects/famfam/readme.md) | Family-history wiki engine — Claude-organized memories (Next.js) | `~/dev/famfam` |
| [Civic Stack](projects/civic-stack/readme.md) | Umbrella: Rose Light + Better Burnside + research corpus — map, plan, conventions | hub-only (`projects/civic-stack/`) |
| [Better Burnside](projects/burnside/readme.md) | W Burnside corridor campaign site + coalition (Astro) | `~/dev/burnside` |
| [Tennis Workout Builder](projects/tennisworkout/readme.md) | Free tennis workout builder — wizard/remix/tracker (React Router) — [live](https://tennis.zebraproject.org) | `~/dev/tennisworkout` |
| [The Energy Ledger](projects/energy-ledger/readme.md) | Energy claims-verification umbrella — LENR pilot + site (static HTML) | `~/dev/energy-ledger` + `~/dev/coldfusion` |
| [Home Monitoring](projects/home-monitoring/readme.md) | Home Assistant on the Synology NAS — air quality sensors + wall dashboard | hub-only |

### 🟡 Paused
| Project | What | Code |
|---|---|---|
| [Wallace Park Tennis](projects/wallacecourts/readme.md) | Wallace Park tennis courts site (Vite/React) | `~/dev/wallacecourts` |
| [HRV / Sleep-Health](projects/hrv/readme.md) | HRV + VPC/APC from Polar H10 ECG; CPAP reference repos | `~/dev/hrv` |

### ⚪ Older / ideas
| Project | What | Code |
|---|---|---|
| [cookthebooks](projects/cookthebooks/readme.md) | Go recipe/cookbook app (Elasticsearch search) | `~/dev/cookthebooks` |
| [blog](projects/blog/readme.md) | Astro blog — scaffolded, not built out | `~/dev/blog` |

### 🔗 Domains / assets (no repo)
| Asset | What | Where |
|---|---|---|
| [lovejoy.link](projects/lovejoy-link/readme.md) | 🟢 Vanity domain redirecting to a Zillow listing | DNS/redirect (not a repo) |

> Retired, dropped, and never-launched projects live in [`docs/archive.md`](docs/archive.md).

## How this works
- Each project folder has four files: `readme.md` (overview + status + links), `todo.md` (its tasks), `notes.md` (dated journal), `ideas.md` (backlog).
- A project's `todo.md` is the **source of truth** for its tasks. The root [`todo.md`](todo.md) is a **hand-curated rollup** of the cross-cutting / high-priority ones, linking back.
- Tasks use GitHub task lists (`- [ ]`) so they render as checkboxes on GitHub and in editors.
- Link between projects with `[[project-slug]]` wiki-style references.
- Each **code repo** keeps a timestamped `WORKLOG.md` of agent activity at its root — enforced by the repo's `AGENTS.md`/`CLAUDE.md`. See [`docs/conventions/worklog.md`](docs/conventions/worklog.md).
