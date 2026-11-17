# Prusa Connect API: cameras

Cameras are the only part of Connect that Prusa documents publicly:

* **Current:** [Prusa Camera Service docs](https://camera-service.prusa3d.com/docs/). OpenAPI 3 at `/docs/openapi.yaml`, plus an `llms.txt`.
* **Deprecated:** [Prusa Connect Camera API](https://connect.prusa3d.com/docs/cameras/), with an `openapi/openapi.yaml`.

This page summarizes those docs and adds what the open-source clients and the web app show beyond them.

← Back to [Prusa Connect API overview](Prusa-Connect-API) · Label key: **[O]** observed, **[I]** inferred, **[verified]** confirmed against a live account, **[S]** consistent with Prusa's self-hosted Connect server source ([prusa3d/prusa-connect](https://github.com/prusa3d/prusa-connect) v0.1.0-beta.1)

## Three ways a camera gets a token

| Kind | How it registers | Credentials it gets |
|---|---|---|
| **"Other" camera** (Raspberry Pi script, ESP32-CAM, …) | A user clicks Camera → Add → *other camera* in Connect. GraphQL `CameraCreateToken(printerUuid, cameraType)`; legacy REST `POST /app/printers/{uuid}/camera?origin=OTHER` | A 20-character `Token`. The camera makes up its own `Fingerprint` (16–64 chars), which is bound on first use |
| **Web camera** (browser) | `origin=WEB` | As above |
| **Printer-attached camera** (PrusaLink, Buddy3D camera) | `POST /p/camera` with the **printer's** `Token` and `Fingerprint` | Response header `Token` = camera token |

### `POST /p/camera` body (Python SDK)

[models.py:198-224](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/models.py#L198-L224) [camera.py:286-323](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/camera.py#L286-L323)

```json
{"config": {"camera_id": "<12 chars>", "name": "…", "trigger_scheme": "THIRTY_SEC",
            "resolution": {"width": 1280, "height": 720}, "rotation": 0,
            "exposure": 0.0, "focus": 0.0, "token": "<only if already registered>"},
 "options": {"available_resolutions": [{"width": 1280, "height": 720}]},
 "capabilities": ["trigger_scheme", "imaging", "resolution", "rotation", "exposure", "focus"],
 "fingerprint": "<sha256 hex of camera_id>"}
```

Field details:
* `camera_id` = `urlsafe_b64(blake2b(plaintext_id, digest_size=9))` [camera_driver.py:103-107](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/camera_driver.py#L103-L107)
* `rotation` ∈ {0, 90, 180, 270}; `exposure` −2…2; `focus` 0…1

## Uploading snapshots

### Current: `camera-service.prusa3d.com`

| Method | Path | Body | Notes |
|---|---|---|---|
| GET / PUT | `/v1/camera-info` | `{config{name≤32,path,driver,trigger_scheme,rotation,resolution,network_info}, features[], device{type,manufacturer,model,firmware_version,hardware_version,protobuf_version}}` | Unknown keys → `422` |
| PUT | `/v1/snapshot` | Raw JPEG | ≤ **1 MB**; `Content-Length` required (chunked → `411`); **6 uploads/min** per camera; only the latest is kept |

* **Required headers:** `Token`, `Fingerprint` and **`User-Agent`**. A missing `User-Agent` gets a `400`.
* **First call:** it must happen within **15 minutes** of creating the camera. That call binds the fingerprint.

### Deprecated: `connect.prusa3d.com/c/*`

* `PUT /c/snapshot`: JPEG, ≤16 MB, `Content-Type: image/jpg`
* `PUT /c/info`: JSON `{config{name,path,driver,trigger_scheme,resolution,network_info,firmware,manufacturer,model}, options, capabilities}`
* **Headers:** `Token`, `Fingerprint`, plus `Timestamp` in the SDK.
* **Optional query:** `?printer_uuid=` exists but is never set by the SDK [camera.py:29-78](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/camera.py#L29-L78).
* **Auth failure:** on a `401`/`403` the SDK forgets the camera token and re-registers [camera_controller.py:166-188](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/camera_controller.py#L166-L188).
* **Still in use:** the official [ESP32-CAM firmware](https://github.com/prusa3d/Prusa-Firmware-ESP32-Cam) and most community uploaders use these endpoints.

**Trigger schemes:**

| Value | Meaning | Source |
|---|---|---|
| `TEN_SEC` | Every 10 s | SDK and docs |
| `THIRTY_SEC` | Every 30 s (default) | SDK and docs |
| `SIXTY_SEC` | Every 60 s | SDK and docs |
| `EACH_LAYER` | Every layer change | SDK and docs |
| `FIFTH_LAYER` | Every fifth layer change | SDK and docs |
| `MANUAL` | Manual | SDK and docs |
| `GCODE` | Triggered from G-code | Docs only |
| `TEN_MIN` | Every 10 min | Docs only |

## Viewing cameras (users)

* **Listing and managing:** GraphQL `CamerasByPrinter`, `DefaultCameraByPrinter`, `CameraDelete`, `SetCameraRotation`, `CameraChangeOrder` (see [GraphQL](Prusa-Connect-API-GraphQL-and-MQTT)). `CameraFields.snapshots.lastSnapshotUrl` gives the latest image.
* **Legacy REST (community):** `GET /app/cameras`, `GET /app/printers/{uuid}/cameras`, `GET /app/cameras/{camera_id}/snapshots/last`.
* **Live view (WebRTC) [O]:**
  * Signaling is Socket.IO to `camera-signaling.prusa3d.com` (path `/socket.io`) with `auth:{token: <camera token>}`.
  * **[S]** A design record of Prusa's self-hosted server says a cloud camera uploads its pictures over HTTPS and takes commands over Socket.IO, so the camera side uses Socket.IO too. It names no host ([ADR-20261106-2er:19-20](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/decisions/20261106-2er-a-module-hands-a-frame-to-a-push-camera.md?plain=1#L19-L20)).
  * ICE config comes from `GET https://camera-service-api.prusa3d.com/v1/camera-webrtc-config` with a Bearer token.
  * The signaling messages are protobuf. [dcode/python-prusa-connect-sdk-client](https://github.com/dcode/python-prusa-connect-sdk-client) keeps a reconstructed `.proto`.

## Enums

* **Camera `origin`:** `LINK`, `WEB`, `OTHER`
* **Device `type`** (camera-service): `Buddy3D`, `ESP32`, `WEB`, `LINK`, `INTERNAL`
* **Capabilities:** `trigger_scheme`, `imaging`, `resolution`, `rotation`, `exposure`, `focus`

---
Pages: [Overview](Prusa-Connect-API) · [Authentication](Prusa-Connect-API-Authentication) · [Printer protocol](Prusa-Connect-API-Printer-Protocol) · [REST](Prusa-Connect-API-REST) · [GraphQL & MQTT](Prusa-Connect-API-GraphQL-and-MQTT) · [Slicer integration](Prusa-Connect-API-Slicer-Integration) · **Cameras** · [Enums](Prusa-Connect-API-Enums)
