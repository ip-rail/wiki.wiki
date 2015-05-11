# Das WLAN Modul ESP8266 von espressif

Hier werden mögliche Alternativen zum ursprünglichen WLAN-Modul des WLANcroc-Projekts vorgestellt.
Den Anfang macht das Modul ESP8266 von [espressif](http://espressif.com/).

## Externe Infos

* [Offizielle Produktseite espressif](http://espressif.com/en/products/esp8266/)
* [Firmware Update ESP8266](http://espressif.com/new-sdk-release/)
* [SDK Manual](http://bbs.espressif.com/download/file.php?id=312)
* [Informative Anwenderseite](https://nurdspace.nl/ESP8266)

## Modul ESP8266-05 Pin Beschreibung 
<table class="wikitable sortable">

<tr>
<th> Pin </th>
<th> Description
</th></tr>
<tr>
<td> VCC, GND* </td>
<td> power supply, better use a standalone, and share ground with uart port
</td></tr>
<tr>
<td> TXD, RXD** </td>
<td> uart interface
</td></tr>
<tr>
<td> RST</td>
<td> Restart on low TTL
</td></tr>
<tr>
<td> CH_PD  </td>
<td> Chip select on high TTL, should be set for both mode
</td></tr>
<tr>
<td> GPIO0 </td>
<td> set to low TTL for flash mode
</td></tr>
<tr>
<td> GPIO 15 </td>
<td> should be low TTL on start
</td></tr>
<tr>
<td> GPIO 2 </td>
<td> should be high TTL on start
</td></tr>
<tr>
<td> LEDs </td>
<td> Red keeps constants on to show the power status, and Blue for module status, it's flashing once when module boot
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