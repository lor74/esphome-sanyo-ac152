# Hardware

## Tested equipment

- ESP32-WROOM-32 development board, selected as **Espressif ESP32 Dev Module** in ESPHome.
- 38 kHz IR transmitter module (tested 5 V supply).
- 38 kHz IR receiver module (tested 3.3 V supply).
- Sanyo SAP-KMRV74EH air conditioner.
- Sanyo RCS-4MHVPIS4EE original remote control.

The exact electrical characteristics of IR modules vary. Verify the module pin labels and supply requirements before connecting them. The wiring below describes the tested modules, not every module sold under similar names.

## ESP32 pin assignment

| ESP32 | Connection |
|---|---|
| GPIO4 | Transmitter data input (DAT) |
| GPIO27 | Receiver signal output (OUT) |
| VIN / 5 V | Transmitter VCC |
| 3V3 | Receiver VCC |
| GND | Both module grounds |

The transmitter and receiver share a common ground with the ESP32.
