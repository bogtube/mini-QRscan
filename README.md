# mini-QRscan
Minimalistischer QR-Scanner: Ein Tastendruck startet die Laptop-Kamera, erkennt den QR-Code und öffnet einen Link direkt im Browser. Normaler Text landet in der Zwischenablage.

![Links der QR-Code, rechts die Meldungen: Suche läuft, dann wird der Link geöffnet](docs/scan.png)

*Links der Code, rechts die echten Desktop-Meldungen des Skripts. Für das Bild kam der Code aus einer Datei statt aus der Kamera.*

## Abhängigkeiten
Installiere folgende Pakete über deinen Package Manager:
`zbar` `libnotify` `xclip` `xdg-utils`

## Nutzung mit sxhkd
Füge folgendes in deine `~/.config/sxhkd/sxhkdrc` ein:

```bash
# QR Code scannen
F12
    /pfad/zu/deinem/skript.sh
```

## So funktioniert es

1. Das Skript `scan_qr` sucht die erste Kamera (`/dev/video*`).
2. `zbarcam` liest höchstens 15 Sekunden lang, bis ein Code erkannt wird.
3. Ist es ein Link, öffnet ihn `xdg-open`, sonst kopiert `xclip` den Text in die Zwischenablage.
4. Den Status zeigt `notify-send` als Desktop-Benachrichtigung an.

