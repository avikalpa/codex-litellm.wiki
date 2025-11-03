# Monitoring & Observability Guide

Comprehensive guide for monitoring codex-litellm deployments, covering metrics collection, alerting, performance analysis, and troubleshooting.

## Metrics Overview

### Core Application Metrics

#### Request Metrics
- `codex_requests_total{method, endpoint, status}` - Total request count
- `codex_request_duration_seconds{quantile}` - Request latency distribution
- `codex_request_size_bytes` - Incoming request payload size
- `codex_response_size_bytes` - Outgoing response size

#### LiteLLM Integration Metrics
- `codex_litellm_requests_total{provider, model, status}` - LiteLLM API calls
- `codex_litellm_latency_seconds{provider, model}` - Provider response times
- `codex_litellm_tokens_total{provider, model, type}` - Token usage (prompt/completion)
- `codex_litellm_cost_usd{provider, model}` - Estimated costs per request

#### Caching Metrics
- `codex_cache_requests_total{tier}` - Cache requests per tier
- `codex_cache_hits_total{tier}` - Cache hits per tier
- `codex_cache_misses_total{tier}` - Cache misses per tier
- `codex_cache_hit_ratio{tier}` - Hit rate per tier (calculated)
- `codex_cache_lookup_duration_seconds{tier}` - Cache lookup latency

#### Session Metrics
- `codex_sessions_active` - Currently active sessions
- `codex_sessions_total` - Total sessions created
- `codex_session_duration_seconds` - Session length distribution
- `codex_session_tokens_total{session_id}` - Tokens per session

#### Error Metrics
- `codex_errors_total{type, component}` - Error counts by category
- `codex_panic_total` - Application panics
- `codex_retries_total{operation}` - Retry attempts
- `codex_timeouts_total{operation}` - Operation timeouts

### System Metrics
- CPU usage (process and system)
- Memory usage (RSS, heap, allocations)
- File descriptors usage
- Network I/O (bytes, packets)
- Disk I/O (reads, writes)

## Metric Collection Setup

### Prometheus Configuration

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "codex_rules.yml"

scrape_configs:
  - job_name: 'codex-litellm'
    static_configs:
      - targets: ['codex-litellm:3000']
    metrics_path: /metrics
    scrape_interval: 30s
    scrape_timeout: 10s

  - job_name: 'redis'
    static_configs:
      - targets: ['redis:6379']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

### Application Metrics Export

```rust
// metrics.rs
use prometheus::{Counter, Histogram, Gauge, Registry, TextEncoder, Encoder};

pub struct CodexMetrics {
    // Request metrics
    pub requests_total: Counter,
    pub request_duration: Histogram,

    // LiteLLM metrics
    pub litellm_requests: Counter,
    pub litellm_latency: Histogram,
    pub litellm_tokens: Counter,

    // Cache metrics
    pub cache_requests: Counter,
    pub cache_hits: Counter,

    // Session metrics
    pub active_sessions: Gauge,
    pub session_duration: Histogram,
}

impl CodexMetrics {
    pub fn new() -> Self {
        Self {
            requests_total: Counter::new(
                "codex_requests_total",
                "Total number of requests"
            ).unwrap(),
            request_duration: Histogram::with_opts(
                prometheus::HistogramOpts::new(
                    "codex_request_duration_seconds",
                    "Request duration in seconds"
                ).buckets(vec![0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0])
            ).unwrap(),
            // ... initialize other metrics
        }
    }

    pub fn register(&self, registry: &Registry) {
        registry.register(Box::new(self.requests_total.clone())).unwrap();
        registry.register(Box::new(self.request_duration.clone())).unwrap();
        // ... register other metrics
    }
}
```

## Alerting Rules

### Critical Alerts

```yaml
# codex_rules.yml
groups:
- name: codex_critical
  rules:
  - alert: HighErrorRate
    expr: rate(codex_requests_total{status=~"5.."}[5m]) / rate(codex_requests_total[5m]) > 0.1
    for: 2m
    labels:
      severity: critical
    annotations:
      summary: "High error rate detected"
      description: "Error rate is {{ $value | humanizePercentage }} over the last 5 minutes"

  - alert: HighResponseTime
    expr: histogram_quantile(0.95, rate(codex_request_duration_seconds_bucket[5m])) > 10
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "High response time detected"
      description: "95th percentile response time is {{ $value }}s"

  - alert: LiteLLMAPIFailure
    expr: rate(codex_litellm_requests_total{status="error"}[5m]) > 0
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "LiteLLM API failures detected"
      description: "LiteLLM API error rate: {{ $value }} requests/sec"

  - alert: CacheHitRateLow
    expr: (codex_cache_hits_total / codex_cache_requests_total) < 0.5
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "Low cache hit rate"
      description: "Cache hit rate is {{ $value | humanizePercentage }}"
```

### Warning Alerts

