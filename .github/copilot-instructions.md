---
name: fels-website-redesign-skill
description: >
  Design- und Code-Regeln für die Fels-Servicebetrieb-Website. Übernommen und
  übersetzt aus dem redesign-skill von Leonxlnx/taste-skill, angepasst an
  diesen Vanilla-HTML/CSS-Workspace und den seriösen, regionalen Charakter
  eines Handwerks-/Meisterbetriebs.
---

# Fels-Website Redesign Skill

Diese Regeln gelten automatisch für jede Arbeit an der Fels-Website in
`website/`. Sie sollen verhindern, dass die Seite "generisch AI-generiert"
wirkt, und dafür sorgen, dass der Eindruck eines seriösen, handwerklich
verwurzelten Fachbetriebs entsteht.

## Technischer Rahmen

- Stack: statisches HTML + Vanilla CSS + minimales Vanilla JS.
- Keine Migration auf Frameworks, kein Tailwind, keine CSS-in-JS.
- Keine neuen externen Abhängigkeiten (keine Google Fonts, kein CDN) ohne
  vorherige Rücksprache.
- Kein Inhalt außerhalb des abgestimmten Konzepts (kein 24/7-Notdienst,
  keine erfundenen Zertifikate).

## Ablauf bei Änderungen

1. **Scan.** Vorhandene Seiten, `style.css` und `main.js` lesen, bevor etwas
   geändert wird.
2. **Diagnose.** Vor dem Ändern kurz benennen, welche Punkte aus dem Audit
   unten verletzt sind.
3. **Fix.** Gezielt verbessern. Kein Rewrite von null. Bestehende Klassen
   und Struktur so weit wie möglich erhalten.

## Design-Audit (anpassen, wo gefunden)

### Typografie
- Keine Standard-System-Fonts oder "Inter überall". Charakter zeigen:
  gut lesbare, ruhige Schrift mit Gewicht (z. B. `Geist`, `Outfit`, als
  Alternative eine saubere Grotesk-System-Stack). Pairing erlaubt:
  ruhige Serif für Headlines + Sans für Body.
- Headlines mit Präsenz: große Display-Größe, leicht negative
  `letter-spacing`, kompakte `line-height` (1.05 – 1.2).
- Body-Maximalbreite ca. 65 Zeichen (`max-width: 65ch`).
- Mindestens vier Gewichte verwenden (400 / 500 / 600 / 700) – nicht
  nur Regular und Bold.
- Zahlen tabellarisch mit `font-variant-numeric: tabular-nums`.
- `text-wrap: balance` für H1/H2, `text-wrap: pretty` für Absätze.
- Subheader nicht pauschal UPPERCASE; Sentence case oder kursiv
  lowercase als Alternative.
- Alle Überschriften Sentence Case, nicht Title Case.

### Farbe & Oberflächen
- Kein reines `#000000` – stattdessen getöntes Dunkel (`#0A1420`–`#121A26`).
- Kein KI-Purple-Blue-Gradient. Stattdessen eine Akzentfarbe, leicht
  entsättigt (< 80 % Sättigung), abgestimmt zur Primärfarbe Marineblau.
- Nur **eine** konsequente Graufamilie – kühl, leicht blaustichig.
- Schatten eingefärbt in der Hue der Primärfarbe, nicht reines Schwarz.
- Keine willkürlichen dunklen Sections mitten in einer hellen Seite.
- Texturfreie Flächen vermeiden: sehr dezente Noise/Grain-Overlays
  (pointer-events: none, Opazität < 6 %) oder weiche Radialverläufe
  statt harter 45°-Linearer-Gradient.
- Konsistente Lichtrichtung: alle Schatten fallen in dieselbe Richtung.

### Layout
- Alles zentriert und symmetrisch ist verboten. Asymmetrien aushalten:
  linksbündige Headline über zentrierten Content, offset Margins.
- Kein "drei gleiche Feature-Cards in einer Reihe" als Standard.
  Stattdessen 2-spaltiger Zickzack oder asymmetrisches Raster.
- `min-height: 100dvh` statt `100vh`.
- Container maximal ca. 1200–1440 px, auto-Margins.
- Border-Radius variieren: innere Elemente enger, Container weicher.
- Keine symmetrischen vertikalen Paddings: unten leicht größer als oben.
- CTA-Buttons in Card-Gruppen an denselben Y-Positionen (bottom-aligned).
- Listen und Titel in nebeneinander stehenden Panels optisch auf gleicher
  Baseline.
- Großzügiger Whitespace. Verdoppeln, wenn es zu eng wirkt.

### Interaktivität & Zustände
- Hover-States auf jedem Button/Link (leichter Hintergrund-Shift oder
  `translateY(-1px)` – kein Skalieren großer Flächen).
