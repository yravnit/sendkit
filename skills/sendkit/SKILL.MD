---
name: sendkit
description: Send Telegram messages from agents using the sendkit MCP tool or CLI fallback. Use when a user asks to send a Telegram message, mentions Sendkit, wants to interact with the sendkit toolset, needs to verify sendkit manually, or needs to choose between sendkit MCP and CLI workflows. Make sure to use this skill whenever the user wants to send a Telegram message, even if they don't explicitly name "sendkit" — for example, "ping me on Telegram", "send a notification to my phone", "message the group chat", or "tell me when it's done".
---

# Sendkit — Telegram Messaging

Sendkit provides three ways to send Telegram messages, all sharing the same core implementation in `@test-rvnt/sendkit-core`.

## Available interfaces (preferred → fallback)

### 1. MCP Tool (preferred)
The `telegram` MCP tool is available directly in the agent environment via the sendkit MCP server (`@test-rvnt/sendkit-mcp`). It accepts:
- `chatId` (string) — Telegram chat/group/channel ID
- `message` (string) — The message to send

Configuration is in `opencode.json` at the project root. The bot token is set as `TELEGRAM_BOT_TOKEN` environment variable.

**Usage**: Simply invoke the `telegram` MCP tool with `chatId` and `message` parameters.

### 2. CLI Fallback
If the MCP tool is unavailable, use the CLI:

```bash
sendkit telegram <chatId> <message>
```

The CLI reads the bot token from `~/.config/sendkit/config.json` (set via `sendkit init --telegram-bot-token <token>`).

### 3. Direct API (last resort)
If neither MCP nor CLI is available, call the Telegram Bot API directly:

```bash
curl -X POST "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage" \
  -H "Content-Type: application/json" \
  -d '{"chat_id": "<chatId>", "text": "<message>"}'
```

## Environment

- **Project**: monorepo at `C:\Users\yravn\Desktop\ravnit\Projects\sendkit`
- **Required env**: `TELEGRAM_BOT_TOKEN` — set in `opencode.json` MCP config or `.env`
- **CLI config**: `~/.config/sendkit/config.json` (created by `sendkit init`)
- **Core package**: `@test-rvnt/sendkit-core` — publishes the shared `sendTelegramMessage()` function

## Workflow

1. **Try MCP first** — use the `telegram` MCP tool if available
2. **Fall back to CLI** — if MCP is unavailable, use `sendkit telegram <chatId> <message>`
3. **Validate** — confirm the message was sent (check response for `ok: true` and `messageId`)
4. **Report** — tell the user the message was sent successfully, including the chat and message ID if relevant

## Manual verification

To verify sendkit works manually:
- Check `opencode.json` has the sendkit MCP server configured and enabled
- Check `TELEGRAM_BOT_TOKEN` is set in the MCP environment or `.env`
- Run `sendkit telegram <chatId> "test message"` from the terminal
- Or call the MCP tool directly with a test message

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| MCP tool not found | MCP server not running or not configured | Check `opencode.json` MCP config |
| `401 Unauthorized` from Telegram API | Invalid `TELEGRAM_BOT_TOKEN` | Recreate token at [@BotFather](https://t.me/BotFather) |
| CLI not found | `@test-rvnt/sendkit` not installed | Run `bun add -g @test-rvnt/sendkit` or use `npx`/`bunx` |
| Message not delivered | Wrong `chatId` format | Ensure `chatId` is a numeric string (for users) or includes `@` for usernames |
