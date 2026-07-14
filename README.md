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

Run
```sh
kubectl apply -f config-microservices.yaml
```

### Deploy Redis exporter using Helm Chart

What is an Exporter?

1. Exporter gets metrics data from the service
2. Exporter translates these service specific metrics to Prometheus understandable metrics
3. Exporter exposes these translated metrics unter `/metrics` endpoint

`ServiceMonitor` - describes the set of targets to be monitored by Prometheus

```sh
kubectl get servicemonitor -n monitoring
kubectl get servicemonitor monitoring-kube-prometheus-alertmanager -n monitoring -o yaml
```

To get redis address:

```sh
kubectl get svc | grep redis
```

![](images/redis-address.png)

Create `redis-values.yaml` file:
```yaml
redisAddress: redis://redis-cart:6379
```


Install redis exporter
```sh
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm install redis-exporter prometheus-community/prometheus-redis-exporter -f redis-values.yaml

# to check
helm ls
kubectl get pod
kubectl get servicemonitor
```

![](images/install-redis-exporter.png)


Get config:
```sh
kubectl get servicemonitor redis-exporter-prometheus-redis-exporter -o yaml
```
![](images/servicemonitor-yaml.png)

Open Prometheus UI:
```sh
kubectl get svc -n monitoring

kubectl port-forward service/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090 &
```

Navigate to targets `http://127.0.0.1:9090/targets`

See redis-exporter is already there

![](images/target-redis-exporter.png)


Go to http://127.0.0.1:9090/query

There is a bunch of redis commands has been exposed by redis exporter:

![](images/redis-exposed-commands.png)

### Configure Alert Rules (when Redis is down or has too many connections)

- Create `redis-rules.yaml` file

Collection of prometheus rules: https://samber.github.io/awesome-prometheus-alerts/rules/databases/redis/

Apply redis rules:
```sh
kubectl apply -f redis-rules.yaml

# to check
kubectl get prometheusrule
```

Navigate to: http://127.0.0.1:9090/alerts

See redis rules there:
![](images/redis-rules-ui.png)

- Trigger "Redis Down"

Set replicas to `0`
```sh
kubectl edit deployment redis-cart
```

Wait for 30 seconds

See RedisDown alert is `firing`:
![](images/redisdown-firing.png)


Get redis pod running again. Set replicas to `1`
```sh
kubectl edit deployment redis-cart
```

Wait till it's up again:
![](images/redis-up.png)

### Create Redis Dashboard in Grafana

- Import Grafana dashboard

Forward the Grafana service port (the service listens on port 80, mapped here to local port 8080):

```sh
kubectl get svc -n monitoring

kubectl port-forward service/monitoring-grafana -n monitoring 8080:80 &
```

Go to: https://grafana.com/grafana/dashboards/763-redis-dashboard-for-prometheus-redis-exporter-1-x/

Copy dashboard id:
![](images/copy-dashboard-id.png)

- Open dashboards: http://127.0.0.1:8080/dashboards

- New dashboard -> Import dashboard -> Click on "Load"

Name: `Redis Exporter Dashboard`
DS_PROM: `Prometheus`


![](images/import-dashboard.png)

Dashboard:
![](images/grafana-redis-dashboard.png)

Get exporter endpoint ip:
```sh
kubectl describe svc redis-exporter-prometheus-redis-exporter
```

![](images/redis-exporter-endpoint.png)

Check instance ip and endpoint ip are same
