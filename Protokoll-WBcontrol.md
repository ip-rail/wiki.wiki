# Befehle zur Steuerung
zwischen Android Steuerungsprogramm WBcontrol und [atmega-loco-firmware-lokbasis](../../atmega-loco-firmware-lokbasis)



<table>
  <tr>
    <th>Befehl</th>
    <th colspan=2>UC02</th>
    <th colspan=2>Raspi</th>
    <th colspan=2>Android</th>
    <th>Beschreibung</th>
  </tr>
  <tr>
    <td></td>
    <td>i</td>
    <td>o</td>
    <td>i</td>
    <td>o</td>
    <td>i</td>
    <td>o</td>
    <td></td>
  </tr>
  <tr>
    <td>&lt;alive&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>wird an die Lok gesendet um die Verbindung zu überprüfen</td>
  </tr>
  <tr>
    <td>&lt;aliveget&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Wert für das alive-Timeout anfordern</td>
  </tr>
  <tr>
    <td>&lt;aliveset:s&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Wert für das alive-Timeout setzen. s = Wert in Sekunden. Wert 0 zum Deaktivieren der Funktion</td>
  </tr>
  <tr>
    <td>&lt;alivei:s&gt;</td>
    <td></td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Wert für das alive-Timeout rückmelden. s = Wert in Sekunden</td>
  </tr>
  <tr>
    <td>&lt;bye&gt;</td>
    <td></td>
    <td></td>
    <td>●</td>
    <td></td>
    <td>●</td>
    <td>●</td>
    <td>Trennen der Netzwerkverbindung wird signalisiert</td>
  </tr>
  <tr>
    <td>&lt;error:motor:errorcode&gt;</td>
    <td></td>
    <td>●</td>
    <td></td>
    <td></td>
    <td>●</td>
    <td></td>
    <td>Rückmeldung Fehler der H-Brücke. "motor" Kennung für Fehler der H-Brücke. errorcode = 1 Byte: bit 0-1 Motor1, bit 2-3 Motor 2</td>
  </tr>
  <tr>
    <td>&lt;fpwmget&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>verwendete PWM-Frequenz abfragen. Antwort: &lt;fpwmi:*n*&gt; *n* = int 1 bis 9</td>
  </tr>
  <tr>
    <td>&lt;fpwmi:n&gt; </td>
    <td></td>
    <td>●</td>
    <td></td>
    <td></td>
    <td>●</td>
    <td></td>
    <td>Rückmeldung PWM-Frequenz der Motor-PWM vom MC. N = int 1 bis 9</td>
  </tr>
  <tr>
    <td>&lt;fpwmset:n&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>PWM-Frequenz für Motor-PWM setzen (stoppt Lok derzeit noch). n = 1 bis 9</td>
  </tr>
  <tr>
    <td>&lt;gpioc:pin:wert&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>Befehl zum Schalten von Port Commands - nur für Port C: pin: 0-7, wert: 0 oder 1</td>
  </tr>
  <tr>
    <td>&lt;hwget&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>Hardware abfragen. für das UC02 Board wird mit "&lt;hwi:01&gt;" geantwortet</td>
  </tr>
  <tr>
    <td>&lt;hwi:n&gt;</td>
    <td></td>
    <td>●</td>
    <td></td>
    <td></td>
    <td>●</td>
    <td></td>
    <td>Hardware-Info senden n = code für die eigene Hardware</td>
  </tr>
  <tr>
    <td>&lt;iam:typ:name&gt;</td>
    <td></td>
    <td>●</td>
    <td></td>
    <td>●</td>
    <td>●</td>
    <td></td>
    <td>Identifikationsmeldung der Geräte. typ (Zahl 0-4)(1=Lok). Name (max. 41 Zeichen)</td>
  </tr>
  <tr>
    <td>&lt;l0:n&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>Ledcontroller Licht ausschalten: Licht n = Kanal 1-16 (I2C-Adresse des LED-Controllers: 0x0e)</td>
  </tr>
  <tr>
    <td>&lt;l1:n&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>Ledcontroller Licht einschalten: Licht n = Kanal 1-16 (I2C-Adresse des LED-Controllers: 0x0e)</td>
  </tr>
  <tr>
    <td>&lt;mcfgget&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>H-Brücken Konfiguration anfordern</td>
  </tr>
  <tr>
    <td>&lt;mcfgi:data&gt;</td>
    <td></td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Rückmeldung H-Brücken Konfiguration (data = 1 Byte string-codiert)</td>
  </tr>
  <tr>
    <td>&lt;mcfgset:data&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Setzen einer H-Brücken Konfiguration</td>
  </tr>
  <tr>
    <td>&lt;nameget&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Namen der Lok anfordern (Antwort: &lt;iam: Befehl</td>
  </tr>
  <tr>
    <td>&lt;nameset:*name*&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Setzt Namen der Lok</td>
  </tr>
  <tr>
    <td>&lt;ntypi:n&gt;</td>
    <td></td>
    <td>●</td>
    <td></td>
    <td></td>
    <td>●</td>
    <td></td>
    <td>Lok meldet ihren Netzwerk-Typ n.(n=1: serielles Modul, nur 1 tcp port, zB: Wiznet W610wi; n=2: voller Netzwerksupport (kann alles), zB. Raspi)</td>
  </tr>
  <tr>
    <td>&lt;off&gt;</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>Derzeit gleiche Wirkung (in der Lok) wie stop (eigentlich Befehl zum Ausschalten)</td>
  </tr>
  <tr>
    <td>&lt;onameget&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Fordert den Namen des Lok-Besitzers an (Antwort: &lt;onamei:)</td>
  </tr>
  <tr>
    <td>&lt;onamei:*name*&gt;</td>
    <td></td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Rückmeldung Namen des Lok-Besitzers</td>
  </tr>
  <tr>
    <td>&lt;onameset:*name*&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Setzt Namen des Lok-Besitzers</td>
  </tr>
  <tr>
    <td>&lt;ping&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>Testbefehl: &lt;pong&gt; wird als Antwort zurückgeschickt</td>
  </tr>
  <tr>
    <td>&lt;pong&gt;</td>
    <td></td>
    <td>●</td>
    <td></td>
    <td></td>
    <td>●</td>
    <td></td>
    <td>Antwort auf &lt;ping&gt;</td>
  </tr>
  <tr>
    <td>&lt;reset&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>Reset wird am MC (UC02) ausgeführt (zB. zum Starten des Bootloaders)</td>
  </tr>
  <tr>
    <td>&lt;richtung:xy&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>richtung:vw = Richtung vorwärts, richtung:rw = Richtung rückwärts</td>
  </tr>
  <tr>
    <td>&lt;sd:n&gt;</td>
    <td>●</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>●</td>
    <td>Geschwindigkeit setzen, n=0 (gleichbedeutend mit stop) bis 1023 (Maximalwert). Der Befehl wird auch als Rückmeldung der aktuellen Lok-Geschwindigkeit an das Android-Steuergerät benutzt.</td>
  </tr>
  <tr>
    <td>&lt;servoget&gt;</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Servo-Konfiguration wird angefordert. Rückmeldung per &lt;servoi:mode:count:*port0**pin0*:..&gt;</td>
  </tr>
  <tr>
    <td>&lt;servoi:n:c:*port**pin*:..&gt;</td>
    <td></td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Rückmeldung Servo-Konfiguration. n = Mode: 0: für jedes Servosignal wird ein GPIO verwendet. 1: alle Signale nur an 1 GPIO ausgeben (Port,Pin mit Index 0), an dem ein Kreiszähler-IC hängtc = count: Anzahl der Servosignale, die erzeugt werden sollen (max. 6)port: Port Bezeichnung des jeweiligen Pins (A-G)pin: Pin-Nummer 0-7zB: "servoset:0:6:B0:B1:B2:B3:B7:D4" für Mode=0, 6 Serov-Signale an PB0, PB1, PB2, PB3, PB7, PD4</td>
  </tr>
  <tr>
    <td>&lt;servoset:n:c:*port**pin*:..&gt;</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Servo-Konfiguration setzen. Optionen wie bei servoi</td>
  </tr>
  <tr>
    <td>&lt;servomove:servo:wert&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Servoposition einstellen: servo= Nummer des Servos (1 bis 6). Wert= 0 bis 16000 (minimale bis maximale Position)</td>
  </tr>
  <tr>
    <td>&lt;stop&gt;</td>
    <td>●</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>Stop – Geschwindigkeit auf 0 (gleiche Wirkung wie &lt;sd:0&gt;)</td>
  </tr>
  <tr>
    <td>&lt;stopall&gt;</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>●</td>
    <td>gleiche Wirkung (in der Lok) wie stop</td>
  </tr>
  <tr>
    <td>&lt;ui:n:v&gt;</td>
    <td></td>
    <td>●</td>
    <td></td>
    <td></td>
    <td>●</td>
    <td></td>
    <td>Rückmeldung der am MC gemessenen Spannungswerte. Spannung nummer n (0-7) hat Wert v (0-1023)</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

i, o Spalten: in (empfangen), out (senden)


## Macro Befehle

| Befehl | Beschreibung |
|--------|--------------|
| <#*>   | Kennzeichnung für einen Macro Befehl * → muss in der Controller Software ausgewertet werden (wird nicht zur Lok gesendet)|
| <#Ziel:*name*> | Ziel der weiteren Befehle des Macros setzen. name muss ein gültiger Devicename sein. Wird der <#Ziel:name> Befehl nicht angegeben, wird bei Macros das aktuell zu steuernde Device verwendet, bei WBevents und RFIDs das jeweils vorgesehene Device |
| <#ZielReset> | Ziel der weiteren Befehle des Macros werden wieder auf den ursprünglichen Wert gesetzt (bei Macros das aktuell zu steuernde Device, bei WBevents und RFIDs das jeweils vorgesehene Device) |
| <#wait:modus:*> | Warten. modus: s = Sekunden, ms = Millisekunden, auf definierte Ereignisse (svw, srw, stop, RFID). (svw, srw, RFID wurde noch nicht implementiert!) Beispiele: 2 Sekunden warten: <#wait:s:2>, auf Lok-Stop warten: <#wait:stop> |


 
