# Home Monitoring

> **Status:** 🟢 active · **Updated:** 2026-12-17
> Status legend: 🟢 active · 🟡 paused · ⚪ idea · ✅ done · ⚫ retired

**One-liner:** Air quality, temperature and humidity at home, tracked in Home Assistant on the Synology NAS.

## Links
- **How to update it:** [Update Home Assistant](../../docs/home-services.md#update-home-assistant)
- **What else runs at home:** [home-services.md](../../docs/home-services.md)
- **Live:** _fill in_ (default port 8123 on the NAS)
- **Code:** none. Config lives on the NAS at `/volume1/docker/homeassistant/config`.

## Stack
Home Assistant (container, `stable` tag) · ESPHome-based sensors preferred

## Overview
Local-first, no cloud. PM2.5 matters most because of wildfire smoke season.

- **Server:** running since 2026-06-14. On **2026.12.2** as of 2026-12-17.
- **Sensor:** leading candidate is the **Apollo AIR-1 with the CO2 module**. It covers PM, VOC, NOx, temperature and humidity, and runs ESPHome. _Not recorded whether it was bought._
  - Skip its MiCS-4514 gas add-on: it drifts and overlaps with the VOC reading.
  - It is **not** a carbon monoxide alarm. Use a UL-listed one.
  - Alternative: AirGradient ONE, which has a built-in screen but ships from Thailand.
- **Display:** Home Assistant dashboards, maybe on the old iPad mini.
  - ⚠️ Since 2026.11, Home Assistant needs **Safari 15.4 or newer**. That rules out an iPad mini 1, 2 or 3. A mini 4 on iPadOS 15.4+ works.

## Related
- [home-services.md](../../docs/home-services.md): the Mac mini and NAS map
