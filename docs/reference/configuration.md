# Configuration files

RustCL writes every config file with its defaults on the first start, and adds new keys when it updates. Restart
RustCL after editing these files.

## storage/config.json

```json
{
  "cloudName": "main-cloud",
  "checkUpdates": true,
  "network": {
    "address": "127.0.0.1",
    "port": 3656,
    "encryption": true,
    "packet_size_limit": 10485760
  },
  "httpServer": {
    "enabled": true,
    "address": "127.0.0.1",
    "port": 8000,
    "auth-key": "…"
  }
}
```

| Key | What |
|---|---|
| `cloudName` | Name of this cloud |
| `checkUpdates` | Look for a newer RustCL on GitHub at startup |
| `network.address`, `network.port` | Where servers reach RustCL. Keep it on `127.0.0.1` when everything runs on one machine. |
| `network.encryption` | Encrypt the traffic between servers and RustCL |
| `network.packet_size_limit` | Largest packet in bytes |
| `httpServer.enabled` | Web panel and HTTP API on or off |
| `httpServer.address` | `127.0.0.1` = this machine only. `0.0.0.0` = every network (open the port and read [Securing the web panel](../guides/vps.md#securing-the-web-panel)). |
| `httpServer.port` | Web panel port |
| `httpServer.auth-key` | The key for the web panel and the `auth-key` header of the API |

## storage/server_settings.yml

```yaml
startCommands:
  server: '%BINARY_PATH%bin/php/php.exe %SOFTWARE_PATH%PocketMine-MP.phar --no-wizard'
  proxy: java -jar %SOFTWARE_PATH%Waterdog.jar
serverTimeouts:
  server: 15
  proxy: 20
serverPortRanges:
  server:
    start: 40000
    end: 65535
    random-ports: true
  proxy:
    start: 19132
    end: 20000
    random-ports: false
binaries:
  server: ''
software:
  server: ''
  proxy: https://github.com/WaterdogPE/WaterdogPE/releases/download/latest/Waterdog.jar
```

The server start command and `binaries.server` above are the Windows defaults. On Linux the start command uses
`%BINARY_PATH%bin/php7/bin/php` and `binaries.server` is pmmp's PHP 8.4 download.

| Key | What |
|---|---|
| `startCommands` | How servers and proxies are started. Add Java memory flags here, for example `java -Xmx512M -jar …`. |
| `serverTimeouts` | Seconds without a keepalive before a server is stopped and replaced |
| `serverPortRanges` | Ports for servers and proxies; `random-ports` picks at random instead of in order |
| `binaries.server` | PHP download (zip on Windows, tar.gz on Linux). Empty on Windows: the bundled PHP is used. |
| `software.server` | PocketMine phar URL. Empty: the bundled Axolotl-PM. |
| `software.proxy` | WaterdogPE jar URL |

After changing `software` or `binaries`, run `update` so servers download them again on their next start.

## storage/log_settings.yml

See [Discord alerts](../guides/discord.md).

| Key | What |
|---|---|
| `debugMode` | More output in the console |
| `discordWebhook` | `enabled`, `webhook-url` and which `notifications` to send |
| `playerLogs` | Per event (`connection_lifecycle`, `failed_joins`, `kicks`, `server_switched`): show in the `console` and/or `in_game` |

## storage/inGame/

| File | What |
|---|---|
| `maintenanceList.json` | The maintenance whitelist |
| `managers.json` | [Managers](../guides/staff.md#managers) |
| `notifications.json` | Players with `/cloudnotify` on |
| `modules.json` | Module switches (`hub_command_module`) |
| `signs.json` | `[RustCloud]` server signs |

## templates/templates.json

Every template and its [settings](../concepts/templates.md#settings), in PocketCloud v4 format:

```json
{
  "Lobby": {
    "name": "Lobby",
    "lobby": true,
    "maintenance": false,
    "static": false,
    "alwaysCopyToStaticServers": false,
    "maxPlayerCount": 20,
    "minServerCount": 1,
    "maxServerCount": 2,
    "startNewPercentage": 100.0,
    "autoStart": true,
    "templateType": "server"
  }
}
```

Prefer `template edit` or the web panel: RustCL applies those at once.
