# Einleitung
Hier erfahrt Ihr, wie Ihr die Firmware selber kompilieren könnt.
Für das Kompilieren benötigt Ihr eine Linux Umgebung (z.B. Ubunutu) mit
einer Docker Installation.

Für das Kompilieren müsst Ihr folgende Dinge tun:
1. dieses Repo (WomoLIN-Sw-MainUnit) clonen und build Verzeichnis anlegen
2. einen Docker Container erzeugen
3. den Container starten
4. die Firmware im Container kompilieren

In dieser Anleitung benennen wir einen Beispiel User "caravan". 

# Clonen des Repository und build Verzeichnis anlegen
Als erstes müsst Ihr dieses Projekt über git clonen. Am Besten macht Ihr das wie folgt:
1. Anlegen eines WomoLIN Ordners in Eurem Homeverzeichnis (hier caravan) anlegen:<br/>
**mkdir /home/caravan/WomoLIN**
2. In diesen Ordner clonen wir jetzt das Repo:<br/>
**git clone https://github.com/muccc/WomoLIN-Sw-MainUnit.git /home/caravan/WomoLIN**<br/>
3. Anlegen eines build Verzeichnisses für unsere Firmware:<br/>
**mkdir /home/caravan/WomoLIN/build_mainunit**

# Docker Container erzeugen
Für das Compilieren brauchen wir nun noch einen Docker Container. 
Voraussetzung ist eine valide Docker Installation auf Eurem Rechner.
1. **cd /home/caravan/WomoLIN/WomoLIN-Sw-MainUnit/Docker**
2. **./build_gcc9.sh**
<br/>
Das Skript erzeugt Euch nun einen Container mit der gcc9 Kompilerumgebungen.

# Starten des Docker Containers
Der Dockercontainer kann nun wie folgt gestartet werden:
1. **cd /home/caravan/WomoLIN/WomoLIN-Sw-MainUnit/Docker**
2. **./start_gcc9.sh**<br/>
<br/>
Wenn alles funktioniert hat, seid Ihr nun im Container. 
Euer Home Verzeichnis vom User caravan befindet sich im Container, und dort im Ordner
"/home/developer"<br/>

# Firmware im Container kompilieren
Denkt daran, dass Ihr jetzt im Docker Container sein müsst!
Nun könnt Ihr die Firmware wie folgt kompilieren:
1. **cd /home/developer/WomoLIN/build_mainunit** (ins Build Verzeichnis wechseln)
2. **rm -fr /home/developer/WomoLIN/build_mainunit/\*** (alles im Buildverzeichnis löschen)
3. **cmake -DCMAKE_TOOLCHAIN_FILE=../WomoLIN-Sw-MainUnit/arm-gcc.cmake -DCMAKE_BUILD_TYPE=Debug ../WomoLIN-Sw-MainUnit** (cmake aufrufen)
4. **make** (compilieren)

Nun befinden sich im build Verzeichnis die Firmwaredateien:<br/>
mainunit.hex und mainunit.bin

