# Downloads
* Aktuelle Firmware: https://github.com/muccc/WomoLIN-Sw-MainUnit/blob/develop/Firmware/mainunit.hex
* ordner mit Python Testskripten: https://github.com/muccc/WomoLIN-Sw-MainUnit/tree/develop/Python

# Anmerkung:
Bisher werden folgende Signale unterstützt:
* GetSignals
* BiRelays
* ExtRelays
* Bme860

# Funktion der roten Control LED
LED ON, wenn das Byte '^' empfangen wird. 
LED OFF, wenn das Byte '$' empfangen wird.
D.h. beim Empfang eines gültigen Signales z.B. ^GetSignals;GET$ blinkt die LED kurz auf.

# Beschreibung der Signale

## GetSignals
Über das Signal GetSignals können die implementierten Signale abgefragt werden.

### Abfrage der Signalanzahl

* Vom PC senden: ^GetSignals;GET$
* Controlboard sendet: ^GetSignals;33$

### Abfrage eines Signales z.B. Signal 1
* Vom PC senden: ^GetSignals;GET,1$
* Controlboard sendet: ^GetSignals;GetBirelayK1$

### Python Testskript
https://github.com/muccc/WomoLIN-Sw-MainUnit/blob/develop/Python/GetSignals.py

## Bi Relays


## Externe Relays

## Sensordaten BME860

