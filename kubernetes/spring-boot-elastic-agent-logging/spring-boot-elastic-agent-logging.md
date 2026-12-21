# Spring Boot 4 logging with Elastic Agent sidecars

Give Copilot this file alongside the application and Helm repositories. Dataplane and Workflows use Spring Boot 4's default Logback configuration to write rotating ECS JSON files while keeping stdout. A standalone Elastic Agent sidecar reads each pod's active log and archives through `filestream`.

| Module | Active log | Elasticsearch dataset |
| --- | --- | --- |
| Dataplane | `/var/log/application/dataplane.ndjson` | `dataplane` |
| Workflows | `/var/log/application/workflows.ndjson` | `workflows` |

Before enabling this, confirm both modules use Spring Boot 4's default logging configuration. If either has custom logging, flag it for review before applying the example. Confirm the full, pinned Elastic Agent image, a reachable HTTPS Elasticsearch endpoint trusted by the agent, and a Secret in the workload namespace. If a collector already ships the same stdout events to Elasticsearch, resolve the duplicate collection before rollout.

## Application configuration

Use this common configuration in both modules. If it is packaged as a separate shared classpath resource, name it `common-logging.yaml` and import it explicitly from each module's `application.yaml`. Keep the module name in each application's own configuration.

```yaml
logging:
  structured:
    format:
      file: ecs
    ecs:
      service:
        environment: "${APP_ENV:local}"
  logback:
    rollingpolicy:
      file-name-pattern: '${logging.file.name:application.log}.%d{yyyy-MM-dd}.%i'
      max-file-size: 10MB
      max-history: 3
      total-size-cap: 100MB
---
spring:
  config:
    activate:
      on-cloud-platform: kubernetes
logging:
  file:
    name: "/var/log/application/${spring.application.name}.ndjson"
```

Leave `logging.file.name` and `logging.file.path` unset in the base configuration. Local runs stay console-only. To inspect JSON or test rotation locally, set `LOGGING_FILE_NAME=./build/logs/dataplane.ndjson` for one run. In Kubernetes, Spring Boot detects the platform and enables the file. **Every Kubernetes deployment of either module must mount `/var/log/application` and run the sidecar**, including dev and preview environments. The archive uses the active filename as its prefix, for example `dataplane.ndjson.2026-12-21.0`.

### Standard ECS fields for Spring Boot logs

For Dataplane and Workflows, set a stable `service.name` and a deployment-specific `service.environment`. Include `service.version` when the running build version is available. These fields let you filter by service, environment, and release without parsing the message.

| ECS field | Meaning | Where it comes from |
| --- | --- | --- |
| `@timestamp` | Time the application logged the event | Spring Boot ECS formatter |
| `message` | Rendered log message | Application logger |
| `log.level`, `log.logger` | Severity and Java logger name | Spring Boot ECS formatter |
| `process.pid`, `process.thread.name` | JVM process ID and thread that logged the event | Spring Boot ECS formatter |
| `ecs.version` | Version of the ECS schema used by the formatter | Spring Boot ECS formatter |
| `service.name` | Stable application name, such as `dataplane` or `workflows` | Defaults to `spring.application.name`. Override with `logging.structured.ecs.service.name` if needed. |
| `service.environment` | Environment the service runs in, such as `dev` or `prod` | Set `logging.structured.ecs.service.environment` from the deployment environment. |
| `service.version` | Version of the running application build | Defaults to `spring.application.version` if set. Use the actual build version. |
| `service.node.name` | Identifier for one running service instance | Optional. Set `logging.structured.ecs.service.node-name` from the pod name if you need to filter by instance and that metadata is missing from collected logs. |

Fields such as `error.stack_trace`, `trace.id`, and `span.id` depend on the event. An exception stack trace comes from a logged throwable. Trace and span IDs come from active tracing context. If your tracing integration emits MDC keys such as `traceId` and `spanId`, check whether your ingestion pipeline already maps them to `trace.id` and `span.id` before relying on those ECS fields in queries.

Set the name to `workflows` in Workflows and `dataplane` in Dataplane so the filenames match the reader paths below. If an existing application name must stay for other integrations, keep it and update that module's reader paths to match. The existing `APP_ENV` deployment value supplies `service.environment`. The common example uses `local` when it is unset.

```yaml
spring:
  application:
    name: workflows
  config:
    import: "classpath:common-logging.yaml"
```

Example NDJSON line with optional build version populated, showing a subset of the fields:

```json
{"@timestamp":"2026-12-21T07:30:00Z","service":{"name":"workflows","environment":"dev","version":"1.2.3"},"log":{"level":"INFO","logger":"com.example.workflows.Worker"},"message":"Worker started"}
```

