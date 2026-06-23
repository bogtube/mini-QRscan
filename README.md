# mini-QRscan
minimalistischer QR-Scanner der es einem erlaubt mit dem Laptop QR-Codes zu scannen

## Abhängigkeiten
Installiere folgende Pakete über deinen Package Manager:
`zbar` `libnotify` `xclip` `xdg-utils`

## Nutzung mit sxhkd
Füge folgendes in deine `~/.config/sxhkd/sxhkdrc` ein:

```bash
# QR Code scannen
F12
    /pfad/zu/deinem/skript.sh
