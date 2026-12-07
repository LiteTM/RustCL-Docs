---
hide:
  - navigation
---

# RustCL

<p class="rcl-hero">A cloud system for Minecraft Bedrock networks. One program starts, watches and scales your
PocketMine-MP servers and WaterdogPE proxy, on Windows and Linux.</p>

RustCL is a rewrite of [PocketCloud](https://github.com/PocketCloudSystem/PocketCloud) v4 in Rust. It is a single
file with no PHP needed for the cloud itself. Your servers connect to it through **RustBridge**, a plugin RustCL
installs on every server by itself.

<div class="grid cards" markdown>

-   :material-download: **Install RustCL**

    ---

    Download the file for your system and run the first-time setup.

    [:octicons-arrow-right-24: Install](getting-started/install.md)

-   :material-lan: **Your first network**

    ---

    A WaterdogPE proxy and a lobby that players can join, in a few commands.

    [:octicons-arrow-right-24: First network](getting-started/first-network.md)

-   :material-sword-cross: **Add a minigame**

    ---

    A new game mode with its own plugins and worlds that scales with players.

    [:octicons-arrow-right-24: Add a minigame](guides/minigame.md)

-   :material-server-network: **Host on a VPS**

    ---

    Run RustCL on a Linux server with a firewall, as a service that survives reboots.

    [:octicons-arrow-right-24: VPS guide](guides/vps.md)

</div>

## What RustCL does

- **Starts servers from templates.** A template is a folder with the plugins, worlds and settings of one kind of
  server. RustCL copies it for every server it starts.
- **Scales with players.** It keeps a minimum number of servers running and starts another when the newest one
  fills up.
- **Restarts crashed servers** and writes a crash report. It can post crashes to Discord.
- **Connects servers to the proxy** on its own. Players join one address and move between servers with `/hub`,
  signs or the navigator compass.
- **Web panel** at `http://127.0.0.1:8000`: live server logs and consoles, a file editor for templates, players,
  groups and starter kits.
- **Updates itself** from GitHub releases when a new version is out.

## Built-in plugins

| Plugin | What it does |
|---|---|
| [RustBridge](plugins/rustbridge.md) | Connects every server and the proxy to the cloud. Installed by RustCL. |
| [RustAPI](plugins/rustapi.md) | Library for developers: use the cloud from your own PocketMine plugin. |
| [RustNav](plugins/rustnav.md) | Navigator compass: players pick a game mode, then a server. |
| [RustCore](plugins/rustcore.md) | Practice core: FFA, duels and cosmetics, with stats shared across the network. |

!!! info "Version"
    These docs are written for **RustCL 1.0.6**. Check your version in the banner when RustCL starts, or with the
    `version` command.
