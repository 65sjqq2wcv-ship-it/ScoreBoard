# ScoreBoard

Eine responsive Scoreboard-PWA für Spielrunden mit zwei bis sechs Personen. Sie kann im Browser oder als installierte App auf Smartphone und Desktop verwendet werden.

## Funktionen

- Spielerzahl zwischen 2 und 6 wählen; das Spielfeld passt sich Hoch- und Querformat an.
- Eine Spielerkachel antippen, um den Punktestand um eins zu erhöhen.
- Mit dem Minus-Button einer Kachel den Punktestand um eins verringern. Spielstände werden nicht kleiner als null.
- Spielernamen direkt im Namensfeld ändern.
- Die Farbe jeder Spielerkachel über den Farbwähler anpassen.
- Über die Reset-Schaltfläche die Spielstände der aktuell sichtbaren Spieler nach einer Bestätigung zurücksetzen.

## Installation

Die App benötigt keinen Build-Schritt und keine zusätzlichen Pakete. Sie muss über HTTPS bereitgestellt werden; für lokale Entwicklung funktioniert auch `localhost`.

Zum lokalen Ausprobieren im Projektverzeichnis einen statischen Webserver starten:

```sh
python3 -m http.server 8000
```

Danach `http://localhost:8000` im Browser öffnen.

Auf dem iPhone oder iPad die Seite in Safari öffnen, auf „Teilen“ tippen und „Zum Home-Bildschirm“ wählen. Auf Android im Browsermenü „App installieren“ oder „Zum Startbildschirm hinzufügen“ auswählen. Nach dem ersten erfolgreichen Laden kann die App dank Service Worker auch offline geöffnet werden.

## Datenspeicherung

Punktestände, Spielerzahl und Farben werden im lokalen Browserspeicher des jeweiligen Geräts abgelegt. Die Daten werden nicht zwischen Geräten synchronisiert. Geänderte Spielernamen werden derzeit nicht dauerhaft gespeichert.

## Projektdateien

- `index.html`: Oberfläche, Layout und Spiellogik
- `manifest.json`: Name, Startverhalten und App-Icon der PWA
- `sw.js`: Service Worker und Offline-Cache
- `Icon.png`: App- und Homescreen-Icon