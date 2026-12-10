# Fahrzeug Tracker

Schäden an Funkstreifenwagen (Mercedes-Benz Vito, Ford S-Max) an einem drehbaren 3D-Modell im NRW-Dekor dokumentieren. Die Daten werden in PDF- oder JSON-Dateien gespeichert und lassen sich daraus wieder laden.

**Öffnen:** https://anzeigenapp.github.io/FahrzeugTracker/ (am Handy oder am PC)

## Anmelden

Vor- und Nachname. Beim ersten Mal legt jeder ein persönliches Passwort fest, danach wird es bei jeder Anmeldung abgefragt. Löschen ist zusätzlich durch ein Lösch-Passwort geschützt.

## Speichern

Die Seite selbst enthält **keine Daten**. Gespeichert wird über den grünen Button **Speichern** als PDF (lesbare Übersicht, Daten verschlüsselt im Anhang) oder als JSON. Fotos sind enthalten.

- **PC (Edge/Chrome):** Einmal einen Speicherordner wählen, z. B. auf dem Laufwerk oder einem synchronisierten Cloud-Ordner. Jedes Speichern legt dort eine **neue** Datei an. Beim Öffnen werden alle Stände im Ordner gelesen und zusammengeführt. Im Ordner bleiben die neueste und die vorherige Datei, ältere wandern in `Archiv`. So geht nichts kaputt, wenn mehrere gleichzeitig arbeiten.
- **Handy:** Die Seite schaltet automatisch auf eine Handy-Ansicht mit Leiste unten. Beim Start die neueste Datei öffnen (mehrere werden zusammengeführt). **Speichern** lädt jeweils eine neue Datei herunter.
- Geladen wird immer aus den Dateien. Der Browser hält nur eine Notfall-Kopie ungespeicherter Änderungen und fragt dann, ob sie wiederhergestellt werden sollen.
- **iPhone:** Seite über Teilen → „Zum Home-Bildschirm“ hinzufügen.

**Datendateien (PDF/JSON) niemals in dieses Repository hochladen.** Sie enthalten Kennzeichen, Namen und Fotos. Die Datei `.gitignore` verhindert das.

## Technik

Eine einzelne HTML-Datei (`index.html`), läuft auch offline. 3D-Darstellung mit [three.js](https://threejs.org) r147 (MIT-Lizenz), direkt eingebettet.
