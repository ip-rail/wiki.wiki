# Verbindungen am H-Brücken-Modul PHB01

![](https://github.com/ip-rail/wiki/blob/master/images/wlc-modules/PHB01_conn.png)


## Steuersignale

* Zur Steuerung des Motors müssen vom Mikrocontroller die 3 Steuersignale Richtung, PWM und Reset und das gemeinsame Bezugspotential GND (0V) verbunden werden.

* Damit mögliche Fehlerzustände erkannt werden können, werden auch noch die beiden Fehler-Pins mit dem Microcontroller verbunden. Die Steuerung würde auch ohne diese beiden Verbindungen funktionieren. Der Mikrocontroller verlangt ein GND Potential an seinen beiden Fehler-Eingängen, sonst schaltet er die H-Brücke ab. Daher dürfen die die Eingänge nicht unbeschalten bleiben.

## Motor

* Die H-Brücke bezieht ihre Versorgungsspannung (V+) aus der gleichgerichteten Schienenspannung (man weiß daher, wo die bis zu 24V sind und wo GND ist).

* Der Motor wird zwischen A und B angeschlossen. Bei 2-motorigen Loks ist darauf zu achten, dass beide Motoren zwischen A und B so angeschlossen sind, dass die Drehrichtung gleich ist.

* Zwischen V+ und GND sowie zwischen A und B können (besonders im Problemfall) größere Ströme im Berech von mehren Ampere fließen. Daher sollten für diese Leitungen größere Kabel-Querschnitte (mindestens 0,5mm² oder 0,7mm²) verwendet werden.


## Sonstiges

* Elko einlöten nicht vergessen! (siehe [Modul Handbuch](http://www.shop.display3000.com/media/docs/manual-phb01-02_v2.01.pdf) - unbedingt lesen!)
* Bei Anschluss des Motors auf den kleinen Kondensator achten, der genau vor den Anschlüssen A und B sehr ungünstig plaziert ist! Dort darf zwischen Kondensatoranschlüssen und Motorleitungen keine Verbindung entstehen. Auch das ist im Modul-Handbuch gut beschrieben!

