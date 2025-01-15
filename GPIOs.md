# GPIOs

## GPIO Connections

| GPIO | Funktion |
| --- | --- |
| 23 | PIR-Sensor |
| 24 | Sirene |

## GPIO ansteuern

Die GPIOs können über die Python Bibliothek `gpiod` angesteuert werden. 
Da wir einen Raspberry Pi 5 benutzen, kann die Bibliothek `RPi.GPIO` nicht benutzt werden.

Beispiel für die Sirene:

```python
chip = gpiod.Chip('gpiochip4') # GPIO Chip
self.sirene_line = chip.get_line(SIRENE_PIN) # Sirene Pin
self.sirene_line.request(consumer='vogelscheucheAlarm', type=gpiod.LINE_REQ_DIR_OUT) # Sirene als Ausgang
self.sirene_line.set_value(1) # Sirene an
self.sirene_line.set_value(0) # Sirene aus
``` 

Beispiel für den PIR Sensor:

```python
 gpiod_chip = gpiod.Chip('gpiochip0') # GPIO Chip
pir_line = gpiod_chip.get_line(PIR_PIN) # PIR Pin
pir_line.request(consumer='PIR', type=gpiod.LINE_REQ_DIR_IN) # PIR als Eingang
pir_line.get_value() # PIR Wert auslesen
```