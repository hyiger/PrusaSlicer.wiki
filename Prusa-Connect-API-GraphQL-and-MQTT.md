# Prusa Connect API: GraphQL and MQTT

The newer Connect features use two channels next to REST:
* a GraphQL endpoint, for organizations, cameras, materials and warehouse, and per-tool telemetry;
* an MQTT-over-WebSocket broker, for live updates.

Both accept the same Prusa Account JWT as REST.

← Back to [Prusa Connect API overview](Prusa-Connect-API) · Label key: **[O]** observed, **[I]** inferred, **[verified]** confirmed against a live account, **[S]** consistent with Prusa's self-hosted Connect server source ([prusa3d/prusa-connect](https://github.com/prusa3d/prusa-connect) v0.1.0-beta.1)

---

## GraphQL

**Endpoint:** `POST https://connect-api.prusa3d.com/graphql`. It can be overridden in PrusaSlicer with `PRUSA_CONNECT_API_URL` [ServiceConfig.hpp:49](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/include/Slic3r/Biz/Network/ServiceConfig.hpp#L49). **[S]** Prusa's self-hosted server reserves the same path, `/graphql`, and says the cloud's own integrations post to it ([config.yaml:479-481](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/config/config.yaml?plain=1#L479-L481)).

**Headers:**

```http
Authorization: Bearer <JWT>
Content-Type: application/json
graphql-client-name: connect-web        # sent by the web app; PrusaSlicer omits it
```

**Conventions [O]:**
* Lists are Relay connections: `edges { node }`, `pageInfo { hasNextPage endCursor }`, and `first` / `after` arguments.
* Errors come back with HTTP 200, either as union members (`... on ConnectError { message }`, `CameraServiceError`, `AuthorizationServiceError { errorCode message translationKey }`) or in a top-level `errors[]`. **[S]** for `ConnectError`: a design record of Prusa's self-hosted server describes a `ConnectError` inside `data` as the cloud's error shape ([ADR-20260910-cqq:83-85](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/decisions/20260910-cqq-graphql-and-the-old-schemas-are-modules.md?plain=1#L83-L85)).
* On a 401 the web app refreshes the token once and retries.
* IDs differ from REST. GraphQL uses UUID `organizationId` and `printerId`; REST uses integer `team_id` and `printer_uuid`. A REST team object carries `organization_id` to bridge the two.

**Root namespaces:** `authorization`, `camera`, `printer`, `materialdb`, `warehouse`, `subscription`.

### Operations found in the web app

There are 49 operations and 6 fragments, recovered from `web:api-aiH6xMA_.js`. Names only; field selections are summarized after the table.

| Area | Queries | Mutations |
|---|---|---|
| Me / organizations | `GetMe`, `GetSubscriptionUsage`, `GetOrganizationUsers`, `GetRoles`, `GetMyInvitations`, `GetUserInvitation`, `GetUserInvitations`, `GetOrganizationOwnerChangeRequest` | `InviteUser(organizationId, email, roleIds)`, `DeleteInvite`, `AcceptUserInvite`, `RejectUserInvite`, `Request/Accept/Reject/CancelOrganizationOwnerChange`, `AcceptTermsAndConditions` |
| Cameras | `CamerasByPrinter(printerUuid, first, after)`, `DefaultCameraByPrinter` | `CameraCreateToken(printerUuid, cameraType)`, `CameraDelete(cameraUuid)`, `CameraChangeOrder`, `SetCameraRotation` |
| Printers | `GetPrinterFffTelemetry`, `GetPrintersFffTelemetry`, `GetPrinterSlxTelemetry`, `GetPrinterCxTelemetry`, `GetPrinterWxTelemetry`, `GetPrinterBlockingReasons`, `GetPrinterPipelines`, `GetUnsupportedFirmwarePrinters` | `UpdatePrinterMaterial` (calls `printer.updatePrinter(organizationId, printerId, printer: PrinterUpdateInput)`) |
| Jobs | `JobSnapshots`, `JobMaterialConsumption`, `SpoolJobs` | |
| Material DB | `MaterialBrands`, `MaterialPackages`, `MaterialByUuid`, `FffMaterialTypes` | |
| Warehouse (spools) | `GetWarehouseItems`, `GetWarehouseItemHistory`, `WarehouseMaterials` | `CreateWarehouseItems`, `UpdateWarehouseItem`, `DeleteWarehouseItem`, `AddFavoriteMaterial`, `RemoveFavoriteMaterial`, `CreateCustomMaterial` |

Fragments: `CameraFields`, `PrintProfileFields`, `WashProfileFields`, `CureProfileFields`, `PrintAreaFillProfileFields`, `ReportMachineInstanceFields`.

**Notable selections [O]:**
* **`GetMe`:** `me { id email enabledFeatures conditionsSigned organizations { id name owner subscription { usage(kind: storage | connect_farm_printers | warehouse_items) } } }`
* **FFF printer telemetry:** `printer.printer(organizationId, printerId) { fff { hasMmuEnabled tools { id class type features { nozzleDiameter nozzleHighFlow nozzleHardened nozzleHighTemp } feeder { type model numSlots enabled } telemetry { active temp targetTemp } materialPackageInstance { … } } } blockingReasons { canBeEvaluated isPresent name } }`
* **Other printer families:** `slx`, `cx` and `wx` variants exist for the SLA, CX and WX product lines (see [printer types](Prusa-Connect-API-Enums#printer-types)).
* **`CameraFields`:** `id name type token snapshots { lastSnapshotUrl } features capabilities firmwareVersion hardwareVersion rotation config createdAt registeredAt registrationValidUntil webcamUrl`

### The one query PrusaSlicer sends

[ConnectFavoriteMaterials.cpp:11-18](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/ConnectPrinter/ConnectFavoriteMaterials.cpp#L11-L18)

```json
{"query":"{ warehouse { favoriteMaterials { material { uuid } } } }"}
```

Response: `data.warehouse.favoriteMaterials[].material.uuid`. **[I]** These UUIDs match `material_package_instance.package.material.uuid` in printer data and the `uuid` that ANFC/OpenPrintTag-equipped printers report in `INFO` ([printer protocol](Prusa-Connect-API-Printer-Protocol#8-events)).

**Schema introspection is disabled [verified].** A `{ __schema { … } }` query returns HTTP 200 with `errors[]`: "GraphQL introspection has been disabled, but the requested query contained the field "__schema"". The schema can only be reconstructed from the operations the clients send.

**[verified]** The favorite-materials query above works with a Connect web-app token, without the `graphql-client-name` header being required.

---

## MQTT (live updates)

**Broker:** `wss://mqtt.prusa3d.com:8084/mqtt` [ConnectPrinterService.cpp:16](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/ConnectPrinter/ConnectPrinterService.cpp#L16) `web:useMqttService-*.js`

| | Web app | PrusaSlicer 3.0 |
|---|---|---|
| username | Prusa Account user id (JWT `sub`) | `id` from `GET account/api/v1/me/` (the same value) |
| password | Access JWT | Access JWT |
| clientId | `connect_web_{userId}_{timestamp}` | `PrusaSlicer-<version>+<build>` |
| session | `clean: true` | clean session; QoS 0 |
| token refresh | Swap the password and reconnect | Reconnect with the new token [ConnectPrinterService.cpp:175-241](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/ConnectPrinter/ConnectPrinterService.cpp#L175-L241) |

PrusaSlicer disables TLS server-certificate verification for this connection [MqttSubscriber.cpp:41](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/Network/MqttSubscriber.cpp#L41).

### Topics [O]

Payloads are plain strings or numbers, not JSON, except `dialog`.

**[verified]** against a live account (November 2026):
* A hand-written MQTT 3.1.1 client with its own client id connected (CONNACK 0) and subscribed to one printer's `v1/devices/printers/{uuid}/#` and `v2/devices/printers/{uuid}/#` (SUBACK 0).
* **All `data/*` values are retained**, so a new subscriber immediately gets the current state.
* The topics received from an idle CORE One INDX were:
  * `data/online` (`1`), `data/state` (`IDLE`), `data/speed` (`100`), `data/material` (`---` when none is loaded), `data/axis-z`;
  * `data/temp/{nozzle,heatbed}/{current,target}` and `data/temp/chamber/current`;
  * **`data/tools/active`** (the active tool number);
  * `dialog`;
  * job-state topics under both `v1` and `v2` (see the table).

| Topic | Payload |
|---|---|
| `v1/devices/printers/{uuid}/data/online` | `"true"` / `"1"` |
| `v1/devices/printers/{uuid}/data/state` | Printer state string, e.g. `PRINTING` |
| `v1/devices/printers/{uuid}/data/material` | Material name; `---` when none is loaded |
| `v1/devices/printers/{uuid}/data/tools/active` | Active tool number **[verified]** |
| `v1/devices/printers/{uuid}/data/speed` | Number |
| `v1/devices/printers/{uuid}/data/axis-x` / `axis-y` / `axis-z` | Number |
| `v1/devices/printers/{uuid}/data/temp/nozzle/current`, `…/target` | Number |
| `v1/devices/printers/{uuid}/data/temp/heatbed/current`, `…/target` | Number |
| `v1/devices/printers/{uuid}/data/temp/{chamber,heatbreak,ambient,psu}/current` | Number |
| `v1/devices/printers/{uuid}/data/chamber/led-intensity` | Number |
| `v1/devices/printers/{uuid}/data/job-progress` | Number |
| `v1/devices/printers/{uuid}/data/blocking-reasons` | |
| `v1/devices/printers/{uuid}/data/tools/{n}/temp/nozzle/current` | Number |
| `v1/devices/printers/{uuid}/data/tools/{n}/mpi/consumed-weight` | Number |
| `v1/devices/printers/{uuid}/data/tools/{n}/mpi/changed` | Ignored. A change signal: PrusaSlicer re-fetches `/slicer/v2/printers` |
| `v1/devices/printers/{uuid}/dialog` | JSON `{id, key, code, title, text, buttons}` **[verified]**, the same fields as the printer's `STATE_CHANGED` dialog data. The web app stores it as `dialog_info` |
| `v1/devices/printers/{uuid}/jobs/{job_id}/data/state` | Job state, e.g. `FIN_OK`; `{job_id}` is the **numeric** printer job id **[verified]** |
| `v2/devices/printers/{uuid}/data/current-job` | Current job id; empty means none |
| `v2/devices/printers/{uuid}/jobs/{job_uuid}/data/{progress,time-remaining,print-height,state}` | Number or string. **[verified]** In v2 the job is keyed by a **UUID**, not the numeric job id |

* **Subscribing:** the web app subscribes with `v1/devices/printers/{uuid}/data/#`. PrusaSlicer subscribes to `…/data/state` and `…/data/tools/+/mpi/changed` for every printer it knows about.
* **Fallback:** if no message arrives for more than 30 s, the web app falls back to polling REST.
* **Naming [S]:** Prusa's own earlier local Connect server published under the same `v1/devices/printers/{uuid}/` names: `data/online`, `data/state`, `data/speed`, `data/axis-x`/`-y`/`-z`, `data/temp/heatbed/{current,target}`, `data/temp/chamber/current`, `data/job-progress`, `data/blocking-reasons`, `dialog` (JSON with the same six fields) and `jobs/{job_id}/data/state`, which it described as compatible with Connect's job topics ([shipping-asyncapi.yaml:1-18](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/adapters/events/mqtt/testdata/shipping-asyncapi.yaml?plain=1#L1-L18), [shipping-asyncapi.yaml:379-448](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/adapters/events/mqtt/testdata/shipping-asyncapi.yaml?plain=1#L379-L448)). It also had printer-wide `data/material` and `data/temp/nozzle/…` topics, and the current docs call the `v1/` names the Prusa Connect naming convention ([mqtt-overview.md:23-25](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/mqtt-overview.md?plain=1#L23-L25), [mqtt-overview.md:125-128](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/mqtt-overview.md?plain=1#L125-L128)). This backs the names only, not the cloud's retained flags, payloads or ACLs.

**Unknown:** whether the broker's ACLs limit subscriptions to printers the token's user can see. This was deliberately not probed. **[I]** Nothing indicates a write path; it looks subscribe-only for clients.

---
Pages: [Overview](Prusa-Connect-API) · [Authentication](Prusa-Connect-API-Authentication) · [Printer protocol](Prusa-Connect-API-Printer-Protocol) · [REST](Prusa-Connect-API-REST) · **GraphQL & MQTT** · [Slicer integration](Prusa-Connect-API-Slicer-Integration) · [Cameras](Prusa-Connect-API-Cameras) · [Enums](Prusa-Connect-API-Enums)
