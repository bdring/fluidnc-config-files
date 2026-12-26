# Lunyee 4040 Nova: FluidNC auf der Original-Steuerung (LY-4X6.0-V2.1)

[English version](README.md)

Mit diesen zwei Konfigurationen ersetzt du die Original-Firmware der **Lunyee
4040 Nova** durch FluidNC. Die Original-Steuerplatine bleibt in der Maschine,
umverdrahtet wird nichts.

- `4040_Nova_XYZ_Relay.yaml`: Fräsmotor über das Relais auf der Platine
  (normales Fräsen)
- `4040_Nova_XYZ_Laser.yaml`: Lasermodul am Laser-Anschluss der Platine

Getestet an einer Maschine im Dezember 2026, mit FluidNC v4.1.1 und
gSender 1.6.6. Nutzung auf eigene Gefahr. Prüfe jeden Schritt an deiner
eigenen Maschine.

## Warum die Original-Firmware ersetzen

Die Original-Firmware ist ein angepasstes Grbl_ESP32 („1.1f (20231030)“).
An der getesteten Maschine machte sie diese Probleme:

- Sie startet im Zustand „Hold“. gSender sendet dann keine Startbefehle,
  bis man auf Resume klickt.
- Sie sperrt die Maschine nicht bis zum Homing, auch nicht mit `$22=1`.
- Nach einem Reset, einem Stop oder einem Homing wird der gespeicherte
  G54-Nullpunkt nicht angewendet. Die Arbeitsposition steht dann ohne
  Warnung auf 0,0,0, egal wo die Maschine gerade steht.
- Nach einem Endschalter-Alarm und „Unlock“ liefen gepufferte Bewegungen
  weiter. Der Fräser fuhr ins Werkstück.

FluidNC mit diesen Konfigurationen behebt alle vier Punkte: Homing ist
Pflicht, der Nullpunkt bleibt gespeichert, Software-Endlagen sind aktiv,
und Alarme werden sauber behandelt.

## Platine erkennen

- Maschine: Lunyee 4040 Nova. Die getestete hat einen 700-W-Fräsmotor.
- Aufdruck der Steuerplatine: **LY-4X6.0-V2.1**. Prozessor: ESP32
  (ESP32-D0WD-V3), 8 MB Flash. USB-Chip: CH340.
- `$I` meldet mit der Original-Firmware `[VER:1.1f.20231030:]`. Außerdem
  öffnet sie ein WLAN namens `GRBL_ESP`.

**Das ist nicht die Platine der Lunyee 3020** (LY-3axis-5.2, GD32-Prozessor).
Die grblHAL-Versionen für die 3020 passen nicht auf die 4040 Nova.

## Pinbelegung

Die Pins für Endschalter und Sonde stehen in den Startmeldungen der
Original-Firmware. Die Pins für Motoren und Relais wurden aus der
Original-Firmware selbst ausgelesen.

| Funktion | Pin | Hinweis |
|---|---|---|
| X Schritt / Richtung | gpio.33 / gpio.32 | Richtung invertiert (`:low`) |
| Y Schritt / Richtung | gpio.26 / gpio.25 | |
| Z Schritt / Richtung | gpio.14 / gpio.27 | Richtung invertiert (`:low`) |
| (4. Treiber) A Schritt / Richtung | gpio.12 / gpio.15 | hier nicht genutzt |
| Gemeinsame Motor-Freigabe | gpio.13 | HIGH = Motoren aus |
| Endschalter X / Y / Z | gpio.34 / 39 / 36 | aktiv LOW; beide Schalter einer Achse teilen sich einen Eingang |
| Sonde | gpio.35 | aktiv LOW |
| Fräsmotor-Relais | gpio.2 | ein/aus |
| Laser-PWM | gpio.4 | Original: 10 kHz |
| Taster „Macro“ | gpio.22 | aktiv LOW, Pull-up; hier als Pause (Feed Hold) |

Mechanische Werte aus den Original-Einstellungen: 800 Schritte/mm auf allen
Achsen, 4000/4000/800 mm/min, 50 mm/s², Verfahrweg 400 × 400 × 130 mm.
Homing: zuerst Z nach oben, dann X und Y zu ihrem Minimum. Die
Maschinenposition ist dort 0,0,0.

## 1. Original-Firmware sichern (zuerst!)

