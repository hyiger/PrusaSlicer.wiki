# Prusa Connect API: user REST API (`/app/*`)

This is the API the Connect web app uses. Base URL: `https://connect.prusa3d.com`. Auth: `Authorization: Bearer <Prusa Account JWT>`. See [Authentication](Prusa-Connect-API-Authentication).

← Back to [Prusa Connect API overview](Prusa-Connect-API) · Label key: **[O]** observed, **[I]** inferred, **[verified]** confirmed against a live account, **[S]** consistent with Prusa's self-hosted Connect server source ([prusa3d/prusa-connect](https://github.com/prusa3d/prusa-connect) v0.1.0-beta.1)

## Sources and how these were found

**Path templates.** The web app (`connect-app@2026.44`, commit `7cd236b3`) is built with `openapi-fetch`, so even the minified bundle contains **literal OpenAPI path templates** such as `/app/printers/{printer_uuid}/queue`.
* Every path on this page was seen that way **[O]**, unless it is marked "community".
* Request bodies and query params are **[O]** where a call site shows them.
* Citations like `web:api-aiH6xMA_.js` name chunks of `https://connect.prusa3d.com/assets/`. The chunk hashes change with each deploy.
* No source maps are published.

**Community material used to fill in shapes:**
* [dcode/python-prusa-connect-sdk-client](https://github.com/dcode/python-prusa-connect-sdk-client): captured-traffic notes and an inferred OpenAPI (`data/openapi.json`).
* [BogdanStamenovic/prusa-connect](https://github.com/BogdanStamenovic/prusa-connect)
* [nomadsgalaxy/Prusa-Connect-Touch](https://github.com/nomadsgalaxy/Prusa-Connect-Touch)
* [Posiitron/PrusaConnect-PrintHistoryDownloader](https://github.com/Posiitron/PrusaConnect-PrintHistoryDownloader)

**Common conventions:**
* **Pagination:** `limit` and `offset` query params. List responses include `pager:{limit,offset,total}`.
* **Sorting:** `sort_by=+field,-field`.
* **Errors:** `{"message":"…","code":"UNAUTHORIZED"}`-style JSON (community-reported).

---

## Session and user

| Method | Path | Notes |
|---|---|---|
| GET | `/app/login` | Current user, as `{user:{…}}`. Also used as an "am I logged in" probe. `web:api-aiH6xMA_.js` |
| POST / PATCH | `/app/login` | Legacy login / user preferences **[I]** |
| PUT | `/app/login/password` | |
| POST | `/app/logout` | |
| POST | `/app/register` | Called once after the first OAuth login, with Bearer only `web:jwt-DkO1I18g.js` |
| GET | `/app/config` | **Public.** Returns `auth.backends`, the legacy `client_id`, and limits: `max_upload_size` 2147483647, `max_snapshot_size` 16000000, `max_preview_size` 4000000 |
| GET | `/version.json` | **Public.** `{commit,version,date}` |

## Printers

| Method | Path | Params / body | Response / notes |
|---|---|---|---|
| GET | `/app/printers` | `limit`, `offset`, `team_id[]`, `group_id`, `state_include[]`, `sort_by` (`state`, `name`, `type`, `location`, `remaining_time`) | `{printers:[Printer], pager:{limit,offset,total,sort_by}}`. **[verified]** The list omits the secrets and some detail fields (see below), and adds `disabled`, `job_queue_count`, `printer_type_compatible`. |
| POST | `/app/printers` | `{code, name?, location?, team_id, printer_type?}` | Finishes registration using the code the printer shows ([printer protocol §3](Prusa-Connect-API-Printer-Protocol#3-registration-pregister)) |
| GET | `/app/registrations/{code}` | | State: `NOT_FOUND` / `EXPIRED` / `COMPLETED` / `OTHER` |
| GET | `/app/printers/{printer_uuid}` | | Printer, full detail |
| PATCH | `/app/printers/{printer_uuid}` | Any of `name`, `location`, `team_id` (moves the printer to another team), `is_beta` | |
| DELETE | `/app/printers/{printer_uuid}` | | |
| GET | `/app/printer-types` | | `{printer_types:[{id:"1.4.0",type,version,subversion,name,parameters{…ranges},decision_maker,max_filename,fw_device_type_id,support{…}}]}`. **[verified]** 21 types are returned (see [enums](Prusa-Connect-API-Enums#printer-types)). |
| GET | `/app/printers/{uuid}/supported-commands` | | `{commands:[{command,args:[{name,type,required,unit,…}],description,executable_from_state:[…],duplicates_allowed}]}`. The UI uses this to decide which controls to show. **[verified]**: [full list for a CORE One INDX below](#supported-commands-live-example) |
| GET | `/app/printers/{uuid}/storages` | | **[verified]** `{storages:[{mountpoint,name,free_space,type,is_sfn,read_only,file_count}]}`, e.g. `type:"USB"` on Buddy printers |
| GET | `/app/printers/{uuid}/telemetry` | `from`, `to`, `granularity` (s), `fields[]` (e.g. `temp_nozzle`, `temp_bed`, `fan_print`, `chamber_temp`) | Time series |
| GET | `/app/printers/{uuid}/events` | `limit`, `offset`, `event` (`STATE_CHANGED`, `VALUE_CHANGED`, …), `from`, `to` | `{events:[{server_time,event,source,state,command,command_id,transfer_id,created}],pager}` |
| GET | `/app/events` | | **[verified]** Not an event log: a catalog of the 26 event types, `[{event, desc}]` (see [enums](Prusa-Connect-API-Enums#events-and-sources)) |
| GET | `/app/printers/{uuid}/firmware`, `/app/firmwares` | | Firmware status and available files **[I]** |
| DELETE | `/app/printers/{uuid}/fingerprint` | | Clears a fingerprint-mismatch incident |
| DELETE | `/app/printers/{uuid}/flags/{flag_name}` | | Clears a printer flag/incident |
| GET, POST | `/app/printers/groups` | | Printer groups |
| DELETE | `/app/printers/groups/{group_id}` | | |
| GET | `/app/printers/groups/{group_id}/printers` | | |
| POST, DELETE | `/app/printers/{uuid}/groups/{group_id}` | | Add a printer to a group / remove it |

**Printer object, main fields [O]:**

* **Identity:** `uuid`, `name`, `location`, `sn`, `team_id`, `team_name`, `groups`, `owner`
* **State:** `printer_state`, `connect_state`, `state_reason`, `last_online`, `flags`, `disabled`
* **Model / firmware:** `printer_type` (`"1.4.0"`), `printer_model` (`"MK4"`), `printer_type_name`, `firmware`, `prusa_link`, `sdk`, `support{current,state,release}`, `is_beta`
* **Network:** `network_info{hostname,lan_ipv4,lan_mac,wifi_ipv4,wifi_mac,wifi_ssid}`
* **Live values:** `temp{temp_nozzle,target_nozzle,temp_bed,target_bed,…}`, `speed`, `flow`, `axis_x/y/z`, `nozzle_diameter`, `filament{material}`, `tools{…}`, `slot`, `chamber{temp,led_intensity}`, `cover_closed`
* **Current job:** `job_info{id,origin_id,path,display_name,hash,state,progress,time_printing,time_remaining,print_height,total_height,model_weight,weight_remaining,filament_change_in,preview_url,start}`
* **Other:** `transfer{type,…}`, `dialog_info`, `job_queue_count`
* **Permissions:** `rights_r/w/u`, `allowed_functionalities`
* **Keys:** `prusalink_api_key`, `prusaconnect_api_key` (the key for the [OctoPrint-compatible upload shim](Prusa-Connect-API-Slicer-Integration#octoprint-compatible-upload-shim)), and `api_key`

**List vs. detail [verified]:**
* **Detail only:** `GET /app/printers/{uuid}` returns these fields, which the list does not:
  * the secrets: `api_key`, `prusaconnect_api_key`, `prusalink_api_key`;
  * identity and network: `sn`, `network_info`, `organization_id`, `owner`, `groups`, `flags`;
  * live values: `axis_x`, `axis_y`, `chamber`, `flow`, `inaccurate_estimates`, `sheet_settings`, `state`, `time_delta`;
  * model and firmware: `fw_printer_type`, `support`, `is_beta`, `decision_maker`;
  * other: `appendix`, `max_filename`, `printable_extension`.
* **List only:** `disabled`, `job_queue_count`, `printer_type_compatible`.
* **`printer_model`** is the slicer-style "legacy" id (e.g. `COREONE_INDX8T` for an 8-tool INDX), and `printer_type` / `fw_printer_type` hold the numeric id (`7.10.0`).

## Commands (remote control)

| Method | Path | Body / params | Notes |
|---|---|---|---|
| **POST** | **`/app/printers/{uuid}/commands/sync`** | query `timeout`; body `{"command":"<NAME>","kwargs":{…}}` | **What the web UI uses.** Returns `{command:{id,state:"CREATED",command,received,source:"CONNECT_USER",kwargs}, event:{event:"FINISHED",…}}`. `web:useCommandMutation-*.js` |
| POST | `/app/printers/{uuid}/commands` | Same shape **[I]** | Asynchronous enqueue |
| GET | `/app/printers/{uuid}/commands` | | **[verified]** `{commands:[…]}`, the pending-command list (empty when nothing is queued) |
| DELETE | `/app/printers/{uuid}/commands` | | Clear all **[I]** |
| DELETE | `/app/printers/{uuid}/commands/{command_id}` | | Cancel one command |

The web UI shows a control only when the command's `executable_from_state` (from `supported-commands`) contains the printer's current state.

Command names the UI sends **[O]**:

| Command | kwargs |
|---|---|
| `PAUSE_PRINT`, `RESUME_PRINT`, `STOP_PRINT` | `{}` |
| `SET_PRINTER_READY`, `CANCEL_PRINTER_READY` | |
| `MOVE` | `{feedrate, x?, y?}` |
| `MOVE_Z`, `MOVE_E` | |
| `HOME` | `{axis}` |
| `DISABLE_STEPPERS` | |
| `SET_SPEED` | `speed` (10–200) |
| `SET_FLOW` | `flow` (10–150) |
| `SET_NOZZLE_TEMPERATURE`, `SET_HEATBED_TEMPERATURE` | |
| `SET_CHAMBER_TARGET_TEMP` | `chamber_target_temp` (0–90) |
| `SET_CHAMBER_LED_INTENSITY` | `chamber.led_intensity` (0–100) |
| `UNLOAD_FILAMENT` | `{filament, nozzle_temperature, bed_temperature, tool?}` |
| `SET_TOOL_NOZZLE_DIAMETER` | |
| `SET_TOOL_HIGH_FLOW` | `{tool_number, high_flow}` |
| `SET_TOOL_HARDENED` | `{tool_number, hardened}` |
| `CREATE_FOLDER`, `DELETE_FOLDER`, `DELETE_FILE` | `{path}` |
| `CANCEL_OBJECT` | `{object_id}` (community) |
| `MESH_BED_LEVELING` | |
| `FLASH` | `{path}` (community; **[S]** [flash.go:3-10](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/flash.go#L3-L10)) |
| `STOP_TRANSFER` | |
| `RESET_PRINTER` | |
| `SEND_JOB_INFO` | `origin_id` |

These are **Connect-level** command names. Connect turns many of them into printer-protocol commands, G-code or `SET_VALUE` before sending them to the printer. **[verified]** The argument names of the per-property commands are literally the firmware's `SET_VALUE` keys: for example, `SET_CHAMBER_LED_INTENSITY` takes `chamber.led_intensity`, and `SET_TOOL_HIGH_FLOW` takes `tool_number` + `high_flow`, which becomes `tools.N.high_flow`. Compare with the [printer-side command list](Prusa-Connect-API-Printer-Protocol#9-commands-server--printer). **[S]** The firmware parses exactly these keys, and Prusa's self-hosted server sends them ([command.cpp:354-450](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L354-L450), [verbs.go:363-406](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L363-L406)). On firmware 9.0.0 the `N` counts from 0; firmware that still sends the older numbered `INFO` counts it from 1 ([planner.cpp:987](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L987), [toolsetter.go:13-19](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/toolsetter.go#L13-L19)).

Notes on the table above:
* **`SET_CHAMBER_TARGET_TEMP` [I]:** the firmware key is `chamber.target_temp`, dotted like `chamber.led_intensity` ([command.cpp:440-441](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L440-L441)) **[S]** [verbs.go:365-367](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L365-L367). Either the cloud renames `chamber_target_temp` on the way, or the web app's name was misread. Not settled.
* **Ranges [I]:** 10–200, 10–150 and 0–90 are the web UI's limits, not the printer's. The firmware applies `M220 S` and `M221 S` with no range check ([M220.cpp:49](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/lib/Marlin/Marlin/src/gcode/config/M220.cpp#L49), [M221.cpp:52-60](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/lib/Marlin/Marlin/src/gcode/config/M221.cpp#L52-L60)). The firmware reads `chamber.led_intensity` as a percentage, which fits 0–100 ([planner.cpp:1054-1056](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L1054-L1056)).
* **`CANCEL_OBJECT` [S]:** the printer reads the object number as `id`, not `object_id` ([command.cpp:436-438](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L436-L438), [verbs.go:292-294](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L292-L294)). So the cloud renames `object_id` before it sends the command **[I]**.
* **`SEND_JOB_INFO` [S]:** the printer reads only `job_id`, a 16-bit number ([command.cpp:289-290](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L289-L290), [verbs.go:214-216](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L214-L216)). That is the argument name `supported-commands` gives below.

### Supported commands (live example)

**[verified]** `GET /app/printers/{uuid}/supported-commands` for a **CORE One INDX** (November 2026) returned 48 entries. The list depends on the printer type and firmware; for example, `SET_CHAMBER_TARGET_TEMP` is offered by the web app for other models but was not in this list.

| Command | Args (`?` = optional) | Allowed in states |
|---|---|---|
| `PAUSE_PRINT` | – | PRINTING |
| `RESUME_PRINT` | – | PAUSED |
| `STOP_PRINT` | – | PAUSED, PRINTING, ATTENTION |
| `START_PRINT` | `path:string`, `tool_mapping:object?` | IDLE, READY, FINISHED, STOPPED |
| `SET_PRINTER_READY` | – | STOPPED, IDLE, FINISHED, READY |
| `CANCEL_PRINTER_READY` | – | READY |
| `CANCEL_OBJECT` | `object_id:integer` | PRINTING, PAUSED |
| `MOVE` | `feedrate:integer[mm/min]`, `x:number?[mm]`, `y:number?[mm]` | IDLE, PAUSED, FINISHED, STOPPED, READY |
| `MOVE_Z` | `feedrate:integer[mm/min]`, `distance:number[mm]` | same as MOVE |
| `MOVE_E` | `feedrate:integer[mm/min]`, `length:number` | same as MOVE |
| `HOME` | `axis:string` | IDLE, READY, MANIPULATING |
| `DISABLE_STEPPERS` | – | IDLE, PAUSED, FINISHED, STOPPED, READY |
| `MESH_BED_LEVELING` | – | IDLE, READY |
| `BEEP` | – | IDLE, PAUSED, FINISHED, STOPPED, READY, MANIPULATING |
| `SET_NOZZLE_TEMPERATURE` | `nozzle_temperature:integer[°C]` | IDLE, PAUSED, FINISHED, STOPPED, PRINTING, READY |
| `SET_HEATBED_TEMPERATURE` | `bed_temperature:integer[°C]` | same, plus MANIPULATING |
| `SET_SPEED` | `speed:integer[%]` | IDLE, PAUSED, FINISHED, STOPPED, PRINTING, READY |
| `SET_FLOW` | `flow:integer[%]` | same as SET_SPEED |
| `LOAD_FILAMENT` | `filament:string?` | IDLE, READY, PAUSED, STOPPED, FINISHED |
| `UNLOAD_FILAMENT` | `tool:integer?` | same as LOAD_FILAMENT |
| `SET_TOOL_NOZZLE_DIAMETER` | `tool_number:integer`, `nozzle_diameter:number` | any except ERROR/UNKNOWN |
| `SET_TOOL_HIGH_FLOW` | `tool_number:integer`, `high_flow:boolean` | any except ERROR/UNKNOWN |
| `SET_TOOL_HARDENED` | `tool_number:integer`, `hardened:boolean` | any except ERROR/UNKNOWN |
| `SET_CHAMBER_LED_INTENSITY` | `chamber.led_intensity:integer[%]` | any except ERROR/UNKNOWN |
| `SET_ADDON_POWER` | `addon_power:boolean` | any except ERROR/UNKNOWN |
| `SET_ENCLOSURE_ENABLED`, `SET_ENCLOSURE_PRINTING_FILTRATION`, `SET_ENCLOSURE_POSTPRINT` | the matching `enclosure_*:boolean` | any except ERROR/UNKNOWN |
| `SET_ENCLOSURE_POSTPRINT_FILTRATION_TIME` | `enclosure_postprint_filtration_time:integer` | any except ERROR/UNKNOWN |
| `SET_HOSTNAME` | `hostname:string` | any except ERROR/UNKNOWN |
| `CREATE_FOLDER`, `DELETE_FOLDER`, `DELETE_FILE` | `path:string` | any except UNKNOWN |
| `SEND_INFO` | – | any |
| `SEND_STATE_INFO` | – | any except UNKNOWN |
| `SEND_JOB_INFO` | `job_id:integer` | any except UNKNOWN |
| `SEND_FILE_INFO` | `path:string` | any except UNKNOWN |
| `SEND_TRANSFER_INFO` | `transfer_id:integer` | any except UNKNOWN |
| `START_CONNECT_DOWNLOAD` | `team_id:integer`, `hash:string`, `path:string`, `filename:string?`, `source:string?` | any except ERROR/UNKNOWN |
| `START_ENCRYPTED_DOWNLOAD` | `team_id:integer`, `hash:string`, `path:string`, `filename:string?`, `iv:string?[hex]`, `key:string?[hex]`, `orig_size:integer?` | any except ERROR/UNKNOWN |
| `STOP_TRANSFER` | – | any except UNKNOWN |
| `DIALOG_ACTION` | `dialog_id:integer`, `button:string` | any except UNKNOWN |
| `FLASH` | `path:string?` | IDLE, READY, STOPPED, FINISHED |
| `UPGRADE` | `path:string?` | IDLE, READY, STOPPED, FINISHED |
| `SET_TOKEN` | `token:string` | any |
| `RESET` | – | any except ERROR/UNKNOWN |
| `RESET_PRINTER` | – | any except UNKNOWN |

"Any" means all of IDLE, BUSY, READY, PRINTING, PAUSED, FINISHED, STOPPED, ATTENTION, ERROR, MANIPULATING and UNKNOWN. Each entry also has `description` and `duplicates_allowed`; the latter is `true` for `BEEP`, `MOVE*`, `DISABLE_STEPPERS`, `SET_SPEED`, `SET_FLOW` and the temperature setters.

**Checked against the firmware and Prusa's self-hosted server:**
* **Arguments [S]:** the names and types match the arguments the self-hosted server takes for the same commands, and the `J`-frame arguments the firmware parses ([verbs.go:212-407](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L212-L407), [command.cpp:158-451](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L158-L451)). The differences:
  * `CANCEL_OBJECT` and the `SET_TOOL_*` setters: the printer reads `id` and `tools.N.*` instead (see above).
  * `SEND_TRANSFER_INFO`: the firmware takes no argument and ignores `transfer_id` ([command.cpp:168](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L168), [verbs.go:252](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L252)).
  * `START_CONNECT_DOWNLOAD`: the firmware also requires `orig_size`, the file size in bytes ([command.cpp:98](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L98), [verbs.go:525-535](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L525-L535)). The cloud must add it itself **[I]**.
  * `START_ENCRYPTED_DOWNLOAD` **[O]**: the firmware knows it only in builds without the WebSocket transport, and in 9.0.0 that is the iX alone ([command.cpp:203-205](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L203-L205), [ProjectOptions.cmake:827-845](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/ProjectOptions.cmake#L827-L845)). So a CORE One INDX would reject it as an unknown command.
  * `SET_ENCLOSURE_*` **[O]**: only the XL build parses the `enclosure_*` keys, so a CORE One INDX would refuse these commands as missing their argument ([command.cpp:367-385](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L367-L385), [ProjectOptions.cmake:601](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/ProjectOptions.cmake#L601)). **[S]** [profiles.json:5434](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/printer/profile/profiles.json?plain=1#L5434)
  * `SET_ENCLOSURE_POSTPRINT_FILTRATION_TIME` **[O]**: the value is in seconds, and the printer refuses anything but whole minutes ([planner.cpp:1008-1019](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L1008-L1019)).
  * `SET_CHAMBER_TARGET_TEMP` is missing here by the cloud's choice **[I]**: the INDX firmware is built with the standard xBuddy extension, so it parses `chamber.target_temp` ([presets.json:25-31](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/utils/presets/presets.json?plain=1#L25-L31), [command.cpp:439-441](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L439-L441)). **[S]** [profiles.json:1608](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/printer/profile/profiles.json?plain=1#L1608)
* **States [S]:** the rows for `PAUSE_PRINT`, `RESUME_PRINT`, `STOP_PRINT`, `START_PRINT` and `SET_PRINTER_READY` match the firmware's own checks ([states.go:13-24](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/states.go#L13-L24), [states.go:44-60](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/states.go#L44-L60)). `FLASH` and `UPGRADE` take `START_PRINT`'s states, and the self-hosted code says the cloud's `commands.py` does the same ([flash.go:9-10](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/flash.go#L9-L10)).
* **ERROR [S]:** in `ERROR` the firmware refuses every command except `SEND_INFO`, `SEND_STATE_INFO`, `SET_TOKEN` and `RESET_PRINTER` ([planner.cpp:246-248](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L246-L248), [planner.cpp:1085-1092](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L1085-L1092), [states.go:19-24](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/states.go#L19-L24)). The "any except UNKNOWN" rows above include ERROR, so the printer would refuse some commands the cloud offers there **[I]**.

### How a Connect-level command reaches the printer

The right column is what a stock printer has to receive for each command. It is read from Prusa's self-hosted server, which drives the same firmware **[S]** ([verbs.go:212-407](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L212-L407), [gcode.go:28-202](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/gcode.go#L28-L202)). That the cloud sends exactly this is **[I]**: the commands line up one for one, and the self-hosted code cites the cloud backend's `commands.py` for the `FLASH`/`UPGRADE` case [flash.go:3-10](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/flash.go#L3-L10).

| Connect-level command | Sent to the printer as |
|---|---|
| `PAUSE_PRINT`, `RESUME_PRINT`, `STOP_PRINT`, `START_PRINT`, `SET_PRINTER_READY`, `CANCEL_PRINTER_READY`, `SEND_*_INFO`, `CREATE_FOLDER`, `DELETE_FILE`, `DELETE_FOLDER`, `STOP_TRANSFER`, `DIALOG_ACTION`, `CANCEL_OBJECT`, `RESET_PRINTER`, `SET_TOKEN` | `J` frame with the same command name |
| `SET_CHAMBER_*`, `SET_ADDON_POWER`, `SET_TOOL_*`, `SET_ENCLOSURE_*`, `SET_HOSTNAME` | `J` frame `SET_VALUE` with one key, e.g. `chamber.target_temp` or `tools.N.high_flow` |
| `START_CONNECT_DOWNLOAD` | `J` frame with `path`, `hash`, `team_id` and `orig_size`. The firmware runs it as `START_INLINE_DOWNLOAD` and pulls the file in blocks over the WebSocket **[O]** ([command.cpp:195-202](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L195-L202), [verbs.go:237-251](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L237-L251)) |
| `HOME {axis?}` | `G28` or `G28 <axis>` |
| `MESH_BED_LEVELING` | `G29`, per the firmware team's matrix. On a toolchanger with every tool docked, a bare `G29` can probe with no tool, so Prusa's self-hosted server sends `G28` first **[S]** ([verbs.go:304-308](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L304-L308)) |
| `RESET` | `M999 R`. The firmware also takes a `J` frame `RESET` and runs it as `RESET_PRINTER` **[O]** ([command.cpp:182-189](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L182-L189)) |
| `DISABLE_STEPPERS` | `M84` |
| `BEEP` | `M300 S950 P800` |
| `MOVE {feedrate, x?, y?}` | `G91`, `G1 F<feedrate> X<x> Y<y>`, `G90` |
| `MOVE_Z {feedrate, distance}` | `G91`, `G1 F<feedrate> Z<distance>`, `G90` |
| `MOVE_E {feedrate, length}` | `M83`, `G1 F<feedrate> E<length>` |
| `SET_SPEED`, `SET_FLOW` | `M220 S<speed>`, `M221 S<flow>` |
| `SET_NOZZLE_TEMPERATURE {nozzle_temperature, tool?}` | `M104 S<t>`, or `M104 T<tool> S<t>` |
| `SET_HEATBED_TEMPERATURE` | `M140 S<t>` |
| `LOAD_FILAMENT {filament?}` | `M701 S"<filament>" W2`, or `M701 W2`. `W2` preheats first; a name the printer does not know makes it ask on screen |
| `UNLOAD_FILAMENT` | `M702 W2` |
| `FLASH`, `UPGRADE {path?}` | `M997 <path>`. The firmware has no JSON command for either |
| `Z_POWER_MOVE` (iX only) | A Z move with the Z motor current raised (`M906 Z900` …) |

**Firmware gates.** The self-hosted docs keep the firmware team's support matrix, recorded from a `printer_type.py` [prusa-command-architecture.md](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/prusa-command-architecture.md). It explains why `supported-commands` differs by firmware **[O]**:
* `DIALOG_ACTION`, `SEND_STATE_INFO`: from 6.0.0.beta.
* `START_PRINT` with `tool_mapping`: from 6.1.0-RC on the MK4.
* `CANCEL_OBJECT`, `UNCANCEL_OBJECT`: from 6.1.0, not on the MINI or the iX.
* `SET_TOOL_*`, `SET_ENCLOSURE_*`, `SET_HOSTNAME`: from 6.2.0.alpha.
* `SET_CHAMBER_TARGET_TEMP`: from 6.2.0.alpha, CORE One family only (and the HT90 from the start).
* `SET_CHAMBER_FAN_TARGET`, `SET_ADDON_POWER`: from 6.3.0.alpha, CORE One family only.
* The matrix puts the first firmware with the WebSocket transport at 6.4.0. Firmware 9.0.0 still builds the iX without it **[O]** ([ProjectOptions.cmake:827-845](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/ProjectOptions.cmake#L827-L845)).
* Its command notes name the same G-code as the table above for `MESH_BED_LEVELING` (plain `G29`), `RESET`, `DISABLE_STEPPERS`, `BEEP`, `SET_SPEED`, `SET_FLOW`, the two temperatures, `LOAD_FILAMENT`, `UNLOAD_FILAMENT`, `FLASH` and `UPGRADE` ([prusa-command-architecture.md:94-144](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/prusa-command-architecture.md?plain=1#L94-L144)).

```bash
curl -X POST "https://connect.prusa3d.com/app/printers/$UUID/commands/sync" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"command":"PAUSE_PRINT","kwargs":{}}'
```

## Jobs, history and the print queue

| Method | Path | Params / body | Notes |
|---|---|---|---|
| GET | `/app/printers/{uuid}/jobs` | `limit`, `offset`, `state[]` (default `FIN_OK`, `FIN_ERROR`, `FIN_STOPPED`, `UNKNOWN`) | `{jobs:[{id,state,progress,time_printing,time_remaining,source,ts_started,ts_ended,lifetime_id,files[],data{…}}],pager}` |
| GET | `/app/printers/{uuid}/jobs/{job_id}` | | Includes `cancelable.objects[{id,name,polygon,canceled}]` and `file.meta`. **[S]** A Buddy printer reports only `id` and `canceled` for each object, in `CANCELABLE_CHANGED` ([cancelobjects.go:3-16](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/cancelobjects.go#L3-L16)) |
| PATCH | `/app/printers/{uuid}/jobs/{job_id}` | `{reason:{tag:[…],other?}}` | Tags a failed job (see [failure tags](Prusa-Connect-API-Enums#job-states-and-tags)) |
| DELETE | `/app/printers/{uuid}/jobs` | `{job_ids:[…], delete_all}` | |
| GET | `/app/jobs` | `from`, `to`, `limit` | Jobs across all printers |
| GET | `/app/printers/{uuid}/queue` | `limit`, `offset` | `{planned_jobs:[…],pager}` |
| **POST** | **`/app/printers/{uuid}/queue`** | **A file on the printer:** `{path}`<br>**A Connect-storage file:** `{team_id, hash}`<br>Plus `set_ready` (bool), `position` (`0` = front, `-1` = last), `wait_until` (unix timestamp), `tool_mapping` | **How the web UI starts a print** (see below) |
| GET, PATCH, DELETE | `/app/printers/{uuid}/queue/{job_id}` | PATCH takes one of `{position}`, `{condition}`, `{tool_mapping}` | A planned job has `conditions{file_in_cache,material_type,…}` |
| DELETE | `/app/printers/{uuid}/queue` | `{job_ids:[…]}` | |
| POST | `/app/printers/{uuid}/queue/{job_id}/retry` | | |
| GET | `/app/queue` | `group_id`, `state_include`, `limit`, `offset`, `sort_by` | Queue across printers |
| POST | `/printables/print` (note: no `/app`) | | Printables hand-off |

**Print-dialog semantics [O]:**
* **Print now:** `set_ready:true, position:0`
* **Add to end of queue:** `position:-1`
* **Schedule:** `wait_until:<ts>`
* **Copy only:** no queue entry; use `download-queue` instead

The dialog never calls `START_PRINT` directly. **[I]** The Connect server sends `START_PRINT` to the printer when the queue head is `set_ready` and the printer is `READY`/`IDLE`.

## Files, uploads and transfers

| Method | Path | Params / body | Notes |
|---|---|---|---|
| GET | `/app/printers/{uuid}/files` | `path`, `limit`, `offset` | `{files:[{type,name,display_name,path,display_path,size,hash,m_timestamp,read_only,preview_url,meta{…}}],pager}` |
| DELETE | `/app/printers/{uuid}/files` | `{files:[…]}` | |
| GET | `/app/teams/{team_id}/files` | `limit`, `offset` | Connect cloud storage. **[verified]** `{files, pager, total, total_files, total_snapshots, capacity}`; each file has `type, name, display_name, size, hash, team_id, upload_id, uploaded, meta, preview_url, preview_mimetype`. `hash` is a 28-character base64url string, the same size as the firmware's hash buffer. |
| GET, PATCH | `/app/teams/{team_id}/files/{hash}` | `printer_uuid?`, `overwrite?` | |
| DELETE | `/app/teams/{team_id}/files/raw` | `{hashes:[…]}` | |
| GET | `/app/teams/{team_id}/files/{hash}/raw` | | File bytes. **[verified]** `200`, `Content-Type: application/gcode+binary` for a `.bgcode`, with `Content-Length` |
| **POST** | **`/app/users/teams/{team_id}/uploads`** | `{destination, filename, size, printer_uuid?}`. `destination` is a target **folder path**: the printer storage mountpoint such as `/usb`, or the current sub-folder, when `printer_uuid` is given; the storage root path for cloud-only uploads `web:AddFile-*.js` `web:ConnectStoragePage-*.js` | Returns `{id, hash, team_id, name, size, state:"INITIATED", source, path}` |
| **PUT** | **`/app/teams/{team_id}/files/raw?upload_id={id}`** | Raw body. Web: `Upload-Size: <bytes>`. PrusaSlicer: `Content-Type: text/x.gcode` | `413` = too large; `403 FORBIDDEN_NO_SPACE_ON_CONNECT` = quota exceeded |
| GET | `/app/users/teams/{team_id}/uploads` | `state=UPLOADING` | |
| POST | `/app/uploads/{upload_id}/abort` | | |
| GET, POST, PUT | `/app/printers/{uuid}/download-queue` | POST `{team_id, hash, path}` copies a cloud file to the printer; PUT `{file_id, position}` reorders | Cloud-to-printer copies |
| DELETE | `/app/printers/{uuid}/download-queue/{file_id}` | | |
| POST | `/app/printers/{uuid}/download-queue/{file_id}/retry` | | |
| GET | `/app/printers/{uuid}/transfers[/{transfer_id}]` | | Transfer history. `state` includes `TRANSFERING` (sic) and `PAUSED` |

### Upload a G-code and print it (end to end)

```bash
# 1. Register the upload (direct to the printer's USB, as the web app's "upload to printer" does)
curl -X POST https://connect.prusa3d.com/app/users/teams/$TEAM/uploads \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"destination":"/usb","filename":"part.bgcode","size":123456,"printer_uuid":"'$UUID'"}'
# → {"id":4711,"hash":"…","state":"INITIATED",…}

# 2. Upload the bytes
curl -X PUT "https://connect.prusa3d.com/app/teams/$TEAM/files/raw?upload_id=4711" \
  -H "Authorization: Bearer $TOKEN" -H "Upload-Size: 123456" --data-binary @part.bgcode

# 3. Queue it on a printer and mark the printer ready → it starts
curl -X POST https://connect.prusa3d.com/app/printers/$UUID/queue \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"team_id":'$TEAM',"hash":"<hash from step 1>","set_ready":true,"position":0}'
```

* **Cloud-only upload:** leave out `printer_uuid`. The file then stays in Connect storage until it is queued or copied with `download-queue`.
* **PrusaSlicer's variant:** it passes `printer_uuid`, `set_ready`, `position` and `wait_until` directly in step 1 and skips step 3 (see [Slicer integration](Prusa-Connect-API-Slicer-Integration)).
* **Same flow elsewhere:** BogdanStamenovic/prusa-connect implements these three steps.
* **Getting `$TEAM`:** take it from `GET /app/users/teams`, or from `team_id` on the printer.

## Teams, users and notifications

| Method | Path | Notes |
|---|---|---|
| GET, POST | `/app/users/teams` | `{teams:[{id,name,role,description,capacity,organization_id,user_count,users,invitees}]}` |
| GET, PUT, DELETE | `/app/users/teams/{team_id}` | PUT `{name, description}` |
| GET | `/app/users/teams/{team_id}/entities` | What blocks deleting a team |
| GET, POST, DELETE | `/app/users/invitation/{code}` | |
| PUT, DELETE | `/app/users/{user_id}/teams/{team_id}` | PUT `{rights_ro, rights_use, rights_rw}` |
| GET, POST | `/app/users`; GET, PATCH, DELETE `/app/users/{user_id}` | Admin **[I]** |
| POST, DELETE | `/app/teams/{team_id}/token` | Team token, used to pre-register printers via `prusa_printer_settings.ini` |
| GET, POST | `/app/notifications` | GET takes `limit`, `from`, `offset`; POST marks all read |
| GET | `/app/notifications/unseen` | `{unseen:n}` |
| PATCH | `/app/notifications/{id}` | `{read:true}` |
| PUT | `/app/teams/{team_id}/severity` | Notification severity |
| GET, POST, DELETE | `/app/media[/{medium_id}]` | Notification channels: e-mail, Slack, Telegram, Discord, custom webhook |

Team **ids** here are integers. GraphQL uses UUID `organizationId`; a Team carries `organization_id` to bridge the two.

## Statistics

`GET /app/stats/printers/{uuid}/{material_quantity|printing_not_printing|planned_tasks|jobs_success}?from=&to=`

## Cameras over REST (community, legacy)

The current web app manages cameras through [GraphQL](Prusa-Connect-API-GraphQL-and-MQTT). These older endpoints were captured by the community. **[verified]** `GET /app/cameras` and `GET /app/printers/{uuid}/cameras` still return `200` with `{cameras, pager}`; the rest were not tested:

* `GET /app/cameras`
* `GET /app/printers/{uuid}/cameras`
* `GET /app/cameras/{camera_id}/snapshots/last?printer_uuid=` (returns image bytes)
* `POST /app/cameras/{camera_token}/snapshots`
* `POST /app/printers/{uuid}/camera?origin=WEB|OTHER`. This one is official, in the camera OpenAPI, with a `SESSID` cookie.

## The PrusaSlicer endpoints (`/slicer/*`)

`/slicer/v2/printers`, `/slicer/status`, `/slicer/login` and `/slicer/logout` are described on the [Slicer integration](Prusa-Connect-API-Slicer-Integration) page.

---
Pages: [Overview](Prusa-Connect-API) · [Authentication](Prusa-Connect-API-Authentication) · [Printer protocol](Prusa-Connect-API-Printer-Protocol) · **REST** · [GraphQL & MQTT](Prusa-Connect-API-GraphQL-and-MQTT) · [Slicer integration](Prusa-Connect-API-Slicer-Integration) · [Cameras](Prusa-Connect-API-Cameras) · [Enums](Prusa-Connect-API-Enums)
