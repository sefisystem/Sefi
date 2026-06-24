# SEFI – World Cup 2026 Live Tracker
## Deploy guide — ~10 minutes, completely free

---

## DATA SOURCES (no keys needed!)

| Source | What it gives | Cost |
|--------|--------------|------|
| worldcup26.ir | Live scores, real-time status | FREE, no key |
| openfootball GitHub | Goals, scorers, results | FREE, no key |

Both are automatic. No signup. No API key. The app uses worldcup26.ir
as primary and falls back to openfootball if it's unavailable.

---

## YOU ONLY NEED ONE KEY — Anthropic (for AI Brain)

Get it free at: https://console.anthropic.com
→ API Keys → Create Key
Looks like: sk-ant-...

---

## STEP 1 — Create GitHub repo

1. Go to https://github.com → Sign up free
2. Click "+" → New repository → name: sefi-wc2026
3. Set to Public → Create repository
4. Upload ALL files from this folder (drag and drop)
5. Click "Commit changes"

---

## STEP 2 — Deploy to Netlify

1. Go to https://netlify.com → Sign up with GitHub (free)
2. "Add new site" → "Import from Git" → pick sefi-wc2026
3. Build settings:
   - Build command: (leave empty)
   - Publish directory: public
4. Click "Deploy site" — live in ~30 seconds

---

## STEP 3 — Add your ONE key to Netlify

1. Site Settings → Environment Variables
2. Add:
   Key:   ANTHROPIC_API_KEY
   Value: sk-ant-YOUR_KEY_HERE
3. Save → Redeploy

That's it. Scores work WITHOUT this key.
The AI Brain explanation feature needs this key.

---

## STEP 4 — Install on phone

iPhone: Open site in Safari → Share → "Add to Home Screen"
Android: Open site in Chrome → 3 dots → "Install app"

---

## What works

| Feature | No key | With Anthropic key |
|---------|--------|--------------------|
| Live schedule & countdown | ✅ | ✅ |
| Real scores (worldcup26.ir) | ✅ | ✅ |
| Goal scorers | ✅ | ✅ |
| Delay / penalty detection | ✅ (rules) | ✅ (Claude AI) |
| AI explains decisions | ❌ | ✅ |
| Auto data fixes | ✅ (rules) | ✅ (Claude AI) |

---

## File structure

sefi-wc2026/
├── netlify.toml              ← Netlify config
├── README.md                 ← This file
├── .env.example              ← Key reference
├── netlify/functions/
│   ├── ai.js                 ← Claude AI proxy (secure)
│   └── scores.js             ← Free scores proxy (no key)
└── public/
    ├── index.html            ← Full app
    ├── manifest.json         ← PWA install config
    ├── sw.js                 ← Offline support
    └── icons/                ← Home screen icons
