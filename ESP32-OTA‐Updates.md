### ESP32 OTA-Updates

Die Repeater- und Room-Server-Versionen ab v1.4.1 bieten die Möglichkeit, die Firmware OTA  (over the air) zu aktualisieren. Melde dich einfach bei deinem Repeater oder Room-Server an und gebe in der Befehlszeilenschnittstelle „_start ota_“ ein. Daraufhin erhältst du eine URL, mit der du deinen Webbrowser verbinden kannst:

![2025-03-31_13-17-07](https://github.com/user-attachments/assets/2a8b474c-2d5e-4848-ac1c-0e0cd51d7155)

Der ESP32 erstellt die WLAN-SSID „**MeshCore-OTA“**, mit der du deinen Laptop oder dein Smartphone verbindest. Navigiere anschließend zur vorher angegebenen URL. Die Webseite sollte dann angezeigt werden. Beachte, dass unten der Knotenname und der Boardtyp angezeigt werden, z. B. „SNR1 (Heltec) (Heltec V3)“. Überprüfe die Richtigkeit und wähle anschließend über „_Datei auswählen_“ die neue Firmware-.bin-Datei aus. 

![20250331-1351](https://github.com/user-attachments/assets/3b2b95f1-686a-4eea-a734-486cd24614d6)

**Hinweis**: Dies muss die „reguläre“-bin-Datei sein, nicht die -merged.bin!

![20250331-1337](https://github.com/user-attachments/assets/1b61bddd-38f7-446b-be43-c793078a16ba)

Wenn alles gut geht, startet der Knoten neu, und du solltest eine entsprechende Anzeige sehen. Um das OTA-Update abzubrechen, gebe einfach „**reboot**“ in der Befehlszeilenschnittstelle ein.

![20250330-1330-2](https://github.com/user-attachments/assets/1a2d2377-6459-4a40-9bd9-60a872226e70)