# WLANCROC-Recycling - eine Lok soll fahren
Hier soll gezeigt werden, wie man mit den alten WLANCROC-Komponenten doch noch zu einer fahrbereiten Lok kommt.

***


![](https://github.com/ip-rail/wiki/blob/master/images/icons/under_construction2.png)


***


>Tip: Die Module und Softwarekomponenten sind vielseitig einsetzbar und können neben der Lok auch zu anderen Steuerungszwecken eingesetzt werden.

## Vorbereitung
Vor dem Zusammenbau sollte man sich einen Überblick über die Komponenten und Arbeitsschritte verschaffen.

* Die Liste der [Original WLANcroc Module](Technische-Dokumentationen#original-wlancroc-module) mit allen technischen Details
* [Verbindungen Mikrocontroller-Modul UC02](UC02-Verbindungen)
* [Verbindungen H-Brücken-Modul PHB01](PHB01-Verbindungen)


### Entscheidung: Welche Module soll ich verwenden?
Da uns mit dem modularen System viele Möglichkeiten offen stehen, ist es an der Zeit, zu überlegen, welche Komponenten in die Lok eingebaut werden sollen.

Der Kern des Lok-Steuerungs-Systems besteht aus 3 Komponenten:
* Mikrocontroller Modul
* WLAN-Modul
* H-Brücke zur Ansteuerung der Motoren

#### Mikrocontroller Modul
Fürs Erste ist das unser [Mikrocontrollermodul UC02 (mit ATMega2561)](UC02). 

#### WLAN-Modul
Von WLANcroc ist hier das [Wiznet Wiz610wi](WLANmodul-Wiznet-Wiz610wi) vorhanden. Da das WLAN-Modul aber nur über eine serielle Schnittstelle mit dem Mikrocontroller (kurz "MC") kommuniziert, kann hier grundsätzlich auch jedes andere WLAN-fähige Modul verwendet werden, das keine weitere Steuerung durch den MC benötigt. Zu beachten ist, dass der MC it 5V-Signalen arbeitet, die meisten WLAN-Module aber 3,3V Signale verwenden. Im Wiznet-Adapterboard war dies bereits enthalten. Will man ein anderes 3,3V Modul verwenden, so muss man sich selbst noch um die Pegelwandlung kümmern. Zu bewerkstelligen ist das für das vom MC kommende 5V-TX (Transmit) Signal ganz simpel über einen Spannungsteiler aus 2 Widerständen. Nachteil dieser einfachen Lösung ist, dass die Spannung nur reduziert werde kann und dass die Übertragungsgeschwindigkeit dadurch begrenzt ist. Das heißt, in der Gegenrichtung, dem 3,3V-TX Signal des WLAN-Moduls RX-Signal darf natürlich kein Widerstand eingebaut werden. Das "HI" Signal muss für den MC ATMega2561 (bei 5V Versorgungsspannung) mindestens 3V betragen! Die 3,3V vom WLAN-Modul werden also vom MC immer noch als "HI" (logische "1") erkannt, solange es am Kabel zwischen den beiden Modulen keine nennenswerten Störunge gibt. Solche Störungen können natürlich vorkommen. wer auf Nummer sicher gehen will, sollte den [empfohlenen Pegelwandler mit MOSFET](Level-Converter) einsetzen. Der funktioniert in beide Richtungen und läßt sich ebenso für den I2C-Bus verwenden. Wer ohnehin vor hat, sich in die Sache hineinzuknien, der sollte sich ein paar dieser Pegelwandler-Module besorgen!

[Erklärung zur Pegelwandlung in der Wikipedia](https://de.wikipedia.org/wiki/Pegelumsetzer#Spannungsteilung.2C_Spannungsbegrenzung)


#### H-Brücke zur Ansteuerung der Motoren
Das WLANcroc [H-Brückenmodul PHB01](PHB01) ist grundsätzlich zur Motor-Steuerung gut geeignet. Die Ansteuerung über PWM und ein Richtungssignal sollte sich auch bei anderen H-Brücken nicht großartig unterscheiden. Es gibt jedoch auch andere Ansteuerungsarten und die Details zu Fehlerrückmeldung und Reset werden bei anderen Modulen nicht passen. Daher bitte rechtzeitig Bescheid geben, falls jemand eine andere H-Brücke verwenden will. 

* LED-Controller über I2C oder LEDs/Lämpchen über ULN2803

### Benötigte Komponenten

* Material-Liste


## Software

* [Funktionen der Lok-Firmware](Funktionen-Lokbasis)


## Offene Punkte

> Entscheidung welche Module verwenden
> LED-Controller über I2C oder LEDs/Lämpchen über ULN2803

> LEDs Vorwiderstände Strom (-Berechnung)

> Stromaufnahme:
> Antriebseinheit vorbereiten

> Brückengleichrichter (idealerweise je Antriebseinheit) und Elko(s) dahinter

> -> Dioden: Schottky-Dioden ausreichend strombelastbar (8A)

> Sicherung?

> Akku ? sonst suprcaps-pufferung für 5V Komponenten

> UC02: BrownOut-Detection aktiv?

> Einsatz Level-Konverter wo/wann notwendig, alternative zum Spannungsteiler

> Spannungsteiler für ADC - Berechnung

> GBT: threads

> Einbau Motorsensor (für später): http://www.gartenbahntechnik.de/forum/viewtopic.php?f=33&t=44
