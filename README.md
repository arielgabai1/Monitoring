# Kubernetes Monitoring Stack

Helm values, ServiceMonitors, and a Grafana dashboard for deploying a Prometheus-based monitoring stack on Kubernetes. Covers infrastructure metrics, application observability, and Slack alerting.

![Grafana Golden Signals Dashboard](grafana_dashboard.png)

![Slack Alerts](slack_alert.png)

---

## Stack

| Component | Chart | Purpose |
|---|---|---|
| kube-prometheus-stack | `prometheus-community/kube-prometheus-stack` | Prometheus, Grafana, Alertmanager, kube-state-metrics |
| nginx Ingress Controller | `ingress-nginx/ingress-nginx` | Ingress with metrics enabled |
| OWASP Juice Shop | `securecodebox/juice-shop` | Sample target application |

---

## ServiceMonitors

Custom `ServiceMonitor` resources extend Prometheus scraping beyond the default cluster metrics:

**nginx Ingress Controller** (`ingress-servicemonitor.yaml`): scrapes the controller's `/metrics` endpoint on the `metrics` port, enabling request rate, latency, and error tracking per ingress rule.

**OWASP Juice Shop** (`juiceshop-servicemonitor.yaml`): scrapes the application's `/metrics` endpoint, used to demonstrate application-level observability.

---

## Grafana Dashboard

`grafana-dashboard.json` implements a Golden Signals dashboard covering:

- CPU usage by node
- Memory usage and disk space remaining
- Network I/O
- Requests per minute
- Active connections
- Error rates (4xx and 5xx)
- Response times (p50, p95, p99 latency)
- Target health (up/down counts)

Import via Grafana UI: Dashboards > Import > Upload JSON file.

---

## Alerting

Alerts are configured in Grafana and routed to Slack. The `slack_alert.png` screenshot shows firing and resolved alerts delivered to a Slack channel, including the alert name, labels, and current metric value.

---

## Repository Contents

| File | Purpose |
|---|---|
| `kube-prometheus-stack-values.yaml` | Prometheus retention, Grafana ingress, ServiceMonitor discovery |
| `ingress-values.yaml` | nginx Ingress Helm values with Prometheus metrics enabled |
| `ingress-servicemonitor.yaml` | ServiceMonitor for nginx Ingress Controller |
| `juiceshop-values.yaml` | Juice Shop Helm values with ingress |
| `juiceshop-servicemonitor.yaml` | ServiceMonitor for Juice Shop |
| `grafana-dashboard.json` | Golden Signals dashboard definition |

---

## Deploy

```bash
# 1. Deploy the monitoring stack
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f kube-prometheus-stack-values.yaml

# 2. Deploy nginx Ingress with metrics
helm install ingress-nginx ingress-nginx/ingress-nginx \
  -n ingress-nginx --create-namespace \
  -f ingress-values.yaml

# 3. Apply ServiceMonitors
kubectl apply -f ingress-servicemonitor.yaml
kubectl apply -f juiceshop-servicemonitor.yaml
```

Prometheus discovers all ServiceMonitors across namespaces due to `serviceMonitorNamespaceSelector: {}` in the values.
