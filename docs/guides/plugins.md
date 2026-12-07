# Plugins and their configs

## Where plugins go

| Folder | Plugins for |
|---|---|
| `templates/<name>/plugins/` | Servers of that template only |
| `groups/<group>/plugins/` | Servers of every template in the [group](../concepts/groups.md) |
| `templates/global/server/plugins/` | Every PocketMine server (RustBridge lives here) |
| `templates/global/proxy/plugins/` | Every proxy |

Before each server starts, RustCL rebuilds its `plugins/` folder from global, then the group, then the template.
So:

- Add a `.phar` and every server of the template loads it on its next start.
- Delete it and it's gone on the next start, also on static servers.

Upload and delete plugins in the web panel too: **Templates → <name> → Files → Plugins**.

!!! note "Proxy plugins"
    WaterdogPE plugins (`.jar`) go in a proxy template's `plugins/` folder, for example
    `templates/Proxy/plugins/`.

## Edit a plugin's config

Most plugins write a `config.yml` the first time they start. On a normal server that file is in `tmp/`, which is
deleted when the server stops, so editing it there does nothing.

RustCL handles this for you. **When a server stops, RustCL copies the config files its plugins made into the
template**, if the template doesn't have them yet:

```
templates/Lobby/plugin_data/MyPlugin/config.yml
```

1. Start the template's server once, then stop it.
2. Edit `templates/<name>/plugin_data/<Plugin>/config.yml`, or in the web panel: **Files → Plugin data**, click
   the file.
3. Restart the template's servers. Every new server gets your edited file.

RustCL never overwrites a file you edited. It copies only the files directly in each plugin's folder (up to 1 MB),
not logs, and not RustBridge's own config.

On a proxy template, plugin configs are in `templates/<name>/plugins/<Plugin>/`.

### Static servers

A static server keeps its own folder. When it starts, it takes every plugin data file from its template that is
newer than its own copy. So editing the template's copy still works.

## Plugins that store player data

Player data a plugin saves in `plugin_data/` (stats, economy, ranks) is lost when a normal server stops, and each
server of a template has its own copy. For data that must last and be shared:

- use a database (MySQL, SQLite in a shared folder), or
- use a plugin made for clouds. [RustCore](../plugins/rustcore.md), for example, keeps its stats in the cloud's
  `storage/` folder.
