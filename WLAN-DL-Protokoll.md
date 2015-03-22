Das WLAN DL Protokoll der originalen WLANcroc Steuerung. Das hier ist nur die Zusammenfassung der in den beteiligten Foren veröffentlichten Informationen, aber keine vollständige oder offizielle Auflistung! Das Protokoll wird daher im Nachfolgeprojekt nicht verwendet. Ausnahme: Die Steuerungsprogramme können natürlich multiprotokollfähig gemacht werden, sodass man auch Original-WLANcroc-System damit steuern kann.

## Befehle

* v255: VORWÄRTS auf Stufe 255
* r255: die Motoren beschleunigen rückwärts auf Stufe 255
* b: Bremsen (also STOP). Dafür kann aber auch v0 verwendet werden.
* r3: r steht nun für eine ausgewählte Rampe ("Steilheit" der Beschleunigung)
* h200: ~200* (1/100) Sekunden (= ~ 2 Sekunden) in dem vorherigen Zustand (bestimmt durch den Befehl von zuvor) "verharrt" (="WARTEPHASE")
* ln: (n=0 bis 7): damit wird der Pin n des Ports C am Mikrocontroller umgeschalten (an oder aus), für Licht usw.

## Sonstige Werte
* 256 Geschwindigkeits-Stufen: 0 - 255
* 10 Rampen: (oder 11) 0-10 (oder 0-9)??

## Anwendung der Befehle
Die Befehle können zu sinnvollen Gruppen zusammengefaßt werden, die dann zusammen interpretiert werden: zB. "v195r3h200" bedeutet, dass die Lok auf Geschwindigkeitsstufe 195 beschleunigt. Die Beschleunigung dabei wird durch Rampe 3 definiert. Zuvor wird aber 2 Sekunden noch im bisherigen Zustand verharrt.

## Test mit NET-IO (womöglich nicht mehr aktuell)
* i19 muss als erster Befehl nach Verbindungsaufbau gesendet werden, sonst funktioniert die Steuerung nicht (in der Terminalkonfiguration ist "i19 1" zu sehen
* v0 r9  NOTSTOP bei WLAN_DL (anderswo ist wieder "b" zu sehen)
* Rampe r1: abrupte Änderung, r16000 ganz langsame Änderung
* Nach dem Start arbeitet die Lok-Software im NET-IO- Output Mode. Dabei wird der empfangene Befehl an NETIO zurückgesendet (das wurde von NET-IO verlangt). Durch das Senden des Zeichens "\*" kann man in den alten Modus umschalten, in dem Debug-Informationen ausgegeben werden. Durch ein weiteres Senden von "\*" kommt man wieder in den NET-IO Modus und so weiter.
* Befehle müssen mit "\n" (0d hex) abgeschlossen werden (ist wg. NetIO jetzt so eingestellt). Früher wurde \r verwendet.







