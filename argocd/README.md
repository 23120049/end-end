# Argo CD applications

After Argo CD is installed in the `argocd` namespace, bootstrap the local
deployments once:

```bash
kubectl apply -f argocd/dev.yaml
kubectl apply -f argocd/staging.yaml
kubectl apply -f argocd/previews.yaml
```

The dev and staging Applications read their environment values from `Helm/`.
The separate [monitoring Application](monitoring.yaml) deploys the pinned
Prometheus chart, Alertmanager, node exporter, alert receiver, and dashboard
ConfigMap into `monitoring`. The [Grafana Application](grafana.yaml) deploys
Grafana with the Git-managed dashboard. See [the monitoring guide](../docs/MONITORING.md)
before applying them, especially if Prometheus was previously installed as a
Helm release in `argocd`.

The preview ApplicationSet creates one Application and namespace for every
`Helm/previews/pr-<number>.yaml` file. Removing that file deletes the preview
Application, its workloads, and its managed namespace. The ApplicationSet polls
Git every 30 seconds, so cleanup is asynchronous and may take a short time after
the cleanup workflow finishes.