```yaml
- name: codex_warnings
  rules:
  - alert: HighMemoryUsage
    expr: process_resident_memory_bytes / 1024 / 1024 > 1024  # > 1GB
    for: 15m
    labels:
      severity: warning
    annotations:
      summary: "High memory usage"
      description: "Memory usage is {{ $value }}MB"

  - alert: HighCPUUsage
    expr: rate(process_cpu_seconds_total[5m]) * 100 > 80
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage"
      description: "CPU usage is {{ $value }}%"

  - alert: TokenUsageSpike
    expr: rate(codex_litellm_tokens_total[5m]) > 1000
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Unusual token usage spike"
      description: "Token consumption rate: {{ $value }} tokens/sec"
```

## Dashboard Templates

### Grafana Dashboard Configuration

```json
{
  "dashboard": {
    "title": "Codex LiteLLM - Production Overview",
    "tags": ["codex", "litellm", "production"],
    "timezone": "browser",
    "panels": [
      {
        "id": 1,
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "sum(rate(codex_requests_total[5m])) by (method)",
            "legendFormat": "{{method}}"
          }
        ],
        "yAxes": [
          {
            "label": "Requests/sec",
            "min": 0
          }
        ]
      },
      {
        "id": 2,
        "title": "Response Time Distribution",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.50, rate(codex_request_duration_seconds_bucket[5m]))",
            "legendFormat": "50th percentile"
          },
          {
            "expr": "histogram_quantile(0.95, rate(codex_request_duration_seconds_bucket[5m]))",
            "legendFormat": "95th percentile"
          },
          {
            "expr": "histogram_quantile(0.99, rate(codex_request_duration_seconds_bucket[5m]))",
            "legendFormat": "99th percentile"
          }
        ]
      },
      {
        "id": 3,
        "title": "Cache Performance",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(codex_cache_hits_total[5m]) / rate(codex_cache_requests_total[5m])",
            "legendFormat": "Hit Rate - {{cache_tier}}"
          }
        ],
        "yAxes": [
          {
            "label": "Hit Rate",
            "min": 0,
            "max": 1,
            "format": "percentunit"
          }
        ]
      },
      {
        "id": 4,
        "title": "LiteLLM Provider Performance",
        "type": "table",
        "targets": [
          {
            "expr": "rate(codex_litellm_requests_total[5m])",
            "legendFormat": "{{provider}}/{{model}}",
            "format": "table"
          }
        ],
        "transformations": [
          {
            "id": "organize",
            "options": {
              "excludeByName": {},
              "indexByName": {},
              "renameByName": {
                "provider": "Provider",
                "model": "Model",
                "Value": "Requests/sec"
              }
            }
          }
        ]
      },
      {
        "id": 5,
        "title": "Token Consumption",
        "type": "graph",
        "targets": [
          {
            "expr": "sum(rate(codex_litellm_tokens_total[5m])) by (type)",
            "legendFormat": "{{type}} tokens"
          }
        ]
      },
      {
        "id": 6,
        "title": "Error Rate",
        "type": "singlestat",
        "targets": [
          {
            "expr": "rate(codex_requests_total{status=~\"5..\"}[5m]) / rate(codex_requests_total[5m])",
            "legendFormat": "Error Rate"
          }
        ],
        "valueMaps": [
          {
            "value": "null",
            "text": "N/A"
          }
        ],
        "thresholds": "0.01,0.05,0.1"
      }
    ],
    "time": {
      "from": "now-1h",
      "to": "now"
    },
    "refresh": "30s"
  }
}
```

## Log Analysis

### Structured Logging Format

```json
{
  "timestamp": "2025-01-15T10:30:45.123Z",
  "level": "INFO",
  "component": "litellm_client",
  "session_id": "019a44bc-39c3-7159-bb96-ecb9c5a1de11",
  "request_id": "req_123456789",
  "correlation_id": "corr_987654321",
  "event": "api_request",
  "data": {
    "provider": "vercel",
    "model": "vercel/gpt-5",
    "tokens": {
      "prompt": 150,
      "completion": 300,
      "total": 450
    },
    "latency_ms": 2340,
    "cache_hit": false,
    "cost_usd": 0.0234
  }
}
```

### LogQL Queries for Loki

```logql
# Error rate analysis
sum(rate({job="codex-litellm", level="error"}[5m])) by (component)

# Token consumption by model
sum by (model) (rate({event="api_request"} | json | unwrap tokens [5m]))

# Cache performance analysis
sum by (cache_tier) (rate({event="cache_lookup"} | json | unwrap cache_hit [5m])) /
sum by (cache_tier) (rate({event="cache_lookup"}[5m]))

# Slow request identification
rate({event="api_request"} | json | latency_ms > 5000 [5m])
```

## Performance Analysis

### Request Flow Analysis

```mermaid
graph TD
    A[Client Request] --> B[Rate Limiting]
    B --> C[Authentication]
    C --> D[Request Canonicalization]
    D --> E{Cache Lookup}
    E -->|Hit| F[Return Cached Response]
    E -->|Miss| G[LiteLLM API Call]
    G --> H[Response Processing]
    H --> I[Cache Storage]
    I --> F
    F --> J[Response to Client]

    K[Metrics Collection] --> L[Prometheus]
    M[Log Generation] --> N[Loki]

    A --> K
    G --> K
    H --> M
```

