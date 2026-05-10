# Telegram AI Bot

A Telegram bot built with Node.js and Telegraf that uses an OpenAI-compatible API to generate responses.

## Setup

1. Install dependencies:

```bash
npm install
```

2. Copy the example environment file and fill in your values:

```bash
cp .env.example .env
```

3. Edit `.env` with your configuration:

- `BOT_TOKEN` - Your Telegram bot token from [@BotFather](https://t.me/BotFather)
- `OPENAI_API_KEY` - Your OpenAI API key (or compatible provider key)
- `OPENAI_BASE_URL` - The base URL for the OpenAI-compatible API (default: `https://api.openai.com/v1`)

## Running the Bot

```bash
npm start
```

## Usage

- `/start` - Displays a welcome message
- Send any text message - The bot forwards it to the AI and replies with the generated response
