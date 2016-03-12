# Verbindungen Mikrocontrollermodul UC02 
für die OpenSource Firmware [atmega-loco-firmware-lokbasis](https://github.com/ip-rail/atmega-loco-firmware-lokbasis)

## Grundsätzliche Orientierung am Board

Der am UC02 verwendete Mikrocontrollers ATMega2561 stellt seine verschiedenen Funktionen aufgeteilt auf 7 "Ports" zur Verfügung (die mit den Buchstaben A bis G benannt sind). 5 der Ports sind als 10polige Stecker herausgeführt, die mit Funktion 0 bis 7 des jeweiligen Ports und zusätzlich GND (das Bezugspotential Ground = 0V) und 5V belegt sind. Zur Orientierung ist auf der Platine bei jedem dieser Stecker der Pin 0 mit einem Kreis gekennzeichnet. Verwendet man eine Stiftleiste oder einen Wannenstecker, ist diese Kennzeichnung nicht mehr zu sehen. Am Wannenstecker (und dem Pfostensteckverbinder als Gegenstück dazu) wird der Pin 0 mit einem kleinen Dreieck gekennzeichnet.

Port A ist aus Platzmangel nur als 8polige Stiftleiste vorhanden, die der Funktion 0 bis 7 von Port A entsprechen. Pin 0 ist mit einer eigenen Umrandung gekennzeichnet. 

Vom 7. Port (Bezeichnung G) sind nur einzelne Pins als einsame Lötpunkte herausgeführt, die aber voraussichtlich nicht benötigt werden. 

Die Numerierung der Pins ist immer gleich der Numerierung der Port-Funktionen. Wenn in der [Belegungstabelle](https://github.com/ip-rail/wiki/wiki/UC02-Belegung-lokbasis) zB. von **PB5**: H-Brücke1 PWM die Rede ist, so ist **P**ort **B** Pin **5** gemeint. Nicht vergessen: immer bei Pin 0 anfangen zu zählen (nicht Pin 1)!

![](https://github.com/ip-rail/wiki/blob/master/images/instructions/uc02_ports.png)

### Belegung des 10poligen Port-Steckers
Zusammen mit der Pin-Anordnung am 10poligen Stecker ist es also leicht möglich, jede Funktion des Mikrocontrollers am UC02-Board zu lokalisieren.   
![](https://github.com/ip-rail/wiki/blob/master/images/instructions/10pol_plug.png)



## Verwendete Pins
Hier sind alle Pins markiert, die für den Betrieb einer Lok mit der OpenSource Firmware [atmega-loco-firmware-lokbasis](https://github.com/ip-rail/atmega-loco-firmware-lokbasis) benötigt werden. 

![](https://github.com/ip-rail/wiki/blob/master/images/wlc-modules/UC02_connect.png)


## Port A
(kein 10poliger Stecker)
* PA0-PA3 4adriges Flachbandkabel für die Motor-Steuerung zum H-Brücken-Modul PHB01 (zusammen mit PB5 für PWM).
* Die Signale für einen 2. Motor, der getrennt vom ersten gesteuert werden kann, sind noch nicht aktiv. Dafür sind (siehe [UC02 Belegung lokbasis](https://github.com/ip-rail/wiki/wiki/UC02-Belegung-lokbasis)) die Pins PA4-PA7 und als PWM-Signal PB6 reserviert.


## Port B
* PWM Signal für die H-Brücke (zusammen mit den 4 Pins von Port A).   
* Für eine spätere 2. unabhängige Motorsteuerung ist PWM-Signal PB6 reserviert.



## Port C
Kann mit einem Flachbandkabel mit 10poligen Steckern direkt zum ULN2803 Board verbunden werden. 
Dabei werden PC0-PC7 und GND direkt verbinden (Pin 10 [5V] ist am ULN2803 Modul nicht beschalten und wird nicht benötigt). "+" am ULN2803 Modul ist das gemeinsame "+" der Freilaufdioden für induktive Lasten (→ mit der höchsten Versorgungsspannung der mit dem ULN2803 geschalteten Komponenten verbinden).

## Port D
* Die I2C-Signale liegen auf PD0 + PD1, sie sind aber auf der Oberseite des Boards auf einer eigener Pin-Reihe zusammen mit 5V + GND herausgeführt - braucht als nicht vom Port D abgegriffen werden! Der Extra-I2C-Stecker ist praktischer, da von dort 1:1 alle benötigten Signale zB. zum LED-Controller weiterverbunden werden können (und von dort weiter, falls benötigt).
* PD2(RX), PD3(TX) zum WLAN-Modul Achtung: möglicherweise ist eine Pegelwandlung notwendig!
* PD7 Blink-Pin für die Testphase - hiermit kann eine LED geschalten werden

## Port E
* Bootloader: PE0 (RX), PE1 (TX)
* Bisher nur vorgesehen, noch nicht aktiv: Eingang für Hallsensor Motor1 PE6, Hallsensor Motor2 PE7
   
## Port F
Die Pins PF0-PF7 (ADC0-ADC7) sind für Analog-Digital-Wandlung (also Spannungsmessung) gedacht. Derzeit ist nur ADC0 zur Messung der Schienenspannung aktiv. Je nach Bedarf können noch weitere Spannungen gemessen werden (ADC1-ADC7).

### Grundsätzliches zu den ADC-Eingängen
An diesen Eingängen darf keine Spannung anliegen, die höher als die Versorgungsspannung des Mikrocontrollers ist. Der ATMega2561 wird mit 5V versorgt, daher darf auch die zu messende Spannung nur maximal 5V betragen! Ist die zu messende Spannung höher (zB. Schienenspannung) so muss sie mittels eines [Spannungsteilers](https://de.wikipedia.org/wiki/Spannungsteiler) herabgesetzt werden.

Achtung: Es sollte vermieden werden, dass der Mikrocontroller ausgeschaltet ist, aber an einem ADC-Eingang noch ein Spannung anliegt! 

	
	