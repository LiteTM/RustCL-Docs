# Console commands

Type these in the RustCL console, or in the web panel's console. `help` lists them.

## General

| Command | What |
|---|---|
| `help` | List all commands |
| `version` | Version information |
| `status` (or `monitor`) | Cloud performance |
| `list <servers\|templates\|groups\|players>` | List things |
| `update` | Download the server software and bridges again on the next start |
| `debug` | Turn debug logging on or off |
| `clear` | Clear the console |
| `exit` (or `stop`, `shutdown`) | Stop all servers and the cloud |

## Servers

| Command | What |
|---|---|
| `server start <template> [amount]` | Start servers |
| `server stop <server\|template\|group\|all> [force]` | Stop servers. `force` kills them right away. |
| `server send <server> <command...>` | Run a console command on a server |
| `server list` | List servers |
| `server info <server>` | Status, port, TPS, memory, CPU and folder |
| `server save <server>` | Save its worlds and player data into the template |
| `server screen <server\|off>` | Stream a server's log into the console |

## Templates

| Command | What |
|---|---|
| `template create <name> [server\|proxy] [lobby]` | Create a template |
| `template edit <name> <key> <value>` | Change a [setting](../concepts/templates.md#settings) |
| `template remove <name>` | Remove a template |
| `template info <name>` | Show a template's settings |
| `template list` | List templates |
| `kit [practice\|survival]` | Set up a [starter network](../getting-started/starter-kits.md) |

Keys for `template edit`: `lobby`, `maintenance`, `static`, `alwaysCopyToStaticServers`, `maxPlayerCount`,
`minServerCount`, `maxServerCount`, `startNewPercentage`, `autoStart`.

## Groups

| Command | What |
|---|---|
| `group create <name> [t1,t2]` | Create a group, optionally with templates |
| `group remove <name>` | Remove a group |
| `group addt <group> <t1,t2>` | Add templates to a group |
| `group removet <group> <t1,t2>` | Remove templates from a group |
| `group list` | List groups |

## Players

| Command | What |
|---|---|
| `player list` | Everyone on the network |
| `player info <player>` | Where a player is |
| `player kick <player> [reason]` | Kick from the network |
| `player text <player> <type> <text...>` | Send text. Types: `message`, `popup`, `tip`, `title`, `action_bar`, `toast_notification` |
| `player transfer <player> <server>` | Move a player to a server |

## Staff

| Command | What |
|---|---|
| `maintenance add\|remove <player>` | Edit the [maintenance](../guides/staff.md#maintenance) whitelist |
| `maintenance list` | Show the whitelist |
| `manager add\|remove <player>` | [Managers](../guides/staff.md#managers) are OP on every server when they join |
| `manager list` | Show managers |
| `module hub_command_module <true\|false>` | Turn `/hub` and `/lobby` on or off |
