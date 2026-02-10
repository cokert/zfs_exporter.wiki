# Configuration

All configuration is done via command-line flags. There is no config file.

## Flags

### General

| Flag | Default | Description |
|------|---------|-------------|
| `--web.listen-address` | `:9134` | Address and port to listen on. |
| `--web.telemetry-path` | `/metrics` | Path under which to expose metrics. |
| `--web.disable-exporter-metrics` | `false` | Exclude metrics about the exporter itself (`promhttp_*`, `process_*`, `go_*`). |
| `--deadline` | `8s` | Maximum collection duration before returning cached data. Set this shorter than your Prometheus scrape timeout. The current run continues in the background and updates the cache when done. |
| `--log.level` | `info` | Log verbosity (`debug`, `info`, `warn`, `error`). |
| `--log.format` | `logfmt` | Log format (`logfmt`, `json`). |

### Pool selection

| Flag | Default | Description |
|------|---------|-------------|
| `--pool` | *(all pools)* | Name of a pool to collect. Repeat for multiple pools. |
| `--exclude` | *(none)* | Regex pattern to exclude datasets/snapshots/volumes. May be specified multiple times. |

### Collector toggles

Each collector can be enabled or disabled independently.

| Flag | Default | Description |
|------|---------|-------------|
| `--collector.pool` | `true` | Enable pool-level metrics. |
| `--collector.dataset-filesystem` | `true` | Enable filesystem dataset metrics. |
| `--collector.dataset-snapshot` | `false` | Enable snapshot metrics (disabled by default due to cardinality). |
| `--collector.dataset-volume` | `true` | Enable volume metrics. |

### Property selection

Each collector has a configurable list of ZFS properties to collect. These map directly to ZFS property names (as shown by `zpool get all` or `zfs get all`).

| Flag | Default |
|------|---------|
| `--properties.pool` | `allocated,dedupratio,fragmentation,free,freeing,health,leaked,readonly,size` |
| `--properties.dataset-filesystem` | `available,logicalused,quota,referenced,used,usedbydataset,written` |
| `--properties.dataset-snapshot` | `logicalused,referenced,used,written` |
| `--properties.dataset-volume` | `available,logicalused,referenced,used,usedbydataset,volsize,written` |

Any ZFS property can be added by name. Properties not explicitly supported by the exporter will be emitted as a gauge with a numeric value and a warning in the logs.

Additionally, pool-level **scrub metrics** are always collected (they are not configurable via `--properties.pool` because they come from `zpool status` rather than `zpool get`):

- `zfs_pool_last_scrub_completed_timestamp_seconds`
- `zfs_pool_last_scrub_errors_total`
- `zfs_pool_scrub_progress_percent` (only present during an active scrub)
- `zfs_pool_scrub_time_left_seconds` (only present during an active scrub)

## Examples

Collect only the `tank` pool:

```sh
zfs_exporter --pool tank
```

Collect two pools with extra properties:

```sh
zfs_exporter --pool tank --pool backup \
  --properties.pool allocated,free,size,health,capacity
```

Exclude Docker datasets and enable snapshot collection:

```sh
zfs_exporter \
  --exclude '^tank/docker/' \
  --collector.dataset-snapshot
```

Reduce noise in a monitoring stack:

```sh
zfs_exporter \
  --web.disable-exporter-metrics \
  --deadline 15s \
  --log.level warn
```
