# Soil Suitability App

An end-to-end agricultural soil monitoring system: physical soil and environmental sensors on an **ESP32** controller feed live telemetry over **RS485 / Wi-Fi / Serial** into a **FastAPI** ingestion layer, where a crop-dataset rules engine and AI evaluation decide which crops the soil can support — presented on a **Next.js** dashboard.

```text
Physical Soil
     ↓
Soil / Environmental Sensors
     ↓
ESP32 Sensor Controller
     ↓
Firmware
     ↓
Wi-Fi / Serial / RS485
     ↓
FastAPI Hardware Ingestion Layer
     ↓
Rules / Crop Dataset / AI Evaluation
     ↓
Next.js Dashboard
     ↓
Farmer / User
```

> **Status:** evolving prototype. The application software (backend + frontend) is implemented and runnable today; the embedded sensing hardware is at bench-prototype stage and its firmware source is not yet committed to this repository. See [Development Status](docs/development-status.md) for an honest breakdown of what is implemented vs. planned.

---

## 1. Project Overview

The Soil Suitability App answers a practical question for a farmer: **"Is this soil suitable for the crop I want to grow — and if not, what exactly should I add?"**

It does this by measuring the soil directly (NPK, pH, moisture) together with ambient conditions (temperature, humidity, pressure, light, rain), streaming those readings into a software pipeline, and comparing them against a labeled crop dataset of 2,200 samples across 22 crops. Deficiencies are reported with concrete organic remediation suggestions (e.g., *"Add Bone Meal to increase Phosphorous"*).

The project spans two engineering domains, developed by different team members:

| Layer | Contents | Location |
| --- | --- | --- |
| **Embedded / Hardware** | ESP32 controller, RS485 NPK sensor, MAX3485 transceiver, soil & environment sensors, firmware | [`hardware/`](hardware/README.md), [`firmware/`](firmware/README.md) |
| **Application Software** | FastAPI backend, rules engine, AI evaluation, Next.js dashboard | [`backend/`](backend/), [`frontend/`](frontend/) |

## 2. Problem Statement

Soil testing is normally slow (lab turnaround), coarse (one-off samples), and disconnected from actionable advice. Small farms rarely have access to continuous soil telemetry, and raw sensor numbers alone don't tell a farmer *what to plant* or *what to amend*. This project closes that loop: continuous in-field measurement → automated suitability evaluation → specific, organic-first corrective actions.

## 3. System Architecture

The firmware is the bridge between the physical hardware and the software system. The full chain for the flagship measurement — soil NPK over RS485 — looks like this:

```text
NPK Sensor
   ↓
RS485
   ↓
MAX3485
   ↓
ESP32 UART
   ↓
ESP32 Firmware
   ↓
Wi-Fi / Serial
   ↓
FastAPI
```

Two transport modes connect the embedded system to the backend (both implemented in the backend today):

- **Wi-Fi (primary):** the ESP32 exposes its readings as JSON over HTTP on the local network; the backend polls it every 2 seconds.
- **Serial (fallback):** newline-delimited JSON at 9600 baud over USB-serial (`COM3` / `/dev/ttyUSB0`).
- **Simulation (development):** when no hardware is reachable, the backend generates simulated readings so the software stack can be developed independently.

Full details: [docs/architecture.md](docs/architecture.md) · [docs/sensor-data-flow.md](docs/sensor-data-flow.md)

## 4. Hardware

ESP32-based sensing node. Complete documentation in [`hardware/`](hardware/README.md).

| Component | Parameter | Interface | Controller |
| --- | --- | --- | --- |
| ESP32 dev board | Main controller / sensor gateway | Wi-Fi / UART / GPIO / ADC / I2C | — |
| Soil NPK sensor (ZTS-3002 / TR-EC/TH-NPK-pH type) | N / P / K | RS485 | ESP32 (via MAX3485) |
| MAX3485 | TTL ↔ RS485 transceiver | UART ↔ RS485 | ESP32 |
| Capacitive soil moisture sensor | Soil moisture | Analog | ESP32 ADC |
| Soil pH sensor module | Soil pH | Analog (module-dependent) | ESP32 ADC |
| DHT22 | Ambient temperature / humidity | Single-wire digital | ESP32 GPIO |
| BMP280 | Barometric pressure | I2C | ESP32 |
| DS18B20 | Soil probe temperature | 1-Wire digital | ESP32 GPIO |
| Raindrop sensor module | Rain detection / intensity | Analog (+ optional digital) | ESP32 |
| Light sensor (module TBD) | Ambient light (lux) | TBD | ESP32 |

