# Telemetry Communication Protocol (Canonical)

This is the contract between the ESP32 firmware and the Soil Suitability App software system. Everything on this page is **derived from the implemented backend/frontend code** — file references below — so it is authoritative even though the firmware source is not yet in the repository.

## Transports

### Wi-Fi HTTP (primary)

- Firmware serves the latest telemetry as JSON in response to `GET http://<esp32-ip>/`.
- The backend ingestion worker (`backend/app/ingestion/workers.py`) polls this URL every **2 seconds** with a **5-second timeout** (`backend/app/services/sensor_service.py`, `read_sensor_from_ip`). Full URLs are also accepted wherever an IP is entered.
- Any HTTP error / timeout / non-JSON body counts as a failed poll; the backend then reports the sensor as disconnected until a poll succeeds.
- On first connect (`POST /sensor/connect`), the backend performs one verification read and logs it with a timestamp to `backend/app/db/connection_logs.json`.

### Serial (fallback)

- Firmware writes **one JSON document per line** (newline-delimited) at **9600 baud, 8N1**.
- Backend default port: `COM3` (Windows) / `/dev/ttyUSB0` (Linux/Mac) — `backend/app/services/sensor_service.py`.

## Payload Schema

One flat-plus-nested JSON object per reading cycle:

```json
{
  "N": 85,
  "P": 42,
  "K": 43,
  "pH": 6.5,
  "moisture": 38,
  "light_lux": 84729,
  "pressure_hpa": 1014.9,
  "dht22":   { "temp_c": 29.3, "humidity": 62.5 },
  "ds18b20": { "temp_c": 26.8 },
  "rain":    { "raining": true, "intensity": "heavy", "raw": 795 }
}
```

### Core fields — required by the suitability engine

| Field | Type | Unit | Consumed by |
| --- | --- | --- | --- |
| `N` | number | mg/kg | Rules engine (crop N range check) |
| `P` | number | mg/kg | Rules engine (crop P range check) |
| `K` | number | mg/kg | Rules engine (crop K range check) |
| `pH` | number | pH | Rules engine (crop pH range ±0.3 buffer) |
| `moisture` | number | % | Dashboard moisture card, CSV export, AI analysis |

The rules engine (`backend/app/services/rules_engine.py`) substitutes defaults for missing core fields (0 for N/P/K, 7.0 for pH), so omitting them silently skews the verdict — firmware should always send them.

### Extended fields — dashboard & CSV export

| Field | Type | Unit | Consumed by |
| --- | --- | --- | --- |
| `light_lux` | number | lux | Light card (classified Dark → Direct Sunlight), CSV export |
| `pressure_hpa` | number | hPa | Barometric card (<1000 low, >1025 high), CSV export |
| `dht22.temp_c` | number | °C | Weather card, weather-state icon logic |
| `dht22.humidity` | number | % RH | Weather card, weather-state icon logic |
| `ds18b20.temp_c` | number | °C | "Soil Probe" reading on the weather card, CSV export |
| `rain.raining` | boolean | — | Weather-state logic (`frontend/src/utils/sensorHelpers.js`) |
| `rain.intensity` | string | — | Rainfall banner. Recognized substrings: `light`/`low`, `mod`, `heavy`/`high`; anything else renders as no rain |
| `rain.raw` | number | ADC counts | "Rain Signal" readout, CSV export |

### Missing-value semantics

Absent or `null` fields are rendered as **"NA"** by the frontend (`safe()` / `hasValue()` helpers) and recorded as `NA` in CSV session exports (`frontend/src/utils/excelExport.js`). Firmware must **omit or null** a failed sensor's fields — never send stale or invented numbers.

## Timing Summary

| Link | Rate | Defined in |
| --- | --- | --- |
| Backend → ESP32 (Wi-Fi poll) | every 2 s, 5 s timeout | `backend/app/ingestion/workers.py` |
| ESP32 → Backend (serial) | one JSON line per cycle @ 9600 baud | `backend/app/services/sensor_service.py` |
| Frontend → Backend (`GET /sensor`) | every 500 ms (Live Polling mode) | `frontend/src/app/dashboard/page.js` |

The firmware's internal sampling cadence is its own concern, but readings older than a few seconds defeat the 2 s poll — keep the published document fresh relative to that.
