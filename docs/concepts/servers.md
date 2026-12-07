# Servers and scaling

## Starting and stopping

RustCL starts servers by itself (see [Scaling](#scaling)). You can also do it by hand:

```
server start Duels          # one more Duels server
server start Duels 3        # three more
server stop Duels-2         # one server
server stop Duels           # every server of a template
server stop PvP             # every server of a group
server stop all
server stop Duels-2 force   # kill it right away instead of a clean stop
```

When a server stops and the template still needs servers (`minServerCount`), RustCL starts a new one. To keep a
template stopped, set `autoStart false` or `minServerCount 0` first.

## Scaling

For each template with `autoStart` on, RustCL:

1. keeps `minServerCount` servers running;
2. starts one more when the **newest** server is `startNewPercentage` % full, up to `maxServerCount`.

Example: `maxPlayerCount 20`, `startNewPercentage 75`, `maxServerCount 4`. When the newest server reaches 15
players, a new one starts. New players go to the emptiest server.

## Server status

| Status | Meaning |
|---|---|
| `PENDING` | Waiting for its turn to start |
| `STARTING` | The process runs, RustBridge hasn't connected yet |
| `ONLINE` | Ready for players |
| `FULL` | `maxPlayerCount` reached |
| `IN_GAME` | A minigame marked it as playing (`setInGame(true)`); not offered to new players |
| `STOPPING` | Shutting down |

## Crashes and timeouts

- **Crash:** RustCL reads the PocketMine crash dump, writes a report to `storage/crashes/servers/` and starts a
  replacement. It can post the crash to [Discord](../guides/discord.md).
- **Timeout:** a server that sends nothing for `serverTimeouts` seconds (15 for servers, 20 for proxies, in
  `storage/server_settings.yml`) is stopped and replaced.
- If RustCL itself goes away, RustBridge shuts its server down, so no server runs without the cloud.

## Ports

| Kind | Ports | Picked |
|---|---|---|
| Proxy | `19132`–`20000` | In order, so the first proxy gets `19132` |
| PocketMine | `40000`–`65535` | At random |
| Lobby without a proxy | `19132` | So players can join it directly |

RustCL checks a port is free (UDP and TCP) before giving it to a server. Change the ranges in
`storage/server_settings.yml` → `serverPortRanges`.

After a proxy restart, RustCL waits up to 15 seconds for the old proxy to free `19132`, so the new one doesn't end
up on `19133`.

## Watching a server

```
server info Lobby-1         # status, port, TPS, memory, CPU and folder
server screen Lobby-1       # stream its log into the console
server screen off
server send Lobby-1 say hi  # run a console command on it
```

The web panel shows every server's live log and console on the **Servers** page.

## Logs

A stopped server's log is archived to `templates/<template>/cloud_log_archive/<date>_server.log`.
