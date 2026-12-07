# Worlds

Every PocketMine template has a `worlds/` folder. RustBridge loads every world in it when a server of the
template starts.

## Add a world

1. Copy the world folder (the folder that contains `level.dat`) into the template:

    ```
    templates/Lobby/worlds/MyLobby/level.dat
    ```

    Or upload it in the web panel: **Templates → Lobby → Files → Worlds → Upload**, as a `.zip` of the world
    folder. RustCL unpacks it and replaces a world with the same name.

2. To make players spawn in it, set it as the default world in the template's `server.properties`:

    ```properties
    level-name=MyLobby
    ```

3. Restart the template's servers: `server stop Lobby`.

Other worlds in the folder are loaded too, so plugins (arenas, portals, `/mw tp`) can use them without any
loading setup.

## Worlds reset on restart

Servers of a normal template run in `tmp/<id>/`, a fresh copy of the template. Every world starts from the
template's copy and changes are lost when the server stops. That's right for lobbies and minigames.

To keep changes:

| You want | Do this |
|---|---|
| Save the lobby after building | `server save Lobby-1` (or `/cloud save` in-game). It runs `save-all` and copies the worlds back into the template. |
| A survival world that always keeps changes | Use a [static template](../concepts/templates.md#static-templates): its server keeps its own folder in `storage/staticServers/`. |

!!! warning "Windows locks running worlds"
    On Windows, a world that is open can't always be copied. `server save` only replaces worlds it could copy
    completely; a world in use keeps its old template copy. Stop the server or use a static template to save it.

## World too big to upload?

Uploads in the web panel can be up to 1 GB. For bigger worlds, copy the folder into `templates/<name>/worlds/`
yourself.
