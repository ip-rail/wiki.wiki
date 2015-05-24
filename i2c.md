#I2C-Bus
Der I2C-Bus ist ein einfacher serielle Bus, der bei verschiedenen Gelegenheiten im Projekt verwendet wird. Hier werden nur die projekt-relevanten informationen zusammengefaßt. Für einen kompletten Überblick sollte der [Wikipedia-Artikel](http://de.wikipedia.org/wiki/I%C2%B2C) bemüht werden.
I2C ist sowohl auf den Atmel ATMega Mikrocontrollern als auch am Raspberry Pi, diversenModulen, Sensor-ICs vorhanden. Atmel verwendet dafür die anderslautende Bezeichnung: TWI (Two-Wire-Interface). Im Projekt wird der I2C-Bus zB. das [[LED-Controller Adapterboard PLED01|PLED01]] über den I2C-Bus angebunden.


## Externe Infos
* [wikipedia Artikel zu I2C](http://de.wikipedia.org/wiki/I%C2%B2C)

## Adressierung
Eine I2C-Adresse besteht aus 7 Bit und es stehen grundsätzlich 112 Adressen für Geräte am Bus zur Verfügung (einige Adressen sind schon durch den I2C-Standard für Sonderzwecke reserviert. Des Weiteren kann es auch sein, dass I2C-Slaves am Bus zusätzliche Adressen für Spezialfunktionen benötigen, was die Adressen weiter einschränkt. Die verfügbaren Adressen sind für die ip-rail Anwendungen aus derzeitiger Sicht mehr als ausreichend. Es wurden später 10 Bit Adressen eingeführt, die zusammen mit den 7 Bit Adressen genutzt werden können. Die 10 bit Adressen werden im Projekt bisher aber nicht verwendet.
Ein I2C-Slave-Chip/Modul hat im Normalfall eine fix vorgegebene Adresse, von der meist die untersten paar Bits durch Lötpads oder Jumper konfiguriert werden können, falls die Adresse mit anderen Modulen kollidiert oder mehrere gleiche Chips am Bus verwendet werden sollen.

Ein ATMega  kann (wie jeder andere Mikrocontroller) sowohl als I2C-Master als auch als -Slave eingesetzt werden.

Bei der I2C-Adressierung muss aber ein Detail beachtet werden, das zwar trivial ist, in der Praxis aber manchmal zur Verwirrung führt. Bei der Übertragung am Bus wird die Adresse als erstes Byte übertragen. Dabei ist die eigentlich I2C-Adresse in den obersten 7 Bits dieses Bytes kodiert. Das unterste (niederwertigste) bit gibt an, ob ein Lese- oder Schreib-Zugriff erfolgt.
Die Linux i2c-tools und der Raspberry Pi Software-Code verwenden die 7 bit Adressen direkt (programmiertechnisch natürlich in einem Byte, dessen oberstes Bit immer 0 ist). Bei den ATMega Mikrocontrollern pgrogrammiert man direkt auf Protokoll-Ebene und daher wird dort immer gleich die um 1 Bit nach oben verschobene Adresse verwendet wird, zu der dann nur das Lese/Schreib-bit dazu addiert wird.


## Beschaltung

## Pegelwandlung
* Es ist nicht jeder Pegelwandler für I2C geeignet!

