# Fahrzeug Tracker

Schäden an Funkstreifenwagen (Mercedes-Benz Vito, Ford S-Max) an einem drehbaren 3D-Modell im NRW-Dekor dokumentieren. Die Daten werden in PDF- oder JSON-Dateien gespeichert und lassen sich daraus wieder laden.

**Öffnen:** https://anzeigenapp.github.io/FahrzeugTracker/ (am Handy oder am PC)

## Anmelden

Vor- und Nachname. Beim ersten Mal legt jeder ein persönliches Passwort fest, danach wird es bei jeder Anmeldung abgefragt. Löschen ist zusätzlich durch ein Lösch-Passwort geschützt.

## Speichern und Laden

Alles läuft lokal im Browser, es gibt keinen Server und keine automatische Synchronisation. Die Seite selbst enthält **keine Daten**.

1. **Laden:** Beim Start die neueste Fahrzeug-Tracker-PDF laden. Mehrere PDFs auf einmal werden zusammengeführt.
2. Arbeiten: Fahrzeuge und Schäden eintragen.
3. **Speichern:** Das lädt eine **neue** PDF herunter, z. B. `Fahrzeugtracker_2026-12-10_23-06-58_Mustermann.pdf`. Die alte bleibt erhalten.

Die PDF zeigt eine lesbare Schadensübersicht. Alle Daten und Fotos stecken verschlüsselt als Anhang darin, daraus lädt der Tracker wieder. Haben zwei Kollegen parallel gespeichert, einfach beide PDFs zusammen laden: Sie werden pro Fahrzeug und Schaden zusammengeführt.

Auf dem Handy schaltet die Seite automatisch auf eine Handy-Ansicht. Der Browser hält nur eine Notfall-Kopie ungespeicherter Änderungen und fragt beim nächsten Öffnen, ob sie wiederhergestellt werden soll.

**Datendateien (PDF/JSON) niemals in dieses Repository hochladen.** Sie enthalten Kennzeichen, Namen und Fotos. Die Datei `.gitignore` verhindert das.

## Technik

Eine einzelne HTML-Datei (`index.html`), läuft auch offline. 3D-Darstellung mit [three.js](https://threejs.org) r147 (MIT-Lizenz), direkt eingebettet.
