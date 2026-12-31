# Sillious

Sillious is a small private Discord bot with some useful and fun features, powered entirely by self-hosted n8n workflows.

> [!TIP]
> **Want to use Sillious right away without self-hosting?**  
> You don't need to set up your own server! You can add the official hosted instance directly to your Discord server or your personal account (for DMs & group chats) using the **[Official Invite Link](https://discord.com/oauth2/authorize?client_id=1584277009427865711)**.

## Features (as of 28.12.2026)
- **Social:** `/boop`, `/hug`, `/cuddle`, `/kiss`, `/pat`, `/bap`, `/lick`, `/gnaw`, `/bite`, `/carry`
- **Fun:** `/quote`, `/fox`
- **Utilities:** `/aidetect` *(Restricted Access)*, `/convert`, `/bookmark`, `/quote`, `/since`, `/echo`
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

## Legal, Privacy & License
- **License:** This project is available under a [Custom Source-Available License](LICENSE.md). You may self-host a private instance for personal, non-commercial use with attribution, but public redistribution and commercial use are prohibited.
- **Artworks:** Custom avatars, banners, and emojis by **Fenn the Dox** are strictly excluded from the license and may not be reused outside the official Sillious bot or used for AI training.
- **Policies:** By using the official Sillious instance, you agree to our [Terms of Service](TERMS.md) and [Privacy Policy](PRIVACY.md).
