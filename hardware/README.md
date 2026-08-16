# Hardware

The Soil Suitability App sensing node is built around an **ESP32 development board** acting as the sensor gateway: it acquires soil and environmental measurements from a mixed set of interfaces (RS485, analog/ADC, single-wire digital, 1-Wire, I2C), and hands the assembled telemetry to the software system over Wi-Fi or serial.

> **Status:** bench prototype. Components below are the hardware actually used/selected for this project. GPIO pin assignments are **TBD** in this documentation until the firmware source is committed — no pin numbers here are invented. Statuses per component are in the [bill of materials](bill-of-materials.md).

## Documents

| Document | Contents |
| --- | --- |
| [sensor-overview.md](sensor-overview.md) | What each sensor measures, why it's in the system, and its role in soil analysis |
| [wiring.md](wiring.md) | ESP32 interface tree, MAX3485 direction control, pin policy |
| [communication.md](communication.md) | Electrical/bus protocols (RS485, I2C, 1-Wire, analog) and the uplink to the backend |
| [bill-of-materials.md](bill-of-materials.md) | Component list with status |
| [images/](images/README.md) | Wiring photos and diagrams (to be added) |

## Component Summary

| Component | Parameter | Interface | Controller |
| --- | --- | --- | --- |
| ESP32 dev board | Main controller / Wi-Fi gateway | Wi-Fi / UART / GPIO / ADC / I2C | — |
| Soil NPK sensor (ZTS-3002 / TR-EC/TH-NPK-pH type) | Nitrogen, Phosphorus, Potassium (variant-dependent: EC / soil temperature) | RS485 | ESP32 via MAX3485 |
| MAX3485 | TTL ↔ RS485 transceiver (3.3 V) | UART ↔ RS485 | ESP32 |
| Capacitive soil moisture sensor | Volumetric soil moisture | Analog voltage | ESP32 ADC |
| Soil pH sensor module | Soil pH | Analog (module-dependent) | ESP32 ADC |
| DHT22 | Ambient temperature & relative humidity | Proprietary single-wire digital | ESP32 GPIO |
| BMP280 | Barometric pressure | I2C | ESP32 |
| DS18B20 | Soil probe temperature | 1-Wire | ESP32 GPIO |
| Raindrop sensor module | Rain presence / intensity | Analog (+ optional digital threshold output) | ESP32 ADC/GPIO |
| Light sensor (module TBD) | Ambient light (lux) | TBD | ESP32 |

## Why These Sensors

The suitability engine ([backend rules engine](../backend/app/services/rules_engine.py)) evaluates crops on **N, P, K, and pH**, with **moisture** displayed and logged alongside — those five are the core agronomic inputs and map 1:1 to the crop dataset columns. The environmental set (DHT22, BMP280, DS18B20, rain, light) provides growing-condition context shown on the dashboard's weather/environment cards and captured in CSV session exports.

## Power & Interface Notes

- The ESP32 is a **3.3 V logic** device. The MAX3485 (as opposed to the 5 V MAX485) is chosen specifically because it is a 3.3 V-supply RS485 transceiver, so no level shifting is needed on the UART side.
- The RS485 soil sensor is powered per its vendor spec (these agricultural probes typically accept a wide DC supply range — consult the datasheet of the exact variant; not specified here to avoid guessing).
- Analog sensors (moisture, pH, raindrop) must stay within the ESP32 ADC input range (0–3.3 V); module boards with onboard dividers/amplifiers are used accordingly.
- Exact supply rails, decoupling, and connector choices will be documented with the PCB/enclosure revision (see [development status](../docs/development-status.md)).
