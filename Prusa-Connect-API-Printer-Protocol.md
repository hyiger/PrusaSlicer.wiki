# Prusa Connect API: printer protocol (`/p/*`)

This is how a printer talks to Connect: registration, telemetry, events and commands, and file transfers. There are two implementations:

* **Buddy firmware** (MINI, MK3.5/3.9/4, XL, CORE One/L, INDX), C++. Uses a **WebSocket**.
* **Prusa Connect SDK for printers** (Python), used by **PrusaLink** (MK2.5/MK3, SL1). Uses plain **HTTP polling**.

Both send the same message vocabulary. They differ in transport and in some fields.

← Back to [Prusa Connect API overview](Prusa-Connect-API) · Label key: **[O]** observed in source, **[I]** inferred

---

## 1. Hosts and configuration

| | Buddy firmware | Python SDK / PrusaLink |
|---|---|---|
| Default host | `buddy-a.connect.prusa3d.com:443`, TLS. Stored compressed as `buddy-a.\x01\x01` [defaults.hpp:75-84](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/persistent_stores/store_instances/config_store/defaults.hpp#L75-L84) [hostname.cpp:10-13](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/hostname.cpp#L10-L13) | `connect.prusa3d.com`, TLS, port 0 (443 with TLS, 80 without) [config.py:298-307](https://github.com/prusa3d/Prusa-Link/blob/c453996d50fe176b352b8164ac7b0a6520f918de/prusa/link/config.py#L298-L307) |
| iX | `connect.afs`, a local farm server, not the cloud | — |
| Settings file | `/usb/prusa_printer_settings.ini`, section `[service::connect]`: `hostname`, `token`, `port`, `tls`, `proxy_hostname`, `proxy_port`. A custom CA cert goes at `/usb/connect.der` [marlin_printer.cpp:428-455](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/marlin_printer.cpp#L428-L455) [prusa_printer_settings.ini](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/doc/prusa_printer_settings.ini) | Same section; keys `hostname`, `tls`, `port`, `token` [__init__.py:362-375](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L362-L375) |
| Transport | WebSocket on every current printer (`WEBSOCKET` option) [ProjectOptions.cmake:834-843](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/ProjectOptions.cmake#L834-L843). The HTTP-polling code is still compiled in. | HTTP. One FIFO queue; 10 s timeout. A failed telemetry/event POST is dropped, not retried [__init__.py:758-835](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L758-L835) |

The web UI can generate a `prusa_printer_settings.ini` that already contains a token: Connect → printer → Settings → LAN settings, or the team token flow ([REST](Prusa-Connect-API-REST)).

## 2. Printer identity

| Field | Buddy | SDK / PrusaLink |
|---|---|---|
| `sn` | From OTP | Printer SN |
| `fingerprint` | `SHA-256(STM32 UID ‖ MAC ‖ SN)` as **50 base32hex chars (`0-9A-V`)**. The JSON body sends all 50; the **`Fingerprint` header sends only the first 16** [support_utils.cpp:8-34](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/common/support_utils.cpp#L8-L34) [printer.hpp:47-53](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/printer.hpp#L47-L53) [connect.cpp:137](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L137) | Opaque. PrusaLink uses `sha256(SN).hexdigest()` [util.py:164-170](https://github.com/prusa3d/Prusa-Link/blob/c453996d50fe176b352b8164ac7b0a6520f918de/prusa/link/util.py#L164-L170) |
| `printer_type` | `"TYPE.VERSION.SUBVERSION"`, e.g. `7.10.0` = CORE One INDX. See [enums](Prusa-Connect-API-Enums#printer-types) | Same format, e.g. `1.3.1` |
| `firmware` | Firmware version string | Firmware/software version |

## 3. Registration (`/p/register`)

No `Token` is sent yet.

1. **`POST /p/register`**, JSON body:
   ```json
   {"sn":"CZPX…","fingerprint":"…","printer_type":"7.10.0","firmware":"6.4.0+…"}
   ```
   `200` comes back with a response header **`Code: <temporary code>`** (≤25 chars in Buddy) [registrator.cpp:52-68](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/registrator.cpp#L52-L68) [__init__.py:707-741](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L707-L741).
2. The printer shows the code. The user enters it in Connect (web: *Add printer*, or `POST /app/printers {code,…}` in [REST](Prusa-Connect-API-REST#printers)). PrusaLink also offers the URL `{server}/add-printer/connect/{printer_type}/{code}[?name=…&location=…]` [connection.py:18-34](https://github.com/prusa3d/Prusa-Link/blob/c453996d50fe176b352b8164ac7b0a6520f918de/prusa/link/web/connection.py#L18-L34).
3. **`GET /p/register`** with header **`Code: <code>`**, polled every **5 s** (Buddy) [registrator.cpp:46](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/registrator.cpp#L46) or **1 s** (SDK; the code expires after **30 min**) [models.py:18](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/models.py#L18):
   * `202 Accepted` (or `204` in Buddy): not confirmed yet. A Buddy comment says "Accepted is what the docs say", so internal docs exist [registrator.cpp:204-225](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/registrator.cpp#L204-L225).
   * `200 OK`: response header **`Token: <printer token>`** (≤20 chars) [printer.hpp:196](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/printer.hpp#L196). Save it; this is the permanent credential.

"Unregistering" in PrusaLink only blanks the token locally. There is no HTTP call [connection.py:136-150](https://github.com/prusa3d/Prusa-Link/blob/c453996d50fe176b352b8164ac7b0a6520f918de/prusa/link/web/connection.py#L136-L150).

## 4. Request headers after registration

| Header | Buddy | SDK | Notes |
|---|---|---|---|
| `Fingerprint` | ✓ (16 chars) | ✓ | |
| `Token` | ✓ | ✓ | Printer token. Connect can replace it with the `SET_TOKEN` command. |
| `Timestamp` | – | ✓ | Epoch seconds as a float with 0.1 s precision. This is when the item was queued, not when it was sent [util.py:15-19](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/util.py#L15-L19) |
| `User-Agent` | – | `Prusa-Connect-SDK-Printer/<ver>` | |
| `User-Agent-Printer` | – | `str(printer_type)`, e.g. `1.3.1` | [__init__.py:269-288](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L269-L288) |
| `User-Agent-Version` | – | Firmware/software version | |
| `Clock-Adjusted` | – | `1`, sent once after wall-clock vs. monotonic time drifts ≥1 s | [clock.py:17-35](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/clock.py#L17-L35) |

**Status handling.** `401` or `403` means auth error. Buddy treats `400` as "refused fast", and `408/429/503/504` as temporary [connect.cpp:759-783](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L759-L783). The SDK marks the token bad on `403` but does not clear it.

## 5. Transport A: WebSocket (Buddy)

### Handshake

```http
GET /p/ws HTTP/1.1
Connection: upgrade
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: …
Sec-WebSocket-Protocol: prusa-connect
Fingerprint: …
Token: …
```

* Expect `101 Switching Protocols` with `Sec-WebSocket-Protocol: prusa-connect` [connect.cpp:151-189](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L151-L189) [connect.cpp:559-637](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L559-L637).
* Any other status: `400` means internal error, `401`/`403` auth error, anything else server error.

### Frames from the printer to the server

Each message is a single JSON text message; it may be split across continuation frames [connect.cpp:639-680](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L639-L680):

| Message | How to recognise it |
|---|---|
| Telemetry | No `event` key; the last key is `state` |
| Event | Has `"event":"<NAME>"`, always the last key |
| Inline-transfer chunk request | `{"transfer":"inline", …}` (§10) |

* The printer sends a WS **ping after 15 s of silence** and answers server pings [connect.cpp:49-50](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L49-L50).
* In WS mode, telemetry goes out at least every 15 s [planner.cpp:96-113](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L96-L113).

### Frames from the server to the printer

Every message is **1 type byte + 8 hex digits (32-bit id, no `0x`) + payload** [connect.cpp:357-557](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L357-L557):

| Type | Meaning | The id is | Payload |
|---|---|---|---|
| `J` | JSON command | `command_id` | `{"command":"…","args":[…],"kwargs":{…}}` |
| `G` | G-code | `command_id` | Raw G-code lines |
| `F` | "Forced" G-code (allowed during a print). Buddy does not distinguish it from `G` yet. | `command_id` | Raw G-code |
| `D` | Debug text. Logged and discarded. | – | Text |
| `T` | File-transfer chunk | `file_id` | Raw bytes |

A command must fit in 512 bytes. Larger ones get `REJECTED` with "Oversized command" [connect.cpp:198](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L198).

Example: `J0000002a{"command":"PAUSE_PRINT","kwargs":{}}` is command 42.

## 6. Transport B: HTTP polling (SDK, and legacy Buddy builds)

* **`POST /p/telemetry`** with the telemetry JSON.
* **`POST /p/events`** with an event JSON. Only the response status matters.
* Response to telemetry:
  * `204`: nothing to do.
  * `200`: a header **`Command-Id: <uint32>`** plus a body, which is either:
    * `Content-Type: application/json` → a command object, or
    * `Content-Type: text/x.gcode` (Buddy also accepts `text/x-gcode`) → raw G-code. The SDK honours **`Force: 1`**, which allows it while printing.
    * A missing or bad `Command-Id` → `REJECTED` "Invalid Command-Id header" [__init__.py:647-705](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L647-L705) [connect.cpp:692-784](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L692-L784).
* **[I]** Connect keeps returning the pending command until it sees the acknowledgement event. The SDK de-duplicates by `command_id` and re-sends the last state for repeats [command.py:65-84](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/command.py#L65-L84).

## 7. Telemetry

Telemetry is a flat JSON object with `state` always present. Connect merges partial telemetry **[I]**: PrusaLink only sends keys that changed, plus a full set every 5 min.

### Buddy fields [render.cpp:123-307](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/render.cpp#L123-L307)

```jsonc
{
  // only while a transfer runs
  "transfer_id": 123, "transfer_transferred": 4096, "transfer_time_remaining": 30, "transfer_progress": 12.5,
  // only while a job exists
  "job_id": 42, "time_printing": 600, "time_remaining": 3000, "filament_change_in": 120, "progress": 17,
  // "full" telemetry only (every change-set, and at least every 5 min)
  "temp_bed": 60.0, "target_bed": 60.0, "speed": 100, "flow": 100,
  "temp_heatbreak": 45.0, "temp_psu": 40.0, "temp_ambient": 25.0,             // iX only
  "extruder_fs_state": "HAS_FILAMENT", "remote_fs_state": "NO_FILAMENT",      // iX only
  "enclosure": {"temp": 30, "fan_rpm": 0, "time_in_use": 0},                  // XL enclosure
  "chamber": {"temp": 35.2, "target_temp": 40, "fan_1_rpm": 0, "fan_2_rpm": 0,
              "fan_pwm_target": -1, "led_intensity": 100},                    // CORE One / L
  "axis_x": 0.0, "axis_y": 0.0,                                               // only when not printing
  "axis_z": 10.2,
  "tools": {
    "0": {"type": "FFF_PRINT_HEAD", "active": true, "nozzle_temp": 215.0, "nozzle_target_temp": 215,
          "heatbreak_fan_rpm": 5000, "print_fan_rpm": 3000,
          "feeder": {"mmu_progress_code": 0, "mmu_command_in_progress": "L"},  // MMU only
          "consumed_weight": null, "odometer_id": 1, "odometer_e": 12345},     // ANFC / filament-tracker builds
    "1": null                                                                  // disabled tool (INDX/XL)
  },
  "command_id": 7,   // a background G-code command is still running
  "dialog_id": 5,    // an on-screen dialog is open
  "state": "PRINTING"
}
```

* **Tool keys** are 0-based strings. With an MMU, `"0"` is the head and `"0.0"`…`"0.4"` are feeder slots (`"type": "FFF_FEEDER_SLOT"`) [tools.cpp:20-47](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/tools.cpp#L20-L47).
* **Cadence (Buddy):** every 5 s while printing or busy, at least every 15 s otherwise, never faster than every 2 s; a full send every 5 min [planner.cpp:93-120](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L93-L120).

### PrusaLink fields (MK3 era) [model_classes.py:39-72](https://github.com/prusa3d/Prusa-Link/blob/c453996d50fe176b352b8164ac7b0a6520f918de/prusa/link/printer_adapter/structures/model_classes.py#L39-L72)

* Temperatures: `temp_nozzle`, `temp_bed`, `target_nozzle`, `target_bed`
* Axes: `axis_x/y/z`
* Fans: `fan_extruder`, `fan_hotend`, `fan_print`, and `target_fan_*`
* Job: `progress`, `time_printing`, `time_remaining`, `inaccurate_estimates`
* Other: `flow`, `speed`, `filament`, `material`, `odometer_x/y/z/e`, `total_filament`, `total_print_time`, `filament_change_in`
* MMU: `slot` = `{"active":1,"state":5,"progress":0,"command":"L1","1":{"material":"PLA","temp":215.0,…},…}`

The SDK adds `command_id`, `job_id` and the `transfer_*` fields by itself [__init__.py:340-349](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L340-L349).

## 8. Events

Envelope: `{event, [source], [data], [command_id], [job_id], [transfer_id], [reason], [machine_reason], [dialog_id], state}` [render.cpp:309-858](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/render.cpp#L309-L858) [models.py:148-163](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/models.py#L148-L163).

* Buddy omits `source`; the SDK always sends it (`CONNECT`, `WUI`, `FIRMWARE`, …).
* `reason` is free text. Buddy adds a machine-readable `machine_reason`: `TRANSFER_IN_PROGRESS`, `FILE_EXISTS`, `STORAGE_FAILURE`, `NOT_READY` or `NETWORK_FAILURE` [planner.cpp:298-320](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L298-L320).

| Event | Sent when | Key fields (`data` unless noted) | Who |
|---|---|---|---|
| `INFO` | On connect, after 10 s offline, and on `SEND_INFO` | See below | both |
| `ACCEPTED` | Command queued (e.g. G-code) | top-level `command_id` | both |
| `REJECTED` | Command refused | top-level `command_id`, `reason`. SDK adds `data.actual_command_id` when busy | both |
| `FINISHED` | Command done | `command_id`; any extra handler data | both |
| `FAILED` | Command failed | `reason`, `data.error` (SDK) | both |
| `STATE_CHANGED` | State/dialog change, `SET_PRINTER_READY`, `SEND_STATE_INFO` | Buddy: `code` (5-digit Prusa error code), `title`, `text`, `buttons:["Continue","Retry",…]`, plus top-level `dialog_id` | both |
| `JOB_INFO` | `START_PRINT`, `SEND_JOB_INFO` | `state` (`PRINTING`/`PAUSED`, or `FIN_OK`/`FIN_STOPPED` for the last 2 jobs), `size`, `m_timestamp`, `display_name`, `path`, `start_cmd_id`. SDK adds `time_printing`, `time_remaining`, `progress`, `from_sd`, `path_incomplete`, `mbl` | both |
| `FILE_INFO` | `SEND_FILE_INFO` | `preview` (base64 thumbnail), G-code metadata keys, `size`, `m_timestamp`, `read_only`, `display_name`, `type`, `path`. For a folder: `children[]`, `file_count` | both |
| `TRANSFER_INFO` | `SEND_TRANSFER_INFO`, download start | `type`, `size`, `transferred`, `progress`, `time_remaining`, `time_transferring`, `path`, `start_cmd_id`; SDK also `url`, `to_print` | both |
| `TRANSFER_FINISHED` / `_STOPPED` / `_ABORTED` | A transfer ended | `start_cmd_id`; SDK also `path`; `reason` on abort | both |
| `FILE_CHANGED` | A file was added, removed or changed | `free_space`, `new_path` / `old_path`, `rescan`, `file:{type,name,size,m_timestamp}` | both |
| `CANCELABLE_CHANGED` | The cancel-object list changed | `objects:[{id,canceled}]` | Buddy |
| `MEDIUM_INSERTED` / `MEDIUM_EJECTED` | SD/USB inserted or removed | `root`, `files` (legacy tree) | SDK |
| `MESH_BED_DATA` | MBL finished | `mbl: [floats]` | SDK |
| `SLOT_EVENT` | MMU error | `code: "04xxx"` | SDK |

**`INFO` data, Buddy** [render.cpp:387-613](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/render.cpp#L387-L613):
* Identity: `firmware`, `printer_type`, `sn`, `fingerprint`, `appendix:false`
* `transfer_paused`
* `api_key`: the printer's **PrusaLink password**, sent only if one is set
* `storages:[{mountpoint:"/usb",type:"USB",read_only,free_space,is_sfn:true}]`
* `network_info:{lan_mac,lan_ipv4,wifi_ssid,wifi_mac,wifi_ipv4,hostname}`
* `tools`, keyed by tool:
  * `type:"FFF_PRINT_HEAD"`
  * `features:{nozzle_diameter,nozzle_hardened,nozzle_high_flow}`
  * `feeder:{type:"MMU",model:"MMU3",base_model:"MMU3",slot_count}`
  * `material_package_instance:{class,uuid,actual_netto_full_weight,package:{class,uuid,nominal_netto_full_weight,material:{class,uuid,abbreviation,primary_color:{color_rgba},tags:["abrasive","filtration_recommended"],properties:{min/max_print_temperature,preheat_temperature,heatbreak_temperature,min/max/chamber_temperature,min/max_bed_temperature}}}}`
* `enclosure:{…}`, `addon_power`, `tool_count`

A `null` tool removes it; Connect *merges* INFO.

**`INFO` data, SDK** [__init__.py:389-430](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L389-L430):
* Identity: `type`, `version`, `subversion` (ints), `firmware`, `sdk`, `sn`, `fingerprint`
* `network_info` (as Buddy, plus IPv6, `username`, `digest`)
* `api_key`
* `files` (legacy tree)
* `mbl`, `sheet_settings`, `active_sheet`
* `mmu:{enabled,version}`, `slots`
* PrusaLink adds `nozzle_diameter` and `prusa_link`

**G-code metadata in `FILE_INFO`.** Buddy sends every `; key = value` comment from the G-code header. Known keys are typed: `estimated_print_time`, `layer_height`, `filament used [mm]`, `bed_temperature`, `ironing`, `support_material`, … [render.cpp:902-933](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/render.cpp#L902-L933). The SDK uses gcode-metadata and the raw PrusaSlicer key names [metadata.py:521-595](https://github.com/prusa3d/gcode-metadata/blob/7d8f25dfa21b1a1d61cc2a0ee70cb00281a80e7f/gcode_metadata/metadata.py#L521-L595).

## 9. Commands (server → printer)

Format: `{"command":"NAME","args":[…],"kwargs":{…}}`. Only **`kwargs`** is read; `args` is legacy [command.cpp:285](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L285). Paths are `/usb/…` on Buddy and `/<storage name>/…` on PrusaLink.

| Command | kwargs | Reply | Buddy | SDK/Link |
|---|---|---|---|---|
| `SEND_INFO` | – | `INFO` | ✓ | ✓ |
| `SEND_STATE_INFO` | – | `STATE_CHANGED` | ✓ | ✓ |
| `SEND_JOB_INFO` | `job_id` | `JOB_INFO` | ✓ | ✓ |
| `SEND_FILE_INFO` | `path` (or `path_sfn`) | `FILE_INFO` | ✓ | ✓ |
| `SEND_TRANSFER_INFO` | (`transfer_id`) | `TRANSFER_INFO` | ✓ | ✓ |
| `START_PRINT` | `path`/`path_sfn`, optional `tool_mapping: {"<gcode tool, 1-based>": [<physical tool, 1-based>, …]}` | `JOB_INFO` + `start_cmd_id` (Buddy), `FINISHED` (Link) | ✓ | ✓ |
| `PAUSE_PRINT` / `RESUME_PRINT` / `STOP_PRINT` | – | `FINISHED` or `REJECTED` | ✓ | ✓ |
| `SET_PRINTER_READY` / `CANCEL_PRINTER_READY` | – | `STATE_CHANGED`/`FINISHED` | ✓ | ✓ |
| `SET_IDLE` | – | `FINISHED` | ✓ | |
| `GCODE` | `gcode` (str) | `FINISHED`/`FAILED` | (via `G`/`F` frames) | ✓ |
| `DELETE_FILE` | `path` | `FINISHED` | ✓ | ✓ |
| `DELETE_FOLDER` (`DELETE_DIRECTORY`) | `path`, `force` (Link: recursive) | `FINISHED` | ✓ | ✓ |
| `CREATE_FOLDER` (`CREATE_DIRECTORY`) | `path` | `FINISHED` | ✓ | ✓ |
| `START_CONNECT_DOWNLOAD` (Buddy alias `START_INLINE_DOWNLOAD`) | `path`, `team_id`, `hash`, `orig_size` (Buddy); `printing`, `selecting` (SDK) | `FINISHED`/`TRANSFER_INFO` | ✓ | ✓ |
| `START_URL_DOWNLOAD` | `path`, `url`, `printing`, `selecting` | `TRANSFER_INFO` | | ✓ |
| `START_ENCRYPTED_DOWNLOAD` | `path`, `key` (32 hex), `iv` (32 hex), `orig_size`, `port` | | HTTP-mode builds only | |
| `STOP_TRANSFER` | (`transfer_id`) | `FINISHED` | ✓ | ✓ |
| `SET_TOKEN` | `token` (≤20 chars) | | ✓ | |
| `RESET_PRINTER` / `RESET` | – | (priority command in the SDK) | ✓ | ✓ |
| `DIALOG_ACTION` | `dialog_id`, `button` (e.g. `"Continue"`; see [enums](Prusa-Connect-API-Enums#dialog-buttons)) | | ✓ | stub |
| `SET_VALUE` | One property per command: `hostname`, `tools.N.nozzle_diameter`, `tools.N.hardened`, `tools.N.high_flow`, `chamber.target_temp`, `chamber.fan_pwm_target`, `chamber.led_intensity`, `addon_power`, `enclosure_enabled`, `enclosure_printing_filtration`, `enclosure_postprint`, `enclosure_postprint_filtration_time` | | ✓ | not implemented |
| `CANCEL_OBJECT` / `UNCANCEL_OBJECT` | `id` | | ✓ | |
| `LOAD_FILAMENT` / `UNLOAD_FILAMENT` | `bed_temperature`, `nozzle_temperature` | | | ✓ |
| `UPGRADE` | – | | | ✓ (pip upgrade) |
| `SLOT_ACTION` | ? | `REJECTED` "Not Implemented" | | stub |

Sources: [command.cpp:160-210](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L160-L210), [planner.cpp:665-800](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L665-L800), [const.py:119-153](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/const.py#L119-L153), [__init__.py:389-617](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L389-L617).

Example commands taken from Buddy's unit tests [command.cpp:118](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/tests/unit/connect/command.cpp#L118):

```json
{"command":"START_PRINT","kwargs":{"path":"/usb/x.gcode","tool_mapping":{"1":[2,3],"3":[4,5,1]}}}
{"command":"SET_VALUE","kwargs":{"tools.0.nozzle_diameter":0.6}}
{"command":"START_INLINE_DOWNLOAD","kwargs":{"path":"/usb/whatever.gcode","team_id":42,"hash":"abcdef","orig_size":1024}}
```

**Command lifecycle (SDK).** The printer runs one command at a time:
1. On accept it sends `ACCEPTED` immediately.
2. While the command runs, telemetry carries its `command_id`.
3. When it ends, the printer sends one of `FINISHED`, `FAILED` or `REJECTED`.
* If a different command arrives meanwhile, it gets `REJECTED` "Another command is running" [command.py:46-185](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/command.py#L46-L185).
* `RESET_PRINTER` pre-empts whatever is running.

## 10. Getting files onto the printer

Connect identifies a file in its cloud storage by **`(team_id, hash)`**.

**Buddy, WebSocket "inline" transfer** [render.cpp:106-121](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/render.cpp#L106-L121) [download.hpp:204-230](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/transfers/download.hpp#L204-L230):
1. Server: `J…{"command":"START_CONNECT_DOWNLOAD","kwargs":{"path":"/usb/foo.bgcode","team_id":1234,"hash":"…","orig_size":5678901}}`
2. Printer: `{"transfer":"inline","hash":"…","team_id":1234,"transfer_id":99,"chunk":4096,"file_id":7,"start":0,"end":4096}`
3. Server: `T00000007<raw bytes>`
4. Steps 2–3 repeat until done; then `TRANSFER_FINISHED` and `FILE_CHANGED`.

**SDK, HTTP download** [__init__.py:464](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L464) [download.py:399-446](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/download.py#L399-L446):
* Request: `GET /p/teams/{team_id}/files/{hash}/raw` with the printer headers.
* Response: must be `200`. `Content-Type` must be one of `text/plain`, `text/x.gcode`, `application/binary`, `application/octet-stream`.
* `transfer_id` is a random 32-bit number generated by the printer.
* For `START_URL_DOWNLOAD` to a non-Connect host, only `User-Agent` is sent.

**Legacy Buddy HTTP mode, encrypted** [planner.cpp:186-206](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L186-L206) [download.cpp:206-221](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/transfers/download.cpp#L206-L221):
* Request: `GET /f/<iv as hex>/raw` with `Content-Encryption-Mode: AES-CTR` and `Range: bytes=N-`.
* The body is AES-CTR encrypted with the `key` from the command.

## 11. Cameras attached to a printer

`POST /p/camera` registers a camera with the **printer's** `Token` + `Fingerprint`, and the response header `Token` is the camera token. Details on the [Cameras](Prusa-Connect-API-Cameras) page.

---
Pages: [Overview](Prusa-Connect-API) · [Authentication](Prusa-Connect-API-Authentication) · **Printer protocol** · [REST](Prusa-Connect-API-REST) · [GraphQL & MQTT](Prusa-Connect-API-GraphQL-and-MQTT) · [Slicer integration](Prusa-Connect-API-Slicer-Integration) · [Cameras](Prusa-Connect-API-Cameras) · [Enums](Prusa-Connect-API-Enums)
