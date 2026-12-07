# RustBridge

RustBridge connects every server and proxy to RustCL. **You don't install it**: RustCL writes it into
`templates/global/server/plugins/` and `templates/global/proxy/plugins/` and keeps it up to date.

| File | For |
|---|---|
| `RustBridge.phar` | PocketMine servers, with `/hub` and `/lobby` |
| `RustBridgeLBF.phar` | PocketMine servers while `hub_command_module` is off: the same plugin without `/hub` and `/lobby` |
| `RustBridge.jar` | WaterdogPE proxies |

## What it does

| | PocketMine | WaterdogPE |
|---|---|---|
| Connects to the cloud; sends TPS, memory and CPU; shuts the server down if RustCL goes away | yes | yes |
| Player join, leave and server switch; kick, text and console commands from the web panel | yes | yes |
| Maintenance check on join | yes | yes |
| Registers servers with the proxy; sends joins and fallbacks to the emptiest lobby | | yes |
| `/hub` and `/lobby` to the emptiest lobby | yes (not in LBF) | yes |
| `/cloud` control panel and `/cloudnotify` | yes | |
| `[RustCloud]` server signs | yes | |
| Moves players between servers without a proxy | yes | |
| Plugin API through [RustAPI](rustapi.md) | yes | |

It also loads every world in the server's `worlds/` folder at startup, and makes [managers](../guides/staff.md#managers)
OP when they join.

## Commands and permissions

| Command | Permission | Default |
|---|---|---|
| `/hub`, `/lobby` | `rustbridge.hub` | everyone |
| `/cloud` (forms), `/cloud list\|start\|stop\|save` | `rustbridge.command` | OP |
| `/cloudnotify` | `rustbridge.notify` | OP |
| Place and break `[RustCloud]` signs | `rustbridge.sign` | OP |
| Join a template in maintenance | `rustbridge.maintenance.bypass` | OP |

## Server signs

Write a sign with `[RustCloud]` on the first line and a template name on the second:

```
[RustCloud]
Duels
```

The sign shows a free server of that template and its players, and sends players there when they tap it. Signs
are stored by the cloud (`storage/inGame/signs.json`), so a sign placed on `Lobby-1` shows on every Lobby
server. Break the sign to remove it.

Sign text, colors and update speed are in RustBridge's `config.yml` under `sign:` (`update-ticks`, `glowing`, and
`layout` with lines per state: `online`, `full`, `maintenance`, `searching`; `{template}` and `{server}` are
filled in). RustCL doesn't copy RustBridge's config into the template by itself, so to change it, copy
`plugin_data/RustBridge/config.yml` from a running server into `templates/<name>/plugin_data/RustBridge/` and
edit it there.

## Moving players without a proxy

Without a proxy, RustBridge moves players with a Bedrock transfer to `transfer-address` and the target's port.
`transfer-address` is `127.0.0.1` by default, which only works on the same PC. **For a network without a proxy
that other people join, set `transfer-address` to your public IP or domain** in
`templates/global/server/server.properties`.

## Source

In the RustCL repository under `bridge/`. `bridge/build.sh <Waterdog.jar> [php]` rebuilds all three files.
