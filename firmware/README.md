# ESP32 Firmware

The firmware is the **bridge between the physical hardware and the software system**: it runs on the ESP32 sensing node, acquires every sensor reading, and publishes a single JSON telemetry document that the FastAPI backend ingests.

> **Status — read this first:** the firmware **source code is not yet committed to this repository**. Nothing in `firmware/` claims otherwise. What is documented here is (a) the firmware's responsibilities and structure, and (b) its **contract with the software system** — the telemetry schema and transport behavior that the backend and frontend already implement and depend on. That contract is repo-verified; the firmware internals described are the design it must satisfy.

## Responsibilities

1. **Initialization** — bring up UART (for the MAX3485/RS485 link), ADC channels, GPIO for DHT22/DS18B20, I2C for the BMP280, and join the configured Wi-Fi network.
2. **Sensor sampling** — periodically query/read every sensor, respecting per-sensor timing constraints (DHT22 ≥2 s between reads, DS18B20 conversion time, RS485 query/response turnaround).
3. **RS485 master role** — drive the MAX3485 DE//RE direction pin to transmit query frames to the NPK sensor and release the bus for its response.
4. **Data formatting** — assemble all readings into the JSON telemetry document defined in [docs/communication_protocol.md](docs/communication_protocol.md), including derived fields (e.g., rain intensity classification from the raw analog value).
5. **Uplink** — serve the latest document over Wi-Fi HTTP (primary) and/or stream it as JSON lines over serial (fallback).
6. **Error handling** — report absent/failed sensors as missing or null fields rather than stale or fabricated values; the software stack renders missing fields as "NA" by design.

Not implemented / not claimed: RTOS task structure beyond the Arduino/ESP-IDF defaults, OTA updates, payload encryption, or cloud connectivity. None of these exist in the current project.

## Documentation

| Document | Contents |
| --- | --- |
| [docs/firmware_architecture.md](docs/firmware_architecture.md) | Control flow, initialization, sampling loop, error handling |
| [docs/sensor_interfaces.md](docs/sensor_interfaces.md) | Per-sensor acquisition details (UART/RS485, ADC, I2C, 1-Wire, single-wire) |
| [docs/communication_protocol.md](docs/communication_protocol.md) | **Canonical telemetry contract** — JSON schema, transports, timings |
| [src/README.md](src/README.md) | Where the source will live and what it must satisfy |

## Position in the System

```text
NPK Sensor ── RS485 ── MAX3485 ── ESP32 UART ─┐
Moisture / pH / Rain ── ADC ──────────────────┤
DHT22 / DS18B20 ── GPIO ──────────────────────┼── ESP32 Firmware ── Wi-Fi HTTP / Serial JSON ── FastAPI
BMP280 ── I2C ────────────────────────────────┤
Light Sensor (TBD) ───────────────────────────┘
```
