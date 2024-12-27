# Models benutzen

Es gibt wie beim [[Model Konvertieren]] ein Tutorial von Hailo.
Dort wird erklärt wie man ein konvertiertes Model auf dem Prozessor benutzen kann.
Dafür muss man HailoRT installiert haben. Auf dem Raspberry Pi ist das schon in dem Virtual Environment installiert.

Auf dem Pi kann das Tutorial mit folgendem Befehl gestartet werden:
```bash
hailo tutorial
```

In dem Docker Container kann das Tutorial auch gestartet werden:
```bash
hailort tutorial
```

Das Tutorial beinhaltet, wie man asynchron und synchron ein oder mehrere Models ausführt.

In unserem Code kann man sehen, wie wir die Models benutzen. 

## Model preprocessing

Models haben genaue Eingabe Parameter. Diese müssen vorher angepasst werden.
Beispielsweise kann unsere Objekterkennung nur auf Bilder die 640x640 Pixel groß sind angewendet werden.
Dafür muss das Bild vorher auf die richtige Größe skaliert werden.
Wir benutzen dafür Image von Pillow, es gibt aber auch andere Möglichkeiten wie OpenCV.

## Model postprocessing

Nachdem das Model die Ergebnisse zurückgegeben hat, müssen diese noch verarbeitet werden.
Die Ergebnisse sind von Model zu Model unterschiedlich. 
Ein Resnet Modell gibt eine Liste von Wahrscheinlichkeiten zurück, ein Yolo Modell gibt eine Liste von Objekten zurück.
Diese müssen noch in eine lesbare Form gebracht werden.

Für das Resnet Model zur Klassifizierung, ist das Ergebnis ein Array mit dem Wahrscheinlichkeiten für jede Klasse.
Unser Code gibt von den 3 höchsten Wahrscheinlichkeiten den Klassenname, die Wahrscheinlichkeit und den Klassenindex zurück.
