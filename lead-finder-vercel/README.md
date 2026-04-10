# Auriom AI — Lead Finder Machine (Vercel Edition)

## Deploy to Vercel (2 minutes)

### Option A: CLI Deploy
```bash
npm i -g vercel
cd lead-finder-vercel
vercel --prod
```

### Option B: GitHub Deploy
1. Push this folder to a GitHub repo
2. Go to https://vercel.com/new
3. Import the repo → Deploy

That's it. Vercel gives you a live URL like `https://lead-finder.vercel.app`.

## How It Works

```
Browser (lead-finder.vercel.app)
  │
  ├── GET /                        → Serves index.html
  │
  ├── POST /api/webhook/lead-finder
  │     └── Vercel rewrites → n8n.auriom.site/webhook/lead-finder
  │           └── Workflow 1: Google Maps → Places → Google Sheet
  │
  └── POST /api/webhook/get-persons
        └── Vercel rewrites → n8n.auriom.site/webhook/get-persons
              └── Workflow 2: Sheet → Gemini + Brave → Enriched contacts
```

Vercel proxies all `/api/webhook/*` calls server-side to your n8n instance, so there are zero CORS issues.

## n8n Setup Checklist

On https://n8n.auriom.site:

1. **Import** `workflow1_modified.json` and `workflow2_modified.json`
2. **Connect credentials**: Google Sheets, Google Maps API, Gemini, Brave Search
3. **Activate both workflows** (toggle ON)
4. **Test**: visit your Vercel URL and run a search

## Important: Timeout

Vercel's free tier has a **30-second function timeout**. If your n8n workflows take longer (large lead counts), upgrade to Vercel Pro (60s) or adjust the workflows to respond immediately with a job ID and poll for results.

## Project Structure

```
lead-finder-vercel/
├── public/
│   └── index.html          ← Dashboard (React via CDN, zero build)
├── vercel.json             ← Rewrites /api/webhook/* → n8n
├── workflow1_modified.json ← Import into n8n
├── workflow2_modified.json ← Import into n8n
└── README.md
```
