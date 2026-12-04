# zmk-lilly

ZMK config for three wireless Lily58 split keyboards (ProMicro nRF52840 / nice!nano clones),
tuned for macOS with a switchable Windows mode.

![Keymap](docs/keymap.svg)

## Keyboards and firmware

The BLE name comes from the left (central) half, so each keyboard has its own left build.
Right halves are shared per hardware variant.

| Keyboard  | Encoder        | Left half                    | Right half                     |
|-----------|----------------|------------------------------|--------------------------------|
| Lily-Enc  | right half     | `lily58_left_Lily-Enc.uf2`   | `lily58_right.uf2`             |
| Lily-Slim | none           | `lily58_left_Lily-Slim.uf2`  | `lily58_right_no_encoders.uf2` |
| Lily-Fat  | none           | `lily58_left_Lily-Fat.uf2`   | `lily58_right_no_encoders.uf2` |

`lily58_left_usb_logging.uf2` is a temporary debug build (USB serial log).

### Build and flash

1. Push to `master`: GitHub Actions builds everything listed in `build.yaml`.
2. Download the `firmware` artifact: `gh run download <run-id>`.
3. Double-tap reset on a half, copy its `.uf2` to the `NICENANO` drive.

After renaming or reflashing the left half: forget the old device on the Mac,
press **Cfg → BT_CLR** on the keyboard and pair again.

## Layers

| #  | Layer  | How to reach                                         |
|----|--------|------------------------------------------------------|
| 0  | Base   | default                                              |
| 1  | Win    | **Cfg → Win** toggles it; stays on until toggled off |
| 2  | LO     | hold `LO` (left thumb)                               |
| 3  | HI     | hold `HI` (right thumb)                              |
| 4  | Cfg    | `LO` + right outer key of row 2 (`=` on Base)        |
| 5  | WinLO  | automatic: Win + LO                                  |
| 6  | WinHI  | automatic: Win + HI                                  |

From LO/HI you can also jump (non-locking `&go`) to the other layer or back to Base;
Cfg stays on until you press `Base` on a thumb key. Jumps never turn Windows mode off.

**Do not reorder layers** (in the keymap or in ZMK Studio): conditional layers and
`CONFIG_LILLY_STATUS_SCREEN_WIN_LAYER=1` rely on these indices.

### Cfg layer

- Bluetooth profiles 0–4, `BT_CLR` (current), `BT_CLR_ALL`
- `Win` — Windows mode toggle
- `Studio unlock` — for ZMK Studio
- external power on / off / toggle

### Handy bits

- **Ctrl + Space** sends the native Apple Fn/Globe key (input source switch).
- **Both space keys** together: soft-off. Any key wakes the keyboard.
- Tap-dances: `[`/`]`, `` ` ``/`~`, `/`/`Cmd+/` (comment line), right Space/Enter.
- LO has macOS window management (Ctrl+Alt+…), media keys and mouse keys;
  WinLO swaps them for Windows snapping.

## ZMK Studio

Left halves are built with ZMK Studio over USB.

1. Connect the left half by cable, open https://zmk.studio in Chrome.
2. On the keyboard: **Cfg → Studio unlock**.

Studio changes are stored on the keyboard and override `config/lily58.keymap`;
use *Restore Stock Settings* in Studio to go back to the file.

## Customizations

- **Native Apple Fn** — the build uses a ZMK fork (`config/west.yml`) with
  `patches/zmk-apple-fn.patch`. macOS only honours the Fn bit for an Apple VID/PID,
  so the keyboard presents itself as an Apple Keyboard (`config/lily58.conf`).
- **OLED status screen** — `src/display/lilly_status_screen.c`, a Zephyr module
  (`zephyr/module.yml`, `Kconfig`). The left screen shows connection + profile,
  Caps Lock, battery of both halves, a key log, the layer and the Windows mark;
  the right one shows a static picture.
  Graphics live in `tools/oled/`:
  - `python3 tools/oled/gen_header.py` regenerates `src/display/lilly_gfx.h`
    from `font.py` / `art.py`;
  - `python3 tools/oled/preview.py OUT_DIR` renders PNG mock-ups of the layout.
- **Encoders** — the stock shield defines only the left encoder; `config/lily58_*.overlay`
  adds the right one and disables the left (not fitted). `snippets/no-encoders`
  builds the variant without encoders.
- **Power** — idle after 60 s, soft-off, the right half's battery is reported to the host.

## Keymap image

`docs/keymap.svg` is generated with [keymap-drawer](https://github.com/caksoylar/keymap-drawer)
and is not updated automatically. After changing the keymap:

```sh
pip install keymap-drawer
keymap -c docs/keymap-drawer.yaml parse -z config/lily58.keymap -l Base Win LO HI Cfg WinLO WinHI \
  | keymap -c docs/keymap-drawer.yaml draw - > docs/keymap.svg
```
