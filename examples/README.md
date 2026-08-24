# Beispiele

Diese Dateien sind Vorlagen, keine funktionierenden Configs — die Chip-IDs
gehören zu fremden Boards und müssen durch deine eigenen ersetzt werden.

| Datei | Zweck |
|---|---|
| `octopus.devices` | Mainboard mit genau einem Gerät |
| `nhk36.devices` | Mehrere baugleiche Toolhead-Boards unter einer Config |

Kopiere sie nach `~/printer_data/klipper_boards/` und trage die Pfade aus
`./klipper-build.sh usb` ein.

Die zugehörigen `.config`-Dateien werden **nicht** mitgeliefert: sie entstehen
bei dir mit `./klipper-build.sh new <board>` und hängen an deiner Klipper-
Version und deiner Verdrahtung.
