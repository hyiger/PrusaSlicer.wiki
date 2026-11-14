# Prusa Connect API: enums and identifiers

← Back to [Prusa Connect API overview](Prusa-Connect-API)

## Printer types

On the wire, `printer_type` is `"TYPE.VERSION.SUBVERSION"`. The printer sends it in `/p/register` and `INFO`; REST returns it on the printer object and from `/app/printer-types`. Sources for the columns:

* **Connect name:** the web app's type map, `web:main-*.js`.
* **Firmware `id_str`** and **USB PID:** [printer_model_data.hpp](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/include/common/printer_model_data.hpp).
* **PrusaSlicer `model`:** the `model` field in `/slicer/v2/printers` and in PrusaSlicer's vendor presets.

| `printer_type` | Connect name | Firmware `id_str` | PrusaSlicer `model` | USB PID |
|---|---|---|---|---|
| 1.2.5 / 1.2.6 | MK25 / MK25S | – | MK2.5 / MK2.5S | – |
| 1.3.0 / 1.3.1 | MK3 / MK3S | MK3 / MK3S | MK3 / MK3S | – |
| 1.3.5 / 1.3.6 | MK35 / MK35S | MK3.5 / MK3.5S | MK3.5 | 23 / 28 |
| 1.3.9 / 1.3.10 | MK39 / MK39S | MK3.9 / MK3.9S | MK3.9 / MK3.9S | 21 / 27 |
| 1.4.0 / 1.4.1 | MK4 / MK4S | MK4 / MK4S | MK4 / MK4S | 13 / 26 |
| 2.1.0 | MINI | MINI | MINI | 12 |
| 3.1.0 / 3.1.1 | XL / XL_PLUS | XL / XLP | XL / XLP | 17 / 41 |
| 4.1.0 | IX | iX | – | 16 |
| 5.1.0 / 5.1.1 | SL1 / SL1S | (XL dev kit, see note) | SL1 / SL1S | (17) |
| 5.2.0 | M1 | – | – | – |
| 6.1.0 | HT90 | – | – | – |
| 6.2.0 / 6.2.1 | DELTIQ_2 / DELTIQ_2_PLUS | – | – | – |
| 7.1.0 | CORE_ONE | COREONE | COREONE | 31 |
| 7.2.0 | CORE_ONE_OAK | COREONEOAK | COREONEOAK | 38 |
| 7.10.0 | CORE_ONE_INDX | COREONEINDX | COREONE_INDX | 36 |
| 8.1.0 | CORE_ONE_L | COREONEL | COREONEL | 35 |
| 8.10.0 | CORE_ONE_L_INDX | COREONEL-INDX | – | 37 |
| 9.1.0 / 10.1.0 / 11.1.0 / 12.1.0 | NEXT / SLX / CX / WX | – | – | – |

**[verified] `GET /app/printer-types` (November 2026)** returns 21 types:
* 1.2.5, 1.2.6, 1.3.0, 1.3.1, 1.3.5, 1.3.6, 1.3.9, 1.3.10, 1.4.0, 1.4.1
* 2.1.0, 3.1.0, 3.1.1
* 5.1.0, 5.1.1, 5.2.0
* 6.1.0
* 7.1.0, 7.10.0, 7.2.0, 8.1.0

The display names look like "Prusa CORE One INDX", "Original Prusa SL1" and "Prusa XL+".

**Not** returned, although the web app's type map knows them: 4.1.0 (iX), 6.2.x (DELTIQ), 8.10.0 (CORE One L INDX), and 9.1.0–12.1.0.

