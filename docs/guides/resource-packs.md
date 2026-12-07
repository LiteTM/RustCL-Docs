# Resource packs

## Add a pack

Put the pack (`.zip`, `.mcpack` or a pack folder) into a PocketMine template:

```
templates/Lobby/resource_packs/MyPack.zip
```

On the next start, RustCL adds it to the template's `resource_packs.yml`, which works like PocketMine-MP's own:

```yaml
force_resources: false
resource_stack:
  - MyPack.zip
```

- **Order:** packs higher in `resource_stack` win when two packs change the same file.
- **`force_resources: true`:** players must accept the packs to join.

Packs in `templates/global/server/resource_packs/` go to every server.

## Behind a proxy: restart the proxy

With a WaterdogPE proxy, players get packs **from the proxy** when they connect, never from the server behind
it. Bedrock can't change packs when a player moves between servers.

So RustCL copies the packs of **every** PocketMine template (and the global ones) into the proxy's `packs/`
folder **when the proxy starts**. If any template has `force_resources: true`, RustCL turns on
`force_server_packs` on the proxy.

!!! warning "Added a pack? Restart the proxy."
    The running proxy keeps the packs it started with. After adding or changing a pack:

    ```
    server stop Proxy-1
    ```

    RustCL starts a new proxy with the new packs. This kicks everyone who is online, so do it when the network
    is quiet.

Every player gets the packs of all templates, because they get them once at the proxy.

## Pack doesn't load?

**The zip has backslashes inside.** Zips made with Windows PowerShell's `Compress-Archive` store paths like
`ui\server_form.json`. Minecraft doesn't read those as folders, so the pack does nothing. Zip it again with
7-Zip or Windows Explorer (**right-click → Compress to ZIP file**). To check a zip:

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
[IO.Compression.ZipFile]::OpenRead("MyPack.zip").Entries.FullName
```

Paths must use `/`, and `manifest.json` must be at the top of the zip, not inside a folder.

**Other things to check:**

- `manifest.json` has a `header.uuid` that no other pack on the network uses.
- After changing a pack, raise its `version` in `manifest.json`, or players keep their cached copy.
- The pack is listed in the template's `resource_stack`.
- Behind a proxy, the proxy was restarted after you added it (see above).
