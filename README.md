# Module 16 -  Monitoring with Prometheus

This repository contains a demo project created as part of my **DevOps studies** in the [TechWorld with Nana – DevOps Bootcamp](https://www.techworld-with-nana.com/devops-bootcamp).

**Demo Project:** Configure Monitoring for a Third-Party Application

**Technologies used:** Prometheus, Kubernetes, Redis, Helm, Grafana

**Project Description:**

Monitor Redis by using Prometheus Exporter

- Deploy Redis service in our cluster
- Deploy Redis exporter using Helm Chart
- Configure Alert Rules (when Redis is down or has too many connections)
- Import Grafana Dashboard for Redis to visualize monitoring data in Grafana

---

## Prerequisites

A running Kubernetes cluster with the **kube-prometheus-stack** Helm chart installed in the `monitoring` namespace. See the previous demo project for the setup:

https://github.com/explicit-logic/prometheus-module-16.1

---

### Deploy Redis service in our cluster

The [config-microservices.yaml](config-microservices.yaml) file contains the manifests of the online shop microservices application, including a `redis-cart` Deployment (image `redis:alpine`) and its Service, which the cart service uses as its storage backend. This is the Redis instance we are going to monitor.

Deploy it into the `default` namespace:

```sh
kubectl apply -f config-microservices.yaml

# to check
kubectl get pods
kubectl get svc
```

### Deploy Redis exporter using Helm Chart

**Why do we need an exporter?**

Redis — like most third-party applications — does not expose metrics in a format Prometheus understands out of the box. An **exporter** is a small application that bridges this gap:

1. Exporter gets metrics data from the service (for Redis, via its `INFO` command)
2. Exporter translates these service-specific metrics to Prometheus-understandable metrics
3. Exporter exposes these translated metrics under the `/metrics` endpoint, where Prometheus can scrape them

**How does Prometheus discover the exporter?**

The Prometheus Operator (part of kube-prometheus-stack) uses a custom Kubernetes resource called `ServiceMonitor` — it describes the set of targets to be monitored by Prometheus. Instead of editing the Prometheus configuration file by hand, we create a `ServiceMonitor` and the Operator generates the scrape configuration automatically.

The components of the monitoring stack itself are already registered this way:

```sh
kubectl get servicemonitor -n monitoring
kubectl get servicemonitor monitoring-kube-prometheus-alertmanager -n monitoring -o yaml
```

Note the `release: monitoring` label in the output — Prometheus is configured to pick up only ServiceMonitors carrying this label, so the exporter's ServiceMonitor must have it too.

**Configure the exporter**

The exporter needs the address of the Redis instance. Get the Redis service name and port:

```sh
kubectl get svc | grep redis
```

![](images/redis-address.png)

Create a `redis-values.yaml` file to override the chart defaults:

```yaml
serviceMonitor:
  enabled: true
  labels:
    release: monitoring

redisAddress: redis://redis-cart:6379
```

- `serviceMonitor.enabled: true` — tells the chart to create a ServiceMonitor for the exporter
- `labels.release: monitoring` — makes the ServiceMonitor match Prometheus's selector (without it, the target never appears)
- `redisAddress` — the in-cluster address of the Redis service in `redis://<service-name>:<port>` format

**Install the exporter**

We use the [prometheus-redis-exporter](https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus-redis-exporter) chart from the prometheus-community repository:

```sh
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install redis-exporter prometheus-community/prometheus-redis-exporter -f redis-values.yaml

# to check
helm ls
kubectl get pod
kubectl get servicemonitor
```

![](images/install-redis-exporter.png)

Inspect the generated ServiceMonitor — it targets the exporter's service and carries the `release: monitoring` label:

```sh
kubectl get servicemonitor redis-exporter-prometheus-redis-exporter -o yaml
```
![](images/servicemonitor-yaml.png)

**Verify the new target in the Prometheus UI**

Forward the Prometheus service port to localhost:

```sh
kubectl get svc -n monitoring

kubectl port-forward service/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090 &
```

Navigate to the targets page: http://127.0.0.1:9090/targets

The `redis-exporter` target is already there, with state `UP`:

![](images/target-redis-exporter.png)

Go to http://127.0.0.1:9090/query and start typing `redis_` — the exporter exposes a whole set of Redis metrics, such as `redis_up`, `redis_connected_clients` and `redis_memory_used_bytes`:

![](images/redis-exposed-commands.png)

### Configure Alert Rules (when Redis is down or has too many connections)

Just like scrape targets, alert rules are managed by the Prometheus Operator through a custom resource — `PrometheusRule`. We don't have to invent the rules ourselves: a curated collection of Prometheus rules for many services is available at https://samber.github.io/awesome-prometheus-alerts/rules/databases/redis/

Create a `redis-rules.yaml` file with two alerts:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: redis-rules
  labels:
    app: kube-prometheus-stack
    release: monitoring

spec:
  groups:
  - name: redis.rules
    rules:
    - alert: RedisDown
      expr: redis_up == 0
      for: 1m
      labels:
        severity: critical
      annotations:
        summary: Redis down (instance {{ $labels.instance }})
        description: "Redis instance is down\n  VALUE = {{ $value }}\n  LABELS = {{ $labels }}"
    - alert: RedisTooManyConnections
      expr: redis_connected_clients / redis_config_maxclients * 100 > 90
      for: 2m
      labels:
        severity: warning
      annotations:
        summary: Redis too many connections (instance {{ $labels.instance }})
        description: "Redis has {{ $value }} connections\n  LABELS = {{ $labels }}"
```

- **RedisDown** — fires when the exporter reports `redis_up == 0` (Redis unreachable) for more than 1 minute; severity `critical`
- **RedisTooManyConnections** — fires when the number of connected clients exceeds 90% of the configured `maxclients` limit for more than 2 minutes; severity `warning`
- The `release: monitoring` label is required again, so that Prometheus picks up the rule

Apply the redis rules:

```sh
kubectl apply -f redis-rules.yaml

# to check
kubectl get prometheusrule
```

Navigate to http://127.0.0.1:9090/alerts

The Redis rules appear in the list in the `inactive` state:

![](images/redis-rules-ui.png)

**Trigger the "RedisDown" alert**

Simulate an outage by scaling the Redis deployment down to `0` replicas:

```sh
kubectl edit deployment redis-cart
# set spec.replicas to 0

# or, without opening the editor:
kubectl scale deployment redis-cart --replicas=0
```

`redis_up` drops to `0`, the alert first switches to `pending`, and once the condition has held for the 1-minute `for:` duration it starts `firing`:

![](images/redisdown-firing.png)

Get the Redis pod running again by setting replicas back to `1`:

```sh
kubectl scale deployment redis-cart --replicas=1
```

Wait till it's up again — the alert returns to `inactive`:

![](images/redis-up.png)

### Create Redis Dashboard in Grafana

Instead of building a dashboard from scratch, we import a ready-made community dashboard for the Redis exporter.

Forward the Grafana service port (the service listens on port 80, mapped here to local port 8080):

```sh
kubectl get svc -n monitoring

kubectl port-forward service/monitoring-grafana -n monitoring 8080:80 &
```

Log in as `admin`. The password can be retrieved from the Grafana secret:

```sh
kubectl get secret monitoring-grafana -n monitoring -o jsonpath="{.data.admin-password}" | base64 -d
```

Find the dashboard on Grafana's website: https://grafana.com/grafana/dashboards/763-redis-dashboard-for-prometheus-redis-exporter-1-x/

Copy the dashboard id (`763`):

![](images/copy-dashboard-id.png)

Import the dashboard:

- Open the dashboards page: http://127.0.0.1:8080/dashboards
- New dashboard -> Import dashboard -> paste the id `763` -> Click on "Load"
- Name: `Redis Exporter Dashboard`
- DS_PROM: `Prometheus`
- Click on "Import"

![](images/import-dashboard.png)

The dashboard immediately shows live data from our Redis instance — memory usage, connected clients, commands per second and more:

![](images/grafana-redis-dashboard.png)

**Verify where the data comes from**

The `instance` label on the dashboard is the IP of the Redis exporter pod. Compare it with the exporter service's endpoint:

```sh
kubectl describe svc redis-exporter-prometheus-redis-exporter
```

![](images/redis-exporter-endpoint.png)

Check the instance IP and the endpoint IP are the same — this confirms the dashboard is fed by our exporter.
