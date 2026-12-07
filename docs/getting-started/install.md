# Install RustCL

RustCL is one file. Put it in an empty folder: that folder becomes your **cloud folder**, where RustCL keeps its
templates, settings and running servers.

## What you need

- **Windows 10/11 x64** or **Linux x64** (any distribution: the Linux file is static and needs nothing installed).
- **Java 17 or newer**, only if you run a WaterdogPE proxy. PocketMine servers don't need Java.
- Nothing else. RustCL ships PocketMine (Axolotl-PM) and RustBridge inside the file. On Windows it also ships PHP
  8.4; on Linux it downloads pmmp's PHP 8.4 build the first time a server starts.

## Download

Get the latest release from [GitHub](https://github.com/LiteTM/RustCL/releases/latest):

| File | System |
|---|---|
| `rustcl.exe` | Windows x64 |
| `rustcl-linux-x86_64` | Linux x64 |

## First start

=== "Windows"

    Make a folder, for example `C:\cloud`, put `rustcl.exe` in it and double-click it, or run it from a terminal:

    ```powershell
    cd C:\cloud
    .\rustcl.exe
    ```

=== "Linux"

    ```bash
    mkdir ~/cloud && cd ~/cloud
    # copy rustcl-linux-x86_64 here, then:
    chmod +x rustcl-linux-x86_64
    ./rustcl-linux-x86_64
    ```

    On a VPS, read [Host on a VPS](../guides/vps.md) to keep it running after you log out.

RustCL uses the folder it runs in. To use another folder, pass it as the only argument:

```
rustcl D:\cloud
```

!!! warning
    RustCL takes **any** argument as the cloud folder. `rustcl --version` makes a cloud in a folder called
    `--version`. Use the `version` command inside RustCL instead.

## Setup questions

The first start asks a few questions. Press ++enter++ to keep the default.

| Question | Default | What it means |
|---|---|---|
| Cloud network port | `3656` | The port servers use to talk to RustCL. Only used on this machine; keep it closed in your firewall. |
| Web panel / HTTP API port | `8000` | The web panel and API. |
| Make the web panel reachable from other machines? | `no` | `yes` listens on all addresses, so you can open the panel from your PC when RustCL runs on a VPS. |
| Starter kit | `none` | Sets up a ready network: see [Starter kits](starter-kits.md). |

RustCL then prints the **web panel key**. You need it to log in. It is saved in `storage/config.json` as
`auth-key`, so you can look it up later.

## Open the web panel

Go to `http://127.0.0.1:8000` and log in with the key. On a VPS with the panel open to other machines, use
`http://<your-server-ip>:8000`.

## Updates

When RustCL starts it checks GitHub for a newer release. If there is one it asks `Update now?`; answer `yes` and it
downloads the new file, swaps it in and restarts in the same folder. Without a terminal (as a service) it only logs
that an update is out.

To turn the check off, set `checkUpdates` to `false` in `storage/config.json`.

## Next

[Build your first network :octicons-arrow-right-24:](first-network.md){ .md-button .md-button--primary }
