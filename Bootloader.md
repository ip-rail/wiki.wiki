Mit dem Bootloader können Updates der eigentlichen Mikrocontroller-Software durchgeführt werden. 


#Bootloader für ATMega Mikrocontroller
Es wird FastBoot v2.1 von Peter Dannegger verwendet. Dieser Bootloader ist am WLANcroc-Board UC02 vorinstalliert und läßt sich nicht ohne spezielle Programmierhardware ändern.
Beim Start des MC wird auf der seriellen Schnittstelle 0,33 Sekunden auf ein Signal vom Programmiertool gewartet. Ist das Programmiertool aktiv, wird mit dem Updatevorgang begonnen. Wenn nicht, wird die eigentlichen Mikrocontroller-Software ausgeführt.

## Externe Infos

* [Fastboot-Beschreibung von mikrocontroller.net](https://www.mikrocontroller.net/articles/AVR_Bootloader_FastBoot_von_Peter_Dannegger)

##Fastboot für ATMega2561
* wird am WLANcroc-Board UC02 benötigt
* [Download](https://ip-rail.github.io/download/fastboot2561.hex)


##Fastboot für ATMega328
* für Arduino Pro Mini und Arduino Nano Boards (auch Klone)
* [Download](https://ip-rail.github.io/download/fastboot328.hex)
 

##Programmiertools für Fastboot

###Windows
####UpdateLoader
[Externe Infos](https://www.mikrocontroller.net/topic/314358)

###Linux
####FBoot-Linux
* [Download FBoot-Linux](https://github.com/Boregard/FBoot-Linux)
* Läuft auch am Raspberry Pi ausgezeichnet. Entweder per git Befehl oder als .zip downloaden und mit `make` kompilieren. Aufruf am Raspi zB: `./bootloader -d /dev/ttyAMA0 -b 38400 -P passwort -p update.hex`



