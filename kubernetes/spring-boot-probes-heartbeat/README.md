# Kubernetes probes and Elastic Heartbeat for Spring Boot 4

**Context:** Java 25, Spring Boot 4.x, Kubernetes, separate deployments for a Dataplane REST API and a Temporal Workflows worker. Elastic Heartbeat is hosted inside the same cluster.

## Decision

Use two native Spring Boot health groups on each application's main HTTP port. Kubelet checks pods directly and Heartbeat checks internal ClusterIP Services. No custom HTTP controllers, no additional management port, and no separate Heartbeat endpoint.

| Endpoint | Responsibility | Caller |
|---|---|---|
| `/actuator/health/liveness` | Internal application health and recovery | Kubelet startup/liveness |
| `/actuator/health/readiness` | Operational availability and required dependencies | Kubelet readiness / Heartbeat |
| `/actuator/health` | Internal diagnostic view | Operators |

```mermaid
flowchart TD
    K[Kubelet] -->|Pod IP: startup and liveness| L[Liveness group]
    K -->|Pod IP: readiness| R[Readiness group]
    H[Elastic Heartbeat] -->|ClusterIP Service DNS| R
    L --> LS[Spring Boot liveness state]
    R --> D[Dataplane: readiness state + DB]
    R --> W[Workflows: readiness state + DB + Temporal + worker lifecycle]
    H --> A[Elastic alerts]
```

Dependency failures after successful startup must not trigger liveness restarts. An unrecoverable local worker failure should exit the process or mark application liveness BROKEN. Normal startup/shutdown and transient connectivity failure must not mark liveness BROKEN.

## Configuration

Common Spring Boot settings:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health
  endpoint:
    health:
      show-details: never
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState,db
```

Workflows overrides:

```yaml
management:
  endpoint:
    health:
      group:
        readiness:
          include: readinessState,db,temporal,worker
```

The `db` indicator assumes an auto-configured JDBC DataSource. Workflows needs bounded custom Temporal connectivity and worker lifecycle indicators. Keep dependency checks below the readiness timeout and verify actual SDK/Actuator behaviour.

Use the same Kubernetes probes in both deployments (assuming a named container port `http`):

```yaml
startupProbe:
  httpGet:
    path: /actuator/health/liveness
    port: http
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 24
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: http
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: http
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 2
```

Tune these initial timings to measured startup and health latency. Keep Actuator internal; ensure the probes can reach the health paths without authentication redirects.

Heartbeat: configure one HTTP monitor for each Service (namespace-qualified DNS and actual Service port), every 30 seconds, timeout 10 seconds, expected HTTP 200. Alert after three consecutive failed checks. Separately alert when an expected monitor sends no data for approximately three minutes, while Elastic alerting remains operational.

## Failure behaviour

| Runtime condition | Restart | Unready | Service alert if sustained and no healthy replicas |
|---|---|---|---|
| HTTP process fails | Yes | Yes | Yes |
| DB failure | No | Yes | Yes |
| Temporal failure (Workflows) | No | Yes | Yes |
| Unrecoverable local worker failure | Yes | Yes when observed | Yes |
| Heartbeat silent | No | No | Missing-data alert |

## Trade-offs

- Dataplane readiness excludes Temporal to preserve unrelated API functionality; a Dataplane-only Temporal client failure is a monitoring blind spot.
- Readiness is an HTTP routing and deployment signal, not a way to control Temporal polling.
- Heartbeat sees service-level availability, not every replica or business operation.
- When there are no ready endpoints, a Service check may fail to connect instead of returning 503; either result is DOWN.
- Dependency failures during startup may prevent successful startup or lead to restarts even though dependency checks are absent from liveness.
- A total cluster outage cannot reliably be detected by monitoring hosted inside that same cluster.

## Implementation

Use the [Copilot implementation brief](kubernetes-probes-heartbeat-implementation.md) for detailed tasks, example Heartbeat YAML, security requirements and acceptance checks.

This architecture was reviewed in two independent rounds; it has not been tested against a deployed application.

## References

- [Spring Boot 4 Actuator](https://docs.spring.io/spring-boot/4.0/reference/actuator/endpoints.html)
- [Kubernetes probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Elastic Heartbeat](https://www.elastic.co/docs/reference/beats/heartbeat)
- [Temporal task queues](https://docs.temporal.io/task-queue)
