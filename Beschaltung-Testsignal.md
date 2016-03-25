Um zu sehen, ob die Software im Mikrocontroller-Modul UC02 ordnungsgemäß ihren Dienst verrichtet, sollte man in der Testphase das von der Lok-Software bereitgestellte [Testsignal](Funktionen-Lokbasis#testsignal) nutzen und zB. mit einer LED beschalten. Das kann über ein kleines Steckbrettchen erfolgen, da man diese Funktion später nicht mehr benötigen wird. Zu Beginn ist sie jedoch nützlich, um schnell zu erkennen, dass die Lok-Software nicht läuft.

![](https://github.com/ip-rail/wiki/blob/master/images/instructions/testsignal.png)

Der MC im Bild ist nur symbolisch dargestellt und entspricht nicht dem ATMega2561 am UC02! Ob der widerstand in der Leitung vor oder nach der LED liegt, ist für seine Funktion nicht relevant. 


## Berechnung Vorwiderstand

Zu beachten ist, dass die Ausgänge des Mikrocontrollers ATMega2561 nur mit ca. 10mA belastet werden dürfen. Der Strom muss also über einen Vorwiderstand begrenzt werden - was für den Betreib einer LED sowieso nötig ist.

Über das legendäre [ohmsche Gesetz](https://de.wikipedia.org/wiki/Ohmsches_Gesetz) läßt sich leicht ausrechnen, wie groß der Vorwiderstand der LED sein muss:

Widerstand = Spannung : Strom

R = U : I = (Versorgungsspannung - Spannungabfall an der LED) : Strom der durch die LED fließen soll

Versorgungsspannung ist sinnvollerweise 5V     

Spannungabfall an der LED (sollte bekannt sein, kann man messen, wenn es nicht bekannt ist - dabei einen ausreichenden Vorwiderstand nicht vergessen). Für eine typische rote LED kann man 2V annehmen.     

Strom der durch die LED fließen soll: sollte bekannt sein. In unserem Fall darf der Strom aber wg. des MCs max. 10mA sein! Falls die LED selbst noch weniger Strom verträgt (zB. Mini/SMD-LEDs), so muss natürlich der Strom entsprechend geringer gewählt werden. Im Falle einer normalen 5mm LED (die mit max. 20mA belastet werden darf), ist 10mA ein brauchbarer Wert.    

R = (5V - 2V) : 0,01A = 300Ω

Der Widerstand muss also in diesem Fall mindestens einen Wert von 300Ω haben. Das wären zB. die Widerstände mit 330Ω, 390Ω oder 470Ω.


