# kmm – Low-cost kinematic mirror mount with Hall-effect position feedback

A 3D-printed kinematic mirror mount for 2" square optics with built-in **tilt and gap sensing**. Linear Hall-effect sensors in one plate measure the field of neodymium magnets in the opposite plate. From the field change, the firmware computes how far the mirror is tilted and how much the plate gap has changed.

The goal is a **low-cost alternative to commercial mounts with position feedback**, for teaching labs at schools and universities, where knowing the mirror angle to roughly 0.1 mrad is useful and commercial solutions are far too expensive.

> **Status: work in progress.** Mechanics are printed, the sensor bench test is underway, and readout electronics (Rev A) are being designed. No calibration results yet.

<!-- Add a photo of the current prototype here -->
<!-- ![Prototype](docs/img/prototype.jpg) -->

---

## How it works

```
 fixed plate                 moving plate (mirror)
 ┌──────────┐   ~3.5 mm gap  ┌──────────┐
 │ DRV5056 ─┼───── B(z) ─────┼─ magnet  │
 │ (Hall)   │                │ Ø4×1.5   │
 └──────────┘                └──────────┘
        │ analog out
        ▼
   ADS1115 (16-bit ADC) ──I²C──► RP2040 ──USB──► PC
```

- Each **DRV5056A4** outputs a voltage proportional to the magnetic flux density $B$ along the sensor axis.
- On axis, the field of a cylindrical magnet falls off steeply with distance $z$, so small changes in gap give measurable changes in voltage.
- With two sensors at known positions relative to the pivot ball, the local gap changes $\Delta z_1, \Delta z_2$ give the tilt about both adjustment axes:

$$\theta_i \approx \frac{\Delta z_i}{r_i}$$

  where $r_i$ is the distance of sensor $i$ from the pivot.
- The sensor sensitivity scales with supply voltage, so the readout is **ratiometric**. The ADC also measures the 3.3 V rail and every reading is normalised to it.

### Expected sensitivity (first-order estimate, not yet measured)

| Quantity | Value |
|---|---|
| Magnet | Ø 4 × 1.5 mm, N52, axially magnetised |
| Magnet–sensor distance | ≈ 5 mm |
| Field at 5 mm (on axis) | ≈ 20 mT |
| Field gradient at 5 mm | ≈ 9 mT/mm |
| Sensor output (A4, 3.3 V) | ≈ 0.15 V/mm |
| ADC resolution (±2.048 V range) | 62.5 µV/LSB |

In practice the resolution will be limited by sensor noise and temperature drift, not by the ADC. Measuring these is the purpose of the current bench test.

---

## Hardware

### Mechanics
- Plate geometry based on a commercial 2" kinematic mount (see [Attribution](#attribution)), modified with sensor pockets, magnet seats and cable channels.
- Printed in **PETG** on a Bambu Lab A1 (0.16 mm layers, 4–5 walls, 40–60 % gyroid infill).
- Adjusters, pivot ball, springs and contact inserts are taken from an original mount, so the adjustment range matches the original.

### Electronics (Rev A, in design)

| Part | Function |
|---|---|
| TI DRV5056A4 (SOT-23) | Unipolar linear Hall sensor, one per axis |
| TI ADS1115 | 16-bit ΔΣ ADC, I²C (address 0x48) |
| Waveshare RP2040-Zero | Microcontroller, USB to PC; soldered flat via castellated pads |
| RC low-pass (1 kΩ / 100 nF) | Anti-aliasing at each ADC input, $f_c \approx 1.6$ kHz |

**ADC channel mapping**

| Channel | Signal |
|---|---|
| AIN0 | Sensor 1 |
| AIN1 | Sensor 2 |
| AIN2 | 3.3 V rail (ratiometric reference) |
| AIN3 | Spare (third sensor or magnet-free reference sensor) |

Sensors connect to the board via thin twisted wires soldered to through-hole pads with strain relief, since the sensor pockets are too small for a sensor PCB.

---

## Roadmap

- [x] Printed plates with sensor pockets and magnet seats
- [x] Schematic started (KiCad 10)
- [ ] Bench test: sensor output vs. distance (3–7 mm in 0.1 mm steps), noise, resolution
- [ ] Readout PCB Rev A: layout and order
- [ ] Assembly with original adjusters and springs
- [ ] Angle calibration with a laser pointer ($\theta = \Delta x / 2L$) and fit
- [ ] Reference measurement against an autocollimator
- [ ] Fully own, parametric redesign of the plates

---

## Repository structure

```
hardware/
  steuerplatine/          KiCad project for the readout board
mechanics/
  derived-from-thorlabs/  plate models derived from the original CAD (see Attribution)
firmware/                 RP2040 firmware
analysis/                 calibration and evaluation scripts (Python)
docs/                     notes, images
```

---

## Attribution

The plate geometry in `mechanics/derived-from-thorlabs/` is based on the publicly available CAD model of the **Thorlabs KM200S** kinematic mirror mount and was modified for this project (sensor pockets, magnet seats, cable channels, removed engraving). Thorlabs is not affiliated with or endorsing this project. *KM200S* is a product designation of Thorlabs, Inc.

These files are **not** covered by the license of this repository. All other files (electronics, firmware, analysis) are my own work.

## License

- Electronics: CERN-OHL-P-2.0
- Firmware and analysis code: MIT

Except for `mechanics/derived-from-thorlabs/`, see [Attribution](#attribution).

---

*Lukas Filipon · B.Sc. Physics, Karlsruhe Institute of Technology (KIT)*
