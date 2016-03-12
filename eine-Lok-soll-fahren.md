# WLANCROC-Recycling - eine Lok soll fahren
Hier soll gezeigt werden, wie man mit den alten WLANCROC-Komponenten doch noch zu einer fahrbereiten Lok kommt.

>Tip: Die Module und Softwarekomponenten sind vielseitig einsetzbar und können neben der Lok auch zu anderen Steuerungszwecken eingesetzt werden.


***

!!!!!!!!!!!!!!!!  Die Anleitung befindet sich noch im Aufbau  !!!!!!!!!!!!!!!!
![](https://github.com/ip-rail/wiki/blob/master/images/icons/under_construction.png)
***


## Vorbereitung
Vor dem Zusammenbau sollte man sich einen Überblick über die Komponenten und Arbeitsschritte verschaffen.

* [Verbindungen Mikrocontroller-Modul UC02](UC02-Verbindungen)
* [Verbindungen H-Brücken-Modul PHB01](PHB01-Verbindungen)


> benötigte Komponenten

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


##Software

* [Funktionen der Lok-Firmware](Funktionen-Lokbasis)