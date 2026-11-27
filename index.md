---
title: lilMAN homelab
---

# lilMAN homelab

**lilMAN** is a personal homelab: one small, quiet mini PC at home that runs a handful of self-hosted web apps,
dashboards and background jobs. This page explains how it works and how it's set up. It intentionally contains
no addresses, names of private machines, credentials or personal data.

Also on this site: the [privacy policy](privacy) of **lilman-backup**, the small personal tool that backs the
homelab up to its owner's Google Drive.

## Hardware and OS

| | |
|---|---|
| Machine | HP ProDesk 400 G5 Mini (Intel Core i3-9100T, 4 cores, 8 GB RAM, 256 GB NVMe SSD) |
| OS | Debian 13 "trixie", headless, managed over SSH |
| Power | Always on; user services start at boot without a login |

## How it fits together

```
                 ┌──────────────────────────── mini PC (Debian 13) ────────────────────────────┐
 phone / laptop  │                                                                             │
 on Tailscale ───┼──► tsdproxy ──► one HTTPS name per app ──► app containers (Docker)          │
  (private VPN)  │                                             bound to 127.0.0.1 only         │
                 │                                                                             │
                 │   Dockge (manages the Docker Compose stacks)   systemd user timers (jobs)   │
                 │                                                                             │
                 │   nightly backup ──► Google Drive (encrypted)    alerts ──► Telegram bot     │
                 └─────────────────────────────────────────────────────────────────────────────┘
```

- **Docker Compose stacks.** Every app is its own Compose stack in one folder, managed through **Dockge**
  (a web UI for Compose). Each stack's code lives in its own *private* Git repository.
- **Nothing is exposed to the internet.** No ports are forwarded on the router. Every web UI listens on
  `127.0.0.1` only and is reached through **Tailscale**, a private WireGuard-based VPN.
- **One HTTPS name per app.** **tsdproxy** gives each app its own Tailscale device name with a real HTTPS
  certificate, so apps open as `https://<app>.<tailnet>` from any of the owner's devices — no Tailscale Funnel,
  no public URLs.
- **Background jobs** run as **systemd user timers** (status checks, README refresh, health monitoring, backups).

## What runs on it

**Infrastructure**

| App | What it does |
|---|---|
| Dashboard | Home page: a map of the home network and devices, app links, container status, updates and alerts |
| Dockge | Start/stop/update the Docker Compose stacks from the browser |
| Dozzle | Live container logs |
| Uptime Kuma | Uptime monitoring of the apps and devices |
| Beszel | CPU, memory, disk and temperature history |
| File Browser | Browse and download files on the server |
| What's Up Docker | Tells when newer container images are available |
| tsdproxy | Publishes each app on the private Tailscale network with HTTPS |

**Personal apps** (small self-written Python/JavaScript web apps, each with its own SQLite/JSON data)

| App | What it does |
|---|---|
| Chat UI | A browser chat interface to an AI coding assistant that can help administer the server (every non-trivial command needs approval in the browser) |
| Marketplace scraper | Watches second-hand marketplace searches and sends notifications for new listings |
| Locker scrapers | Hourly occupancy snapshots of public parcel-locker networks, with Excel exports and analysis workbooks |
| Resell tracker | Inventory and profit tracking for items bought to resell |
| Budget | Personal budget, imported from a spreadsheet |
| Gym tracker | Workout program and training log |

**Monitoring and alerts**

- A shared **Telegram bot** sends notifications from any app or job.
- **syswatch** logs temperatures and checks the system logs for crashes and errors, and alerts on Telegram.
- A status job collects container health, pending updates and alerts for the dashboard.

## Backups

The rule: **GitHub + backup = everything.**

- **Code** is in private GitHub repositories (one per stack), so it isn't part of the backup.
- **Everything Git doesn't hold** — app data, databases (copied consistently with SQLite's online backup API),
  configuration, an SQL dump of the monitoring database — goes into a nightly archive. It's **encrypted on the
  server** with rclone's crypt backend and uploaded to the owner's Google Drive, keeping 30 days.
- **Logins and keys** (environment files, auth keys, SSH keys, tool logins and the backup's encryption passwords)
  are deliberately **not** uploaded anywhere. They go into a separate bundle that the owner keeps on a **flash
  drive**; the dashboard shows a reminder whenever that bundle changes.
- Next to the backups, a readable **rebuild guide** is refreshed every night, so a replacement PC can be set up
  the same way.

**lilman-backup** (the Google Drive part) uses Google's `drive.file` permission: it can only see the files it
created itself, nothing else in the Drive. See its [privacy policy](privacy).

## Rebuilding on a new PC (overview)

1. Install Debian 13, create the user, install Docker CE + the Compose plugin and Tailscale (the only steps that need root).
2. Install the user tools (GitHub CLI, rclone, the AI assistant CLI).
3. Clone the stack repositories into the stacks folder; start the core stack first (it creates the shared Docker network), then the apps.
4. Restore the data from the latest encrypted backup and the logins/keys from the flash drive.
5. Re-enable the systemd user timers and check every app opens on its HTTPS name.

The detailed, step-by-step version (with the exact commands) is kept privately next to the backups.

## Principles

- Private by default: no public ports, all repositories private, secrets never committed.
- Everything reproducible: Compose files and scripts in Git, data in the backup, secrets on the flash drive.
- Small and boring: plain Docker Compose, SQLite, Python and a few well-known self-hosted tools.
