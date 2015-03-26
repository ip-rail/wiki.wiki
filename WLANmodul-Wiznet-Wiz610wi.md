Das ursprünglich WLAN-Modul des WLANcroc-Projekts

# Infos
* [Offizielle Produktseite](http://www.wiznet.co.kr/Sub_Modules/en/product/Product_Detail.asp?cate1=&cate2=&cate3=&pid=1020)
* [Firmware Update](http://www.wiznet.co.kr/Sub_Modules/en/product/product_detail.asp?Refid=729&page=1&cate1=&cate2=&cate3=&pid=1020&cType=2)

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
3. WLAN-Security umstellen: zB. <GU7_4_2_0_0_meinWLANpasswort> (Datails siehe Handbuch bzw. [WIZ610wi_UG_Serial_Security_Configuration_V100E.pdf](http://wiznet.co.kr/UpLoad_Files/ReferenceFiles/WIZ610wi_UG_Serial_Security_Configuration_V100E.pdf)

"<ATDT>"