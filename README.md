# Multi-server Discord bot

A discord.js v14 bot for **up to three Discord servers**. Every server has separate dashboard settings, role pickers, logging preferences, AI configuration, and voice announcements.

## Features

- Welcome, goodbye and boost embeds; verification panel; ticket panel and private ticket transcripts
- Honeypot actions, configurable logs, role picker menus/buttons and `/clear`
- `/sendmsg`, `/setup`, `/preview`, `/rolepicker`, `/ask-ai`
- Discord OAuth dashboard for channel/role settings, logs, panels, role pickers, AI model/prompt and voice announcements
- Groq chat responses and English speech generation, if `GROQ_API_KEY` is configured
- Configurable spoken announcement in a selected voice channel every five minutes

The attached screenshot showed Carl-bot, an embed bot, Tickets v2 and Verifier. This project implements similar core functions; it does not copy those bots' private code or reproduce every feature they offer.

## Requirements

- Node.js **22.12 or newer** (use Node 24.17+ if Acore offers it)
- Discord application and bot token
- Optional Groq API key for `/ask-ai` and spoken announcements
- For the website: public HTTPS URL and OAuth2 client secret

## Setup

1. Create a Discord application, add a bot, and enable **Server Members Intent** and **Message Content Intent**.
2. Invite the bot with the `bot` and `applications.commands` scopes. Needed permissions include View Channels, Send Messages, Embed Links, Attach Files, Read Message History, Manage Messages, Manage Channels, Manage Roles, Kick Members, Ban Members, Moderate Members, View Audit Log, **Connect**, and **Speak**.
3. Copy `.env.example` to `.env`. Set `DISCORD_TOKEN`, `CLIENT_ID`, and `GUILD_ID` (the latter is the legacy server whose environment defaults should be used). For other servers, set features in the dashboard.
4. Install dependencies with `npm install`, then start with `npm start`. Commands register separately in each connected server.
5. Use `/setup` to post the verification, ticket, or honeypot panel.

The bot stays in the first three servers it is connected to. If a fourth server invites it, it leaves that server. Make sure the account inviting it has Manage Server.

## Dashboard

Set `CLIENT_SECRET`, `SESSION_SECRET`, and `DASHBOARD_URL`. Add `${DASHBOARD_URL}/callback` as an OAuth2 redirect URL. On Acore, set `DASHBOARD_HOST=0.0.0.0` and the port to the port assigned by its panel. Put the dashboard behind HTTPS; do not expose it over plain HTTP. Sign in with Discord, then choose a server from the left side. Dashboard access is checked against Manage Server on every request.

The dashboard lets you set feature channels and roles, logging, post panels, manage role pickers, choose the Groq model and AI instructions, and configure the voice channel/message. Settings are stored per server in `data/store.json`; back this file up.

## Groq AI

Create a Groq API key and set `GROQ_API_KEY` in Acore's environment settings (keep it private). `/ask-ai` gives an ephemeral answer to the caller. Model and system prompt are configurable per server in the dashboard. The default model is `openai/gpt-oss-120b`; change it to another model enabled on your Groq account if needed. Groq free access and quotas can change; speech generation is metered on Groq's published pricing. The bot caches each voice message on disk and reuses it every five minutes, so it does not request a new audio generation for each playback. See [Groq pricing](https://groq.com/pricing/) and [speech model details](https://console.groq.com/docs/text-to-speech/orpheus).

## Voice announcements

Set the voice channel, message and enable switch in the dashboard. The bot connects when enabled and speaks the configured message once every five minutes, using Groq speech generation. Set `GROQ_API_KEY` and grant the bot Connect and Speak in that channel. Voice connections also require the host to permit Discord voice traffic; check with Acore support if it cannot connect. The bot does not record or listen to voice.

## Important Discord setup

- Place the bot's role above Verified, Unverified, Staff and any roles it needs to assign or moderate.
- Let unverified members view the verification channel but prevent them from sending messages there; limit other channels until verified as desired.
- Make the honeypot channel visible and sendable only if you really want the automated punishment feature active.
- `/clear` skips pinned messages and Discord will not bulk-delete messages older than 14 days.

## `/sendmsg` format

Example: `/sendmsg embed:true message:[\p:center\format:bold-title Title\n\p:left\format:italic Body text]`

Supported paragraph markers are `\p:left`, `\p:center`, `\p:right`; formats include bold, italic, underline, strike, spoiler, code, codeblock, title, subtitle, heading, small, quote and plain. `\n` inserts a new line.
