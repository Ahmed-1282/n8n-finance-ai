# Automated AI Financial Analyst (n8n)

An automated, serverless-style workflow built in [n8n](https://n8n.io/) that acts as a personal financial analyst. It pulls daily market news, uses Google Gemini to extract the most critical macroeconomic trends, and pushes a concise summary directly to a private Discord channel.

## Tech Stack

- **Engine:** n8n (Self-hosted via Docker)
- **Data Source:** Yahoo Finance RSS
- **Data Processing:** Vanilla JavaScript (n8n Code Node)
- **AI Brain:** Google Gemini (`gemini-2.5-flash`)
- **Delivery:** Discord Webhooks

## How the Pipeline Works

1. **Schedule Trigger:** Fires automatically every day at 4:00 PM (Asia/Karachi).
2. **RSS Extraction:** Pulls the latest global financial headlines and articles from Yahoo Finance.
3. **Data Formatting (JS):** A custom JavaScript node parses the JSON array and compiles the top 5 articles into a single, clean text prompt.
4. **AI Analysis:** Google Gemini reads the compiled text and is prompted to act as a Senior Financial Analyst, outputting the top 3 market movements in under 150 words.
5. **Discord Alert:** The AI's output is sent via a Discord Webhook directly to your phone/desktop.

## Quick Start Guide

### Prerequisites

- Docker & Docker Compose installed on your machine.
- A free [Google AI Studio](https://aistudio.google.com/) API key.
- A Discord Webhook URL.

### 1. Spin up the Environment

Clone this repository and start the n8n Docker container:

```bash
git clone https://github.com/Ahmed-1282/n8n-finance-ai.git
cd n8n-finance-ai
docker compose up -d
```

### 2. Import the Workflow

1. Open the n8n editor at `http://localhost:5678`.
2. Go to **Workflows** > **Import from File**.
3. Select `finance_ai_workflow.json` from this repo.

### 3. Add Your Credentials

Inside the n8n editor, set up the following credentials:

- **Google Gemini:** Add your Google AI Studio API key.
- **Discord:** Add your Discord Webhook URL to the Discord node.

### 4. Activate

Toggle the workflow to **Active** and it will run on schedule automatically.

## Project Structure

```
n8n-finance-ai/
├── docker-compose.yml           # Docker configuration for n8n
├── finance_ai_workflow.json     # Exportable n8n workflow definition
├── .gitignore                   # Ignores n8n_data/ and .env
└── README.md
```

## License

This project is open source and available under the [MIT License](LICENSE).
