**Andere Sprachen:**  [[English| Home]], [[中文|Home (中文)]], [[Русский|Home (Русский)]], [[Polskie|Home (Polish)]]
  
Der öffentliche Test-Server ist unter der folgenen IP zu erreichen: **104.131.93.87**. Dieser Server wird aktiv weiterentwickelt, er könnte also gelegentlich offline sein oder neugestartet werden.

Stelle sicher dein WFC-Profil gelöscht zu haben, bevor du dich mit dem Server verbindest. Ansonsten wird ein Fehler angezeigt. Für DS-Spiele wird eine Action Replay DS(i), eine Flashcard oder ein Emulator benötigt. Für die Wii/Wii U muss deine Konsole Homebrew-Software starten können.

### Fehlerbehebung
Falls du Probleme beim Herstellen der Verbindung mit dem Server haben solltest, sieh dir die [[Troubleshooting]]-Seite an, um Hilfe zu erhalten.

### Konfiguration für Nintendo DS/DSi/3DS/2DS
1. Stelle sicher den richtigen Action Replay DS(i) Code zu verwenden (siehe unten) oder patche deine ROM vorher mit dem WfcPatcher (siehe unten).
2. Gehe nun in das Nintendo Wi-Fi Connection Setup. Benutze nicht die Systemeinstellungen, sondern starte ein onlinefähiges Spiel.
3. Wähle "Optionen".  
4. Wähle "Nintendo WFC-Konfiguration löschen". (Siehe Bild 1.). Dies ermöglicht einen neuen Freundescode generieren zu lassen, welcher für alle Spiele gültig ist. Dieser Vorgang muss deshalb nur einmal auf einer Konsole durchgeführt werden, nicht in jedem Spiel.
5. Richte einen neuen Wireless Access Point ein.
6. Setze "DNS automatisch beziehen" auf "Nein" und gebe **104.131.93.87** für den primären und den sekundären DNS-Server ein. Lasse "IP-Adresse automatisch beziehen" auf "Ja". (Siehe Bild 2.)
7. Speichere nun die Einstellungen und verlasse das Menü.

![](http://i.imgur.com/DurhBxs.png)![](http://i.imgur.com/x7dfPVw.png)

#### Action Replay DS(i)  
Action Replay DS(i) Codes sind die zuverlässigste Methode um der Serverbestätigung zu entgehen. Sie erlauben außerdem, dass Einzelkarten sich mit dem neuen Server verbinden können. Dafür benötigst du eine Action Replay DS(i), eine Flashcard oder einen Emulator. Im Moment benötigst du ebenfalls die ROM des Spieles, das du spielen willst. Fast jedes Spiel, wenn nicht alle, sollten mit dieser Methode kompatibel sein.

1. Lade Prof. 9's WfcReplay v0.5 herunter (benötigt .NET 4.0): https://github.com/Prof9/wfcreplay/releases  
2. Ziehe die ROM-Datei(en) auf WfcReplay.exe.
3. Benutze den Code aus der Textdatei, die in dem selben Ordner wie die ROM entstanden ist.

#### ROM patcher
Wenn du Action Replay Cheats nicht benutzen kannst oder willst, ist es möglich das Spiel direkt zu patchen.

1. Lade die neuste Version des WfcPatchers herunter: https://github.com/AdmiralCurtiss/WfcPatcher/releases
2. Ziehe die ROM-Datei(en) auf WfcPatcher.exe.  
3. Verwende die ROM-Datei, welche nun (AltWfc) am Ende des Dateinamens trägt.

### Konfiguration für Nintendo Wii/Wii U
**NOTIZ:** Du musst eine homebrew-kompatible Wii/Wii U haben, um den Test-Server zu verwenden, d. h. der Homebrew-Kanal muss installiert sein (beachte, dass dabei die Garantie erlischt). Du musst ebenso jegliche Daten, die du in dem jeweiligen Spiel hast, löschen. Andere Wege könnten in Zukunft möglich sein, mache deshalb wenn möglich ein komplettes Backup deiner gespeicherten Daten, bevor du sie löschst. 

1. Gehe auf die Wii/Wii U Interneteinstellungen und wähle die Verbindung, die du benutzt.
2. Setze "DNS automatisch beziehen" to "Nein".  
3. Gebe **104.131.93.87** für den primären und sekundären DNS-Server ein. 
4. Speicher die Einstellungen und mache einen Verbindungstest. Dieser sollte erfolgreich sein. Auf der Wii U kannst du "Ende" auswählen, um den Verbindungstest zu überspringen.
5. Installiere [brainslug](http://save-nintendo-wifi.com/brainslug.zip) auf deine SD-Karte. Entpacke es einfach auf das Root-Verzeichnis der SD-Karte. (Auf einem USB-Stick funktioniert dies anscheinend nicht.)
6. Starte Brainslug im Homebrew-Kanal und lege nun das Spiel ein, das du spielen möchtest. 

#### USB Loader
Der USB Loader GX hat eine eingebaute Funktion für Server wie wiimmfi. Diese ist aber standardmäßig deaktiviert und muss aktiviert werden. Oder du verwendest stattdessen den Ocarina Code (weil Brainslug nur für Disks geeignet ist) (danke an FIX94 auf GBAtemp für das Erstellen dieses Codes): [Ocarina Code](http://save-nintendo-wifi.com/wii-nossl-ocarina.txt) | [Quelle](http://save-nintendo-wifi.com/wii-nossl-ocarina.7z)  

Wenn du noch irgendwelche Fragen haben solltest oder ein Spiel nicht funktioniert, kannst du uns auf unserem IRC beitreten:
[#altwfc on Rizon](https://qchat.rizon.net/?channels=altwfc)  