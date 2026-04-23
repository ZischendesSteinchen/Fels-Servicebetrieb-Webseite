# Fels-Servicebetrieb – MVP-Website

Statische, moderne Unternehmenswebsite (HTML + CSS + wenig JavaScript),
umgesetzt auf Basis des Konzepts aus dem übergeordneten Projektordner
`fels-website-konzept`.

## Struktur

```
website/
├── index.html          – Startseite
├── leistungen.html     – Leistungen im Überblick & Detail
├── ueber-uns.html      – Unternehmen, Geschichte, Qualität
├── kontakt.html        – Kontakt, Ablauf, FAQ
├── impressum.html      – Pflichtangaben (Platzhalter, rechtlich zu prüfen)
├── datenschutz.html    – DSGVO-Hinweise (Platzhalter, rechtlich zu prüfen)
└── assets/
    ├── css/style.css   – Komplettes Styling (Grundfarben gemäß Konzept)
    └── js/main.js      – Mobile-Navigation, aktive Nav-Markierung
```

## Lokal anschauen

Einfach `index.html` im Browser öffnen – es werden keine Build-Tools,
Frameworks oder Server-Dienste benötigt.

Für sauberere relative Pfade alternativ einen lokalen Webserver starten,
z. B.:

```powershell
# Python 3
python -m http.server 8080
# dann im Browser: http://localhost:8080
```

## Grundfarben

- Primär (Marineblau): `#0F2A44`
- Akzent (Stahlblau):  `#3A6B9B`
- Hintergrund:         `#FFFFFF`
- Fläche / Alt-BG:     `#F4F6F9`
- Rahmen:              `#D9DEE6`
- Text (Anthrazit):    `#1E2530`

## Hinweise

- Alle Inhalte basieren ausschließlich auf den bestätigten
  Unternehmensinformationen aus dem Konzept.
- Impressum und Datenschutz sind als **Platzhalter** gekennzeichnet und vor
  der Veröffentlichung rechtlich zu prüfen.
- Ein Kontaktformular ist bewusst nicht enthalten, um die
  Datenschutzanforderungen nicht zu präjudizieren (siehe
  `08-ergaenzungsvorschlaege.md`).
