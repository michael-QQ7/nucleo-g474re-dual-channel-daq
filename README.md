# NUCLEO-G474RE Dual-Channel DAQ Shield

A two-channel analog front end that plugs into the Arduino headers of an ST NUCLEO-G474RE. It measures the voltage and current of a platinum heating wire.

**Status:** layout and file review complete. The board has not been built
<img width="1520" height="2020" alt="image" src="https://github.com/user-attachments/assets/51248e35-3fa9-4cea-9dec-9bcaa5d5e59d" />
<img width="1307" height="1057" alt="image" src="https://github.com/user-attachments/assets/345c3514-d758-441c-b1d1-78c2bec4e9a9" />
<img width="1218" height="1022" alt="image" src="https://github.com/user-attachments/assets/cab0d42c-988f-4a96-83a1-bf52d3ee97df" />
<img width="923" height="740" alt="image" src="https://github.com/user-attachments/assets/90f7bee3-c4b3-4a22-bdf7-e720bd420e6b" />


## Specifications

| | Voltage channel | Current channel |
|---|---|---|
| Input | J1 (`V+`, `V-`), single-ended | J2 (`S+`, `S-`, `SH`), external shunt sense leads only |
| Front end | 100 kΩ / 13 kΩ divider, OPA2333 buffer | INA240A2 (50 V/V), OPA2333 buffer |
| MCU pin | A0 / PA0 / ADC1_IN1 | A1 / PA1 / ADC2_IN2 |
| Ideal scale | 8.692 V/V | 8 A/V with a 2.5 mΩ shunt, zero at VREF/2 |
| Low-pass corner | about 1.38 kHz | about 1.38 kHz |

Board: 58.00 × 53.34 mm, 2 layers, 1.6 mm. Designed in LCEDA Pro (嘉立创EDA 专业版) 4.1.

The front carries a framed `MichaelQ` maker's mark. It is a solder-mask opening over the ground pour, so it shows as bare metal ([rendered view](analysis/pt_vi_shield_render_top.png)). Copper, drills and silkscreen are unchanged from the version covered by the design review.

The scales are calculated values. Calibrate against the measured reference voltage, zero point and known inputs.

## Files

| Folder | Contents |
|---|---|
| `manufacturing/` | Gerber ZIP, BOM, pick-and-place files, STEP model |
| `lceda/pt_vi_shield/` | LCEDA Pro project; open `pt_vi_shield.eprj3` and keep the folder intact |
| `schematic/` | Schematic as PDF and PNG |
| `analysis/` | Three-page design review (Chinese), pin-by-pin check, board views, rendered top view, Nucleo overlay, 1:1 print |

## Ordering

**Upload `manufacturing/pt_vi_shield_gerber.zip`. Do not order directly from the LCEDA project.** Two fixes exist only in this ZIP:

- The J1 silkscreen outline is trimmed clear of the pads.
- The two solder-paste openings of R7 are removed.

SHA-256 of the ZIP: `eced99813003162ebae69d1e40808762ea53b28138d1d2a6da5db8b79dd3fccc`

Before ordering, print `analysis/pt_vi_shield_print_1to1_A4.pdf` at 100 % and check the holes against the real Nucleo board.

## Assembly

- Fit R6 and leave R7 empty. Fitting both shorts AREF to ground.
- Solder D1 before J1. The two are only about 0.37 mm apart.
- Hold J2 straight while soldering, because its holes are slightly loose.
- Header pins go on the bottom side, pointing down.

## Before connecting the heater

- **`V-`, `SH` and the Nucleo ground are connected on the board.** Do not connect `V-` if the low end of the wire goes to a switching driver output such as OUT2. Current could return through the Nucleo or USB ground.
- **The current channel saturates below 13 A with a 2.5 mΩ shunt.** A 15 A peak cannot be measured. Use a different gain or shunt value for higher currents.
- **Check the JP8 reference setting.** With a 2.5 V reference, a 24 V input exceeds the ADC range.

See [page 3 of the review](analysis/review_page3.png) for the calculations.

## Credits

Based on SimpleFOC DriveShield (MIT, © 2024 SimpleFOCproject).
