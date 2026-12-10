# Fahrzeug Tracker

Schäden an Funkstreifenwagen (Mercedes-Benz Vito, Ford S-Max) an einem drehbaren 3D-Modell im NRW-Dekor dokumentieren.

**Öffnen:** https://anzeigenapp.github.io/FahrzeugTracker/ (am Handy oder am PC)

## Die Datendatei

Alle Fahrzeuge, Schäden und Fotos stehen in **einer Datei**: `Fahrzeugtracker-Daten.json`. Die Seite selbst enthält keine Daten.

**Am PC (Microsoft Edge oder Google Chrome)**
1. Beim ersten Mal auf **Neue Datei anlegen** klicken (oder **Datei öffnen**, wenn es schon eine gibt) und die Datei z. B. auf dem Laufwerk ablegen.
2. Ab dann lädt das Programm die Datei beim Öffnen und speichert jede Änderung sofort hinein. Beim nächsten Besuch reicht ein Klick auf „… öffnen“.

**Am Handy**
1. Oben auf **Datendatei** → **Datei öffnen** und die `Fahrzeugtracker-Daten.json` auswählen, z. B. aus Dateien/Downloads oder einem Mail-Anhang.
2. Nach Änderungen erscheint der Hinweis „Änderungen sind noch nicht in der Datendatei“ → **Datei herunterladen**.

Beim Öffnen wird der Inhalt mit dem zusammengeführt, was schon im Browser liegt. Es geht nichts verloren. Zusätzlich hält jeder Browser eine eigene Kopie.

**iPhone:** Seite über Teilen → „Zum Home-Bildschirm“ hinzufügen, sonst kann Safari die Browser-Kopie nach längerer Nichtnutzung löschen.

## Technik

Eine einzelne HTML-Datei (`index.html`), läuft auch offline. 3D-Darstellung mit [three.js](https://threejs.org) r147 (MIT-Lizenz), direkt eingebettet.
