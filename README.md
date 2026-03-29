# Gaming keypad (QMK)

Custom one-handed keypad built around a **Seeed XIAO RP2040** and a **5×5** switch matrix with **21 keys**. Diodes are wired **column-to-row (COL2ROW)**. This repository tracks hardware notes and a vendored [QMK](https://qmk.fm/) tree for firmware work.

## Hardware

The MCU footprint on the PCB is `XIAO-RP2040-DIP`. The matrix uses rows **Row1**–**Row5** and columns **Col1**–**Col5**; physical layout omits four positions so only 21 switches are populated (see the switch matrix schematic).

### Switch matrix (21 keys, COL2ROW)

![Switch matrix schematic: 21 MX-style switches with diodes column-to-row](schematics.png)

Columns run to one side of each switch; the other side connects to the diode **anode**, and the diode **cathode** ties to the row lines—standard COL2ROW orientation for QMK.

### MCU wiring

![XIAO RP2040 schematic: matrix nets to Row/Col labels](mcu.png)

### Keyboard Layout

From: https://www.keyboard-layout-editor.com/#/ 

![Keypad](keyboard-layout.png)

And the [generated json](layout.json)

### Pin mapping (matrix nets → XIAO RP2040)

| Matrix | GPIO / label (Seeed naming) | MCU pin |
|--------|------------------------------|---------|
| Row 1  | D9 / P4 (MISO)               | 10      |
| Row 2  | D0 / P26 (A0)                | 1       |
| Row 3  | D8 / P2 (SCK)                | 9       |
| Row 4  | D6 / P0 (TX)                 | 7       |
| Row 5  | D7 / P1 (RX)                 | 8       |
| Col 1  | D5 / P7 (SCL)                | 6       |
| Col 2  | D1 / P27 (A1)                | 2       |
| Col 3  | D2 / P28 (A2)                | 3       |
| Col 4  | D3 / P29 (A3)                | 4       |
| Col 5  | D4 / P6 (SDA)                | 5       |

Pin layout on the module (matches the silk-style labels above):

```text
         ┌──────┐
     ┌───┘______└───┐
Row2 ┤ D0      VBUS ├ X
Col2 ┤ D1       GND ├ GND
Col3 ┤ D2     +3.3V ├ +3.3V
Col4 ┤ D3       D10 ├ X
Col5 ┤ D4        D9 ├ Row1
Col1 ┤ D5        D8 ├ Row3
Row4 ┤ D6  B  R  D7 ├ Row5
     └─────╨──╨─────┘
```

## QMK resources

- [QMK](https://qmk.fm/) — project home  
- [qmk_firmware](https://github.com/qmk/qmk_firmware) — upstream firmware source  
- [QMK Toolbox](https://github.com/qmk/qmk_toolbox) — GUI for flash and bootloader workflows  
- [QMK CLI](https://github.com/qmk/qmk_cli) — `qmk` command-line tool (`qmk compile`, `qmk flash`, etc.) once a keyboard target exists in the tree  

Setup and documentation: [QMK docs](https://docs.qmk.fm/).

## Bootloader and flashing

1. Hold **BOOT**, press and release **RESET**, then release **BOOT**. The XIAO RP2040 should enumerate as a USB device (typically a **UF2** mass-storage bootloader volume).
2. Flash a built **`.uf2`** with QMK Toolbox or by copying it onto that volume. See [Flashing firmware](https://docs.qmk.fm/#/newbs_flashing) for the full workflow.

Firmware integration for this keypad (keyboard definition under `qmk_firmware/keyboards/…`) is still **in progress**. When a `keyboard` and `keymap` target exist, you will be able to use the CLI roughly like:

```bash
qmk compile -kb <vendor>/<keyboard> -km <keymap>
qmk flash -kb <vendor>/<keyboard> -km <keymap>
```

Until then, use the hardware sections above when creating or adapting a QMK board.

## Layout

The key layout was prototyped in [Keyboard Layout Editor](https://www.keyboard-layout-editor.com/#/). Add a KLE JSON export to this repository if you want the layout versioned alongside the hardware.
