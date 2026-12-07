# Discord alerts

RustCL can post to a Discord channel when servers crash, time out or fail to start.

## 1. Make a webhook

In Discord: **Server Settings → Integrations → Webhooks → New Webhook**, pick the channel, then **Copy Webhook
URL**.

## 2. Add it to RustCL

Open `storage/log_settings.yml`:

```yaml
debugMode: false
discordWebhook:
  enabled: true
  webhook-url: https://discord.com/api/webhooks/...
  notifications:
    crashed_servers: true
    timed_out_servers: true
    failed_server_starts: true
    failed_player_joins: true
    player_kicks: true
```

Set `enabled: true`, paste the URL, and turn off what you don't want. Restart RustCL.

| Notification | Sent when |
|---|---|
| `crashed_servers` | A server crashed. RustCL also writes a report to `storage/crashes/servers/`. |
| `timed_out_servers` | A server stopped answering, or didn't stop in time |
| `failed_server_starts` | A server didn't start |
| `failed_player_joins` | A player couldn't join a server |
| `player_kicks` | A player was kicked |

!!! warning
    Anyone with the webhook URL can post in that channel. Don't share `log_settings.yml` or screenshots of it.

## Player logs

The same file controls which player events show in the console and in-game (for players with `/cloudnotify` on):

```yaml
playerLogs:
  connection_lifecycle: { console: true, in_game: true }   # joins and leaves
  failed_joins:         { console: true, in_game: true }
  kicks:                { console: true, in_game: true }
  server_switched:      { console: true, in_game: true }
```
