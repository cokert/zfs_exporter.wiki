# Docker

The exporter is published as a Docker image on GitHub Container Registry.

## Prerequisites

The container requires access to the host's ZFS devices and the ZFS kernel module must be loaded on the host. The container includes the ZFS userspace tools.

## Running standalone

```sh
docker run -d \
  --name zfs-exporter \
  --privileged \
  -v /dev:/dev:ro \
  -v /sys:/sys:ro \
  -p 9134:9134 \
  ghcr.io/cokert/zfs-exporter:latest
```

With specific pools and a longer deadline:

```sh
docker run -d \
  --name zfs-exporter \
  --privileged \
  -v /dev:/dev:ro \
  -v /sys:/sys:ro \
  -p 9134:9134 \
  ghcr.io/cokert/zfs-exporter:latest \
  --pool tank --pool backup --deadline 15s
```

## Docker Compose

Example `compose.yaml` that runs the exporter alongside Prometheus:

```yaml
services:
  zfs-exporter:
    image: ghcr.io/cokert/zfs-exporter:latest
    container_name: zfs-exporter
    privileged: true
    volumes:
      - /dev:/dev:ro
      - /sys:/sys:ro
    ports:
      - "9134:9134"
    command:
      - "--pool=tank"
      - "--deadline=15s"
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    restart: unless-stopped

volumes:
  prometheus_data:
```

With the corresponding `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: zfs
    scrape_interval: 30s
    scrape_timeout: 20s
    static_configs:
      - targets:
          - zfs-exporter:9134
```

## Notes

- **`--privileged` is required** for the container to access ZFS devices. Without it, `zpool` and `zfs` commands will fail.
- The `/dev` and `/sys` bind mounts give the container visibility into the host's block devices and ZFS kernel interfaces.
- Set `--deadline` shorter than your Prometheus `scrape_timeout`. If a collection exceeds the deadline, the exporter returns cached data from the previous successful run.
- Docker images are built automatically on tagged releases via GitHub Actions and pushed to `ghcr.io`.
