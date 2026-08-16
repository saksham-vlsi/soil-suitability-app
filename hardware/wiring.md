# Wiring & Interface Reference

> **Pin policy:** the firmware source (which is the single source of truth for GPIO assignments) is not yet committed to this repository. Every pin below is therefore marked **TBD** rather than invented. This file will be updated with the verified GPIO map when `firmware/src/` lands.

## ESP32 Interface Tree

```text
ESP32
 ├── UART ──── MAX3485 ──── RS485 (A/B) ──── Soil NPK Sensor
 │              └── DE + /RE direction control ← GPIO (TBD)
 ├── ADC  ──── Capacitive Soil Moisture Sensor
 ├── ADC  ──── Soil pH Sensor Module
 ├── GPIO ──── DHT22 (single-wire digital, pull-up)
 ├── GPIO ──── DS18B20 (1-Wire, pull-up)
 ├── I2C (SDA/SCL) ── BMP280
 ├── ADC/GPIO ─ Raindrop Sensor (analog out; optional digital threshold out)
 └── TBD  ──── Light Sensor (module not finalized)
```

## RS485 / MAX3485 Detail

The NPK sensor link is the only differential bus in the system and the part most worth getting right:

```text
ESP32                    MAX3485                    NPK Sensor
─────                    ───────                    ──────────
UART TX (TBD)  ────────► DI
UART RX (TBD)  ◄──────── RO
GPIO   (TBD)   ────────► DE ─┐  tied together:
                         /RE ─┘  HIGH = drive bus (transmit query)
                                 LOW  = release bus (receive response)
                         A  ◄──────────────────────► A
                         B  ◄──────────────────────► B
3V3            ────────► VCC
GND            ────────► GND ──────────────────────► GND (common reference)
```

Notes:

- The bus is **half-duplex**: the ESP32 asserts DE//RE high only while transmitting the query frame, then drops it low to listen for the sensor's response. Timing of that turnaround is a firmware responsibility (see [firmware architecture](../firmware/docs/firmware_architecture.md)).
- A/B polarity naming varies between transceiver boards and sensor vendors — verify with the actual hardware rather than trusting silkscreen.
- Termination/biasing resistors: standard RS485 practice applies for longer cable runs; the bench prototype's exact resistor placement is not documented yet.

## Analog Inputs

| Signal | Source | Constraint |
| --- | --- | --- |
| Soil moisture | Capacitive probe analog out | Must remain within 0–3.3 V ADC range |
| Soil pH | pH module analog out | Module-dependent conditioning; calibration pending |
| Rain raw signal | Raindrop module analog out | Raw value is classified into intensity in firmware |

ADC channel assignments: **TBD**.

## Digital Inputs

| Signal | Protocol | Notes |
| --- | --- | --- |
| DHT22 | Proprietary single-wire | One GPIO + pull-up; sensor limits polling to ≥2 s per read |
| DS18B20 | 1-Wire | One GPIO + pull-up; waterproof probe variant |
| Raindrop DO (optional) | Comparator digital out | Threshold set by module potentiometer; use TBD |

## I2C Bus

| Device | Address | Notes |
| --- | --- | --- |
| BMP280 | 0x76 or 0x77 (strap-dependent) | Verify with an I2C scan on the actual board |

SDA/SCL GPIO assignment: **TBD**.
