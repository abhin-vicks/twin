# Digital Twin

My digital twin answers questions about my professional career. It also
notifies me on Telegram when someone wants to connect or asks something
the twin can't answer.

## Telegram notifications

### Setup

1. In Telegram, message **@BotFather**, send `/newbot`, and follow the
   prompts. Copy the bot token it gives you.
2. Open a chat with your new bot and send it any message (e.g. "hi").
   The bot can't message you until you do this.
3. Get your chat ID by opening this URL in a browser (replace `<TOKEN>`
   with your token; don't share the URL or a screenshot of it):
   `https://api.telegram.org/bot<TOKEN>/getUpdates`
   Look for `"chat":{"id": ...}`.
4. Set these environment variables:
   - `TELEGRAM_TOKEN`
   - `TELEGRAM_CHAT_ID`

### Where to set the variables

- **Locally:** copy `.env.example` to `.env` and fill in your values.
  `.env` is gitignored and must never be committed.
- **On Render:** open your service, go to **Environment**, add both
  variables, and save. Redeploy if it doesn't happen automatically.
  Render does not read your local `.env` file.

### Earlier approach: ntfy

I first used ntfy.sh, but its free public server limits requests per IP,
which caused `429` errors on shared hosts like Render, so I switched to
Telegram.
