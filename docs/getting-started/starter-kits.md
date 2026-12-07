# Starter kits

A starter kit sets up the templates, server group and plugins of a ready network in one step. Pick one:

- in the first-start questions,
- in the web panel: **Templates → Starter kit**,
- or in the console:

```
kit practice
kit survival
```

`kit` on its own lists the kits.

## Practice network

```
kit practice
```

| What | Details |
|---|---|
| Template | `Practice`: a lobby template, up to 3 servers |
| Group | `PracticeNetwork` |
| Plugins | [RustCore](../plugins/rustcore.md): FFA, duels, cosmetics, stats |

RustCore's FFA arenas and duel maps need worlds. Until you add them, players stay in the practice lobby. Put the
worlds in `templates/Practice/worlds/` and set their names in RustCore's config. See
[RustCore](../plugins/rustcore.md#worlds).

## Hub + Survival

```
kit survival
```

| What | Details |
|---|---|
| Templates | `Hub` (lobby, up to 2 servers) and `Survival` (**static**: keeps its world) |
| Group | `SurvivalNetwork` |
| Plugins | [RustNav](../plugins/rustnav.md) navigator compass on `Hub`. `Survival` runs only RustBridge. |

Players join the hub, pick **Survival** on the compass and keep their progress between restarts.

## Good to know

- **Kits never change existing templates.** A template that already exists is kept as it is, so running a kit
  twice does nothing the second time.
- **Kits add no proxy.** Add one with `template create Proxy proxy` (needs Java 17 or newer). Without a proxy the
  lobby template takes port `19132`.
- RustCore and RustNav are built into RustCL, so a kit needs no downloads for them.
