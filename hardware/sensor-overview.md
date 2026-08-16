# Sensor Overview

Each sensor in the sensing node, what it measures, how it connects to the ESP32, and where its reading surfaces in the software pipeline. Telemetry field names refer to the [communication protocol](../firmware/docs/communication_protocol.md).

---

## Soil NPK Sensor — ZTS-3002 / TR-EC/TH-NPK-pH type (RS485)

- **Measures:** Nitrogen (N), Phosphorus (P), Potassium (K) in soil; depending on the exact probe variant, also electrical conductivity and soil temperature.
- **Interface:** RS485 differential pair (A/B), queried by the ESP32 through a MAX3485 transceiver. These agricultural probes are conventionally polled with Modbus RTU-style register reads at 9600 baud — the exact register map is defined by the vendor datasheet of the specific variant and is **not reproduced here to avoid guessing**.
- **Role:** primary agronomic input. N, P, K feed directly into the crop suitability rules engine (`N`, `P`, `K` telemetry fields).
- **Why RS485:** the probe sits in soil at cable lengths and noise levels where single-ended TTL is unreliable; differential RS485 is the agricultural-sensor industry norm.

## MAX3485 — RS485 Transceiver

- **Function:** converts the ESP32's 3.3 V UART TTL (TX/RX) to the RS485 differential bus (A/B) and back.
- **Direction control:** the bus is half-duplex. The MAX3485's **DE** (driver enable, active-high) and **/RE** (receiver enable, active-low) pins are driven by the ESP32 — conventionally tied together to one GPIO: drive **high to transmit** a query, **low to receive** the sensor's response. Exact GPIO: **TBD** (see [wiring.md](wiring.md)).
- **Why MAX3485 (not MAX485):** 3.3 V supply/logic — directly compatible with the ESP32 without level shifting.

## Capacitive Soil Moisture Sensor

- **Measures:** volumetric soil moisture (relative), reported as percent (`moisture` field).
- **Interface:** analog output voltage → ESP32 ADC.
- **Why capacitive:** unlike resistive probes, no exposed electrodes in the soil, so no electrolytic corrosion — better lifetime for continuous field deployment.
- **Calibration:** dry/wet endpoint calibration is **pending** (see [development status](../docs/development-status.md)); no calibration constants are documented yet.

## Soil pH Sensor Module

- **Measures:** soil pH (`pH` field) — second core input to the suitability engine (crops are evaluated against dataset pH ranges with a ±0.3 buffer).
- **Interface:** analog module output → ESP32 ADC (module-dependent signal conditioning).
- **Calibration:** buffer-solution calibration (e.g., pH 4/7) is **pending**; no calibration values or circuit constants are documented yet, deliberately.

## DHT22 — Ambient Temperature & Humidity

- **Measures:** air temperature (°C) and relative humidity (%) (`dht22.temp_c`, `dht22.humidity`).
- **Interface:** proprietary single-wire digital protocol on one GPIO (with pull-up).
- **Role:** ambient growing conditions; drives the dashboard weather card and its derived condition icon.

## BMP280 — Barometric Pressure

- **Measures:** atmospheric pressure in hPa (`pressure_hpa`).
- **Interface:** I2C (the module also supports SPI; I2C is the mode used here).
- **Role:** environmental context on the dashboard (low/normal/high pressure classification). Altitude derivation is **not** implemented anywhere in the current software and is not claimed.

## DS18B20 — Soil Probe Temperature

- **Measures:** in-soil temperature via waterproof probe (`ds18b20.temp_c`, shown as "Soil Probe" on the dashboard).
- **Interface:** 1-Wire digital bus on one GPIO (with pull-up).
- **Role:** distinguishes soil temperature from DHT22 air temperature.

## Raindrop Sensor Module

- **Measures:** rain presence and coarse intensity (`rain.raw` analog signal, `rain.intensity` classification, `rain.raining` boolean — classification into none/light/moderate/heavy is performed before the payload reaches the frontend).
- **Interface:** analog output → ESP32 ADC; these modules also provide a comparator-based digital threshold output (optional use, TBD).
- **Role:** rainfall banner and weather-state logic on the dashboard.

## Light Sensor

- **Measures:** ambient light level in lux (`light_lux`), classified on the dashboard from Dark up to Direct Sunlight (~100,000 lux range).
- **Module & interface:** **TBD** — the telemetry field and dashboard card exist in the software, but the specific light-sensing module for the hardware node has not been finalized/documented, so no part number or interface is claimed here.
- **Role:** sunlight-exposure context for the field site.
