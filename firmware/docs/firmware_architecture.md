# Firmware Architecture

Design the ESP32 firmware must satisfy. The external contract (payload schema, transports, timings) is fixed by the implemented software — see [communication_protocol.md](communication_protocol.md). Internals below are the working design for the bench prototype; source is pending commit under [`../src/`](../src/README.md).

## Control Flow

```text
boot
 ├─ init serial console (debug + serial-JSON fallback uplink)
 ├─ init UART for MAX3485/RS485 link (9600 8N1)
 ├─ init GPIO: MAX3485 DE//RE direction pin (default LOW = receive)
 ├─ init ADC channels: moisture, pH, raindrop
 ├─ init 1-Wire (DS18B20) and single-wire (DHT22) buses
 ├─ init I2C and probe BMP280 (0x76/0x77)
 ├─ join Wi-Fi (station mode), obtain IP
 └─ start HTTP server: GET /  → latest telemetry JSON

loop
 ├─ sample sensors (respecting per-sensor minimum intervals)
 ├─ derive fields (rain intensity classification from raw ADC)
 ├─ rebuild telemetry document (omit/null failed sensors)
 └─ publish: HTTP server serves it; optionally print JSON line to serial
```

## Sensor Sampling Constraints

| Sensor | Constraint the loop must respect |
| --- | --- |
| NPK (RS485) | Query/response turnaround; DE//RE asserted only during transmit; response timeout handling |
| DHT22 | ≥ 2 s between reads (sensor spec) |
| DS18B20 | Up to ~750 ms conversion at 12-bit resolution |
| BMP280 | Standard I2C read; negligible latency |
| ADC channels | Multi-sample averaging recommended for noisy analog probes |

Because the backend polls every 2 s, a full sampling cycle comfortably fits between polls; the HTTP handler serves the last completed document rather than sampling on-demand, so a slow sensor can never stall the uplink.

## RS485 Transaction (MAX3485 direction control)

```text
1. DE//RE ← HIGH            (enable driver)
2. UART write: query frame  (per NPK sensor vendor register map)
3. wait for TX complete     (do not drop DE early — truncates the frame)
4. DE//RE ← LOW             (release bus, enable receiver)
5. UART read: response      (with timeout)
6. parse registers → N, P, K values
```

A missed/garbled response marks the NPK fields as failed for that cycle (omitted/nulled in the payload) rather than repeating the previous values.

## Error Handling

- **Sensor failure:** omit or null that sensor's fields; the software renders "NA" and logs `NA` in CSV exports by design.
- **Wi-Fi loss:** the backend detects this itself via poll timeouts (reports the node disconnected); firmware should attempt rejoining the network. Serial-JSON remains available as a bench fallback.
- **Never fabricate:** the missing-value pathway exists end-to-end precisely so the firmware never has to invent a reading.

## Explicit Non-Features

No FreeRTOS-specific task architecture is claimed beyond the framework defaults, and there is **no OTA update mechanism, no payload encryption, and no cloud uplink** in the current project. If any of these are added later, this document and the roadmap must be updated together.
