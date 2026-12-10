# 🇰🇪 NairobiSignal

**A signal pipeline for Kenyan tech and business news.**

NairobiSignal pulls articles from Kenyan tech and business RSS feeds, scores each one with a keyword-weighted rule set for capital, policy and strategy signals, stores the results in Supabase, and shows them in a Next.js dashboard backed by a small FastAPI API.

> **Status:** Runs locally · no public deployment (the earlier Vercel deployment is offline) · no automated tests yet

## Evidence at a Glance

| Claim | Evidence | Type |
|---|---|---|
| Ingestion, scoring and dashboard run end to end | Quick Start below, against your own Supabase project | Local run |
| Scoring is transparent | Keyword weights in [`processing/score_signal.py`](./processing/score_signal.py); no model calls | Source code |
| March 2026 baseline figures | Reported from the project's own Supabase data (see [Baseline](#-baseline-march-2026)) | Reported, not reproducible from this repo |

Not claimed: a live service, real-time coverage, or investment advice. The scores rank headlines for a person to read; they do not judge whether a story is accurate or important.

---

## 🏗️ System Architecture

The project follows a **Decoupled Data Pipeline** architecture, separating high-frequency ingestion from the presentation layer.
```mermaid
graph TD
    subgraph Ingestion
        A[RSS sources<br/>Supabase sources table] -->|Fetch| B(Ingestion Engine)
        B -->|v1.5 Scoring| C{Signal Scorer}
        C -->|High Signal| D[(Supabase DB)]
    end

    subgraph Bridge
        D -->|SQL Aggregation| E[FastAPI REST API]
        E -->|JSON| F[Momentum Endpoint]
    end

    subgraph Dashboard
        F -->|Fetch| G[Momentum Chart]
        G --> H[NairobiSignal Dashboard]
        D -->|Fetch| I[Signal Cards]
        I --> H
    end
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Backend | Python 3.12, FastAPI, Uvicorn |
| Database | Supabase (PostgreSQL) |
| Frontend | Next.js 16 (App Router), TypeScript |
| Styling | Tailwind CSS v4 |
| Charts | Recharts |
| Scheduling | Crontab (4x daily) |
| Email | Resend API |

---

## 🚀 Quick Start

### 1. Clone the repository
```bash
git clone git@github.com:arapkirui513-hub/nairobi-signal.git
cd nairobi-signal
```

### 2. Set up environment variables
```bash
cp .env.example .env
```

Fill in your Supabase URL and key in the `.env` file.

### 3. Install Python dependencies
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 4. Start the backend engine
```bash
uvicorn api.main:app --reload --port 8000
```

### 5. Launch the dashboard

Open a second terminal:
```bash
cd frontend
npm install
npm run dev
```

### 6. Access the dashboard
```
http://localhost:3000
```

---

## 📊 Core Features

- **v1.5 Scoring Lens** — Filters noise to surface high-impact signals only
- **Weekly Momentum Chart** — Visualizes capital vs policy signal split by week
- **Source feed** — RSS sources such as TechCabal, Kenyan Wall Street and TechTrends KE, listed in the Supabase `sources` table
- **Automated Briefing** — Daily email digest of signals scoring above 5.0
- **Noise Suppression** — Hard zero scoring for gambling, gossip, and meme coins

---

## 📡 Signal Scoring

| Signal Type | Score | Example |
|-------------|-------|---------|
| Tectonic — $10M+ raise | +10.0 | Spiro raises $50M |
| Policy — CBK directive | +6.5 | CBK phone masking approval |
| Growth — expansion | +2.5 | M-PESA regional launch |
| Noise — gambling | -10.0 | Aviator winner story |

---

## 📈 Baseline (March 2026)

These figures were reported from the project's Supabase database on 2 March 2026. The repository does not include that data, so they cannot be reproduced from a fresh clone.

- **128 articles** scored as of March 2, 2026
- **550% surge** in capital signals week of Feb 23
- **94% noise suppression** rate
- **8 high-signal briefings** sent this cycle

---

## 🔒 Environment Variables
```bash
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_anon_key
RESEND_API_KEY=your_resend_key
ENVIRONMENT=development
```

---

## ⚠️ Known Limitations

1. **No public deployment.** `render.yaml` describes a Render API service and the frontend was on Vercel, but neither is running now.
2. **No automated tests.** Scoring rules and API routes are checked by hand only.
3. **Keyword scoring is brittle.** Weights are hand-set; a story can score high on a matching word with no real signal, or miss a real signal phrased differently. There is no labelled set measuring precision.
4. **`run_pipeline.sh` is out of date.** It calls `ingestion/playwright_fetch.py`, which now lives in `archive/`, and uses a hard-coded local path. Run the steps by hand until it is updated.
5. **Source list lives in the database.** The feeds are rows in Supabase, so the repo alone does not show which sources are active.

---

*Built for Kenya's investment and founder community.*
