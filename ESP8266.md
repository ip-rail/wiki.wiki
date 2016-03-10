# Das WLAN Modul ESP8266 von espressif

Hier werden mögliche Alternativen zum ursprünglichen WLAN-Modul des WLANcroc-Projekts vorgestellt.
Den Anfang macht das Modul ESP8266 von [espressif](http://espressif.com/).

## Externe Infos

* [Offizielle Produktseite espressif](http://espressif.com/en/products/esp8266/)
* [Firmware Update ESP8266](http://espressif.com/new-sdk-release/)
* [SDK Manual](http://bbs.espressif.com/download/file.php?id=312)
* [ESP8266 Artikel bei mikrocontroller.net](https://www.mikrocontroller.net/articles/ESP8266)
* [Informative Anwenderseite](https://nurdspace.nl/ESP8266)

## Modul ESP8266-05 Pin Beschreibung

Beachte: Alle Pins sind 3,3 Volt. Eine direkte Verbindung mit 5,0 Volt Pins eines Mikrocontrollers kann das ESP8266 Modul zerstören oder die Kommunikation beeinträchtigen. Verwende bei unterschiedlichen Spannungsniveaus einen [Level Converter](https://github.com/ip-rail/wiki/wiki/Level-Converter).
 
<table class="wikitable sortable">

<tr>
<th> Pin </th>
<th> Beschreibung
</th></tr>
<tr>
<td> RST</td>
<td> Neustart bei niedrigem TTL Level
</td></tr>
<tr>
<td> GND</td>
<td> Masse Anschluss, mit UART Port teilen
</td></tr>
<tr>
<td> RXD</td>
<td> UART Interface: Empfangen
</td></tr>
<tr>
<td> TXD  </td>
<td> UART Interface: Senden
</td></tr>
<tr>
<td> VCC </td>
<td> Strom Versorgung 3,3 Volt, separate Versorgung empfohlen
</td></tr>
<tr>
<td> LED's </td>
<td> Rot = Energiestatus, konstant bei Stromversorgung; Blau = Modulstatus, blinkt einmal wenn das Modul bootet
</td></tr></table>

## Ansteuerung
* Voreingestellte Baudrate: 57.600 
* HW_Trigger: 
* RESET: RST ; AT-Kommando: AT+RST 

## Kommandos für die Serielle Schnittstelle
S/W Trigger Function
## Umschaltung zwischen Client- und AP-Modus

### Umschaltung Client -> AP

1. Mode auf AP ändern: \<2> ; AT-Kommando: AT+CWMODE=\<2>
1. SSID ändern: \<meineESP8266SSID>
   ; AT-Kommando: AT+CWSAP=\<meineESP8266SSID>

### Umschaltung AP -> Client

1. Mode auf Client ändern: \<1>          ; AT-Kommando: AT+CWMODE=\<1>
1. SSID: \<meineESP8266SSIDD>            ; AT-Kommando: AT+CWSAP=\<meineESP8266SSIDD>
1. WLAN-Security umstellen: zB. (Details siehe AT Commands).