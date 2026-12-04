# E22P repeater commands

Commands are available through an authenticated MeshCore repeater console or
the local serial console at 115200 baud.

## OTA, Wi-Fi and web

| Command | Description |
| --- | --- |
| `start ota` | Start temporary `MeshCore-OTA` AP and OTA page for 10 minutes. |
| `stop ota` / `ota stop` | Stop temporary OTA; resume saved home STA if enabled. |
| `ota status` / `get ota` | Show STA, OTA, web and IP status. |
| `wifi on` | Persistently enable home STA; start WiFiManager if credentials are missing. |
| `wifi off` | Persistently disable STA, NTP and the Wi-Fi radio. |
| `wifi status` / `get wifi` | Show current Wi-Fi state. |
| `set web.password <password>` | Save a private 8-63 character web password. It is never displayed. |
| `web on` | Enable LAN web, HTTP CLI and LAN OTA. Requires a password. |
| `web off` | Disable LAN web while leaving STA available for NTP. |
| `web status` / `get web` | Show whether web is enabled and a password exists. |

The web username is always `admin`. On a new device, Wi-Fi and web access are
off. If no web password exists, `start ota` retains the original MeshCore 1.16
temporary AP behavior; diagnostic and command endpoints remain unavailable.
An older installation with STA already enabled temporarily reuses its MeshCore
admin password so LAN OTA remains reachable after upgrading.

## Radio and noise floor

| Command | Description |
| --- | --- |
| `get radio` | Show persisted frequency, bandwidth, spreading factor and coding rate. |
| `set radio <freq> <bw> <sf> <cr>` | Save radio parameters. Incorrect values can isolate the repeater. |
| `tempradio <freq> <bw> <sf> <cr> <minutes>` | Apply temporary radio parameters. |
| `get tx` | Show SX1262 TX power. |
| `set tx <dbm>` | Set TX power from -9 to 22 dBm. |
| `tx diag` / `get tx.diag` | Show stored, requested and applied TX power and RadioLib status. |
| `get agc.reset.interval` | Show the E22P AGC recovery interval. Default: 0 seconds (disabled). |
| `set agc.reset.interval <seconds>` | Keep `0` for reliable reception; four-second resets caused RX loss. |

## Diagnostics

| Command | Description |
| --- | --- |
| `health` | Health, RX errors, duplicates, queue, SNR, RSSI, noise floor and airtime. |
| `diag` | Uptime, reset reason, heap, queue, errors and OTA/Wi-Fi state. |
| `queue` | Packet queue, drop and allocation counters. |
| `tx sched` | TX gate, airtime budget, next TX delay, ready-packet age and timeout count. |
| `radio diag` | IRQ/pin state, RX/TX start status, attempt/failure counters and TX completion count. |
| `dense` | Flood, advert, forwarding, drop and duplicate counters. |
| `cli stats` | Remote CLI receive, rejection and reply-path counters. |
| `clear dense` | Reset dense-mesh counters. |
| `clear stats` | Reset radio, packet and dense counters. |
| `time watchdog` | Show optional Wi-Fi NTP watchdog status. |
| `time sync` | Start an immediate NTP attempt when STA is connected. |

NTP replies are processed as soon as available since `1.18.0-e22p.3`;
the 2.5-second limit is a timeout only. Automatic checks retain the 180-second
boot delay, six-hour interval and ten-minute failure retry. NTP advances the
same clock that upstream preserves across warm resets and never sets it back.

Use `help` or `help 1` through `help 6` for compact on-device command pages.

### Health interpretation

`health` is an advisory summary, not a hardware fault detector. Since
`1.18.0-e22p.2`, `rxerr` is failed reads divided by all read attempts
(successful + failed), using counters since boot or `clear stats`.

- RX errors below 30% alone do not change `good` to a warning.
- RX errors at or above 30% produce `warn`, never `bad` by themselves.
- Received LoRa frames without a payload CRC count as receive errors.
- At least 50% flood duplicates or 8 queued outbound packets produce `warn`.
- Disabled forwarding or at least 16 queued outbound packets produce `bad`.

These are local diagnostic thresholds, not universal acceptable packet-loss
limits. Check actual delivery, `radio diag` and queue drainage when investigating
problems. `good` does not prove every link is reliable. Noise floor is displayed
for reference and never affects this rating.
