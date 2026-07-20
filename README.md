# Bargain Hunter

An intelligent price tracking web application that monitors products across supported e-commerce platforms, maintains historical price data, detects price drops, and notifies users through Telegram. The application combines automated web scraping with AI-powered fallback analysis to provide reliable product monitoring.

---

## Features

- Track products from supported e-commerce websites.
- Monitor price changes automatically.
- Store historical price data.
- Interactive dashboard for managing tracked products.
- Telegram notifications when products reach the target price.
- AI-powered fallback analysis using Google Gemini.
- Scheduled background price monitoring.
- Docker support for deployment.
- SQLite database for persistent storage.

---

## Tech Stack

### Backend

- Python
- Flask
- SQLAlchemy
- APScheduler
- Gunicorn

### Database

- SQLite

### Web Scraping

- Playwright

### AI

- Google Gemini API

### Notifications

- Telegram Bot API

### Deployment

- Docker

---

## Project Structure

```text
Bargain-Hunter/
│
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── database.py
│   ├── models.py
│   ├── routes.py
│   ├── scheduler.py
│   └── scraper.py
│
├── templates/
│   ├── base.html
│   └── dashboard.html
│
├── Dockerfile
├── requirements.txt
├── run.py
└── README.md
```

---

## How It Works

```
User adds product URL
          │
          ▼
Store product in database
          │
          ▼
Background scheduler checks prices
          │
          ▼
Playwright scrapes product data
          │
          ▼
If scraping fails
          │
          ▼
Gemini AI analyzes page data
          │
          ▼
Compare current price with target price
          │
          ▼
Store updated price history
          │
          ▼
Send Telegram notification if target price is reached
```

---

## Features Overview

### Product Tracking

Track products by providing their product URL and desired target price.

### Automated Price Monitoring

A background scheduler periodically checks tracked products for price updates.

### Price History

Every successful price check is stored, allowing users to analyze price trends over time.

### AI Fallback

If conventional scraping fails due to website changes or anti-bot measures, the application uses Google Gemini to assist in extracting relevant product information.

### Telegram Alerts

Users receive instant Telegram notifications whenever a product's price falls below the specified target.

---

## Installation

Clone the repository.

```bash
git clone https://github.com/Phinix-Morgan/Bargain-Hunter.git
cd Bargain-Hunter
```

Create a virtual environment.

```bash
python -m venv .venv
```

Activate it.

### Linux / macOS

```bash
source .venv/bin/activate
```

### Windows

```bash
.venv\Scripts\activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Install Playwright browser.

```bash
playwright install chromium
```

---

## Environment Variables

Create a `.env` file in the project root.

```env
GEMINI_API_KEY=your_gemini_api_key
SECRET_KEY=your_secret_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_CHAT_ID=your_telegram_chat_id
```

---

## Running the Application

```bash
python run.py
```

The Flask development server will start locally.

---

## Docker

Build the Docker image.

```bash
docker build -t bargain-hunter .
```

Run the container.

```bash
docker run -p 5000:5000 bargain-hunter
```

---

## Dependencies

Major libraries used include:

- Flask
- SQLAlchemy
- Playwright
- APScheduler
- Gunicorn
- Google GenAI SDK
- Requests
- Python Dotenv

---

## Future Improvements

- Support additional e-commerce platforms.
- User authentication.
- Email notifications.
- Browser extension.
- Mobile application.
- Product availability tracking.
- Price prediction using Machine Learning.
- Advanced analytics dashboard.
- Multiple notification channels (Discord, Slack, Email).

---

## What I Learned

This project helped me gain practical experience with:

- Flask application architecture
- RESTful backend development
- Web scraping using Playwright
- Database design with SQLAlchemy
- Background task scheduling
- Docker containerization
- AI integration with Google Gemini
- Telegram Bot API
- Environment variable management
- Deploying production-ready Python applications

---

## License

This project is licensed under the MIT License.
