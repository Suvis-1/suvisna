# Suvisna — Cloud-Managed Digital Signage

> A serverless digital signage platform for Raspberry Pi 4, built with Vue 3 and AWS.

🌐 **[www.suvisna.com](https://www.suvisna.com)**
 
![License: MIT](https://img.shields.io/badge/License-MIT-7c6bff.svg)
![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%204-cc0000.svg)
![AWS](https://img.shields.io/badge/Backend-AWS%20Serverless-ff9900.svg)
![Vue](https://img.shields.io/badge/Frontend-Vue%203-42b883.svg)
![Website](https://img.shields.io/badge/Website-suvisna.com-7c6bff.svg)
 
---

## What is Suvisna?

Suvisna is a cloud-managed digital signage platform that lets you control what plays on your screens — from anywhere. Upload images and videos, organise them into playlists, schedule when they play, and manage multiple screens all from a single web dashboard. Each screen runs on a Raspberry Pi 4 that connects to your cloud backend automatically on first boot.

Built as an individual final-year University project.

---

## Features

- 📺 **Kiosk display** — Raspberry Pi 4 boots straight into full-screen playback, no desktop
- ☁️ **Cloud managed** — control everything from the Vue 3 web dashboard
- 📋 **Playlist scheduling** — set active hours per day, drag to reorder media
- 📁 **Media library** — upload images and videos, organised into albums
- 🔗 **Device sharing** — share screens with other users with editor permissions
- 🔔 **Notifications** — real-time alerts for device status and activity
- 💬 **Messaging** — built-in support chat between users and admin
- 👤 **Role system** — admin and user roles with full admin panel
- 📱 **Responsive** — dashboard works on desktop and mobile
- 🔒 **Secure** — AWS Cognito authentication, JWT tokens, API key protection

---

## How it works

```
┌─────────────────┐      ┌──────────────────────┐     ┌─────────────────┐
│  Raspberry Pi 4 │ ───► │ AWS API Gateway      │ ──► │  DynamoDB       │
│  (kiosk screen) │      │ Lambda (Node.js ESM) │     │  S3 Media Store │
└─────────────────┘      └──────────────────────┘     └─────────────────┘
                                    ▲
                                    │
                          ┌──────────────────┐
                          │  Vue 3 Dashboard │
                          │  (Web Browser)   │
                          └──────────────────┘
```

1. Pi boots → checks WiFi → if no WiFi, broadcasts a setup hotspot
2. User connects phone to hotspot → picks WiFi via captive portal
3. Pi connects to internet → requests a 6-digit pairing code from AWS
4. User enters code in dashboard → device is claimed and named
5. Pi sends heartbeat every 15 seconds → receives playlist + signed media URLs
6. Pi plays content in Chromium kiosk mode via Wayland (cage compositor)

---

## Tech Stack

| Layer          | Technology                                      |
|----------------|-------------------------------------------------|
| Frontend       | Vue 3, Vite, Tailwind CSS, AWS Amplify Auth     |
| Backend        | AWS Lambda (Node.js ESM), API Gateway REST      |
| Database       | AWS DynamoDB                                    |
| Auth           | AWS Cognito (JWT + API key)                     |
| Media          | AWS S3 (presigned URLs)                         |
| Pi Display     | cage (Wayland), Chromium, Node.js 20            |
| Pi Networking  | NetworkManager, hostapd (hotspot), iptables     |

---

## Getting Started

### Flash the Pi image (easiest)

1. Download the latest Pi image from [Releases](https://github.com/Suvis-1/suvisna/releases)
2. Open [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
3. Choose OS → **Use Custom** → select `suvisna-v1.0.img.gz`
4. Choose your SD card (8GB minimum)
5. Click **Write**
6. Insert SD card into Pi 4 and power on

### Manual install on existing Pi OS

If you already have Raspberry Pi OS Bookworm installed:

```bash
# Download the installer bundle and extract it
# Then run:
sudo bash install.sh
```

The installer handles everything — Node.js 20, cage, Chromium, systemd service, autologin, and captive portal setup.

---

## First Boot Experience

**No WiFi configured:**
```
Pi broadcasts:  Suvisna-Setup-XXXX  (password: suvisna123)
→ Connect your phone to that network
→ A webpage opens automatically
→ Pick your WiFi and enter the password
→ Pi connects and shows a pairing code
```

**WiFi already saved:**
```
Pi connects to internet
→ Displays a 6-digit pairing code on screen
→ Open Suvisna dashboard → Devices → Add Device
→ Enter the code → device is claimed and ready
```

---

## Pi File Structure

```
/usr/local/lib/suvisna/
├── boot.mjs          ← main boot script (WiFi, pairing, heartbeat, display)
└── player.html       ← kiosk browser UI (status screens + media playback)

/etc/suvisna/
├── hardware-id       ← permanent device ID derived from CPU serial
└── device.json       ← pairing state (created after claiming)

~/.config/systemd/user/
└── suvisna.service   ← user-level systemd service (starts with pi session)
```

---

## AWS Infrastructure

| Resource | Details |
|----------|---------|
| API Gateway | REST API, `prod` stage, eu-west-2 |
| Lambda | Node.js ESM, ~25 functions |
| DynamoDB | 10 tables with GSI indexes |
| S3 | Media storage + presigned upload/download URLs |
| Cognito | User pool with custom `role` attribute |

---

## Dashboard Pages
______________________________________________________________________________
| Page        | Description                                                  |
|-------------|--------------------------------------------------------------|
| Dashboard   | Stats overview, device/playlist cards, activity feed         |
| Devices     | Manage screens, pair new devices, assign playlists           |
| Playlists   | Create playlists, schedule active hours, reorder media       |
| Media       | Upload images/videos, organise into albums                   |
| Settings    | Account settings, notifications, shared devices              |
| Admin Panel | User management, all messages, activity log, device health   |
-----------------------------------------------------------------------------
---

## Useful Commands (on the Pi)

```bash
# Check service status
sudo -u pi XDG_RUNTIME_DIR=/run/user/1000 systemctl --user status suvisna

# Watch live logs
journalctl -f _SYSTEMD_USER_UNIT=suvisna.service

# Restart the service
sudo -u pi XDG_RUNTIME_DIR=/run/user/1000 systemctl --user restart suvisna

# Force re-pair (wipe device state)
sudo rm -f /etc/suvisna/device.json
sudo -u pi XDG_RUNTIME_DIR=/run/user/1000 systemctl --user restart suvisna
```

---

## Project Structure

```
suvisna/
├── frontend/                 ← Vue 3 dashboard (Vite)
│   └── src/
│       ├── pages/            ← Dashboard, Devices, Media, Playlists, Settings
│       ├── components/       ← Shared UI components
│       └── router.js         ← Vue Router
├── backend/                  ← AWS Lambda functions (Node.js ESM)
│   └── functions/
│       ├── devicePair/       ← Pairing request, status, claim
│       ├── deviceHeartbeat/  ← Pi heartbeat + playlist delivery
│       ├── admin*/           ← Admin-only functions
│       └── ...               ← Media, playlists, devices, notifications
└── pi/                       ← Raspberry Pi scripts
    ├── suvisna-boot.mjs      ← Main boot script
    ├── suvisna-player.html   ← Kiosk display UI
    └── install.sh            ← One-command installer
```

---

## License

MIT License — © 2026 Suvisna. See [LICENSE](LICENSE) for details.

---
 
## Links
 
- 🌐 Dashboard & sign up: [www.suvisna.com](https://www.suvisna.com)
- 📦 Pi image download: [Releases](https://github.com/Suvis-1/suvisna/releases)
- 🐛 Issues & feedback: [GitHub Issues](https://github.com/Suvis-1/suvisna/issues)
 
---


## University Context

Built as the individual final-year University project, 2025–2026.
