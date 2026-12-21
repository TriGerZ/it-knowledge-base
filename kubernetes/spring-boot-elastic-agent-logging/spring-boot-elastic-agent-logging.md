# Spring Boot 4 logging with Elastic Agent sidecars

This implementation guide targets Spring Boot 4.x and covers file logging for Dataplane and Workflows, collection by Elastic Agent sidecars, and validation before rollout. To use it with Copilot, provide this entire file alongside the target application and Helm repositories. The configuration examples and checks are included for offline use.

## Implementation contract

Each application replica writes one ECS JSON event per line to a local file and keeps its console appender. A standalone Elastic Agent container in the same pod tails the active file and its renamed archives using the Filebeat `filestream` input. One `emptyDir` holds the application logs. A second holds the agent's read offsets across container restarts within the same pod. Pod replacement deletes both volumes, including any logs the agent has yet to send.

| Module | Active log | Elasticsearch dataset |
| --- | --- | --- |
| Dataplane | `/var/log/ads/dataplane.ndjson` | `ads.dataplane` |
| Workflows | `/var/log/ads/workflows.ndjson` | `ads.workflows` |

The data stream name is `logs-<dataset>-<namespace>`. The example takes the namespace from `global.env`, falling back to `default`. Check that the selected values satisfy the Elastic data stream naming rules. Use lowercase letters, digits and underscores for an explicit namespace, and avoid hyphens in the namespace itself. For chart environment names such as `env-dev`, normalize the namespace to `env_dev`.

## Inspect the target first

1. Locate both Java modules and their actual Deployment templates. Start with `charts/ads/dataplane` and `charts/ads/workflows` when present. Confirm the Spring Boot 4 minor and patch release, logging backend and any custom logging configuration. Check inherited Maven parent or Gradle plugin/dependency management if the module omits a version.
2. Use the settings below with Spring Boot 4 and its default Logback appenders. If the project has custom Logback, use the appender example below. For another logging backend, inspect its existing ECS support and configuration locally. If an encoder or configuration cannot be verified locally, report the compatibility gap before enabling JSON ingestion.
3. Confirm the approved Elastic Agent image and version, an Elasticsearch HTTPS endpoint reachable from the pod, its trusted CA, and the name of a Secret in the workload namespace. This recipe uses standalone Agent with an Elasticsearch API key and a full Agent image that contains the Beats component. If the deployment mandates Fleet, use the same paths and JSON parser in the existing Fleet Custom Logs (Filestream) policy and adapt enrollment and state to that policy.
4. Check whether a cluster collector already ingests these applications' console logs into Elasticsearch. Choose a single ingestion path for the same events, and preserve stdout for Kubernetes diagnostics. Confirm the pod security policy permits the volume group and agent UID. Verify the app can write the directory and the agent can read created files with the actual container identities.

### Custom Logback on Spring Boot 4

For a custom `logback-spring.xml`, add this appender and an `<appender-ref ref="ADS_FILE"/>` on the intended logger alongside its existing console appender. Put both additions under the project's established deployment profile or logging switch, and enable that switch only in environments that supply the file logging settings. Avoid attaching the same appender to both a child logger and its ancestor with additivity enabled.

```xml
<appender name="ADS_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>${LOG_FILE}</file>
    <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
        <fileNamePattern>${LOGBACK_ROLLINGPOLICY_FILE_NAME_PATTERN}</fileNamePattern>
        <maxFileSize>${LOGBACK_ROLLINGPOLICY_MAX_FILE_SIZE}</maxFileSize>
        <totalSizeCap>${LOGBACK_ROLLINGPOLICY_TOTAL_SIZE_CAP}</totalSizeCap>
        <maxHistory>${LOGBACK_ROLLINGPOLICY_MAX_HISTORY}</maxHistory>
    </rollingPolicy>
    <encoder class="org.springframework.boot.logging.logback.StructuredLogEncoder">
        <format>${FILE_LOG_STRUCTURED_FORMAT}</format>
        <charset>${FILE_LOG_CHARSET}</charset>
    </encoder>
</appender>
```

Spring Boot maps the deployment environment variables below to the logging properties and exposes the corresponding JVM system properties used by this XML. For example, `LOGGING_LOGBACK_ROLLINGPOLICY_MAXFILESIZE` binds to `logging.logback.rollingpolicy.max-file-size`, which Boot exposes as `LOGBACK_ROLLINGPOLICY_MAX_FILE_SIZE`. Reuse an existing compatible rolling appender where possible and check the effective configuration of the deployed app.

## Helm wiring

Merge these settings into each chart's `values.yaml`. Keep the feature opt-in so existing installations render as before. Use the chart's normal per-environment values mechanism to enable it.

```yaml
elasticAgent:
  enabled: false
  image: ""               # Approved, pinned full Elastic Agent image
  elasticsearchHost: ""   # HTTPS endpoint with a certificate trusted by the agent
  existingSecret: ""      # Existing Secret name, with an api-key key
```

The Secret's `api-key` value uses Elasticsearch's `id:api_key` form for the Agent output. Provision it through the existing secret-management workflow. For the standalone writer, use the cluster privilege `monitor` and the index privileges `auto_configure` and `create_doc` on the exact intended stream names. Verify that a data stream-enabled index template matches those names and that no higher-priority template changes routing or mappings. For a private CA, mount the existing CA Secret or ConfigMap read-only into the Agent and add `ssl.certificate_authorities: ["/path/to/ca.crt"]` under `outputs.default`. Preserve TLS verification.

