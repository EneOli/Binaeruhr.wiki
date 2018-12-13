Digital /Binäruhr
Die Digitaluhr wird durch einen Mikrocontroller gesteuert, der gleichzeitig auch die Binärdarstellung übernimmt. 
Aufbau der Uhr


                                               





Die Uhrzeit wird durch eine Quarzuhr vorgegeben, die vom Mikrocontroller abgefragt wird. Zweimal am Tag wird die Zeit mit der Internetzeit abgeglichen um immer die genaue Uhrzeit anzuzeigen. Die Internetzeit wird durch das WLAN-Modul abgefragt und in der Quartzuhr gespeichert.
Technisches:
Um alle Ziffern anzeigen zu können würde man 48 Leitungen benötigen. Bei dem hier verwendeten Prinzip benötigt man nur drei Leitungen zum Steuern und dann natürlich jeweils acht Leitungen die die Leuchtdioden der Anzeige ansteuern. Dies funktioniert durch eine Seriell/Parallelwandlung. Die Information welche Segmente leuchten sollen wird nacheinander weitergegeben. Ist die Information vollständig für alle 6 Anzeigen durchgelaufen so wird die Information für die Anzeige freigegeben und die passenden Zahlen werden dargestellt.





                          1  1  0 1 0 1 0 1          0  1  1  0  0  0  0                1  1  0  1  1 0  1      


Während der Pausen leuchten die Dioden übrigens grün 
Die Leuchtdioden zeigen gleichzeitig die Zeit im Binärformat an (Zweiersystem). Die Reihen haben also von unten nach oben die Werte 1, 2, 4 und 8. Die einzelnen Ziffern werden also wie folgt dargestellt:





           0 1  2  3  4  5  6  7  8  9 
Man addiert also jeweils die Werte der leuchtenden Dioden in einer Spalte und erhält die dargestellte Ziffer.
Beispiel:
8
4
2
1

  1+0+0+0  0+2+0+0  1+0+4+0  1+0+0+8  0+0+4+0  1+2+4+0
=   1         2        5        9        4        7
Es wird also 12:59:47 Sekunden dargestellt.