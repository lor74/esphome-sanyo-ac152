# ESPHome Sanyo AC152

ESPHome-based infrared controller for compatible Sanyo air conditioners using the **SANYO_AC152** 152-bit (19-byte) infrared frame format. The project was developed and tested with a **Sanyo SAP-KMRV74EH** air conditioner and its **RCS-4MHVPIS4EE** remote control.

> **Compatibility note:** only the model and remote listed above have been verified by the author. Other Sanyo models may use a different protocol or frame layout. Compatibility with them is not guaranteed.

## Requirements

- ESPHome **2026.11.2 or newer** (minimum tested version).
- An ESP32-WROOM-32 development board.
- Separate 38 kHz IR transmitter and receiver modules.
- Home Assistant with the ESPHome integration.

## Features

- Receive and decode the original remote's complete 152-bit state frames.
- Transmit complete state frames at 38 kHz.
- Home Assistant climate entity: power, target temperature, mode and fan speed.
- Modes: Auto, Cool, Heat and Dry.
- Target temperature: 16–30 °C, 1 °C steps.
- Fan: Auto and speeds 1, 2 and 3.
- Flap: Auto, Swing and positions 1–6.
- Additional switches: Quiet, High Power and Night Set Back.
- Synchronize exposed entities when a command is received from the original remote.
- Validate the received frame checksum before accepting it.

## Hardware

The tested controller is an ESP32-WROOM-32 development board (ESP32 Dev Module) with separate 38 kHz IR transmitter and receiver modules.

| ESP32 pin | IR module | Connection |
|---|---|---|
| GPIO4 | Transmitter DAT | IR transmit signal |
| GPIO27 | Receiver OUT | IR receive signal |
| GND | TX GND and RX GND | Common ground |
| VIN / 5 V | TX VCC | Transmitter supply |
| 3V3 | RX VCC | Receiver supply |

### Wiring overview

![Illustrative wiring overview](docs/wiring-overview.png)

*Illustrative wiring diagram. Actual module layouts and pin labels may vary. Always verify the connections for your specific IR modules.*

See [hardware](docs/hardware.md) and [wiring](docs/wiring.md) for further details.

## Installation

1. Install ESPHome **2026.11.2 or newer** and add a new ESP32 device.
2. Copy `esphome/sanyo-ac152.yaml` into the device configuration.
3. Create a `secrets.yaml` next to the ESPHome configuration and define the secrets listed in [`secrets.yaml.example`](secrets.yaml.example).
4. Change the ESPHome device name if required. Keep it unique on your network.
5. Connect the IR modules using the pinout above.
6. Compile and flash the ESP32, initially over USB.
7. Add the discovered ESPHome device to Home Assistant.
8. Point the IR transmitter toward the air conditioner's IR receiver. Test the original remote first so the ESP32 can receive a valid state frame and synchronize its state.

Example `secrets.yaml` (do not commit your real file):

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
wifi_ap_password: "A_LONG_FALLBACK_AP_PASSWORD"
api_encryption_key: "GENERATE_A_UNIQUE_ESPHOME_API_KEY"
```

Generate an API encryption key with the ESPHome dashboard's key generator or the ESPHome CLI. Use a unique key and keep it private.

## Important behaviour

Sanyo remotes send a complete state frame when a button is pressed. The receiver therefore synchronizes the ESPHome entities from the received frame; it does not receive telemetry directly from the air conditioner. If the unit is switched off using its physical mains supply, the ESP32 cannot detect that event through IR alone.

The initial `sanyo_state` vector in the example is a captured state from the tested installation. After boot, use the original remote to send a command so the controller can learn the current full state before relying on incremental changes. Review the initial vector for your own installation before first use.

High Power was observed to clear Quiet on the tested remote/unit. This behaviour is reflected in the implementation.

## Protocol notes

The project handles 19 data bytes (152 bits), least-significant bit first within each byte. The checksum used by the tested remote is the sum of the hexadecimal nibbles in bytes 0–17, minus 8, truncated to one byte. See [protocol documentation](docs/protocol.md).

## Tested setup

- Air conditioner: Sanyo SAP-KMRV74EH
- Original remote: RCS-4MHVPIS4EE
- Protocol: SANYO_AC152, 152 bits / 19 bytes
- Controller: ESP32-WROOM-32 / ESP32 Dev Module
- ESPHome: **2026.11.2**
- Firmware framework: Arduino framework
- IR carrier: 38 kHz, 50% duty cycle

## Safety and limitations

This is a hobby project. Use a suitable regulated supply and check the voltage requirements of your IR modules before wiring. Do not connect 5 V signals directly to ESP32 GPIO pins. The project controls the air conditioner through infrared only; it does not measure room temperature or confirm the physical operating state of the unit.

Contributions, additional captures and compatibility reports are welcome. Please include the exact air-conditioner and remote model when reporting results.

## License

MIT. See [LICENSE](LICENSE).
