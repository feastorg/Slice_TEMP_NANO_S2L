---
title: "Architecture Overview"
description: "How the Nano slice template is built: the slice core and what it adds."
---

The connectors, the pin map and the limits are in the
[README](https://github.com/feastorg/Slice_TEMP_NANO_S2L#readme).

## The slice core

- **Supply:** +12V from the bus to +5V through U1, an AP63205 buck. It feeds the
  Nano through its 5V pin, and the status LED D1.
- **Grounds:** the bus ground (GNDPWR) and the logic ground (GND) meet only at NT1,
  beside the buck.
- **E-stop:** the bus line reaches D2 through R1 (1 kΩ). R2 (100 kΩ) pulls D2 low,
  so an open line reads stop. Nothing on the board acts on it by itself: the
  sketch must, and so must any circuit you add that can move, heat or switch.
- **Bus:** I2C (A4, A5), INT (D3) and SYNC (D4) go to the bus socket through the solder
  jumpers JP1-JP4.

## What this board adds

Nothing: it is the starting point for a new slice. The board has the core, the
Nano's socket and the bus socket, and free space.

Build option B, not fitted: D2, C5 and C6 feed +12V to the Nano's own regulator,
which then makes the +5V (about 100 mA at most). Leave out U1, L1 and C1-C4 with it:
never fit both.
