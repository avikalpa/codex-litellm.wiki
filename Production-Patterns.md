# Production Deployment Patterns

This guide covers battle-tested deployment patterns for running codex-litellm in production environments, from small teams to enterprise-scale deployments.

## Deployment Architectures

### Single-Server Deployment

**Best for**: Small teams, development environments, proof-of-concepts

```yaml
# docker-compose.yml
version: '3.8'
services:
  codex-litellm:
    image: avikalpa/codex-litellm:latest
    ports:
      - "3000:3000"
    environment:
      - CODEX_HOME=/data/.codex
      - REDIS_HOST=redis
      - LITELLM_API_KEY=${LITELLM_API_KEY}
    volumes:
      - codex_data:/data/.codex
    depends_on:
      - redis

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  litellm-proxy:
    image: litellm/litellm:latest
    ports:
      - "4000:4000"
    environment:
      - REDIS_HOST=redis
    volumes:
      - ./config.yaml:/app/config.yaml
    depends_on:
      - redis

volumes:
  codex_data:
  redis_data:
```

### Multi-Region Deployment

**Best for**: Global applications, latency-sensitive workloads

```yaml
# kubernetes-base.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: codex-litellm
spec:
  replicas: 3
  selector:
    matchLabels:
      app: codex-litellm
  template:
    metadata:
      labels:
        app: codex-litellm
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - codex-litellm
              topologyKey: kubernetes.io/hostname
      containers:
      - name: codex-litellm
        image: avikalpa/codex-litellm:latest
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "2Gi"
            cpu: "1000m"
        env:
        - name: CODEX_HOME
          value: "/data/.codex"
        - name: REDIS_HOST
          valueFrom:
            configMapKeyRef:
              name: codex-config
              key: redis-host
        volumeMounts:
        - name: codex-storage
          mountPath: /data/.codex
---
apiVersion: v1
kind: Service
metadata:
  name: codex-litellm-service
spec:
  selector:
    app: codex-litellm
  ports:
  - port: 3000
    targetPort: 3000
  type: ClusterIP
```

### High Availability Setup

**Best for**: Production workloads requiring 99.9%+ uptime

```yaml
# ha-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: codex-litellm-ha
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2
      maxUnavailable: 1
  template:
    spec:
      containers:
      - name: codex-litellm
        image: avikalpa/codex-litellm:latest
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        env:
        - name: CLUSTER_MODE
          value: "ha"
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
```

## Configuration Management

### Environment-Based Configuration

```bash
# config/environments/production.toml
[general]
model_provider = "litellm"
context_length = 130000
api_base = "https://litellm.company.com"

[telemetry]
dir = "/var/log/codex-litellm"
max_total_bytes = 1073741824  # 1GB

[telemetry.logs.debug]
enabled = false  # Disable in production

[telemetry.logs.session]
file = "production-session.jsonl"

[litellm]
api_key = "${LITELLM_API_KEY}"
base_url = "https://gateway.vercel.ai"
timeout = 30
retry_attempts = 3

[caching]
tier_0_enabled = true
tier_1_ttl = 3600
tier_2_similarity_threshold = 0.90
```

### Configuration Templates

```bash
# templates/enterprise.toml
[general]
model_provider = "litellm"
context_length = 200000  # Enterprise-grade context

[enterprise]
sso_enabled = true
audit_logging = true
resource_quotas = true

[quotas]
daily_token_limit = 10000000
monthly_cost_limit = 5000
concurrent_requests = 100

[security]
api_key_rotation = true
session_timeout = 3600
rate_limiting = true
```

## Caching Infrastructure

### Redis Cluster Setup

```yaml
# redis-cluster.yaml
apiVersion: redis.io/v1beta2
kind: RedisCluster
metadata:
  name: codex-redis-cluster
spec:
  size: 6
  redisExporter:
    enabled: true
  storage:
    type: persistent-claim
    size: 100Gi
  securityContext:
    runAsUser: 999
    runAsGroup: 999
    fsGroup: 999
  resources:
    requests:
      memory: "2Gi"
      cpu: "1000m"
    limits:
      memory: "4Gi"
      cpu: "2000m"
```

### Cache Configuration Patterns

```yaml
# cache-configs/production.yaml
caching:
  tier_0:
    enabled: true
    hash_algorithm: "sha256"
    canonicalization: true
    key_prefix: "llm:t0:v1"

  tier_1:
    enabled: true
    backend: "redis"
    ttl: 7200  # 2 hours
    max_memory: "2gb"
    eviction_policy: "allkeys-lru"

  tier_2:
    enabled: true
    backend: "redis-semantic"
    embedding_model: "vercel/text-embedding-005"
    similarity_threshold: 0.90
    max_connections: 100
    index_name: "llm-semantic-index"

  tier_3:
    enabled: true
    provider_prompt_caching: true
    provider_kv_caching: true
```

## Monitoring & Observability

### Prometheus Metrics Setup

