# Prometheus PromQL Practical Operations Cheat Sheet

```promql
# Host CPU utilization % (5m average)
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Available memory %
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# Disks predicted to fill within 24 hours
predict_linear(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}[6h], 24 * 3600) < 0

# Top 10 noisier syslog hosts in the last hour
topk(10, sum by (host) (increase(syslog_messages_total[1h])))
```