**Notes:**
* **Identifier collision:** the Buddy **XL dev-kit** build uses `{5,1,0}` [printer_model_data.hpp:102-108](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/include/common/printer_model_data.hpp#L102-L108). **[verified]** Connect's live type list maps `5.1.0` to "Original Prusa SL1".
* **Two model fields in REST:** a REST printer carries `printer_type` / `fw_printer_type` (numeric, e.g. `7.10.0`) and `printer_model`. The latter is the slicer-style legacy id (e.g. `COREONE_INDX8T`), not the Connect name.
* **PrusaSlicer matching:** PrusaSlicer does not use these numeric ids. It matches printers by `model` + `base_model` + `tool_count` + feeder (see [Slicer integration](Prusa-Connect-API-Slicer-Integration)).
* **Python SDK names:** the SDK names only the old types: `I3MK25`, `I3MK25S`, `I3MK3`, `I3MK3S`, `SL1`, `SL1S`, `M1`, `HT90` [const.py:47-60](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/const.py#L47-L60).

## Printer state

| Source | Values |
|---|---|
| Buddy firmware (sent by the printer) | `IDLE`, `BUSY`, `READY`, `PRINTING`, `PAUSED`, `FINISHED`, `STOPPED`, `ERROR`, `ATTENTION`, `UNKNOWN` [printer_state.cpp:625-648](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/state/printer_state.cpp#L625-L648) |
| Python SDK (sent by the printer) | `IDLE`, `BUSY`, `PRINTING`, `PAUSED`, `FINISHED`, `STOPPED`, `ERROR`, `ATTENTION`, `READY` [const.py:24-34](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/const.py#L24-L34). `PREPARED` was removed in 0.7.0 |
| Connect web app (`printer_state` / `connect_state`) | The above plus `OFFLINE`, `PREPARED`, `MANIPULATING`, `UNKNOWN`. "Printing-like" = `PRINTING`, `PAUSED`, `ATTENTION`. **[verified]** `MANIPULATING` and `UNKNOWN` appear in live `supported-commands` state lists |
| PrusaSlicer (`connect_state`, MQTT `state`) | `OFFLINE`, `PRINTING`, `PAUSED`, `STOPPED`, `IDLE`, `FINISHED`, `READY`, `ATTENTION`, `BUSY`, `ERROR` |

`READY` means "IDLE, and a user confirmed the bed is clear". It is set by `SET_PRINTER_READY` and cleared when a print starts. Connect only auto-starts queued jobs on a ready printer **[I]**.

## Job states and tags

* **Job `state`:** `PRINTING`, `PAUSED`, `FIN_OK`, `FIN_STOPPED`, `FIN_ERROR`, `FIN_HARVESTED`, `UNKNOWN`. The community also reports `FINISHED` and `FIN_UNKNOWN`.
* **Buddy `JOB_INFO` state:** `PRINTING`, `PAUSED`, `FIN_OK`, `FIN_STOPPED`.
* **Failure tags** (`PATCH …/jobs/{id}`): `IGNORED`, `CLOGGED_NOZZLE`, `NON_ADHERENT_BED`, `UNDER_EXTRUSION`, `OVER_EXTRUSION`, `STRINGING_OR_OOZING`, `GAPS_IN_THIN_WALLS`, `OVERHEATING`, `LAYER_SHIFTING`, `SPAGHETTI_MONSTER`, `LAYER_SEPARATION`, `WARPING`, `POOR_BRIDGING`, `OTHER`.

## Events and sources

* **Events:** `INFO`, `ACCEPTED`, `REJECTED`, `FINISHED`, `FAILED`, `STATE_CHANGED`, `JOB_INFO`, `FILE_INFO`, `FILE_CHANGED`, `TRANSFER_INFO`, `TRANSFER_FINISHED`, `TRANSFER_STOPPED`, `TRANSFER_ABORTED`, `CANCELABLE_CHANGED` (Buddy), `MEDIUM_INSERTED`, `MEDIUM_EJECTED`, `MESH_BED_DATA`, `SLOT_EVENT` (SDK). REST also reports `VALUE_CHANGED`. See [printer protocol §8](Prusa-Connect-API-Printer-Protocol#8-events).
* **Server-side event catalog [verified]** (`GET /app/events`, 26 entries of `{event, desc}`): `EMIT`, `CREATED`, `ACCEPTED`, `REJECTED`, `FAILED`, `FINISHED`, `DELETED`, `EXPIRED`, `SKIPPED`, `INFO`, `MESSAGE`, `STATE_CHANGED`, `VALUE_CHANGED`, `INCIDENT`, `MESH_BED_DATA`, `MEDIUM_EJECTED`, `MEDIUM_INSERTED`, `FILE_CHANGED`, `FILE_INFO`, `JOB_INFO`, `TRANSFER_ABORTED`, `TRANSFER_STOPPED`, `TRANSFER_FINISHED`, `TRANSFER_INFO`, `CANCELABLE_CHANGED`, `REPORT_CREATED`. Besides the printer events, it has entries that look server-side **[I]**: command lifecycle (`CREATED`, `DELETED`, `EXPIRED`, `SKIPPED`), `INCIDENT`, `MESSAGE`, `EMIT`, `REPORT_CREATED`.
* **Event `source`** (SDK): `CONNECT`, `GUI`, `WUI`, `SERIAL`, `GCODE`, `MARLIN`, `FIRMWARE`, `HW`, `USER`, `SLOT`. REST command objects use `CONNECT_USER`.
* **`machine_reason`** (Buddy): `TRANSFER_IN_PROGRESS`, `FILE_EXISTS`, `STORAGE_FAILURE`, `NOT_READY`, `NETWORK_FAILURE`.

## Files, storage and transfers

* **File `type`:** `PRINT_FILE`, `FIRMWARE`, `FILE`, `FOLDER` [filename_type.cpp:47-61](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/common/filename_type.cpp#L47-L61). The SDK's legacy tree uses `DIR` / `FILE`.
* **Storage `type`:** `USB` (Buddy); `LOCAL`, `SDCARD`, `USB` (SDK). Web storage tabs: `prusa-link`, `sd-card`, `usb`, `local`, `connect`, `other`.
* **Transfer `type`:** `NO_TRANSFER`, `FROM_WEB` (URL), `FROM_CONNECT`, `FROM_PRINTER`, `FROM_SLICER`, `FROM_CLIENT` (local upload, e.g. PrusaLink), `TO_CONNECT`, `TO_CLIENT` [const.py:156-165](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/const.py#L156-L165). Buddy emits only `FROM_CONNECT`, `FROM_CLIENT` and `NO_TRANSFER` [monitor.cpp:238-248](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/transfers/monitor.cpp#L238-L248).
* **REST states:** transfer `TRANSFERING` (sic), `PAUSED`; upload `INITIATED`, `UPLOADING`.
* **Firmware update phase:** `DOWNLOAD_REQUESTED`, `DOWNLOADING`, `READY_TO_INSTALL`, `INSTALLING`, `ERROR`.

## Tools and materials

* **Tool keys:** `"0"`, `"1"`, … for heads (0-based) and `"0.0"`…`"0.4"` for MMU slots, in Buddy telemetry, `INFO` and `/slicer/v2/printers`. PrusaSlicer 2.9's v1 API used 1-based `"1"` and `"1.1"`.
* **Tool `type`:** `FFF_PRINT_HEAD` and `FFF_FEEDER_SLOT` from the printer; `PRINT_HEAD` and `FEEDER` in `/slicer/v2/printers`.
* **Feeder:** `type:"MMU"`, `model` / `base_model` `"MMU3"`; PrusaSlicer also knows MMU2S/MMU2.
* **Material tags:** `abrasive`, `filtration_recommended`.
* **Filament sensor (iX):** `NOT_INITIALIZED`, `NOT_CALIBRATED`, `HAS_FILAMENT`, `NO_FILAMENT`, `NOT_CONNECTED`, `DISABLED`.
* **Warehouse write-off reasons:** `CONSUMED`, `DEFECTIVE`, `LOST`, `EXPIRED`, `DAMAGED`, `OTHER`.

## Dialog buttons

`DIALOG_ACTION {dialog_id, button}` and the `buttons` list in `STATE_CHANGED` use Buddy's `Response` enum names verbatim [general_response.cpp:6-60](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/common/general_response.cpp#L6-L60):

`Abort`, `Abort_invalidate_test`, `Adjust`, `All`, `Always`, `Back`, `Calibrate`, `Cancel`, `Help`, `Change`, `Continue`, `Cooldown`, `Details`, `Disable`, `Done`, `Finish`, `FS_disable`, `Ignore`, `Left`, `Load`, `MMU_disable`, `Never`, `Next`, `No`, `NotNow`, `Ok`, `Pause`, `Print`, `Purge_more`, `Quit`, `Reheat`, `Replace`, `Remap`, `Remove`, `Restart`, `Resume`, `Retry`, `Right`, `Skip`, `Slowly`, `SpoolJoin`, `Stop`, `Unload`, `Yes`, `Heatup`, `Postpone5Days`, `Docks4`, `Docks8`, `Other`, `Empty`

## Notifications

`FILAMENT_CHANGE_IN`, `FW_UPDATE`, `LINK_UPDATE`, `INCIDENT_OFFLINE`, `INCIDENT_OTHER`, `INVITATION`, `JOB_FINISHED`, `PRINTER_ATTENTION`, `PRINTER_ERROR`, `PRINTER_PAUSED`, `PRINTER_PRINTING`, `PRINTER_RESUMED`, `TEST_NOTIFICATION`, `TRANSFER_ABORTED`

---
Pages: [Overview](Prusa-Connect-API) · [Authentication](Prusa-Connect-API-Authentication) · [Printer protocol](Prusa-Connect-API-Printer-Protocol) · [REST](Prusa-Connect-API-REST) · [GraphQL & MQTT](Prusa-Connect-API-GraphQL-and-MQTT) · [Slicer integration](Prusa-Connect-API-Slicer-Integration) · [Cameras](Prusa-Connect-API-Cameras) · **Enums**
