# Spring Boot 4 on Kubernetes — probes and Elastic Heartbeat

## How to use this file

Copy this entire Markdown file into the work LLM alongside the target application code. No knowledge base checkout or internet connection is required. The links at the end are optional sources.

## Task for the coding agent

Implement the health checks below in the existing application repository. Apply KISS, DRY and YAGNI. Inspect the existing code, build files, Helm charts, security configuration, and monitoring configuration before changing anything. Reuse existing conventions and avoid unrelated refactoring. Do not invent service names, namespaces, ports, credentials, SDK versions or environment-specific values.

### Offline preparation

Use local files, installed tools, cached dependencies and supplied documentation. Do not fetch public resources. Before editing, locate the following in the application workspace.

| Find | What to establish |
|---|---|
| Build files, lockfiles and cached libraries | Resolved Spring Boot and Temporal SDK versions, available APIs and test commands |
| Application profiles and security rules | Effective HTTP port, Actuator paths, health contributors and access rules |
| Worker registration and lifecycle code | Which workers must start, how shutdown is signalled and which client they share |
| Helm values, templates and Services | Namespaces, selectors, container port names, Service ports and overrides |
| Heartbeat configuration and alert definitions | Monitor IDs, target cluster, available rule types and notification policy |

If something is missing, complete the independent work and request the smallest relevant sanitized excerpt. Do not guess missing values or request secrets.

### Context

- Java 25, Spring Boot 4.x, Kubernetes.
- `dataplane`: HTTP REST API; uses a database and triggers some Temporal workflows.
- `workflows`: Temporal worker; no public REST API; Tomcat serves Actuator. Both database and Temporal are essential to worker operation.
- Modules are deployed separately. Elastic Heartbeat runs in the same Kubernetes cluster and alerts through Elastic (9.0–9.3, self-managed).
- Application logs are already collected separately. Do not change logging, add APM, Prometheus, or a new observability stack.

## 1. Required behaviour

Kubelet checks each pod directly. Heartbeat checks the Service address that clients use inside the cluster. Both reuse the same readiness endpoint. This keeps the routing decision and the service check consistent while allowing a healthy replica to serve traffic during a rollout.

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

### Endpoint contract

| Check | Dataplane | Workflows | Consumer |
|---|---|---|---|
| Startup | Spring Boot liveness state | Spring Boot liveness state | Kubelet |
| Liveness | Spring Boot liveness state | Spring Boot liveness state, including unrecoverable local worker failure | Kubelet |
| Readiness | Spring readiness state + DB | Spring readiness state + DB + Temporal connectivity + worker lifecycle | Kubelet, Heartbeat |

Use the native endpoints on the main HTTP port:

- `/actuator/health/liveness`: startup and liveness.
- `/actuator/health/readiness`: readiness and Heartbeat.
- `/actuator/health`: internal diagnosis; not a probe.

Do not create custom HTTP controllers, additional management ports, or alias paths unless an existing architecture requires them. Never put external dependency connectivity in liveness.

Dataplane must remain ready when only Temporal is down, because its database-only endpoints remain usable. Temporal-dependent API calls must fail correctly using existing error handling; this is not a request to change API behaviour. Heartbeat monitors service availability, not every API feature.

## 2. Spring Boot configuration

Ensure `spring-boot-starter-actuator` is available in both modules, using existing dependency management. Use existing common config if appropriate; do not introduce a new common module just for YAML.

Common configuration:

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

Workflows overrides only the readiness group:

```yaml
management:
  endpoint:
    health:
      group:
        readiness:
          include: readinessState,db,temporal,worker
```

Preserve explicitly required existing Actuator endpoint exposures rather than blindly overwriting them. Verify that merged properties contain the intended groups in every deployment profile. Verify the actual database contributor ID; `db` assumes the standard JDBC DataSource indicator. Do not duplicate its health logic.

Use the Spring Boot 4.x health API appropriate to the installed version (the health package differs from older Spring Boot versions). Expose only status externally; diagnostic details must not expose internal data. Ensure the health paths return HTTP responses directly without authentication redirects; make only those necessary paths reachable from kubelet and Heartbeat, and do not expose Actuator through the public Ingress. Follow existing network and security policies.

### Workflows custom health indicators

In Spring Boot 4, import `Health` and `HealthIndicator` from `org.springframework.boot.health.contributor`. Register the beans with explicit names `temporal` and `worker` matching the readiness configuration. Each implements `Health health()` and returns `Health.up().build()` or `Health.down().build()`. Confirm both IDs appear in the effective group with a context test. Keep exception text out of the response.

