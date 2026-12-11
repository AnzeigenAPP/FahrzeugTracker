# Fahrzeug Tracker

Schäden an Funkstreifenwagen (Mercedes-Benz Vito, Ford S-Max) an einem drehbaren 3D-Modell im NRW-Dekor dokumentieren. Die Daten werden in PDF- oder JSON-Dateien gespeichert und lassen sich daraus wieder laden.

**Öffnen:** https://anzeigenapp.github.io/FahrzeugTracker/ (am Handy oder am PC)

## Anmelden

Vor- und Nachname. Beim ersten Mal legt jeder ein persönliches Passwort fest, danach wird es bei jeder Anmeldung abgefragt. Löschen ist zusätzlich durch ein Lösch-Passwort geschützt.

## Speichern und Laden

Alles läuft lokal im Browser, es gibt keinen Server und keine automatische Synchronisation. Die Seite selbst enthält **keine Daten**. Es gibt eine Datei: `Fahrzeugtracker.pdf`.

1. **Am Anfang laden:** Auf **Laden** und die aktuelle `Fahrzeugtracker.pdf` aus eurer Ablage wählen.
2. **Arbeiten:** Fahrzeuge und Schäden eintragen.
3. **Am Ende speichern:** Auf **Speichern** und noch einmal die aktuelle `Fahrzeugtracker.pdf` aus der Ablage wählen. Der Tracker übernimmt Einträge, die Kollegen in der Zwischenzeit gespeichert haben, fügt deine hinzu und lädt die neue `Fahrzeugtracker.pdf` herunter.
4. **Die alte Datei in der Ablage durch die neue ersetzen.**

So gehen bei gleichzeitiger Bearbeitung keine Einträge verloren. Die PDF zeigt eine lesbare Schadensübersicht, alle Daten und Fotos stecken verschlüsselt als Anhang darin.

Auf dem Handy schaltet die Seite automatisch auf eine Handy-Ansicht. Der Browser hält nur eine Notfall-Kopie ungespeicherter Änderungen und fragt beim nächsten Öffnen, ob sie wiederhergestellt werden soll.

**Datendateien (PDF/JSON) niemals in dieses Repository hochladen.** Sie enthalten Kennzeichen, Namen und Fotos. Die Datei `.gitignore` verhindert das.

## Technik

Eine einzelne HTML-Datei (`index.html`), läuft auch offline. 3D-Darstellung mit [three.js](https://threejs.org) r147 (MIT-Lizenz), direkt eingebettet.

## Urheberrecht

© 2026 AnzeigenApp. Alle Rechte vorbehalten. Kopieren, Verändern oder Weitergeben nur mit schriftlicher Zustimmung, siehe [LICENSE](LICENSE). Enthält three.js (MIT-Lizenz).
