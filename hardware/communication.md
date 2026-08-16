# Communication Interfaces

Two layers of communication exist in the Soil Suitability App:

1. **Sensor-side buses** — how the ESP32 talks to each sensor (RS485, I2C, 1-Wire, single-wire, analog).
2. **Uplink** — how the assembled telemetry reaches the FastAPI backend (Wi-Fi HTTP or serial).

The uplink payload format is defined once, canonically, in [firmware/docs/communication_protocol.md](../firmware/docs/communication_protocol.md).

---

## 1. Sensor-Side Buses

### RS485 (Soil NPK Sensor)

- Differential half-duplex pair (A/B) via the MAX3485 transceiver.
- Query/response pattern: ESP32 transmits a request frame with DE//RE asserted, releases the bus, and reads the sensor's reply. These agricultural probes conventionally speak Modbus RTU at 9600 baud; the authoritative register map is the vendor datasheet for the exact probe variant.
- Robust over the cable lengths and electrical noise of an in-field soil probe — the reason this sensor class doesn't use TTL UART directly.

### I2C (BMP280)

- Standard-mode I2C; BMP280 responds at address 0x76/0x77 depending on the SDO strap.
- Pressure read as hPa and forwarded as `pressure_hpa`.

### 1-Wire (DS18B20)

- Single GPIO bus with pull-up; supports the waterproof soil-temperature probe.
- Conversion time (up to ~750 ms at 12-bit) must be respected by the firmware sampling loop.

### Single-wire digital (DHT22)

- Proprietary timing-based protocol on one GPIO; minimum ~2 s between reads per the sensor spec.

### Analog (moisture, pH, raindrop)

- Direct ADC sampling on the ESP32 (0–3.3 V). Averaging/filtering strategy is a firmware concern; calibration of moisture and pH channels is pending.

---

## 2. Uplink to the Backend

Both modes are already implemented on the backend side (`backend/app/services/sensor_service.py`, `backend/app/ingestion/workers.py`); the firmware's job is to speak the matching side of each.

### Wi-Fi HTTP (primary)

- The ESP32 joins the local network and serves its latest telemetry as **JSON over HTTP GET** at its root URL (`http://<esp32-ip>/`).
- The backend polls this endpoint every **2 seconds** with a **5-second timeout**; a failed poll marks the sensor disconnected until it responds again.
- The user connects by entering the ESP32's IP in the frontend Gateway view; the backend verifies reachability before the dashboard opens.

### Serial (fallback)

- Newline-delimited JSON documents at **9600 baud** over USB-serial.
- Backend default port: `COM3` (Windows) / `/dev/ttyUSB0` (Linux/Mac).
- Used for bench debugging without a network.

### Simulation (development)

- When neither hardware path is available, the backend generates simulated readings so frontend/backend development doesn't require hardware. This is a software feature, not a hardware mode — noted here so bench observations aren't confused with real sensor data.
