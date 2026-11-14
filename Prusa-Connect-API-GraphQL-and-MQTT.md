# Prusa Connect API: GraphQL and MQTT

The newer Connect features use two channels next to REST:
* a GraphQL endpoint, for organizations, cameras, materials and warehouse, and per-tool telemetry;
* an MQTT-over-WebSocket broker, for live updates.

Both accept the same Prusa Account JWT as REST.

← Back to [Prusa Connect API overview](Prusa-Connect-API) · Label key: **[O]** observed, **[I]** inferred

---

## GraphQL

**Endpoint:** `POST https://connect-api.prusa3d.com/graphql`. It can be overridden in PrusaSlicer with `PRUSA_CONNECT_API_URL` [ServiceConfig.hpp:49](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/include/Slic3r/Biz/Network/ServiceConfig.hpp#L49).

**Headers:**

```http
Authorization: Bearer <JWT>
Content-Type: application/json
graphql-client-name: connect-web        # sent by the web app; PrusaSlicer omits it
```

**Conventions [O]:**
* Lists are Relay connections: `edges { node }`, `pageInfo { hasNextPage endCursor }`, and `first` / `after` arguments.
* Errors come back with HTTP 200, either as union members (`... on ConnectError { message }`, `CameraServiceError`, `AuthorizationServiceError { errorCode message translationKey }`) or in a top-level `errors[]`.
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

**Schema introspection:** not tested; that would need an authenticated call. If introspection is enabled, it would give the full input types such as `PrinterUpdateInput`.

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

| Topic | Payload |
|---|---|
| `v1/devices/printers/{uuid}/data/online` | `"true"` / `"1"` |
| `v1/devices/printers/{uuid}/data/state` | Printer state string, e.g. `PRINTING` |
| `v1/devices/printers/{uuid}/data/material` | Material name |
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
| `v1/devices/printers/{uuid}/dialog` | JSON dialog, which the web app stores as `dialog_info` |
| `v2/devices/printers/{uuid}/data/current-job` | Current job id; empty means none |
| `v2/devices/printers/{uuid}/jobs/{job_id}/data/{progress,time-remaining,print-height,state}` | Number or string |

* **Subscribing:** the web app subscribes with `v1/devices/printers/{uuid}/data/#`. PrusaSlicer subscribes to `…/data/state` and `…/data/tools/+/mpi/changed` for every printer it knows about.
* **Fallback:** if no message arrives for more than 30 s, the web app falls back to polling REST.

**[I]** It is not known whether the broker's ACLs limit subscriptions to printers the token's user can see. Nothing indicates a write path; it looks subscribe-only for clients.

---
Pages: [Overview](Prusa-Connect-API) · [Authentication](Prusa-Connect-API-Authentication) · [Printer protocol](Prusa-Connect-API-Printer-Protocol) · [REST](Prusa-Connect-API-REST) · **GraphQL & MQTT** · [Slicer integration](Prusa-Connect-API-Slicer-Integration) · [Cameras](Prusa-Connect-API-Cameras) · [Enums](Prusa-Connect-API-Enums)
