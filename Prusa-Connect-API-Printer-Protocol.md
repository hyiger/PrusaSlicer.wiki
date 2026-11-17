# Prusa Connect API: printer protocol (`/p/*`)

This is how a printer talks to Connect: registration, telemetry, events and commands, and file transfers. There are two implementations:

* **Buddy firmware** (MINI, MK3.5/3.9/4, XL, CORE One/L, INDX), C++. Uses a **WebSocket**.
* **Prusa Connect SDK for printers** (Python), used by **PrusaLink** (MK2.5/MK3, SL1). Uses plain **HTTP polling**.

Both send the same message vocabulary. They differ in transport and in some fields.

Prusa's open-source [self-hosted Connect server](https://github.com/prusa3d/prusa-connect) implements the server side of the Buddy WebSocket transport, so a stock printer can register with it. Its source is a second, server-side check on this page; claims it confirms are marked **[S]**.

← Back to [Prusa Connect API overview](Prusa-Connect-API) · Label key: **[O]** observed in source, **[I]** inferred, **[S]** consistent with Prusa's self-hosted Connect server source ([prusa3d/prusa-connect](https://github.com/prusa3d/prusa-connect) v0.1.0-beta.1)

---

## 1. Hosts and configuration

| | Buddy firmware | Python SDK / PrusaLink |
|---|---|---|
| Default host | `buddy-a.connect.prusa3d.com:443`, TLS. Stored compressed as `buddy-a.\x01\x01` [defaults.hpp:75-84](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/persistent_stores/store_instances/config_store/defaults.hpp#L75-L84) [hostname.cpp:10-13](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/hostname.cpp#L10-L13) **[S]** [printer-configuration.md:151-161](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/printer-configuration.md?plain=1#L151-L161) | `connect.prusa3d.com`, TLS, port 0 (443 with TLS, 80 without) [config.py:298-307](https://github.com/prusa3d/Prusa-Link/blob/c453996d50fe176b352b8164ac7b0a6520f918de/prusa/link/config.py#L298-L307) |
| iX | `connect.afs`, a local farm server, not the cloud | – |
| Settings file | `/usb/prusa_printer_settings.ini`, section `[service::connect]`: `hostname`, `token`, `port`, `tls`, `proxy_hostname`, `proxy_port`, `custom_cert` [marlin_printer.cpp:109-176](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/marlin_printer.cpp#L109-L176) **[S]** [prusa_printer_settings.ini.example:6-34](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/examples/prusa_printer_settings.ini.example#L6-L34). A custom CA cert goes at `/usb/connect.der`; when the INI asks for it, the firmware copies it to `/system/connect/connect.der` and reads it from there [marlin_printer.cpp:428-455](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/marlin_printer.cpp#L428-L455) [prusa_printer_settings.ini](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/doc/prusa_printer_settings.ini) | Same section; keys `hostname`, `tls`, `port`, `token` [__init__.py:362-375](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L362-L375) |
| Transport | WebSocket on every current printer (`WEBSOCKET` option) [ProjectOptions.cmake:834-843](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/ProjectOptions.cmake#L834-L843). The HTTP-polling code is still compiled in. | HTTP. One FIFO queue; 10 s timeout. A failed telemetry/event POST is dropped, not retried [__init__.py:758-835](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L758-L835) |

* **Loading the INI (Buddy).** A file with no `token` line clears the token the printer holds. A missing `port` becomes 443 with TLS and 80 without **[O]** [marlin_printer.cpp:442-450](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/marlin_printer.cpp#L442-L450) **[S]** [printer-configuration.md:69-70](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/printer-configuration.md?plain=1#L69-L70).
* **Hostname length (Buddy).** The stored hostname is at most 20 bytes [constants.hpp:20](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/persistent_stores/store_instances/config_store/constants.hpp#L20) **[O]**. A trailing `connect.prusa3d.com` or `prusa3d.com` is first shortened to 2 bytes, which is how `buddy-a.connect.prusa3d.com` fits [hostname.cpp:10-41](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/hostname.cpp#L10-L41). A longer name loads without an error but is stored cut short, and the printer then shows `DNS error` **[S]** [printer-configuration.md:251-275](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/printer-configuration.md?plain=1#L251-L275).

The web UI can generate a `prusa_printer_settings.ini` that already contains a token: Connect → printer → Settings → LAN settings, or the team token flow ([REST](Prusa-Connect-API-REST)) **[S]** [printer-configuration.md:135-149](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/printer-configuration.md?plain=1#L135-L149).

## 2. Printer identity

| Field | Buddy | SDK / PrusaLink |
|---|---|---|
| `sn` | From OTP | Printer SN |
| `fingerprint` | `SHA-256(STM32 UID ‖ MAC ‖ SN)` as **50 base32hex chars (`0-9A-V`)**. The JSON body sends all 50; the **`Fingerprint` header sends only the first 16** [support_utils.cpp:8-34](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/common/support_utils.cpp#L8-L34) [printer.hpp:47-53](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/printer.hpp#L47-L53) [connect.cpp:137](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L137) **[S]** [xbuddy.go:70-98](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/xbuddy.go#L70-L98) | Opaque. PrusaLink uses `sha256(SN).hexdigest()` [util.py:164-170](https://github.com/prusa3d/Prusa-Link/blob/c453996d50fe176b352b8164ac7b0a6520f918de/prusa/link/util.py#L164-L170) |
| `printer_type` | `"TYPE.VERSION.SUBVERSION"`, e.g. `7.10.0` = CORE One INDX **[S]** [profiles.json:1396-1397](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/printer/profile/profiles.json?plain=1#L1396-L1397). See [enums](Prusa-Connect-API-Enums#printer-types) | Same format, e.g. `1.3.1` |
| `firmware` | Firmware version string | Firmware/software version |

## 3. Registration (`/p/register`)

No `Token` is sent yet. A Buddy printer registers only when the user picks **Add Printer to Connect** on it. With no host or no token stored it sends nothing at all [connect.cpp:801-805](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L801-L805) **[S]** [printer-configuration.md:24-35](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/printer-configuration.md?plain=1#L24-L35).

1. **`POST /p/register`**, JSON body:
   ```json
   {"sn":"CZPX…","fingerprint":"…","printer_type":"7.10.0","firmware":"6.4.0+…"}
   ```
   `200` comes back with a response header **`Code: <temporary code>`** (≤25 chars in Buddy) [registrator.cpp:52-68](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/registrator.cpp#L52-L68) [__init__.py:707-741](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L707-L741) **[S]** [xbuddy.go:601-655](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/xbuddy.go#L601-L655).
2. The printer shows the code. The user enters it in Connect (web: *Add printer*, or `POST /app/printers {code,…}` in [REST](Prusa-Connect-API-REST#printers)). PrusaLink also offers the URL `{server}/add-printer/connect/{printer_type}/{code}[?name=…&location=…]` [connection.py:18-34](https://github.com/prusa3d/Prusa-Link/blob/c453996d50fe176b352b8164ac7b0a6520f918de/prusa/link/web/connection.py#L18-L34).
3. **`GET /p/register`** with header **`Code: <code>`**, polled every **5 s** (Buddy) [registrator.cpp:46](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/registrator.cpp#L46) or **1 s** (SDK; the code expires after **30 min**) [models.py:18](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/models.py#L18):
   * `202 Accepted` (or `204` in Buddy): not confirmed yet. A Buddy comment says "Accepted is what the docs say", so internal docs exist [registrator.cpp:204-225](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/registrator.cpp#L204-L225) **[S]** [prusa-xbuddy-websocket-protocol.md:94-114](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/prusa-xbuddy-websocket-protocol.md?plain=1#L94-L114).
   * `200 OK`: response header **`Token: <printer token>`** (≤20 chars) [printer.hpp:196](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/printer.hpp#L196) **[S]** [xbuddy.go:657-680](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/xbuddy.go#L657-L680). Save it; this is the permanent credential.

"Unregistering" in PrusaLink only blanks the token locally. There is no HTTP call [connection.py:136-150](https://github.com/prusa3d/Prusa-Link/blob/c453996d50fe176b352b8164ac7b0a6520f918de/prusa/link/web/connection.py#L136-L150).

## 4. Request headers after registration

| Header | Buddy | SDK | Notes |
|---|---|---|---|
| `Fingerprint` | ✓ (16 chars) | ✓ | |
| `Token` | ✓ | ✓ | Printer token. Connect can replace it with the `SET_TOKEN` command. |
| `Timestamp` | – | ✓ | Epoch seconds as a float with 0.1 s precision. This is when the item was queued, not when it was sent [util.py:15-19](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/util.py#L15-L19) |
| `User-Agent` | – | `Prusa-Connect-SDK-Printer/<ver>` | |
| `User-Agent-Printer` | ✓ model id, e.g. `COREONEINDX` | `str(printer_type)`, e.g. `1.3.1` | Buddy sends both on every request, `/p/register` and `/p/ws` included [httpc.cpp:218-219](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/common/http/httpc.cpp#L218-L219) [printer_model_data.hpp:137-145](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/include/common/printer_model_data.hpp#L137-L145) **[O]** **[S]** [xbuddy.go:63-68](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/xbuddy.go#L63-L68). SDK: [__init__.py:269-288](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L269-L288) |
| `User-Agent-Version` | ✓ firmware version | Firmware/software version | |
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
User-Agent-Printer: COREONEINDX
User-Agent-Version: …
```

* Expect `101 Switching Protocols` with `Sec-WebSocket-Protocol: prusa-connect` [connect.cpp:151-189](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L151-L189) [connect.cpp:559-637](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L559-L637) **[S]** [xbuddy.go:388](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/xbuddy.go#L388) [prusa-xbuddy-websocket-protocol.md:137-174](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/prusa-xbuddy-websocket-protocol.md?plain=1#L137-L174).
* Any other status: `400` means internal error, `401`/`403` auth error, anything else server error. The printer's menu shows these as `Bug`, `Unauthorized` and `Srv error` **[S]** [printer-configuration.md:194-212](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/printer-configuration.md?plain=1#L194-L212).

### TLS and frame limits [O]

These are firmware limits, so a server (Prusa's or anyone's) has to meet them:

* **TLS:** version 1.2 only, the certificate must chain to a trusted CA, and the hostname is checked. The firmware offers **one cipher suite**, `TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256`, so the server needs an ECDSA certificate [tls.cpp:174-185](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/tls/tls.cpp#L174-L185) **[S]** [listener.go:201-214](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/listener.go#L201-L214) [listener.go:415-434](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/listener.go#L415-L434).
* **TLS records:** the firmware reads each incoming TLS record into a 1024-byte buffer [cipher_config_ece.h:72-77](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/include/mbedtls/cipher_config_ece.h#L72-L77). Prusa's self-hosted server notes that it cannot join a handshake message split over several records, so the server's whole Certificate message must fit in 1024 bytes, which in practice means a single ECDSA leaf and no intermediate. It also caps each transfer chunk so that one write is one record of at most 1024 bytes **[S]** [certificates.md:46-55](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/certificates.md?plain=1#L46-L55) [transfer.go:59-71](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/transfer.go#L59-L71).
* **Custom CA:** DER only, no PEM, read from `/system/connect/connect.der` (firmware 6.4.0 to 6.9.2: `/internal/connect/connect.der` [tls.cpp@v6.9.2:126](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/a79f43e2486031e196d070c57055e67087df22a1/src/connect/tls/tls.cpp#L126)). A missing or unreadable file is a TLS error, not a fallback to the built-in CAs [tls.cpp:120-161](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/tls/tls.cpp#L120-L161). DER only: **[S]** [certificates.md:26-33](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/certificates.md?plain=1#L26-L33).
* **Frames from the server must not be masked.** A masked frame is a protocol error [websocket.cpp:112-117](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/common/http/websocket.cpp#L112-L117) **[S]** [prusa-xbuddy-websocket-protocol.md:178-184](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/prusa-xbuddy-websocket-protocol.md?plain=1#L178-L184).
* **No 64-bit frame lengths.** A frame that uses the 8-byte length form is refused, so one frame carries at most 65,535 bytes of payload [websocket.cpp:119-131](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/common/http/websocket.cpp#L119-L131) **[S]** [prusa-xbuddy-websocket-protocol.md:178-184](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/prusa-xbuddy-websocket-protocol.md?plain=1#L178-L184).
* **File size:** `file_id` and the offsets in an inline-transfer request are 32-bit, so a file of 4 GiB or more cannot be sent (as Prusa's self-hosted server notes in its [architecture page](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/architecture.md?plain=1#L78-L80)) **[S]** [transfer.go:91-93](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/transfer.go#L91-L93).

### Frames from the printer to the server

Each message is a single JSON text message; it may be split across continuation frames [connect.cpp:639-680](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L639-L680) **[S]** [link.go:252-260](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/link.go#L252-L260). A server tells the three kinds apart by content: an `event` key first, then `"transfer":"inline"`, and anything else is telemetry **[S]** [wire.go:237-271](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/wire.go#L237-L271):

| Message | How to recognize it |
|---|---|
| Telemetry | No `event` key; the last key is `state` |
| Event | Has `"event":"<NAME>"`, always the last key |
| Inline-transfer chunk request | `{"transfer":"inline", …}` (§10) |

* The printer sends a WS **ping after 15 s of silence** and answers server pings [connect.cpp:49-50](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L49-L50) **[S]** [link.go:72-85](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/link.go#L72-L85).
* In WS mode, telemetry goes out at least every 15 s [planner.cpp:96-113](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L96-L113) **[S]** [prusa-xbuddy-websocket-protocol.md:186-199](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/prusa-xbuddy-websocket-protocol.md?plain=1#L186-L199).

### Frames from the server to the printer

Every message is **1 type byte + 8 hex digits (32-bit id, no `0x`) + payload** [connect.cpp:357-557](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L357-L557) **[S]** [wire.go:13-31](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/wire.go#L13-L31) [prusa-xbuddy-websocket-protocol.md:319-340](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/prusa-xbuddy-websocket-protocol.md?plain=1#L319-L340):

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
    * `Content-Type: text/x.gcode` (Buddy also accepts `text/x-gcode`) → raw G-code. The SDK honors **`Force: 1`**, which allows it while printing.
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

* **Tool keys** are 0-based strings. With an MMU, `"0"` is the head and `"0.0"`…`"0.4"` are feeder slots (`"type": "FFF_FEEDER_SLOT"`) [tools.cpp:20-47](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/tools.cpp#L20-L47) **[S]** [tools.go:38-47](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/tools.go#L38-L47) [telemetrytools.go:55-66](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/telemetrytools.go#L55-L66).
* **Cadence (Buddy):** every 5 s while printing or busy, at least every 15 s otherwise, never faster than every 2 s; a full send every 5 min [planner.cpp:93-120](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L93-L120) **[S]** [prusa-xbuddy-websocket-protocol.md:186-199](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/prusa-xbuddy-websocket-protocol.md?plain=1#L186-L199).
* **Firmware before 8.0** sends an older shape. There is no `tools` object: `temp_nozzle`, `target_nozzle` and `material` describe the selected tool, and a printer with more than one tool adds `slot:{"1":{material,temp,fan_hotend,fan_print},…,active}`, keyed from `"1"` [render.cpp@7.0.1:179-251](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/852dedffe929cf95ea5031c9e8a8e234f1536d9d/src/connect/render.cpp#L179-L251) **[O]**. Prusa's self-hosted server reads both shapes **[S]** [telemetrytools.go:11-27](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/telemetrytools.go#L11-L27).

### PrusaLink fields (MK3 era) [model_classes.py:39-72](https://github.com/prusa3d/Prusa-Link/blob/c453996d50fe176b352b8164ac7b0a6520f918de/prusa/link/printer_adapter/structures/model_classes.py#L39-L72)

* Temperatures: `temp_nozzle`, `temp_bed`, `target_nozzle`, `target_bed`
* Axes: `axis_x/y/z`
* Fans: `fan_extruder`, `fan_hotend`, `fan_print`, and `target_fan_*`
* Job: `progress`, `time_printing`, `time_remaining`, `inaccurate_estimates`
* Other: `flow`, `speed`, `filament`, `material`, `odometer_x/y/z/e`, `total_filament`, `total_print_time`, `filament_change_in`
* MMU: `slot` = `{"active":1,"state":5,"progress":0,"command":"L1","1":{"material":"PLA","temp":215.0,…},…}`

The SDK adds `command_id`, `job_id` and the `transfer_*` fields by itself [__init__.py:340-349](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L340-L349).

## 8. Events

Envelope: `{event, [source], [data], [command_id], [job_id], [transfer_id], [reason], [machine_reason], [dialog_id], state}` [render.cpp:309-858](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/render.cpp#L309-L858) [models.py:148-163](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/models.py#L148-L163) **[S]** [wire.go:95-104](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/wire.go#L95-L104).

* Buddy omits `source`; the SDK always sends it (`CONNECT`, `WUI`, `FIRMWARE`, …).
* `reason` is free text. Buddy adds a machine-readable `machine_reason`: `TRANSFER_IN_PROGRESS`, `FILE_EXISTS`, `STORAGE_FAILURE`, `NOT_READY` or `NETWORK_FAILURE` [planner.cpp:298-320](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L298-L320).

| Event | Sent when | Key fields (`data` unless noted) | Who |
|---|---|---|---|
| `INFO` | On connect, after 10 s offline, when its content changes (e.g. a USB drive goes in or out) [planner.cpp:423-428](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L423-L428) [printer.cpp:205-276](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/printer.cpp#L205-L276), and on `SEND_INFO` **[S]** [files.go:17-22](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/files.go#L17-L22) | See below | both |
| `ACCEPTED` | Command queued (e.g. G-code; on Buddy, G-code only **[S]** [session.go:852-856](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/session.go#L852-L856)) | top-level `command_id` | both |
| `REJECTED` | Command refused | top-level `command_id`, `reason`. SDK adds `data.actual_command_id` when busy | both |
| `FINISHED` | Command done | `command_id`; any extra handler data | both |
| `FAILED` | Command failed | `reason`, `data.error` (SDK) | both |
| `STATE_CHANGED` | State/dialog change, `SET_PRINTER_READY`, `SEND_STATE_INFO` | Buddy: `code` (5-digit Prusa error code), `title`, `text`, `buttons:["Continue","Retry",…]`, plus top-level `dialog_id` **[S]** [inbound.go:689-697](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/inbound.go#L689-L697) | both |
| `JOB_INFO` | `START_PRINT`, `SEND_JOB_INFO` | `state` (`PRINTING`/`PAUSED`, or `FIN_OK`/`FIN_STOPPED` for the last 2 jobs; Buddy says `PAUSED` in every state other than `PRINTING`, even `ATTENTION` or `BUSY` [render.cpp:614-641](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/render.cpp#L614-L641) **[S]** [inbound.go:370-376](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/inbound.go#L370-L376)), `size`, `m_timestamp`, `display_name`, `path` (the 8.3 short name on Buddy [marlin_printer.cpp:217-220](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/marlin_printer.cpp#L217-L220) **[S]** [inbound.go:322-336](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/inbound.go#L322-L336)), `start_cmd_id`. SDK adds `time_printing`, `time_remaining`, `progress`, `from_sd`, `path_incomplete`, `mbl` | both |
| `FILE_INFO` | `SEND_FILE_INFO`. Buddy also sends one unasked for a newly created file, a finished download included [planner.cpp:494-511](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L494-L511) [transfer.cpp:597-606](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/transfers/transfer.cpp#L597-L606) **[S]** [files.go:17-22](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/files.go#L17-L22) | `preview` (base64 thumbnail), G-code metadata keys, `size`, `m_timestamp`, `read_only`, `display_name`, `type`, `path`. For a folder: `children[]`, `file_count` | both |
| `TRANSFER_INFO` | `SEND_TRANSFER_INFO`, download start (Buddy's answer to `START_CONNECT_DOWNLOAD` **[S]** [transfer.go:412-414](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/transfer.go#L412-L414)) | `type`, `size`, `transferred`, `progress`, `time_remaining`, `time_transferring`, `path`, `start_cmd_id`; SDK also `url`, `to_print` | both |
| `TRANSFER_FINISHED` / `_STOPPED` / `_ABORTED` | A transfer ended | `start_cmd_id`; SDK also `path`; `reason` on abort. Buddy: top-level `transfer_id` and no `command_id` **[S]** [transfer.go:23-37](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/transfer.go#L23-L37) | both |
| `FILE_CHANGED` | A file was added, removed or changed (Buddy reports a new file with `FILE_INFO` instead) | `free_space`, `new_path` / `old_path`, `rescan`, `file:{type,name,size,m_timestamp}` **[S]** [files.go:228-243](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/files.go#L228-L243) | both |
| `CANCELABLE_CHANGED` | The cancel-object list changed; also the answer to `CANCEL_OBJECT` / `UNCANCEL_OBJECT` | `objects:[{id,canceled}]` **[S]** [cancelobjects.go:3-16](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/cancelobjects.go#L3-L16) | Buddy |
| `MEDIUM_INSERTED` / `MEDIUM_EJECTED` | SD/USB inserted or removed | `root`, `files` (legacy tree) | SDK |
| `MESH_BED_DATA` | MBL finished | `mbl: [floats]` | SDK |
| `SLOT_EVENT` | MMU error | `code: "04xxx"` | SDK |

**`INFO` data, Buddy** [render.cpp:387-613](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/render.cpp#L387-L613):
* Identity: `firmware`, `printer_type`, `sn`, `fingerprint`, `appendix:false`
* `transfer_paused`
* `api_key`: the printer's **PrusaLink password**, sent only if one is set
* `storages:[{mountpoint:"/usb",type:"USB",read_only,free_space,is_sfn:true}]` **[S]** [files.go:376-386](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/files.go#L376-L386)
* `network_info:{lan_mac,lan_ipv4,wifi_ssid,wifi_mac,wifi_ipv4,hostname}` **[S]** [network.go:13-28](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/network.go#L13-L28)
* `tools`, keyed by tool **[S]** [tools.go:349-436](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/tools.go#L349-L436):
  * `type:"FFF_PRINT_HEAD"`
  * `features:{nozzle_diameter,nozzle_hardened,nozzle_high_flow}`
  * `feeder:{type:"MMU",model:"MMU3",base_model:"MMU3",slot_count}`
  * `material_package_instance:{class,uuid,actual_netto_full_weight,package:{class,uuid,nominal_netto_full_weight,material:{class,uuid,abbreviation,primary_color:{color_rgba},tags:["abrasive","filtration_recommended"],properties:{min/max_print_temperature,preheat_temperature,heatbreak_temperature,min/max/chamber_temperature,min/max_bed_temperature}}}}`
* `enclosure:{…}`, `addon_power`, `tool_count`

A `null` tool removes it; Connect *merges* INFO.

* **Firmware before 8.0** keys `tools` from `"1"`, each with `nozzle_diameter`, `high_flow`, `hardened` and `material` (`"---"` when empty), and adds `mmu:{enabled,version}` and `slots`. It has no `tool_count` and no `null` tools [render.cpp@7.0.1:386-437](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/852dedffe929cf95ea5031c9e8a8e234f1536d9d/src/connect/render.cpp#L386-L437) **[O]** **[S]** [tools.go:12-47](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/tools.go#L12-L47).
* **A quick reconnect does not resend `INFO`.** A new socket only resets telemetry; a reconnect brings `INFO` only after 10 s without a successful exchange [connect.cpp:831-837](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L831-L837) [planner.cpp:576-588](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L576-L588) **[O]**. So a server that needs a fresh `INFO` after a reconnect sends `SEND_INFO` itself, as Prusa's self-hosted server does **[S]** [link.go:139-147](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/link.go#L139-L147).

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

Format: `{"command":"NAME","args":[…],"kwargs":{…}}`. Only **`kwargs`** is read; `args` is legacy [command.cpp:285](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L285). A command with no arguments may leave `kwargs` out **[S]** [wire.go:60-74](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/wire.go#L60-L74). Paths are `/usb/…` on Buddy and `/<storage name>/…` on PrusaLink.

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
| `START_CONNECT_DOWNLOAD` (Buddy alias `START_INLINE_DOWNLOAD`) | `path`, `team_id`, `hash`, `orig_size` (Buddy); `printing`, `selecting` (SDK) | `TRANSFER_INFO` (Buddy), `FINISHED` (SDK) | ✓ | ✓ |
| `START_URL_DOWNLOAD` | `path`, `url`, `printing`, `selecting` | `TRANSFER_INFO` | | ✓ |
| `START_ENCRYPTED_DOWNLOAD` | `path`, `key` (32 hex), `iv` (32 hex), `orig_size`, `port` | | HTTP-mode builds only | |
| `STOP_TRANSFER` | (`transfer_id`) | `FINISHED` | ✓ | ✓ |
| `SET_TOKEN` | `token` (≤20 chars) | `FINISHED` | ✓ | |
| `RESET_PRINTER` / `RESET` | – | None on Buddy: it reboots and drops the connection. (Priority command in the SDK) | ✓ | ✓ |
| `DIALOG_ACTION` | `dialog_id`, `button` (e.g. `"Continue"`; see [enums](Prusa-Connect-API-Enums#dialog-buttons)) | `FINISHED` or `REJECTED` | ✓ | stub |
| `SET_VALUE` | One property per command: `hostname`, `tools.N.nozzle_diameter`, `tools.N.hardened`, `tools.N.high_flow`, `chamber.target_temp`, `chamber.fan_pwm_target`, `chamber.led_intensity`, `addon_power`, `enclosure_enabled`, `enclosure_printing_filtration`, `enclosure_postprint`, `enclosure_postprint_filtration_time` | `FINISHED` or `REJECTED` | ✓ | not implemented |
| `CANCEL_OBJECT` / `UNCANCEL_OBJECT` | `id` | `CANCELABLE_CHANGED` | ✓ | |
| `LOAD_FILAMENT` / `UNLOAD_FILAMENT` | `bed_temperature`, `nozzle_temperature` | | | ✓ |
| `UPGRADE` | – | | | ✓ (pip upgrade) |
| `SLOT_ACTION` | ? | `REJECTED` "Not Implemented" | | stub |

Sources: [command.cpp:160-210](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L160-L210), [planner.cpp:665-800](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L665-L800), [const.py:119-153](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/const.py#L119-L153), [__init__.py:389-617](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/__init__.py#L389-L617).

**Buddy replies [O].** `START_CONNECT_DOWNLOAD` is answered by `TRANSFER_INFO` with `start_cmd_id`, or by `REJECTED` with a `machine_reason` [planner.cpp:798-822](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L798-L822); the SDK answers `FINISHED` [command.py:140](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/command.py#L140). `SET_TOKEN`, `DIALOG_ACTION` and `SET_VALUE` end with `FINISHED`, or `REJECTED` with a reason [planner.cpp:955-1065](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L955-L1065). `CANCEL_OBJECT` and `UNCANCEL_OBJECT` are answered by `CANCELABLE_CHANGED`, even when nothing changed [planner.cpp:824-845](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L824-L845). `RESET_PRINTER` answers only if the reset fails [planner.cpp:960-965](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L960-L965). Prusa's self-hosted server expects the same **[S]** [transfer.go:109-123](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/transfer.go#L109-L123) [cancelobjects.go:3-16](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/cancelobjects.go#L3-L16) [verbs.go:180-183](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L180-L183).

**State rules (Buddy) [O].** `START_PRINT` and `SET_PRINTER_READY` need `IDLE`, `READY`, `STOPPED` or `FINISHED`, or a print preview on screen [printer_state.cpp:592-609](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/state/printer_state.cpp#L592-L609). `PAUSE_PRINT` needs `PRINTING`, `RESUME_PRINT` needs `PAUSED`, and `STOP_PRINT` needs `PRINTING`, `PAUSED` or `ATTENTION` [marlin_printer.cpp:500-529](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/marlin_printer.cpp#L500-L529). `SET_IDLE` needs `FINISHED` or `STOPPED` [marlin_printer.cpp:648-655](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/marlin_printer.cpp#L648-L655). Prusa's self-hosted server checks the same table before it sends **[S]** [states.go:3-24](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/states.go#L3-L24).

**Argument limits (Buddy) [O].** `job_id` and the object `id` are 16-bit, `dialog_id` and `orig_size` 32-bit, and `team_id` 64-bit [command.hpp:30-137](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.hpp#L30-L137). Prusa's self-hosted server enforces the same 16- and 32-bit bounds **[S]** [verbs.go:210-297](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L210-L297) [verbs.go:528-535](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L528-L535).

**`SET_VALUE` tool keys.** `N` in `tools.N.*` counts from 0 on firmware 8.0 and later [command.cpp:386-406](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.cpp#L386-L406), and from 1 before [command.cpp@7.0.1:386-405](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/852dedffe929cf95ea5031c9e8a8e234f1536d9d/src/connect/command.cpp#L386-L405) **[O]**, as each numbers its `INFO` tools. A server can tell which base applies from the shape of the printer's `INFO` **[S]** [toolsetter.go:13-19](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/toolsetter.go#L13-L19). The twelve `SET_VALUE` property names listed above: **[S]** [verbs.go:363-406](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L363-L406).

**Commands Buddy has no JSON name for.** Connect's own command list is longer than Buddy's JSON set. Prusa's self-hosted server records that Connect sends `UPGRADE` and `FLASH` to Buddy as the G-code `M997 <path>`, and only in the states `START_PRINT` is accepted in (`FlashWithPath` in Connect's `commands.py`) **[S]** [flash.go:3-10](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/flash.go#L3-L10). Its firmware support matrix gives Buddy G-code for others too, e.g. `LOAD_FILAMENT` as `M701 S"PLA" W2` and `UNLOAD_FILAMENT` as `M702 W2` [prusa-command-architecture.md:135-144](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/prusa-command-architecture.md?plain=1#L135-L144). That Connect sends exactly these is **[I]**.

Example commands taken from Buddy's unit tests [command.cpp:118](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/tests/unit/connect/command.cpp#L118):

```json
{"command":"START_PRINT","kwargs":{"path":"/usb/x.gcode","tool_mapping":{"1":[2,3],"3":[4,5,1]}}}
{"command":"SET_VALUE","kwargs":{"tools.0.nozzle_diameter":0.6}}
{"command":"START_INLINE_DOWNLOAD","kwargs":{"path":"/usb/whatever.gcode","team_id":42,"hash":"abcdef","orig_size":1024}}
```

**Command lifecycle (Buddy) [O].** Rules in the order the firmware applies them [planner.cpp:1078-1115](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L1078-L1115):
1. **Error state:** only `SEND_INFO`, `SEND_STATE_INFO`, `SET_TOKEN` and `RESET_PRINTER` get through. Anything else gets `REJECTED` "Won't accept commands in error state" [planner.cpp:246-248](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L246-L248).
2. **A G-code is still running:** the same `command_id` again gets `ACCEPTED` again. Any other command gets `REJECTED` **with no reason** **[S]** [session.go:312-322](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/session.go#L312-L322).
3. **The same id as the last command:** `REJECTED` "Won't execute the same command multiple times". A server must use a new id for every command.
4. **G-code (`G`/`F`):** `ACCEPTED` at once, then `FINISHED` or `FAILED` when its last line has run [planner.cpp:681-687](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L681-L687) [planner.cpp:1129-1141](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L1129-L1141). While it runs, telemetry carries its `command_id`.
5. **Query commands** are answered by their data event alone, with no `ACCEPTED` first: `SEND_INFO` → `INFO`, `SEND_JOB_INFO` → `JOB_INFO`, `SEND_FILE_INFO` → `FILE_INFO`, `SEND_TRANSFER_INFO` → `TRANSFER_INFO` [planner.cpp:733-768](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L733-L768). Prusa's self-hosted server notes that a printer on the Python SDK sends an `ACCEPTED` before every answer, so a server should treat `ACCEPTED` as final only for G-code ([protocol page](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/prusa-xbuddy-websocket-protocol.md?plain=1#L675)) **[S]**.

**Command lifecycle (SDK).** The printer runs one command at a time:
1. On accept it sends `ACCEPTED` immediately.
2. While the command runs, telemetry carries its `command_id`.
3. When it ends, the printer sends one of `FINISHED`, `FAILED` or `REJECTED`.
* If a different command arrives meanwhile, it gets `REJECTED` "Another command is running" [command.py:46-185](https://github.com/prusa3d/Prusa-Connect-SDK-Printer/blob/3d21ae5904ef00a7c08aa4d0c4a577fbdb609a66/prusa/connect/printer/command.py#L46-L185).
* `RESET_PRINTER` pre-empts whatever is running.

## 10. Getting files onto the printer

Connect identifies a file in its cloud storage by **`(team_id, hash)`**. Buddy only echoes the pair back: it keeps `team_id` as a 64-bit number and `hash` in 29 bytes, so at most 28 characters (its comment calls it a base64-encoded 16-byte hash) [command.hpp:67-75](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/command.hpp#L67-L75) **[O]**. Because the printer only echoes them, an opaque pair works: Prusa's self-hosted server sends a random hash and `team_id` 0 to stock printers **[S]** [transfer.go:40-52](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/transfer.go#L40-L52).

**Buddy, WebSocket "inline" transfer** [render.cpp:106-121](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/render.cpp#L106-L121) [download.hpp:204-230](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/transfers/download.hpp#L204-L230):
1. Server: `J…{"command":"START_CONNECT_DOWNLOAD","kwargs":{"path":"/usb/foo.bgcode","team_id":1234,"hash":"…","orig_size":5678901}}` **[S]** [verbs.go:528-535](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/verbs.go#L528-L535)
2. Printer: `{"transfer":"inline","hash":"…","team_id":1234,"transfer_id":99,"chunk":4096,"file_id":7,"start":0,"end":262143}` **[S]** [wire.go:121-138](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/wire.go#L121-L138)
3. Server: `T00000007<raw bytes>`, as many frames as it takes to fill the range **[S]** [transfer.go:758-826](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/transfer.go#L758-L826).
4. Steps 2 and 3 repeat until done; then `TRANSFER_FINISHED`, and an unasked `FILE_INFO` for the new file (not `FILE_CHANGED`) [planner.cpp:494-511](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L494-L511) [transfer.cpp:597-606](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/transfers/transfer.cpp#L597-L606) **[O]** **[S]** [files.go:17-22](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/files.go#L17-L22).

* **`end` is inclusive.** The printer asks for one segment at a time, at most 262,144 bytes (`512 * 512`), so the first request of a large `.bgcode` is `start` 0, `end` 262143 (a large plain `.gcode` starts at its tail; see below). A chunk that runs past `end`, or an empty chunk, fails the download [download.cpp:551-594](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/transfers/download.cpp#L551-L594) [download.cpp:70](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/transfers/download.cpp#L70) **[O]**. Inclusive `end` and the empty-chunk failure: **[S]** [transfer.go:758-763](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/transfer.go#L758-L763) [transfer.go:565-573](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/transfer.go#L565-L573).
* `chunk` (always 4096) is a hint tied to the file-system block size, not the size of the range [render.cpp:114-115](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/render.cpp#L114-L115) **[S]** [transfer.go:54-57](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/transfer.go#L54-L57).
* `hash`, `team_id` and `transfer_id` are sent only in the first request of a download [download.cpp:567-572](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/transfers/download.cpp#L567-L572) **[S]** [wire.go:128-130](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/wire.go#L128-L130).
* **One transfer can open several downloads.** Each gets a new random `file_id`, and its first request carries `hash`, `team_id` and `transfer_id` again [download.cpp:503-516](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/transfers/download.cpp#L503-L516). This happens on every reconnect [connect.cpp:567-570](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/connect.cpp#L567-L570) [planner.cpp:1209-1213](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/connect/planner.cpp#L1209-L1213), after a network error, and for plain G-code. A plain `.gcode` of at least 512 KiB, on storage that allows random writes, is fetched tail first: the last 50,000 bytes or so, then the rest from offset 0 [transfer.hpp:54-69](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/transfers/transfer.hpp#L54-L69) [transfer.cpp:162-238](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/baac5e6710204cc726b298be557c376f2abbee33/src/transfers/transfer.cpp#L162-L238) **[O]**. So a server should tie each download to its transfer by the `hash` in its first request, and only then serve its `file_id` **[S]** [transfer.go:146-150](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/transfer.go#L146-L150) [transfer.go:647-653](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/connector/xbuddy/transfer.go#L647-L653).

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