Implement two small `HealthIndicator` beans using existing injected Temporal SDK components:

- **temporal**: check the real application's Temporal service connection with a bounded RPC deadline. Use the SDK's supported health operation or suitable lightweight authenticated RPC with the same connection/credentials as the worker. Return UP when successful, DOWN on a failure or timeout. Do not create a new client per invocation, run a workflow, or swallow failures.
- **worker**: verify that the intended worker factory/workers were started and are not shut down or suspended if that state is used. Return DOWN until startup completes, and when expected workers are not operating. Verify SDK semantics: `isStarted()` is lifecycle evidence, not proof of active polling or successful task execution.

Use UP/DOWN rather than UNKNOWN for custom checks so failure maps to HTTP 503. Treat the underlying checks as bounded, not merely the HTTP request. Target combined DB + Temporal readiness computation under 5 seconds (e.g. a budget of about 2 seconds per dependency plus overhead); check connection acquisition, validation/query and RPC deadlines. Choose settings compatible with the existing JDBC pool/driver and SDK. Avoid changing global business-operation timeouts solely to satisfy probes if that would break workload behaviour. If existing budgets cannot be safely reconciled, flag it and adjust the readiness probe timeout after agreement.

An unexpected terminal **local** worker failure that the application cannot recover from must cause an existing lifecycle failure handler to exit nonzero or publish `LivenessState.BROKEN` through Spring's `AvailabilityChangeEvent`. Do not mark liveness broken for transient DB/Temporal connectivity failures, startup in progress or intentional graceful shutdown. Do not add a periodic worker watchdog unless there is evidence that an unrecoverable failure otherwise goes unnoticed; report any unsupported detection limitation. Keep liveness fast and independent of remote I/O.

Readiness does not pause Temporal task polling. Do not implement poll suspension or new scheduling behaviour as part of this task.

## 3. Kubernetes deployment / Helm

Apply the same probe configuration to the main container in each module; leave sidecars alone. Reuse the chart's existing port name and shared defaults (the example assumes `http` is a named container port). Use a shared template or values only if it fits the chart's existing structure.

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

These are initial tunable values; startup has an approximately 120-second failure budget. Set suitable values using measured startup and health latency. When startup probe is configured, kubelet waits for it to pass before enabling regular probes. Readiness removes the pod from regular Service routing; liveness restarts the unhealthy container after sustained failures. Dependency outages should not cause probe-induced restarts once the application has started. A dependency outage during initialization can still cause startup to fail or exceed its budget.

Keep normal ClusterIP Services for both modules (create an internal health-only Service for workflows if none exists). Service selectors must match the corresponding pods and target the main HTTP port; do not enable `publishNotReadyAddresses` just for monitoring. Heartbeat should use these Services rather than direct pod IPs.

## 4. Elastic Heartbeat

Add one monitor per module to the existing Heartbeat configuration. Use actual namespace-qualified Service DNS and service port when required. Values below are examples; substitute existing deployment names, namespaces, and ports. No Ingress is required for these checks.

```yaml
heartbeat.monitors:
  - type: http
    id: dataplane
    name: Dataplane
    max_redirects: 0
    hosts:
      - http://dataplane.example-namespace.svc:8080/actuator/health/readiness
    schedule: '@every 30s'
    timeout: 10s
    check.response.status: [200]
  - type: http
    id: workflows
    name: Workflows
    max_redirects: 0
    hosts:
      - http://workflows.example-namespace.svc:8080/actuator/health/readiness
    schedule: '@every 30s'
    timeout: 10s
    check.response.status: [200]
```

Use environment/cluster-specific identifiers or the existing monitor grouping conventions so results and alerts cannot be confused. Keep redirects disabled. If configured responses may be intercepted by an HTTP 200 login/error page, verify JSON status is UP too and correct the routing/security issue. Prefer explicit 200 + JSON UP validation when supported by the deployed version. Never add credentials to Git.

Configure existing Elastic alerting so that:
- Three consecutive failed checks for the same monitor trigger an availability alert.
- No results (UP or DOWN) for approximately three minutes trigger a separate missing-data alert for each expected monitor ID. If creating an Elasticsearch query/count rule, filter each expected ID explicitly so a missing group is not silently omitted.
- Alerts recover when the monitor again reports successful results, with recovery notifications following existing policy.
- Heartbeat never restarts pods.

If Elastic configuration is maintained in another repo or manually, provide the exact changes needed and say what could not be applied. Do not claim that a rule has been deployed unless verified.