The following fragments use Dataplane. For Workflows, replace every `dataplane` literal in the fragments with `workflows`. The ConfigMap name incorporates `.Release.Name` and the module name so both modules can share one umbrella release and multiple releases can coexist in a namespace. If the chart already has a release-scoped fullname helper, use it consistently in the ConfigMap and its volume reference, keeping the resulting name valid. Merge into each template at the indicated indentation relative to a standard Deployment. Preserve existing labels, app environment variables, ports, services, Temporal settings, probes, and resources.

Add under `spec.template.metadata` to restart pods when the ConfigMap changes. Merge into an existing annotations map if present.

```yaml
      {{- if .Values.elasticAgent.enabled }}
      annotations:
        checksum/elastic-agent-config: {{ include (print $.Template.BasePath "/elastic-agent-config.yaml") . | sha256sum }}
      {{- end }}
```

Merge `fsGroup: 1000` into `spec.template.spec.securityContext` when enabled, or use the existing compatible volume group. The example uses UID and GID 1000 for the Agent. Use the UID/GID supported by the chosen image and cluster. Add the following after the last application `env` entry. If the application already has a `volumeMounts` list, merge the log mount into that list.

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

The rolling pattern keeps archives uncompressed and readable by the same input. The example rotates at about 10 MB per segment, keeps up to three days of archives subject to a 100 MB archive cap, and uses a 160 MiB log volume limit as a starting point. Size the buffer and the sidecar's resource requests for measured log volume and the expected Elasticsearch outage window. Rotation deletes the oldest archives once limits are reached, even if they contain unread events. The fingerprint identity follows files across renames. The example waits until a file is at least 64 bytes long. The explicit fingerprint settings are documented in Filebeat 8.19 and current 9.x. Check support in the selected Agent image before rollout, and retain the same stream IDs and fingerprint settings once files are being collected.

## Verify the change offline

Use the existing chart path and release name. An example `$TEST_VALUES` file for enabled local rendering is shown below. Use the actual image, endpoint and Secret name for a runtime test. For a disabled render, set `elasticAgent.enabled` to `false`.

```yaml
global:
  env: env-test
elasticAgent:
  enabled: true
  image: registry.example.com/elastic-agent/elastic-agent:9.6.0
  elasticsearchHost: https://elasticsearch.example.com:9200
  existingSecret: logs-writer
```

Run the equivalent of the commands below for each chart. Set the application image tag via the same value Argo CD uses. Replace the illustrative values with local inputs.

```sh
helm lint "$CHART" -f "$TEST_VALUES" --set-string image.tag="$APP_IMAGE_TAG"
helm template "$RELEASE" "$CHART" -f "$TEST_VALUES" --set-string image.tag="$APP_IMAGE_TAG" > rendered.yaml
```

- Render the disabled case and compare it with the original chart render. Confirm it has the original Deployment and no Agent additions. Render the enabled case. Confirm it has exactly one sidecar per pod, an application volume mounted writable by the app and read-only by the Agent, a separate state volume, the right ConfigMap checksum and mount, and a Secret reference. Each enabled chart should fail to render if its image, endpoint, or Secret name is omitted.
- Compare `LOGGING_FILE_NAME` and the rollover pattern against the Agent's two path entries. Confirm the ConfigMap contains the literal `${env.ES_API_KEY}` and the intended module dataset. Confirm the application logger has both console and file appenders and that file records contain `@timestamp`, `message`, `service.name` and `log.level`, represented as nested objects or dotted keys. An exception event should still occupy one physical line.
- Use only locally available build tools, dependencies and container images. Where a local runtime can start the app, emit an application log and an exception and parse the physical records as JSON lines. If that runtime is unavailable, state that only the templates were checked.

## Verify ingestion in the approved test environment

1. Enable the sidecar in one test environment through the repository's values overrides. Confirm both containers are running and inspect the sidecar's stdout with `kubectl -n "$NS" logs "$POD" -c elastic-agent`. Check the application stdout with `kubectl -n "$NS" logs "$POD" -c "$MODULE"`. Use the workload's existing access and rollout process.
2. Emit a distinct marker from each module, including a test exception. Query the two expected data streams in Elasticsearch or Kibana. For a clean run, expect one copy per emitted marker, under the intended dataset and `service.name`, with the original application timestamp and a single exception record. Filebeat delivers at least once, so an output retry can replay an event.
3. Use a smaller rollover size in a test-only override or generate enough test logs to trigger rotation. Check that events written on both sides of the rollover arrive. Restart the Agent container within the same test pod using the approved test procedure and confirm collection resumes from its stored cursor. Verify that sufficient events are retained during a short output interruption and that the Agent resumes delivery after recovery.
4. If logs are missing, check file creation and permissions, the active and archive globs, parser errors, the fingerprint threshold, the Agent's output status, CA trust and API-key privileges. If supervisor stdout omits collector errors, inspect the Filebeat subprocess logs in the Agent state directory using the selected version's layout. If events are duplicated, check overlapping collectors, duplicate paths or inputs, and whether the Agent state volume was reset. Mark live ingestion as pending if the test environment is unavailable.

Return the changed files, assumed versions, how to enable the feature, and the observed results of template, app and ingestion checks. Report missing prerequisites and compatibility gaps explicitly.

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
