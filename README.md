# Lübeck Photo Walk

Mobile Web-App für Freitag, 21. August 2026.

## Lokal ansehen

Am einfachsten in VS Code mit **Live Server**:

1. Ordner `luebeck-photowalk` öffnen.
2. `index.html` öffnen.
3. Rechtsklick → **Open with Live Server**.
4. In Chrome/Edge die mobile Ansicht testen.

Wichtig: Die Karte verwendet Leaflet + OpenStreetMap und braucht beim ersten Laden Internet.

## GitHub Pages

1. In VS Code den kompletten Ordner als Repository veröffentlichen.
2. Auf GitHub: **Settings → Pages**.
3. **Deploy from a branch** auswählen.
4. Branch `main`, Ordner `/ (root)` wählen.
5. Speichern.
6. GitHub zeigt anschließend die Pages-URL.

## Auf dem iPhone

1. Pages-URL in Safari öffnen.
2. Teilen → **Zum Home-Bildschirm**.
3. Die App startet danach im Standalone-Modus.

## Navigation / UX

Die App verlässt sich NICHT auf den Browser-Zurück-Button:
- Unten bleibt eine feste Navigation mit Heute / Karte / Route / Abend / Info.
- Jede Detailseite hat oben einen eigenen **Route**-Zurück-Button.
- Zusätzlich gibt es Vorheriger / Nächster.
- Browser-Back wird trotzdem unterstützt.
- iPhone Safe-Area wird berücksichtigt.

Damit sollte der NordArt-Effekt vermieden werden, bei dem ein Zurück-Button in der Desktop-Vorschau funktionierte, in der Web-App aber nicht zuverlässig sichtbar war.

## Hero-Foto später einsetzen

Die aktuelle Version nutzt bewusst eine grafische, fröhliche Hero-Fläche ohne fremdes Foto.
Wenn ein eigenes Lübeck-Foto verwendet werden soll, kann es später in `assets` abgelegt und im CSS als Hintergrund eingebunden werden.

## Datenstand

Öffnungszeiten und Eventdaten geprüft am 17.08.2026.
Bootshaus Marli ist wetterabhängig.


## Version 2

Die drei Ausstellungsstopps St. Petri, St. Annen und I AM A.I. enthalten jetzt ausführliche, aufklappbare Hintergrundkapitel. Route, Karte und Navigation bleiben unverändert.
