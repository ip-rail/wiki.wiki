#H-Brücken-Modul PHB01

![test](https://github.com/ip-rail/wiki/blob/master/images/wlc-modules/phb01-sml.jpg)

Das H-Brücken-Modul von [Display3000](http://www.shop.display3000.com/) ist für die Steuerung der Lok-Motoren zuständig. Das Modul existiert in 2 Varianten mit unterschiedlichen Eigenschaften

| Name    | Versorgungsspannung max | Dauerstrom max | Anlaufstrom max
| --------| ------------- | --------- | --------- |
| PHB01a  | 30V           | 15A (21A) | 170A      |
| PHB01b  | 40V           | 12A (18A) | 140A      |

Das PHB01 ist mit diskreten MOSFETs und dem Controller-Chip [Allegro A3941](http://www.allegromicro.com/en/Products/Motor-Driver-And-Interface-ICs/Brush-DC-Motor-Drivers/A3941.aspx) aufgebaut. Die Unterscheidung ist nur anhand der Bezeichnung auf den 4 MOSFET-Chips möglich (siehe [Handbuch](http://www.shop.display3000.com/media/docs/manual-phb01-02_v2.01.pdf)).


## Externe Infos
* [Display 3000 Produktseite PHB01a](http://www.shop.display3000.com/elektronikmodule/h-bruecken-_-treiber/h-bruecke-30v-21a_motorsteuerung.html)
* [Display 3000 Produktseite PHB01b](http://www.shop.display3000.com/elektronikmodule/h-bruecken-_-treiber/h-bruecke-40v-18a_motorsteuerung.html)
* [Modul Handbuch](http://www.shop.display3000.com/media/docs/manual-phb01-02_v2.01.pdf)
* [Allegro A3941 Datenblatt](http://www.allegromicro.com/~/media/Files/Datasheets/A3941-Datasheet.ashx)

## Anschluss
* [PHB01 Verbindungen](PHB01-Verbindungen)



## Ansteuerung
Die H-Brücke wird im Wesentlichen über die beiden Signale **Phase** und **PWM** gesteuert. Mit Phase wird die Richtung festgelegt (0 oder 1 - vor oder zurück). Das PWM-Signal sind Pulse, über die man die Geschwindigkeit festlegt. Zur Erklärung PWM siehe ([Wikipedia: Pulsweitenmodulation](https://de.wikipedia.org/wiki/Pulsweitenmodulation)) oder das Modul-Handbuch.

### Reset
Reset muss für den Betreib auf HIGH (5V) gesetzt werden.Das Modul braucht dann ca. 3ms, bis es bereit ist.
Wird die Reset-Leitung dauerhaft auf LOW (GND) gelegt, geht das Modul in den Sleep-Modus. Mit einem LOW-Impuls (zwischen 0,1µs und 3,5µs) wird das Modul im Fehlerfall zurückgesetzt, wenn es zB. die Motoren wegen eines erkannten Kurzschlusses abgeschalten hat.

### Fehler Rückmeldung
Über die beiden Ausgänge Error1 und Error2 kann man einen Fehlerzustand der H-Brücke erkennen

| Error1 | Error2 | Zustand |
|--------|--------|---------|
|   0    |   0    | OK, kein Fehler |
|   0    |   1    | Kurzschluß |
|   1    |   0    | Übertemperatur am Steuerchip |
|   1    |   1    | Versorgungsspannung zu gering |

