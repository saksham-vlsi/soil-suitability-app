# Firmware Sensor Interfaces

How the firmware acquires each telemetry field. Hardware-side detail (electrical, wiring, part rationale) lives in [`hardware/`](../../hardware/README.md); this page is the firmware's view. Pin assignments are **TBD** pending the source commit — see [pin policy](../../hardware/wiring.md).

## UART + RS485 — Soil NPK Sensor

- UART at 9600 8N1 through the MAX3485 transceiver.
- Half-duplex master role: assert the DE//RE GPIO high, transmit the query frame, release to low, read the response with a timeout ([transaction detail](firmware_architecture.md#rs485-transaction-max3485-direction-control)).
- Query frames and response register layout come from the vendor datasheet of the exact probe variant (ZTS-3002 / TR-EC/TH-NPK-pH family, conventionally Modbus RTU). The register map is not reproduced here to avoid documenting guesses.
- Produces: `N`, `P`, `K` (mg/kg).

## ADC — Capacitive Soil Moisture

- Single analog channel, multi-sample averaged.
- Raw counts → percent requires dry/wet endpoint calibration, which is **pending**; until then the mapping is uncalibrated.
- Produces: `moisture` (%).

## ADC — Soil pH Module

- Single analog channel from the module's conditioned output.
- Voltage → pH mapping requires buffer-solution calibration (e.g., pH 4/7), which is **pending**.
- Produces: `pH`.

## ADC — Raindrop Sensor

- Analog channel; the raw reading is published as `rain.raw` and classified in firmware into `rain.intensity` (`light`/`moderate`/`heavy` — strings the frontend matches on) plus the `rain.raining` boolean.
- The module's comparator digital output is unused/TBD.
- Produces: `rain.raining`, `rain.intensity`, `rain.raw`.

## Single-wire — DHT22

- Timing-critical proprietary protocol on one GPIO with pull-up; standard driver libraries handle bit timing.
- Minimum 2 s between reads per the sensor spec — the sampling loop enforces this.
- Produces: `dht22.temp_c` (°C), `dht22.humidity` (% RH).

## 1-Wire — DS18B20

- 1-Wire bus on one GPIO with pull-up; waterproof probe placed in soil.
- Up to ~750 ms conversion time at 12-bit resolution; the loop starts a conversion and collects it later rather than blocking.
- Produces: `ds18b20.temp_c` (°C).

## I2C — BMP280

- Standard I2C read at address 0x76/0x77 (strap-dependent).
- Pressure converted to hPa. Altitude derivation is not implemented.
- Produces: `pressure_hpa` (hPa).

## Light Sensor — TBD

- The `light_lux` telemetry field is consumed by the dashboard, but the sensing module (and therefore its interface — I2C lux sensor vs. ADC photoresistor) is **not finalized**. This section will be completed when the part is chosen.
- Produces (once implemented): `light_lux` (lux).
