Das P017B-Board ist das einzige original-WLANcroc Modul, das sich 1:1 auf einen der 10poligen Stecker des [[Mikrocontrollermoduls UC02 (ATMega2561)|UC02]] verbinden läßt. Diese Gelegenheit sollte man nutzen!

Der ULN2303 besitzt 8 Eingänge und 8 Ausgänge. Der Chip benötigt keine eigene Spannungsversorgung.
Die Eingänge können mit einer Spannung von 2,5 - 5,0 Volt und 0,5 - 2 mA pro Eingang betrieben werden. Sie sind damit sowohl am Raspberry Pi (3,3V) und am ATMega (5,0 V) nutzbar.
Die Ausgänge verkraften eine Spannung bis 50 Volt mit max. 500mA Dauerstrom pro Kanal. Kurzfristig sind 600 mA zulässig.
Die Dauerbelastung des gesamten Chips ist in der Praxis jedoch niedriger anzusetzen.
Je mehr Kanäle gleichzeitig dauerhaft Strom aufnehmen, desto niedriger ist die zulässige
Stromaufnahme des einzelnen Kanals, um den Chip nicht zu beschädigen. 
Bspw. bei gleichzeitig 2 Kanälen sind je 480mA dauerhaft, bei 4 Kanälen sind je ca. 260 mA dauerhaft und bei 
8 Kanälen sind je ca. 130mA dauerhaft zulässig.

Anschaltung:
Die Eingänge (0-7) werden an den Mikrocontroller bspw. Atmega 2561 angeschlossen. 
Die Ausgänge (0-7) werden an die Masse-Anschlüsse der Verbraucher angeschlossen. Diese Besonderheit erlaubt die gleichzeitige Schaltung von Verbrauchern mit unterschiedlichen Spannungen z.B. 1x Relais mit 12V, 2x Relais mit 24V und 5x Lampen mit 3,3 Volt.
Verbraucher wie Relais und Motoren erzeugen hohe Induktionsspannungen beim (Aus-)Schaltvorgang. Damit diese Spannung keinen Schaden anrichtet, befindet sich auf dem Modul ein zusätzlicher Anschluss an eine Freilaufdiode. Wenn man nun beispielsweise ein Relais an das Board anschließt, so wird der Masseanschluss des Relais an einen der Board-Ausgänge angeschlossen. Die Versorgungsspannung des Relais mit dem Relais UND zusätzlich mit dem Freilaufdioden-Anschluss verbunden.