Der ESP32 auf dieser Platine hat weder Flash-Verschlüsselung noch Secure
Boot. Der gesamte Flash lässt sich daher auslesen. Installiere ein aktuelles
esptool (`pip install esptool`). Das Ubuntu-Paket esptool 4.7 ist defekt,
nimm das nicht.

```
esptool --chip esp32 -p /dev/ttyUSB0 -b 460800 read-flash 0 0x800000 stock_8MB.bin
esptool --chip esp32 -p /dev/ttyUSB0 -b 460800 read-flash 0 0x800000 stock_8MB_2.bin
sha256sum stock_8MB*.bin
```

Lies zweimal und vergleiche. Nur einzelne Bytes im NVS-Bereich (um 0xB000)
dürfen abweichen, weil die Platine dort bei jedem Start schreibt. Bewahre
die Datei gut auf.

## 2. FluidNC flashen

Nimm das FluidNC-Release-Paket (`fluidnc-vX.Y.Z-posix.zip` oder `-win64.zip`)
und starte `install-wifi.sh` bzw. `install-wifi.bat`. Von Hand geht es so:

```
esptool --chip esp32 -p /dev/ttyUSB0 -b 230400 --before default-reset --after hard-reset \
  write-flash -z --flash-mode dio --flash-freq 80m --flash-size detect \
  0x1000 wifi/bootloader.bin 0xe000 common/boot_app0.bin \
  0x10000 wifi/firmware.bin 0x8000 wifi/partitions.bin
```

## 3. Konfiguration hochladen

Lade eine oder beide YAML-Dateien auf die Steuerung. Das geht mit FluidTerm
(Strg-U, XMODEM) oder über die FluidNC-Weboberfläche. Dann eine davon
auswählen:

```
$Config/Filename=4040_Nova_XYZ_Relay.yaml
$Bye
```

Zum Wechsel zwischen Fräse und Laser den Dateinamen ändern und wieder `$Bye`
senden. Praktisch sind dafür zwei gSender-Makros mit genau diesen zwei
Zeilen.

## 4. Prüfen, bevor gefräst wird

1. Die Startmeldungen dürfen kein `ERR` enthalten. Der Status muss `Alarm`
   sein (wartet aufs Homing).
2. Jeden Endschalter und die Sonde drücken und jeweils `?` senden. `Pn:`
   darf X, Y, Z bzw. P nur zeigen, solange der Schalter gedrückt ist.
3. Das erste `$H` mit der Hand am Not-Aus. Z muss nach oben fahren, dann
   X nach links und Y nach vorne. Jede Achse tastet ihren Schalter zweimal an.
4. X und Y um +10 mm fahren, Z um −10 mm. Richtung und Weg prüfen.
5. `M3 S1000` senden: Der Fräsmotor muss anlaufen (das Relais klickt).
   `M5` schaltet ihn aus.

## Hinweise

- **WLAN:** Die `esp32-wifi`-Version startet ein offenes WLAN. Abschalten
  mit `$WiFi/Mode=Off`. Für das Heimnetz: `$Sta/SSID=…`, `$Sta/Password=…`,
  `$Hostname=…` und `$WiFi/Mode=STA`. FluidNC hat keine Anmeldung, also die
  Maschine nicht in fremde oder offene Netze hängen.
- **Neustart über USB:** Das Öffnen des USB-Ports startet den ESP32 neu,
  danach muss die Maschine wieder homen. Eine Telnet-Verbindung (Port 23)
  löst keinen Neustart aus.
- **gSender:** Mit Firmware-Typ „Grbl“ verbinden. gSender listet nur
  `ttyUSBx`. Trägst du als gespeicherten Port einen festen udev-Namen ein
  (z. B. `/dev/cnc4040`) und schaltest „Reconnect automatically“ ein,
  verbindet er sich beim Start mit diesem Pfad.
- **Sonde:** Die Polarität wurde durch Antippen geprüft. Prüfe deine, bevor
  du das erste Mal antastest.

## Zurück zur Original-Firmware

```
esptool --chip esp32 -p /dev/ttyUSB0 -b 460800 write-flash 0 stock_8MB.bin
```

## Danksagung

- [dragonudr750](https://github.com/dragonudr750/Lunyee-4040-Nova-Advanced-CNC-Control)
  hat als Erster berichtet, dass auf dieser Platine FluidNC läuft.
- Pinbelegung und Konfigurationen hier sind unabhängig davon erarbeitet.
