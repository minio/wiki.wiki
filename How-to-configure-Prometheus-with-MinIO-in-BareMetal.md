### Objective:

To document how `Prometheus` is configured with `MinIO` in BareMetal

### Links:

* https://min.io/docs/minio/linux/operations/monitoring/collect-minio-metrics-using-prometheus.html
* https://github.com/cniackz/public/wiki/How-to-configure-Prometheus-with-MinIO-in-BareMetal

### Steps:

### 1. Have MinIO Running and Pointing to Prometheus:

```sh
clearMinIO
export MINIO_PROMETHEUS_URL="http://localhost:9091"
export MINIO_ROOT_USER=minio
export MINIO_ROOT_PASSWORD=minio123
minio server /Volumes/data{1...4} --address :9000 --console-address :9001
```

### 2. Generate the Scrape Configuration

```sh
mc alias set myminio http://localhost:9000 minio minio123
mc admin prometheus generate myminio
```

> Expected:

```sh
$ mc alias set myminio http://localhost:9000 minio minio123
Added `myminio` successfully.
$ mc admin prometheus generate myminio
scrape_configs:
- job_name: minio-job
  bearer_token: eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJwcm9tZXRoZXVzIiwic3ViIjoibWluaW8iLCJleHAiOjQ4MzQ0MDI5OTh9.9PjQbw8FFEjAIUq-yQhpcVrMAYXa-hMX6vw41EooT7ibD--DCBzFarwSSn_mx0eADKpOt5bk0xPZ2tKsvgqffg
  metrics_path: /minio/v2/metrics/cluster
  scheme: http
  static_configs:
  - targets: ['localhost:9000']
```

### 3. Configure Prometheus:

File Example: `/Users/cniackz/prometheus-2.36.0.darwin-amd64/prometheus.yml`

```yaml
# my global config
global:
  scrape_interval: 15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

# Alertmanager configuration
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          # - alertmanager:9093

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

scrape_configs:
- job_name: minio-job
  bearer_token: eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJwcm9tZXRoZXVzIiwic3ViIjoibWluaW8iLCJleHAiOjQ4MzQ0MDI5OTh9.9PjQbw8FFEjAIUq-yQhpcVrMAYXa-hMX6vw41EooT7ibD--DCBzFarwSSn_mx0eADKpOt5bk0xPZ2tKsvgqffg
  metrics_path: /minio/v2/metrics/cluster
  scheme: http
  static_configs:
  - targets: ['localhost:9000']
```

### 4. Start Prometheus with Above configuration:

```sh
cd ~/prometheus-2.36.0.darwin-amd64 
./prometheus --config.file=prometheus.yml --web.listen-address 127.0.0.1:9091
```

### 5. To verify Prometheus is reachable, look into Console:

* Page: http://127.0.0.1:9001
* User: minio
* Password: minio123
* Go into Monitoring>Metrics

<img width="1840" alt="Screenshot 2023-04-06 at 1 58 49 PM" src="https://user-images.githubusercontent.com/6667358/230458594-dd46c687-7d56-432e-b531-c77b5af25981.png">

### 6. Prometheus has its own page:

* Page: http://localhost:9091/
* List of Metrics: https://github.com/minio/minio/blob/master/docs/metrics/prometheus/list.md
* Example: `minio_node_disk_total`

```
minio_node_disk_total{instance="localhost:9000", job="minio-job", server="127.0.0.1:9000"} => 4
```

<img width="1840" alt="Screenshot 2023-04-06 at 1 58 08 PM" src="https://user-images.githubusercontent.com/6667358/230458462-c2bdbb1d-012a-47fb-ba66-337ffbbb7097.png">
