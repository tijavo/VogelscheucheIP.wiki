# Funktionsweise

## PIR Sensor

Wenn der PIR Sensor eine Bewegung erkennt, dann wird die Bilderkennung aktiviert.

## Bilderkennung

Wenn die Bilderkennung aktiviert wird, dann wird
- die Kamera gestartet
- ein Bild aufgenommen
- Objekte im Bild erkannt
- Objekte klassifiziert
- Top 3 Klassen von Objekten ermittelt
- Falls die Klassen 'Heron' (Fischreiher) oder 'crane' (Kranich) sind und die Confidence den Schwellwert überschreitet, dann wird ein Alarm ausgelöst.

## Alarm

Der Alarm wird durch die Sirene ausgelöst.
