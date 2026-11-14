# Web Control and REST API

> **Trusted networks only:** This server uses plain HTTP without authentication or encryption. Anyone who can reach it can change settings and control the camera. The separate video/audio stream is also unauthenticated. Do not expose either port to the internet or an untrusted network.

## Start the server

On the phone, find **Web Control Server**, choose its port (the UI defaults to **8080**), and tap **Start**. From a device on the same reachable network, open the URL shown by HandyCam, normally `http://PHONE_IP:8080/camera`. Stop the server in HandyCam when finished. The web control port is independent of the streaming port (normally 4747).

The web page displays status and offers camera selection, stream settings, zoom and other controls. Some settings take effect only on a subsequent stream start. Hardware support varies.

## API conventions

All paths below are relative to `http://PHONE_IP:WEB_PORT`. POST requests with a body use `Content-Type: application/json`. Most commands return JSON of the form `{"success":true,"message":"..."}`; malformed requests can return HTTP 400, conflicting operations HTTP 409, and server errors HTTP 500. A successful command means the request was accepted, not necessarily that the hardware completed it.

The API describes current source code and can change between releases. Do not assume a web-server setting is persisted or applied to an active capture pipeline unless verified for your version.

### Read endpoints

| Method and path | Result |
| --- | --- |
| `GET /health` | Plain-text `OK`. |
| `GET /status` | Server status, streaming flag, stream port and uptime. |
| `GET /info` | Server name, version and protocol. |
| `GET /api/camera/list` | Array of cameras with `id`, `label`, `facing`, `focalDesc` and `sensorId`. Use the `id` returned here when switching. |
| `GET /api/camera/status` | Current stream configuration, camera and switch status, zoom, torch, autofocus and exposure. |
| `GET /camera` | Browser control page. |

### Camera commands

| Method and path | Body | Behavior |
| --- | --- | --- |
| `POST /api/camera/start` | None | Requests camera streaming. If the app is backgrounded, Android requires opening the app: the API returns 409 and posts a notification to tap. It cannot start a new screen-sharing session. |
| `POST /api/camera/stop` | None | Requests stream stop. |
| `POST /api/camera/switch` | `{"camera":"ID"}` | Selects an ID from `/api/camera/list`, or `front`/`back`. During streaming, switching is asynchronous; poll `cameraSwitchStatus`, `requestedCamera`, and `camera` from the status endpoint. A concurrent switch returns 409. |

### Settings commands

| POST path | Example JSON | Notes |
| --- | --- | --- |
| `/api/settings/fps` | `{"fps":30}` | Integer, 1–60. |
| `/api/settings/resolution` | `{"width":1920,"height":1080}` | Integers; device support varies. |
| `/api/settings/jpeg-quality` | `{"quality":85}` | Integer; app UI uses 10–100. |
| `/api/settings/use-avc` | `{"enabled":true}` | Stop streaming before changing codec; active streams return 409. |
| `/api/settings/avc-bitrate` | `{"bitrate":4000000}` | Bits per second; a non-positive value selects automatic bitrate. |
| `/api/settings/torch` | `{"enabled":true}` | Requires a supported torch. |
| `/api/settings/auto-focus` | `{"enabled":true}` | Device and codec dependent. |
| `/api/settings/exposure` | `{"exposure":0}` | Exposure compensation index; supported range depends on camera. |
| `/api/settings/zoom` | `{"zoomPercent":25}` | Normalized 0–100. Alternatively use `linearZoom` or `zoom` normalized 0–1; values are clamped. This is not a direct optical zoom ratio. |
| `/api/settings/focus` | `{"focus":50}` | Integer control, clamped to 0–100; effectiveness depends on device and mode. |
| `/api/settings/port` | `{"port":4747}` | Changes the configured **streaming** port, not the web server port; reconnect/restart as needed. `streamingPort` is also accepted. |

For example, on a trusted network:

```sh
curl http://PHONE_IP:8080/api/camera/list
curl -X POST http://PHONE_IP:8080/api/camera/switch \
  -H 'Content-Type: application/json' -d '{"camera":"front"}'
curl -X POST http://PHONE_IP:8080/api/settings/zoom \
  -H 'Content-Type: application/json' -d '{"zoomPercent":25}'
```

In Windows PowerShell, use `curl.exe` for these examples, or `Invoke-RestMethod` with equivalent JSON. Do not expose the server simply to make the examples work.
