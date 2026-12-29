# Supported functions

The following functions were tested against the Sanyo SAP-KMRV74EH and RCS-4MHVPIS4EE remote.

| Function | Supported values |
|---|---|
| Power | On / Off |
| Operating mode | Auto, Cool, Heat, Dry |
| Target temperature | 16–30 °C, 1 °C increments |
| Fan speed | Auto, 1, 2, 3 |
| Air flap | Auto, Swing, positions 1–6 |
| Quiet | On / Off |
| High Power | On / Off |
| Night Set Back | On / Off |

The Home Assistant climate entity exposes power, mode, target temperature and fan speed. The three special functions are separate switches. Separate select/number/switch entities are also provided by the ESPHome configuration.

The receiver decodes complete frames from the original remote and publishes the state to the entities. Physical power loss at the air conditioner cannot be detected by the IR receiver.
