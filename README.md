# FMCSA Carrier Finder

![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white)
![Python](https://img.shields.io/badge/Python-CLI-3776AB?logo=python&logoColor=white)

A web app and CLI that scan MC numbers on the FMCSA SAFER system and keep only **Active Authorized Carriers** (not brokers). The browser UI handles single lookups and large range scans with live progress, pause/resume, and CSV/Excel export; the Vercel serverless function does the actual SAFER queries from US-based servers, so no VPN is needed for most users.

## Features

- **Quick MC lookup** — check one MC number and see carrier details immediately
- **Batch scanner** — scan a range such as `1700001` to `1700100` (or thousands of numbers)
- **Real-time progress** — live stats, ETA, and progress bar with pause/resume
- **CSV and Excel export** of matching carriers
- **Connection monitor** — shows whether the FMCSA endpoint is reachable
- **Scan log** — console-style activity feed
- **Dark glassmorphism UI**
- **Python CLI** (`main.py`) for offline/local scanning with checkpoints and retry logic

## How it works

```text
Browser UI
   │  batches of MC numbers
   ▼
/api/check-mc  (Vercel serverless, Node + Cheerio)
   │  GET safer.fmcsa.dot.gov/query.asp
   ▼
HTML snapshot parsed in two phases
   └─ keeps Entity Type = CARRIER and USDOT Status = ACTIVE
```

The parser handles SAFER's deeply nested tables carefully: labels such as “Entity Type:” appear both in the explanatory header and in the real data rows, so it locates the genuine data section before reading fields.

## Web app

### Local development

```bash
npm install
npx vercel dev
```

`vercel.json` routes `/api/*` to `api/check-mc.js` and pins the function to the `iad1` region with a 10s duration and 256 MB memory.

### Deploy

```bash
npx vercel --prod
```

No environment variables are required for the hosted version.

## Python CLI

The repository also includes the original Python scanner:

```bash
pip install -r requirements.txt
python main.py --start 1700001 --end 1700100
python main.py --start 1700001 --end 1800000 --workers 5
python main.py --resume
```

Defaults live in `config.py`:

| Setting | Default |
| --- | --- |
| `DEFAULT_MC_START` / `DEFAULT_MC_END` | `1700001` / `1700100` |
| `REQUIRED_ENTITY_TYPE` | `CARRIER` |
| `REQUIRED_STATUS` | `ACTIVE` |
| `REQUEST_TIMEOUT` | `30` s |
| `DELAY_BETWEEN_REQUESTS` | `1.0` s |
| `MAX_RETRIES` / `RETRY_DELAY` | `3` / `5` s |
| `MAX_WORKERS` | `3` |

> The SAFER site blocks some regions, so connect a VPN if you run the Python scanner locally and requests time out.

## Project structure

```text
pythontool/
├── api/check-mc.js     # Vercel serverless proxy + SAFER parser
├── config.py           # Python CLI configuration
├── main.py             # Python scanner entry point
├── scraper.py          # Query and parse logic for the CLI
├── output_handler.py   # CSV/Excel helpers
├── server.js           # Local static/API helper
├── vercel.json         # Routing + function settings
├── package.json
└── requirements.txt
```

## Notes

- FMCSA SAFER is a public service; keep batch sizes reasonable and polite.
- Only `CARRIER` entities with `ACTIVE` status are returned by design; brokers and inactive records are filtered out.
