# Fluxnova Monitoring with Prometheus and Grafana

A ready-to-run Prometheus + Grafana setup and dashboard for a Fluxnova Spring Boot application,
using the engine metrics from the
[Fluxnova metrics plugin](https://github.com/finos/fluxnova-plugins/tree/main/fluxnova-metrics-plugin).

```
Fluxnova app (:8080/actuator/prometheus)  <--scrape--  Prometheus (:9090)  <--query--  Grafana (:3000)
```

## 1. Expose metrics from your Fluxnova application

Add the plugin, Actuator and the Prometheus registry to your Spring Boot application (for example
[`fluxnova-springboot-example`](../fluxnova-springboot-example), which already includes Actuator):

```xml
<dependency>
  <groupId>org.finos.fluxnova.plugins</groupId>
  <artifactId>fluxnova-metrics-plugin</artifactId>
  <version>1.0.0</version>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Expose the scrape endpoint in `application.yaml`:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, prometheus
```

Start the application and check that `http://localhost:8080/actuator/prometheus` lists the
`fluxnova_*` metrics. If your application secures actuator endpoints, allow Prometheus to reach
this one.

## 2. Start Prometheus and Grafana

From this directory:

```sh
docker compose up -d
```

- Grafana: http://localhost:3000 (login `admin` / `admin`). The **Fluxnova BPM Platform**
  dashboard and the Prometheus datasource are provisioned automatically.
- Prometheus: http://localhost:9090. Under **Status → Targets**, the `fluxnova` target should be `UP`.

Prometheus scrapes the application on the host via `host.docker.internal:8080`; change the target
in [`prometheus/prometheus.yml`](prometheus/prometheus.yml) if your application runs elsewhere.

Stop everything with `docker compose down`.

## Dashboard

[`grafana/dashboards/fluxnova.json`](grafana/dashboards/fluxnova.json) has these sections:

| Section | Shows |
|---|---|
| Overview | Process, activity and decision totals; uptime; logged errors |
| BPM Engine Activity | Process/activity start rate; decision evaluation rate |
| Job Executor | Job success / failure / rejection rate; acquisition attempts, successes and failures |
| Database Connection Pool | HikariCP active / idle / pending connections; acquire and usage time |
| JVM | Heap and non-heap memory, threads, GC pauses and overhead |
| HTTP & System | Request rate by outcome, CPU and disk usage |

Only the engine sections need the plugin. The other sections use metrics Spring Boot Actuator
publishes by default.

To use the dashboard with an existing Grafana instance, import the JSON file via
**Dashboards → New → Import** and choose your Prometheus datasource.

## Without Docker

Point any Prometheus server at the application with the scrape config in
[`prometheus/prometheus.yml`](prometheus/prometheus.yml), using `localhost:8080` as the target,
then add that Prometheus server (for example `http://localhost:9090`) as a datasource in Grafana.
Grafana must query the Prometheus server, not `/actuator/prometheus` directly.
