# Sensor Data Flow

Runtime walkthrough of a single soil reading, from probe to verdict. All rates and behaviors on this page are taken from the implemented code (paths noted inline).

## 1. Acquisition (hardware + firmware)

The ESP32 samples each sensor on its own constraint (RS485 query/response for NPK, ADC reads for moisture/pH/rain, DHT22 ≥ 2 s spacing, DS18B20 conversion wait, I2C read for pressure) and maintains one fresh JSON telemetry document — schema in [firmware/docs/communication_protocol.md](../firmware/docs/communication_protocol.md).

```text
NPK Sensor ─ RS485 ─ MAX3485 ─ UART ─┐
Moisture / pH / Rain ─ ADC ──────────┼─ ESP32 firmware ─ telemetry JSON
DHT22 / DS18B20 ─ GPIO ──────────────┤
BMP280 ─ I2C ────────────────────────┘
```

## 2. Connection (user-initiated)

1. User enters the ESP32's IP on the frontend **Gateway** page.
2. `POST /sensor/connect` — the backend performs one verification read of `http://<ip>/` (`backend/app/api/routers/sensor.py`).
3. On success the connection is timestamped into `backend/app/db/connection_logs.json`, the IP goes into browser session storage, and the dashboard opens.

## 3. Ingestion (continuous, backend)

The daemon worker (`backend/app/ingestion/workers.py`, started on FastAPI startup) loops:

- **Wi-Fi mode:** `GET http://<ip>/` every **2 s** with a **5 s** timeout; each successful poll replaces the in-memory latest reading. A failed poll stores a disconnected marker until the node responds again.
- **Serial mode** (no IP configured): newline-delimited JSON at 9600 baud from `COM3` / `/dev/ttyUSB0`.
- **Simulation** (no hardware at all): generated readings so software development needs no bench setup.

## 4. Live display (frontend)

With **Live Polling** on, the dashboard fetches `GET /sensor` every **500 ms** (`frontend/src/app/dashboard/page.js`) and updates the environment/soil cards. If **Record Session** is active, each tick is flattened into a CSV row in-browser (`frontend/src/utils/excelExport.js`); missing fields become `NA`.

## 5. Evaluation (on demand)

When the user picks a crop and hits **Evaluate**:

1. `GET /evaluate/{crop}` reads the latest ingested telemetry.
2. The rules engine (`backend/app/services/rules_engine.py`) pulls that crop's samples from `crop_data.csv`, derives min/max/mean for N, P, K, pH, and checks the live values — 10 % tolerance band on NPK ranges, ±0.3 pH buffer.
3. Each parameter is classified (`low` / `optimal` / `high`; `acidic` / `alkaline` for pH). Any failure ⇒ **NOT SUITABLE**, with issue strings and deduplicated organic amendment suggestions (e.g., Bone Meal for low P).
4. `GET /evaluate_all` runs the same check across all 22 crops and returns the suitable ones.

## 6. AI analysis (optional)

- **Live:** toggling AI Insights posts the current core readings (as a small CSV) to `/webhook/analyze-soil`, which prompts Gemini for an agronomist-style structured verdict.
- **Upload:** a soil-report CSV (sample: [`test_soil_data.csv`](../test_soil_data.csv)) plus target crop can be submitted the same way.
- **Payload path:** `/api/analyze` accepts a raw sensor JSON; the AI service strictly extracts only the expected numeric fields before prompting (prompt-injection mitigation, `backend/app/services/ai_service.py`).

## End-to-end latency picture

```text
soil change → firmware sample cycle (seconds)
           → backend poll        (≤ 2 s)
           → frontend poll       (≤ 500 ms)
           ≈ a few seconds from probe to pixel
```
