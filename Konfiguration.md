# Konfiguration

Man kann die Konfiguration der Vogelscheuche über die Datei `vogelscheucheConfig.yaml` anpassen. Diese Datei wird beim Starten der Vogelscheuche gelesen und die Einstellungen werden entsprechend übernommen.

## Beispiel Konfiguration

```yaml
# Detection settings
yolo_model_path: ./resources/yolov8n.hef
resnet_model_path: ./resources/resnet_v1_18.hef
class_names_path: ./resources/imagenet_names.json

# Algorithm settings
heronscore_threshold: 20

# Alarm settings
max_frames: 10
activation_threshold: 3

# PIR settings
PIR_Timeout: 10

# Debug settings
debug_mode: False
output_dir: detected_objects

# GPIO settings
PIR_PIN: 23
SIRENE_PIN: 24
```

## Erklärung der Einstellungen

### Detection settings

- `yolo_model_path`: Pfad zum YOLO Modell
- `resnet_model_path`: Pfad zum ResNet Modell
- `class_names_path`: Pfad zur JSON Datei mit den Klassennamen

### Algorithm settings

- `heronscore_threshold`: Schwellwert für den Heron Score

### Alarm settings

- `max_frames`: Das Maximum für den Alarm_counter
- `activation_threshold`: Schwellwert für die Aktivierung des Alarms

### PIR settings

- `PIR_Timeout`: Zeit in Sekunden, die der Algorithmus läuft, nachdem der PIR Sensor ausgelöst wurde

### Debug settings

- `debug_mode`: Debug Modus aktivieren
- `output_dir`: Ordner für die Ausgabe der erkannten Objekte

### GPIO settings

- `PIR_PIN`: GPIO Pin für den PIR Sensor
- `SIRENE_PIN`: GPIO Pin für die Sirene