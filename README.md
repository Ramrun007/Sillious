# Sillious

Sillious is a small private Discord bot with some useful and fun features, powered entirely by self-hosted n8n workflows.

## Features (as of 28.12.2026)
- **Fun & Social:** `/boop`, `/hug`, `/cuddle`, `/kiss`, `/pat`, `/bap`, `/lick`, `/gnaw`, `/bite`, `/carry`, `/fox`
- **Utilities:** `/convert`, `/bookmark`, `/quote`, `/since`, `/echo`, `/aidetect` *(Restricted Access)*
- **General:** `/info`, `/credits`

## Prerequisites
- **n8n Instance:** This bot was created and runs inside a self-hosted **n8n** workflow (`discord-bot.json`).
- **Discord Application:** A Discord bot created in the [Discord Developer Portal](https://discord.com/developers/home) with a valid **Bot Token** and **Public Key**.
- **Signature Verification Proxy:** Because Discord requires cryptographic Ed25519 signature verification for webhook-based Interactions Endpoints (which n8n cannot handle natively out of the box), a lightweight proxy service is required in front of the n8n webhook to verify incoming requests and forward them to n8n.
- **Registered Slash Commands:** To use the commands in Discord, they first need to be registered via the Discord API for your application/guild.
- **External API Credentials (Optional):** Depending on the commands you use, you will need to configure credentials inside n8n (e.g., Sightengine API keys for `/aidetect` and your Discord Bot Token for API calls).

## Setup
1. **Import Workflow:** Import `discord-bot.json` into your n8n instance.
2. **Configure Credentials:** Set up your `Discord Bot Auth` (Header Auth) and any required API credentials inside n8n and link them to the HTTP Request nodes.
3. **Configure Webhook & Proxy:** Point your signature verification proxy to your n8n webhook URL (`/webhook/discord-interactions`) and set your public proxy URL as the **Interactions Endpoint URL** in the Discord Developer Portal.
4. **Register Commands & Activate:** Register the slash commands with Discord and set the n8n workflow to **Active**.
