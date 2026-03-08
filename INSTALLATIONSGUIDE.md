# Feltnotat — Installationsguide

## Hvad er dette?
Feltnotat er en PWA (Progressive Web App) — den fungerer som en app på din Android-telefon, 
men kræver ingen Play Store og ingen APK-installation.

---

## Sådan installerer du den på Android

### Trin 1: Upload filerne
Du skal have alle 3 filer tilgængeligt via en URL. Brug én af disse metoder:

**Mulighed A — GitHub Pages (gratis, anbefalet):**
1. Lav en gratis konto på github.com
2. Opret et nyt repository (f.eks. "feltnotat")
3. Upload `index.html`, `manifest.json` og `sw.js`
4. Gå til Settings → Pages → Source: main branch
5. Din app er nu tilgængelig på: https://DITBRUGERNAVN.github.io/feltnotat/

**Mulighed B — Netlify Drop (hurtigst):**
1. Gå til https://app.netlify.com/drop
2. Træk hele mappen ind på siden
3. Du får en gratis URL med det samme

---

### Trin 2: Installér som app på Android
1. Åbn URL'en i **Google Chrome** på din telefon
2. Vent 3-5 sekunder på at siden loader
3. Tryk på de **3 prikker** øverst til højre i Chrome
4. Vælg **"Føj til startskærm"** eller **"Installér app"**
5. Tryk "Installér" / "Tilføj"

Appen vises nu på din startskærm ligesom en rigtig app! ✅

---

## Funktioner
- ✏️ **Skriv noter** med tag-kategori (Observation, Måling, Foto, Hændelse, Note, Advarsel)
- 📍 **GPS-koordinater** kan vedhæftes hvert notat
- 🏷️ **Session/lokalitet** til at gruppere noter
- 📋 **Tidslinje** med dato-gruppering og filtrering
- 📤 **Eksport** som TXT eller CSV
- 🔌 **Offline** — virker uden internet efter første besøg
- 💾 Data gemmes lokalt på telefonen

---

## Filer
- `index.html` — selve appen
- `manifest.json` — PWA-konfiguration
- `sw.js` — service worker til offline-funktionalitet