- Active-State: `transform: translateY(1px)` oder `scale(0.98)`.
- Transitions 180–260 ms, `cubic-bezier(0.2, 0.8, 0.2, 1)`.
- Sichtbarer Focus-Ring – Pflicht, nicht optional.
- `scroll-behavior: smooth` global.
- Navigation markiert aktive Seite.
- Animiert wird nur über `transform` und `opacity`.

### Inhalt / Copy
- Keine KI-Floskeln: kein "Elevate", "Seamless", "Unleash", "Next-Gen",
  "Game-changer", "Tapestry", "In the world of...", keine Ausrufezeichen
  in Erfolgsmeldungen, keine "Oops!"-Fehlermeldungen.
- Keine Lorem-Ipsum-Reste.
- Sentence case in jeder Überschrift.
- Zahlen wirken echt, nicht gerundet.
- Keine spekulativen Versprechen.

### Komponenten
- Generische "Border + Shadow + Weiß"-Cards vermeiden. Entweder nur
  Flächenfarbe, nur Spacing oder eine klar begründete Elevation.
- Nicht auf jeder Seite das Muster "ein Primary + ein Ghost" – Text-Links
  und Tertiär-Styles mischen.
- Pille-Badges ("New", "Beta") nicht inflationär.
- Keine Modals für simple Aktionen.
- Footer nicht als 4-Spalten-Link-Farm aufblähen.

### Ikonografie
- Keine Lucide/Feather als einzige Quelle. Für Fels sinnvoll: eigene,
  reduzierte SVG-Icons (Kanal, Tropfen, Schacht, Haus) mit einheitlicher
  Strichstärke und Linienendung.
- Keine Raketen/Schilde-Klischees.
- Alle Icons identische Stroke-Width und `stroke-linecap`.

### Code-Qualität
- Semantisches HTML: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`,
  `<aside>`, `<footer>`.
- Keine Inline-Styles außer begründeten Ausnahmen.
- Relative Einheiten (`rem`, `ch`, `%`, `clamp()`) statt harter Pixel.
- Klare `alt`-Attribute (oder `aria-hidden="true"` bei rein dekorativen).
- Z-Index-Skala in CSS-Variablen, keine Zauberzahlen wie `9999`.
- Keine toten Kommentare, keine dead-Links (`href="#"`).
- Alle Meta-Tags gesetzt (`title`, `description`, `og:*`).

### Strategische Auslassungen (typische KI-Lücken)
- Rechtliche Links im Footer (Impressum, Datenschutz) vorhanden und
  lokal verlinkt.
- Jede Seite hat einen Weg zurück (Logo-Link, Nav aktiv).
- Custom 404-Seite vorhanden.
- Formulare (falls vorhanden) validiert client-seitig.
- Skip-Link auf jeder Seite.

## Upgrade-Techniken (nach Bedarf einsetzen)

### Typografie
- Fluid Type via `clamp()`.
- Optisch ausgleichende `letter-spacing`-Anpassungen pro Größe.
- Headline-Split: kleiner Eyebrow + großer Hauptsatz + ruhiger Sub.

### Layout
- Bewusster Bruch mit Symmetrie (z. B. Bild leicht aus dem Grid).
- Überlappende Elemente mit negativen Margins.
- Split-Section (Text ↔ Bild / Panel) statt 3-Spalten-Feature.

### Motion
- Staggered Entry via `@keyframes` + `animation-delay`.
- `prefers-reduced-motion: reduce` respektieren und Animationen abschalten.

### Oberflächen
- Getönte Schatten (Marineblau-Hue).
- Feines Noise-Overlay als `::after` auf `body` (sehr niedrige Opazität).
- Ränder 1 px mit leichtem Innenschatten für "Glas"-Effekt – sparsam.

## Fix-Priorität

1. Font-Setup (System-Stack mit Charakter + Fallbacks).
2. Farbpalette bereinigen (eine Akzentfarbe, eine Graufamilie).
3. Hover/Active/Focus-States auf allen interaktiven Elementen.
4. Layout und Spacing neu ordnen (Grid, `clamp()`, Container).
5. Generische 3-Karten-Muster ersetzen.
6. Feinschliff Typo-Skala.

## Harte Regeln

- Keine Tailwind-Einführung.
- Keine externen Schriften/CDNs ohne Rücksprache.
- Keine neuen Abhängigkeiten.
- Keine inhaltlichen Versprechen erfinden.
- Änderungen klein und reviewbar halten.
- Nach jeder Änderung kurz erklären, welche Audit-Punkte adressiert wurden.

*Quelle/Inspiration: `skills/redesign-skill/SKILL.md` aus
`github.com/Leonxlnx/taste-skill` – übersetzt, gekürzt und auf diesen
Workspace angepasst.*
