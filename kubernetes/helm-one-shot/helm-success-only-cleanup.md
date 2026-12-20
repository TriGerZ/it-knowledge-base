# Remove a Helm release after a one-shot Job succeeds

Use a dedicated chart for the initialization Job. Replace `my-init` with an unused release name, `./chart` with your chart path, and `my-namespace` with your namespace. Use the same release name and namespace in both commands.

```sh
helm install my-init ./chart --namespace my-namespace --wait --wait-for-jobs --timeout 15m &&
  helm uninstall my-init --namespace my-namespace
```

The wait flags make Helm wait up to 15 minutes for the Job to complete. The shell runs `helm uninstall` only if `helm install` succeeds.

- **Success** — Helm removes the release and its managed resources, including the Job.
- **Failure or timeout** — the shell skips uninstall so you can investigate. If the Job succeeds after the timeout, cleanup must be run manually.
