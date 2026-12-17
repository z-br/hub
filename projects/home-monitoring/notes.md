# Home Monitoring — Notes

> Dated journal: decisions, progress, dead-ends. Newest on top.

## 2026-12-17
- Home Assistant is on **Core 2026.12.2** (frontend 20261125.5), so the security fix is in.
- Two repairs showed up after the update:
  - **Opower, "Unsupported utility: Portland General Electric".** PGE stopped using Opower, so Home Assistant dropped it ([issue](https://github.com/home-assistant/home-assistant.io/issues/47592)). Fix: delete the integration.
  - **Roborock mop drying sensor.** Replaced by a switch, and stops working in 2027.3.0. Fix: disable the old sensor. GZ hasn't built any dashboards with it, so nothing else should need changing.
- Possible PGE replacement: [homeassistant-pge](https://github.com/spencerthayer/homeassistant-pge). It's an unofficial one-person project, uses the PGE website login, and doesn't work with MFA. Not installed.

## 2026-12-16
- Started tracking in the hub, and wrote [home-services.md](../../docs/home-services.md) to map the NAS and the Mac mini.
- Found Home Assistant six months behind: the image was built 2026-06-12, so it's probably 2026.6.3. Updated that night (the repairs it raised date from about 23:30).
- Why it matters: versions before 2026.12.2 have critical holes in `orjson`, a JSON library. No known attacks on Home Assistant so far. [Announcement](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)
- Container Manager doesn't flag updates for `ghcr.io` images, which is how this went unnoticed.

**What changed since June that could bite here**

| Release | Change | What to do |
|---|---|---|
| [2026.7](https://www.home-assistant.io/blog/2026/07/01/release-20267/) | Some automation triggers were renamed, like `battery.low` | Re-pick the trigger in any automation that stopped |
| [2026.10](https://www.home-assistant.io/blog/2026/10/07/release-202610/) | Usernames are forced to lowercase, no extra spaces | Rename any that get flagged |
| [2026.11](https://www.home-assistant.io/blog/2026/11/04/release-202611/) | Safari 15.4+ required | Check the iPad mini |
| 2026.11 | Dashboard cards with no set name now show device + entity name | Rename any that look wrong |
| 2026.11 | Logins from Tailscale or a public IP can fail with "Invalid client id" | Set trusted proxies or use a domain name |
| 2026.11 | HACS became the built-in Marketplace | Only matters if HACS is installed |
| [2026.12](https://www.home-assistant.io/blog/2026/12/02/release-202612/) | Older custom integrations can crash during setup | Update them |

Not a full list: parts of the 2026.8 and 2026.11 notes weren't readable when this was written.

## 2026-06-14
- Home Assistant container created on the NAS (date from Container Manager).
