Der ULN2303 besitzt 8 Eingänge und 8 Ausgänge. Der Chip benötigt keine eigene Spannungsversorgung.
Die Eingänge können mit einer Spannung von 2,5 - 5,0 Volt und 0,5 - 2 mA pro Eingang betrieben werden. Sie sind damit sowohl am Raspberry Pi (3,3V) und am ATMega (5,0 V) nutzbar.
Die Ausgänge verkraften eine Spannung bis 50 Volt mit max. 500mA Dauerstrom pro Kanal. Kurzfristig sind 600 mA zulässig.
Anschaltung:
Die Eingänge (0-7) werden an den Mikrocontroller bspw. Atmega 2561 angeschlossen. 
Die Ausgänge (0-7) werden an die Masse-Anschlüsse angeschlossen. Diese Besonderheit erlaubt die gleichzeitige Schaltung von Verbrauchern mit unterschiedlichen Spannungen z.B. 1x Relais mit 12V, 2x Relais mit 24V und 5x Lampen mit 3,3 Volt.