See [wiring](hardware/wiring.md), [communication interfaces](hardware/communication.md), and the [bill of materials](hardware/bill-of-materials.md). GPIO assignments are intentionally marked **TBD** until the firmware source is committed — no pin numbers are invented in this documentation.

## 5. Firmware

The ESP32 firmware samples all sensors, drives the MAX3485 direction control for half-duplex RS485 queries to the NPK sensor, assembles a single JSON telemetry document, and serves it to the backend over Wi-Fi HTTP (or streams it over serial).

**The firmware source is not yet committed to this repository.** What *is* fixed and documented is its contract with the software system — the JSON telemetry schema and transport behavior that the backend and frontend already implement. See:

- [`firmware/README.md`](firmware/README.md) — role and status
- [`firmware/docs/firmware_architecture.md`](firmware/docs/firmware_architecture.md) — responsibilities and control flow
- [`firmware/docs/sensor_interfaces.md`](firmware/docs/sensor_interfaces.md) — per-sensor acquisition
- [`firmware/docs/communication_protocol.md`](firmware/docs/communication_protocol.md) — **the telemetry contract (canonical)**

## 6. Software

> The application software is a separate team member's domain and is documented here as-is.

- **Backend — FastAPI (Python):** multithreaded ingestion worker holds a persistent connection to the hardware (Wi-Fi IP or serial), maintains the latest sensor state, logs hardware connections to local JSON for offline debugging, and exposes REST endpoints for sensor state, crop lists, and evaluation. Key libraries: `pyserial`, `websockets`, `pandas`, `google-genai`.
- **Rules engine:** compares live readings against per-crop min/max/mean ranges derived from the crop dataset, with a 10 % tolerance band on NPK and a ±0.3 buffer on pH; failed parameters map to organic fertilizer suggestions.
- **AI evaluation:** optional Gemini-based analysis (`gemini-2.0-flash`) of live readings or uploaded CSV soil reports, with prompt-injection mitigation on the sensor payload path.
- **Frontend — Next.js (App Router):** gateway page (sensor connection) → dashboard with environment, soil-status, and evaluation panels; 500 ms live polling; in-browser CSV session recording (native browser APIs — no `xlsx` dependency, which has known unpatched prototype-pollution CVEs).

## 7. Sensor Data Pipeline

1. Firmware samples each sensor (RS485 query, ADC reads, digital/1-Wire reads, I2C reads).
2. Firmware publishes one JSON document per reading cycle ([schema](firmware/docs/communication_protocol.md)).
3. Backend ingestion worker polls the ESP32 every 2 s (Wi-Fi) or reads serial lines, updating the in-memory sensor state.
4. Frontend polls the backend `/sensor` endpoint every 500 ms for live display and optional CSV session recording.

Walkthrough with timings: [docs/sensor-data-flow.md](docs/sensor-data-flow.md)

## 8. Soil Suitability Engine

For a selected crop, the engine derives required N/P/K/pH ranges from all dataset samples of that crop and classifies each live parameter as `low` / `optimal` / `high` (`acidic` / `alkaline` for pH). Any out-of-range parameter makes the verdict **NOT SUITABLE** and produces targeted organic amendment suggestions from a fertilizer lookup table.

## 9. Crop Evaluation

- **Single-crop:** `GET /evaluate/{crop}` — full per-parameter verdict.
- **All crops:** `GET /evaluate_all` — every crop in the dataset whose requirements the current soil satisfies.
- **Dataset:** 2,200 labeled samples, 22 crops (rice, maize, chickpea, kidney beans, pigeon peas, moth beans, mung bean, black gram, lentil, pomegranate, banana, mango, grapes, watermelon, muskmelon, apple, orange, papaya, coconut, cotton, jute, coffee).

## 10. Repository Structure