Use `logging.structured.json.add` only for team-specific constants with no suitable ECS field. Keep credentials and personal data out of log fields. To validate, check two unrelated log lines for the same service name and environment, then confirm both fields are searchable in Elasticsearch.

## Helm wiring

Add these settings to both charts. Supply the actual values through the existing environment overrides before rolling out the shared configuration.

```yaml
elasticAgent:
  image: ""               # Approved, pinned full Elastic Agent image
  elasticsearchHost: ""   # HTTPS endpoint with a certificate trusted by the agent
  existingSecret: ""      # Existing Secret name, with an api-key key
```

The Secret's `api-key` entry contains the Beats-formatted `id:api_key` value. Provision it through the existing secret workflow. The writer needs the `monitor` cluster privilege and `auto_configure` and `create_doc` on its exact log streams. Confirm a data stream-enabled index template matches them.

The fragments below use Dataplane. Replace the `dataplane` literals with `workflows` for the worker chart. Remove any previous `LOGGING_FILE_NAME`, ECS, and rolling policy environment overrides when adopting the common YAML, since environment variables take precedence. Update the app image, volume mounts, and reader paths together.

Add under `spec.template.metadata` to restart pods when the ConfigMap changes. Merge into an existing annotations map if present.

```yaml
      annotations:
        checksum/elastic-agent-config: {{ include (print $.Template.BasePath "/elastic-agent-config.yaml") . | sha256sum }}
```

Set `spec.template.spec.securityContext.fsGroup: 1000` unless the pod already has a compatible volume group. The example uses Agent UID and GID 1000. Confirm the app can write the shared directory and the Agent can read its files. Insert the fragment after the app's last `env` entry and merge with existing mount and volume lists.

```yaml
          volumeMounts:
            - name: application-logs
              mountPath: /var/log/application
        - name: elastic-agent
          image: {{ required "elasticAgent.image is required" .Values.elasticAgent.image | quote }}
          args: ["-c", "/etc/elastic-agent/agent.yml", "-e"]
          securityContext:
            runAsNonRoot: true
            runAsUser: 1000
            runAsGroup: 1000
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          env:
            - name: FLEET_ENROLL
              value: "0"
            - name: STATE_PATH
              value: /usr/share/elastic-agent/state
            - name: ES_API_KEY
              valueFrom:
                secretKeyRef:
                  name: {{ required "elasticAgent.existingSecret is required" .Values.elasticAgent.existingSecret | quote }}
                  key: api-key
          volumeMounts:
            - name: application-logs
              mountPath: /var/log/application
              readOnly: true
            - name: elastic-agent-config
              mountPath: /etc/elastic-agent/agent.yml
              subPath: agent.yml
              readOnly: true
            - name: elastic-agent-state
              mountPath: /usr/share/elastic-agent/state
      volumes:
        - name: application-logs
          emptyDir:
            sizeLimit: 160Mi
        - name: elastic-agent-config
          configMap:
            name: {{ printf "%s-dataplane-elastic-agent" .Release.Name | quote }}
        - name: elastic-agent-state
          emptyDir: {}
```

Create `templates/elastic-agent-config.yaml` in each chart. Match the ConfigMap name, the Agent args, and the file mount above.

```yaml
{{- $global := .Values.global | default dict }}
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ printf "%s-dataplane-elastic-agent" .Release.Name | quote }}
data:
  agent.yml: |
    agent.monitoring.enabled: false
    providers.kubernetes.enabled: false
    outputs:
      default:
        type: elasticsearch
        hosts:
          - {{ required "elasticAgent.elasticsearchHost is required" .Values.elasticAgent.elasticsearchHost | quote }}
        api_key: "${env.ES_API_KEY}"
    inputs:
      - type: filestream
        id: dataplane-logs
        data_stream.namespace: {{ default "default" $global.env | replace "-" "_" | quote }}
        streams:
          - id: dataplane-ecs
            data_stream.dataset: dataplane
            paths:
              - /var/log/application/dataplane.ndjson
              - /var/log/application/dataplane.ndjson.*
            file_identity.fingerprint: ~
            prospector.scanner.fingerprint:
              enabled: true
              length: 64
            parsers:
              - ndjson:
                  target: ""
                  overwrite_keys: true
                  expand_keys: true
                  add_error_key: true
```

