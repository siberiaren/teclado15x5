# Teclado 15x5 (ZMK, nice!nano v2 / ProMicro nRF52840)

Unibody, one controller, 15 columns x 5 rows, `col2row` diodes, battery powered.
Structure copied from the `dongle` repo (same board, same ZMK `v0.2`).

## Build and flash

1. Push this repo to GitHub, open the **Actions** tab, wait for the build.
2. Download the artifact, unzip it.
3. Double-tap RST (or bridge RST and GND twice) so the board shows up as a USB drive.
4. First flash: `settings_reset-nice_nano_v2-zmk.uf2`, then flash `teclado15x5-nice_nano_v2-zmk.uf2`.

## Pins

Rows (inputs): D2, D3, D4, D5, D6 -> R0..R4
Columns (outputs): D7, D8, D9, D10, D16, D14, D15, D18, D19, D20, D21, D0, D1, P1.01, P1.02 -> C0..C14

Edit `boards/shields/teclado15x5/teclado15x5.overlay` if your wiring differs.

## If a key types the wrong thing

Each key sends the keycode of its matrix position, row by row. Test with any online keyboard tester, then
either fix the order of `col-gpios` / `row-gpios` in the overlay (if a whole line is swapped) or move the
binding in `config/teclado15x5.keymap` (if a single key is off).

## Layers

- Layer 0: normal typing.
- Layer 1 (hold FN): F1-F12, Bluetooth profiles 0-4 and clear, bootloader, Page Up/Down on Up/End.
