## Első lépés: Rasbian frissítése a legújabb verzióra

Nyissa meg a terminált és frissítse a raspberry pi csomaglistáját:

`sudo apt-get update && sudo apt-get upgrade && sudo rpi-update`

## Második lépés: A swap méret növelése

A swap egy fájl a lemezen, amely "túlcsordulási" RAM-területként szolgál. Alapértelmezés szerint a raspberry pi swap mérete 100 MB, ami túlságosan kicsi, ami miatt az OpenCV telepítésekor a folyamat feleslegesen omlik össze. Ezt elkerülendő, növelnünk kell a swap méretet.

A swap méret növeléséhez nyissa meg a hozzá tartozó fájlt:
`sudo nano /etc/dphys-swapfile`

és szerkessze a `CONF_SWAPSIZE` változót:
`#CONF_SWAPSIZE=100`
 `CONF_SWAPSIZE=2048`

