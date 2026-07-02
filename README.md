# KI-News des Tages

Eine kleine, eigenständige Web-App, die clientseitig öffentliche RSS-Feeds
(Google News sowie deutschsprachige Tech-Medien) lädt, nach KI-relevanten
Begriffen filtert und die wichtigsten KI-Nachrichten des Tages auf Deutsch
anzeigt.

## Nutzung

Einfach `index.html` in einem Browser öffnen, oder das Repository per
GitHub Pages hosten (Settings → Pages → Branch `main`, Ordner `/ (root)`).

## Funktionen

- Zeitraum wählbar: Heute / letzte 3 Tage / letzte 7 Tage
- Volltextsuche innerhalb der geladenen Meldungen
- Automatische Deduplizierung und Sortierung nach Aktualität
- Lade-, Fehler- und Leer-Zustände

## Technik

Reines HTML/CSS/JavaScript ohne Build-Schritt oder Backend. RSS-Feeds werden
über einen öffentlichen CORS-Proxy client-seitig abgerufen.
