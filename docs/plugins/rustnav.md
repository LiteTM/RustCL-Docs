# RustNav

RustNav is a **server navigator** for lobbies. Players get a compass in the middle of their hotbar. It opens a
menu of every game mode on the network; picking one lists its servers, and one tap moves the player there.

It is built into RustCL and installed on the `Hub` template by the [Hub + Survival kit](../getting-started/starter-kits.md#hub-survival).
To use it on another lobby, put `RustNav.phar` in that template's `plugins/` folder.

## What players see

- **Compass** in the middle hotbar slot, given on join and respawn. It can't be dropped, moved or lost.
- **Game modes:** every PocketMine template, with how many servers are online and how many players are on them.
  Proxies are left out. Templates in maintenance are marked and closed.
- **Servers:** every online server of the game mode, with players. Full servers and the one you're on are marked.
  **Back** returns to the game modes.

The lists come from the cloud, so new servers show up as soon as RustCL starts them.

## Protected lobby

On servers with RustNav, players **can't break blocks** and **take no damage** of any kind. That's what a hub
wants, but it means RustNav doesn't belong on game servers.

!!! warning
    Don't install RustNav on a template with a game core like [RustCore](rustcore.md): no damage means no PvP.

## Permissions

| Permission | Default | What |
|---|---|---|
| `rustnav.use` | everyone | Get the compass and use it |
| `rustbridge.maintenance.bypass` | OP | Open the servers of a template in maintenance |

RustNav only runs on servers started by RustCL. Without RustBridge it turns itself off.
