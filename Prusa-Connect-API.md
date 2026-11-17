# Prusa Connect API (unofficial reference)

Prusa does not publish an API for [Prusa Connect](https://connect.prusa3d.com). The exceptions are the camera upload API and a machine-generated spec for the mobile-app gateway. This wiki section reconstructs the rest from:
* Prusa's own open-source clients: the Buddy printer firmware, the Python printer SDK and PrusaLink, and PrusaSlicer;
* OrcaSlicer;
* the public static JavaScript of the Connect web app;
* community projects.

> **Caveats**
> * This is an **unofficial, reverse-engineered** reference, current as of **November 2026** (web app `connect-app@2026.44`). Prusa can change any of it without notice.
> * The Connect Terms of Use forbid scraping and overloading the service. Poll gently, prefer MQTT for live data, and don't hammer `/app/*`.
> * **[O]** marks something read literally from source code or docs. **[I]** marks an inference. **[verified]** marks something confirmed by a read-only call against a live account. **[S]** marks something consistent with Prusa's self-hosted Connect server source (see [below](#cross-check-against-the-self-hosted-server)). Every [O] and [S] claim links to the exact line it came from.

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
| [prusa3d/prusa-connect](https://github.com/prusa3d/prusa-connect/tree/b194cb83b682822e95e839a3cecf4391f3929e87) (Prusa's self-hosted Connect server) | `v0.1.0-beta.1`, commit `b194cb83` | Cross-check of the whole reference; see [below](#cross-check-against-the-self-hosted-server) |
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
* **Live check:** in November 2026 the inferred claims were tested against a live account with one CORE One INDX printer.
  * Every call was read-only `GET`s plus a read-only GraphQL query and an MQTT subscription to that account's own printer. Nothing was uploaded, commanded or changed.
  * No identifiers from the account are published here.

## What the live check confirmed and changed

| Claim | Result |
|---|---|
| Access-token lifetime "about 1 h" (community) | **Corrected:** 2 h. Refresh token: 30 days. The access JWT carries `scope`, `is_employee`, `connect_id`, `sid`, `sub` |
| `/slicer/v2/printers` root shape | Object `{printers:[…]}` |
| `/slicer/v1/printers`, `/slicer/status` (PrusaSlicer 2.9) | Still served |
| `GET /app/printers/{uuid}/commands` | The pending-command list |
| `GET /app/events` "account events" | **Corrected:** it is a catalog of 26 event types |
| Legacy `/app/cameras` endpoints | Still served |
| List vs. detail printer fields | The list omits `network_info` and all API keys; the detail adds them plus `sn`, `fw_printer_type`, … |
| Connect commands map onto firmware `SET_VALUE` keys | Confirmed by `supported-commands` argument names (e.g. `chamber.led_intensity`) |
| GraphQL introspection | **Disabled** |
| MQTT auth and payloads | Works with any client id; all values retained; plain-string payloads. **New:** `data/tools/active`; v2 job topics are keyed by job UUID |
| OctoPrint shim `/api/version` | `{"text":"OctoPrint 1.1.0","api":"0.1"}`, no `capabilities`; `401` without the key |
| `5.1.0` collision (XL dev kit vs. SL1) | Connect's type list maps `5.1.0` to SL1. iX and CORE One L INDX are absent from `/app/printer-types` |
| Team file hash | 28-character base64url; raw download is `application/gcode+binary` |

**Still unverified:**
* the mobile gateway, which CORS blocks from the browser;
* MQTT ACLs, deliberately not probed;
* whether the PrusaSlicer client's `basic_info`-only token works on `/app/*`;
* any server-side behavior that would need a write, such as queue auto-start and command re-delivery.

## Cross-check against the self-hosted server

In November 2026 Prusa published [prusa3d/prusa-connect](https://github.com/prusa3d/prusa-connect), an open-source Connect server you run yourself. Every page here was re-read against its source at `v0.1.0-beta.1` (commit `b194cb83`). Nothing was built or run.

**What it can and cannot vouch for:**
* **Printer side: strong.** Unmodified Buddy printers register with it over the same `/p/register` and `/p/ws`, so its code has to match the firmware's wire format. Where it disagreed with a page, the firmware at the pinned commit decided.
* **Cloud side: only where it says so.** Its client API is its own `/api/v1/*`, not `/app/*`, and a planned module that would have served the cloud's old REST and GraphQL shapes was withdrawn. A cloud claim gets **[S]** only where its code or docs name the cloud: the backend's `commands.py` and `printer_type.py`, "as Prusa Connect does", `buddy-a.connect.prusa3d.com`, the Prusa Account token.
* **Absence proves nothing.** That it lacks a feature says nothing about the cloud.
* Its comments about "the shipping server" mean an earlier local server of Prusa's, not the cloud. That server's MQTT topic names are noted on the MQTT page as naming support only.

**Corrected**, each settled by the firmware:

| Page | Was | Now |
|---|---|---|
| [Printer protocol](Prusa-Connect-API-Printer-Protocol#4-request-headers-after-registration) | `User-Agent-Printer` and `User-Agent-Version` are sent by the SDK only | Buddy sends both on every request, the WebSocket upgrade included (e.g. `COREONEINDX`) |
| [Printer protocol](Prusa-Connect-API-Printer-Protocol#10-getting-files-onto-the-printer) | A finished transfer ends with `TRANSFER_FINISHED` and `FILE_CHANGED` | A new file is reported with an unasked `FILE_INFO`; `FILE_CHANGED` is for other changes |
| [Printer protocol](Prusa-Connect-API-Printer-Protocol#10-getting-files-onto-the-printer) | Inline request example `"start":0,"end":4096` | `end` is inclusive; segments are at most 262,144 bytes; a large plain `.gcode` is fetched tail first |
| [Printer protocol](Prusa-Connect-API-Printer-Protocol#9-commands-server--printer) | `START_CONNECT_DOWNLOAD` replies `FINISHED`/`TRANSFER_INFO` | `TRANSFER_INFO` on Buddy, `FINISHED` on the SDK |

**Added** (firmware facts the self-hosted code surfaced, checked against the firmware):
* **Transport limits:** TLS 1.2 with one ECDSA cipher suite. Incoming TLS records fit a 1024-byte buffer, which in practice means a single-certificate chain. Server frames must be unmasked, at most 65,535 bytes per frame, and files must be under 4 GiB ([TLS and frame limits](Prusa-Connect-API-Printer-Protocol#tls-and-frame-limits-o)).
* **The custom CA path changed between versions:** `/internal/connect/connect.der` in 6.4.0 to 6.9.2, `/system/connect/connect.der` in 9.0.0.
* **The Buddy command lifecycle:** what a printer in `ERROR`, a busy printer and a repeated command id get. Which commands get `ACCEPTED`. The state each print command needs. The width of each argument.
* **Firmware before 8.0** sends an older telemetry and `INFO` shape (`slot`, tools keyed from `"1"`), and its `tools.N` keys count from 1.
* **The G-code behind each Connect-level command** (`HOME` is `G28`, `LOAD_FILAMENT` is `M701 S"…" W2`, `FLASH`/`UPGRADE` is `M997`), and the firmware version that gates each one ([REST](Prusa-Connect-API-REST#how-a-connect-level-command-reaches-the-printer)).
* **Supported commands the CORE One INDX cannot run:** its `supported-commands` lists `START_ENCRYPTED_DOWNLOAD`, which only builds without the WebSocket transport parse (in 9.0.0, the iX alone). It also lists the `SET_ENCLOSURE_*` setters, which only the XL build parses ([REST](Prusa-Connect-API-REST#supported-commands-live-example)).
* **Hostname storage:** the hostname is stored in 20 bytes, with the `connect.prusa3d.com` suffix compressed. An INI with no `token` line clears the printer's token.

**Confirmed [S]:**
* Most of the printer protocol: registration, headers, frame types, telemetry and event fields, `INFO`, command names and `SET_VALUE` keys.
* Printer states and `READY`.
* USB PIDs, which match the table mirrored from Prusa-Error-Codes.
* The `auth.access_token` cookie name.
* `ConnectError` inside GraphQL `data`.
* `/graphql` as the cloud's GraphQL path.

**Left open [I]:**
* **Chamber target argument:** the web app sends `chamber_target_temp`, but the printer key is `chamber.target_temp`.
* **Other renamed arguments:** the printer reads `id` where the cloud says `object_id` for `CANCEL_OBJECT`, and `job_id` where the web app sends `origin_id` for `SEND_JOB_INFO`. Presumably the cloud renames them.
* **Prusa Account tokens:** the self-hosted verifier expects `iss` and a string `sub`, which the live token lacks. Prusa says the real integration is private.

Corrections are welcome; please cite a source line or a captured request.
