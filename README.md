# Prometheus + Grafana Observability Stack

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white&style=flat-square)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white&style=flat-square)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white&style=flat-square)
![Loki](https://img.shields.io/badge/Loki-121212?logo=grafana&logoColor=white&style=flat-square)
![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)

> Your app is down at 3 AM. Do you have dashboards — or do you have `ssh` and hope?

## TL;DR

Observability isn't "installing Grafana". It's wiring the **three pillars** — metrics, logs, traces — into one correlated view so a spike on a dashboard takes you straight to the guilty log line and the exact trace. This repo is a production-shaped reference stack you can boot with one command: **Prometheus** scrapes metrics, **Loki** collects logs, **Tempo** stores traces, **Grafana** glues them together, and **Alertmanager** wakes you up before users do.

## Observability in Plain Words

Think of running an app like driving a car at night:

- **Metrics are the dashboard.** Speed, fuel, engine temperature — numbers that tell you *right now* whether something is wrong. You don't read the whole engine manual while driving; you glance at the dials. Prometheus is the dashboard.
- **Logs are the black box recorder.** When the car breaks down, the dashboard alone can't tell you *why*. Logs are the timestamped diary of everything the app did — every request, every error, every decision. Loki is the filing cabinet for that diary.
- **Traces are the GPS tracking of one single trip.** A user clicks "checkout" and the request hops through five services. A trace follows that one request like a parcel tracking number, showing exactly where the 2-second delay happened. Tempo stores those journeys.

One pillar alone is a guess. All three together — correlated by time and request ID — is observability: you see the spike, open the logs from that exact minute, and follow the slow trace to the guilty service.

```mermaid
flowchart LR
    App["Your App<br/>(metrics + logs + traces)"]
    Prom["Prometheus<br/>metrics"]
    Loki["Loki<br/>logs"]
    Tempo["Tempo<br/>traces"]
    Grafana["Grafana<br/>one pane of glass"]
    AM["Alertmanager<br/>pages you"]

    App -->|"scrape /metrics"| Prom
    App -->|"push logs"| Loki
    App -->|"OTLP spans"| Tempo
    Prom --> Grafana
    Loki --> Grafana
    Tempo --> Grafana
    Prom -->|"alerts"| AM
```

## The Three Pillars, Compared

| | Metrics | Logs | Traces |
|---|---|---|---|
| **What** | Numbers over time (counters, gauges, histograms) | Timestamped text events | A request's journey across services |
| **Storage** | Prometheus (TSDB) | Loki (label-indexed) | Tempo (object storage) |
| **Question it answers** | *"Is error rate spiking?"* | *"What exactly failed?"* | *"Where did the 2s latency come from?"* |
| **Cost profile** | Cheap, fixed cardinality | Expensive if you're sloppy with labels | Sampled (keep 1–10%) |
| **Cardinality trap** | `user_id` as a label → 💥 | High-cardinality labels → 💥 | Unsampled everything → 💥 |

**The correlation superpower:** one Grafana dashboard where clicking a metrics spike jumps to the logs for that time range *and* the trace exemplars behind it. That's the difference between observability and three disconnected tools.

## Architecture

![Observability stack architecture](architecture.svg)

How the pieces fit:

1. **Instrumentation** — your app exposes `/metrics` (Prometheus format), ships structured logs, and emits OTLP traces. Exporters (e.g. `node-exporter`) cover the host.
2. **Collection** — Prometheus *pulls* metrics on a scrape interval; Promtail *pushes* logs to Loki; the app *pushes* spans to Tempo over OTLP.
3. **Visualization** — Grafana is the single frontend with all three as data sources. One dashboard, three pillars, linked by time range and trace IDs.
4. **Alerting** — Prometheus evaluates rules, fires to Alertmanager, which dedupes, groups, silences, and routes (Slack, PagerDuty, email).

## How Each Component Works

### Prometheus — the security guard doing rounds

Imagine a security guard who walks the same route every 15 seconds, checks every door, and writes down what he finds. That's Prometheus: it **pulls** metrics from each target's `/metrics` endpoint on a schedule (the *scrape interval*) and stores the numbers in its own time-series database (TSDB). If a target stops answering, Prometheus knows instantly — the `up` metric drops to `0` — no heartbeat system needed. Pull also means your app never blocks or buffers metrics when the backend is slow.

### Loki — the diary with an index, not a photocopier

Traditional log systems index the *entire text* of every log line — expensive, like photocopying every page of every diary in the building. Loki only indexes a small set of **labels** (`app`, `env`, `level`) and compresses the raw text into chunks. The trade-off: you can only search efficiently by labels plus a text filter, not by arbitrary full text. Keep labels few and low-cardinality and Loki stays cheap and fast.

### Tempo — the parcel tracker

A trace is a parcel tracking number for one request. Each service the request visits adds a *span* — "I spent 120 ms here" — and Tempo stitches the spans into a full journey. Traces are sampled (typically 1–10% of requests, but 100% of errors) because storing every single trip would bankrupt you. In Grafana, a trace links back to the metrics spike and the logs from the same moment.

### Grafana — the control room

Grafana stores no data itself; it is the glass wall of the control room. It queries Prometheus, Loki, and Tempo and draws them on one screen, linked by time range and trace ID. One dashboard, three pillars. Its own configuration here is minimal — add Prometheus (`http://prometheus:9090`), Loki (`http://loki:3100`), and Tempo (`http://tempo:3200`) as data sources.

### Alertmanager — the alarm clock with a snooze button

Prometheus decides *when* something is wrong; Alertmanager decides *who gets woken up and how often*. It dedupes identical alerts, groups related ones into a single notification, silences known issues during maintenance, and routes by severity — critical goes to PagerDuty, warnings to Slack. Without it, Prometheus would spam you once per evaluation cycle.

## Quickstart

```bash
docker compose up -d

# Grafana    → http://localhost:3000  (admin / admin)
# Prometheus → http://localhost:9090
# Alertmanager → http://localhost:9093
```

The stack runs on official images with their built-in defaults. The included [`prometheus.yml`](prometheus.yml) (scrape jobs + rule file) and [`alerts.yml`](alerts.yml) (starter rules) are wired for you — mount them in `docker-compose.yml` (see the comments there) or copy them into the running containers. Add your app as a scrape target in `prometheus.yml`, point it at Tempo via OTLP (`http://tempo:4318`), and ship logs to Loki (`http://loki:3100`).

## Sample Alert Rule

```yaml
# alerts.yml — page BEFORE users notice
groups:
  - name: service-health
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          /
          sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Error rate above 5% for 5 minutes"

      - alert: TargetDown
        expr: up == 0
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Prometheus target {{ $labels.job }} is down"
```

Rules of thumb: alert on **symptoms** (error rate, latency, saturation — the USE/RED methods), not causes. Every alert needs a runbook link; an alert nobody knows how to fix is just noise.

## PromQL Starter Queries

PromQL is Prometheus's query language — think of it as SQL, but for numbers over time. Paste these into the Prometheus UI (`:9090`) or a Grafana panel:

```promql
# Error rate over the last 5 minutes (as a ratio)
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))

# 95th-percentile latency — what the slowest 5% of users feel
histogram_quantile(0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# Is anything down right now?
up == 0

# Requests per second, per service
sum by (job) (rate(http_requests_total[5m]))

# The 10 noisiest metrics by series count (cardinality check)
topk(10, count by (__name__)({__name__=~".+"}))
```

## Metrics: RED and USE

- **RED** (for request-driven services): **R**ate, **E**rrors, **D**uration. If you track nothing else, track these three per service.
- **USE** (for resources): **U**tilization, **S**aturation, **E**rrors. For every CPU, disk, queue, and connection pool.

## Best Practices

1. **Instrument first, dashboard second.** A beautiful dashboard over uninstrumented services is a poster, not observability. Expose `/metrics`, structured logs, and OTLP traces before building panels.
2. **Alert on symptoms, not causes.** "Error rate > 5%" pages a human; "CPU > 80%" usually just pages someone to watch a graph. Prefer RED/USE signals.
3. **Keep label cardinality low.** Labels are the index — every unique combination is a new time series. Never put `user_id`, request IDs, or raw paths in a label; aggregate or drop them at scrape time with `relabel_configs`.
4. **Log JSON, not prose.** Plain-text logs are grep-able; JSON logs are queryable. Emit `{"level": "error", "service": "checkout", "trace_id": "..."}` and Loki can filter by field.
5. **Sample traces, keep all errors.** Head-based sampling at 1–5% keeps costs sane; tail-based sampling (or error-only retention) makes sure the interesting traces survive.
6. **Every alert gets a runbook link.** If the on-call engineer opens an alert and doesn't know the first step, the alert is noise. Link the fix, not just the symptom.
7. **Retention is a budget decision.** 15 days of metrics covers most incidents; longer retention belongs in remote storage (Thanos/Cortex/Mimir), not on the Prometheus disk.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `up == 0` for your app | App not exposing `/metrics`, wrong port, or firewall blocking the scrape | `curl <target>/metrics` from the Prometheus container; check `prometheus.yml` targets and the app's bind address |
| Grafana panel shows "No data" | Wrong data-source URL or time range | Inside Docker, use `http://prometheus:9090` (service name), not `localhost`; widen the time range |
| Prometheus OOMKilled / 40 GB RAM | Cardinality explosion — one metric with millions of series | Run the `topk` query above, find the offending label, drop it with `relabel_configs` or fix the client library |
| Alerts never fire | Rule file not loaded, or `for:` never completes | Check Prometheus UI → Status → Rules; confirm `rule_files` in `prometheus.yml` and that the expression actually matches series |
| Alertmanager silent | No receiver configured, or alerts routed to a muted route | Check Alertmanager UI (`:9093`) → Status; verify `alertmanager.yml` receivers and routing tree |
| Logs missing in Loki | Promtail not shipping, or labels mismatch | Check Promtail logs, confirm the `clients: url: http://loki:3100/loki/api/v1/push`, and query Loki by the exact labels |
| Traces stop at the gateway | Missing trace-context propagation | Ensure every service forwards the `traceparent` header; without it each hop starts a new, disconnected trace |

## Gotchas That Bite Everyone

- **Cardinality explosion** — a label with unbounded values (`user_id`, `request_path` with IDs) will OOM Prometheus. Aggregate or drop at scrape time with `relabel_configs`.
- **Alert fatigue** — 50 noisy alerts = 0 alerts anyone reads. Start with 3–5 symptom-based alerts, tune thresholds from real data.
- **Logs without structure** — plain-text logs are grep-able, JSON logs are queryable. Loki loves labels like `app`, `env`, `level` — keep them low-cardinality.
- **Traces without sampling** — storing 100% of traces at scale will bankrupt you. Sample aggressively (head-based 1–5%), keep 100% of errors.

## What's in This Repo

| File | What it is |
|---|---|
| `README.md` | This guide |
| `architecture.svg` | Stack architecture diagram |
| `docker-compose.yml` | Runnable stack: Prometheus, Grafana, Loki, Promtail, Tempo, Alertmanager |
| `prometheus.yml` | Scrape config: Prometheus self, node-exporter, app targets + rule file |
| `alerts.yml` | Starter alert rules: error rate, target down, high latency |
