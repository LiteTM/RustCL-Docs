# Host on a VPS with a firewall

This guide runs RustCL on a Linux VPS (Ubuntu or Debian), opens only the ports players need, and keeps the cloud
running after you log out and after a reboot.

## What you need

- A Linux x64 VPS. 2 GB of RAM runs a proxy and a couple of small servers; plan about 500 MB to 1 GB per
  PocketMine server and 512 MB for the proxy.
- SSH access as a user with `sudo`.
- Java 17 or newer if you run a proxy.

## 1. Make a user and a folder

Don't run the cloud as `root`:

```bash
sudo adduser --disabled-password --gecos "" rustcl
sudo -iu rustcl
mkdir ~/cloud && cd ~/cloud
```

## 2. Install Java (for the proxy)

```bash
sudo apt update
sudo apt install -y openjdk-17-jre-headless
java -version
```

Run the `sudo` lines as your own admin user, not as `rustcl`.

## 3. Download RustCL

```bash
cd ~/cloud
curl -LO https://github.com/LiteTM/RustCL/releases/latest/download/rustcl-linux-x86_64
chmod +x rustcl-linux-x86_64
```

The Linux file is static: it runs on any x86_64 distribution without extra libraries.

## 4. First start

Run it once by hand to answer the setup questions:

```bash
./rustcl-linux-x86_64
```

- **Make the web panel reachable from other machines?** Answer `yes` if you want to open the panel from your PC.
  Read [Securing the web panel](#securing-the-web-panel) first.
- Note the **web panel key** it prints.

Create your templates (see [Your first network](../getting-started/first-network.md)), then stop the cloud with:

```
exit
```

## 5. Open the firewall

Players only need the proxy's port. Everything else stays closed.

| Port | Protocol | Open? | What |
|---|---|---|---|
| `19132` | UDP | **yes** | The proxy (or the lobby when you have no proxy). Players join here. |
| `8000` | TCP | only if you use the panel from outside | Web panel and HTTP API |
| `3656` | TCP | **no** | Cloud network. Servers talk to RustCL on this machine only. |
| `40000-65535` | UDP | **no** | Servers behind the proxy. Players reach them through the proxy. |
| `22` | TCP | yes | SSH. Keep it open or you lock yourself out. |

=== "ufw (Ubuntu, Debian)"

    ```bash
    sudo ufw allow 22/tcp
    sudo ufw allow 19132/udp
    sudo ufw allow from <your-home-ip> to any port 8000 proto tcp   # optional: panel from your PC only
    sudo ufw enable
    sudo ufw status
    ```

=== "firewalld (Rocky, Alma, Fedora)"

    ```bash
    sudo firewall-cmd --permanent --add-service=ssh
    sudo firewall-cmd --permanent --add-port=19132/udp
    sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<your-home-ip>" port port="8000" protocol="tcp" accept'
    sudo firewall-cmd --reload
    ```

!!! warning "Your host has a firewall too"
    Many VPS hosts (Hetzner, OVH, Oracle Cloud, AWS, Google Cloud) have a firewall or "security group" in their
    own control panel. Open UDP `19132` there as well, or players can't connect even when `ufw` allows it.

!!! danger "No proxy? Turn on Xbox login"
    RustCL's default `server.properties` has `xbox-auth=off`, because behind a proxy the proxy checks each
    player's Xbox account (`online_mode: true`). **Without a proxy, your lobby faces the internet with no login
    check:** anyone can join under any name, including a [manager's](staff.md#managers) name, and managers are made
    OP. If players join a server directly, set this in `templates/global/server/server.properties` (or in the
    template's own copy) and restart:

    ```properties
    xbox-auth=on
    ```

    Switch it back to `off` when you add a proxy, or the servers behind it reject players.

!!! info "Players joining servers directly"
    While a proxy runs, RustBridge kicks players who connect to a sub-server's port directly. Keeping those ports
    closed is still better: nobody can find them.

## 6. Run RustCL as a service

A systemd service starts RustCL at boot and restarts it if it stops. Create
`/etc/systemd/system/rustcl.service`:

```ini
[Unit]
Description=RustCL cloud
After=network-online.target
Wants=network-online.target

[Service]
User=rustcl
WorkingDirectory=/home/rustcl/cloud
ExecStart=/home/rustcl/cloud/rustcl-linux-x86_64
KillSignal=SIGINT
TimeoutStopSec=60
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

`KillSignal=SIGINT` matters: RustCL treats ++ctrl+c++ (SIGINT) as `exit`, so it stops every server cleanly and
archives their logs before it quits.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rustcl
sudo systemctl status rustcl
journalctl -u rustcl -f        # live log
```

As a service RustCL has no console to type into. Use the web panel's console, or the HTTP API:

```bash
curl -s -X POST http://127.0.0.1:8000/v1/console \
  -H "auth-key: <your key>" -H "Content-Type: application/json" \
  -d '{"command":"list servers"}'
```

!!! tip "Prefer a console? Use screen or tmux"
    Instead of a service, run RustCL in `screen` and detach with ++ctrl+a++ ++d++:

    ```bash
    screen -S cloud ./rustcl-linux-x86_64
    screen -r cloud    # come back later
    ```

    It survives logging out, but not a reboot.

## Updates on a VPS

As a service, RustCL only logs that an update is out (`journalctl -u rustcl`). To update:

```bash
sudo systemctl stop rustcl
sudo -iu rustcl
cd ~/cloud
curl -LO https://github.com/LiteTM/RustCL/releases/latest/download/rustcl-linux-x86_64
chmod +x rustcl-linux-x86_64
exit
sudo systemctl start rustcl
```

## Securing the web panel

The panel and API can stop servers, run console commands and upload plugins. Anyone with the key controls your
network.

- **Best:** keep it on `127.0.0.1` (answer `no` in setup) and reach it through an SSH tunnel from your PC:

    ```bash
    ssh -L 8000:127.0.0.1:8000 you@your-vps
    ```

    Then open `http://127.0.0.1:8000` on your PC.

- If you open it to the internet, allow port `8000` only from your own IP (see the firewall step), and change
  the key: set a long random `auth-key` in `storage/config.json` and restart RustCL.
- The panel uses plain HTTP. For HTTPS, put it behind a reverse proxy such as Caddy or nginx.

## Linux notes

- PocketMine servers use pmmp's PHP 8.4 build, which RustCL downloads the first time. It has no `ext-webrtc`, so
  Axolotl's NetherNet transport is off on Linux. Players join over RakNet as usual.
- Back up `templates/`, `groups/` and `storage/`. `tmp/` holds only running servers and is cleared on start.
