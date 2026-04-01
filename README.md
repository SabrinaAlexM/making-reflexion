# Making Reflexions-App

Eine interaktive Reflexions-App für den Making-Prozess mit vier Phasen, Reflexionskarten, Vertiefungsfragen und phasenspezifischen Tools.

## Funktionen

- 🔍 **Recherche** — Quellen-Sammler Tool
- 🧭 **Ideenfindung** — Ideen-Vergleich Tool
- 🚀 **Entwickeln** — Tages-Journal Tool
- ✅ **Testen** — Test-Protokoll Tool
- Diagnose-Flow (3 Fragen → Phase wird empfohlen)
- Vertiefungsfragen auf jeder Reflexionskarte
- Hell- und Dunkelmodus
- Onboarding für neue Nutzer:innen

## Deployment auf Vercel (via GitHub)

### Schritt 1 — GitHub Repository erstellen
1. Gehe auf [github.com](https://github.com) → **New repository**
2. Name z.B. `making-reflexions-app`
3. Sichtbarkeit: Public oder Private
4. **Create repository** klicken

### Schritt 2 — Dateien hochladen
1. Im neuen Repository: **Add file → Upload files**
2. Lade diese drei Dateien hoch:
   - `index.html`
   - `vercel.json`
   - `README.md`
3. **Commit changes** klicken

### Schritt 3 — Vercel verbinden
1. Gehe auf [vercel.com](https://vercel.com) → **New Project**
2. **Import Git Repository** → dein GitHub Repo auswählen
3. Framework Preset: **Other**
4. Keine weiteren Einstellungen nötig
5. **Deploy** klicken

### Schritt 4 — Fertig!
Vercel gibt dir eine URL wie `making-reflexions-app.vercel.app`.  
Bei jedem Push auf GitHub wird automatisch neu deployed.

## Später: KI-Coach hinzufügen

Wenn du später den KI-Coach einbauen möchtest:
1. Vercel-Projekt → **Settings → Environment Variables**
2. `ANTHROPIC_API_KEY` = dein API-Key eintragen
3. Das Projekt muss dann zu Next.js migriert werden — melde dich einfach!

## Technologie

Reines HTML/CSS/JavaScript — kein Build-Schritt, keine Dependencies.  
Funktioniert in jedem modernen Browser.
