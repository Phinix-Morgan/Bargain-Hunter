# Bargain Hunter

**Track product prices, build a history of price changes, and receive alerts when a product reaches your target price.**

Bargain Hunter is a self-hosted Flask web application for monitoring online product listings in INR. It combines headless Chromium scraping, Gemini-powered extraction and deal analysis, a persistent SQLite database, scheduled price checks and optional Telegram notifications.

[Quick start](#quick-start) · [Configuration](#configuration) · [Usage](#usage) · [Docker deployment](#docker-deployment) · [HTTP interfaces](#http-interfaces)

## Overview

Add a product URL and a desired target price. The application attempts an immediate price fetch, stores the product locally, and checks tracked URLs every 30 minutes while the service is running. The dashboard shows recent prices, historical statistics and Gemini-generated deal analysis. When a recorded price reaches or falls below the target, the service attempts to send a Telegram notification.

| Capability | Behavior |
| --- | --- |
| Product monitoring | Headless Chromium via Playwright, using rupee price patterns and JSON-LD product metadata. |
| Extraction fallback | Gemini 2.5 Flash analyzes a limited raw HTML snippet when the browser cannot extract a price. |
| Price history | Stores the first successful price and subsequent price changes in SQLite. |
| Scheduled checks | APScheduler runs every 30 minutes; a manual check is also available. |
| Target alerts | Optional Telegram messages when a product crosses the configured threshold. |
| Deal analysis | Separate Gemini request using recent price history, target and aggregate statistics. |

The application does not have retailer-specific adapters or guarantee support for any particular shopping site. Results depend on each site's markup, access policy, currency and availability.

## Quick start

### Prerequisites

- Git (or download the repository ZIP).
- Python 3.11 recommended, matching the Docker base image.
- pip and Python's virtual environment module.
- Playwright Chromium and its platform-specific system dependencies for local runs.
- A Gemini API key for the Google GenAI client initialized at application startup and AI functionality.
- Internet connectivity for monitored websites, Gemini and optional Telegram delivery.
- Docker (optional; recommended on systems where Playwright dependencies are difficult to install).

No separately installed database server is needed; SQLite tables are created at startup.

### 1. Get the source

```bash
git clone https://github.com/Phinix-Morgan/Bargain-Hunter.git
cd Bargain-Hunter
```

### 2. Prepare the local environment

Linux/macOS, using Bash or Zsh:

```bash
python3.11 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m playwright install chromium
```

For Fish, use `source venv/bin/activate.fish` instead.

On a supported Debian/Ubuntu system, install the browser's required OS libraries with `python -m playwright install-deps chromium` (may require administrator privileges). For other Linux distributions, use the Docker workflow if system dependency installation is unsupported.

Windows PowerShell:

```powershell
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m playwright install chromium
```

The price-history date formatter uses POSIX-specific `strftime` flags, which can cause errors on native Windows. Docker or WSL is recommended when using the complete dashboard on Windows.

### 3. Configure environment variables

Create a file named `.env` in the repository root. Use the variables described in [Configuration](#configuration) below. The file is ignored by Git.

### 4. Start the application

For local development without Flask's automatic reloader (which can start a second scheduler):

```bash
python -m flask --app run:app run --host 127.0.0.1 --port 5000 --no-reload
```

Open **[http://localhost:5000](http://localhost:5000)**. The application initializes `instance/products_v2.db`, registers its routes and starts the background scheduler.

Press `Ctrl+C` to stop the service. Scheduled checks only run while the application process is running.

The repository's `python run.py` launcher is also available, but enables debug mode and the default reloader; avoid it for long-running monitoring.

## Configuration

Generate a random Flask secret:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Create `.env` with real values in place of these placeholders:

```dotenv
SECRET_KEY=replace-with-generated-random-secret
GEMINI_API_KEY=replace-with-your-gemini-api-key
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=
```

| Variable | Required | Purpose |
| --- | --- | --- |
| `SECRET_KEY` | Yes | Flask session and flash-message signing; startup fails when absent. |
| `GEMINI_API_KEY` | Yes for the current startup path | Initializes the Google GenAI client and enables extraction fallback and deal analysis. |
| `TELEGRAM_BOT_TOKEN` | No | Telegram bot authentication. |
| `TELEGRAM_CHAT_ID` | No | Destination chat for price alerts. |

Obtain a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey). The source selects `gemini-2.5-flash`; provider availability, access, quotas and fees may vary.

For optional Telegram notifications, create a bot through BotFather, initiate a conversation with it or add it to the intended chat, then provide the bot token and that chat's ID. Refer to the [Telegram Bot API](https://core.telegram.org/bots/api) for integration details. If either setting is missing, the service skips the notification attempt.

Never commit API keys, bot tokens, database files, or the Flask secret. The scraper may send a product URL and up to the first 20,000 characters of fetched HTML to Gemini; deal analysis sends product and price statistics. Only submit public product URLs that you are permitted to access, not private or authenticated pages.

## Usage

1. Open the dashboard and enter a public product page URL plus a target price in INR.
2. Submit the form. The application attempts to obtain the product name and current selling price.
3. Review the tracked product and its price history on the dashboard.
4. Use the manual refresh action to check products immediately, or leave the application running for scheduled checks.
5. Open the price-history view and optionally request Gemini deal analysis.
6. When notifications are configured, the service attempts to alert when a retrieved price is at or below the target.
7. Delete a tracked product to remove it and its associated history.

An initial fetch can take time because the application launches Chromium and may call an external AI service. Failed fetches can leave the current price unavailable until a later successful check.

## Architecture

```mermaid
flowchart TD
    U[Web dashboard] --> A[Flask routes]
    A --> DB[(SQLite)]
    A --> S[Product scraper]
    J[30-minute APScheduler job] --> S
    S --> P[Playwright Chromium]
    P --> Q{Price found?}
    Q -->|Yes| R[Extracted product and price]
    Q -->|No| G[Gemini HTML extraction]
    G --> R
    R --> DB
    R --> T{Price at or below target?}
    T -->|Eligible alert| TG[Telegram Bot API]
    DB --> H[Price history and statistics]
    H --> U
    H --> X[Gemini deal analysis]
    X --> U
```

### Storage and monitoring behavior

- The SQLite database is `instance/products_v2.db`; it is created automatically and ignored by Git.
- `Product` stores URL, name, current/target prices, last check time and alert state.
- `PriceHistory` stores product ID, recorded price and timestamp. The initial successful fetch is saved, and scheduled checks add a record only when a retrieved price differs from the stored current price.
- An alert is attempted when the target is met and the product is not already marked alerted. An above-target observation resets that flag. A failed notification is not reliably retried because the flag is set before delivery is confirmed.
- Each application process starts its own scheduler. The lock is process-local, not distributed.

### Technology stack

| Layer | Technology |
| --- | --- |
| Web application | Flask, Jinja |
| Storage | Flask-SQLAlchemy, SQLAlchemy, SQLite |
| Price extraction | Playwright Chromium, Requests, JSON-LD, regex |
| AI | Google GenAI SDK, Gemini 2.5 Flash |
| Scheduling | APScheduler |
| Notifications | Telegram Bot API |
| UI | HTML, CSS, JavaScript, Bootstrap, Chart.js |
| Deployment | Gunicorn, Docker, Python 3.11 |

## Docker deployment

Docker is the simplest way to install Chromium and its required system libraries together. From the repository root, after creating `.env`:

```bash
docker build -t bargain-hunter .
docker volume create bargain-hunter-data
docker run --rm --name bargain-hunter \
  --env-file .env \
  -p 127.0.0.1:5000:10000 \
  -v bargain-hunter-data:/app/instance \
  bargain-hunter
```

Visit **[http://localhost:5000](http://localhost:5000)**.

The Dockerfile listens on **container port 10000**, using a Gunicorn process with one worker, four threads and a 120-second timeout. Host port 5000 maps to container port 10000; change the host port if needed. The named volume preserves SQLite data across container removals and rebuilds. Keep `.env` outside the image, and supply it with `--env-file`.

Stop with `Ctrl+C` (foreground) or `docker stop bargain-hunter` from another terminal.

### Gunicorn without Docker (Linux/macOS)

From the configured environment:

```bash
gunicorn run:app --bind 127.0.0.1:5000 --workers 1 --threads 4 --timeout 120
```

Use a single worker to avoid multiple independent scheduler instances. A future multi-worker deployment needs a separately managed scheduler or cross-process job coordination.

## HTTP interfaces

| Method | Route | Behavior |
| --- | --- | --- |
| GET | `/` | Render tracked products dashboard. |
| POST | `/` | Add product via form fields `url`, `target_price`; redirect to dashboard. |
| GET | `/check-now` | Trigger a synchronous check of all tracked products; redirect. |
| GET | `/delete/<id>` | Delete product and history; redirect. |
| GET | `/api/price-history/<product_id>?days=30` | Return price history and summary as JSON. |
| POST | `/api/gemini-deal-analysis` | Return AI deal analysis or a neutral fallback as JSON. |

### Price history

For an existing tracked product (replace 1 with the product's actual ID):

```bash
curl 'http://localhost:5000/api/price-history/1?days=30'
```

Response fields: `has_data`, `labels`, `prices`, `lowest`, `highest`, `average`, `target`, `current`, and `count`. The default period is 30 days, bounded to 1–365. If no records exist in the requested period, the implementation falls back to available historical records.

### Deal analysis

`POST /api/gemini-deal-analysis` accepts JSON with `product_name`, `current`, `target`, `lowest`, `highest`, `average`, `count`, and `prices` (ordered from oldest to newest). The response contains `ok` and an `analysis` object with score, verdict, breakdown, trend, recommendation and confidence. On an AI failure, the route returns HTTP 200 with `ok: false`, an error and a neutral fallback analysis.

AI scores and recommendations are generated text, not calibrated financial forecasts. Verify the actual listing price and product details before acting.

## Repository structure

```text
Bargain-Hunter/
├── app/
│   ├── __init__.py       # Application factory and initialization
│   ├── config.py         # Environment settings
│   ├── database.py       # SQLAlchemy instance
│   ├── models.py         # Product and price history schemas
│   ├── routes.py         # Dashboard and JSON endpoints
│   ├── scraper.py        # Playwright and Gemini extraction
│   └── scheduler.py      # Periodic checks and Telegram alerts
├── templates/
│   ├── base.html
│   └── dashboard.html
├── requirements.txt
├── Dockerfile
└── run.py               # WSGI entry point and development launcher
```

The `instance/` directory and its SQLite database are generated at runtime.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Application fails to start | Ensure the root `.env` contains a random secret and valid Gemini key. |
| Chromium executable not found | Activate the environment and run `python -m playwright install chromium`; install OS dependencies or use Docker. |
| Unavailable/wrong price | Check listing availability, currency, markup and site access policies. A generic extraction heuristic can select an unrelated price. |
| Gemini failure | Check API key, model access, quota and network connectivity. The deal endpoint may return a neutral fallback. |
| No Telegram messages | Verify bot token, chat ID, chat permissions and service logs. Check whether the product has already been marked alerted. |
| Database disappears after container removal | Use the named volume mounted at `/app/instance`. |
| Duplicate scheduled checks | Disable the development reloader and keep Gunicorn to one worker. |
| Date formatting fails on Windows | Use Docker or WSL; the route uses POSIX-style date formatting. |

## Operational scope and security

Designed for trusted, single-user/local use. Do **not** expose the current implementation directly to the public internet: it has no authentication, accepts arbitrary HTTP(S) URLs without destination restrictions (server-side request forgery risk), has state-changing GET routes, and does not implement comprehensive request validation, CSRF protection or rate limiting. Restrict the service to trusted users and authorized public listings until these controls are implemented.

Price extraction is best-effort, does not validate supported currencies or retailers, and may return inaccurate values. Respect retailer terms and crawling restrictions; prefer official APIs where available. Gemini responses are not guaranteed to be correct, and alerts are not guaranteed to be delivered. No automated test suite or high-availability scheduler is included.

## License

The previous project documentation declared MIT; no standalone license file is present in this repository.
