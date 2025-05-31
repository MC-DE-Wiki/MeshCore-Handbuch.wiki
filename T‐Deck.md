## T-Deck Anleitung (ab T-Deck Firmware v7.0)

Die Firmware-Version 7.0 für das T-Deck kann wie gewohnt mit dem [Web-Flasher](https://flasher.meshcore.co.uk/) aufgespielt werden.

### Kurzfassung der aktuellen Neuerungen/Änderungen:

* Gespeicherte Pfade! Du kannst gefundene Pfade speichern und benennen, z. B. „Route zum Nachbarort“, und den Pfad, wie in der MeshCore Mobile App, manuell einem Kontakt zuordne.
* Die Room- und Repeater-Benutzeroberfläche wurde neu gestaltet.
* Mit dem Trackball kannst du auswählen, und durch langes Drücken wird der Bildschirm ausgeschaltet.
* Neuer anpassbarer Sound für bestehende und neue Anzeigen
* Gespeicherte Einstellungen (Ton, GPS-Berechtigungen usw.)
* Einige Maximalwerte wurden erhöht (z. B. die maximale Größe der Entdeckungsliste beträgt jetzt 140).

### Benannte Pfade

![20250531-1418](https://github.com/user-attachments/assets/8a4ffbdc-3e1f-4cc5-a731-36d1568d4e65)

In den verschiedenen Konversationsbildschirmen und der Repeater- oder Raumserver-Benutzeroberfläche ist das Menü „**Reset Path**“ verschwunden und durch „**Path…**“ ersetzt worden. Daraufhin öffnet sich der obige Dialog. Der aktuelle Pfad wird als kommagetrennte Hashes angezeigt. Du können diese bearbeiten, wenn du die Hashes der gewünschten Repeater kennst. Drücke anschließend die Eingabetaste, um den Pfad auf diesen Kontakt anzuwenden.

Du kannst auch nach unten zur Schaltfläche „Speichern“ scrollen und die Eingabetaste drücken. Du wirst dann aufgefordert, einen Namen für diesen Pfad einzugeben. Diese werden auf deinem Gerät gespeichert, sodass du sie jederzeit für jeden Kontakt, Repeater oder Raum wiederverwenden kannst. (HINWEIS: Die Schaltfläche „Speichern“ ist eine kostenpflichtige Funktioaber vereits im Standard-Freischaltcode enthalten.)

Wenn du weiter nach unten scrollst und „Flood (reset)“ auswählst und anschließend die Eingabetaste drückst, wird der Pfad zurückgesetzt. Die nächste Option „Direct (zero hop)“ setzt den Pfad auf direkt und ohne Hop.

Die darunter liegenden Elemente (beginnend mit „>“) sind deine benannten Pfade. Wenn du diese auswählst, wird der Pfad für diesen Kontakt manuell auf den gespeicherten Pfad gesetDu kannst weiter nach unten scrollen, und der Inhalt wird entsprechend angepasst.

#### Trackball-Drücken

Viele Nutzer haben sich darüber geärgert, dass das Drücken des Trackballs keine Auswahl bewirkt. Dieses Verhalten wurde geändert. Das Ausschalten des Bildschirms erfolgt nun durch langes Drücken (2 Sek.). HINWEIS: Für einige Aktionen ist weiterhin die Eingabetaste erforderlich, z. B. zum Beenden der Texteingabe oder zum Senden einer Nachricht.

#### Raum- und Repeater-Benutzeroberfläche

Sowohl Räume als auch Repeater verfügen über einen Status „Angemeldet/Verbunden“, der auf dem Startbildschirm durch grüne Punkte angezeigt wird: (Zuvor hatten nur Räume den Status „Verbunden“).

![20250531-0900](https://github.com/user-attachments/assets/e52c36d6-fb06-4037-be8b-82f34589c85d)

Du kannst den Pfad zum Raum oder Repeater unabhängig voneinander über das neue Menü „Pfad…“ festlegen.

Außerdem werden in der Raum-Benutzeroberfläche jetzt nur noch die Beiträge angezeigt. Administratoren können die CLI über ein separates Menü „Befehlszeile“ aufrufen.

Die Raumverbindungen verwenden jetzt nicht mehr das Keep-Alive-Intervall (empfohlen durch die Anmeldeantwort des Servers). Dies funktionierte nie wirklich gut und verursachte erheblichen Datenverkehr. Daher bleibt die grüne Verbindungsanzeige nun bestehen, bis du explizit das Menü „Trennen“ (oder „Abmelden“ beim Repeater) auswählst. Beim Betreten des Raums wird nun eine Benachrichtigung an den Raumserver gesendet, um dir nicht synchronisierte Beiträge zu senden.

Ein Nachteil: Wenn der Server dich rausgeworfen hat (weil der Raum überfüllt ist), weisst du es nicht (d. h. der grüne Punkt ist weiterhin vorhanden). In diesem Fall musst du die alte Methode „Trennen/Wiederverbinden“ verwenden.

### Neuer anpassbarer Sound

Wenn eine Anzeige empfangen wird, wird jetzt entweder „new-advert.mp3“ oder „existing-advert.mp3“ abgespielt, je nachdem, ob die Anzeige von einem neuen oder einem bereits in deinen Kontakten vorhandenen Knoten stammt. Wie bei den anderen Sounds kannst du die korrekt benannte MP3-Datei einfach auf die SD-Karte kopieren und anpassen.

TIPP: Speicher eine MP3-Datei mit der Endung „Null“, um den Sound zu unterdrücken!

#### Gespeicherte Einstellungen

Einige deiner Einstellungen werden jetzt gespeichert, sodass sie nach einem Neustart oder Aus- und Einschalten wieder dort sind, wo du sie verlassen hast. Dies sind jetzt: Sound, Gesprächszeitstempel, GPS-Standortberechtigung.

[Quelle](https://buymeacoffee.com/ripplebiz/t-deck-firmware-v7-0)
