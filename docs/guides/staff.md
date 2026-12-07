# Managers, maintenance and modules

## Managers

Managers are made **OP on every PocketMine server each time they join**, also on templates in maintenance.

```
manager add Steve
manager remove Steve
manager list
```

Or in the web panel: **Groups → Managers**. Names match without case. Removing a manager takes their OP away on
running servers. The list is in `storage/inGame/managers.json`.

!!! danger
    Managers are matched by name. Make sure every server players can reach checks Xbox accounts: behind a proxy
    it does; without one, set `xbox-auth=on` (see [Host on a VPS](vps.md#5-open-the-firewall)).

## Maintenance

Put a template in maintenance to keep players out while you work on it:

```
template edit Lobby maintenance true
```

Only players on the maintenance whitelist, managers, and players with `rustbridge.maintenance.bypass` can join:

```
maintenance add Steve
maintenance remove Steve
maintenance list
```

Turn it off with `template edit Lobby maintenance false`.

## Notifications

Players with the `rustbridge.notify` permission (OP by default) can turn cloud notifications on and off in-game
with `/cloudnotify`. Server starts, stops and crashes, and player joins, leaves, kicks and server switches then show
up in their chat. Which player events are sent is set in [`log_settings.yml`](discord.md#player-logs).

## Modules

```
module hub_command_module true
module hub_command_module false
```

| Module | What it does |
|---|---|
| `hub_command_module` | `/hub` and `/lobby` send players to the emptiest lobby. Off: servers get `RustBridgeLBF` (the same plugin without those commands), so your own lobby command can use the names. |

`[RustCloud]` server signs are always on.

## In-game control panel

`/cloud` (permission `rustbridge.command`, OP by default) opens forms to list, start, stop and save servers.
Also as commands:

| Command | What |
|---|---|
| `/cloud list [servers\|templates\|modules\|players\|groups]` | List things |
| `/cloud start <template> [count]` | Start servers |
| `/cloud stop <server\|template\|group> [force]` | Stop servers |
| `/cloud save [server]` | Save a server's worlds into its template (this server if left out) |
