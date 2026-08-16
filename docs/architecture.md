# System Architecture

Layer-by-layer view of the platform, physical layer first. Companion documents: [sensor-data-flow.md](sensor-data-flow.md) (runtime walkthrough with timings) and [development-status.md](development-status.md) (what exists vs. what's planned).

```text
┌─────────────────────────────────────────────────────────────┐
│  PHYSICAL LAYER                                             │
│  Soil + ambient environment                                 │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  SENSING LAYER                        hardware/             │
│  NPK (RS485) · moisture, pH, rain (analog) · DHT22,         │
│  DS18B20 (digital) · BMP280 (I2C) · light (TBD)             │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  CONTROLLER + FIRMWARE LAYER          firmware/             │
│  ESP32: RS485 master via MAX3485, ADC/I2C/1-Wire            │
│  acquisition, JSON assembly, HTTP server / serial stream    │
└──────────────────────────┬──────────────────────────────────┘
                           ↓  Wi-Fi HTTP (2 s poll) / serial JSON (9600 baud)
┌─────────────────────────────────────────────────────────────┐
│  INGESTION LAYER                      backend/app/          │
│  Background worker thread polls hardware, maintains latest  │
│  sensor state, JSON connection logging                      │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  EVALUATION LAYER                     backend/app/          │
│  Rules engine (crop dataset ranges + tolerance bands)       │
│  Organic fertilizer suggestion lookup                       │
│  Optional Gemini AI analysis (live payload or CSV upload)   │
└──────────────────────────┬──────────────────────────────────┘
                           ↓  REST (500 ms live polling)
┌─────────────────────────────────────────────────────────────┐
│  PRESENTATION LAYER                   frontend/src/         │
│  Next.js: Gateway (connect) → Dashboard (environment, soil  │
│  status, evaluation, AI insights, CSV session recording)    │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
                     Farmer / User
```

## Layer Notes

### Sensing + Controller (hardware/, firmware/)

The ESP32 is the single point where all sensor interfaces converge — RS485 (through the MAX3485 for the NPK probe), ADC (moisture, pH, raindrop), single-wire/1-Wire digital (DHT22, DS18B20), and I2C (BMP280). The firmware normalizes all of it into one JSON telemetry document. Details: [hardware/README.md](../hardware/README.md), [firmware/README.md](../firmware/README.md). Firmware source is pending commit; the telemetry contract it must satisfy is fixed by the layers below.

### Ingestion (backend/app/ingestion, backend/app/services/sensor_service.py)

A daemon worker thread started with the FastAPI app holds the hardware connection: it polls the configured ESP32 IP every 2 s (5 s timeout), or falls back to serial reading, or — with no hardware — to simulated data for development. The latest reading is held in an in-process sensor state served via `GET /sensor`. Hardware connection events are appended to `backend/app/db/connection_logs.json` (created at runtime) for offline debugging.

### Evaluation (backend/app/services/rules_engine.py, ai_service.py, backend/app/data/)

- **Dataset:** `crop_data.csv` — 2,200 labeled samples (N, P, K, pH per crop), 22 crops.
- **Rules engine:** per-crop min/max/mean ranges derived from the dataset; live N/P/K checked against the range with a 10 % tolerance band, pH with a ±0.3 buffer. Out-of-range parameters yield issue strings and organic amendment suggestions from a fertilizer lookup table.
- **AI service:** Gemini (`gemini-2.0-flash` via `google-genai`) for narrative soil analysis — from the live payload (with strict numeric field extraction as prompt-injection mitigation) or from an uploaded CSV soil report. Requires `GOOGLE_API_KEY`; a health endpoint reports availability/rate-limit state.

### Presentation (frontend/src/)

Next.js App Router, static-exported. Gateway page gates on a live sensor connection (with an `admin` dev bypass); the dashboard polls `GET /sensor` every 500 ms in Live Polling mode, renders the sensor cards and evaluation verdict, and records sessions to CSV entirely in the browser.

## API Surface (backend, implemented)

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/` | GET | Health check |
| `/sensor/` | GET | Latest telemetry snapshot |
| `/sensor/connect` | POST | Set + verify hardware IP (logs connection) |
| `/sensor/disconnect` | POST | Clear hardware connection |
| `/sensor/status` | GET | Reachability check of configured hardware |
| `/sensor/manual_connect` | GET | Legacy connect path (query-param IP) |
| `/crops` | GET | List crops in the dataset |
| `/evaluate/{crop}` | GET | Suitability verdict for one crop |
| `/evaluate_all` | GET | All currently suitable crops |
| `/api/analyze` | POST | Gemini analysis of a sensor payload |
| `/webhook/analyze-soil` | POST | Gemini analysis of an uploaded CSV + crop |
| `/api/gemini-health` | GET | Gemini API availability / rate-limit state |
