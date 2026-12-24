# Slice Template — Nano, Small, 2-Layer (TEMP_NANO_S2L)

The starting point for a new Arduino Nano slice on the S board. It holds
only the slice core: the bus socket, a 12 V to 5 V buck, the socketed Nano,
the e-stop input, the bus links and the status LED. It is not meant to be
made as it is: copy it and add the new slice's circuit.

**Board:** S, 70 × 100 mm · **MCU:** Arduino Nano, socketed ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/hardware/Slice_TEMP_NANO_S2L/)

## Connections

None besides the bus socket (J1): a slice made from the template adds its
own connectors.

## Nano pin map

The pins the template uses. Every other Nano pin is free and carries a net
label on the schematic.

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | ESTOP | E-stop input, LOW = stop (1 kΩ in series, 100 kΩ to GND) |
| D3 | INT | bus INT, through JP3 |
| D4 | SYNC | bus SYNC, through JP4 |
| D5 | LED | status LED (WS2812B, D1) |
| A4 | I2C_DAT | bus I2C SDA, through JP2 |
| A5 | I2C_CLK | bus I2C SCL, through JP1 |

JP1–JP4, named on the silkscreen above "JP: BUS", are solder jumpers, bridged
as made. Cut one to free its Nano pin from the bus.

## Status

- Built: not yet built. The silkscreen title reads "BREAD Slice /
  Template / SLC_TEMP / G3 r1 12-2026".
- Hand parts: A1 (Arduino A000005), D1, J1 (Sullins PPTC101LGBN-RC), R1 and R2.
  R1 and R2 are on the front; soldering them by hand keeps JLC's parts on the back
  only.
- Not fitted: D2, C5 and C6.
- Assembly: snap the JLC panel's rails off and sand the edge before soldering the
  hand parts; a break-off tab sits partly in front of D1.
- Tested: none recorded.
- Known issues: none open.

The earlier template design is kept in
[`archive/hw_archive/nano-s2l-r1/`](archive/hw_archive/nano-s2l-r1/).

## Use

**Do not plug USB into a Slice that sits in an unpowered Loaf.** USB feeds the
Nano's +5V. From there current runs back through the buck (L1, then U1's
internal switch) onto the +12V bus, at about 4 V by calculation. Every Slice in
the Loaf shares that bus, so one laptop port may try to power them all. Power
the Loaf first, or take the Slice out.

Firmware: none (`firmware/` holds only a placeholder). Firmware for a slice
made from this template reads the e-stop (D2 on a Nano) with no internal
pull-up, as [Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Developed_by-UWO--FAST--et--al-orange" alt="Developed by UWO-FAST et al.">
    <img src="https://img.shields.io/badge/Powered_by-Open_Source-blue" alt="Powered by Open Source">
  </p>
</div>
