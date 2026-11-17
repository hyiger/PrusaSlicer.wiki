# Prusa Connect API: slicer integration

This page covers how PrusaSlicer and OrcaSlicer talk to Connect:
* the `/slicer/*` endpoints;
* the upload-and-print flow;
* the JavaScript bridge between PrusaSlicer and the embedded Connect web app;
* how Connect printers are matched to slicer presets;
* the OctoPrint-compatible upload shim.

← Back to [Prusa Connect API overview](Prusa-Connect-API) · Label key: **[O]** observed, **[I]** inferred, **[verified]** confirmed against a live account, **[S]** consistent with Prusa's self-hosted Connect server source ([prusa3d/prusa-connect](https://github.com/prusa3d/prusa-connect) v0.1.0-beta.1)

**Versions read:**
* **PrusaSlicer 3.0.0-alpha14** (`master`). The code is in `src/slic3r-shared*`. The old `src/slic3r/` tree is still in the repository but is not built.
* **PrusaSlicer 2.9.7**, the current stable release, for comparison.
* **OrcaSlicer** at `d0ca537e`.

**How the PrusaSlicer claims were checked:** an independent reader re-checked every PrusaSlicer claim against the cited lines, and anything it could not find was dropped.

| | PrusaSlicer 3.0 | PrusaSlicer 2.9.7 | OrcaSlicer |
|---|---|---|---|
| Login | Prusa Account OAuth2 PKCE ([details](Prusa-Connect-API-Authentication)) | Same | – |
| Printer list | `GET /slicer/v2/printers` | `GET /slicer/v1/printers`, then polls `GET /slicer/status` every 10 s | – |
| Live state | MQTT `wss://mqtt.prusa3d.com:8084/mqtt` | Polling | – |
| Upload | `POST /app/users/teams/{team}/uploads` + `PUT /app/teams/{team}/files/raw` | Same | `POST /api/files/local` with `X-Api-Key` (the OctoPrint-compatible shim) |
| Favorite materials | GraphQL on `connect-api.prusa3d.com` | – | – |

---

## Service URLs and overrides

