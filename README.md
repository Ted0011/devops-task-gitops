# devops-task-gitops

Argo CD applications and environment values.

- App: https://github.com/Ted0011/devops-task-app
- Infrastructure: https://github.com/Ted0011/devops-task-infra

## Layout
- `root.yaml`: app of apps, applied once by hand
- `apps/`: staging, production, Prometheus and Grafana, Loki, Alloy
- `environments/`: per-environment values (the image tag is updated by CI)
- `monitoring/`: values for the monitoring charts, including the Alloy config

## Setup
Install the cluster and Argo CD first (infrastructure repository).

    export KUBECONFIG=~/.kube/devops-task.yaml
    kubectl create namespace monitoring
    read -rsp "Grafana password: " P && echo
    kubectl -n monitoring create secret generic grafana-admin \
      --from-literal=admin-user=admin --from-literal=admin-password="$P"
    unset P
    kubectl apply -f root.yaml

## Access

    curl -H "Host: staging.app.localhost" http://localhost/
    curl -H "Host: app.localhost" http://localhost/
    kubectl -n argocd port-forward svc/argocd-server 8081:443
    kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80

## Grafana queries

| Source | Query |
|---|---|
| Loki | `{namespace="staging"}` |
| Loki | `{job="app-file"}` |
| Prometheus | `http_requests_total` |