```text
soil-suitability-app/
│
├── README.md                  ← you are here
│
├── hardware/                  ← embedded sensing hardware documentation
│   ├── README.md
│   ├── sensor-overview.md
│   ├── wiring.md
│   ├── communication.md
│   ├── bill-of-materials.md
│   └── images/
│
├── firmware/                  ← ESP32 firmware documentation (source pending)
│   ├── README.md
│   ├── docs/
│   │   ├── firmware_architecture.md
│   │   ├── sensor_interfaces.md
│   │   └── communication_protocol.md
│   └── src/
│
├── backend/                   ← FastAPI application (existing software — unmodified)
│   └── app/
│       ├── api/routers/       ← sensor, crops, analyze endpoints
│       ├── data/              ← crop dataset + loader
│       ├── ingestion/         ← background hardware polling workers
│       └── services/          ← rules engine, sensor service, AI service
│
├── frontend/                  ← Next.js dashboard (existing software — unmodified)
│   └── src/
│       ├── app/               ← gateway + dashboard pages
│       ├── components/        ← sensor cards, verdict, AI upload
│       └── utils/             ← sensor helpers, CSV export
│
├── docs/                      ← system-level documentation
│   ├── architecture.md
│   ├── sensor-data-flow.md
│   └── development-status.md
│
└── test_soil_data.csv         ← sample soil CSV for the AI upload-analysis feature
```

## 11. Hardware Interfaces

```text
ESP32
 ├── UART ── MAX3485 ── RS485 ── Soil NPK Sensor
 ├── ADC  ── Capacitive Soil Moisture Sensor
 ├── ADC  ── Soil pH Sensor Module
 ├── GPIO ── DHT22 (temperature / humidity)
 ├── GPIO ── DS18B20 (soil probe temperature, 1-Wire)
 ├── I2C  ── BMP280 (barometric pressure)
 ├── ADC/GPIO ── Raindrop Sensor
 └── TBD  ── Light Sensor
```

Pin-level details (assignments TBD): [hardware/wiring.md](hardware/wiring.md)

## 12. Getting Started

### Backend (port 8000)

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Spawns the daemon ingestion loop on startup. For AI features, copy `backend/.env.example` to `backend/.env` and set your own `GOOGLE_API_KEY`.

### Frontend (port 3000)

```bash
cd frontend
npm install
npm run dev
```

### Usage

- The app opens on the **Gateway** view and requires a live sensor connection. Enter the hardware IP (e.g., `192.168.1.100`) and hit **Connect**. On success, the IP goes into session storage and you land on the Dashboard.
- **Dev bypass:** enter `admin` as the IP to skip the connection check and load mock data. No physical hardware is required for software development — the backend falls back to simulated telemetry.
- **Dashboard:** environment panel (temperature/humidity), soil status (NPK, pH, moisture), and the evaluation engine — pick a crop, hit **Evaluate**, and get the verdict, out-of-range values, and amendment suggestions.
- **Exporting data:** "Record Session" captures the live stream as a CSV, entirely in the browser.

## 13. Development Status

Summary (full detail in [docs/development-status.md](docs/development-status.md)):

- [x] ESP32-based sensing architecture (bench prototype)
- [x] Soil/environment sensing hardware selected and interfaced
- [x] NPK RS485 interface via MAX3485 (prototype)
- [x] Hardware-to-software communication pathway (Wi-Fi HTTP + serial JSON, implemented backend-side)
- [x] FastAPI telemetry ingestion
- [x] Soil suitability evaluation (rules engine + dataset)
- [x] Crop comparison / all-crop evaluation
- [x] AI-based soil analysis (Gemini)
- [ ] Firmware source committed to this repository
- [ ] Documented GPIO map and calibration data
- [ ] Sensor calibration / characterization
- [ ] Production-grade enclosure
- [ ] Hardware PCB revision
- [ ] Field validation across multiple soil types
- [ ] Large-scale farmer trials

## 14. Roadmap

1. Commit ESP32 firmware source under `firmware/src/` with the documented telemetry contract.
2. Publish the verified GPIO map and wiring photos into `hardware/`.
3. Calibrate the analog soil sensors (moisture, pH) against reference measurements.
4. Move from breadboard to a soldered/PCB revision with a field enclosure.
5. Field trials on real plots; compare rules-engine verdicts against agronomic outcomes.

## 15. Team / Project Context

The Soil Suitability App is a two-domain student engineering project:

- **Embedded hardware & firmware** — sensor selection, RS485/MAX3485 interfacing, ESP32 bring-up, and the hardware documentation in this repository: [@saksham-vlsi](https://github.com/saksham-vlsi)
- **Application software** (FastAPI backend, rules engine, AI integration, Next.js frontend) — developed by a separate team member; upstream repository: [D3S-Gaurav/soil-suitability-app](https://github.com/D3S-Gaurav/soil-suitability-app)

## 16. License

No license file has been added yet; by default all rights are reserved by the authors. License selection is pending team agreement.
