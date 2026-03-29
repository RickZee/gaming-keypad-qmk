# Gaming keypad — next steps

## Here’s a practical “what to do next” list based on your current README.md, root assets, and repo layout.

1. Treat firmware as the main open item

The README still says integration under qmk_firmware/keyboards/… is in progress. Until you add a real keyboard there, you cannot run qmk compile / qmk flash for this board. Everything below is about adding that target.

2. Set up a QMK build environment

Use either:

Global QMK install (typical): follow QMK setup and point qmk at your tree, or
This repo’s qmk_firmware/ and qmk_cli/: install CLI from qmk_cli and ensure the toolchain can build RP2040 (ARM GCC, etc., per QMK docs).
Goal: you can run qmk compile -kb … -km … successfully for some RP2040 board as a sanity check before your custom keyboard exists.

3. Add a new keyboard definition for this keypad

In qmk_firmware/keyboards/, create something like yourname/gaming_keypad/ (pick a vendor/name you’re happy to maintain) with:

keyboard.json or classic rules.mk + config.h (depending on how you scaffold).
MCU / board: Seeed XIAO RP2040 — use whatever QMK expects for that module in your QMK version (board name, bootloader rp2040, etc.). Match upstream QMK’s existing RP2040 / XIAO patterns if any appear in your tree’s docs or similar keyboards.
Matrix: DIODE_DIRECTION COL2ROW (as in the README).
Pins: use the README’s Pin mapping table (rows/cols → GPIO) as the source of truth for MATRIX_ROW_PINS / MATRIX_COL_PINS (or the info.json equivalent).
4. Build the keymap from your layout files

You already have:

layout.json — KLE-style export
keyboard-layout.png — visual reference
Next step is to translate that into keymaps/default/keymap.c (and any LAYOUT_* macro) so the physical matrix order matches the schematic and the logical layout matches what you designed. Use a KLE→QMK workflow you prefer (manual layout macro, or a generator), then test every position in the QMK Configurator or with qmk console / a simple keymap.

5. Build, enter bootloader, flash UF2

Follow your README’s Bootloader and flashing section:

BOOT + RESET → UF2 volume.
Produce a .uf2 with qmk compile / qmk flash and copy or flash as in Flashing firmware.
6. Update the README after the keyboard exists
Replace the placeholders with real targets, for example:

qmk compile -kb yourname/gaming_keypad -km default
qmk flash -kb yourname/gaming_keypad -km default
You can also trim duplication: you now have both a Keyboard Layout subsection (with image + layout.json) and a short Layout section at the bottom—merging those into one subsection will read cleaner.

7. Repo hygiene (optional but useful)

Commit layout.json, keyboard-layout.png, and the schematic images if they aren’t all tracked yet.
Add a LICENSE if you want others to reuse hardware/firmware notes.
Keep submodules (qmk_firmware, qmk_cli, etc.) updated deliberately; document branch/pin if contributors must match a specific QMK revision.
Short version: the hardware and layout artifacts in the root are in good shape; the next milestone is implementing and merging a QMK keyboard + default keymap under qmk_firmware/keyboards/, then flashing a UF2 and updating the README with real qmk commands.

Checklist derived from the project README and root assets (`layout.json`, `keyboard-layout.png`, schematics). Hardware docs are in place; the open work is **QMK firmware integration** and polish.

## Environment

- [ ] Install QMK build prerequisites (toolchain, Python) per [QMK: Getting started](https://docs.qmk.fm/#/newbs_getting_started).
- [ ] Confirm you can build an existing RP2040 keyboard from [`qmk_firmware/`](qmk_firmware/) (sanity check before a custom target).
- [ ] Optional: wire up [`qmk_cli/`](qmk_cli/) so `qmk` commands use this tree’s firmware path.

## Keyboard definition (`qmk_firmware/keyboards/…`)

- [ ] Create a new keyboard directory (e.g. `vendor/gaming_keypad/`).
- [ ] Configure MCU for **Seeed XIAO RP2040** (bootloader `rp2040`, correct board/platform for your QMK version).
- [ ] Set matrix to **COL2ROW** (matches README and schematic).
- [ ] Assign **row/column pins** from the README pin mapping table (`MATRIX_ROW_PINS` / `MATRIX_COL_PINS` or `keyboard.json` equivalents).
- [ ] Define matrix size **5×5** with **21 keys** in the layout macro (empty positions where the PCB has no switch).

## Keymap

- [ ] Translate [`layout.json`](layout.json) / [`keyboard-layout.png`](keyboard-layout.png) into `keymaps/default/keymap.c` (and any `LAYOUT_*` macro).
- [ ] Verify every key position matches the physical matrix (no row/col swaps).
- [ ] Smoke-test: layer 0, then add layers or combos if needed.

## Build and flash

- [ ] `qmk compile -kb <vendor>/<keyboard> -km default` (replace with real paths once added).
- [ ] Enter bootloader: hold **BOOT**, tap **RESET**, release **BOOT** (UF2 volume).
- [ ] Flash `.uf2` via QMK Toolbox or drag-and-drop; see [Flashing firmware](https://docs.qmk.fm/#/newbs_flashing).

## Documentation

- [ ] Update [README.md](README.md) with real `qmk compile` / `qmk flash` lines (remove placeholders).
- [ ] Merge duplicate “Layout” sections in the README if you still have two overlapping blocks.
- [ ] Optional: add a **LICENSE** if you want clear reuse terms for hardware/firmware notes.

## Repo hygiene

- [ ] Ensure `layout.json`, `keyboard-layout.png`, `mcu.png`, `schematics.png` are committed if they should track with the project.
- [ ] Note pinned QMK / submodule revisions if contributors must match a specific `qmk_firmware` commit.
