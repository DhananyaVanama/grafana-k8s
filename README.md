```md
# 📊 Grafana + Prometheus + Slack Alerting on Kubernetes

This project demonstrates a monitoring and alerting setup on Kubernetes using Grafana, Prometheus, and Slack notifications.

---

# 🧠 Architecture

```

Kubernetes Cluster
↓
Prometheus (metrics collection)
↓
Grafana (visualization + alerting)
↓
Slack (notifications)

```

---

# 📦 Files in this repository

```

deployment.yaml                  # Grafana deployment
service.yaml                     # Grafana service (NodePort)
grafana-datasource-config.yaml   # Prometheus datasource config
grafana-alerting.yaml            # Slack alerting configuration
README.md                        # Project documentation

````

---

# ⚙️ Prerequisites

- Kubernetes cluster running
- Prometheus installed in `monitoring` namespace
- Grafana deployed in `monitoring` namespace
- Slack workspace with incoming webhook

---

# 🚀 Deployment Steps

## 1. Apply Kubernetes manifests

```bash
kubectl apply -f grafana-datasource-config.yaml
kubectl apply -f grafana-alerting.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
````

---

## 2. Access Grafana UI

```
http://<EC2-PUBLIC-IP>:32000
```

Login:

```
Username: admin
Password: admin
```

---

# 🔐 Slack Integration Setup

Create a Kubernetes secret:

```bash
kubectl create secret generic grafana-slack \
  --from-literal=url='YOUR_SLACK_WEBHOOK_URL' \
  -n monitoring
```

---

# 🔔 Alert Flow

```
Prometheus → Grafana Alert Rule → Notification Policy → Slack Webhook → Slack Channel
```

---

# 🧪 Test Alert

Run:

```bash
kubectl scale deploy monitoring-kube-prometheus-operator \
  -n monitoring --replicas=0
```

Check Slack for alert messages.

---

# 📊 Example Alert Rule

* Metric: `up`
* Condition: `IS BELOW 1`

---

# 🔐 Security Note

* Do not commit Slack webhook URLs to Git
* Always use Kubernetes Secrets for sensitive data

---

# 🚀 Future Improvements

* CPU / memory alerts
* Pod crash alerts
* Alertmanager integration
* Multi-channel Slack routing

```
```
