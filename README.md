# Slice Template — Nano, Small, 2-Layer (TEMP_NANO_S2L)

The starting point for a new Arduino Nano slice on the S board. It holds
only the slice core: the bus socket, a 12 V to 5 V buck, the socketed Nano,
the e-stop buffer, the bus links and the status LED. It is not meant to be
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
| D2 | ESTOP | E-stop input, LOW = stop, through the buffer U2 |
| D3 | INT | bus INT, through JP3 |
| D4 | SYNC | bus SYNC, through JP4 |
| D5 | LED | status LED (WS2812B, D1) |
| A4 | I2C_DAT | bus I2C SDA, through JP2 |
| A5 | I2C_CLK | bus I2C SCL, through JP1 |

**D2 is the stack's e-stop. Never make it an output and never switch its pull-up on. Do not run
example sketches that use pins 2 to 5:** D3, D4 and D5 are INT, SYNC and the status LED.
U2 keeps such a sketch from holding the other Slices at run, but this Slice would no longer see a stop.

JP1–JP4, named on the silkscreen above "JP: BUS", are solder jumpers, bridged
as made. Cut one to free its Nano pin from the bus.

## Status

- Built: not yet built. The silkscreen title reads "BREAD Slice /
  Template / SLC_TEMP / G3 r1 12-2026".
- Hand parts: A1 (Arduino A000005) in two 1x15 2.54 mm female headers (Sullins PPTC151LFBN-RC or
  equal), D1 and J1 (Sullins PPTC101LGBN-RC). JLC places the other 15 parts, all on the back.
- Not fitted: D2, C5 and C6.
- Assembly: snap the JLC panel's rails off and sand the edge before soldering the
  hand parts; a break-off tab sits partly in front of D1.
- Tested: none recorded.
- Known issues: none open.

The earlier template design is kept in
[`archive/hw_archive/nano-s2l-r1/`](archive/hw_archive/nano-s2l-r1/).

## Use

**Fit the Loaf's printed guide, supply off, and check that pin 1 meets pin 1.** One pin off puts 12 V
on the bus lines.

**USB does not feed the Loaf.** On USB alone, everything on this Slice's +5V runs from the PC's
port. The Nano's own fuse is 500 mA. D3 keeps USB off the +12V bus, apart from its leakage
(B340A: 0.5 mA at most at 25 °C, 20 mA at 100 °C), and the buck stays off until the bus has 7 to 8 V.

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
