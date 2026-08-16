# Firmware Source

**The ESP32 firmware source has not been committed to the repository yet** — this directory is its designated home, created deliberately empty rather than populated with placeholder code.

When committed, the source must satisfy the repo-verified contract in [`../docs/communication_protocol.md`](../docs/communication_protocol.md):

- Serve the telemetry JSON at `GET http://<esp32-ip>/` (backend polls every 2 s, 5 s timeout).
- Optionally emit the same JSON as newline-delimited lines over serial at 9600 baud.
- Follow the payload schema exactly (core fields `N`, `P`, `K`, `pH`, `moisture`; extended fields per the schema).
- Omit or null failed sensors' fields — never send stale/fabricated readings.

The commit should also update [`hardware/wiring.md`](../../hardware/wiring.md) with the real GPIO map, replacing the TBD markers.
