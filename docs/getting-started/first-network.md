# Your first network

This guide builds the smallest real network: a **WaterdogPE proxy** that players join, and a **lobby** behind it.
It takes about five minutes.

```mermaid
flowchart LR
    P([Players]) -->|19132| W[Proxy<br>WaterdogPE]
    W --> L1[Lobby-1]
    W --> L2[Lobby-2]
    W -.-> G[Other game modes]
    L1 & L2 & W <-->|RustBridge| C{{RustCL}}
```

!!! note "Without a proxy"
    You can skip the proxy. Then the lobby takes port `19132` itself and players join it directly. You can add a
    proxy later. Proxies need **Java 17 or newer**.

    Without a proxy, nothing checks players' Xbox accounts unless you set `xbox-auth=on`. Do that before you let
    other people join: see [Host on a VPS](../guides/vps.md#5-open-the-firewall).

## 1. Create the templates

Type these in the RustCL console (the window where RustCL runs), or in the web panel's console:

```
template create Proxy proxy
template create Lobby server lobby
```

- `Proxy` is a **proxy** template. RustCL downloads WaterdogPE the first time it starts.
- `Lobby` is a **server** template marked as a **lobby**: players are sent here when they join, and `/hub` brings
  them back here.

RustCL starts each template's minimum number of servers right away (one by default). Watch them come up:

```
list servers
```

```
Proxy-1 [ONLINE] port 19132 players 0/20
Lobby-1 [ONLINE] port 4xxxx players 0/20
```

The lobby gets a random high port. That's normal: players never connect to it directly, only through the proxy.

## 2. Join

Open Minecraft, go to **Servers → Add server**, and use:

| Field | Value |
|---|---|
| Address | `127.0.0.1` on the same PC, your LAN IP from another device, or your VPS IP |
| Port | `19132` |

You land on `Lobby-1`. In the console, `list players` shows you.

## 3. Make yourself a manager

Managers are OP on every server, every time they join:

```
manager add YourGamertag
```

## 4. Add a plugin to the lobby

Drop a `.phar` into the template's `plugins/` folder:

```
templates/Lobby/plugins/MyPlugin.phar
```

Every Lobby server loads it **the next time it starts**. Restart the lobby to see it now:

```
server stop Lobby-1
```

RustCL starts a fresh `Lobby-1` (the template's minimum is 1) with the plugin.

!!! tip
    You can also upload plugins in the web panel: **Templates → Lobby → Files → Plugins → Upload**.

## 5. Use your own lobby world

1. Copy your world folder (the one with `level.dat`) to `templates/Lobby/worlds/MyLobby/`.
2. In `templates/Lobby/server.properties`, set `level-name=MyLobby`. If the template has no `server.properties`
   yet, open **Templates → Lobby → Files** in the web panel and press **Save** on server.properties to give it its
   own copy.
3. Restart the lobby.

More in [Worlds](../guides/worlds.md).

## What happens when a server stops

Lobby servers are **not static**: each one runs in `tmp/<id>/`, a fresh copy of the template, and is deleted
when it stops (its log is kept in `templates/Lobby/cloud_log_archive/`). Changes players make to the world are
lost unless you save them with `server save Lobby-1`.

That is what you want for lobbies and minigames. For a survival world that must keep its changes, use a
[static template](../concepts/templates.md#static-templates).

## Next

- [Add a minigame](../guides/minigame.md) next to the lobby.
- [Host on a VPS](../guides/vps.md) so friends can join.
- Learn what every [template setting](../concepts/templates.md) does.
