# Templates

A **template** is the blueprint of one kind of server: its plugins, worlds, packs and settings. RustCL starts
servers from templates and names them `<template>-<number>`: `Lobby-1`, `Lobby-2`, `Duels-1`.

There are two kinds:

| Kind | Software | Created with |
|---|---|---|
| `server` | PocketMine-MP (Axolotl-PM) | `template create Lobby server` |
| `proxy` | WaterdogPE (needs Java 17+) | `template create Proxy proxy` |

## Settings

Templates are saved in `templates/templates.json` (PocketCloud v4 format). Change a setting with:

```
template edit <name> <key> <value>
```

or in the web panel: **Templates → Edit**.

| Key | Default | What it does |
|---|---|---|
| `lobby` | `false` | Players are sent here when they join the network, by `/hub`, and when their server stops |
| `maintenance` | `false` | Only the [maintenance list](../guides/staff.md#maintenance), managers and bypass players can join |
| `static` | `false` | The server keeps its folder: see below |
| `alwaysCopyToStaticServers` | `false` | Static servers get the template's files again on every start |
| `maxPlayerCount` | `20` | Player slots per server |
| `minServerCount` | `1` | Servers that always run |
| `maxServerCount` | `2` | Most servers at once (proxies: `1`) |
| `startNewPercentage` | `100` | How full (in %) the newest server gets before RustCL starts another |
| `autoStart` | `true` | `false`: RustCL starts nothing by itself |

`templateType` (`server` or `proxy`) is set when the template is created.

## Static templates

Servers of a normal template run in `tmp/<id>/`, a fresh copy of the template, and the copy is deleted when the
server stops. Nothing a player does survives a restart, unless you `server save` it.

A **static** server gets its own lasting folder, `storage/staticServers/<server>/` (for example
`storage/staticServers/Survival-1/`). It's made from the template the first time and kept after that, so its
worlds and plugin data stay. Use it for survival, creative and anything that must keep its world.

```
template create Survival server
template edit Survival static true
template edit Survival maxServerCount 1
```

!!! note
    Each static server keeps its own world: `Survival-1` and `Survival-2` would be two separate worlds. Most
    static templates want `maxServerCount 1`.

On every start a static server still gets its `plugins/` and `resource_packs/` rebuilt from the template, and
every plugin data file from the template that is newer than its own. Its worlds and other files are only taken
from the template on the very first start, unless `alwaysCopyToStaticServers` is on.

## What's in a template folder

```
templates/
├── templates.json            all templates and their settings
├── global/
│   ├── server/               copied into every PocketMine server first
│   │   ├── server.properties
│   │   ├── plugins/          RustBridge.phar
│   │   └── resource_packs/
│   └── proxy/                copied into every proxy first (config.yml, plugins/)
└── Lobby/
    ├── plugins/              this template's plugins
    ├── worlds/               loaded on every start
    ├── resource_packs/       with resource_packs.yml
    ├── plugin_data/          plugin configs, copied into every server
    ├── server.properties     optional: overrides the global one
    └── cloud_log_archive/    logs of stopped servers
```

Files are applied in this order, later ones winning: `global/<kind>/`, then the [group](groups.md) folders, then
the template.

## server.properties

A template without its own `server.properties` uses `templates/global/server/server.properties`. To give a
template its own, copy the global file into the template folder, or open **Files** in the web panel and press
**Save** on server.properties. **Use global** deletes the template's copy again.

RustCL fills in these values for each server, so leave them as they are:

| Key | Value |
|---|---|
| `server-port` | `%server_port%`: the port RustCL picked |
| `max-players` | `%max_players%`: the template's `maxPlayerCount` |
| `server-name`, `template`, `server-uuid` | The server's name, template and id |
| `cloud-address`, `cloud-port`, `auth-key`, `network-encryption` | How RustBridge reaches the cloud |

Everything else (`gamemode`, `difficulty`, `level-name`, `motd`, `xbox-auth`...) is yours to change.

## Remove a template

```
template remove Duels
```

Stop its servers first.