```yaml
# monitoring.yaml
apiVersion: v1
kind: ServiceMonitor
metadata:
  name: codex-litellm-metrics
spec:
  selector:
    matchLabels:
      app: codex-litellm
  endpoints:
  - port: metrics
    interval: 30s
    path: /metrics
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
    scrape_configs:
    - job_name: 'codex-litellm'
      static_configs:
      - targets: ['codex-litellm:3000']
      metrics_path: /metrics
      scrape_interval: 30s
```

### Grafana Dashboard

```json
{
  "dashboard": {
    "title": "Codex LiteLLM Production Dashboard",
    "panels": [
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(codex_requests_total[5m])",
            "legendFormat": "{{method}} {{endpoint}}"
          }
        ]
      },
      {
        "title": "Response Time",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(codex_request_duration_seconds_bucket[5m]))",
            "legendFormat": "95th percentile"
          }
        ]
      },
      {
        "title": "Cache Hit Rates",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(codex_cache_hits_total[5m]) / rate(codex_cache_requests_total[5m])",
            "legendFormat": "{{cache_tier}}"
          }
        ]
      },
      {
        "title": "Token Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(codex_tokens_consumed_total[5m])",
            "legendFormat": "Tokens/sec"
          }
        ]
      }
    ]
  }
}
```

## Security Best Practices

### Network Security

```yaml
# network-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: codex-litellm-netpol
spec:
  podSelector:
    matchLabels:
      app: codex-litellm
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 3000
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: redis
    ports:
    - protocol: TCP
      port: 6379
  - to: []
    ports:
    - protocol: TCP
      port: 443  # HTTPS to external APIs
```

### Secrets Management

```yaml
# secrets.yaml
apiVersion: v1
kind: Secret
metadata:
  name: codex-litellm-secrets
type: Opaque
data:
  LITELLM_API_KEY: <base64-encoded-key>
  REDIS_PASSWORD: <base64-encoded-password>
  VERCEL_AI_GATEWAY_KEY: <base64-encoded-key>
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: codex-aws-secrets
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: SecretStore
  target:
    name: codex-litellm-secrets
  data:
  - secretKey: LITELLM_API_KEY
    remoteRef:
      key: codex/litellm/api-key
```

## Performance Optimization

### Auto-scaling Configuration

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: codex-litellm-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: codex-litellm
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  - type: Pods
    pods:
      metric:
        name: codex_requests_per_second
      target:
        type: AverageValue
        averageValue: "100"
```

### Resource Optimization

```yaml
# resource-profiles.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: codex-resource-profiles
data:
  small-profile.yaml: |
    requests:
      memory: "256Mi"
      cpu: "100m"
    limits:
      memory: "1Gi"
      cpu: "500m"

  medium-profile.yaml: |
    requests:
      memory: "512Mi"
      cpu: "250m"
    limits:
      memory: "2Gi"
      cpu: "1000m"

  large-profile.yaml: |
    requests:
      memory: "1Gi"
      cpu: "500m"
    limits:
      memory: "4Gi"
      cpu: "2000m"
```

## Disaster Recovery

### Backup Strategy

```bash
#!/bin/bash
# backup-script.sh

# Backup codex configurations
kubectl get configmap codex-config -o yaml > backup/codex-config-$(date +%Y%m%d).yaml

# Backup Redis data
kubectl exec -it redis-cluster-0 -- redis-cli BGSAVE
kubectl cp redis-cluster-0:/data/dump.rdb backup/redis-dump-$(date +%Y%m%d).rdb

# Backup application logs
kubectl logs deployment/codex-litellm --since=24h > backup/codex-logs-$(date +%Y%m%d).log
```

### Recovery Procedures

```bash
#!/bin/bash
# recovery-script.sh

# Restore Redis data
kubectl cp backup/redis-dump-20231101.rdb redis-cluster-0:/data/dump.rdb
kubectl exec -it redis-cluster-0 -- redis-cli DEBUG RESTART

# Restore configuration
kubectl apply -f backup/codex-config-20231101.yaml

# Scale up deployment
kubectl scale deployment codex-litellm --replicas=5
```

## Deployment Checklist

### Pre-deployment
- [ ] Configuration reviewed and approved
- [ ] Security scan completed
- [ ] Performance benchmarks established
- [ ] Backup procedures tested
- [ ] Monitoring dashboards configured
- [ ] Alert thresholds set

### Post-deployment
- [ ] Health checks passing
- [ ] Metrics collection verified
- [ ] Cache performance monitored
- [ ] Error rates within acceptable limits
- [ ] Load testing completed
- [ ] Documentation updated

### Ongoing Maintenance
- [ ] Regular dependency updates
- [ ] Performance monitoring
- [ ] Security patching
- [ ] Backup verification
- [ ] Log rotation and archiving
- [ ] Cost optimization review

---

These patterns have been tested in production environments and provide a solid foundation for deploying codex-litellm at scale. Adjust configurations based on your specific requirements and constraints.