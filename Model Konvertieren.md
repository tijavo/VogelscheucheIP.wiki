# Konvertierung eines Modells

Um ein Model auf dem Raspberry Pi zu benutzen, muss es in ein .hef Format konvertiert werden. 

Dafür wird Hailo Dataflow Compiler (DFC) benutzt. 
DFC kann <ins>**nicht**</ins> auf dem Raspberry Pi ausgeführt werden.
Es muss auf einem Linux-System (vielleicht klappt WSL) ausgeführt werden.
Dazu wird eine NVIDIA Grafikkarte benötigt und ganz bestimmte CUDA und CUDNN Treiber.
Die genauen Anforderungen sind auf der Hailo Website zu finden.

Nach langem ausprobieren haben wir einen Docker Container gefunden, der alle Hailo Programme und Treiber enthält.
Hier geht es zur [Hailo Software Suite](https://hailo.ai/developer-zone/software-downloads/)
dort kann man sich die Hailo AI Software Suite herunterladen.

In der Hailo Dokumentation stehen noch ein paar mehr Details zur Ausführung von dem Docker Container.

Wenn man in dem Docker Container ist, kann man das Tutorial starten 
```bash
hailo tutorial
```
Das Tutorial ist sehr hilfreich und erklärt mithilfe von Jupyter Notebooks wie man ein Tensorflow oder ein ONNX Modell zu einem .hef Format konvertiert.

# Zukunftspläne

Es gibt ein Modell was 450 Vogelarten klassifizieren kann. Hier ist die Github Seite dazu: [450 Vogelarten Modell](https://github.com/Moddy2024/Bird-Classification)

Wir sind daran gescheitert dieses Modell erfolgreich zu konvertieren. Konvertiert bekommen haben wir es, aber es hat nicht funktioniert.

Um das Modell zu einem ONNX Format zu konvertieren kann man diesen Code nutzen in Pytorch nutzen:
```python

dummy_input = torch.randn(1, 3, 250, 250)
torch.onnx.export(
    model,                  # Das trainierte Modell
    dummy_input,            # Dummy-Input
    "bird-resnet34.onnx",     # Name und Speicherort der ONNX-Datei
    export_params=True,     # Speichert die Modellparameter
    opset_version=11,       # ONNX-Operatoren-Version
    do_constant_folding=True, # Konstantenfaltung zur Optimierung
    input_names=['input'],  # Eingabename für das Modell
    output_names=['output'] # Ausgabename für das Modell
)
```

Ein paar wichtige Hinweise:

- Das Birdnet Modell wird auf einem 250x250 Bild trainiert. Im Tutorial wird das Bild auf 224x224 skaliert. Das muss korrigiert werden.

- Das Modell sollte Optimiert werden, am besten mit einem Datensatz der Sinn macht. Wir haben ein [[Datensatz]] von Vögeln benutzt, den wir durch ein Webcrawler Skript bekommen haben.



