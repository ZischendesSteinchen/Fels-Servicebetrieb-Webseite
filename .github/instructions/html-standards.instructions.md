---
applyTo: "**/website/**/*.html"
---

# Automatische Coding-Standards – Fels-Website HTML

- Sprache: `lang="de"` auf `<html>`.
- Zeichensatz: `<meta charset="utf-8">` als erstes Meta-Tag.
- Keine `onclick`-Handler direkt im HTML; Logik gehört in `main.js`.
- Telefon-Links immer als `<a href="tel:+49...">`, E-Mail als `<a href="mailto:...">`.
- Alle Abschnitte in `<section>` oder `<article>` mit passendem Klassenname.
- Nur Klassen aus `style.css` verwenden; keine neuen Klassen ohne Pendant im CSS.
