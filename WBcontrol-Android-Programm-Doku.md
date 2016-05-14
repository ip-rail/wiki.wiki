# Programm Doku WBcontrol Android

![](https://github.com/ip-rail/wiki/blob/master/images/icons/under_construction2.png)

## Inhalt:

[Programmstart](#programmstart)     
[Lok-Steuerung ("Ctrl") ](#lok-steuerung)        
["Action"-Bereich](#action-bereich)     
[Loks](#loks-bereich)     
[Macros](#macro-bereich)     
[Test](#test)     

[Einstellungen](#einstellungen)     
[Hilfe](#hilfe)         
[Shutdown](#shutdown)     

[Files](#files)     
* [Datenbank](#datenbank)     
* [Logfile](#logfile)     

[Sprachen](#sprachen)     

[Kommunikation](#kommunikation)     
* [Netzwerk](#netzwerk)     
* [WBahn-Protokoll](#wbahn-protokoll)     

[Internet-Update](#internet-update)     

[Kompatibilität Android Versionen](#kompatibilität-android-versionen)    





## Programmstart

Nach dem Programmstart erhält man die Verbindungs-Liste zur Auswahl. Diese Liste stellt die verfügbaren Loks dar, mit denen sich der Controller verbinden kann. 
Wenn sich Loks über das Netzwerk beim Controller melden (per UDP), werden sie in der Liste angezeigt, sobald eine Meldung empfangen wurde (sofern die Lok das unterstützt). 
Es können aber auch im Programm beliebige Loks (mit Namen und IP-Adresse) vor-erfasst werden. 

![Programmstart](https://github.com/ip-rail/wiki/blob/master/images/progdocwbc/startup.png)

Als ersten Eintrag in der Liste schlägt das Programm eine frei editierbare IP-Adresse vor, die ebenfalls im Programm vorbelegt werden kann. Will man diese als Verbindung auswählen, so muss man lange auf die IP-Adresse klicken. Klickt man sie nur kurz an, wird die Editierfunktion aktiv. 

Ein weiterer besonderer Eintrag in der Liste ist “nicht verbinden”. Über diesen Punkt gelangt man weiter ins Programm, ohne sofort eine Verbindung zu einer Lok herzustellen. 
Die Verbindung zu einer Lok kann man auch noch im Steuerungsbereich herstellen, in den man gelangt, nachdem ein Eintag der Liste ausgewählt wurde. 

Beim ersten Start oder wenn man sich mit den Nutzungsbedingungen noch nicht einverstanden erklärt hat, erscheint auch noch der Dialog, der über die Nutzungsbestimmungen und die Software-Lizenz aufklärt (der Lizenztest kann aufgeklappt werden). 

![Programmstart](https://github.com/ip-rail/wiki/blob/master/images/progdocwbc/startup_nb.png)


## Zur Bildschirmaufteilung

Gestartet wird mit der Anzeige der Lok-Steuerung. Je nach Bildschirmgröße wird nur einer oder mehrere verschiedene Funktionsbereiche nebeneinander angezeigt.
Auf einem Smartphone wird normalerweise immer nur ein Funktionsbereich angezeigt.
![Smartphone](https://github.com/ip-rail/wiki/blob/master/images/progdocwbc/control_single_hoch.png)

Auf Tablets (je nach Bildschirmgröße) sind 2 Bereiche nebeneinander (im Hochformat: untereinander) Standard.
![Tablet](https://github.com/ip-rail/wiki/blob/master/images/progdocwbc/control_dual.png)

Diese Bereichsaufteilung lässt sich in den Einstellungen auch erzwingen und umkonfigurieren.
Anfangseinstellung für Tablets ist links: Lok-Steuerung und rechts: der Action-Berech mit den frei definierbaren Buttons (im Programm "ActionElemente" genannt).
Werden 2 Bereiche verwendet, so ist immer die Lok-Steuerung dabei. Der 2. Bereich läßt sich frei wählen.

Durch die "groß<->klein" Taste kann der 2. Anzeigebereich auf den vollen Bildschirm vergrößert werden, falls man dafür mehr Platz benötigt (und man kurzzeitig auf die 
Steuerung verzichten kann). Die Steuerung läuft inzwischen weiter. Sie wird nur verdeckt.

## Navigation

### Navigationsleiste

Vom linken Bildschirmrand kann man die Navigationsleiste hereinziehen. Oder man tippt auf das Symbol ganz links in der Kopfleiste, dann öffnet sie sich ebenfalls.
Darin befinden sich die Funktionen, die man regelmäßig verwendet.
![Navdrawer](https://github.com/ip-rail/wiki/blob/master/images/progdocwbc/navdrawer.png)

### Kopfzeile

Je nachdem welche Bereiche gerade am Bildschirm aktiv sind, werden hier spezifische Funktionen angezeigt (neue Elemente hinzufügen..). Ganz rechts befindet sich das Überlaufmenü

### Überlaufmenü
 
Hier befinden sich jene Funktionen, die in der sichtbaren Kopfleiste keinen Platz mehr finden. Weiters sind hier noch andere selten benutzte Funktionen versteckt:

 * Einstellungen
 * Hilfe
 * Shutdown

![Menu](https://github.com/ip-rail/wiki/blob/master/images/progdocwbc/menu.png)

Bei älteren Geräten mit Menü-Taste erscheint das Menü nicht in der Kopfleiste. In diesem Fall wird das Menü über die Menü-Taste aufgerufen.



## Lok-Steuerung
Im aktuellen Softwarestand gibt es immer nur einen Lok-Steuerungsbereich. Es können also keine 2 Loks gleichzeitig gesteuert werden. Diese Funktion wird es aber später geben.

### Geräteauswahl
Der oberste Bereich ist die Geräteauswahl. Hier wird das aktuell verbundene und zu steuernde Gerät angezeigt. Wurde in der Verbindungs-Liste “nicht verbinden” ausgewählt, 
so ist hier “keine Lok ausgewählt” zu sehen. Mit einem Klick auf den Gerätenamen bzw. “keine Lok ausgewählt” klappt eine Liste der möglichen Geräte auf, 
mit denen eine Verbindung hergestellt werden kann (oder bereits besteht). Bestehende Verbindungen sind mit “verbunden” hinter dem Namen gekennzeichnet.
Wird eine neue Lok ausgewählt, wird die bestehende Verbindung getrennt.
 
[Info:] Die Software selbst ist dafür ausgelegt, beliebig viele Verbindungen zu Loks oder anderen Geräten gleichzeitig zu verarbeiten. Das derzeitige Verhalten wird alleine durch 
den Steuerungsbereich für eine einzige Lok vorgegeben. 

Sollten sich in der Zwischenzeit neue Loks beim Controller melden, so wird das automatisch in der Geräteauswahl-Liste aktualisiert. 


 Die Steuerungselemente sind gesperrt, solange keine verbundene Lok ausgewählt ist. Wurde eine Lok ausgewählt und die Verbindung konnte erfolgreich hergestellt werden, so werden die Steuerungselemente aktiviert. Das sind:

 * der Geschwindigkeitsregler
 * Taste “Start” / “Stop”
 * Taste Richtungswechsel “<” / “>”
 * Taste Rangieren (ein/aus)
 * alle Pause
 * alle Stop
 * Taste Rampe (ohne Funktion)
 * Taste Trennen


### Geschwindigkeitsregler

In der Mitte des Anzeigebereichs befindet sich der Geschwindigkeitsregler, über den die Fahrgeschwindigkeit ausgewählt wird, die an seinem oberen Rand auch noch abzulesen ist. 
An seinem unteren Rand sind die eingestellten Geschwindigkeitsrampen für Beschleunigen und Bremsen ersichtlich, wenn diese Funktion verwendet wird [wird sie derzeit nicht!].

Achtung: die am Controller ausgewählten Geschwindigkeiten werden immer direkt an die Lok gesendet. Es ist Aufgabe der Lok, die Beschleunigung (zB. Raketenstart oder Vollbremsung) 
sanft zu gestalten und dadurch Beschädigungen zu vermeiden. Am Controller wird nur die “Wunschgeschwindigkeit” vorgewählt. Daher wird auch die von der Lok gemeldete (echte) 
Geschwindigkeitsstufe als schmaler roter Balken angezeigt, solange sie sich von der vorgewählten “Wunschgeschwindigkeit” unterscheidet.


### Taste "Start" / "Stop"

Alternativ zum Geschwindigkeitsregler kann hier je nach Betriebszustand gestartet oder gestoppt werden. Beim erstmaligen Tippen auf "Start" wird eine Geschwindigkeit von etwa 1/3 
der Maximalgeschwindigkeit gesetzt.


### Taste Richtungswechsel "<" / ">"

Es wird an die Lok nur der Befehl zum Richtungswechsel gesendet. Wie sie den Richtungswechsel umsetzt, bleibt ihr überlassen. 
Das heißt, die Lok-Software muss sich ggf. selbst darum kümmern, vor dem Richtungswechsel abzubremsen (was die atmega-loco-firmware-lokbasis natürlich auch macht).


### Taste Rangieren (ein/aus)

Schaltet den Rangiermodus ein oder aus. Schaltet man ihn ein, wird eine einstellbare Rangiergeschwindigkeit als Maximalgeschwindigkeit gesetzt, sodass die Geschwindigkeit feiner geändert werden kann.


### alle Pause

Alle Loks werden (über udp) aufgefordert, stehenzubleiben und mit allen weiteren Aktionen zu warten, bis der Befehls wider aufgehoben wurde (wenn die Loks diese Funktion unterstützen).


### alle Stop

Alle Loks werden (über udp) aufgefordert, stehenzubleiben und sich unverzüglich auszuschalten (wenn die Loks diese Funktion unterstützen). Wenn sie das ausschalten nicht unterstützen, sollen sie nicht weiterfahren, wenn der Befehl aufgehoben wird.


### Taste Rampe

Startet einen Dialog, über den die Stufe der Geschwindigkeitsrampen für Beschleunigen und Bremsen gewählt werden kann (derzeit ohne Funktion). 


### Taste Trennen

Die Netzwerkverbindung zum aktuell ausgewählten Gerät wird getrennt. Achtung: das Verhalten der Lok nach Verlust der Verbindung ist dabei zu beachten (siehe: Einstellungen: manuell gesteuerte Lok stoppen bei + Einstellungen der Lok).
Je nach Einstellung wird die Lok vor dem Trennen auf Geschwindigkeit 0 gestellt.


### ActionElemente
In den Bereichen links und rechts des Geschwindigkeitsreglers können  neben den bereits vorgegebenen Funktionen diverse frei definierbare Elemente (Macro-Buttons) hinzugefügt werden. 
Links sind die rückgemeldeten Werte für reale Lok-Geschwindigkeit und Schienenspannung vordefiniert.


### Steuerung über Hardwaretasten

Mit Ausnahme des Ein/Aus-Schalters können die vorhandenen Hardware-Tasten am Android-Gerät für die Steuerung konfiguriert werden. Oft sind das nur die Lautstärke-Tasten, die sich aber bei einem Smartphone zur Geschwindigkeitssteuerung verwenden lassen. Auch Tasten von exotischeren Android-Gamepads sollen damit verwendet werden können. 

#### Hardware-Tasten Konfiguration

Derzeit befindet sich die Funktion noch unter Test/Hardkeys. [Sie kommt aber in die Einstellungen/Steuerung]
Hat man die Hardware-Tasten-Konfiguration aufgerufen, ist eine gleichzeitige Steuerung über die Hardware-Tasten deaktiviert. Sobald die Konfiguration wieder verlassen wurde, 
werden die Tasten wieder für die Steuerung freigegeben. Dafür können die Tasten mittels eines Tastendrucks der Konfiguration hinzugefügt werden. Ist die Taste bereits in der 
Konfiguration enthalten, so wird sie orange markiert, sodass man immer weiß, um welche Taste es sich handelt. Per Lang-Klick auf den entsprechenden Tasten-Eintrag können die 
Einstellungen bearbeitet oder gelöscht werden.


#### Tasten-Typen 

Es kann jede Taste mit den folgenden Funktions-Typen belegt werden:

  * Taste (nur eine Funktionsauslösung pro Tastendruck)
  * Taste mit Wiederholfunktion (mehrfache Funktionsauslösung, wenn die Taste länger gedrückt bleibt)
  * Taste mit extra Lang-Klick-Funktion (bei einem langen Druck wird eine andere Funktion ausgelöst als beim kurzen Druck, zB: kurzer Druck: Geschwindigkeit verringern, langer Druck: Stop)
  * Ein/Aus Taste (zwei Funktionen wechseln sich immer ab - 1 Druck: Funktion A, nächster Druck: Funktion B, danach wieder Funktion A...)

#### Tasten-Funktionen

Die Tasten können derzeit mit folgenden Funktionen belegt werden:

  * Start
  * Stop
  * Geschwindigkeit erhöhen
  * Geschwindigkeit verringern
  * alle Pause
  * alle Stop (Notstop)
  * Richtung umkehren
  * Ausführen eines beliebigen Macros (bei Tasten-Typ 2 und 3 natürlich auch 2 verschiedener Macros oder eines Macros und einer anderer Funktion) 


## "Action"-Bereich

In diesem Bereich können ActionElemente (hauptsächlich Knöpfe mit Text oder Bild) erstellt und mit Macros hinterlegt werden. Diese Elemente können jederzeit 
geändert werden, sind [derzeit] aber fix in einem Raster angeordnet. Eine freiere Gestaltung wird  es noch geben. Diese ActionElemente können auch in den Steuerungsbereich 
verschoben werden (links oder rechts der Geschwindigkeitsleiste). Sinnvoll ist das für Funktionen, die jederzeit “griffbereit” sein müssen. Die Macros, die durch Drücken 
dieser Knöpfe ausgeführt werden, sind im Bereich “Macro” vorhanden bzw. müssen dort definiert/editiert werden. Für jedes Action-Element kann festgelegt werden, für welche 
Geräte das Macro nach Tastendruck ausgeführt werden soll (siehe Macro: Zielbereich). 

Änderungen an einem ActionElement: durch einen Lang-Klick auf das Element kann jederzeit das Änderungsmenü (Element ändern/löschen) aufgerufen werden. Der Typ des 
ActionElements kann nicht geändert werden. Dafür muss ein neues Actionelement angelegt werden.

Folgende ActionElement-Typen stehen zur Verfügung:

 * Text
 * Button
 * BildButton [funktioniert noch nicht]
 * Bild [funktioniert noch nicht]
 * on/off Button
 * Daten
 
| Typ  | Funktion                     | 
|------|------------------------------|
| Text | einfacher Text ohne Funktion |
| Button | Standard-Taste (mit Beschriftung), der mit einem Macro belegt wird |
| BildButton | wie Button, nur dass statt dem Text eine Grafik auf dem Button zu sehen ist |
| Bild | einfache Grafik ohne Funktion |
| on/off Button | Button mit unterschiedlichen Macros für das Ein- und Ausschalten |
| Daten | Vom Programm vorgegebene Daten können als Text angezeigt werden (wie zB. die Schienenspannung) |



## "Loks"-Bereich

Es wird eine Liste der Loks angezeigt. Die Zuweisung oder Aufnahme von Lok-Bildern ist vorübergehend deaktiviert worden, bis die Funktionen auf Android 6 angepasst wurden.
Durch das "+" in der Kopfleiste können falls nötig manuell neue Loks angelegt werden (für Wiznet-Loks).


### Lok-Details
Durch einen Klick auf die Lok kommt man zu den Lok-Details. Hier können die Einstellungen und Eigenschaften der bekannten/verwendeten Loks angesehen und [noch nicht vollständig 
implementiert] geändert werden. Die Funktion hängt von der Lok-Software ab.



## "Macro"-Bereich

Hier werden die Macros verwaltet. Zur Auswahl stehen “Macros”, “Ereignisse” und “RFID”.

### Macros

"Macros" sind Gruppen von Befehlen aus dem verwendeten Steuerungsprotokoll (also der Sprache, die zwischen dem Steuerungsgerät und der Lok gesprochen wird). 
Diese Macros kann man im "Action"-Bereich einer Taste zuweisen. 

In den Macros können (beliebig viele) unterschiedliche Befehlsfolgen für unterschiedliche Geräte definiert werden. Vordefiniert ist eine Gerätegruppe: 

  * "Standard": ("für alle anderen") gültig für alle nicht extra namentlich angeführten Geräte (bzw. für alle, falls sonst nichts definiert ist).

Bei der Verwendung des Macros zB. in einem Action-Element muss auch noch angegeben werden, für welchen "Zielbereich" ("Macroscope") das Macro angewendet werden soll.
Zur Auswahl stehen:
  * das aktuell zu steuerndes Gerät
  * ein namentlich genanntes / mehrere namentlich genannte / alle im Macro namentlich aufgeführten Geräte
  * alle bekannten (die sich gemeldet haben, verbunden oder nicht. Nicht-verbundene werden per udp kontaktiert, wenn es der Befehl zuläßt, oder verbunden wenn nötig?)
  * alle verbundenen
  * alle eines Typs / mehrerer Typen
  * alle verbundenen eines Typs / mehrerer Typen

#### Macrobefehle
[siehe: spezielle Macrobefehle](Protokoll-WBcontrol#macro-befehle)

Für die Macros gibt es einige spezielle Befehle für die Ablauf-Steuerung:

 * das Zielgerät für die weiteren Macro-Befehle ändern / wieder auf das ursprüngliche Gerät zurücksetzen
 * warten: eine gewisse Zeit 1-65535 Sekunden [s] oder Millisekunden [ms] oder auf ein bestimmtes Ereignis, das vom Zielgerät gemeldet wird (zB. Stop, Start vorwärts, Start rückwärts, RFID)



### Ereignisse

"Ereignisse" stellt das Steuerungsprogramm zur Verfügung. Sie sind fix im Programm vordefiniert. Anders als bei den Macros können (beliebig viele) unterschiedliche 
Befehlsfolgen für unterschiedliche Ereignis-Quellen (das Gerät, das das Ereignis meldet) definiert werden. Die für die jeweilige Quelle eingetragenen Macro-Befehle 
werden ausgeführt, sobald das Ereignis aufgetreten ist.
Ein wichtiger Unterschied zu einem Macro ist, dass es bei Ereignissen keinen Zielbereich gibt, sondern nur jene Befehle ausgeführt werden, die für das Gerät eingetragen sind, 
die das Ereignis gemeldet hat (die Ereignis-Quelle). In den entsprechenden Befehlen könnten natürlich trotzdem alle möglichen Geräte angesprochen werden (über einen speziellen 
Macro-Befehl). [es sind noch keine sinnvollen Ereignisse vordefiniert. Lok Stop, Start vorwärts, Start rückwärts  ]


### RFIDs

"RFID" sind auch Ereignisse: sie melden, dass die jeweilige Lok soeben ein RFID-Tag empfangen hat (also soeben darübergefahren ist). Diese Ereignisse werden nach ihrem 
gesendeten RFID-Code benannt, können aber jederzeit auf einen beliebigen "sprechenden" Namen umbenannt werden.




## Einstellungen

Die Einstellungen sind in 3 Gruppen gegliedert:

* Netzwerk
* Steuerung
* Display

### Netzwerk

* manuelle Lok-IP: Vorbelegung für die manuelle Verbindungs-Adresse [derzit noch beim Programmstart]. 
* tcp-Port: Port an dem die Loks die tcp-Verbindung vom Steuerungsgerät annehmen
* udp-Port: Port an dem die Geräte auf die udp-Broadcasts lauschen
* udp verwenden: ist diese Funktion nicht angehakt, so werden keine udp-Broadcasts vom Steuerngsgerät gesendet und empfangen
* tcp-Server-Port: Port an dem ein Server die tcp-Verbindung vom Steuerungsgerät annimmt [wird derzeit nicht verwendet]
* Server verwenden: [wird derzeit nicht verwendet]
* verwendetes Netzwerk: Auswahl zwischen verschiedenen Netzwerken [derzeit wird nur WLAN / WIFI unterstützt]
* Programmupdate suchen: hier wird eingestellt, wann das Steuerungsprogramm nach Updates suchen darf (für sich und andere Komponenten)

Standardmäßig wird nach beim Programmstart bzw. nachdem die WLAN-Verbindung hergestellt wurde versucht, die aktuellen Update-Infos aus dem Internet zu laden.
   Zur Auswahl stehen:
   * nicht automatisch suchen
   * nur bei WLAN-Verbindung
   * immer

Es besteht immer auch die Möglichkeit, die Update-Suche manuell anzustoßen.
   
### Steuerung
* Speedstufen Standartwert
* Rangierspeed max. (Standardwert)
* Programmmodus (Normal/Test)
* Gästemodus aktivieren: hier startet man den Gästemodus, bei dem alle "gefährlichen" Programmteile versteckt werden, damit unbedarfte User nichts verkonfigurieren können. Es ist 
dann nur mehr Steuerung, Action und Shutdown aufgerufen werden, bis der Gästemodus über das Schloss-Symbol im Steuerungsbereich wieder verlassen wurde.
* Gästemodus beenden: Auswahl ob das Beenden des Gästemodus mit einer Passwort-Eingabe gesichert werden soll (oder nicht)
* Gästemodus Passwort: Passwort mit dem man den Gästemodus verlassen kann
* manuell gesteuerte Lok stoppen bei

Optionen für "Gästemodus beenden":
* nur mit Schlüssel-Button
* Passworteingabe notwendig


Optionen für "manuell gesteuerte Lok stoppen bei"
Telefonanruf
Schienenspannung zu niedrig
Steuerung ist nicht aktiv
keine Netzwerkverbindung zur Lok


### Display

* Anzeigemodus: es kann ausgewählt werde, ob der Steuerungsbereich links oder rechts angezeigt wird
* Bildschirmaufteilung erzwingen: falls die automatische Bildschirmaufteilung nicht passt, kann hier eine Konfiguration erzwungen werden: 1, 2 oder mehrere Bereiche
* Bildschirmschoner: hier kann konfiguriert werden, ob der Bildschirmschoner bei Inaktivität aktiv sein soll (Standardeinstellung), nur die Helligkeit reduziert werden soll, 
oder ob der Bildschirmschoner deaktiviert werden soll (Achtung: Akku-Verbrauch wird dadurch höher sein!). Diese Konfiguration gilt nur, solange WBcontrol als aktive Anwendung läuft.
* Schriftgröße: die Schriftgrößen im Programm können hier skaliert werden
* Anzeige-Theme: es kann zwischen "weißer Schrift auf dunklem Hintergrund" und "schwarzer Schrift auf hellem Hintergrund" gewählt werden


## "Test"-Bereich
Ist in den Einstellung der Programmmodus Test ausgewählt worden, stehen unter Test noch zusätzliche Funktionen zur Fehlersuche und experimentelle Programm-funktionen zur Verfügung.
Im Test-Modus wird auch wesentlich mehr in den Log geschrieben, sodass es sich empfiehlt, den Test-Modus zu aktivieren, wenn man unter Programm-Abstürzen oder sonstigen Fehl-Funktionen leidet.
Will man weder Fehlern auf die Schliche kommen, noch experimentelle Funktionen ausprobieren, sollte man den Programmmodus "Normal" verwenden (weil durch die Vermeidung unnötiger 
Aktionen eventuell Akkukapazität und Speicherplatz gespart wird).

* Log
* Hardkeys [soll in die Einstellungen kommen]
* nach Online-Update suchen

Des Weiteren finden sich hier noch andere Funktionen, die sich noch im Test-Stadium befinden.

## Hilfe
Der Menüpunkt hat noch keine Funktion.


## Shutdown

Um den Handy-Akku zu schonen kann hier das WBcontrol-System heruntergefahren werden, wenn es nicht benötigt wird.

Grund: Die Hintergrund-Prozesse von WBcontrol laufen weiter, auch wenn man aus WBcontrol aussteigt. Das heißt, auch wenn man ausgestiegen ist, werden im Hintergrund Meldungen 
empfangen und abgearbeitet (auch Macros). Das alles verbraucht natürlich Akku-Leistung. Wird die Wbcontrol-Funktionalität nicht mehr benötigt, können die 
WBcontrol-Hintergrunddienste über “Shutdown” jederzeit beendet werden, sodaß Akku-Ladung gespart wird. Über die Taste Restart kann das WBcontrol-System jederzeit wieder 
gestartet werden.

Dass die WBcontrol-Hintergrund-Prozesse laufen, ist auch durch das Lok-Symbol in der Android-Statusleiste zu sehen, falls das Programm nicht läuft. Wenn man die Benachrichtigung öffnet, 
kann man mit einem Tippen darauf ebenfalls einen Shutdown der Hintergrund-Prozesse auslösen.


## Sprachen
Von WBcontrol werden 2 Sprachen unterstützt: Deutsch und Englisch

Ist Android auf Deutsch eingestellt, so verwendet WBcontrol ebenfalls deutsche Texte. Läuft Android unter einer anderen Sprache, so verwendet WBcontrol englische Texte.
[Die Texte für beide Sprachen sind allerdings noch nicht vollständig!] Eine von der Android-Spracheinstellung unabhängige Wahl der Sprache ist nicht möglich!


## Files

### Datenbank

In der Datenbank sind alle Einstellungen und sonstigen Daten gespeichert. Ein Zugriff darauf ist nicht notwendig. Es wird aber eine Export- und Sicherungsfunktion über das Netzwerk geben.

### Logfile

Im Logfile werden je nach Programm-Modus (Normal/Test) Ablauf und Fehlerinformationen abgelegt. Bei Problemen ist das Logfile zur Fehlersuche hilfreich 
und sollte mit der Beschwerde mitgeschickt werden.

Je nach Android-Version kann sich das Logfile in unterschiedlichen Verzeichnissen befinden. 

| Android Version     | Verzeichnis |
|---------------------|-------------|
| bis 2.1.x (API < 8) | /sdcard/wbcontrol |
| ab 2.2.x            | /storage/emulated/0/Android/data/wb.control/files/Download |





## Kommunikation

### Netzwerk

WBcontrol ist derzeit so aufgebaut, dass die Netzwerkfunktionalität ausschließlich WLAN mit IPv4 verwendet. Als Protokolle werden TCP und (optional) UDP verwendet. 
Andere Netzwerkfunktionalitäten werden für die Zukunft nicht ausgeschlossen, sind aber derzeit nicht implementiert (Verbindungen über Mobilfunk-Internet mit VPN, IPv6). 
Für UDP-Kommunikation werden fix Broadcasts an die Adresse x.x.x.255 des lokalen Netzwerkes durchgeführt (andere Konfigurationen könnten nötig sein - zB. größeres lokales Subnetz).
Der anfallende Netzwerkverkehr ist minimal. 

 * Es werden alle 125ms (8x pro Sekunde) Geschwindigkeitsänderungen und Verbindungs-Check-Meldungen ("&lt;alive&gt;") zur Lok übertragen. Auch wenn man wie wild mit dem Finger über 
   die Geschwindigkeitsleiste schrubbt, wird nicht mehr gesendet!
 * Status-Rückmeldungen von der Lok (reale Geschwindigkeit, Spannungs-Messungen) werden sekündlich rückgemeldet [kann sich noch ändern -> Geschwindigkeitsrückmeldung könnte erhöht werden]
 * alle anderen Befehle (inkl. &lt;stop&gt;) werden mit einer max. Verzögerung von 50ms verschickt (da sie nicht gehäuft auftreten)

Es wird im derzeitigen Zustand außer für die Update-Funktion der Programmstände [siehe dort] keine Internet-Kommunikation benötigt. Das Programm telefoniert NICHT nach Hause!


### WBahn-Protokoll

#### Kommunikationsarten

  * udp: udp-Broadcast an alle (Identifikations- und Notfall-Meldungen)
  * tcp: tcp-Verbindung zwischen 2 Geräten (für die Lok-Steuerung)
  
#### Einschränkungen
  * Mit gewissen WLAN-Modulen wie dem Wiznet Wiz610wi ist immer nur eine tcp-Verbindung gleichzeitig möglich
  * gleichzeitiger udp-Empfang ist beim Wiznet-Modul möglich. Senden erst dann (je nach Konfiguration - Modus:Server&Client), wenn über udp etwas empfangen wurde (gesendet wird dann an die Adresse, von der man zuletzt empfangen hat (x.x.x.255 als Gegenstelle lässt sich nicht einstellen).
  
  
#### Verbindungsvorgang

Identifikationsmeldung &lt;iam:typ:name&gt;

Alle Geräte senden (sofern sie dazu in der Lage sind) beim Programmstart einmalig per udp-Broadcast an alle die Identifikationsmeldung &lt;iam:typ:name&gt;, damit sie von anderne Geräten identifiziert werden können.
Die Loks wiederholen diese Meldung in ihrer Wartephase regelmäßig (alle 10s beim Raspilokserver) solange sie mit keinem Steuerungsgerät verbunden sind. Somit tauchen aufs Gleis gestellte Loks automatisch in der Lok-Liste des Steuerungsgerätes auf (auch, wenn sie dem Steuerungsgerät bisher noch nicht bekannt waren)
Der Raspilokserver hat dieses Verhalten eingebaut. Beim Wiznet Wiz610wi könnte diese udp-Identifikationsmeldung auch "getrickst" werden - es wurde aber in den Softwarestand nicht eingebaut. Daher gibt es beim Wiznet WLAN-Modul kein autoamtisches Auftauchen der Lok.

Diese Funktion ist besonders wichtig und sollte überall eingebaut werden (mit Ausnahme der Altlast Wiznet), da man bei der Lok-Steuerung nicht mit IP-Adressen herumfummeln soll!
Für Wiznet-Loks gibt es die Möglichkeit, sie manuell mit der IP-Adresse anzulegen.

Wurde vom Steuerungsgerät eine tcp-Verbindung zur Lok aufgebaut, wird vom Steuerungsgerät mehrmals pro Sekunde eine &lt;alive&gt; Meldung an die Lok gesendet, sodass die Lok sofort erkennt, 
falls die Verbindung nicht mehr besteht. Abhängig vom "alive"-Timeout wird die Lok dann gestoppt, wenn die &lt;alive&gt;-Meldungen weiterhin ausbleiben.
Das Steuerungsgerät erhält zumindest sekündlich Meldungen von der Lok und sperrt die Steuerungstasten, wenn die Lokverbindung nicht vorhanden ist (während versucht wird, die Verbindung wieder aufzubauen).

Eine Belegt-Meldung einer Lok für andere Steuerungsgeräte (damit die Lok nicht mehr als verfügbar angezeigt wird) ist nicht implementiert, kann aber noch eingeführt werden. Beim Raspilokserver kann eine bestehende Verbindung aber ohnehin nicht gekarpert werden, aber beim wiznet könnte es möglich sein (?)
Die Übergabe einer Lok an ein anderes Steuerungsgerät (sinnvoll zB. für Gäste) wird es vermutlich auch irgendwann geben.

Das Trennen der Verbindung wird einer Lok mit der "&lt;bye&gt;" Meldung signalisiert. Danach geht die Lok wieder in die Wartephase über und sendet regelmäßig ihre Identifikationsmeldung über udp. 
Wurde die Verbindung während der Fahrt getrennt, greift auch hier das "alive"-Timeout und die Lok bleibt stehen.

#### Befehle

siehe: [Befehle zur Steuerung](Protokoll-WBcontrol#befehle-zur-steuerung)


## Internet-Update
Das Programm ist in der Lage, nach Updates zu suchen und diese auch zu installieren, sofern das Gerät Internet-Zugriff hat. Das Programm sucht nach Programmstart bzw. nach Herstellung einer WLAN-Verbindung automatisch nach den Update-Infomationen im Internet. Dieses Verhalten kann in den Einstellungen konfiguriert (eingeschränkt) werden.

Zur Auswahl für die Konfiguration steht:
   * nicht automatisch suchen (die Suche kann im Test-Menü immer noch manuell angestoßen werden)
   * nur bei WLAN-Verbindung: es wird nur bei einer bestehenden WLAN-Verbindung gesucht, aber nicht über eine Mobilfunk-Verbindung
   * immer: falls irgendeine Verbindung besteht (auch Mobilfunk), wird nach Updates gesucht

Die gespeicherten Daten (Einstellungen, Action Elemente, Macros, manuell angelegte Loks..) bleiben beim Update erhalten. Wird das Programm über die Android-Einstellungen/Apps entfernt, so werden auch die Daten gelöscht!
   
Es ist geplant, dass zukünftig auch Updates (Firmware) für Loks und etwaige andere Komponenten über das Programm verwaltet und durchgeführt werden können.



## Kompatibilität Android Versionen

Das Programm sollte mit allen Versionen ab Android 2.1 laufen. Es wurde mit folgenden Versionen ausführlich getestet: 4.2.2, 4.4, 5.0, 5.1 und 6.0.1

Bei älteren Versionen (unter Android 4.0) kann es sein, dass nicht alle Programm-Funktionen zur Verfügung stehen. Die Lok-Steuerung selbst sollte aber mit allen Versionen 
ab Android 2.1 laufen (wurde aber mangels Geräten nur mit dem Emulator getestet).

Die integrierte Update-Funktion steht zB. ab Android 2.3 zur Verfügung.


