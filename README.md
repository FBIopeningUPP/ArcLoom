# ArcLoom

ArcLoom replaces the wiring harness on a motorcycle with seven small PCBs on one CAN FD bus.
Every board sits near the part it controls, so the long bundle of wires gets much shorter.
A four wire cable (12 V, GND, CAN H, CAN L) runs between the boards.

![The seven ArcLoom boards](images/group-render.png)

## The boards

| Board | Size | What it does | Main parts |
|---|---|---|---|
| **AL Pod** | 4.6 × 2.9 cm | Reads six handlebar buttons near the grip and sends them on CAN. | STM32G431, TJA1044, button filters, ESD diodes |
| **AL Switch** | 5.5 × 4.4 cm | Front junction. Feeds the two pods, measures their current, joins the harness. | STM32G431, INA293, 0.1 Ω shunts, fuses |
| **AL Core** | 4.4 × 3.5 cm | USB port for setup from a laptop. | STM32G431, USB-C, USBLC6 ESD |
| **AL Power** | 5.6 × 5.4 cm | Battery input, fuses, 12 V to 5 V and 3.3 V supplies, battery current sense. | MP9486, TLV62568, INA293, mini blade fuse holders |
| **AL Output** | 5.7 × 5.0 cm | Six protected outputs: indicators, headlight, horn, and one spare. | STM32G431, 4 × BTS70082 high-side switch |
| **AL Accessory** | 5.7 × 5.0 cm | Two fused accessory loads, for example a phone charger or a light bar. | STM32G431, 2 × BTS70082 |
| **AL Link** | 3.9 × 6.1 cm | Bridge to a phone or PC over USB and Wi-Fi. | STM32G431, ESP32-S3-MINI-1 |

One full bike uses nine boards: one each of AL Switch, Core, Power, Output, Accessory and Link, plus two AL Pods.

## Pictures

| | |
|---|---|
| ![AL Power](images/renders/al-power-top.png) | ![AL Switch](images/renders/al-switch-top.png) |
| **AL Power** — battery in, fuses, supplies | **AL Switch** — front junction |
| ![AL Core](images/renders/al-core-top.png) | ![AL Pod](images/renders/al-pod-top.png) |
| **AL Core** — USB setup port | **AL Pod** — six buttons |
| ![AL Output](images/renders/al-output-top.png) | ![AL Accessory](images/renders/al-accessory-top.png) |
| **AL Output** — lights, horn, indicators | **AL Accessory** — two extra loads |
| ![AL Link](images/renders/al-link-top.png) | |
| **AL Link** — USB and Wi-Fi bridge | |

## Files to order and build

- **Gerbers, all boards in one zip:** [production/ArcLoom-gerbers.zip](production/ArcLoom-gerbers.zip)
- **Bill of materials, all boards:** [production/ArcLoom-BOM.csv](production/ArcLoom-BOM.csv) — 469 parts, sorted by value and footprint
- **Schematics:** [AL Pod](production/al-pod/al-pod-schematic.pdf) ·
  [AL Switch](production/al-switch/al-switch-schematic.pdf) ·
  [AL Core](production/al-core/al-core-schematic.pdf) ·
  [AL Power](production/al-power/al-power-schematic.pdf) ·
  [AL Output](production/al-output/al-output-schematic.pdf) ·
  [AL Accessory](production/al-accessory/al-accessory-schematic.pdf) ·
  [AL Link](production/al-link/al-link-schematic.pdf)

Each board has its own folder in `production/` with the gerber zip, the drill files,
the BOM, the pick and place file (`.csv`) and the schematic PDF.

## How to order

1. Pick the board you want and take its zip from `production/<board>/`.
2. Upload the zip to a PCB house, for example JLCPCB or PCBWay. Use 1.6 mm FR4, 2 layers, HASL.
3. Order the parts from the BOM. Most parts are 0603, and all the ICs are on one side of the board.
4. If you want the pick and place file for assembly, use `production/<board>/<board>-pos.csv`.

## How to build

1. Solder the small parts first, then the ICs. A stencil and a hot plate make this much easier.
2. Solder the wire pads last. Each pad is marked on the silkscreen, for example `VIN`, `GND`, `CAN H`, `CAN L`.
3. Flash the STM32 over the SWD pads. Every board has the same five pads: `SWD_VREF`, `SWDIO`, `SWCLK`, `SWD_NRST`, `SWD_GND`.
4. Flash the ESP32 on AL Link over the `ESP PROGRAMMING` pads.
5. Fit the 120 Ω CAN termination resistor only on the two boards at the ends of the bus. Leave it off on the other boards.

## Notes

- Every board is fully routed. KiCad reports zero unconnected pads on all seven boards.
- KiCad still gives a few size warnings: small copper rings on AL Pod, AL Output, AL Switch and AL Accessory,
  and footprint overlaps on some boards. Ask your PCB house if it can make rings under 0.13 mm.
- The firmware folder is empty. Firmware is the next step.
- The Windows setup app is planned but not written. The boards keep working without it.
- The design journal is in [JOURNAL.md](JOURNAL.md).

## Repository layout

```
hardware/     KiCad projects, one folder per board
lib/          shared symbols, footprints and 3D models
production/   gerbers, drill files, BOM, pick and place, schematic PDFs
images/       3D renders
JOURNAL.md    build log with timelapse links
```
