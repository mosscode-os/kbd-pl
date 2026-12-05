# Mosscode keyboard Polish (Polski (QWERTY))

**English** · [Deutsch](README.de.md)

> [!WARNING]
> **Never tested on real hardware.** Mosscode has so far only run in the desktop simulator and in host tests. The drivers for the M5Stack PaperMono (e-paper, touch, LoRa, NFC, power) have not run on a real device yet; hardware bring-up starts in mid-December 2026. Flashing may fail or leave the device in a state that needs recovery. Use at your own risk.

Keyboard layout for the on-screen keyboard of [Mosscode](https://github.com/mosscode-os/mosscode), from Gate ABI 0.15 (OS 0.28.0). After installing from the store, "Polski (QWERTY)" appears in the settings under "Keyboard"; tapping it switches it on. With several active layouts, the keyboard key at the bottom left cycles through them. If you pick the matching language, the OS switches the layout on by itself.

The key next to "1#" opens a separate layer for ą, ć, ę, ł, ń, ó, ś, ź, ż (also upper case).

|  |  |  |
| --- | --- | --- |
| <img src="docs/images/settings-pl.png" width="200" alt="Settings with Polski (QWERTY)"> | <img src="docs/images/keyboard-pl.png" width="200" alt="Polish layout, separate layer"> | <img src="docs/images/note-pl.png" width="200" alt="Note with ł"> |
| Settings with "Polski (QWERTY)" | Separate layer with ą ę ł … | Note with ł |

Screenshots from the simulator: the first with the Polish UI, the others with the German UI and the Polish layout.

The layout still needs to be proofread by native speakers. Corrections are welcome as pull requests.

## Contents

| File | Contents |
| --- | --- |
| `app.json` | package of kind `keyboard`, layout `pl` |
| `assets/layout.txt` | the keys per layer (format: `mosscode/components/mc_kbd/include/mc_kbd.h`) |
| `assets/font-*.bin` | extra fonts (IBM Plex, LVGL binary format) for ą, ć, ę, ł, ń, ś, ź, ż |

## Building

```sh
./build.sh            # build/org.mosscode.kbd-pl-<version>.spore
./build.sh --fonts    # regenerate the fonts first
```

Needs the SDK and the OS `spore` tool, like the apps (`spore pack` checks `layout.txt`); `--fonts` needs the OS repo next to it and `npx` for `lv_font_conv`.

## License

MIT, see `LICENSE`. The fonts come from IBM Plex (SIL Open Font License 1.1, text in `assets/LICENSE-IBMPlex.txt`).
