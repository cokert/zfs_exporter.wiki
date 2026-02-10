# Prometheus Integration

## Scrape configuration

Add the exporter as a target in your `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: zfs
    scrape_interval: 30s
    scrape_timeout: 20s
    static_configs:
      - targets:
          - localhost:9134
```

Set `scrape_timeout` longer than the exporter's `--deadline` flag (default 8s). The exporter will return cached data if collection exceeds the deadline, so the scrape itself should not time out.

For multiple hosts:

```yaml
scrape_configs:
  - job_name: zfs
    scrape_interval: 30s
    scrape_timeout: 20s
    static_configs:
      - targets:
          - fileserver:9134
          - nas:9134
        labels:
          env: production
```

## Useful alerting rules

### Pool health

```yaml
groups:
  - name: zfs
    rules:
      - alert: ZFSPoolDegraded
        expr: zfs_pool_health != 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "ZFS pool {{ $labels.pool }} is unhealthy"
          description: "Health status is {{ $value }} (0=ONLINE)."

      - alert: ZFSPoolCapacityHigh
        expr: zfs_pool_capacity_ratio > 0.80
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "ZFS pool {{ $labels.pool }} is {{ $value | humanizePercentage }} full"

      - alert: ZFSScrubErrors
        expr: zfs_pool_last_scrub_errors_total > 0
        labels:
          severity: critical
        annotations:
          summary: "ZFS pool {{ $labels.pool }} had {{ $value }} scrub errors"

      - alert: ZFSScrubStale
        expr: time() - zfs_pool_last_scrub_completed_timestamp_seconds > 30 * 24 * 3600
        for: 1h
        labels:
          severity: warning
        annotations:
          summary: "ZFS pool {{ $labels.pool }} has not been scrubbed in over 30 days"
```

## Useful Grafana queries

Pool space usage over time:

```promql
zfs_pool_allocated_bytes / zfs_pool_size_bytes
```

Space remaining:

```promql
zfs_pool_free_bytes
```

Dataset growth rate (bytes/sec over the last hour):

```promql
rate(zfs_dataset_written_bytes[1h])
```

Scrub progress during an active scrub:

```promql
zfs_pool_scrub_progress_percent
```