### Performance Bottleneck Identification

1. **CPU Analysis**
   ```bash
   # Profile CPU usage
   perf record -p $(pgrep codex-litellm) -g
   perf report

   # Rust-specific profiling
   cargo install flamegraph
   cargo flamegraph --bin codex
   ```

2. **Memory Analysis**
   ```bash
   # Memory profiling
   valgrind --tool=massif ./codex-litellm
   ms_print massif.out.*

   # Heap profiling
   heaptrack ./codex-litellm
   ```

3. **Network Analysis**
   ```bash
   # Network latency analysis
   tcptrace -i eth0 port 4000

   # Connection analysis
   ss -tuln | grep :4000
   netstat -an | grep ESTABLISHED | grep :4000
   ```

## Troubleshooting Guide

### Common Issues and Solutions

#### High Response Times

**Symptoms**: 95th percentile latency > 5s

**Diagnostic Steps**:
1. Check provider-specific latency:
   ```promql
   histogram_quantile(0.95, rate(codex_litellm_latency_seconds_bucket[5m])) by (provider)
   ```

2. Analyze cache hit rates:
   ```promql
   codex_cache_hits_total / codex_cache_requests_total
   ```

3. Check network latency to providers:
   ```bash
   ping -c 10 gateway.vercel.ai
   ping -c 10 api.openai.com
   ```

**Solutions**:
- Optimize cache configuration
- Implement request queuing
- Consider provider-side optimizations

#### Memory Leaks

**Symptoms**: Memory usage continuously increasing

**Diagnostic Steps**:
1. Monitor memory trends:
   ```promql
   rate(process_resident_memory_bytes[5m])
   ```

2. Analyze heap allocations:
   ```bash
   gdb -p $(pgrep codex-litellm)
   (gdb) call malloc_stats()
   ```

3. Check for session memory leaks:
   ```promql
   codex_sessions_active * avg_session_memory_estimate
   ```

**Solutions**:
- Implement session cleanup
- Optimize data structures
- Add memory limits and backpressure

#### Cache Performance Issues

**Symptoms**: Low hit rates (< 50%)

**Diagnostic Steps**:
1. Analyze cache key distribution:
   ```promql
   topk(10, rate(codex_cache_requests_total[5m])) by (cache_key_hash)
   ```

2. Check similarity thresholds:
   ```logql
   {event="semantic_cache"} | json | similarity_score < 0.8
   ```

**Solutions**:
- Adjust similarity thresholds
- Implement better canonicalization
- Increase cache TTL settings

### Debug Mode Configuration

```toml
# debug-config.toml
[general]
debug_mode = true
log_level = "debug"

[telemetry.logs.debug]
enabled = true
max_file_size = "100MB"
max_files = 10

[performance]
profiling_enabled = true
flamegraph_output = "/tmp/flamegraph.svg"
memory_profile_output = "/tmp/memory-profile.prof"
```

## Automated Monitoring Setup

### Kubernetes Monitoring Stack

```yaml
# monitoring-stack.yaml
apiVersion: helm.cattle.io/v1
kind: HelmChart
metadata:
  name: monitoring-stack
  namespace: monitoring
spec:
  chart: prometheus-operator
  repo: https://prometheus-community.github.io/helm-charts
  version: "45.0.0"
  valuesContent: |-
    prometheus:
      enabled: true
      retention: 15d
      storageSpec:
        volumeClaimTemplate:
          spec:
            storageClassName: fast-ssd
            resources:
              requests:
                storage: 100Gi

    grafana:
      enabled: true
      persistence:
        enabled: true
        size: 10Gi
      dashboardProviders:
        dashboardproviders.yaml:
          apiVersion: 1
          providers:
          - name: 'codex-dashboards'
            orgId: 1
            folder: 'Codex LiteLLM'
            type: file
            disableDeletion: false
            editable: true
            options:
              path: /var/lib/grafana/dashboards/codex
```

### Alert Notification Setup

```yaml
# alertmanager-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: alertmanager-config
data:
  alertmanager.yml: |
    global:
      smtp_smarthost: 'smtp.company.com:587'
      smtp_from: 'alerts@company.com'

    route:
      group_by: ['alertname']
      group_wait: 10s
      group_interval: 10s
      repeat_interval: 1h
      receiver: 'web.hook'

    receivers:
    - name: 'web.hook'
      email_configs:
      - to: 'oncall@company.com'
        subject: '[Codex Alert] {{ .GroupLabels.alertname }}'
        body: |
          {{ range .Alerts }}
          Alert: {{ .Annotations.summary }}
          Description: {{ .Annotations.description }}
          {{ end }}

      slack_configs:
      - api_url: 'https://hooks.slack.com/services/...'
        channel: '#codex-alerts'
        title: 'Codex LiteLLM Alert'
        text: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'
```

---

This monitoring setup provides comprehensive visibility into codex-litellm performance, reliability, and cost optimization. Adjust thresholds and alerting rules based on your specific SLA requirements and operational constraints.