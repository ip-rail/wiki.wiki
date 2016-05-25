# Funktionen atmega-loco-firmware-lokbasis mit UC02


Stand: atmega-loco-firmware-lokbasis Version 5

Hardware: [Mikrocontrollermodul UC02 mit ATMega2561](UC02)    
Software: [atmega-loco-firmware-lokbasis](../../atmega-loco-firmware-lokbasis)    
Vorbelegung der Hardware-Pins: [UC02 Belegung lokbasis](UC02-Belegung-lokbasis)    

## Allgemeines
Die Software atmega-loco-firmware-lokbasis läuft derzeit nur mit dem Mikrocontrollermodul UC02 und benötigt, um sinnvoll eingesetzt zu werden, noch ein WLAN-Modul (Wiznet, Raspberry Pi, ESP8266) und ein H-Brückenmodul zur Ansteuerung der Lok-Motoren. 

## Steuerung
Die lokbasis-Software wird über das [Protokoll WBcontrol](Protokoll-WBcontrol#befehle-zur-steuerung) gesteuert, das von der gleichnamigen Android-Steuerungssoftware gesprochen wird. 

Steuerungsbefehle wie "Geschwindigkeit setzen", Stop oder Richtungswechsel werden so umgesetzt, dass sich die Geschwindigkeit nie abrupt ändert. Auch bei einem Richtungswechsel wird zuerst abgebremst, dann die Richtung gewechselt und wieder auf die ursprüngliche Geschwindigkeit beschleunigt. Es sollten also, egal welche (eventuell falschen) Steuerungsbefehle man sendet, keine Beschädigungen an der Hardware auftreten.

>Will man eine eigene Steuerungs-Software vewenden, sollte man nur beachten, die Lok nicht mit zu vielen Steueuerungsbefehlen zu "überfluten"! Es ergibt keinen Sinn, die Lok mit hunderten oder gar tausenden Geschwindigkeitsänderungen pro Sekunde zu beschäftigen. Das würde sie nur überfordern. Im WBcontrol-Steuerungsprogramm zB. wird maximal 8x pro Sekunde ein neuer Geschwindigkeitswert übertragen.



## Motor

In der Standard-Konfiguration werden nur Steuersignale für 1 H-Brücke ausgegeben. Die Pins für die 2. H-Brücke ("Motor2") sind in der Belegungstabelle reserviert und können per Motor-Konfiguration aktiviert werden.

### Motor-Konfiguration
Die Motor-Konfiguration wird am Mikrocontroller gespeichert und kann per Befehl [] jederzeit geändert werden. 

Tabelle für das Motor-Konfigurationsbyte:

| Bit | Funktion                           |
|-----|------------------------------------| 
| 0   | 2. H-Brücke verwenden              |
| 1   | Ansteuerungsmodus Bit1             |
| 2   | Ansteuerungsmodus Bit2             |
| 3   | Fehlereingänge H-Brücke 1 abfragen |
| 4   | Fehlereingänge H-Brücke 2 abfragen |
| 5   | (Motor-Regelung) noch nicht aktiv  |
| 6   |                                    |
| 7   |                                    |

Für die einzelnen Bits gilt: die Funktio ist aktiv, wenn das Bit gesetzt (=1) ist.

#### 2. H-Brücke verwenden
Ist dieses Bit auf 1 gesetzt, so werden die Ein- und Ausgänge und das PWM-Signal für die 2. H-Brücke aktiviert. Derzeit werden die beiden H-Brücken immer gleich angesteuert.

#### Ansteuerungsmodus
besteht aus 2 Bit (ergibt Werte 0 - 3) und ist für unterschiedliche Ansteuerungsarten der H-Brücken reserviert. Derzeit muss Wert 0 (Ansteuerung für PHB01) eingestellt sein.

#### Fehlereingänge H-Brücke
Über diese beiden Bits kann die Überprüfung der Fehlerzustände der H-Brücken aktiviert (Bit = 1)  bzw. verhindert (Bit = 0) werden. Im Normalfall sollten die Fehlereingänge aller verwendeten H-Brücken geprüft werden.

#### Motor-Regelung
_Eine Motor-Regelung ist im aktuellen Softwarestand noch nicht enthalten_. Mit diesem Bit könnte sie ein- und ausgeschalten werden.

Für den Betrieb mit einer H-Brücke ergibt sich ein Motor-Konfigurationsbyte mit dem Wert 8. Das ist der Standardwert, mit dem die Software ausgeliefert wird. Für den Betrieb mit 2 H-Brücken ist der Wert 25.

Für die PWM können folgende Frequenzen gewählt werden:

#### Frequenztabelle (Phase correct PWM):

| Modus-Nummer | Hz | Auflösung |
|---|--------:|------:|
| 1 |   122Hz | 10bit |
| 2 |   245Hz |  9bit |
| 3 |   490Hz |  8bit |
| 4 |   977Hz | 10bit |
| 5 |  1957Hz |  9bit |
| 6 |  3921Hz |  8bit |
| 7 |  7820Hz | 10bit |
| 8 | 15656Hz |  9bit |
| 9 | 31372Hz |  8bit |

Auflösung = 2ⁿ Geschwindigkeitsstufen (10bit -> 1024, 9bit -> 512, 8bit -> 256).    
Als Standardwert wird Mode 8: 15656Hz verwendet. Die anderen Modi können per Softwarebefehl gewählt werden. [siehe: Befehle]     
Es werden generell zur Steuerung 1024 Geschwindigkeitsstufen verwendet. Für die Modi mit 8 oder 8bit wird der Wert in der Lok umgerechnet.

Hallsensoren-Eingänge für die Motoren zur Umdrehungsmessung sind reserviert, _die Funktion ist aber in der Software noch nicht implementiert_.

### Fehlerrückmeldung
Der Fehlerstatus der H-Brückenmodule PHB01 (1 oder 2 Stück, je nach Konfiguration) wird ausgewertet und in einem Fehlerstatus-Byte zusammengefasst an das Steuerungsprogramm gemeldet (sofern ein Fehler vorliegt, also das Byte ungleich ist). 

#### Fehlerstatusbyte
| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|-----|---|---|---|---|---|---|---|---|
| Bedeutung für H-Brücke 1 |   |   |   |   |   |   | Fehlerbit2 | Fehlerbit1 |
| Bedeutung für H-Brücke 2 |   |   |   |   | Fehlerbit2 | Fehlerbit1 |   |   |


#### Bedeutung der Statuscodes einer H-Brücke:
| Code | Fehlerbit2 | Fehlerbit1 | Bedeutung |
|:----:|:----------:|:----------:|-----------|
| 0    | 0          |     0      | OK (wird nicht gemeldet) |
| 1    | 0          |     1      | Übertemperatur am Steuerchip |
| 2    | 1          |     0      | Kurzschluß |
| 3    | 1          |     1      | Versorgungsspannung zu gering |


### Hallsensor Auswertung Motorumdrehungen
_Die Fuktion ist im aktuellen Softwarestand noch nicht aktiv._


## Serielle Schittstellen
UART_BAUDRATE_WLAN 38400 (8N1) derzeit fix eingestellt

### UART0
Bootloader-Funktion zum Update der Firmware.

Bei Verwendung eines Raspberry Pi als WLAN-Modul sollte es an den Bootloader-UART angeschlossen werden,
denn dann kann vom Raspi aus gleich die Bootloader-Funktion zum Flashen verwendet werden. Dafür wird aber ein angepasster Firmware-Stand benötigt.


### UART1
An dieser Schnittestelle wird das WLAN-Modul angeschlossen, das die Kommandos vom und zum WLAN weiterleitet.


## I2C 
Der ATMega2561 ist als I2C-Master konfiguriert. Derzeit wird nur der [LED-Controller](PLED01) an I2C-Adresse e(hex) angesprochen. Grundsätzlich kann man aber noch unzählige weiter I2C-Slave-Chips an den Bus anbinden (über 100 Adressen sind frei). Das können Sensoren oder auch Slave-Mikrocontroller sein, die Spezial-Aufgaben übernehmen. 

generischer Befehl? [noch nicht eingebaut]

SCL_CLOCK = 50kHz [-> umstellen auf 100kHz?]


## ADC
Es stehen 8 Eingänge (ADC0 - ADC7) zur Spannungsmessung zur Verfügung, die per Softwarebefehl aktiviert werden können. Die gemessenen Werte werden sekündlich an das Steuerungsgerät übertragen. Derzeit ist nur ADC0 zur Messung der Schienenspannung (fix) aktiv [Spannungsteiler!] Die Konfiguration ist im aktuellen Software-Stand noch nicht enthalten.
Mögliche Anwendungsfälle sind zB. [Strom Sensoren](Strom-Sensoren), die die Stromaufnahme der Antriebseinheiten oder der gesamten Lok messen. Es kann sein, dass einige diser Eingänge zukünftig für Firmware-interne Funktionen verwendet werden. Dann werden sie zur Konfiguration aber auch nicht angeboten. Das ist dann für den Benutzer ersichtlich.


## GPIOs
Freie Pins sind per Softwarebefehl als Schalter (ein/aus) konfigurierbar. Bereits verwendete Pins werden zur Konfiguration nicht angeboten. _Die Fuktion ist im aktuellen Softwarestand noch nicht aktiv._ Ausnahme: Das Schalten der Pins auf Port C funktioniert bereits (egal ob mit ULN2803 oder ohne).

## ULN2803
Die Pins von Port C sind bereits zum Schalten vorkonfiguriert (siehe: Schaltbefehl) und für den Anschluß des ULN2803 Adapterboards vorgesehen. Der ULN2803 bietet folgende Vorteile: er vestärkt die Mikrocontroller-Ausgänge, die selbst nur sehr geringe Ströme liefern können (ca. 10mA, das reicht gerade für eine kleine LED) auf max. 500mA Dauerstrom pro Kanal (Details im [Modul Handbuch](http://www.shop.display3000.com/media/docs/p017b-manual--v1.0-de.pdf) beachten!), dazu können beliebige Spannungen bis 50V geschalten werden und induktive Lasten wie zB. Relais-Spulen sind auch kein Problem.

Selbstverständlich kann jeder beliebige GPIO auch mit einem LogicLevel-MosFET hochgerüstet werden, aber der ULN2803 als nackter Chip im DIL-Gehäuse (= mit echten Beinchen) (in Kombination mit einer kleinen Lochraster-Platine) ist günstig(!), robust und einfach einsetzbar. 


## Servo
Freie Pins können auch zur Generierung eines Servo-Signals konfiguriert werden. _Die Fuktion ist im aktuellen Softwarestand noch nicht aktiv_. Es sind maximal 6 Servo-Pins vorgesehen (mehr wären möglich, falls der Bedarf besteht). Für die Servo-Funktion gibt es 2 Betriebsarten:
* Mode 0: für jedes Servosignal wird ein eigener GPIO-Pin verwendet (_wird als ersts realisiert_)
* Mode 1: alle Signale werden an einem einzigen GPIO-Pin ausgeben, an dem ein Kreiszähler-IC hängt (_kommt bei Bedarf später_)


## LED-Controller
Der LED-Controller PCA9622 wird über I2C angeschlossen. Im aktuellen Softwarestand ist nur ein Exemplar mit der I2C-Adresse e(hex) ansprechbar.


## Automatischer Stop bei Verbindungsverlust
Die Lok-Software ist standardmäßig so eingestellt, dass sie automatisch stoppt, nachdem sie 3 Sekunden lang keine Befehle von der Gegenstelle (Android-Steuerungsgerät) erhalten hat. Dieses Verhalten kann konfiguriert werden: der Wert für die abzuwartenden Sekunden kann eingestellt werden. 
0 Sekunden bedeutet: es findet keine Überprüfung statt und die Lok fährt ewig weiter. 
Das Steuerungsgerät sendet regelmäßig entsprechende Befehle zur Prüfung der Verbindung, auch wenn der Benutzer keine Befehle durch Eingaben erzeugt.

## Testsignal
Der Pin PD7 ist als Testsignal für eine LED konfiguriert, an der man erkennen kann, ob das Programm läuft oder irgendwo hängt. Die LED blinkt 2,5 mal / Sekunde. Blinkt die LED nicht, so läuft auch das Programm der Lok-Firmware nicht.

