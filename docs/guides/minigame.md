# Add a minigame

This guide adds a new game mode, **Duels**, next to your lobby. It gets its own plugins and map, scales with
players, and players reach it from the lobby.

It assumes you have a lobby already ([Your first network](../getting-started/first-network.md)).

## 1. Create the template

```
template create Duels server
```

`Duels` is a normal server template: not a lobby, not static. RustCL starts one Duels server right away.

## 2. Set how it scales

Each template has a minimum and a maximum number of servers, and a fill level that starts the next one:

```
template edit Duels minServerCount 1
template edit Duels maxServerCount 5
template edit Duels maxPlayerCount 16
template edit Duels startNewPercentage 75
```

With these settings RustCL always keeps one Duels server running. When the newest one is 75 % full (12 of 16
players), it starts another, up to five.

| Setting | What it does |
|---|---|
| `minServerCount` | Servers that always run |
| `maxServerCount` | Most servers at once |
| `maxPlayerCount` | Player slots per server (`max-players` in server.properties) |
| `startNewPercentage` | How full the newest server gets before RustCL starts another. `100` = only when it's full. |
| `autoStart` | `false` = RustCL starts nothing by itself; you start servers with `server start Duels` |

All settings are on the [Templates](../concepts/templates.md) page. You can also change them in the web panel:
**Templates → Duels → Edit**.

## 3. Add the minigame plugin

Put your plugin in the template:

```
templates/Duels/plugins/Duels.phar
```

Plugins that come as a source folder work too, as long as the template also has DevTools in `plugins/`.

After the first start, RustCL copies the configs the plugin made into
`templates/Duels/plugin_data/<Plugin>/`. Edit them there (or in the web panel under **Files → Plugin data**) and
every new Duels server gets your settings. See [Plugins and their configs](plugins.md).

## 4. Add the map

Copy the map folder (the one with `level.dat`) into the template:

```
templates/Duels/worlds/DuelsMap/
```

RustBridge loads every world in `worlds/` when a server starts. To spawn players in it, set
`level-name=DuelsMap` in `templates/Duels/server.properties`.

Each Duels server starts from a fresh copy of the map, so broken blocks and placed blocks are gone after a
restart. That's usually what a minigame wants.

## 5. Restart to apply

Changes to a template apply to servers that start after the change. Stop the running Duels servers and RustCL
starts new ones (up to `minServerCount`):

```
server stop Duels
```

`server stop` takes a server name (`Duels-1`), a template name (all its servers), a group, or `all`.

## 6. Let players get there

Pick one or more:

=== "Navigator compass"

    Put [RustNav](../plugins/rustnav.md) on the lobby. Players get a compass that lists every game mode and its
    servers:

    ```
    templates/Lobby/plugins/RustNav.phar
    ```

=== "Server signs"

    Place a sign in the lobby with these lines (needs the `rustbridge.sign` permission; managers have it):

    ```
    [RustCloud]
    Duels
    ```

    The sign shows a free Duels server and sends players there when they tap it. RustCL keeps the sign for every
    lobby server, so you place it once.

=== "Your own plugin"

    Use [RustAPI](../plugins/rustapi.md):

    ```php
    RustCloud::transferToTemplate($player, "Duels"); // the emptiest free Duels server
    ```

From a Duels server, `/hub` (or `/lobby`) sends players back to the emptiest lobby.

## 7. Hide servers with a running match

When a match starts, a full arena shouldn't get more players. A minigame plugin can mark its server as **in
game**, which takes it out of the navigator, the signs and `transferToTemplate`:

```php
use rustcl\bridge\RustBridge;

RustBridge::getInstance()?->setInGame(true);  // match started
RustBridge::getInstance()?->setInGame(false); // back to waiting
```

## 8. Group it (optional)

A [server group](../concepts/groups.md) shares files between templates. For example, one `PvP` group can give
Duels and FFA the same anti-cheat and rank plugins:

```
group create PvP Duels,FFA
```

Then put the shared plugins in `groups/PvP/plugins/`.

## Checklist

- [x] `template create Duels server`
- [x] scaling set with `template edit`
- [x] plugin in `templates/Duels/plugins/`
- [x] map in `templates/Duels/worlds/` and `level-name` set
- [x] servers restarted
- [x] a way in from the lobby: compass, sign or plugin
