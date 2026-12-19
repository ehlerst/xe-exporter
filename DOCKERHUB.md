# xe-exporter

Lightweight, pure-Go Prometheus and OpenTelemetry exporter for **Intel Arc GPUs** (Battlemage & Alchemist) using the Linux `xe` kernel driver.

Tested on an Intel Arc B60.

![Grafana Dashboard](https://raw.githubusercontent.com/ehlerst/xe-exporter/master/assets/usage.png)

## Why xe-exporter?

- **100% Native Linux Telemetry:** Reads directly from `sysfs`, `debugfs`, `hwmon`, and optional `xe` PMU — **no CGo, no `xpumanager`, no Level Zero runtime dependencies**.
- **True GPU Idle:** No persistent Level Zero handles keeping the GPU awake between scrapes.
- **Tiny Static Image:** Single static Go binary in a minimal `scratch` container.
- **OTel Native:** Dual export via Prometheus (`/metrics`) and OTLP gRPC push.

## Quick Start

### Docker

```bash
docker run -d \
  --name xe-exporter \
  --restart unless-stopped \
  --device /dev/dri:/dev/dri \
  -v /sys/kernel/debug:/sys/kernel/debug:ro \
  -p 9101:9101 \
  ehlers320/xe-exporter:latest
```

### Podman

> **Note:** Reading `/sys/kernel/debug` requires root privileges inside the container (run with `sudo podman` or as root). On SELinux-enabled hosts (Fedora, RHEL, Rocky), add `--security-opt label=disable` so the container can read `sysfs` and `debugfs`.

```bash
sudo podman run -d \
  --name xe-exporter \
  --restart always \
  --device /dev/dri:/dev/dri \
  -v /sys/kernel/debug:/sys/kernel/debug:ro \
  --security-opt label=disable \
  -p 9101:9101 \
  docker.io/ehlers320/xe-exporter:latest
```

### Optional: Enable `xe` PMU Engine Busyness

Pass `-enable-pmu` along with `--cap-add PERFMON` (or `--cap-add SYS_ADMIN` on older kernels) to collect `xe_gpu_engine_busy_percent`:

```bash
docker run -d \
  --name xe-exporter \
  --restart unless-stopped \
  --device /dev/dri:/dev/dri \
  -v /sys/kernel/debug:/sys/kernel/debug:ro \
  --cap-add PERFMON \
  -p 9101:9101 \
  ehlers320/xe-exporter:latest \
  -enable-pmu
```

> **Note:** On Linux 6.14 `xe` kernels, holding PMU engine events open can prevent `gt-c6` idle residency (causing `xe_gpu_gt_usage_percent` to report `100%`).

## Metrics

| Metric Name | Description | Labels |
| ----------- | ----------- | ------ |
| `xe_gpu_vram_total_bytes` | Total VRAM capacity | `card`, `vram` |
| `xe_gpu_vram_used_bytes` | Current VRAM allocation | `card`, `vram` |
| `xe_gpu_gt_usage_percent` | GPU GT utilization percent | `card`, `gt` |
| `xe_gpu_engine_busy_percent` | GPU engine busyness percent via `xe` PMU (`-enable-pmu`) | `card`, `gt`, `engine` |
| `xe_gpu_frequency_actual_mhz` | Actual clock speed | `card`, `gt` |
| `xe_gpu_frequency_requested_mhz` | Requested clock speed | `card`, `gt` |
| `xe_gpu_frequency_min_mhz` | Configured minimum frequency | `card`, `gt` |
| `xe_gpu_frequency_max_mhz` | Configured maximum frequency | `card`, `gt` |
| `xe_gpu_power_watts` | Power draw (non-blocking energy delta) | `card`, `type` |
| `xe_gpu_power_cap_watts` | Configured power cap limit (`power*_cap`) | `card`, `type` |
| `xe_gpu_power_crit_watts` | Critical power limit (`power*_crit`) | `card`, `type` |
| `xe_gpu_temperature_celsius` | Temperature sensor reading (auto-discovered via `hwmon`) | `card`, `sensor` |
| `xe_gpu_fan_rpm` | Fan speed | `card`, `fan` |
| `xe_gpu_throttle_status` | Frequency throttle status (`0` = unthrottled, `>0` = throttled) | `card`, `gt` |
| `xe_gpu_throttle_reason` | Frequency throttle reasons (flags) | `card`, `gt`, `reason` |

## Flags

| Flag | Default | Description |
| ---- | ------- | ----------- |
| `-prom-port` | `9101` | Port for Prometheus `/metrics` endpoint |
| `-enable-prom` | `true` | Enable Prometheus HTTP endpoint |
| `-otlp-endpoint` | `""` | OTLP gRPC endpoint (e.g., `otel-collector:4317`) |
| `-enable-pmu` | `false` | Enable `xe` PMU per-engine busyness metrics |
| `-debug` | `false` | Enable verbose collection logging |

## Links

- **Source & Issues:** [github.com/ehlerst/xe-exporter](https://github.com/ehlerst/xe-exporter)
- **Grafana Dashboard:** Included in [`grafana/`](https://github.com/ehlerst/xe-exporter/tree/master/grafana) in the GitHub repository
- **License:** MIT
