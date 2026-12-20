# Uninstall a one-shot Helm release only after success

Run a regular Kubernetes Job in a dedicated temporary release. Keep databases, shared Secrets and other persistent resources outside it. Create the four files below in the same working directory, preserving the indicated paths. Run the wrapper from CI with Bash, uuidgen, Helm 4 and access to an existing namespace.

```bash
bash run-init.sh default
```

The sample prints a message and exits successfully. For real work, provide a values file such as `production.yaml` and run `bash run-init.sh my-namespace production.yaml`.

```yaml
image: registry.example.com/team/bootstrap:1.0.0
command: ["/app/bootstrap", "--apply"]
```

## Cleanup decision

The wrapper generates a unique release name and uses [helm install](https://helm.sh/docs/helm/helm_install/) with `--wait --wait-for-jobs --timeout 15m`. The Job has a 10-minute deadline and no retries.

- **Success** — [helm uninstall](https://helm.sh/docs/helm/helm_uninstall/) removes the Job, Pods and release history. Export logs centrally if needed. If uninstall fails, the script returns an error.
- **Failure or timeout** — the script returns the install error and skips uninstall. The chart omits Job TTL and automatic rollback so failed resources remain available for investigation. Early installation errors may leave no resources.
- **Runner interruption or late success** — the wrapper cannot observe completion after it stops. For guaranteed follow-up, use an independent controller that checks for a Job condition with type Complete and status True before uninstalling the corresponding release.

## Investigate a retained run

Copy the printed release and namespace into the shell variables below. The Job and release share a name.

```bash
release=init-REPLACE_WITH_PRINTED_ID
namespace=default
helm status "$release" -n "$namespace"
kubectl describe job "$release" -n "$namespace"
kubectl logs "job/$release" -n "$namespace"
```

After confirming successful completion, retry any missed cleanup with `helm uninstall "$release" -n "$namespace" --cascade foreground --wait`. Check for ongoing work before rerunning. Each invocation creates a new release, so make initialization idempotent.

## Implementation

Helm 4 has no install flag that uninstalls a successful release. The runner must call uninstall after install returns zero. This removes the installed release and its history. The source chart remains available. A hook deletion policy only cleans up hook resources. Avoid rollback on failure and finished Job TTL when retaining failures.

Check the local Helm version and command help before adapting the flags. Confirm the Kubernetes context, namespace, and runner permissions for managing releases and Jobs and watching workloads. Replace the sample image with an approved image available to your cluster. The initializer must exit zero only after completing its work. This example disables service account token mounting because the container does not use the Kubernetes API.

### `init/Chart.yaml`

```yaml
apiVersion: v2
name: init
version: 0.1.0
type: application
```

### `init/values.yaml`

```yaml
image: busybox:1.37
command: ["sh", "-c", "echo 'Initialization example completed'"]
```

### `init/templates/job.yaml`

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ .Release.Name }}
spec:
  backoffLimit: 0
  activeDeadlineSeconds: 600
  template:
    spec:
      restartPolicy: Never
      automountServiceAccountToken: false
      containers:
        - name: initialize
          image: {{ .Values.image | quote }}
          command: {{ .Values.command | toJson }}
```

### `run-init.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
namespace=${1:?Usage: run-init.sh NAMESPACE [VALUES_FILE]}
chart="$(cd "$(dirname "$0")" && pwd)/init"
id=$(uuidgen | tr '[:upper:]' '[:lower:]')
release="init-$id"
echo "Namespace=$namespace release=$release"
if helm install "$release" "$chart" --namespace "$namespace" \
    --wait --wait-for-jobs --timeout 15m --values "${2:-$chart/values.yaml}"; then
  helm uninstall "$release" --namespace "$namespace" --cascade foreground --wait --timeout 5m
else
  status=$?
  echo "Success unconfirmed. Skipping uninstall for $release in $namespace." >&2
  exit "$status"
fi
```

## Acceptance checks

Run these checks in a disposable namespace with an available image that provides sh. Use the printed release name for each run. Allow the CI runner more than 20 minutes for installation and deletion.

1. Run `helm lint ./init` and `helm template test ./init`. Expect one regular Job without a TTL or hook annotations.
2. Run `bash run-init.sh default` in a test cluster with a disposable default namespace, or substitute your test namespace. Expect exit zero. Both `helm status "$release" -n "$namespace"` and `kubectl get job "$release" -n "$namespace"` should report the resource missing.
3. Save the following override as `failure.yaml` and run `bash run-init.sh "$namespace" failure.yaml`. Expect a nonzero result, a retained release and a failed Job. Inspect the logs using the commands above.

```yaml
command: ["sh", "-c", "echo intentional failure >&2; exit 1"]
```

Local checks used Helm 4.3.0 for linting and rendering and a simulated Helm command for success, failure, timeout and uninstall errors. Live cluster behavior remains unverified.
