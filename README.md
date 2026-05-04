# AI Email Agent 🚀

AI Email Agent is a fully autonomous framework that syncs with Gmail, uses Gemini 2.5 AI to classify/summarize/draft emails, provides real-time WebSockets to a React dashboard, and orchestrates digest notifications via Telegram and n8n cron schedules.

## Quick Start (Dockerized)

### 1. Configure the Environment
Simply duplicate the `.env.example` file and rename it to `.env`. Fill in all required credentials.
```bash
cp .env.example .env
```

*   **Google OAuth:** Procure a `Client ID` and `Client Secret` from [Google Cloud Console](https://console.cloud.google.com).
*   **Gemini API:** Obtain a `GEMINI_API_KEY` from [Google AI Studio](https://aistudio.google.com).
*   **Telegram Bot:** Chat with `@BotFather` on Telegram to get your `BotToken`.

### 2. Build and Run the Stack
Launch the entire 4-container ecosystem (C# API, React Frontend, SQL Server, and n8n) via Docker Compose.
```bash
docker compose up -d --build
```
*Wait ~1-2 minutes for the database to fully initialize.*

### 3. Authenticate with Google
Because this is autonomous, you only need to grant it access **once**:
1. Open your browser and navigate to: `http://localhost:5000/auth/gmail/login`
2. Follow the consent screen. 
3. The server will capture the `Refresh Token` and store it securely in SQL Server. Your API is now fully authorized!

### 4. Enable N8N Orchestration (Optional)
The system operates autonomously using HTTP endpoints. If you wish to use n8n as your visual cron-scheduler:
1. Open `http://localhost:5678` (N8n Dashboard).
2. Go to **Workflows -> Import from File**.
3. Import the `n8n/workflows/email-poller.json` (Triggers sync every 5 mins).
4. Import the `n8n/workflows/daily-digest.json` (Triggers telegram summary daily).

## Architecture Highlights
*   **SignalR Event Hub:** Real-time push capability from Backend directly into the React UI (`/emailHub`).
*   **Gemini Backoff Retry:** Safely handles Google Free Tier 429 Limit Quotas.
*   **Multi-Stage Docker:** Production ready Nginx alpine layer for Frontend and `.NET 9.0` for Backend.
