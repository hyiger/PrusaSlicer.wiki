# Prusa Connect API (unofficial reference)

Prusa does not publish an API for [Prusa Connect](https://connect.prusa3d.com). The exceptions are the camera upload API and a machine-generated spec for the mobile-app gateway. This wiki section reconstructs the rest from:
* Prusa's own open-source clients: the Buddy printer firmware, the Python printer SDK and PrusaLink, and PrusaSlicer;
* OrcaSlicer;
* the public static JavaScript of the Connect web app;
* community projects.

> **Caveats**
> * This is an **unofficial, reverse-engineered** reference, current as of **November 2026** (web app `connect-app@2026.44`). Prusa can change any of it without notice.
> * The Connect Terms of Use forbid scraping and overloading the service. Poll gently, prefer MQTT for live data, and don't hammer `/app/*`.
> * **[O]** marks something read literally from source code or docs. **[I]** marks an inference. Every [O] claim links to the exact line it came from.

## Pages

| Page | What it covers |
|---|---|
| [Authentication](Prusa-Connect-API-Authentication) | Prusa Account OAuth2/PKCE, known client ids, tokens, and how each surface authenticates |
| [Printer protocol](Prusa-Connect-API-Printer-Protocol) | `/p/*`: registration, WebSocket and HTTP transports, telemetry, events, commands, file transfer |
| [REST API](Prusa-Connect-API-REST) | `/app/*`: printers, commands, jobs and queue, files and uploads, teams, notifications |
| [GraphQL & MQTT](Prusa-Connect-API-GraphQL-and-MQTT) | `connect-api.prusa3d.com/graphql` operations and `mqtt.prusa3d.com` live topics |
| [Slicer integration](Prusa-Connect-API-Slicer-Integration) | `/slicer/*`, the PrusaSlicer upload flow and webview bridge, printer matching, the OctoPrint-compatible shim used by OrcaSlicer |
| [Cameras](Prusa-Connect-API-Cameras) | Camera registration, snapshot upload, live view |
| [Enums](Prusa-Connect-API-Enums) | Printer types, states, events, file and transfer types, dialog buttons |

## The surfaces at a glance

| Host / path | Who talks to it | Auth | Page |
|---|---|---|---|
| `buddy-a.connect.prusa3d.com` → `/p/ws` (WebSocket) | Buddy printers (MINI, MK3.5–MK4S, XL, CORE One/L, INDX) | `Token` + `Fingerprint` | [Printer protocol](Prusa-Connect-API-Printer-Protocol) |
| `connect.prusa3d.com` → `/p/register`, `/p/telemetry`, `/p/events`, `/p/camera`, `/p/teams/{team}/files/{hash}/raw` | PrusaLink / Python SDK printers (MK2.5/MK3, SL1) | `Token` + `Fingerprint` | [Printer protocol](Prusa-Connect-API-Printer-Protocol) |
| `connect.prusa3d.com` → `/app/*` | Web app, community tools | Bearer JWT | [REST](Prusa-Connect-API-REST) |
| `connect.prusa3d.com` → `/slicer/*` | PrusaSlicer | Bearer JWT | [Slicer](Prusa-Connect-API-Slicer-Integration) |
| `connect.prusa3d.com` → `/api/version`, `/api/files/local` | OrcaSlicer, PrusaSlicer ≤2.9 "PrusaConnect" host | `X-Api-Key` (per printer) | [Slicer](Prusa-Connect-API-Slicer-Integration#octoprint-compatible-upload-shim) |
| `connect-api.prusa3d.com/graphql` | Web app, PrusaSlicer 3.0 | Bearer JWT | [GraphQL](Prusa-Connect-API-GraphQL-and-MQTT) |
| `wss://mqtt.prusa3d.com:8084/mqtt` | Web app, PrusaSlicer 3.0 | user id + JWT | [MQTT](Prusa-Connect-API-GraphQL-and-MQTT#mqtt-live-updates) |
| `account.prusa3d.com` → `/o/authorize/`, `/o/token/`, `/api/v1/me/` | Everyone with a user login | OAuth2 PKCE | [Authentication](Prusa-Connect-API-Authentication) |
| `camera-service.prusa3d.com/v1/*` (current); `connect.prusa3d.com/c/*` (deprecated) | Cameras | Camera `Token` + `Fingerprint` | [Cameras](Prusa-Connect-API-Cameras) |
| `camera-signaling.prusa3d.com`, `camera-service-api.prusa3d.com` | Web app live view (WebRTC) | Camera token / Bearer | [Cameras](Prusa-Connect-API-Cameras#viewing-cameras-users) |
| `connect-mobile-api.prusa3d.com/api/v1/*` | Prusa mobile app ([public OpenAPI](https://connect-mobile-api.prusa3d.com/api/docs)) | `Authorization` JWT | – |

## Five-minute tour

1. **Log in.** Do OAuth2 PKCE against `account.prusa3d.com` with a public client id to get a JWT ([how](Prusa-Connect-API-Authentication#prusa-account-oauth2-authorization-code--pkce)).
2. **List printers.** `GET https://connect.prusa3d.com/app/printers` with `Authorization: Bearer <jwt>` returns `{printers:[{uuid, name, printer_type, printer_state, team_id, …}]}`.
3. **Control a printer.** `POST /app/printers/{uuid}/commands/sync` with body `{"command":"PAUSE_PRINT","kwargs":{}}`.
4. **Print a file:**
   * `POST /app/users/teams/{team}/uploads` with `{destination, filename, size, printer_uuid}`
   * `PUT /app/teams/{team}/files/raw?upload_id={id}` with the file bytes
   * `POST /app/printers/{uuid}/queue` with `{team_id, hash, set_ready:true, position:0}`
   * ([details](Prusa-Connect-API-REST#upload-a-g-code-and-print-it-end-to-end))
5. **Watch it live.** Subscribe to `v1/devices/printers/{uuid}/data/#` on `wss://mqtt.prusa3d.com:8084/mqtt` with username = your user id and password = the JWT.

## Sources

| Source | Version read | Used for |
|---|---|---|
| [prusa3d/Prusa-Firmware-Buddy](https://github.com/prusa3d/Prusa-Firmware-Buddy/tree/baac5e6710204cc726b298be557c376f2abbee33/src/connect) | `baac5e67` (9.0.0) | Printer protocol (WebSocket), telemetry/events/commands, enums |
| [prusa3d/Prusa-Connect-SDK-Printer](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/tree/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66) | `3d21ae59` (0.9.0dev0) | Printer protocol (HTTP), camera registration |
| [prusa3d/Prusa-Link](https://github.com/prusa3d/Prusa-Link/tree/c453996d50fe176b352b8164ac7b0a6520f918de) | `c453996d` | Telemetry fields, command handlers |
| [prusa3d/gcode-metadata](https://github.com/prusa3d/gcode-metadata/tree/7d8f25dfa21b1a1d61cc2a0ee70cb00281a80e7f) | `7d8f25df` | `FILE_INFO` metadata keys |
| [prusa3d/PrusaSlicer](https://github.com/prusa3d/PrusaSlicer/tree/e6c85c50dcc56f9968a61dfdd7a3b695e1004037) | master `e6c85c50` (3.0.0-alpha14) and [`version_2.9.7`](https://github.com/prusa3d/PrusaSlicer/tree/version_2.9.7) | OAuth, `/slicer/*`, uploads, webview bridge, GraphQL, MQTT |
| [OrcaSlicer/OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer/tree/d0ca537ebe36ed21a99a656720dacf3aae859e37) | `d0ca537e` | OctoPrint-compatible upload shim |
| Connect web app static JS (`https://connect.prusa3d.com/assets/*.js`) | `connect-app@2026.44`, commit `7cd236b3` | `/app/*` path templates, GraphQL operations, MQTT topics, enums |
| [Camera Service docs](https://camera-service.prusa3d.com/docs/), [Camera API docs (deprecated)](https://connect.prusa3d.com/docs/cameras/), [Mobile API spec](https://connect-mobile-api.prusa3d.com/api/docs) | Fetched November 2026 | Cameras, mobile gateway |
| Community projects (see below) | | Captured request/response shapes |

**Community projects** worth knowing:
* [dcode/python-prusa-connect-sdk-client](https://github.com/dcode/python-prusa-connect-sdk-client): Python SDK + CLI, with an inferred OpenAPI and traffic notes.
* [BogdanStamenovic/prusa-connect](https://github.com/BogdanStamenovic/prusa-connect): CLI, including upload → queue → print.
* [gioelemo/prusa-mcp](https://github.com/gioelemo/prusa-mcp): MCP server.
* [Stormsys/ha-prusa-connect](https://github.com/Stormsys/ha-prusa-connect): Home Assistant, cloud.
* [nomadsgalaxy/Prusa-Connect-Touch](https://github.com/nomadsgalaxy/Prusa-Connect-Touch): ESP32 touchscreen.
* [mathiasbk/openprinttag-spoolman](https://github.com/mathiasbk/openprinttag-spoolman): GraphQL warehouse sync.
* [pfoltynek/LayerPeek](https://github.com/pfoltynek/LayerPeek): research notes, in Czech.
* [prusa3d/Prusa-Firmware-ESP32-Cam](https://github.com/prusa3d/Prusa-Firmware-ESP32-Cam): official camera firmware.

## How this was built

* **Source repositories:** read at the commits above; nothing was built or run.
* **Web app:** its static JS chunks were downloaded without logging in and only grepped. It uses `openapi-fetch`, so the bundle still contains literal OpenAPI path templates.
* **Public endpoints:** the only unauthenticated requests made were `/version.json`, `/environment.js` and `/app/config`. No authenticated API calls were made.
* **Verification:** independent checkers re-read the cited source for the PrusaSlicer claims, and samples of the other claims were spot-checked against the source.

Corrections are welcome; please cite a source line or a captured request.
