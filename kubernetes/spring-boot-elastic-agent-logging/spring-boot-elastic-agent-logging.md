# Spring Boot 4 logging with Elastic Agent sidecars

Give Copilot this file alongside the application and Helm repositories. Dataplane and Workflows use Spring Boot 4's default Logback configuration to write rotating ECS JSON files while keeping stdout. A standalone Elastic Agent sidecar reads each pod's active log and archives through `filestream`.

| Module | Active log | Elasticsearch dataset |
| --- | --- | --- |
| Dataplane | `/var/log/ads/dataplane.ndjson` | `ads.dataplane` |
| Workflows | `/var/log/ads/workflows.ndjson` | `ads.workflows` |

Before enabling this, confirm both modules use Spring Boot 4's default logging configuration. If either has custom logging, flag it for review before applying the example. Confirm the full, pinned Elastic Agent image, a reachable HTTPS Elasticsearch endpoint trusted by the agent, and a Secret in the workload namespace. If a collector already ships the same stdout events to Elasticsearch, resolve the duplicate collection before rollout.

## Helm wiring

Add these defaults to `values.yaml` in both charts, typically `charts/ads/dataplane` and `charts/ads/workflows`. Enable collection through the chart's existing environment overrides.

```yaml
elasticAgent:
  enabled: false
  image: ""               # Approved, pinned full Elastic Agent image
  elasticsearchHost: ""   # HTTPS endpoint with a certificate trusted by the agent
  existingSecret: ""      # Existing Secret name, with an api-key key
```

The Secret's `api-key` entry contains the Beats-formatted `id:api_key` value. Provision it through the existing secret workflow. The writer needs the `monitor` cluster privilege and `auto_configure` and `create_doc` on its exact log streams. Confirm a data stream-enabled index template matches them.

The fragments below use Dataplane. Replace the `dataplane` literals with `workflows` for the worker chart. Merge them into the existing Deployment and retain its application settings.

Add under `spec.template.metadata` to restart pods when the ConfigMap changes. Merge into an existing annotations map if present.

```yaml
      {{- if .Values.elasticAgent.enabled }}
      annotations:
        checksum/elastic-agent-config: {{ include (print $.Template.BasePath "/elastic-agent-config.yaml") . | sha256sum }}
      {{- end }}
```

When enabled, set `spec.template.spec.securityContext.fsGroup: 1000` unless the pod already has a compatible volume group. The example uses Agent UID and GID 1000. Confirm the app can write the shared directory and the Agent can read its files. Insert the fragment after the app's last `env` entry and merge with existing mount and volume lists.

```yaml
            {{- if .Values.elasticAgent.enabled }}
            - name: LOGGING_FILE_NAME
              value: /var/log/ads/dataplane.ndjson
            - name: LOGGING_STRUCTURED_FORMAT_FILE
              value: ecs
            - name: LOGGING_STRUCTURED_ECS_SERVICE_NAME
              value: dataplane
            - name: LOGGING_LOGBACK_ROLLINGPOLICY_FILENAMEPATTERN
              value: '/var/log/ads/dataplane.%d{yyyy-MM-dd}.%i.ndjson'
            - name: LOGGING_LOGBACK_ROLLINGPOLICY_MAXFILESIZE
              value: 10MB
            - name: LOGGING_LOGBACK_ROLLINGPOLICY_TOTALSIZECAP
              value: 100MB
            - name: LOGGING_LOGBACK_ROLLINGPOLICY_MAXHISTORY
              value: "3"
            {{- end }}
          {{- if .Values.elasticAgent.enabled }}
          volumeMounts:
            - name: application-logs
              mountPath: /var/log/ads
        - name: elastic-agent
          image: {{ required "elasticAgent.image is required when the sidecar is enabled" .Values.elasticAgent.image | quote }}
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
                  name: {{ required "elasticAgent.existingSecret is required when the sidecar is enabled" .Values.elasticAgent.existingSecret | quote }}
                  key: api-key
          volumeMounts:
            - name: application-logs
              mountPath: /var/log/ads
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
      {{- end }}
```

Create `templates/elastic-agent-config.yaml` in each chart. Match the ConfigMap name, the Agent args, and the file mount above.

