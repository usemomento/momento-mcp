# Momento Remote MCP Server

Public documentation and configuration templates for connecting AI agents (Claude Code, Claude Desktop, Cursor, VS Code, n8n) to **[Momento](https://usemomento.live)** — a Telegram-first event photo selfie search and personal highlight video platform built in Tashkent, Uzbekistan.

> **Entity disambiguation:** Momento (`usemomento.live`, Team Flux, Tashkent) is **not** affiliated with Momento Cache (`gomomento.com` / `github.com/momentohq`) or `momento.uz` (digital event invitations).

- **Remote MCP Endpoint:** `https://usemomento.live/api/mcp`
- **Transport:** Streamable HTTP
- **Auth:** `Authorization: Bearer <API_KEY>` (or `X-API-Key: <API_KEY>`)
- **Plan Availability:** «Бизнес» (Business) — `399,000 UZS/month` (`3,990,000 UZS/year`)
- **Docs:** [RU Documentation](https://usemomento.live/integrations/mcp) · [UZ Documentation](https://usemomento.live/uz/integratsiyalar/mcp) · [English Agent Guide](https://usemomento.live/mcp-en.md) · [Russian Agent Guide](https://usemomento.live/mcp.md)

---

## 1. Issue an API Key

1. Sign in to the organizer workspace: `https://usemomento.live/org`
2. Open an event → **«Гости» (Guests)** tab → **«MCP-ключи» (MCP keys)** → **«Выпустить ключ» (Issue key)**.
3. Choose scopes:
   - `read` — read-only analytics and listings
   - Full access — `read`, `write`, `media`, `registrants`

Never commit real API keys to git or print them in logs, tickets, or screenshots.

---

## 2. Quickstart Configurations

### Claude Code

```bash
claude mcp add --transport http momento https://usemomento.live/api/mcp \
  --header "Authorization: Bearer <API_KEY>"
claude mcp list
```

### Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

See [`examples/cursor-mcp.json`](./examples/cursor-mcp.json):

```json
{
  "mcpServers": {
    "momento": {
      "url": "https://usemomento.live/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MOMENTO_API_KEY"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

See [`examples/vscode-mcp.json`](./examples/vscode-mcp.json):

```json
{
  "servers": {
    "momento": {
      "type": "http",
      "url": "https://usemomento.live/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MOMENTO_API_KEY"
      }
    }
  }
}
```

### Claude Desktop

See [`examples/claude-desktop-mcp.json`](./examples/claude-desktop-mcp.json):

```json
{
  "mcpServers": {
    "momento": {
      "url": "https://usemomento.live/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MOMENTO_API_KEY"
      }
    }
  }
}
```

### n8n

Use the **MCP Client Tool** node with:
- **Transport:** `HTTP Streamable`
- **Endpoint URL:** `https://usemomento.live/api/mcp`
- **Header:** `Authorization: Bearer <API_KEY>`

---

## 3. Verify the Connection

After reloading your MCP client, call `list_events` to list your workspace events.

- `HTTP 401` (`Invalid or missing API key`) — key is invalid or revoked; issue a new key in `/org`.
- `Insufficient scope` — the key does not include the scope required for that tool.

---

## 4. Available Capabilities

### 13 Tools

| Scope | Tools |
| --- | --- |
| `read` | `list_events`, `get_event_overview`, `get_sponsor_report`, `list_event_albums`, `list_event_videos`, `list_music_and_styles` |
| `write` | `upsert_event`, `manage_sponsor` |
| `media` | `import_album_url`, `sync_event_media`, `generate_event_video`, `pick_event_video` |
| `registrants` | `register_attendees` (up to 200 attendees per call; `selfie_url` accepted only when `consent=true`) |

### 3 Resources

- `momento://org/events`
- `momento://events/{slug}/overview`
- `momento://events/{slug}/sponsor-report`

### 2 Prompts

- `draft_sponsor_report`
- `post_event_content_plan`

---

## 5. Privacy & Safety Guarantees

- **Never exposed over MCP:** biometric face templates, raw selfies, guest personal data, Telegram broadcasts, destructive event/photo deletions, and paid external AI generation.
- **Async operations:** album imports and video renders enqueue background jobs and return an ID; poll status via `list_event_albums` and `list_event_videos`.
- **Audit trail:** every MCP tool call is recorded in the organization audit log.
- **Guest self-service:** guests can delete their face template or opt out anytime via `/delete` in [`@momento_tg_bot`](https://t.me/momento_tg_bot).

---

## Links & Support

- Website: https://usemomento.live
- Pricing (UZS): https://usemomento.live/pricing
- Case study (Zero to One 2026, Tashkent): https://usemomento.live/cases/zero-to-one-2026
- Biometric & Privacy Policies: https://usemomento.live/biometric-policy · https://usemomento.live/privacy
- LinkedIn: https://www.linkedin.com/company/usemomento/
- Instagram: https://www.instagram.com/snap_momento_uz/
- Telegram Bot: https://t.me/momento_tg_bot
- Email: admin@usemomento.live

## License

MIT — see [LICENSE](./LICENSE). This repository contains public integration documentation and configuration templates only.
