# Mosscode-Tastatur Polnisch (Polski (QWERTY))

Tastaturlayout für die Bildschirmtastatur von [Mosscode](https://github.com/mosscode-os/mosscode), ab Gate-ABI 0.15 (OS 0.28.0). Nach der Installation aus dem Store steht „Polski (QWERTY)“ in den Einstellungen unter „Tastatur“; Antippen schaltet es an. Mit mehreren aktiven Layouts wechselt die Tastaturtaste unten links zwischen ihnen. Wählt man die passende Sprache, schaltet das OS das Layout selbst ein.

Die Taste neben „1#“ öffnet eine eigene Ebene für ą, ć, ę, ł, ń, ó, ś, ź, ż (auch groß).

## Inhalt

| Datei | Inhalt |
| --- | --- |
| `app.json` | Paket der Art `keyboard`, Layout `pl` |
| `assets/layout.txt` | die Tasten je Ebene (Format: `mosscode/components/mc_kbd/include/mc_kbd.h`) |
| `assets/font-*.bin` | Zusatzschriften (IBM Plex, LVGL-Binärformat) für ą, ć, ę, ł, ń, ś, ź, ż |

## Bauen

```sh
./build.sh            # build/org.mosscode.kbd-pl-<version>.spore
./build.sh --fonts    # vorher die Schriften neu erzeugen
```

Braucht das SDK und das `spore`-Werkzeug des OS wie die Apps (`spore pack` prüft `layout.txt`); `--fonts` braucht das OS-Repo daneben und `npx` für `lv_font_conv`.

## Lizenz

MIT, siehe `LICENSE`. Die Schriften stammen aus IBM Plex (SIL Open Font License 1.1, Text in `assets/LICENSE-IBMPlex.txt`).