Service-level monitoring may stay UP if at least one healthy replica is available. If all pods are unready, Heartbeat may get a connection failure rather than HTTP 503; both must be DOWN. In-cluster monitoring cannot reliably report a total cluster outage when the monitoring infrastructure is affected. Dataplane-specific Temporal failures are not visible through this readiness monitor. Do not add per-pod, external, or synthetic business monitoring unless separately requested.

## 5. Acceptance checks

Validate locally and in a safe non-production environment when available; do not deliberately break production dependencies.

| Scenario | Expected |
|---|---|
| Normal startup | Startup passes; both health groups are UP; pod ready; Heartbeat UP. |
| Main process/HTTP server fails | Sustained liveness failure causes restart; unavailable service produces a monitor failure. |
| Database is unavailable after startup | Liveness stays UP; readiness DOWN/503 for both modules; no probe-induced restart; monitor DOWN if no ready replicas. |
| Temporal is unavailable after startup | Dataplane readiness remains UP when DB is healthy; workflows readiness DOWN/503; no liveness restart for connectivity loss. |
| Worker permanently fails locally | Report unready where possible and recover via nonzero exit or broken liveness; do not confuse deliberate shutdown with a fault. |
| Dependency recovers | Readiness restores automatically if the application and worker can operate again. |
| Deployment rollout | Pods become ready only when the relevant conditions are satisfied; healthy replicas keep service available. |
| Heartbeat stops publishing | Separate missing-data alert fires if Elasticsearch and alerting remain available. |
| Health endpoint access | Probe and monitor requests work without redirects; public Ingress does not expose Actuator. |

Use existing repository tests and build commands. Add targeted tests for custom health indicators, including success, connectivity failure, timeout, and worker lifecycle states. Render Helm using each applicable values file, verify paths/ports and inspect configuration merges. Check startup runtime behaviour, bounded check durations, and HTTP 200/503 mappings when feasible. Report what cannot be exercised.

### Offline verification examples

Run only commands that match the project. Check that the wrapper distribution is already installed or cached before using a wrapper. Offline mode applies to the build after the wrapper starts. Use the existing test profile and local fixtures.

```sh
# Choose the applicable build system from the application root.
./mvnw -o test
./gradlew --offline test

# Set CHART and VALUES to local paths. Repeat for each deployment profile.
helm template probe-review "${CHART:?set chart path}" -f "${VALUES:?set values path}"
```

If chart dependencies are missing, request the packaged chart or local dependencies. Inspect rendered YAML locally and omit secrets from the report. Compare the Service target port with the named container port and the monitor URL with the Service port.

With a local instance running, set BASE_URL to its main HTTP address. Repeat for both modules. Do not follow redirects.

```sh
for group in liveness readiness; do
  curl --silent --show-error --max-time 6 --write-out '\nHTTP %{http_code} in %{time_total}s\n' \
    "${BASE_URL:?set local application URL}/actuator/health/$group"
done
```

Expect HTTP 200 and a top-level `"status":"UP"` when healthy. In a test with a simulated DB outage after startup, expect liveness 200 and readiness 503 with `"status":"DOWN"`. A timeout, redirect or login page fails the check. Local responses alone cannot validate Service routing or alert delivery.

## 6. Deliverables and constraints

Make only changes required by this brief. Reuse already existing health indicators, configs and templates if they satisfy the contract. Do not introduce business-code changes, new infrastructure stacks, extra endpoints, or speculative abstractions. Do not deploy to production or push unless explicitly requested.

At the end, report:
1. Files changed and brief rationale.
2. Final endpoint/indicator matrix and effective Helm/Heartbeat settings.
3. Build, test and rendered-chart results; note any skipped or failing checks.
4. Environment-specific values still requiring confirmation, and limitations.

## Optional official references

- [Spring Boot 4 Actuator endpoints and Kubernetes probes](https://docs.spring.io/spring-boot/4.0/reference/actuator/endpoints.html)
- [Spring Boot application availability](https://docs.spring.io/spring-boot/4.0/reference/features/spring-application.html)
- [Kubernetes probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Temporal task queues](https://docs.temporal.io/task-queue)
- [Elastic Heartbeat HTTP monitors](https://www.elastic.co/docs/reference/beats/heartbeat/monitor-http-options)
- [Elastic query alerting](https://www.elastic.co/docs/explore-analyze/alerting/alerts/rule-type-es-query)

The design received two prior review rounds. The merged instructions and examples still require validation against the actual application and cluster.
