# Funktionsweise

## PIR Sensor

Wenn der PIR Sensor eine Bewegung erkennt, dann wird die Bilderkennung für eine eingestellte Zeit aktiviert.

## Bilderkennung

Wenn die Bilderkennung aktiviert wird, dann wird
- die Kamera gestartet
- ein Bild aufgenommen
- Objekte im Bild erkannt
- Objekte klassifiziert
- Top 3 Klassen von Objekten ermittelt
- Falls die Klassen 'Heron' (Fischreiher) oder 'crane' (Kranich) sind und die Confidence den Schwellwert überschreitet, dann bekommt der Alarm-counter +1.
- Bei jedem Bild wo kein Reiher erkannt wird, bekommt der Alarm-counter -1.


## Alarm

Der Alarm (Sirene) aktiviert sich, wenn der Alarm-counter den eingestellten Schwellwert überschreitet. Default ist der Schwellwert auf 3 eingestellt.

## Ablaufplan
Hier ist ein vereinfachter Ablaufplan

![StateMachine](https://github.com/user-attachments/assets/7dc65343-66e6-4d1e-bedb-52bcb3f8f708)

