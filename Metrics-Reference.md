# Metrics Reference

All metrics are prefixed with `zfs_`.

## Pool metrics (`zfs_pool_*`)

Sourced from `zpool get` unless noted otherwise. Labels: `pool`.

| Metric | Type | Description |
|--------|------|-------------|
| `zfs_pool_allocated_bytes` | gauge | Storage used within the pool. |
| `zfs_pool_capacity_ratio` | gauge | Ratio of pool space used (0.0-1.0). |
| `zfs_pool_deduplication_ratio` | gauge | Dedup ratio (inverted, so 2.5x dedup = 0.4). |
| `zfs_pool_expand_size_bytes` | gauge | Uninitialized space available for expansion. |
| `zfs_pool_fragmentation_ratio` | gauge | Pool fragmentation (0.0-1.0). |
| `zfs_pool_free_bytes` | gauge | Free space in the pool. |
| `zfs_pool_freeing_bytes` | gauge | Space pending free after dataset/snapshot destroy. |
| `zfs_pool_health` | gauge | Health status code (0=ONLINE, 1=DEGRADED, 2=FAULTED, 3=OFFLINE, 4=UNAVAIL, 5=REMOVED, 6=SUSPENDED). |
| `zfs_pool_leaked_bytes` | gauge | Leaked bytes in the pool. |
| `zfs_pool_readonly` | gauge | Read-only status (0=read-write, 1=read-only). |
| `zfs_pool_size_bytes` | gauge | Total pool size. |

### Scrub metrics

Sourced from `zpool status`. These are always collected and not configurable via `--properties.pool`.

| Metric | Type | When present | Description |
|--------|------|--------------|-------------|
| `zfs_pool_last_scrub_completed_timestamp_seconds` | gauge | After a completed scrub | Unix timestamp of the last scrub completion. |
| `zfs_pool_last_scrub_errors_total` | gauge | After a completed scrub | Number of errors from the last completed scrub. |
| `zfs_pool_scrub_progress_percent` | gauge | During an active scrub | Scrub progress (e.g. 33.58 for 33.58% done). |
| `zfs_pool_scrub_time_left_seconds` | gauge | During an active scrub | Estimated seconds remaining. |

## Dataset metrics (`zfs_dataset_*`)

Sourced from `zfs get`. Labels: `name`, `pool`, `type`.

| Metric | Type | Description |
|--------|------|-------------|
| `zfs_dataset_available_bytes` | gauge | Space available to the dataset and children. |
| `zfs_dataset_compression_ratio` | gauge | Compression ratio achieved. |
| `zfs_dataset_creation_timestamp_seconds` | gauge | Unix timestamp of dataset creation. |
| `zfs_dataset_logical_used_bytes` | gauge | Logical (pre-compression) space used. |
| `zfs_dataset_logical_referenced_bytes` | gauge | Logical space referenced. |
| `zfs_dataset_quota_bytes` | gauge | Quota limit (0 = no quota). |
| `zfs_dataset_ref_compression_ratio` | gauge | Compression ratio for referenced data. |
| `zfs_dataset_referenced_bytes` | gauge | Space referenced by the dataset. |
| `zfs_dataset_ref_quota_bytes` | gauge | Reference quota limit. |
| `zfs_dataset_ref_reservation_bytes` | gauge | Reference reservation. |
| `zfs_dataset_reservation_bytes` | gauge | Reservation. |
| `zfs_dataset_snapshot_count` | gauge | Number of snapshots. |
| `zfs_dataset_snapshot_limit` | gauge | Snapshot limit. |
| `zfs_dataset_used_bytes` | gauge | Total space used. |
| `zfs_dataset_used_by_children_bytes` | gauge | Space used by children. |
| `zfs_dataset_used_by_dataset_bytes` | gauge | Space used by the dataset itself. |
| `zfs_dataset_used_by_ref_reservation_bytes` | gauge | Space used by reference reservation. |
| `zfs_dataset_used_by_snapshots_bytes` | gauge | Space used by snapshots. |
| `zfs_dataset_volume_size_bytes` | gauge | Volume size (volumes only). |
| `zfs_dataset_written_bytes` | gauge | Data written since last snapshot. |

## Exporter metrics

Present unless `--web.disable-exporter-metrics` is set.

| Metric | Type | Description |
|--------|------|-------------|
| `zfs_scrape_collector_duration_seconds` | gauge | Time spent collecting per collector. |
| `zfs_scrape_collector_success` | gauge | Whether the collector succeeded (1) or failed (0). |
