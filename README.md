# Fahrzeug Tracker

Schäden an Funkstreifenwagen (Mercedes-Benz Vito, Ford S-Max) an einem drehbaren 3D-Modell im NRW-Dekor dokumentieren. Die Daten liegen verschlüsselt in einer PDF-Datei und lassen sich nur mit Name und persönlichem Passwort laden.

**Öffnen:** https://anzeigenapp.github.io/FahrzeugTracker/ (am Handy oder am PC)

## Anmelden

Die Anwendung wird zusammen mit einer `Fahrzeugtracker.pdf` ausgegeben. Beim Start: **Fahrzeugtracker.pdf wählen**, dann Vor- und Nachname und das persönliche Passwort eingeben.

Zugänge legt der Admin unter **Einstellungen → Benutzer** an. Jeder bekommt ein Startpasswort und muss beim ersten Anmelden ein eigenes Passwort festlegen. Selbst registrieren geht nicht.

**Test anmelden:** Auf dem Anmeldebildschirm startet „Test anmelden“ den Tracker ohne Datei, mit zwei Beispielfahrzeugen. Man kann alles ausprobieren, gespeichert wird nichts. Beim Abmelden ist alles wieder weg.

## Schutz der Daten

Die Daten in der PDF sind verschlüsselt. Lesen kann man sie nur im Fahrzeug Tracker, mit Namen und gültigem Passwort. Auf der PDF-Seite selbst stehen keine Fahrzeug- oder Schadensdaten. Wird die Datei verändert, lehnt der Tracker sie ab. Das Löschen ist zusätzlich durch ein Lösch-Passwort geschützt.

Eine lesbare Schadensübersicht gibt es auf Wunsch unter **Einstellungen → Schadensübersicht als lesbare PDF** (nur für den Dienstgebrauch).

## Speichern und Laden

Alles läuft lokal im Browser, es gibt keinen Server und keine automatische Synchronisation. Die Seite selbst enthält **keine Daten**.

1. **Am Anfang:** `Fahrzeugtracker.pdf` wählen und anmelden.
2. **Arbeiten:** Fahrzeuge und Schäden eintragen.
3. **Am Ende speichern:** Auf **Speichern** und noch einmal die aktuelle `Fahrzeugtracker.pdf` aus der Ablage wählen. Der Tracker übernimmt Einträge, die Kollegen in der Zwischenzeit gespeichert haben, zeigt sie an und lädt die neue `Fahrzeugtracker.pdf` herunter.
4. **Die alte Datei in der Ablage durch die neue ersetzen.**

Beim Laden zeigt der Tracker, wann die Datei zuletzt gespeichert wurde und von wem. Wurde sie gerade erst gespeichert, gibt es einen Hinweis, dass vielleicht noch jemand daran arbeitet.

**Tagessicherung:** Beim ersten Speichern eines Tages lädt der Tracker zusätzlich `Fahrzeugtracker_Sicherung_JJJJ-MM-TT.pdf` herunter. Diese Dateien in einem eigenen Ordner sammeln, nicht überschreiben und nicht löschen. Schutz vor Löschen geht nur über die Ordnerrechte der Ablage (IT).

**Datendateien (PDF) niemals in dieses Repository hochladen.** Die Datei `.gitignore` verhindert das.

## 3D-Ansicht

Der Tracker passt die Darstellung an den Rechner an. Auf Rechnern ohne Grafikkarte oder wenn das Drehen ruckelt, schaltet er automatisch auf „Flüssig“. Unter **Einstellungen → 3D-Ansicht** lässt sich das auch fest einstellen (Automatisch, Flüssig, Schön).

## Technik

Eine einzelne HTML-Datei (`index.html`), läuft auch offline. 3D-Darstellung mit [three.js](https://threejs.org) r147 (MIT-Lizenz), direkt eingebettet.

## Urheberrecht

© 2026 AnzeigenApp. Alle Rechte vorbehalten. Kopieren, Verändern oder Weitergeben nur mit schriftlicher Zustimmung, siehe [LICENSE](LICENSE). Enthält three.js (MIT-Lizenz).
