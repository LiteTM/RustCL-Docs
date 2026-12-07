# Move from PocketCloud v4

RustCL reads PocketCloud v4's files as they are, so moving takes a few minutes.

## 1. Copy your data

Stop PocketCloud, then copy into the RustCL folder:

| From PocketCloud | To RustCL |
|---|---|
| `templates/` (with `templates.json`) | `templates/` |
| `groups/` | `groups/` |
| `storage/inGame/*.json` | `storage/inGame/` |

The JSON provider files load as they are.

## 2. Remove CloudBridge

RustCL uses its own bridge, **RustBridge**, and installs it on every server by itself. Delete CloudBridge from
your templates:

```
templates/*/plugins/CloudBridge*.phar
templates/*/plugins/CloudBridge*.jar
```

## 3. Start RustCL

```
rustcl
```

Your templates start as before.

## What's different

- **Windows works.** PocketCloud v4 only ran on Linux.
- **No tmux or screen.** RustCL starts and watches the server processes itself on both systems.
- **PocketMine and PHP come with RustCL** (Axolotl-PM, and PHP 8.4 on Windows). Set `software.server` in
  `storage/server_settings.yml` to a URL to use another PocketMine build.
- **Web panel** with live logs, a template file editor and starter kits.

## Not supported

- PHP cloud plugins and their API (use [RustAPI](../plugins/rustapi.md) from a PocketMine plugin instead)
- CloudBridge's NPC module and translations
- The MySQL provider
- Timings and bStats
