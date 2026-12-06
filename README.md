# Globalisierung – Website (KV Luzern)

## Starten
Ordner in VS Code öffnen, Erweiterung «Live Server» installieren, Rechtsklick auf index.html > «Open with Live Server». Oder index.html direkt im Browser öffnen.

## Struktur
- index.html, grundlagen.html, chancen.html, aktuell.html, zukunft.html, trendreport.html, podcast.html, team.html: eine Datei pro Seite, Text steht direkt im HTML
- css/style.css: Farben (oben in :root), Schrift, Layout
- js/interaktiv.js: nur Menü, Zeitleiste, Tabs, Weltkarte
- assets/audio/: Podcast-MP3
- assets/pdf/: Trendreport-PDF
- assets/img/: Bilder

## Podcast und Trendreport einfügen
- MP3 als assets/audio/podcast-folge-1.mp3 ablegen. Der Player steht in podcast.html (Suche nach <audio>).
- PDF als assets/pdf/trendreport-globalisierung-2026.pdf ablegen. Der Button steht in trendreport.html.
- Den gelben Platzhalter-Hinweis daneben löschen.

## Bearbeiten
- Texte: direkt in der jeweiligen HTML-Datei ändern. Tipp: Shift+Alt+F formatiert den Code in VS Code.
- Zahlen: Stellen mit «Platzhalter» ersetzen.
- Bild: <img src="assets/img/name.jpg" alt="Beschreibung">
- Texte der interaktiven Teile (Zeitleiste, Szenarien, Chancen/Risiken, Karte): oben in js/interaktiv.js.
- Menü ändern: in jeder HTML-Datei im <nav>.

## Neu
- impressum.html: Impressum (Footer-Link auf jeder Seite)
- Header zeigt 7 Hauptseiten, Team/Quellen/Impressum stehen im Footer
- assets/audio/podcast-folge-1.mp3 und assets/pdf/trendreport-globalisierung-2026.pdf sind eingebunden
