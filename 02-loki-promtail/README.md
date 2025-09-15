# Logging with Loki

**This installation is required only once per cluster.**

## Install Loki and configure Grafana

* [loki at artifacthub](https://artifacthub.io/packages/helm/grafana/loki)

* [promtail at artifacthub](https://artifacthub.io/packages/helm/grafana/promtail)

```shell
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm upgrade --install loki grafana/loki --namespace monitoring --values=values-loki.yaml --version 6.40.0
helm upgrade --install promtail grafana/promtail --namespace monitoring --values=values-promtail.yaml --version 6.17.0
kubectl apply -f datasource.yaml
```

## Restart Grafana

```shell
kubectl rollout restart deployment -n monitoring prom-grafana
```

## Loki features

### Explore Loki in Grafana

#### Example 1

* In Grafana create an alerting rule from one of Loki's logs. For example use this query:

  ```sql
  sum by (pod) (count_over_time({namespace="kube-system"} |~ "WARNING" [5m]))
  ```

* Example

![Loki Alerting Rule](img/loki-grafana-alert-rule.png)

#### Example 2

* Query with PromQL:

`{job="systemd-journal"}`
