#Ledcontroller PCA9622 Adapterboard PLED01


Das PLED01 ist ein Breakout-Board für den LED-Treiber IC NXP PCA9622. Das Modul stammt von [Display3000](http://www.shop.display3000.com/). ACHTUNG: im Display3000 [Modul Handbuch](http://www.shop.display3000.com/media/docs/manual-pled01---de-1.0.pdf) ist die I2C-Adresse des Moduls falsch angegeben! Die richtige Adresse lautet: 0Eh (14). 

## Externe Infos
* [Display 3000 Produktseite](http://www.shop.display3000.com/elektronikmodule/h-bruecken-_-treiber/i_c-16-kanal-led-treibermodul-fuer-bis-zu-~-300-le.html)
* [Modul Handbuch](http://www.shop.display3000.com/media/docs/manual-pled01---de-1.0.pdf)
* PCA9622 [Datenblatt] (http://www.nxp.com/documents/data_sheet/PCA9622.pdf)

## Die Einzelheiten im Detail
* [[Übersicht Funktionen PCA9622|PLED01 Funktionen]]
* [[PLED01 anschließen|PLED01 Anschluss]]
* [[PLED01 Steuerung per i2cset|PLED01 Steuerung per i2cset]]
* [[PLED01 Steuerung per Python|PLED01 Steuerung per Python]]
* [[PLED01 Steuerung per C Programm|PLED01 Steuerung per C Programm]]

### Voraussetzungen am Raspberry Pi

In den folgenden Links ist schön beschrieben, wie man I2C im Raspbian-Linux aktiviert:
* http://quick2wire.com/articles/physical-python-part-1/ 
* https://learn.adafruit.com/adafruit-16-channel-servo-driver-with-raspberry-pi/configuring-your-pi-for-i2c
* Das Paket i2c-tools muss installiert werden: `apt-get install i2c-tools`
