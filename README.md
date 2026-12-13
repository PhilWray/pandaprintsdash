![Panda Prints Dashboard](frontend/pandaprintslogo.png)

[![Build](https://github.com/PhilWray/pandaprintsdash/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/PhilWray/pandaprintsdash/actions/workflows/build.yml)

Panda Prints Dashboard is a self-hosted filament management dashboard for Bambu Lab printers. It connects to your printer over MQTT, tracks AMS tray status in real time, and helps you manage spool inventory, assign spools to AMS slots, and monitor remaining filament.

> Status: functional and actively used, but still evolving.

![Dashboard Screenshot](pandaprints-screenshot.png)

## What it does

- Tracks AMS tray colour, material type, and remaining grams live from your printer
- Keeps a spool inventory with brand, material, colour, cost, supplier, and purchase details
- Lets you assign inventory spools to specific AMS tray slots
- Supports manual stock adjustments and a grace period after a spool load to avoid incorrect syncs
- Broadcasts updates to all connected browser tabs over WebSockets
- Persists data in SQLite through a Docker volume

## Project structure

- backend: Node.js/Express service with MQTT, SQLite, and WebSocket support
- frontend: React/Vite dashboard served by Nginx in Docker
- docker-compose.yml: runs both services together

## Requirements

- Docker
- Docker Compose

You do not need Node.js or npm installed on the host for the default Docker workflow.

## Quick start

### 1. Configure environment

Copy the example environment file and update it with your printer details:

```bash
cp .env.example .env
```

Example values:

```env
PRINTER_IP=192.168.1.100
PRINTER_SERIAL=00M00A000000000
PRINTER_ACCESS_CODE=12345678

PORT=3001
WS_PORT=8080
AMS_ASSIGN_SYNC_GRACE_MS=30000
SPOOL_COST_CURRENCY=GBP
```

| Variable | Description |
|---|---|
| `PRINTER_IP` | Local IP address of the Bambu printer |
| `PRINTER_SERIAL` | Printer serial number shown in Bambu Studio |
| `PRINTER_ACCESS_CODE` | LAN access code shown on the printer screen |
| `PORT` | Backend HTTP port |
| `WS_PORT` | WebSocket port for live updates |
| `AMS_ASSIGN_SYNC_GRACE_MS` | Grace period in milliseconds after pressing Load |
| `SPOOL_COST_CURRENCY` | Currency code used for spool cost display |

### 2. Start the stack

```bash
docker compose up -d --build
```

Open the dashboard at http://localhost:3000.

The backend will be available on http://localhost:3001 and the WebSocket endpoint on ws://localhost:8080.

### 3. Rebuild after changes

```bash
docker compose up -d --build
```

## Local vs deployed frontend

The current frontend is configured to call a hosted API endpoint by default. If you want to run the UI against a locally started backend, update the API and WebSocket URLs in [frontend/src/App.jsx](frontend/src/App.jsx) before building the frontend container.

## Optional remote access

For remote access, the stack can be exposed behind a reverse proxy, Cloudflare Tunnel, or another ingress service. The repository itself does not require any special external service to run locally.

## Spool swap workflow

When swapping a physical spool in the AMS:

1. Select the new spool in the AMS tray dropdown in the dashboard.
2. Press Load.
3. Physically swap the spool in the AMS.

The grace period helps prevent the printer's next MQTT update from overwriting the wrong spool's remaining gram value.

For an untracked filament detected in an AMS slot, press **Auto detect filament** on the slot card. The dashboard opens the inventory form with the detected spool ID, material, colour, tray, RFID status, total grams, and remaining grams prefilled.

## API overview

### Spools

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/spools` | List all inventory spools |
| `POST` | `/api/spools` | Create a new spool |
| `PUT` | `/api/spools/:id` | Update a spool |
| `DELETE` | `/api/spools/:id` | Delete a spool |
| `POST` | `/api/spools/fetch-url` | Fetch metadata from a product URL |

### AMS

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/ams_state` | Get current AMS tray state |
| `POST` | `/api/ams/:trayId/assign-spool` | Assign an inventory spool to a tray |
| `POST` | `/api/ams/:trayId/unassign-spool` | Remove the assigned spool from a tray |
| `POST` | `/api/ams/:trayId/stock` | Manually update remaining grams for a tray |
| `POST` | `/api/ams/:trayId/detect-spool` | Detect tray filament details for the add-spool form |
| `POST` | `/api/ams/refresh` | Force the printer to resend all AMS state |

## Troubleshooting

- If the backend exits unexpectedly, confirm the container image is using a glibc-based Node image rather than an Alpine-based one.
- If tray data is not updating, verify `PRINTER_IP`, `PRINTER_SERIAL`, and `PRINTER_ACCESS_CODE` in `.env` and confirm the printer is reachable on your network.
- If the wrong remaining grams are being updated after a spool swap, increase `AMS_ASSIGN_SYNC_GRACE_MS` and rebuild the stack.