PrusaSlicer reads these environment variables once at startup [ServiceConfig.cpp:13-89](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/Network/ServiceConfig.cpp#L13-L89):

| Service | Default | Environment variable |
|---|---|---|
| Connect | `https://connect.prusa3d.com` | `PRUSA_CONNECT_URL` |
| Connect API (GraphQL) | `https://connect-api.prusa3d.com` | `PRUSA_CONNECT_API_URL` (3.0 only) |
| Account | `https://account.prusa3d.com` | `PRUSA_ACCOUNT_URL` |
| OAuth client id | `oamhmhZez7opFosnwzElIgE2oGgI2iJORSkw587O` | `PRUSA_ACCOUNT_CLIENT_ID` (not validated) |
| Media | `https://media.printables.com` | `PRUSA_MEDIA_URL` |
| Printables | `https://www.printables.com` | `PRUSA_PRINTABLES_URL` |
| Preset repository | `https://preset-repo-api.prusa3d.com` | `PRUSA_PRESET_REPO_URL` |
| MQTT | `wss://mqtt.prusa3d.com:8084/mqtt` | none (hard-coded) |

**URL override whitelist:**
* An override is accepted only if its **apex domain** (the last two labels) is one of `prusa.com`, `prusa3d.com`, `prusa.cz`, `prusa3d.cz`, `prusa3d.dev`, `printables.com`, `testprusaverse.com`.
* `localhost` is also accepted, but only in debug builds or with `SLIC3R_ALLOW_LOCALHOST_SERVICES`.
* **[I]** `prusa3d.dev` and `testprusaverse.com` look like Prusa's dev and staging domains.

**HTTP defaults** [HttpCurl.cpp:100-124](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/Network/HttpCurl.cpp#L100-L124) [IHttp.cpp:14-19](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/Network/IHttp.cpp#L14-L19):
* `User-Agent: PrusaSlicer/<version> (<Windows|OSX|Linux>)`
* HTTP/1.1, 10 s connect timeout, 5 MiB response cap.
* **Retries:** on curl connect/resolve/timeout errors and on HTTP `408`/`≥500`. The delay starts at 500 ms and doubles up to 256 s, for at most 16 retries. Uploads are not retried.

---

## `/slicer/*` endpoints

All take `Authorization: Bearer <Account JWT>`.

### `GET /slicer/v2/printers` (3.0)

[ServiceConfig.hpp:22-25](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/include/Slic3r/Biz/Network/ServiceConfig.hpp#L22-L25) [ConnectPrinterService.cpp:100-173](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/ConnectPrinter/ConnectPrinterService.cpp#L100-L173)

**When it is fetched:**
* after login;
* on `SELECT_PRINTER` from the Connect tab;
* during the Welcome-dialog printer sync;
* whenever MQTT signals `…/tools/+/mpi/changed`.

The response root is `{"printers":[…]}`; the client also accepts `[{"printers":[…]}]`. **[verified]** The live server returns the object form.

**[verified]** A live CORE One INDX printer object has the keys `uuid`, `name`, `connect_state`, `model` (`COREONE_INDX`), `base_model` (`COREONE_INDX`), `tool_count` (8), `legacy_printer_model` (`COREONE_INDX8T`, a single string), `supported_printer_models` and `tools`.
* `tools` has keys `"0"`…`"7"`, each with `class:"FFF"`, `type:"PRINT_HEAD"`, `features{nozzle_diameter,nozzle_high_flow,nozzle_hardened}`, `telemetry`, and `material_package_instance{class,dynamic_data,package,is_from_nfc}`.

Example, trimmed from a test fixture (an MK4 with an MMU3) [printer_6.json](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/test/data/hw_config_connect/printer_6.json):

```json
{"printers": [{
  "uuid": "…", "connect_state": "OFFLINE",
  "model": "MK4", "base_model": "MK4", "tool_count": 1,
  "legacy_printer_model": "MK4ISMMU3", "supported_printer_models": ["MK4", "MK4IS", "MK3.9", "…"],
  "tools": {
    "0":   {"class": "FFF", "type": "PRINT_HEAD",
            "features": {"nozzle_diameter": 0.4, "nozzle_high_flow": false, "nozzle_hardened": false, "feeder": true},
            "feeder": {"type": "MMU", "model": "MMU3", "base_model": "MMU3", "num_slots": 5, "enabled": true},
            "telemetry": {"active": false, "odometer_e": 0}},
    "0.0": {"class": "FFF", "type": "FEEDER",
            "material_package_instance": {"class": "FFF", "is_from_nfc": false,
              "package": {"class": "FFF", "nominal_netto_full_weight": 1000, "filament_diameter": 1750,
                          "material": {"class": "FFF", "type": "PLA", "abbreviation": "PLA"}}}},
    "0.1": {"…": "…"}
  }
}]}
```

**What the client reads** [HwConfigConnectJson.cpp:11-188](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/Preset/IO/HwConfigConnectJson.cpp#L11-L188):
* **Top level:** `uuid`, `name`, `model` and `base_model` (both required), `connect_state`, `tool_count`, optionally `vendor_id`, `repo_id`, `features`.
* **`tools`:** must be an object. An empty object means SLA; a missing key is a load error.
* **Technology:** taken from the first tool whose `class` is `FFF` or `SLA`.
* **Per tool:** `features`, `feeder.{model,base_model}`, and `material_package_instance.package.material.type`.
* **Fields that exist but are not read:** `legacy_printer_model`, `supported_printer_models`, `telemetry`, `feeder.enabled`, and the material `uuid`/`brand`/`name`.

The `material_package_instance` structure matches what Buddy firmware sends in its `INFO` event ([printer protocol §8](Prusa-Connect-API-Printer-Protocol#8-events)). Connect passes the printer's tool data through to the slicer **[I]**.

**[S]** Prusa's self-hosted server reads two firmware `INFO` tool shapes, and each matches one slicer shape ([tools.go:12-47](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/tools.go#L12-L47), [tools.go:349-356](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/tools.go#L349-L356)):
* The older shape keys tools from `"1"`, with `nozzle_diameter`, `high_flow`, `hardened` and `material` on each. These are the fields of the v1 printer object below.
* The newer shape sends `tool_count` and tools keyed `"0"`, `"0.0"`, with `features`, `feeder` and `material_package_instance`, as in the v2 object above.

### `GET /slicer/v1/printers` and `GET /slicer/status` (2.9.7)

[ServiceConfig.hpp:12-17](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/src/slic3r/Utils/ServiceConfig.hpp#L12-L17) [UserAccountUtils.cpp:110-310](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/src/slic3r/GUI/UserAccountUtils.cpp#L110-L310)

* **The v1 printer object:**
  * a top-level `printer_model` (instead of `model`/`base_model`);
  * **1-based** tool keys `"1"`, with MMU slots as `"1.1"`;
  * fields directly on each tool: `nozzle_diameter`, `high_flow`, `hardened`, `material`;
  * fallbacks `nozzle_diameter` and `filament.material`.
* **`/slicer/status`** returns `[{"printer_uuid":"…","printer_state":"IDLE"}]`. 2.9.7 polls it every 10 s while the window is active; the `connect_polling` app setting turns this off [UserAccountCommunication.cpp:578-641](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/src/slic3r/GUI/UserAccountCommunication.cpp#L578-L641).
* **Still in 3.0 but unused:** both URLs are still defined, but 3.0 never calls `/slicer/status`.
* **[verified] Both still work in production (November 2026):**
  * `/slicer/v1/printers` returns `{printers:[{uuid, connect_state, printer_model, supported_printer_models, tools}]}`. `printer_model` is the legacy id (e.g. `COREONE_INDX8T`), and the tools are keyed `"1"`…`"8"` with `nozzle_diameter, material, high_flow, hardened`.
  * `/slicer/status` returns a bare array `[{printer_uuid, printer_state}]`.

### `POST /slicer/login` (webview session)

PrusaSlicer injects a script into the Connect webview that calls:

```js
fetch('/slicer/login', {method: 'POST', headers: {Authorization: 'Bearer ' + token}})
```

This turns the Bearer token into a **cookie session for the embedded web app**; a 2.9 comment says it is used "to set authorization cookie for all WebKit requests to Connect" [WebViewPanel.cpp:28-31](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/src/slic3r/GUI/WebViewPanel.cpp#L28-L31).

* **Retries:** on `408`/`≥500`, starting at 1 s and doubling up to 256 s, at most 16 times.
* **Errors:** other `≥400` responses are posted back as `ERROR` [BrowserLogicConnectPage.cpp:326-421](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/App/Browser/BrowserLogicConnectPage.cpp#L326-L421).

### `POST /slicer/logout`

Defined in both versions, called with `window._prusaConnect_v2.logout()` first. In 3.0 it is **dead code**: the function has no caller [BrowserLogicConnectPage.cpp:181-200](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/App/Browser/BrowserLogicConnectPage.cpp#L181-L200). On logout, 3.0 only runs `sessionStorage.removeItem('_slicer_token')` and loads a local logged-out page [BrowserLogicConnectPage.cpp:170-179](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/App/Browser/BrowserLogicConnectPage.cpp#L170-L179).

A compiled-out alternative (`#if AUTH_VIA_FETCH_OVERRIDE`) would monkey-patch `window.fetch` to add the Bearer header to same-origin and `*.prusa3d.com` requests [BrowserLogicConnectPage.cpp:297-325](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/App/Browser/BrowserLogicConnectPage.cpp#L297-L325).

---

## Upload and print (PrusaSlicer "Send to Connect")

1. **The user picks a printer.** PrusaSlicer opens `https://connect.prusa3d.com/slicer-select-printer` in a modal webview and calls `requestCompatiblePrinter(...)` ([bridge](#webview-bridge)). The user picks a printer and an option (print now / queue / later). The page posts:
   ```json
   {"action":"PRINT","set_ready":false,"team_id":12345,"printer_uuid":"…","filename":"file.gcode",
    "data":{"set_ready":false,"team_id":10533,"printer_uuid":"…","filename":"file.gcode"}}
   ```
   * **Required:** `filename`, `team_id` (int or string), `printer_uuid` and `data` [ConnectUtils.cpp:10-72](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/UserAccount/ConnectUtils.cpp#L10-L72).
   * **Which fields `data` carries:** the web app decides. A 2.9 comment (in Czech) lists `set_ready` (the user confirmed the printer is ready), `position` (`-1` last, `0` first), `wait_until` (a timestamp for a delayed print), `file_name` and `printer_uuid` [Plater.cpp:6657-6661](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/src/slic3r/GUI/Plater.cpp#L6657-L6661).
2. **Register the upload:** `POST {connect}/app/users/teams/{team_id}/uploads`.
   * Headers: Bearer and `Content-Type: application/json`.
   * Body: **the `data` object from step 1**, with `filename` replaced by the final name and `size` (bytes) added [PrintHostPrusaConnect.cpp:138-234](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/PrintHost/PrintHostPrusaConnect.cpp#L138-L234).
   * Response, from a code comment:
     ```json
     {"id":1234,"team_id":12345,"name":"filename.gcode","size":123,"hash":"QhE0LD76vihC-F11Jfx9rEqGsk4.","state":"INITIATED","source":"CONNECT_USER","path":"/usb/filename.bgcode"}
     ```
   * Only `id` is used. On error, the JSON `message` field is shown to the user.
3. **Upload the bytes:** `PUT {connect}/app/teams/{team_id}/files/raw?upload_id={id}`.
   * Headers: Bearer and `Content-Type: text/x.gcode`. PrusaSlicer sends that content type even for `.bgcode` and `.sl1s`.
   * Body: the raw file, streamed [PrintHostPrusaConnect.cpp:235-281](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/PrintHost/PrintHostPrusaConnect.cpp#L235-L281).
4. **Nothing else.** There is no separate start-print call. Whether the job prints now, queues or waits is decided by the step-2 body (`set_ready`, `position`, `wait_until`) **[I]**. The web app itself instead uses `POST /app/printers/{uuid}/queue` after the upload ([REST](Prusa-Connect-API-REST#upload-a-g-code-and-print-it-end-to-end)).

**Related calls:**
* **Connection test:** `GET /app/teams/{team_id}/files?printer_uuid={uuid}`; only the status matters [PrintHostPrusaConnect.cpp:101-136](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/PrintHost/PrintHostPrusaConnect.cpp#L101-L136).
* **Dashboard link:** `{connect}/printer/{uuid}/dashboard` is built but not used in 3.0; 2.9 showed it after the upload.
* **Storage list (2.9 only):** `GET /app/printers/{uuid}/storages` returns `{"storages":[{"mountpoint":"/usb","name":"usb","free_space":…,"type":"USB","is_sfn":true,"read_only":false,"file_count":1}]}` [PrusaConnect.cpp:200-301](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/src/slic3r/Utils/PrusaConnect.cpp#L200-L301).

---

## Webview bridge

**Pages PrusaSlicer loads** [BrowserLogicConnectPage.cpp:18-22](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/App/Browser/BrowserLogicConnectPage.cpp#L18-L22):

| Page | URL | Notes |
|---|---|---|
| Connect tab | `{connect}/` | Navigation outside the Connect URL is blocked |
| Select-printer dialog | `{connect}/slicer-select-printer` | |
| Printables → Connect print | `{connect}/slicer-print?url=<escaped Printables file URL>` | |

**Messages from the page to PrusaSlicer:**
* **Transport:** `window._prusaSlicer.postMessage(JSON)`; on macOS `webkit.messageHandlers._prusaSlicer`.
* **Dispatch:** on the `action` key [AbstractConnectRequestHandler.cpp:18-30](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/App/Browser/AbstractConnectRequestHandler.cpp#L18-L30).
* **Older formats:** a code comment mentions `{"action":"REQUEST_ACCESS_TOKEN"}` and the even older `{"type":"request","detail":{"action":"requestAccessToken"}}`.

| `action` | Payload | What PrusaSlicer does |
|---|---|---|
| `REQUEST_LOGIN` | – | **Connect tab:** runs `_prusaSlicer_initLogin(token)`, which does `POST /slicer/login`, or shows the logged-out page.<br>**Dialogs:** validate and refresh the token. |
| `REQUEST_CONFIG` | – | Calls `window._prusaConnect_v2.init({...})` (below) |
| `WEBAPP_READY` | – | **Select dialog:** calls `window._prusaConnect_v2.requestCompatiblePrinter(payload)` |
| `SELECT_PRINTER` | `{uuid}` | **Connect tab:** fetches `/slicer/v2/printers` and selects the matching presets |
| `PRINT` | `{filename, team_id, printer_uuid, set_ready, data:{…}}` | Closes the dialog and runs the upload flow |
| `REQUEST_OPEN_IN_BROWSER` | `{url}` | Opens the URL in the system browser |
| `OPEN_CONNECT_IN_BROWSER` | – | |
| `LOG_IN_IN_BROWSER` | – | Sent from PrusaSlicer's own logged-out page; starts login |
| `CLOSE_DIALOG` | – | |
| `RELOAD_HOME_PAGE` | `{fromKeyboard?}` | |
| `LOG` / `ERROR` | `{message}` / `{error, critical}` | Logged |
| `UNSUPPORTED_WEBVIEW` | `{error}` | PrusaSlicer injects a check for class static blocks and regex lookbehind |

**Calls from PrusaSlicer into the page:**

* **`window._prusaConnect_v2.init({...})`** [AbstractConnectRequestHandler.cpp:120-154](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/App/Browser/AbstractConnectRequestHandler.cpp#L120-L154), with:
  ```json
  {"accessToken":"<JWT>","clientVersion":"3.0.0-alpha14","colorMode":"LIGHT|DARK","language":"en"}
  ```
* **`window._prusaConnect_v2.requestCompatiblePrinter(payload)`** [BrowserLogicConnectSelect.cpp:124-284](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/App/Browser/BrowserLogicConnectSelect.cpp#L124-L284). This lets Connect filter the printer list down to compatible printers.
  * **FFF payload:**
    ```json
    {"printerUuid":"<uuid or ''>","filename":"Shape-Box_0.4n_0.2mm_PLA_MK4IS_20m.bgcode",
     "printerModel":"MK4","nozzle_diameter":[0.4],"material":["PLA"],
     "filament_abrasive":[false],"high_flow":[false],"multiple_beds":false}
    ```
  * **SLA payload:** `{printerUuid, filename, printerModel:"SL1S", material:"<material_type>", multiple_beds}`
  * **`printerModel`** is the **local** preset's first `legacy_printer_model` (e.g. `MK4`, `COREONE`, `XLIS`), the same string PrusaSlicer writes as `printer_model` into G-code. It can be empty [HwConfigEvaluator.cpp:72-77](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/Preset/HwConfigEvaluator.cpp#L72-L77).
  * **`printerUuid`** is sent only if the selected Connect printer matches the current preset on `model`, `base_model` and `tool_count`, and the number of `tools` keys equals the preset's material-slot count [ConnectMessageHandler.cpp:84-113](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/Connect/ConnectMessageHandler.cpp#L84-L113). **[I]** MMU printers (6 keys vs. 5 slots) and SLA printers therefore never pre-select.
* **Login and logout helpers:**
  * `_prusaSlicer_initLogin('<token>')` (login bootstrap);
  * `sessionStorage.removeItem('_slicer_token')` (logout);
  * `window._prusaConnect_v2.logout()` (dead code in 3.0).

**[I]** The web app keeps the slicer-provided token in `sessionStorage['_slicer_token']`.

---

## Matching Connect printers to slicer presets

**Printer.** PrusaSlicer 3.0 matches on **exact string equality** of `model` + `base_model` (plus `tool_count` and the feeder for templates) against its bundled `vendor.yaml` [vendor.yaml:151-1217](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/resources/presets/prusa-research-fff/PrusaResearch/vendor.yaml#L151-L1217) [HwConfigMatchers.hpp:15-67](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/include/Slic3r/Biz/HwConfigMatchers.hpp#L15-L67):

| Connect `model` / `base_model` | Slicer printer | Firmware `printer_type` [I] | `legacy_printer_model` sent back |
|---|---|---|---|
| `MK4` / `MK4` | MK4 | 1.4.0 | `MK4` (list `[MK4, MK4IS]`; `MK4ISMMU3` with an MMU) |
| `MK4S` / `MK4` | MK4S | 1.4.1 | `MK4S` (`MK4SMMU3`) |
| `MK3.9` / `MK4` | MK3.9 | 1.3.9 | `MK3.9` (`MK3.9MMU3`) |
| `MK3.9S` / `MK4` | MK3.9S | 1.3.10 | `MK3.9S` (`MK3.9SMMU3`) |
| `MK3.5` / `MK3.5` | "MK3.5 & MK3.5S" | 1.3.5 (1.3.6?) | `MK3.5` (`MK3.5MMU3`) |
| `MINI` / `MINI` | MINI | 2.1.0 | `MINI` (list `[MINI, MINIIS]`) |
| `XL` / `XL` | XL, 1/2/5 tools | 3.1.0 | `XLIS`, `XL2IS`, `XL5IS` |
| `XLP` / `XL` | XL+, 1/2/5 tools | 3.1.1 | `XLP1T`, `XLP2T`, `XLP5T` |
| `COREONE` / `COREONE` | CORE One | 7.1.0 | `COREONE` (`COREONEMMU3`) |
| `COREONEL` / `COREONE` | CORE One L | 8.1.0 | `COREONEL` (`COREONELMMU3`) |
| `COREONEOAK` / `COREONE` | CORE One OAK | 7.2.0 | `COREONEOAK` |
| `COREONE_INDX` / `COREONE_INDX` | CORE One INDX, 4 or 8 tools | 7.10.0 | `COREONE_INDX4T`, `COREONE_INDX8T` |
| `MK3S` / `MK3`, `MK3` / `MK3`, `MK2.5S` / `MK2.5`, … | MK3/MK2.5 family | 1.3.x / 1.2.x | `MK3S`, `MK3SMMU3`, … |
| `SL1S` / `SL1`, `SL1` / `SL1` | SL1S / SL1 | 5.1.1 / 5.1.0 | `SL1S` / `SL1` |

**Checked against Prusa's self-hosted server [S]:**
* **Firmware codes:** it pairs the same codes with the MK4, MK4S, MK3.9, MK3.9S, MK3.5, MINI, XL, CORE One, CORE One L and CORE One INDX. It also gives `1.3.6` as the MK3.5S and `8.10.0` as the CORE One L INDX ([device-models.json:7-113](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/vocabularies/device-models.json?plain=1#L7-L113)). The XL+, OAK, MK3-family and SL1 codes stay [I].
* **G-code strings:** in the MINI, MK3.5, MK3.9, MK3.9S, MK4, MK4S, XL (not XL+), CORE One, CORE One L and OAK rows, the last column's strings are exactly the `printer_model` values PrusaSlicer 2.9.6 writes into G-code. The evidence is a corpus sliced for every current model 2.9.6 has a profile for ([details.go:11-26](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/printfile/details.go#L11-L26), [README.md:91-100](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/printfile/testdata/README.md?plain=1#L91-L100), e.g. [mk4-mmu3-04.json:8](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/printfile/testdata/corpus/golden/mk4-mmu3-04.json?plain=1#L8)).

**Gaps in the table:**
* The CORE One L INDX entry is commented out, so `8.10.0` printers do not resolve.
* There is no iX definition.
* Feeder `model` matching is disabled, with a TODO saying "Connect now does not send correct models"; only `base_model` and `num_slots` are compared [HwConfigMatchers.cpp:26-28](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/HwConfigMatchers.cpp#L26-L28).

**Nozzle (Welcome-dialog sync).** A tool definition matches when `features.nozzle_diameter` is within ±0.01 and `nozzle_high_flow` is equal. The known definitions are 0.25, 0.3, 0.4, 0.5, 0.6, 0.8, and 0.4/0.5/0.6/0.8 HF [WelcomeDialog.cpp:499-542](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/App/WelcomeDialog.cpp#L499-L542).

**Filament (on `SELECT_PRINTER`)** [PrinterPresetSelector.cpp:46-150](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/Preset/PrinterPresetSelector.cpp#L46-L150):
* For each top-level tool `"N"`, PrusaSlicer reads `material_package_instance.package.material.type`. MMU slots `"0.x"` are ignored.
* It picks the shortest compatible preset whose `filament_type` equals that type, preferring names starting with `Prusament…`, then `Generic…`.
* The material's `uuid`, brand and name are ignored.
* **[I]** Connect's types follow the material database (`TPU`, `PA11`, …) while presets use `filament_type` (`FLEX`, `PA`, …), so some materials never match.

**Printer state** (`connect_state` and the MQTT `state` payload): `OFFLINE`, `PRINTING`, `PAUSED`, `STOPPED`, `IDLE`, `FINISHED`, `READY`, `ATTENTION`, `BUSY`, `ERROR` [ConnectPrinter.cpp:10-47](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/ConnectPrinter/ConnectPrinter.cpp#L10-L47).
* The firmware's `UNKNOWN` has no mapping.
* State is display-only: any Connect printer can be selected.

**2.9.7** matched the v1 `printer_model` string against the preset's `printer_model`, with `supported_printer_models` deciding compatibility [UserAccountUtils.cpp:110-310](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/src/slic3r/GUI/UserAccountUtils.cpp#L110-L310).

---

## Material database and favorites (3.0)

* **Favorites:** `POST https://connect-api.prusa3d.com/graphql` with `{"query":"{ warehouse { favoriteMaterials { material { uuid } } } }"}` returns `data.warehouse.favoriteMaterials[].material.uuid`. A non-empty `errors[]` is treated as failure [ConnectFavoriteMaterials.cpp:10-76](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/ConnectPrinter/ConnectFavoriteMaterials.cpp#L10-L76).
* **Local copy of the material database:** PrusaSlicer bundles `matdb.zip`. The build downloads it from `slicer-assets.prusa3d.com/matdb.zip` [matdb.cmake:1-19](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/deps/+matdb/matdb.cmake#L1-L19), and the client loads it [MatDbClient.cpp:41-120](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/MatDb/MatDbClient.cpp#L41-L120).
  * `index.json` holds `brands:[{id,sg,n}]` and `materials:[{id,n,t,bs,i}]`.
  * Each brand has a `<brand_slug>.json` with `materials:[{id,sg,n,c,a,t,pc,sc,tg}]`.
  * Key legend: `id` uuid, `sg` slug, `n` name, `t` type, `bs` brand slug, `i` index, `c` class, `a` abbreviation, `pc`/`sc` primary/secondary color, `tg` tags.
* **Shared UUIDs:** the material UUIDs are the same ones Connect uses in `material_package_instance.package.material.uuid` and in the favorites list. **[I]** This is Prusa's material DB (the same data behind OpenPrintTag/ANFC spools).

---

## OctoPrint-compatible upload shim

Connect also exposes a small **OctoPrint/PrusaLink-compatible** API at `https://connect.prusa3d.com/api/*`. It authenticates with a **per-printer API key** (`prusaconnect_api_key` on the REST printer object, labelled "Prusa Connect API key" in the UI).

Users:
* **OrcaSlicer's "PrusaConnect" host type**, which pre-fills `https://connect.prusa3d.com` [PhysicalPrinterDialog.cpp:639-645](https://github.com/OrcaSlicer/OrcaSlicer/blob/d0ca537ebe36ed21a99a656720dacf3aae859e37/src/slic3r/GUI/PhysicalPrinterDialog.cpp#L639-L645);
* **PrusaSlicer ≤2.9's legacy "PrusaConnect" host.** It was removed in 3.0: "PrusaConnect was removed and PrusaConnectNew was renamed to PrusaConnect" [ConfigLegacy.cpp:981-982](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/Config/ConfigLegacy.cpp#L981-L982).

| Method | Path | Headers | Body | Response |
|---|---|---|---|---|
| GET | `/api/version` | `X-Api-Key: <key>` | – | JSON with `api`; `text` starting with `PrusaLink` or `OctoPrint`; optional `capabilities.upload-by-put` |
| POST | `/api/files/local` | `X-Api-Key`, `Accept-Language: <2-letter>` | multipart: `path` (folder), `file`, and `to_print=True` **or** `to_queue=True` | `200` = done. **`202` = done with a warning**; the body text is shown to the user |
| PUT | `/api/v1/files/local/<escaped path>` | `X-Api-Key`, `Content-Type: text/x.gcode`, `Overwrite: ?1`, `Print-After-Upload: ?1` | Raw file | Used only if `/api/version` reports `upload-by-put: true` |

Sources: [OctoPrint.cpp:1073-1155](https://github.com/OrcaSlicer/OrcaSlicer/blob/d0ca537ebe36ed21a99a656720dacf3aae859e37/src/slic3r/Utils/OctoPrint.cpp#L1073-L1155), [OctoPrint.hpp:107-119](https://github.com/OrcaSlicer/OrcaSlicer/blob/d0ca537ebe36ed21a99a656720dacf3aae859e37/src/slic3r/Utils/OctoPrint.hpp#L107-L119), [OctoPrint.cpp](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/src/slic3r/Utils/OctoPrint.cpp).

* **[verified]** `GET /api/version` with a printer's `prusaconnect_api_key` returns `200` and `{"api":"0.1","server":…,"text":"OctoPrint 1.1.0","note":…}`.
  * It reports **no `capabilities`**, so slicers fall back to the multipart `POST /api/files/local` path.
  * Without the key it returns `401`.
* **HTTP Digest:** OrcaSlicer notes that Connect does **not** allow it here; only the API key works.
* **Upload-and-print prompt:** Orca asks "Is the printer ready? Is the print sheet in place, empty and clean?" before an upload-and-print [Plater.cpp:21604-21609](https://github.com/OrcaSlicer/OrcaSlicer/blob/d0ca537ebe36ed21a99a656720dacf3aae859e37/src/slic3r/GUI/Plater.cpp#L21604-L21609), which suggests `to_print` also marks the printer ready **[I]**.

```bash
curl -H "X-Api-Key: $PRINTER_KEY" https://connect.prusa3d.com/api/version
curl -H "X-Api-Key: $PRINTER_KEY" -F path= -F to_print=True -F file=@part.bgcode \
     https://connect.prusa3d.com/api/files/local
```

---

## Other Prusa services the slicer touches

* **Printables:** `POST https://www.printables.com/auth/get-secret-token` with `{"accessToken":"<Account JWT>"}` and `Origin: https://www.printables.com` returns `{"secretToken":…}`. It is pushed into the Printables webview as `{event:"secretTokenChange", secretToken}` [UserAccountCommunication.cpp:151-177](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/UserAccount/UserAccountCommunication.cpp#L151-L177).
* **Deep links:** `prusaslicer://open?file=<url-encoded https URL>` downloads a model. The URL must be `https`, and the host must be on a Prusa / Printables / Thingiverse / Cults3D allow-list [FileDownloaderInteractor.cpp:41-122](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/FileDownloader/FileDownloaderInteractor.cpp#L41-L122).
* **Preset repository:** `GET https://preset-repo-api.prusa3d.com/v2/repos` (3.0) or `/v1/repos` (2.9), with Bearer. Then it fetches the vendor index zips and manifests from the URLs the repo list gives.

---
Pages: [Overview](Prusa-Connect-API) · [Authentication](Prusa-Connect-API-Authentication) · [Printer protocol](Prusa-Connect-API-Printer-Protocol) · [REST](Prusa-Connect-API-REST) · [GraphQL & MQTT](Prusa-Connect-API-GraphQL-and-MQTT) · **Slicer integration** · [Cameras](Prusa-Connect-API-Cameras) · [Enums](Prusa-Connect-API-Enums)
