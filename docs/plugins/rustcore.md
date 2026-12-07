# RustCore

RustCore is a **practice core**: FFA, duels and cosmetics. It is the RustCL port of LiteCore by LiteTM (LiteTeam),
author PhrqndyDevs.

It is built into RustCL and installed on the `Practice` template by the
[Practice kit](../getting-started/starter-kits.md#practice-network). To use it on another template, put
`RustCore.phar` in that template's `plugins/` folder.

## Features

- **FFA:** Nodebuff, Sumo, Build and Midfight arenas, with a combat tag, kill coins and a kill effect.
- **Duels:** Sumo, Nodebuff, Midfight, Boxing and Bedfight, from the unranked queue or `/duel <player> <mode>`.
- **Cosmetics:** a particle trail shop paid with FFA coins.
- **Sidebar:** rank, KDR, Elo, players fighting and queued, and the server name.
- **Extras:** CPS counter, ender pearl cooldown, `/nick`, `/fly`, `/ping`, RankSystem name tags.

## Made for the cloud

- **Shared stats.** Kills, deaths, coins, Elo and trails are saved in the cloud's
  `storage/rustcore/players/`, not in the server folder. They survive restarts, and every RustCore server shares
  them. Turn it off with `shared-stats: false`.
- **Network hub item:** a nether star in the lobby hotbar sends players to the emptiest lobby.
- **`/spawn`** goes back to this server's practice lobby. `/hub` and `/lobby` stay with RustBridge and go to the
  network lobby; they are blocked during combat and duels.

## Worlds

The practice lobby is the server's default world (`level-name`). FFA arenas and duel maps need their own worlds
in the template:

```
templates/Practice/worlds/ffa_nodebuff/
templates/Practice/worlds/ffa_sumo/
templates/Practice/worlds/examplesumoworld/
```

Until they exist, FFA and duels say they're unavailable and players stay in the lobby.

## Config

After the first start, the files are in `templates/Practice/plugin_data/RustCore/` (or in the web panel:
**Files → Plugin data**):

| File | What |
|---|---|
| `config.yml` | Branding, RustCL options, FFA world names, combat and pearl timings, trail prices |
| `arenas.yml` | One template world, two spawns, beds and void height per duel mode |
| `nicknames.txt` | Names `/nick` picks from |

`config.yml`, the parts you're most likely to change:

```yaml
server-name: RustCore
server-ip: play.yourserver.net
discord: discord.gg/yourinvite

shared-stats: true
hub-item: true

ffa-nodebuff: ffa_nodebuff
ffa-sumo: ffa_sumo
ffa-build: ffa_build
ffa-midfight: ffa_midfight
```

`arenas.yml`, one block per mode. Each duel copies the world and deletes the copy when it ends:

```yaml
sumo:
  world: examplesumoworld
  spawn1: "100.5:65:100.5"
  spawn2: "110.5:65:100.5"
  void-y: 60
```

## Commands

| Command | Permission | Default |
|---|---|---|
| `/spawn` | `rustcore.lobby` | everyone |
| `/duel <player> <mode>`, `/accept <player>` | `rustcore.duel` | everyone |
| `/ping [player]` | `rustcore.ping` | everyone |
| `/fly <on\|off>` | `rustcore.fly` | OP |
| `/nick [reset]`, `/customnick <name\|reset>` | `rustcore.nick` | OP |
| Build in the lobby and FFA (creative only) | `rustcore.staff` | OP |

!!! warning
    Don't install RustCore next to another practice core or next to [RustNav](rustnav.md). They handle the same
    items and events.
