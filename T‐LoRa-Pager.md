# T-LoRa Pager Anleitung

![091300_1748596378070_tpagerhome jpg](https://github.com/user-attachments/assets/f5409a59-98a2-4c19-9a9c-54baa8c60107)

Der neue [LilyGo T-Lora Pager](https://www.lilygo.cc/products/t-lora-pager?bg_ref=cq3pUU7cD3) ist da, und die Ultra-Firmware wurde darauf portiert. Die Beta-Version der Firmware ist [hier verfügbar](https://buymeacoffee.com/ripplebiz/e/415984).

Der T-Pager verfügt über ein ansprechendes 2,3-Zoll-Farbdisplay, ein Scrollrad für einfache Navigation und eine hintergrundbeleuchtete Tastatur. Er bietet eine angenehme Ergonomie. Im Inneren befinden sich ein SX1262 LoRa-Radio, GPS, eine Echtzeituhr, ein Mikrofon, ein Lautsprecher (sowie ein Kopfhöreranschluss).

### Firmware installieren

Bei neuen Geräten flashe eine der _-merged.bin_-Dateien auf Offset 0. Weitere Informationen zum Flashen auf ESP32-Geräte findest du in [diesem Beitrag](https://github.com/MC-DE-Wiki/MeshCore-Handbuch/wiki/Firmware%E2%80%90Bin%E2%80%90Datei-auf-ESP32-flashen). Es gibt zwei Firmware-Varianten:

* Die Bin-Datei "..-SD.." speichert alle Konfigurationen/Kontakte auf der SD-Karte.
* Die andere, ohne SD-Karte, speichert alle Konfigurationen/Kontakte im internen Flash.

### Hilfe-Tutorial

Beim ersten Start des Geräts wirst du durch eine Reihe von Hilfebildschirmen geführt, die dir die grundlegende Benutzeroberflächennavigation näherbringen.

### Benutzeroberflächennavigation

Die Navigation in der Benutzeroberfläche erfolgt größtenteils über das Scrollrad. Drücke es, um eine Auswahl zu treffen. Es gibt einige zusätzliche Tastaturfunktionen, die du kennen solltest:

* **Backspace** lange gedrückt halten (> 300 ms): Zurück navigieren
* **Enter** lang drücken (> 300 ms): Kontextmenü öffnen

Die drei Tasten am unteren Rand sind: Reset, Bildschirm ein/aus, Einschalten.

### Herunterfahren

Drücke die mittlere Taste (Bildschirm ein/aus) 2 Sekunden lang, um das Gerät auszuschalten.

### Netzwerkprofil einrichten

Zuerst wirst du aufgefordert, die Details deines Mesh-Netzwerks einzugeben, wie Frequenz, Spreizfaktor und einen Namen für das Profil.

### Startbildschirm

![050336_1748667814197_tpagerhomescr jpg](https://github.com/user-attachments/assets/3c6129e2-fb6d-4306-8009-b92f08f7e393)


Der Startbildschirm ähnelt den anderen Ultra-Firmwares (z. B. dem [T-Deck](https://github.com/MC-DE-Wiki/MeshCore-Handbuch/wiki/T%E2%80%90Deck)). Es gibt nur ein paar Tastenkombinationen zu beachten:

* **Leertaste**: Wechselt zwischen Karten- und Listenansicht
* **P**: GPS-Tracking ein/aus

### Bildschirmaufnahme

Um einen Screenshot zu erstellen, halte einfach die Tasten **ALT + CAP** gedrückt. 
**HINWEIS:** Vor dem Start des Geräts muss eine SD-Karte eingelegt sein.

### Zukünftige Funktionen

Es wird sicherlich noch einige Optimierungen und Verbesserungen geben, kommen werden, aber was derzeit am meisten fehlt, ist die Tonunterstützung. Daher gibt es noch leider keine schönen Alarmtöne. Die werden aber noch kommen. Der T-Pager verfügt über eine ordentliche Audiounterstützung (und sogar einen externen Kopfhöreranschluss!), also ist er leistungsfähig.

[Quelle](https://buymeacoffee.com/ripplebiz/t-lora-pager-guide)