The app writes uncompressed archives so the same input can read them after rotation. The example uses 10 MB segments, up to three days of archives subject to a 100 MB archive cap, and a 160 MiB log volume. The state volume keeps read offsets across Agent container restarts. Replacing the pod deletes both volumes and any logs still waiting to ship. Keep the stream IDs and fingerprint settings stable after rollout. Files are eligible for collection once they reach 64 bytes.

The stream is `logs-dataplane-<namespace>` or `logs-workflows-<namespace>`. The template takes the namespace from `global.env`, replaces hyphens with underscores and falls back to `default`. Use lowercase letters, digits and underscores in the resulting namespace.

## Validate

Use an override file like the one below for local rendering. Replace the illustrative values with approved environment values for rollout.

```yaml
global:
  env: env-test
elasticAgent:
  image: registry.example.com/elastic-agent/elastic-agent:9.6.0
  elasticsearchHost: https://elasticsearch.example.com:9200
  existingSecret: logs-writer
```

Set `CHART`, `RELEASE`, `TEST_VALUES`, and the application image tag supplied by Argo CD, then run for each chart.

```sh
helm lint "$CHART" -f "$TEST_VALUES" --set-string image.tag="$APP_IMAGE_TAG"
helm template "$RELEASE" "$CHART" -f "$TEST_VALUES" --set-string image.tag="$APP_IMAGE_TAG" > rendered.yaml
```

1. Render both charts and verify one Agent per pod, matching log mount and input paths, the Agent's read-only log mount, and references to the intended ConfigMap and Secret. Image, endpoint and Secret name are required. Run the app locally once without a file override and check that it writes only to the console.
2. In a test deployment, emit a distinct log marker and an exception from each module. Confirm stdout is still available and the file has one physical JSON line per event. In Elasticsearch, check the intended stream, `service.name`, `log.level`, and the original `@timestamp`. Verify events from both sides of a rollover arrive.
3. For missing events, check `kubectl -n "$NS" logs "$POD" -c elastic-agent`, the shared file permissions and paths, and the Elasticsearch output. Report which checks ran and which still need a test environment.

## Sources

| Topic | Reference |
| --- | --- |
| Built-in ECS formatting and Logback properties | [Spring Boot 4.0 logging](https://docs.spring.io/spring-boot/4.0/reference/features/logging.html), [Spring Boot 4.1 logging](https://docs.spring.io/spring-boot/4.1/reference/features/logging.html) |
| Kubernetes config activation | [Spring Boot config activation](https://docs.spring.io/spring-boot/4.0/reference/features/external-config.html#features.external-config.files.activation-properties), [Kubernetes detection](https://docs.spring.io/spring-boot/4.0/api/java/org/springframework/boot/cloud/CloudPlatform.html) |
| Environment-variable property binding | [Spring Boot 4 externalized configuration](https://docs.spring.io/spring-boot/4.0/reference/features/external-config.html) |
| Container configuration and state | [Elastic Agent in a container](https://www.elastic.co/docs/reference/fleet/elastic-agent-container) |
| Standalone manifest and config arguments | [Standalone Elastic Agent on Kubernetes](https://www.elastic.co/docs/reference/fleet/running-on-kubernetes-standalone) |
| Agent inputs and environment provider | [Standalone inputs](https://www.elastic.co/docs/reference/fleet/elastic-agent-input-configuration), [Environment provider](https://www.elastic.co/docs/reference/fleet/env-provider) |
| File identity, rotation and JSON parsing | [Filebeat 8.19 filestream](https://www.elastic.co/guide/en/beats/filebeat/8.19/filebeat-input-filestream.html) and [current filestream](https://www.elastic.co/docs/reference/beats/filebeat/filebeat-input-filestream) |
| Elasticsearch writer privileges | [Standalone Agent access](https://www.elastic.co/docs/reference/fleet/grant-access-to-elasticsearch) |
| Standard fields for application logs | [ECS service](https://www.elastic.co/docs/reference/ecs/ecs-service), [log](https://www.elastic.co/docs/reference/ecs/ecs-log), [process](https://www.elastic.co/docs/reference/ecs/ecs-process), [error](https://www.elastic.co/docs/reference/ecs/ecs-error), [tracing](https://www.elastic.co/docs/reference/ecs/ecs-tracing) |
| Spring Boot log correlation | [Micrometer Tracing in Spring Boot 4](https://docs.spring.io/spring-boot/4.0/reference/actuator/tracing.html#actuator.micrometer-tracing.logging-correlation-ids) |
| Data stream names | [ECS data stream fields](https://www.elastic.co/docs/reference/ecs/ecs-data_stream) |
| Shared pod storage | [Kubernetes volumes](https://kubernetes.io/docs/reference/storage/volume-types/#emptydir) |
