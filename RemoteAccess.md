# Remote auf Raspberry Pi zugreifen

Benutzernamen, IDs und Passwörter schreiben wir aus Sicherheitsgründen nicht in das Wiki.

## Rustdesk

Rustdesk ist ein Remote Desktop Programm, das auf dem Raspberry Pi installiert ist.
Wir benutzen Rustdesks TCP Tunneling um auf dem Raspberry Pi zu arbeiten.
Damit kann man sich den SSH Port auf seinen eigenen Port mapen, um dann auf den Raspberry Pi per SSH zu zugreifen.

### Installation

Rustdesk ist schon auf dem Raspberry Pi installiert.
Man muss es auch auf dem eigenen Rechner installieren. Dafür downloaded man sich einfach die richtige Version von der [Rustdesk Download Seite](https://rustdesk.com/download).

### Verbindung aufbauen

1. Rustdesk auf dem eigenen Rechner starten
2. Die Rustdesk ID vom Raspberry Pi eingeben
3. Verbinden drücken
4. Passwort eingeben
5. Falls kein Monitor am Pi angeschlossen ist, wird eine Fehlermeldung kommen, das ist kein Problem
6. Wieder im Rustdesk Home Menü sollte im Verlauf der Raspberry Pi (vogelscheuche) zu sehen sein
7. Auf die 3 Punkte klicken und dann auf TCP Tunneling
8. unter `Local Port` einen Port angeben Bsp. 25
9. unter `Remote Port` den SSH Port vom Raspberry Pi angeben, also 22
10. unter `Remote Host` `localhost` stehen lassen und auf `Add` drücken

Jetzt wird der Port auf den eigenen Rechner gemappt
Nachdem man die Schritte das erste mal befolgt hat, kann man das meiste überspringen. Man muss nur das TCP Tunneling Fenster öffnen und Rustdesk übernimmt den Rest.

## SSH

Jetzt kann ganz normal per SSH auf den Raspberry Pi zugegriffen werden.
Im Internet gibt es zahlreiche Tutorials für SSH und Linux Befehle. Wir setzen ein bisschen Linux Kenntnisse voraus.

Eine einfache SSH Verbindung mit der oben beschriebenen Rustdesk Verbindung sieht so aus:

```bash
ssh localhost -p 25 -l benutzername 
```

## Visual Studio Code

Wir benutzen und empfehlen Visual Studio Code und die [Remote-SSH Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) um auf dem Raspberry Pi zu arbeiten. Da die normale SSH Verbindung per Rustdesk nicht so stabil und komfortabel ist.

### SSH Key

Damit man nicht immer das Passwort eingeben muss, kann man sich einen SSH Key erstellen.
Dafür gibt es auch zahlreiche Tutorials im Internet. [Hier ist eins](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh)

### SSH Config

Man kann seine SSH Verbindungen auch in der `~/.ssh/config` Datei auf dem lokalem Rechner speichern.
Das ist sehr praktisch und empfehlenswert.

```bash
Host vogelscheuche
    HostName localhost
    Port 25
    User benutzername
```

oder 

```bash
Host vogelscheuche
  HostName localhost
  User benutzername
  Port 25
  PreferredAuthentications publickey
  IdentityFile "/Pfad/zum/SSH-key/vogelscheuche"
```