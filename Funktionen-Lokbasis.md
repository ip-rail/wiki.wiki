# Funktionen atmega-loco-firmware-lokbasis mit UC02

_______ Dokument ist noch in Arbeit _________

Stand: atmega-loco-firmware-lokbasis Version 4

Hardware: [Mikrocontrollermodul UC02 mit ATMega2561](UC02)    
Software: [atmega-loco-firmware-lokbasis](../../atmega-loco-firmware-lokbasis)    
Vorbelegung der Hardware-Pins: [UC02 Belegung lokbasis](UC02-Belegung-lokbasis)    

## Allgemeines
Die Software atmega-loco-firmware-lokbasis läuft derzeit nur mit dem Mikrocontrollermodul UC02 und benötigt, um sinnvoll eingesetzt zu werden, noch ein WLAN-Modul (Wiznet, Raspberry Pi, ESP8266) und ein H-Brückenmodul zur Ansteuerung der Lok-Motoren. 


## Motor

Es werden nur Steuersignale für Motor1 ausgegeben. Die Pins für Motor2 sind in der Belegungstabelle reserviert, 
könnten aber derzeit auch anderweitig verwendet werden.

Für die PWM können folgende Frequenzen gewählt werden:

#### Frequenztabelle (Phase correct PWM):

| Modus-Nummer | Hz | Auflösung |
|---|---------|-------|
| 1 |   122Hz | 10bit |
| 2 |   245Hz |  9bit |
| 3 |   490Hz |  8bit |
| 4 |   977Hz | 10bit |
| 5 |  1957Hz |  9bit |
| 6 |  3921Hz |  8bit |
| 7 |  7820Hz | 10bit |
| 8 | 15656Hz |  9bit |
| 9 | 31372Hz |  8bit |

Auflösung = 2^n Geschwindigkeitsstufen (10bit -> 1024, 9bit -> 512, 8bit -> 256).    
Als Standardwert wird Mode 8: 15656Hz verwendet. Die anderen Modi können per Softwarebefehl gewählt werden. [siehe: Befehle]     
Es werden generell zur Steuerung 1024 Geschwindigkeitsstufen verwendet. Für die Modi mit 8 oder 8bit wird der Wert in der Lok umgerechnet.

Hallsensoren-Eingänge für die Motoren zur Umdrehungsmessung sind reserviert, die Funktion ist aber in der Software noch nicht implementiert.

### Fehlerrückmeldung
Der Fehlerstatus des H-Brückenmoduls PHB01 wird ausgewertet. Der Fehlerstatus wird an das Steuerungsprogramm gemeldet. 

Statuscodes mit nur einem PHB01:

| Code | Bedeutung |
|------|-----------|
| 0 | OK (wird nicht gemeldet) |
| 1 | Übertemperatur am Steuerchip |
| 2 | Kurzschluß |
| 3 | Versorgungsspannung zu gering |

Sollten einmal 2 H-Brücken unterstützt werden:
Der Statuscode ist ein Byte, dessen unterstes Bit Motor1-Fehlerbit1 ist, dann kommt Motor1-Fehlerbit2, Motor2-Fehlerbit1 und  Motor2-Fehlerbit2


### Hallsensor Auswertung Motorumdrehungen
Die Fuktion ist im aktuellen Softwarestand noch nicht aktiv.


## Serielle Schittstellen
UART_BAUDRATE_WLAN 38400 (8N1) derzeit fix eingestellt

### UART0
Bootloader-Funktion zum Update der Firmware.

Bei Verwendung eines Raspberry Pi als WLAN-Modul sollte es an den Bootloader-UART angeschlossen werden,
denn dann kann vom Raspi aus gleich die Bootloader-Funktion zum Flashen verwendet werden. Dafür wird aber ein angepasster Firmware-Stand benötigt.


### UART1
An dieser Schnittestelle wird das WLAN-Modul angeschlossen, das die Kommandos vom und zum WLAN weiterleitet.


## I2C 
Der ATMega2561 ist als I2C-Master konfiguriert. Derzeit wird nur der [LED-Controller](PLED01) an I2C-Adresse e(hex) angesprochen. Grundsätzlich kann man aber noch unzählige weiter I2C-Slave-Chips an den Bus anbinden (über 100 Adressen sind frei). Das können Sensoren oder auch Slave-Mikrocontroller sein, die Spezial-aufgaben übernehmen. 

generischer Befehl? [noch nicht eingebaut]

SCL_CLOCK = 50kHz [-> umstellen auf 100kHz?]


## ADC
Per Softwarebefehl konfigurierbar. Derzeit ist nur ADC0 zur Messung der Schienenspannung (fix) aktiv [Spannungsteiler!]
ADC0 - ADC7 möglich. Die Konfiguration ist im aktuellen Software-Stand noch nicht enthalten.


## Servo
Per Softwarebefehl konfigurierbar. 2 Modi 6-8 Servos möglich [-> checken, wieviel genau!]


## ULN2803
Schaltbefehl


## LED-Controller
(über I2C angeschlossen)
I2C-Adresse des LED-Controller PCA9622 0x0e 
Im aktuellen Softwarestand ist nur einer ansprechbar.


## GPIOs
Freie Pins sind per Softwarebefehl konfigurierbar. 


## Automatischer Stop bei Verbindungsverlust
Die Lok-Software ist standardmäßig so eingestellt, dass sie automatisch stoppt, nachdem sie 3 Sekunden lang keine Befehle von der Gegenstelle 
(Android-Steuerungsgerät) erhalten hat. [Noch nicht eingebaut: Dieses Verhalten kann konfiguriert werden: der Wert für die abzuwartenden Sekunden kann eingestellt werden. 
0 Sekunden bedeutet: es findet keine Überprüfung statt und die Lok fährt ewig weiter. Das Steuerungsgerät sendet natürlich entsprechende Befehle, 
auch wenn der Benutzer keine Befehle durch Eingaben erzeugt].

## Testsignal
PD7: Testsignal für LED, an der man erkennen kann, ob das Programm läuft oder irgendwo hängt.
Die LED blinkt 2,5 mal / Sekunde.




