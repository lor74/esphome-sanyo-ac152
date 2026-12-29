# SANYO_AC152 protocol notes

These notes describe the observed frame format used by the tested Sanyo SAP-KMRV74EH / RCS-4MHVPIS4EE combination. They are empirical findings, not an official protocol specification.

## Frame format

- 152 bits total.
- 19 bytes.
- Bits are decoded least-significant bit first within each byte.
- Carrier frequency: 38 kHz.
- Observed leader: approximately 3300 µs mark, 1725 µs space.
- Data marks: approximately 440 µs.
- A logical 1 uses an approximately 1290 µs space; a logical 0 uses an approximately 405 µs space.
- Final mark: approximately 440 µs.

## Checksum

For bytes 0 through 17, add the high and low hexadecimal nibbles of each byte. Subtract 8 and keep the result as an 8-bit value:

```cpp
uint8_t sum = 0;
for (int i = 0; i < 18; i++) {
  sum += (state[i] >> 4) + (state[i] & 0x0F);
}
state[18] = sum - 8;
```

The receiver rejects a frame if byte 18 does not match the calculated checksum.

## Observed fields

| Field | Meaning | Observed encoding |
|---|---|---|
| `data[5] & 0xC0` | Mode | `0x00` Auto, `0x40` Heat, `0x80` Cool, `0xC0` Dry |
| `data[5] & 0x0C` | Fan | `0x00` Auto, `0x04` speed 3, `0x0C` speed 2, `0x08` speed 1 |
| `data[6]` | Temperature | `((data[6] & 0x7F) + 8) / 2` °C |
| `data[8] & 0x20` | Power | Set = On, clear = Off |
| `data[13]` | Flap | `0x08` Swing, `0x09` Auto, `0x0A`–`0x0F` positions 1–6; `0x01` was also observed as Auto |
| `data[14] & 0x01` | Night Set Back | Set = On |
| `data[14] & 0x08` | High Power | Set = On |
| `data[15] & 0x01` | Quiet | Set = On |

High Power was observed to clear Quiet when enabled. Other bytes are preserved from the most recently received state frame unless a control explicitly changes them. Byte 11 varies between captures and is preserved rather than treated as a fixed constant.

## Example captured frame

A verified 24 °C, Cool, Quiet Off, flap position 3 state was:

```text
40 00 14 80 6E 80 28 E3 23 38 A5 CE 04 0C 00 00 00 00 89
```

The exact frame varies with the selected settings and other state fields.
