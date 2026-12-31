# Tanden Poetsen 🦷

Een vriendelijke tandenpoets-app voor kinderen op tablet of mobiel. Poets 2 minuten lang alle tandjes schoon met een interactieve animatie.

## PWA

Deze app is een Progressive Web App (PWA). Je kunt hem installeeren op je mobiel of tablet:

- **Android (Chrome)**: Open de URL, tik op het menu (⋮) → "App installeren" of "Toevoegen aan startscherm"
- **iOS (Safari)**: Open de URL, tik op delen → "Zet op beginscherm"

Na installatie werkt de app ook offline.

## Lokaal draaien

Geen build-stap nodig. Open `index.html` in een browser, of serveer de map:

```bash
python3 -m http.server 8080
```

## Bestanden

| Bestand | Beschrijving |
|---|---|
| `index.html` | De volledige app (HTML/CSS/JS in één bestand) |
| `manifest.json` | PWA manifest |
| `sw.js` | Service worker voor offline support |
| `icons/` | App-iconen (192px en 512px) |
