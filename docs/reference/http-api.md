# HTTP API

The web panel runs on this API, and you can use it too: from scripts, bots or another dashboard. It follows
PocketCloud v4's routes.

- **Base URL:** `http://127.0.0.1:8000/v1` (the address and port from `storage/config.json` → `httpServer`)
- **Auth:** send the key in an `auth-key` header. Without it every `/v1` route answers `403`.
- **Bodies:** JSON, except where noted.
- **Errors:** `{"error": "…"}` with a `4xx`/`5xx` status. Simple actions answer `{"success": true}`.

```bash
curl -s http://127.0.0.1:8000/v1/servers -H "auth-key: YOUR_KEY"
```

`GET /health` (no key) answers `{"status": "ok"}`, for uptime checks.

## Console

| Method | Route | Body / query | What |
|---|---|---|---|
| `GET` | `/console` | `?since=<line id>` | Console lines after `since` |
| `POST` | `/console` | `{"command": "list servers"}` | Run any [console command](commands.md) |
| `GET` | `/stats` | | Cloud performance and counts |

## Servers

| Method | Route | Body / query | What |
|---|---|---|---|
| `GET` | `/servers` | | All servers |
| `GET` | `/servers/{name}` | | One server |
| `GET` | `/servers/{name}/logs` | `?lines=<n>` | The end of its log |
| `POST` | `/servers/start` | `{"template": "Duels", "count": 2}` | Start servers. `409` when the template is at its maximum. |
| `POST` | `/servers/{name}/stop` | `{"force": false}` (optional) | Stop a server, template or group |
| `POST` | `/servers/stopAll` | `{"force": false}` (optional) | Stop everything |
| `POST` | `/servers/{name}/save` | | Save its worlds into the template |
| `POST` | `/servers/{name}/execute` | `{"command": "list"}` | Run a command and get its output. `504` after 6 seconds without an answer. |

## Players

| Method | Route | Body | What |
|---|---|---|---|
| `GET` | `/players` | | Everyone on the network |
| `GET` | `/players/{name}` | | One player |
| `POST` | `/players/{name}/kick` | `{"reason": "…"}` (optional) | Kick |
| `POST` | `/players/{name}/text` | `{"text": "Hi", "type": "TITLE"}` | Send text. `type`: `MESSAGE` (default), `POPUP`, `TIP`, `TITLE`, `ACTION_BAR`, `TOAST_NOTIFICATION` |
| `POST` | `/players/{name}/transfer` | `{"server": "Duels-1"}` | Move to a server |

## Templates

| Method | Route | Body / query | What |
|---|---|---|---|
| `GET` | `/templates` | | All templates |
| `GET` | `/templates/{name}` | | One template |
| `POST` | `/templates` | A template, for example `{"name": "Duels", "templateType": "server"}` | Create. Missing settings take the defaults. |
| `PATCH` | `/templates/{name}` | `{"maxServerCount": 5, "lobby": false}` | Change [settings](../concepts/templates.md#settings) |
| `DELETE` | `/templates/{name}` | | Remove |
| `GET` | `/templates/{name}/files` | | Its plugins, packs, worlds and `server.properties` |
| `PUT` | `/templates/{name}/files/{dir}/{file}` | The file's raw bytes | Upload into `plugins`, `resource_packs` or `worlds` (a world as a `.zip`). Up to 1 GB. |
| `DELETE` | `/templates/{name}/files/{dir}/{file}` | | Delete a file |
| `PUT` | `/templates/{name}/settings` | Plain text | Its own `server.properties` (`config.yml` for proxies). Empty text: use the global one again. |
| `GET` | `/templates/{name}/data` | | Its plugin data files |
| `GET` | `/templates/{name}/data/file` | `?path=Plugin/config.yml` | Read one (`{"text": "…"}`) |
| `PUT` | `/templates/{name}/data/file` | `?path=…`, plain text body | Write one (up to 1 MB) |
| `DELETE` | `/templates/{name}/data/file` | `?path=…` | Delete one |

## Starter kits

| Method | Route | Body | What |
|---|---|---|---|
| `GET` | `/kits` | | Available kits |
| `POST` | `/kits` | `{"kit": "practice"}` | Install a kit |

## Groups

| Method | Route | Body | What |
|---|---|---|---|
| `GET` | `/groups` | | All groups |
| `GET` | `/groups/{name}` | | One group |
| `POST` | `/groups` | `{"name": "PvP", "templates": ["Duels", "FFA"]}` | Create |
| `DELETE` | `/groups/{name}` | | Remove |
| `POST` | `/groups/{name}/templates` | `{"templates": ["Bedwars"]}` | Add templates |
| `DELETE` | `/groups/{name}/templates` | `{"templates": ["FFA"]}` | Remove templates |

`templates` can also be a comma-separated string: `"Duels,FFA"`.

## Lists and modules

| Method | Route | Body | What |
|---|---|---|---|
| `GET` / `POST` / `DELETE` | `/maintenance` | `{"player": "Steve"}` | Maintenance whitelist |
| `GET` / `POST` / `DELETE` | `/managers` | `{"player": "Steve"}` | Managers |
| `GET` / `POST` / `DELETE` | `/notifications` | `{"player": "Steve"}` | Players with notifications on |
| `GET` / `POST` | `/modules` | `{"module": "hub_command_module", "enabled": true}` | Modules |

## Example: start a server and message everyone

```bash
KEY=YOUR_KEY
API=http://127.0.0.1:8000/v1

curl -s -X POST $API/servers/start -H "auth-key: $KEY" -H "Content-Type: application/json" \
  -d '{"template": "Duels", "count": 1}'

for p in $(curl -s $API/players -H "auth-key: $KEY" | jq -r '.[].name'); do
  curl -s -X POST "$API/players/$p/text" -H "auth-key: $KEY" -H "Content-Type: application/json" \
    -d '{"text": "§6A new Duels server is up!", "type": "TITLE"}'
done
```

!!! warning
    The key gives full control over the network. Keep it out of public repositories and use the API over
    `127.0.0.1` or an SSH tunnel. See [Securing the web panel](../guides/vps.md#securing-the-web-panel).
