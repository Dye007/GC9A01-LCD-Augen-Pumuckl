# GC9A01-LCD-Augen-Pumuckl
GC9A01-LCD-Augen Pumuckl


## Anleitung

Für einen klassischen ESP32 und zwei runde GC9A01-SPI-Displays (1,28 Zoll, 240 × 240 Pixel).

[PDF-Anleitung mit Anschlussfotos öffnen](ESP32-GC9A01-Anleitungv1.pdf) · [Firmware-ZIP herunterladen](ESP32-GC9A01-Augen-Weitergabe.zip?raw=true)

### Beide Displays parallel anschließen

Zieh vor dem Verkabeln das USB-Kabel ab. Verbinde jeden ESP32-Pin aus der Tabelle mit dem entsprechenden Pin **an beiden Displays**.

| An beiden GC9A01 | Am ESP32 | Kabelfarbe in der Anleitung |
| --- | --- | --- |
| VCC | 3V3 | Orange |
| GND | GND | Gelb |
| SCL | D18 | Grün |
| SDA | D23 | Blau |
| DC | D27 | Lila |

**CS und RST** bleiben bei den gezeigten Displaymodulen frei, da diese Pull-Widerstände haben. Die Firmware spricht beide Displays gleichzeitig an. Bei anderen Modulvarianten den Aufdruck und die Dokumentation prüfen.

### Firmware unter Windows aufspielen

1. Entpacke die Firmware-ZIP vollständig und lass alle Dateien im selben Ordner.
2. Falls esptool fehlt, installiere Python und führe im Terminal den folgenden Befehl aus.

   ~~~powershell
   python -m pip install esptool
   ~~~

3. Schließe den ESP32 mit einem **USB-Datenkabel** an. Sobald Windows ihn als COM-Port erkennt, starte **Flashen.cmd** im entpackten Ordner.
4. Wird genau ein USB-Seriell-Gerät erkannt, bestätige den vorgeschlagenen Port mit Enter. Bei mehreren Geräten gib den passenden COM-Port aus der Liste ein.
5. Bestätige mit **j**. Beim Flashen wird die vorhandene Firmware ersetzt.

Danach zeigen die Displays bewegte schwarze Pupillen auf hellem Grund mit schwarzem Außenrand. Die Augen blinzeln nicht.

### Wenn etwas nicht klappt

| Problem | Was du prüfen kannst |
| --- | --- |
| Kein COM-Port | Prüfe das USB-Datenkabel und den Windows-Geräte-Manager. |
| COM-Port belegt | Schließe den seriellen Monitor und andere Programme, die den Port verwenden. |
| Displays bleiben dunkel | Prüfe 3V3, GND, D18, D23 und D27 an beiden Displays. |
