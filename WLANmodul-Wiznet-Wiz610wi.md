
![Wiznet Front](https://github.com/ip-rail/wiki/blob/master/images/wlc-modules/wiznet-front-sml.jpg)
![Wiznet Rückseite](https://github.com/ip-rail/wiki/blob/master/images/wlc-modules/wiznet-back-sml.jpg)

Das ursprüngliche WLAN-Modul des WLANcroc-Projekts. Das Adapterboard P021 ist von [Display3000](http://www.shop.display3000.com/). Achtung: vom Adapterboard existieren mehrere unterschiedliche Versionen!

# Externe Infos
* [Offizielle Produktseite Wiznet](http://old.wiznet.co.kr/Sub_Modules/en/product/Product_Detail.asp?cate1=&cate2=&cate3=&pid=1020)
* [Firmware Update Wiznet](http://old.wiznet.co.kr/Sub_Modules/en/product/product_detail.asp?Refid=729&page=1&cate1=&cate2=&cate3=&pid=1020&cType=2)
* ACHTUNG: Auf der aktuellen Website des Herstellers sind keine Informationen oder Downloads zum Wiz610wi mehr zu finden. Die [alte Website](http://old.wiznet.co.kr) war beim letzten Check noch online. Das wird aber vermutlich nicht ewig so bleiben!
* [Display 3000 Produktseite wiz610wi + Adapterboard] (http://www.shop.display3000.com/elektronikmodule/wiznet-wiz610wi-wlan-wifi-adapterplatine.html)
* [Modul Handbuch - gekürzte Version] (http://www.shop.display3000.com/media/docs/manual-p021-wiz610.pdf) (das vollständige Handbuch gibt es nur für Käufer)
#Ansteuerung 

* HW_Trigger: Umschaltung Daten / Konfigurationsmodus (funktioniert mit der neuesten Firmware aber auch per Software-Umschaltung). Das HW_Trigger Signal ist auf allen Varianten des Adapterboards mit einem Pullup-Widerstand auf HIGH gelegt. Daher muss das Signal nicht verbunden werden.

* RESET: ist kein echter Reset! Der Pin hat 2 Funktionen: ein kurzer HIGH-Impuls soll das Modul überreden, einen Neustart durchzuführen. Dauert der IMPULS > 3 Sekunden, wird ein "Factory Reset" ausgeführt - also ein Rücksetzen auf die Standardeinstellungen - das vom MC aus auszuführen, ist wenig sinnvoll (dann ist ohnehin eine komplette Neukonfiguration fällig, das will man ungern “im Feld” machen). Reagiert das Wiznet-Modul noch, kann es über den ”<WR>” Befehl neu gestartet werden. Reagiert es nicht mehr, muss man ihm ohnehin die Versorgung kappen, da es die Reset-Anforderung nicht mehr ausführen kann. Angesichte dessen und des zickigen Startverhaltens sollte man das Wiznet gleich extra vom MC aus über einen kleinen FET einschalten, dann hätte man das Modul ein bisschen besser im Griff.

Die beiden Wiznet-Funktionen müssen also nicht verdrahtet werden.



# Kommandos für die Serielle Schnittstelle

## S/W Trigger Function
Mit der Firmware v1.2.5 wurde eine Möglichkeit geschaffen, softwaremäßig zwischen Daten- und Befehlsmodus umzuschaltet. Bisher ging das nur hardwaremäßig über den "H/W Trigger"-Pin. Die Befehle für den S/W Trigger funktionieren folgendermaßen: Der String "<+++>" im Datenmodus gesendet, bewirkt die Umschaltung auf den Befehlsmodus, in dem man die ganzen im Handbuch aufgelisteten Konfigurations-Befehle über die serielle Verbindung verwenden kann. Mit dem Befehl "\<ATDT>" beendet man den Befehlsmodus und wechselt wieder zum Datenmodus zurück. Es ist bei den Tests aufgefallen, dass es einige Befehle gibt, nach denen automatisch in den Datenmodus zurück gewechselt wird - was man natürlich nicht sofort merkt, wenn man es nicht weiß. Aufgetreten ist dieses Phänomen nach den Befehlen für die Änderung der SSID und der WLAN-Verschlüsselung. Vermutlich wird nach diesen Befehlen (mehr oder weniger) ein Wiznet-Neustart durchgeführt.

## Umschaltung zwischen Client- und AP-Modus
### Umschaltung Client -> AP

1. Mode auf AP ändern: \<GO0>
2. SSID ändern: \<GSmeineWiznetSSID>

### Umschaltung AP -> Client

1. Mode auf Client ändern: \<GO3>
2. SSID: \<GSmeineRouterSSID> (danach ist ein neues <+++> fällig)
3. WLAN-Security umstellen: zB. <GU7_4_2_0_0_meinWLANpasswort> (Details siehe Handbuch bzw. [WIZ610wi_UG_Serial_Security_Configuration_V100E.pdf](http://wiznet.co.kr/UpLoad_Files/ReferenceFiles/WIZ610wi_UG_Serial_Security_Configuration_V100E.pdf)
