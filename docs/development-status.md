# Development Status

The Soil Suitability App is an evolving prototype. This page separates what is **verifiable in this repository**, what exists as a **bench prototype outside the repository**, and what is **planned** — so the project reads accurately rather than optimistically.

_Last updated: 2026-08-16_

## Implemented — verifiable in this repository

- [x] FastAPI backend with background telemetry ingestion (Wi-Fi HTTP poll / serial JSON / simulation fallback)
- [x] Hardware connection management endpoints with JSON connection logging
- [x] Rules-engine soil suitability evaluation against a 2,200-sample, 22-crop dataset (10 % NPK tolerance, ±0.3 pH buffer)
- [x] Single-crop and all-crop evaluation endpoints
- [x] Organic fertilizer suggestion lookup for out-of-range parameters
- [x] Gemini AI soil analysis (live payload + CSV upload) with prompt-injection mitigation and an API health endpoint
- [x] Next.js dashboard: gateway flow, live 500 ms polling, sensor/environment cards, verdict card, AI insights
- [x] In-browser CSV session recording (no `xlsx` dependency)
- [x] Missing-sensor handling end-to-end (absent fields render as "NA")

## Prototype — bench hardware, not yet reflected as code in the repository

- [x] ESP32-based sensing architecture (breadboard build)
- [x] Soil/environment sensing hardware: NPK probe, capacitive moisture, pH module, DHT22, BMP280, DS18B20, raindrop sensor
- [x] NPK RS485 interface via MAX3485 (half-duplex direction control)
- [x] Hardware-to-software communication pathway (the backend's Wi-Fi/serial ingestion implements the software side of the contract today)

> The firmware source, verified GPIO map, and bench photos are **not in the repository yet** — this is the top roadmap item. Until then, the hardware claims above rest on the bench build plus the software-side contract, and the docs mark every pin assignment TBD.

## Planned

- [ ] Firmware source committed under `firmware/src/`
- [ ] Verified GPIO/wiring map published in `hardware/wiring.md`
- [ ] Light sensor module selection (telemetry field exists; part TBD)
- [ ] Sensor calibration / characterization (moisture dry/wet endpoints, pH buffer calibration, NPK cross-check against lab results)
- [ ] Hardware PCB revision (move off breadboard)
- [ ] Production-grade field enclosure
- [ ] Field validation across multiple soil types
- [ ] Large-scale farmer trials
- [ ] License selection

## Known Gaps / Honest Caveats

- Analog sensors are uncalibrated; absolute moisture/pH accuracy is unquantified.
- The NPK probe's vendor register map (and exact variant capabilities like EC/soil temperature) needs to be pinned down and recorded in the hardware docs.
- No automated test suite exists in the repository (backend or frontend).
- No CI is configured.
