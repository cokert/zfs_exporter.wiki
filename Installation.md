# Installation

## From source

Requires Go 1.24+.

```sh
go install github.com/cokert/zfs_exporter/v2@latest
```

## From release binaries

Download the appropriate tarball from the [releases page](https://github.com/cokert/zfs_exporter/releases), extract, and place the binary in your `$PATH`.

```sh
tar xf zfs_exporter-*.tar.gz
sudo cp zfs_exporter /usr/local/bin/
```

## Running as a systemd service

Create `/etc/systemd/system/zfs_exporter.service`:

```ini
[Unit]
Description=Prometheus ZFS Exporter
After=network-online.target

[Service]
ExecStart=/usr/local/bin/zfs_exporter
Restart=on-failure
User=root

[Install]
WantedBy=multi-user.target
```

> **Note:** The exporter needs root (or equivalent privileges) to run `zpool` and `zfs` commands.

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now zfs_exporter
```

Verify it's running:

```sh
curl http://localhost:9134/metrics
```

## Docker

See [Docker](Docker.md) for container-based deployment.
