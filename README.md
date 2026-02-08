# CloudThinker Runbook Repository

Operational runbooks for CloudThinker's Incident Management.

## Structure

```
├── database/        # PostgreSQL, Redis incidents
├── kubernetes/      # K8s cluster and workload issues
├── application/     # API, workers, service-level issues
├── networking/      # DNS, TLS, connectivity
├── security/        # Credential leaks, suspicious activity
├── cloud-cost/      # Spend anomalies, optimization
└── templates/       # Runbook template for new contributions
```

## How to Use

1. **During an incident**: Search by alert name or symptom keyword
2. **Proactive review**: Browse by domain before on-call shifts
3. **AI-assisted**: CloudThinker's RCA agent can search and execute these runbooks automatically

## Runbook Index

| # | Runbook | Domain | Severity | Difficulty |
|---|---------|--------|----------|------------|
| 1 | [Pod CrashLoopBackOff](kubernetes/pod-crashloopbackoff.md) | Kubernetes | Medium | Easy |
| 2 | [SSL/TLS Certificate Expiry](networking/ssl-certificate-expiry.md) | Networking | High | Easy |
| 3 | [Idle Resource Cleanup](cloud-cost/idle-resource-cleanup.md) | Cloud Cost | Low | Easy |
| 4 | [HPA Max Replicas Reached](kubernetes/hpa-max-replicas-reached.md) | Kubernetes | Medium | Easy |
| 5 | [Redis Memory Pressure](database/redis-memory-pressure.md) | Database | High | Medium |
| 6 | [Celery Worker Queue Backlog](application/celery-worker-queue-backlog.md) | Application | High | Medium |
| 7 | [API P99 Latency SLA Breach](application/api-high-latency.md) | Application | Critical | Medium |
| 8 | [Unexpected Cloud Spend Spike](cloud-cost/unexpected-spend-spike.md) | Cloud Cost | Medium | Medium |
| 9 | [PVC Pending / Storage Full](kubernetes/pvc-pending-storage-full.md) | Kubernetes | High | Medium |
| 10 | [DNS Resolution Failure](networking/dns-resolution-failure.md) | Networking | Critical | Medium |
| 11 | [PostgreSQL High CPU Usage](database/postgres-high-cpu.md) | Database | High | Medium |
| 12 | [PostgreSQL Replication Lag](database/postgres-replication-lag.md) | Database | Critical | Hard |
| 13 | [PostgreSQL Connection Pool Exhaustion](database/postgres-connection-pool-exhaustion.md) | Database | Critical | Hard |
| 14 | [Kubernetes Node Not Ready](kubernetes/node-not-ready.md) | Kubernetes | Critical | Hard |
| 15 | [Application Memory Leak](application/memory-leak-diagnosis.md) | Application | High | Hard |
| 16 | [Credential / Secret Leak Response](security/credential-leak-response.md) | Security | Critical | Hard |
| 17 | [Suspicious API Activity](security/suspicious-api-activity.md) | Security | High | Hard |
| 18 | [Right-sizing Over-provisioned Instances](cloud-cost/right-sizing-instances.md) | Cloud Cost | Low | Hard |

## Alert Quick Reference

| Alert Name | Runbook |
|------------|---------|
| `RDSCPUUtilizationHigh` | [PostgreSQL High CPU Usage](database/postgres-high-cpu.md) |
| `RDSReplicationLagHigh` | [PostgreSQL Replication Lag](database/postgres-replication-lag.md) |
| `PgBouncerConnectionPoolExhausted` | [PostgreSQL Connection Pool Exhaustion](database/postgres-connection-pool-exhaustion.md) |
| `RedisMemoryUtilizationHigh` | [Redis Memory Pressure](database/redis-memory-pressure.md) |
| `PodCrashLoopBackOff` | [Pod CrashLoopBackOff](kubernetes/pod-crashloopbackoff.md) |
| `HPAMaxReplicasReached` | [HPA Max Replicas Reached](kubernetes/hpa-max-replicas-reached.md) |
| `PVCPendingOrStorageFull` | [PVC Pending / Storage Full](kubernetes/pvc-pending-storage-full.md) |
| `KubernetesNodeNotReady` | [Kubernetes Node Not Ready](kubernetes/node-not-ready.md) |
| `SSLCertificateExpiringSoon` | [SSL/TLS Certificate Expiry](networking/ssl-certificate-expiry.md) |
| `DNSResolutionFailure` | [DNS Resolution Failure](networking/dns-resolution-failure.md) |
| `APIP99LatencySLABreach` | [API P99 Latency SLA Breach](application/api-high-latency.md) |
| `CeleryQueueBacklog` | [Celery Worker Queue Backlog](application/celery-worker-queue-backlog.md) |
| `ApplicationMemoryLeakDetected` | [Application Memory Leak](application/memory-leak-diagnosis.md) |
| `CredentialLeakDetected` | [Credential / Secret Leak Response](security/credential-leak-response.md) |
| `SuspiciousAPIActivity` | [Suspicious API Activity](security/suspicious-api-activity.md) |
| `CloudSpendAnomaly` | [Unexpected Cloud Spend Spike](cloud-cost/unexpected-spend-spike.md) |

## Conventions

- All commands are **copy-pasteable** and use standard tools (`kubectl`, `psql`, `aws`, `redis-cli`)
- Variables are marked with `${VARIABLE_NAME}` — replace before running
- Dashboards link to Grafana at `https://grafana.internal.cloudthinker.io`
- Alerts reference Datadog monitors by name

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on writing and updating runbooks.
