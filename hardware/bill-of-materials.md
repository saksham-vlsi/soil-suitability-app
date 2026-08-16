# Bill of Materials

Components actually part of the Soil Suitability App prototype. No prices are listed (none are documented for the project yet).

**Status legend:** `Prototype` — wired and exercised on the bench build · `Planned` — selected/expected but not yet integrated · `TBD` — part not finalized.

| Component | Quantity | Purpose | Interface | Status |
| --- | ---: | --- | --- | --- |
| ESP32 development board | 1 | Main controller, sensor gateway, Wi-Fi uplink | Wi-Fi / UART / GPIO / ADC / I2C | Prototype |
| Soil NPK sensor (ZTS-3002 / TR-EC/TH-NPK-pH type) | 1 | Soil N, P, K measurement | RS485 | Prototype |
| MAX3485 transceiver (module/IC) | 1 | 3.3 V TTL ↔ RS485 conversion for the NPK sensor | UART ↔ RS485 | Prototype |
| Capacitive soil moisture sensor | 1 | Volumetric soil moisture | Analog → ADC | Prototype |
| Soil pH sensor module | 1 | Soil pH | Analog → ADC | Prototype |
| DHT22 | 1 | Ambient temperature & humidity | Single-wire digital | Prototype |
| BMP280 module | 1 | Barometric pressure | I2C | Prototype |
| DS18B20 (waterproof probe) | 1 | Soil temperature | 1-Wire | Prototype |
| Raindrop sensor module | 1 | Rain detection / intensity | Analog (+ optional digital) | Prototype |
| Light sensor module | 1 | Ambient light (lux) | TBD | TBD |
| Breadboard, jumper wires, pull-up resistors | — | Bench prototyping | — | Prototype |
| Power supply (USB 5 V for ESP32; sensor supply per vendor spec) | — | System power | — | Prototype |
| Custom PCB | — | Post-breadboard hardware revision | — | Planned |
| Field enclosure | — | Weatherproof deployment | — | Planned |

Notes:

- "Prototype" deliberately stops short of "Tested": systematic sensor calibration/characterization has not been performed yet (see [development status](../docs/development-status.md)).
- The exact NPK probe variant determines whether EC/soil-temperature registers are available; record the purchased model number here once confirmed.
