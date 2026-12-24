---
title: "Architecture Overview"
description: "How the Nano slice template is built: the slice core and what it adds."
---

The connectors, the pin map and the limits are in the
[README](https://github.com/feastorg/Slice_TEMP_NANO_S2L#readme).

## The slice core

- **Supply:** +12V from the bus through D3 to U1, an AP63205 buck that makes +5V. It feeds the
  Nano through its 5V pin, the e-stop buffer and the status LED D1. D3 (B340A) keeps USB power
  from running back through the buck onto the bus. At 2 A out it takes about 0.5 V and 0.5 W, the
  most by its datasheet. Join other 12 V loads to +12V, ahead of D3.
- **Buck enable:** R4 (100 kΩ from +12V, ahead of D3) and R5 (18 kΩ) start the buck at 7.2 to 8.1 V
  on the bus and stop it at 6.0 to 7.4 V, so on USB alone it stays off. Do not join EN to VIN: the
  buck would then run on USB at full duty, and +5V would overshoot to 6 V or more when the Loaf is
  switched on (simulated).
- **Grounds:** the bus ground (GNDPWR) and the logic ground (GND) meet only at NT1,
  beside the buck.
- **E-stop:** the bus line reaches the buffer U2 (74LVC1G17) through R1 (1 kΩ), and U2 drives D2
  through R3 (1 kΩ). R2 (100 kΩ) pulls U2's input low, so an open line reads stop. A sketch
  cannot drive the bus line. Nothing on the board acts on a stop by itself: the sketch must. A
  circuit you add that can move, heat or switch needs its own hardware gate on `ESTOP_BUF`.
- **Bus:** I2C (A4, A5), INT (D3) and SYNC (D4) go to the bus socket through the solder
  jumpers JP1-JP4.

## What this board adds

Nothing: it is the starting point for a new slice. The board has the core, the
Nano's socket and the bus socket, and free space.

Build option B, not fitted: D2, C5 and C6 feed +12V to the Nano's own regulator,
which then makes the +5V (about 100 mA at most). Leave out U1, L1, D3, R4, R5 and C1-C4 with it:
never fit both.
