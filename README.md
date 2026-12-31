# Tanden Poetsen 🦷

Een vriendelijke tandenpoets-app voor kinderen op tablet of mobiel. Poets 2 minuten lang alle tandjes schoon met een interactieve animatie.

## PWA

Deze app is een Progressive Web App (PWA). Je kunt hem installeeren op je mobiel of tablet:

- **Android (Chrome)**: Open de URL, tik op het menu (⋮) → "App installeren" of "Toevoegen aan startscherm"
- **iOS (Safari)**: Open de URL, tik op delen → "Zet op beginscherm"

Na installatie werkt de app ook offline.

## Instellingen

Tik op het tandwiel linksboven om het settings-paneel te openen:

- **Poetstijd**: stel de timer in met de grote slider (1–5 minuten, in stappen van 30 seconden)
- **Thema**: kies uit Standaard (blauw), Jungle (vliegende blaadjes, vuurvliegjes en zwaaiend gras), Disco (fellere lichtbundels, subtiele neonringen, veel sterren en een equalizer) en Lava (stijgende lavablobs, veel vonken en gloeiende scheuren). De drie laatste thema’s hebben extra beweging; Standaard blijft rustig.

Je keuzes worden bewaard en blijven behouden na het sluiten van de app. Een gewijzigde poetstijd geldt direct: tijdens het poetsen start de timer opnieuw vanaf nul met de nieuwe duur.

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
