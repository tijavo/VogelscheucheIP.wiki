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

Es werden mehrere Bilder genommen, um sicherzustellen, dass das Objekt nicht nur ein Artefakt ist.

## Alarm

Der Alarm aktiviert erst ein blinken der LEDs und nach einer gewissen Zeit wird die Sirene abgespielt, falls der Reiher weiterhin entdeckt wird.
