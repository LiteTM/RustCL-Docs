# Troubleshooting

## Players can't join

- **Firewall.** Open UDP `19132` on the machine **and** in your host's control panel. See
  [Host on a VPS](guides/vps.md#5-open-the-firewall).
- **Wrong port.** Players join the proxy's port (`19132`), never a server's random port. `list servers` shows the
  proxy's port.
- **Proxy on 19133.** If the proxy is on `19133`, something else holds `19132`: another proxy or a Minecraft
  server you started yourself. Stop it and restart the proxy (`server stop Proxy-1`).
- **Kicked with "maintenance".** The template is in maintenance: `template edit Lobby maintenance false`, or add
  the player with `maintenance add <name>`.
- **No lobby.** With a proxy, players need a running lobby template. Check `list templates` for `lobby=true` and
  `list servers` for a server that is `ONLINE`.

## The proxy doesn't start

WaterdogPE needs **Java 17 or newer**. Check with `java -version`. On Linux: `sudo apt install
openjdk-17-jre-headless`. Then `server stop Proxy-1` to try again.

## A server keeps restarting

- Read its crash report in `storage/crashes/servers/` and its log in
  `templates/<template>/cloud_log_archive/`.
- Stream it live while it starts: `server screen <server>`.
- A plugin failing to load often shows near the top of the log. Remove it from the template's `plugins/`.
- Slow machine? Raise `serverTimeouts.server` in `storage/server_settings.yml`.

## Windows: "Could not listen on 0.0.0.0:&lt;port&gt;"

Windows reserves some TCP port ranges (Hyper-V, WSL). RustCL 1.0.5 and newer test UDP and TCP before giving out a
port. Update RustCL. To see the reserved ranges: `netsh int ipv4 show excludedportrange protocol=tcp`.

## A plugin or pack I added does nothing

- Changes apply to servers that **start** after the change. Restart the template's servers:
  `server stop <template>`.
- A config edited inside a running server is lost on stop. Edit the template's copy in
  `templates/<template>/plugin_data/` instead. See [Plugins and their configs](guides/plugins.md).
- **Packs behind a proxy:** restart the proxy, and check the zip has `/` in its paths. See
  [Resource packs](guides/resource-packs.md#pack-doesnt-load).

## World changes are gone after a restart

That's how normal templates work: every server starts from the template's copy. Save with `server save
<server>`, or make the template [static](concepts/templates.md#static-templates).

## The web panel doesn't open

- Is it on? `httpServer.enabled` in `storage/config.json`.
- From another machine, `httpServer.address` must be `0.0.0.0`, and the port must be open. Or use an SSH tunnel
  (see [Securing the web panel](guides/vps.md#securing-the-web-panel)).
- Forgot the key? It's `httpServer.auth-key` in `storage/config.json`.
- `mkdocs serve` or another program on port `8000`? Change `httpServer.port`.

## "Address already in use" when RustCL starts

Another program (or a second RustCL) uses the cloud network port (`3656`) or the web panel port (`8000`). Stop it,
or change `network.port` / `httpServer.port` in `storage/config.json`.

## Linux: no NetherNet

Linux servers use pmmp's PHP, which has no `ext-webrtc`, so Axolotl's NetherNet transport is off. Players join
over RakNet as usual; nothing to fix.

## Still stuck?

Turn on `debug`, reproduce the problem, and open an issue on
[GitHub](https://github.com/LiteTM/RustCL/issues) with your RustCL version, your system and the log.
