# Folder layout

Everything RustCL needs lives in the cloud folder (the folder RustCL runs in, or the one you pass as its argument).

```
cloud/
├── rustcl.exe                     or rustcl-linux-x86_64
├── storage/
│   ├── config.json                cloud, network and web panel settings
│   ├── server_settings.yml        start commands, timeouts, ports, downloads
│   ├── log_settings.yml           debug, Discord webhook, player logs
│   ├── inGame/                    maintenance, managers, notifications, modules, signs
│   ├── binaries/                  PHP for PocketMine (php-<version>/)
│   ├── software/                  PocketMine-MP.phar, Waterdog.jar
│   ├── crashes/servers/           crash reports
│   ├── staticServers/<server>/    folders of static servers (they keep their worlds)
│   └── rustcore/players/          RustCore's shared stats (when RustCore is used)
├── templates/
│   ├── templates.json             all templates
│   ├── global/server/             copied into every PocketMine server first
│   ├── global/proxy/              copied into every proxy first
│   └── <template>/                plugins/, worlds/, resource_packs/, plugin_data/, cloud_log_archive/
├── groups/
│   ├── groups.json                all groups
│   └── <group>/                   copied into servers of the group's templates
└── tmp/
    └── <server id>/               running non-static servers, deleted when they stop
```

## What to back up

| Back up | Skip |
|---|---|
| `storage/` (without `binaries/` and `software/`, which download again), `templates/`, `groups/` | `tmp/`: it only holds running servers and is cleared every time RustCL starts |

Static servers keep their worlds in `storage/staticServers/`, so backing up `storage/` covers them. Stop a static
server (or run `server save`) before backing it up, so its world is written to disk.

## Moving to another machine

Stop RustCL with `exit`, copy the whole cloud folder, and start the RustCL file for the new system in it. On a
different operating system, delete `storage/binaries/` so the right PHP is installed.
