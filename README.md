# EIMS: Enterprise Infrastructure Management System

EIMS keeps an organisation's computers, their Windows event logs and the results of checks on them in one searchable place. It also accepts evidence from machines that are never connected to the network: a portable collector runs from a USB drive, writes a JSON file, and the server imports it later.

I built it as my cooperative education project at KMITL in 2026.

> **Status: finished academic prototype, preserved at v0.3.0.** It has not been run in production and is not under active development. Work that was never merged is still visible in open pull requests.

![An asset record showing 18 collected Windows events, with an AI-written summary in Thai for each one](docs/assets/screenshots/event-evidence.png)

## Contents

[Problem](#problem) · [Features](#key-features) · [Architecture](#architecture) · [Stack](#technology) · [Run it](#run-it) · [Testing](#testing-and-validation) · [Limitations](#limitations) · [Documents](#project-documents)

## Problem

When a Windows machine without a monitoring agent fails, someone has to visit it, read the event logs by hand and write down what they find. Machines on isolated networks are worse, because nothing can be collected from them remotely. The findings then end up in separate files with no link to the asset they describe.

## Key features

- **Asset registry.** Computers and their hardware details, with a controlled set of lifecycle states and an audit log.
- **Offline evidence import.** A portable Windows collector reads the System and Application logs for the last 24 hours, up to 500 events by default. The server checks the file and skips events it has already stored, using a SHA-256 fingerprint of each event.
- **AI-assisted log analysis.** At most ten prioritised events per import are summarised using vector search over earlier knowledge. Each result is saved against the asset so a person can review it.
- **Search across everything.** `Ctrl+K` searches pages, assets, audit logs, event logs, USB scans, OCR records, telemetry, analyses and evaluations.
- **Timeline.** Audit entries, telemetry and Windows events in one ordered view.
- **OCR registration.** Reads asset stickers from photos.
- **Demo and secure modes.** Secure mode requires a JWT and an admin role for writes. Outside development, the server refuses to start with default secrets.

## Architecture

```mermaid
flowchart LR
    collector["Portable collector<br>offline Windows machine"] -->|JSON file| api["FastAPI backend"]
    agent["Agent or simulator"] -->|heartbeats and events| api
    api --> redis[("Redis<br>queue and cache")]
    redis --> worker["Telemetry worker"]
    worker --> pool["PgBouncer"]
    api --> pool
    pool --> db[("PostgreSQL 16<br>and pgvector")]
    api --> minio[("MinIO<br>uploaded files")]
    ui["Next.js dashboard"] <-->|REST and WebSocket| api
```

The backend is one application split into domains (`backend/domain/`): asset registry, telemetry, analyzer, search, timeline and evaluation. Telemetry goes through a Redis queue so that a burst of events does not wait on the database.

## Technology

| Part | Used |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy, Alembic |
| Data | PostgreSQL 16 with pgvector, PgBouncer, Redis, MinIO |
| Dashboard | Next.js, TypeScript |
| Monitoring | Prometheus, Grafana, Loki |
| Local setup | Docker Compose |

## Run it

You need Docker, Python and Node.js. The commands are for Windows PowerShell.

```powershell
copy .env.example .env             # then replace the example values
docker compose up -d               # PostgreSQL, PgBouncer, Redis, MinIO, monitoring

python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
alembic upgrade head
python -m uvicorn backend.main:app --reload    # http://localhost:8000/docs
```

In a second terminal:

```powershell
cd clients/dashboard
npm install
npm run dev                        # http://localhost:3001
```

`python simulate_traffic.py` sends sample telemetry. The [cheatsheet](CHEATSHEET.md) has the remaining commands and fixes for common problems.

`EIMS_AUTH_MODE=demo` is the default and needs no login. Use it only on a trusted computer or network. For anything else set `EIMS_AUTH_MODE=secure` and your own `EIMS_ADMIN_TOKEN`, `EIMS_JWT_SECRET_KEY` and `EIMS_ADMIN_PASSWORD`.

## Testing and validation

| What | Status | Evidence |
|---|---|---|
| API, telemetry, search, timeline, OCR upload and auth modes | Automated tests | [`tests/`](tests), run with `pytest` |
| Offline import on a field machine | Verified once, end to end | 49 stored events and 10 analyses for one machine, checked through the API and the browser ([abstract](docs/report/ABSTRACT_EN.md)) |
| Search speed | Measured on synthetic data | p50 37.9 ms and p95 61.9 ms, 30 requests against 10,000 assets and 90,000 log rows ([results](docs/BENCHMARK_RESULTS.md)) |
| Production use, high availability, security review | Not done | |

The speed figures come from one computer calling the API in-process, so they leave out the network.

## Limitations

- The AI summaries can be wrong. They are there to help a person start, not to decide anything.
- With a Gemini API key configured, event details are sent to Google to write the summary. Without one, it falls back to saved knowledge and web search results.
- Agent identity depends on a certificate fingerprint header that a reverse proxy must set. The Compose setup has no such proxy, so do not expose the telemetry endpoints to an untrusted network.
- The collector takes a snapshot when someone runs it. It does not monitor a machine continuously.
- **A benchmark script destroyed data on 10 September 2026.** It truncated four tables in the application database. The demo rows in those tables were rebuilt and the originals are gone. The script now has a safety check with its own test. The [roadmap](ROADMAP.md) has the full account.
- Most of the data in a demo is synthetic or reconstructed.

## Project documents

- Final report: [PDF](docs/report/final/EIMS_FINAL_COOP_REPORT_2026.pdf) · Poster: [PDF](docs/poster/EIMS_COOP_POSTER_2026.pdf) · Slides: [PDF](docs/presentation/EIMS_COOP_PRESENTATION_2026.pdf)
- Design: [plan](01_EIMS_MASTER_PLAN.md), [requirements](02_PRODUCT_REQUIREMENTS_DOCUMENT.md), [architecture](03_SOFTWARE_ARCHITECTURE_DOCUMENT.md), [database](04_DATABASE_DESIGN.md), [API](05_API_SPECIFICATION.md)
- History: [changelog](CHANGELOG.md), [roadmap](ROADMAP.md)
- Working on it: [contributing](CONTRIBUTING.md), [security policy](SECURITY.md), [code of conduct](CODE_OF_CONDUCT.md)

The design documents describe the intended system. Where they differ from the code, the code is right.

## License

Copyright 2026 EIMS Project Engineering Team and Ratthabhumi. All rights reserved. The source is public so it can be read and evaluated. It is not open source: using it commercially, changing it or redistributing it needs written permission. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
