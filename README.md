# ExaLauncher

> **An Android home-screen launcher built around a hexagonal grid.**
> Pin apps, contacts, and web links as tiles. Privacy-first: everything stays on your device.

[![Privacy Policy](https://img.shields.io/badge/Privacy-Policy-334883)](https://exadevelopers.github.io/exalauncher/privacy.html)
[![Platform](https://img.shields.io/badge/Platform-Android%207%2B-b85c00)]()
[![No Ads](https://img.shields.io/badge/No%20Ads-✓-334883)]()
[![No Tracking](https://img.shields.io/badge/No%20Tracking-✓-334883)]()

---

## What it is

ExaLauncher replaces your Android home screen with a clean hexagonal grid where every tile is something you actually use — an app, a contact, or a web link. No widgets, no Google feed, no folders, no clutter.

It is opinionated and minimal by design. If you want a hex-grid launcher and nothing else, this is for you.

## Features

- **Hexagonal layout** — every cell is a hex, full-size or split into two halves to pack two tiles in one slot.
- **Pin apps** — long-press an empty cell, pick any installed app from the searchable drawer.
- **Pin contacts** — pin a contact as a tile, complete with their photo. One tap calls or messages them.
- **Pin web links** — pin a URL as a tile with a custom icon. Direct share from the browser is supported: tap *Share → ExaLauncher* on any page and pin it in two taps.
- **Notification badges** — each tile shows the number of unread notifications for that app, computed locally on-device.
- **Move and swap tiles** — long-press → MOVE → tap an empty cell to relocate, or another tile to swap.
- **Custom backgrounds and tile colors** — full RGB + alpha control over tile color, plus your own background image.
- **Auto-detection of installed and uninstalled apps** — no manual refresh needed.
- **Sticky or flow header** — choose how the clock and battery indicator behave when you scroll.

## Privacy

ExaLauncher reads contacts and notifications to display them on your home screen, but **every byte stays on your device**. There are:

- No analytics
- No telemetry
- No ads
- No servers
- No third-party SDKs

The notification badge feature only counts notifications — it never reads their content.

Full policy: <https://exadevelopers.github.io/exalauncher/privacy.html>

## Permissions

| Permission | Why | Optional? |
|---|---|---|
| `android.permission.QUERY_ALL_PACKAGES` | Enumerate installed apps for the picker. Required by any launcher. | No (core feature) |
| `android.permission.READ_CONTACTS` | Pin a contact as a tile and show their photo. | Yes — only requested if you choose to pin a contact. |
| Notification listener access | Show unread-count badges per tile. Granted via *Settings → Notification access*. | Yes — fully optional, the launcher works without it. |

No internet permission is requested. The app makes no outbound network calls.

## Install

Coming soon to **Google Play**. The current release is in private testing — install link will appear here when it is published.

## Support and feedback

- Bug reports and feature requests: open an [Issue](https://github.com/ExaDevelopers/exalauncher/issues).
- Direct contact: <exa.applications@gmail.com>

## About

ExaLauncher is built and published as an indie project. It is intentionally narrow in scope and will stay that way — no creeping feature scope, no monetization, no breaking the privacy promise.

— [ExaDevelopers](https://github.com/ExaDevelopers)
