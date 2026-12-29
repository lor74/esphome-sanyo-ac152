# Wiring

For the tested transmitter and receiver modules, with the module faces toward you and the pins pointing down:

- Transmitter pins, left to right: **GND, VCC, DAT**.
- Receiver pins, left to right: **GND, VCC, OUT**.

| Module pin | Connect to ESP32 |
|---|---|
| TX GND | GND |
| TX VCC | VIN / 5 V |
| TX DAT | GPIO4 |
| RX GND | GND |
| RX VCC | 3V3 |
| RX OUT | GPIO27 |

```text
ESP32                         IR modules
-----                         ----------
GND  ------------------------ TX GND
  |  ------------------------ RX GND
VIN/5V ---------------------- TX VCC
3V3  ------------------------ RX VCC
GPIO4 ----------------------- TX DAT
GPIO27 ---------------------- RX OUT
```

Do not assume the pin order is universal: check the markings or datasheet for your modules. In the tested setup the receiver is powered from 3.3 V and the transmitter from 5 V. Do not feed a 5 V logic output into an ESP32 GPIO.
