# Das WLAN Modul ESP8266 von espressif

Hier werden mögliche Alternativen zum ursprünglichen WLAN-Modul des WLANcroc-Projekts vorgestellt.
Den Anfang macht das Modul ESP8266 von [espressif](http://espressif.com/).

## Externe Infos

* [Offizielle Produktseite espressif](http://espressif.com/en/products/esp8266/)
* [Firmware Update ESP8266](http://espressif.com/new-sdk-release/)
* [SDK Manual](http://bbs.espressif.com/download/file.php?id=312)
* [Informative Anwenderseite](https://nurdspace.nl/ESP8266)

## Ansteuerung
* HW_Trigger: 
* RESET:

## Kommandos für die Serielle Schnittstelle
S/W Trigger Function
## Umschaltung zwischen Client- und AP-Modus

### Umschaltung Client -> AP

1. Mode auf AP ändern: <GO0>
1. SSID ändern: <GSmeineWiznetSSID>

### Umschaltung AP -> Client

1. Mode auf Client ändern: <GO3>
1. SSID: <GSmeineRouterSSID> (danach ist ein neues <+++> fällig)
1. WLAN-Security umstellen: zB. (Datails siehe AT Commands).