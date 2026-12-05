# Mosscode-Tastatur Polnisch (Polski (QWERTY))

[English](README.md) · **Deutsch**

> [!WARNING]
> **Noch nie auf echter Hardware getestet.** Mosscode lief bisher nur im Simulator auf dem PC und in Host-Tests. Die Treiber für das M5Stack PaperMono (E-Paper, Touch, LoRa, NFC, Energie) liefen noch auf keinem echten Gerät; die Inbetriebnahme beginnt Mitte Dezember 2026. Flashen kann fehlschlagen oder das Gerät in einen Zustand bringen, der eine Wiederherstellung braucht. Nutzung auf eigene Gefahr.

Tastaturlayout für die Bildschirmtastatur von [Mosscode](https://github.com/mosscode-os/mosscode), ab Gate-ABI 0.15 (OS 0.28.0). Nach der Installation aus dem Store steht „Polski (QWERTY)“ in den Einstellungen unter „Tastatur“; Antippen schaltet es an. Mit mehreren aktiven Layouts wechselt die Tastaturtaste unten links zwischen ihnen. Wählt man die passende Sprache, schaltet das OS das Layout selbst ein.

Die Taste neben „1#“ öffnet eine eigene Ebene für ą, ć, ę, ł, ń, ó, ś, ź, ż (auch groß).

|  |  |  |
| --- | --- | --- |
| <img src="docs/images/settings-pl.png" width="200" alt="Einstellungen mit Polski (QWERTY)"> | <img src="docs/images/keyboard-pl.png" width="200" alt="Polnisches Layout, eigene Ebene"> | <img src="docs/images/note-pl.png" width="200" alt="Notiz mit ł"> |
| Einstellungen mit „Polski (QWERTY)“ | Eigene Ebene mit ą ę ł … | Notiz mit ł |

Screenshots aus dem Simulator: das erste Bild mit polnischer Oberfläche, die anderen mit deutscher Oberfläche und polnischem Layout.

Das Layout soll noch von Muttersprachlern gegengelesen werden. Korrekturen sind als Pull Request willkommen.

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
