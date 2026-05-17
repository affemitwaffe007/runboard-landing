# Runboard Landing Page

Statische Landing-Page für Email-Capture (Warteliste). Mobile-first, Porsche-Minimal-Design.
Bestimmt für TikTok- / Instagram-Bio-Link.

---

## 🔁 RE-ENTRY — wenn du in einer neuen Session hier landest

**Sag dem Assistant:** *"lies landing/README.md und machen wir da weiter"*

### Stand 13.05.2026 (Abend) — was bisher passiert ist

- ✅ Landing-Page V1 gebaut: Minimal-Splash mit Hero ("DEIN NÄCHSTES ZIEL"), Email-Capture, optionalem Frage-Feld, DSGVO-Consent, Founder-Block, Footer
- ✅ Design: Porsche-Minimal (NIGHT/LIME/PAPER, Inter), mobile-first, Desktop-Breakpoint bei 720px
- ✅ Brevo-Setup komplett — Account `Runboard` (Free Tier, 300 Mails/Tag), Liste `Runboard Waitlist`, Double-Opt-In aktiv
- ✅ Brevo-Form-Action-URL + Field-Names + Brevo-Honeypot + Hidden-Inputs sind in `index.html` verkabelt
- ✅ **E2E-Test bestanden** — Leon hat lokal getestet, Email kam in Brevo-Liste an, Double-Opt-In-Mail wurde verschickt + bestätigt

### Was offen ist (in dieser Reihenfolge)

1. 🟡 **Eltern-Gespräch (KW 20)** — Voraussetzung für Privacy/Impressum-Texte mit Eltern-Daten (siehe `memory.md` Block "Familien-Vereinbarung")
2. 🟡 **Privacy V1 + Impressum V1 live deployen** auf `runboard-legal` GitHub-Pages-Repo (= Task #6 im Hauptprojekt)
3. 🟡 **4 Platzhalter in `index.html` ersetzen:** `REPLACE_WITH_PRIVACY_URL`, `REPLACE_WITH_IMPRESSUM_URL`, `REPLACE_WITH_INSTAGRAM_URL`, `REPLACE_WITH_TIKTOK_URL`
4. 🟡 **GitHub-Repo `runboard-landing` anlegen + Pages aktivieren** (siehe Schritt 2 unten)
5. 🟡 **Open-Graph-URL** in `index.html` auf echte GitHub-Pages-URL setzen
6. 🟡 **Instagram + TikTok-Accounts** mit 2FA anlegen, Bio-Link auf Landing setzen
7. 🟡 **Erstes öffentliches Posting** (KW 22-23 laut Marketing-Plan)

### Spätere V2-Ideen (nicht jetzt)

- JS-Submit-Abfangen für eigene Success-Page (statt Brevo-Redirect)
- Hero-Foto / App-Screenshot
- "How it works" Section
- Race-Counter live aus `data/races.ts`
- Countdown auf Launch (07.01.2027) ab Phase C
- Domain `runboard.at` (Phase C, ~12€/Jahr)

---

## Was die Seite tut

- Hook + USP-Erklärung (Race Matching + Discovery)
- Email-Capture-Form mit optionalem Frage-Feld
- Double-Opt-In über Brevo (DSGVO-konform)
- Links zu Privacy + Impressum (Platzhalter aktuell)
- Mini-Founder-Hinweis (Building-in-Public, KEIN Alter)

---

## Lokal testen

```powershell
# Browser-Doppelklick reicht, oder:
start landing/index.html

# Echter Test auf Handy im selben WLAN:
npx serve landing
```

Auf Handy: PC-IP-Adresse + Port aus `npx serve`-Output aufrufen.

**Achtung:** Lokal testen submitted ECHTE Daten an Brevo (weil die Action-URL live ist). Test-Submits einfach in Brevo wieder löschen.

---

## Vor dem Live-Gehen — 2 Schritte

### Schritt 1: Restliche URLs in `index.html` ersetzen

Vier Platzhalter müssen noch raus:

| Platzhalter | Was rein |
|---|---|
| `REPLACE_WITH_PRIVACY_URL` | URL zur Privacy Policy (z.B. `https://<dein-user>.github.io/runboard-legal/privacy`) |
| `REPLACE_WITH_IMPRESSUM_URL` | URL zum Impressum |
| `REPLACE_WITH_INSTAGRAM_URL` | Instagram-Profil-URL |
| `REPLACE_WITH_TIKTOK_URL` | TikTok-Profil-URL |

**Tipp:** Strg+H in VS Code → "Replace" auf jeden Platzhalter.

Privacy/Impressum-URLs werden erst klar, wenn das `runboard-legal` Repo (Task #6 im Hauptprojekt) live geht — also: nach dem Eltern-Gespräch.

### Schritt 2: GitHub-Repo anlegen + Pages aktivieren

1. Auf [github.com/new](https://github.com/new) Repo `runboard-landing` anlegen (Public)
2. Lokal:
   ```powershell
   cd landing
   git init
   git add .
   git commit -m "Initial landing page"
   git branch -M main
   git remote add origin https://github.com/<dein-user>/runboard-landing.git
   git push -u origin main
   ```
3. Auf GitHub im Repo: **Settings → Pages**
4. Source: `Deploy from a branch` → Branch `main` / Folder `/ (root)` → Save
5. ~1 Minute warten, URL erscheint: `https://<dein-user>.github.io/runboard-landing/`

### Schritt 3: Open-Graph-URL anpassen

In `index.html` Zeile mit `og:url` auf die echte URL setzen — wichtig für Link-Vorschauen
in TikTok / Instagram / WhatsApp.

```html
<meta property="og:url" content="https://<dein-user>.github.io/runboard-landing/" />
```

---

## Vor dem Live-Gehen — Rechtliche Voraussetzungen

**Wichtig:** Email-Adressen sind personenbezogene Daten. Vor dem Live-Schalten:

- [ ] **Eltern-Gespräch geführt** (siehe `memory.md`)
- [ ] **Privacy V1 live** auf `runboard-legal` (siehe Task #6 im Hauptprojekt)
- [ ] **Impressum V1 live** auf `runboard-legal`
- [ ] **Brevo-Account** auf Beta-Verantwortlichen registriert (Eltern oder Leon mit Eltern-Einverständnis)
- [ ] **Double-Opt-In** in Brevo aktiviert (Standard, aber prüfen)

Erst dann den Link öffentlich teilen.

---

## Spätere Erweiterungen (V2 / Phase B)

- Hero-Foto oder App-Screenshot statt reinem Text-Hero
- "How it works" Section (Strava verbinden → Match → Anmelden, in 3 Steps)
- Race-Counter live ("Aktuell 187 verifizierte Events")
- Beta-Tester-Stimmen (Social Proof, nach Phase B)
- Countdown auf Launch-Datum (Phase C, ab Dezember 2026)
- Eigene Domain `runboard.at` (Phase C, ~12€/Jahr)

---

## Files in diesem Ordner

```
landing/
├── index.html      # Seite selbst
├── styles.css      # Porsche-Minimal-Design
└── README.md       # diese Datei
```

Keine Build-Tools, kein npm. Plain HTML + CSS + bisschen JS. Bewusst simpel.
