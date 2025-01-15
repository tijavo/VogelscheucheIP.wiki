# Datensatz

Wir haben versucht das [Resnet Bird Model]((https://github.com/Moddy2024/Bird-Classification)) zu konvertieren. Dafür mussten wir für den Optimierungsschritt einen Datensatz erstellen.

## Datensatz erstellen

Wir haben einen Webcrawler von Yannick Otten bekommen und ihn für unsere Zwecke umgeschrieben. Der Webcrawler ist in Python geschrieben und crawled Bing images nach Bildern von den Vogelarten, welche das Birdnet Modell klassifizieren kann.

Der Webcrawler ist in dem Repository zu finden. [Hier](resources/bird_webcrawler.ipynb) ist der Link dazu.

Der Datensatz ist zu groß um ihn auf Github zu speichern. Er liegt aber auf dem Raspberry Pi unter dem Pfad `/home/vogelscheuche/Vogelscheuche_Workspace/Datensatz`.
[Er kann auch hier gedownloaded werden](https://drive.google.com/file/d/1zshegpZlfgA9RX2GHbX7szFrxcX5v-Yd/view?usp=sharing )