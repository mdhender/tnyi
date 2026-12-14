---
title: Set up a new game
weight: 10
---

This guide installs T'Nyi on a DigitalOcean droplet running Ubuntu and brings a new game up behind HTTPS, with an administrator account ready to sign in.

Each installation holds one game.
For a second game, repeat this guide with a different directory, user, port, and domain name.

## Before you begin

You need:

- A droplet running Ubuntu, which you can reach over SSH as a user with `sudo`.
- A domain name for the game, such as `game.example.com`, with a DNS `A` record pointing at the droplet.
- Ports 80 and 443 open to the droplet, in its cloud firewall and in `ufw` if you use it.
- On your own machine: the T'Nyi source, Go, and Node.js with npm.

The commands below use `game.example.com` and a droplet login of `you@droplet`; replace them with your own.

## Steps

{{% steps %}}

### Build the application

On your own machine, in the T'Nyi source directory, build the front end, then build the binary for the droplet:

```shell
npm run build
GOOS=linux GOARCH=amd64 go build -o tnyi .
```

Package the binary with the front end's assets and copy them to the droplet:

```shell
tar czf tnyi.tar.gz tnyi public
scp tnyi.tar.gz you@droplet:
```

### Install the files

On the droplet, create a system user to run the game, and the directory it runs from:

```shell
sudo useradd --system --home-dir /srv/tnyi --shell /usr/sbin/nologin tnyi
sudo mkdir -p /srv/tnyi/storage
sudo tar xzf ~/tnyi.tar.gz -C /srv/tnyi
sudo chown -R tnyi:tnyi /srv/tnyi/storage
```

The application writes only to `storage/`; the binary and `public/` stay owned by `root`.

### Set up the systemd service

Create `/etc/systemd/system/tnyi.service`:

```ini
[Unit]
Description=T'Nyi
After=network.target

[Service]
User=tnyi
Group=tnyi
WorkingDirectory=/srv/tnyi
ExecStart=/srv/tnyi/tnyi
Restart=always
KillSignal=SIGTERM
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

The application reads its environment file from its working directory, so `WorkingDirectory` must be `/srv/tnyi`.

Load the unit and enable it to start at boot, but do not start it yet:

```shell
sudo systemctl daemon-reload
sudo systemctl enable tnyi
```

### Configure the environment file

Generate an encryption key for this installation:

```shell
cd /srv/tnyi
sudo -u tnyi ./tnyi key:generate --show
```

Create `/srv/tnyi/.env`, putting the key it printed in `APP_KEY`:

```ini
APP_NAME="T'Nyi"
APP_ENV=production
APP_DEBUG=false
APP_KEY=base64:...
APP_URL=https://game.example.com
DATABASE_URL=sqlite:storage/database.sqlite
```

The file holds secrets, so let only `root` write it and only the `tnyi` group read it:

```shell
sudo chown root:tnyi /srv/tnyi/.env
sudo chmod 640 /srv/tnyi/.env
```

{{< callout type="warning" >}}
Keep `APP_DEBUG=false`.
With debug mode on, an error page shows the error's details to anyone who visits it.
{{< /callout >}}

The application listens on `127.0.0.1:8000`, which only the droplet itself can reach.
If another installation already uses that port, set `SERVER_PORT` to a free one.

### Initialize the database

Start the service:

```shell
sudo systemctl start tnyi
```

There is no separate command to create the database.
Each time the application starts, it creates the SQLite database if it is missing and applies any migrations it has not yet run.

Check that the application is up and the database exists:

```shell
curl -i http://127.0.0.1:8000/up
ls -l /srv/tnyi/storage/database.sqlite
```

`/up` answers `200 OK` once the application has started.
If it does not, read the service's log with `journalctl -u tnyi`.

### Seed the administrator account

Create the administrator's account:

```shell
cd /srv/tnyi
sudo -u tnyi ./tnyi user:create-admin
```

The command asks for the administrator's name, email address, and password.
Let it prompt you for the password rather than passing `--password`, which would leave the password in your shell history.

### Serve the game over HTTPS

Install Caddy by following [Caddy's instructions for Ubuntu](https://caddyserver.com/docs/install#debian-ubuntu-raspbian).
The package runs Caddy as a systemd service.

Replace the contents of `/etc/caddy/Caddyfile` with:

```text
game.example.com {
	reverse_proxy 127.0.0.1:8000
}
```

Reload Caddy, which fetches a certificate for the domain on its first request:

```shell
sudo systemctl reload caddy
```

Check the game from your own machine:

```shell
curl -i https://game.example.com/up
```

Then open `https://game.example.com` in a browser and sign in as the administrator.

{{% /steps %}}

{{< callout type="warning" >}}
Whether T'Nyi needs a queue worker or a scheduler running beside the web server has not been decided.
This guide will gain a step for each one it needs.
{{< /callout >}}

## Next

The game is running and the administrator can sign in.
Hand over to the administrator, who carries on from inside the application; see the [administrator's handbook]({{< relref "/admin" >}}).
