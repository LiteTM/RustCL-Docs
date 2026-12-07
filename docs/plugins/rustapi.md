# RustAPI (for developers)

RustAPI is a **virion**: a small library you build into your own PocketMine-MP 5 plugin to use the cloud. List
servers and players, move and message players anywhere on the network, start and stop servers, send data between
servers and listen to cloud events.

It talks to the cloud through the RustBridge every server already runs. **Outside RustCL every call does nothing**
(lists are empty, actions return `false`), so the same plugin runs anywhere.

Needs RustCL 1.0.5 or newer.

## Install

=== "Poggit"

    In `.poggit.yml`:

    ```yaml
    libs:
      - src: LiteTM/RustCL/RustAPI
        version: ^1.0.0
    ```

=== "By hand"

    Copy `src/rustcl/api/` from the RustCL repository into your plugin, and rename the namespace `rustcl\api` to
    one of your own (for example `myplugin\libs\rustcl\api`), so two plugins can't ship different copies under
    the same name.

In `plugin.yml`, load after RustBridge:

```yaml
softdepend: [RustBridge, RustBridgeLBF]
```

## Quick tour

```php
use rustcl\api\RustCloud;

RustCloud::isConnected();          // the cloud verified this server
RustCloud::getServerName();        // "Lobby-1"
RustCloud::getTemplateName();      // "Lobby"

foreach (RustCloud::getServers("Duels") as $s) {
    echo "$s->name $s->status $s->players/$s->maxPlayers\n";
}
RustCloud::getNetworkPlayerCount();
RustCloud::getPlayer("Steve")?->server;   // where Steve is
```

### Move and message players

```php
RustCloud::transferToTemplate($player, "Duels");   // emptiest free Duels server
RustCloud::sendToLobby($player);
RustCloud::message("Steve", "§6Match found!", "TITLE");
RustCloud::kick("Steve", "Cheating");
```

### Control the cloud

Same power as a manager: call these only for trusted senders.

```php
RustCloud::startServer("Duels", 2, function (string $result) : void {
    // "NONE" = ok, "TEMPLATE_EXISTENCE", "MAX_SERVERS"
});
RustCloud::execute("Duels-1", "list", function (?array $lines) : void {
    // the command's output, or null after 5 seconds
});
```

### Messages between servers

```php
// every server listens
RustCloud::subscribe("duels:queue", function (string $from, array $data) : void {
    // $from is filled in by the cloud and can't be faked
});

// one server sends
RustCloud::publish("duels:queue", ["player" => "Steve", "kit" => "nodebuff"], "Duels-1");
RustCloud::publish("staff:alert", ["text" => "Report on Lobby-1"]);   // to every other server
```

Channel names: 1–64 characters of `A-Z a-z 0-9 _ - . :`. Data: an array, at most 64 KiB as JSON.

### Events

```php
use rustcl\bridge\api\event\CloudPlayerSwitchServerEvent;

final class MyListener implements Listener {
    public function onSwitch(CloudPlayerSwitchServerEvent $e) : void {
        // $e->getPlayer(), $e->getFrom(), $e->getTo()
    }
}

RustCloud::registerEvents(new MyListener(), $this);   // in onEnable()
```

Events: `CloudServerStartEvent`, `CloudServerStopEvent`, `CloudServerStatusChangeEvent`,
`CloudPlayerJoinNetworkEvent`, `CloudPlayerQuitNetworkEvent`, `CloudPlayerSwitchServerEvent`, `CloudConnectEvent`,
`CloudDisconnectEvent`, `CloudMessageEvent`. Use `RustCloud::registerEvents()`, which skips registering when
RustBridge is missing.

## Notes

- Nothing blocks: reads use the state RustBridge keeps, requests go over its connection.
- Keep player **names**, not `Player` objects, in callbacks.

The full reference is in the RustAPI `README.md` in the RustCL repository.
