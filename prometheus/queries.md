# Prometheus Queries

## Availability
up{job="node_exporter"}

## CPU Load
node_load1

## CPU Usage
100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100

## Disk Free Space
node_filesystem_avail_bytes{mountpoint="/"}