```yaml
{{- if .Values.elasticAgent.enabled }}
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
          - {{ required "elasticAgent.elasticsearchHost is required when the sidecar is enabled" .Values.elasticAgent.elasticsearchHost | quote }}
        api_key: "${env.ES_API_KEY}"
    inputs:
      - type: filestream
        id: dataplane-logs
        data_stream.namespace: {{ default "default" $global.env | replace "-" "_" | quote }}
        streams:
          - id: dataplane-ecs
            data_stream.dataset: ads.dataplane
            paths:
              - /var/log/ads/dataplane.ndjson
              - /var/log/ads/dataplane.*.ndjson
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
{{- end }}
```

The app writes uncompressed archives so the same input can read them after rotation. The example uses 10 MB segments, up to three days of archives subject to a 100 MB archive cap, and a 160 MiB log volume. The state volume keeps read offsets across Agent container restarts. Replacing the pod deletes both volumes and any logs still waiting to ship. Keep the stream IDs and fingerprint settings stable after rollout. Files are eligible for collection once they reach 64 bytes.

The stream is `logs-ads.dataplane-<namespace>` or `logs-ads.workflows-<namespace>`. The template takes the namespace from `global.env`, replaces hyphens with underscores and falls back to `default`. Use lowercase letters, digits and underscores in the resulting namespace.

## Validate

Use an override file like the one below for local rendering. Replace the illustrative values with approved environment values for rollout.

```yaml
global:
  env: env-test
elasticAgent:
  enabled: true
  image: registry.example.com/elastic-agent/elastic-agent:9.6.0
  elasticsearchHost: https://elasticsearch.example.com:9200
  existingSecret: logs-writer
```

Set `CHART`, `RELEASE`, `TEST_VALUES`, and the application image tag supplied by Argo CD, then run for each chart.

```sh
helm lint "$CHART" -f "$TEST_VALUES" --set-string image.tag="$APP_IMAGE_TAG"
helm template "$RELEASE" "$CHART" -f "$TEST_VALUES" --set-string image.tag="$APP_IMAGE_TAG" > rendered.yaml
```

1. Render with collection disabled and compare against the original chart. With collection enabled, verify one Agent per pod, matching log mount and input paths, the Agent's read-only log mount, and references to the intended ConfigMap and Secret. Image, endpoint and Secret name are required.
2. In a test deployment, emit a distinct log marker and an exception from each module. Confirm stdout is still available and the file has one physical JSON line per event. In Elasticsearch, check the intended stream, `service.name`, `log.level`, and the original `@timestamp`. Verify events from both sides of a rollover arrive.
3. For missing events, check `kubectl -n "$NS" logs "$POD" -c elastic-agent`, the shared file permissions and paths, and the Elasticsearch output. Report which checks ran and which still need a test environment.

## Sources

| Topic | Reference |
| --- | --- |
| Built-in ECS formatting and Logback properties | [Spring Boot 4.0 logging](https://docs.spring.io/spring-boot/4.0/reference/features/logging.html), [Spring Boot 4.1 logging](https://docs.spring.io/spring-boot/4.1/reference/features/logging.html) |
| Environment-variable property binding | [Spring Boot 4 externalized configuration](https://docs.spring.io/spring-boot/4.0/reference/features/external-config.html) |
| Container configuration and state | [Elastic Agent in a container](https://www.elastic.co/docs/reference/fleet/elastic-agent-container) |
| Standalone manifest and config arguments | [Standalone Elastic Agent on Kubernetes](https://www.elastic.co/docs/reference/fleet/running-on-kubernetes-standalone) |
| Agent inputs and environment provider | [Standalone inputs](https://www.elastic.co/docs/reference/fleet/elastic-agent-input-configuration), [Environment provider](https://www.elastic.co/docs/reference/fleet/env-provider) |
| File identity, rotation and JSON parsing | [Filebeat 8.19 filestream](https://www.elastic.co/guide/en/beats/filebeat/8.19/filebeat-input-filestream.html) and [current filestream](https://www.elastic.co/docs/reference/beats/filebeat/filebeat-input-filestream) |
| Elasticsearch writer privileges | [Standalone Agent access](https://www.elastic.co/docs/reference/fleet/grant-access-to-elasticsearch) |
| Data stream names | [ECS data stream fields](https://www.elastic.co/docs/reference/ecs/ecs-data_stream) |
| Shared pod storage | [Kubernetes volumes](https://kubernetes.io/docs/reference/storage/volume-types/#emptydir) |
