# weather-streaming

A streaming pipeline that ingests weather forecast data from the [National Weather Service API](https://weather.gov) (polled every 5 minutes), publishes it to Apache Kafka, stores raw data in MinIO, persists structured data in TimescaleDB, and exposes full observability through Prometheus and Grafana. Built to demonstrate professional data engineering patterns including event-driven architecture, wind energy production forecasting, containerized microservices, and metrics-driven monitoring.

> **About:** This is a portfolio project, not a production system. It runs locally with Docker Compose (and on Minikube) against a public weather API.

---

## Architecture

<p align="center">
  <img src="docs/architecture.png" alt="Architecture" width="800"/>
</p>

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Message Broker | Apache Kafka 7.6 (KRaft) | Event streaming without Zookeeper |
| Message Format | Avro + Confluent Schema Registry | Binary serialization with schema versioning |
| Producer | Python + confluent-kafka | Fetches API data, Avro serialization, publishes to Kafka |
| Consumer | Python + confluent-kafka | Reads messages, writes to MinIO and TimescaleDB |
| Data Lake | MinIO (S3-compatible) | Raw JSON message storage, partitioned by time |
| Time-series DB | TimescaleDB (PostgreSQL) | Structured weather data with wind energy metrics |
| Batch Processing | PySpark 3.5 | Hourly aggregations from MinIO to TimescaleDB |
| Business Intelligence | Apache Superset | Wind energy business dashboard |
| Data Quality | Great Expectations | Automated data validation on TimescaleDB |
| Anomaly Detection | scikit-learn (Isolation Forest) | Wind speed anomaly flagging |
| Schema Validation | jsonschema | Validates message format before publishing |
| Retry | tenacity | Exponential backoff for API and Kafka failures |
| Dead Letter Queue | Kafka topic | Failed messages stored for inspection |
| Metrics | Prometheus | Scrapes and stores metrics from all services |
| Dashboards | Grafana 9.5 | Visualizes pipeline health and performance (21 panels) |
| Broker Metrics | JMX Exporter | Exposes Kafka internal JMX metrics to Prometheus |
| Host Metrics | Node Exporter | CPU, memory, disk of the host machine |
| Container Metrics | cAdvisor | Per-container resource usage |
| Broker UI | Kafka UI | Inspect topics, partitions, consumer groups |
| Logging | python-json-logger | Structured JSON logs for all services |
| Config | python-dotenv | Environment-based configuration |
| Testing | pytest + pytest-mock | 38 unit tests |
| CI | GitHub Actions | Lint (ruff) + test on every push |
| Orchestration | Docker Compose, Kubernetes (Minikube), Helm | Local multi-container setup, K8s manifests and Helm chart |

---

## Project Structure

```
weather-streaming/
  src/
    producer/
      producer.py          # fetches forecasts, parses wind speed, Avro serialization
      schema.py            # JSON Schema definition for message validation
      schema_avro.py       # Avro schema definition for Confluent Schema Registry
    consumer/
      consumer.py          # Avro deserialization, writes to MinIO and TimescaleDB
  setup/
    topics.py              # creates Kafka topics (weather-data, weather-data.dlq)
  spark/
    weather_aggregation.py # PySpark batch job — hourly aggregations from MinIO
  ml/
    anomaly_detection.py   # Isolation Forest anomaly detection on hourly aggregates
  great_expectations/
    validate.py            # data quality checks on TimescaleDB
  monitoring/
    dashboards/
      kafka_grafana.json   # Grafana dashboard (21 panels, auto-provisioned)
    provisioning/
      datasources/
        prometheus.yml     # auto-configures Prometheus as Grafana datasource
      dashboards/
        dashboard.yml      # tells Grafana where to load dashboard JSONs from
    jmx_config.yml         # JMX exporter config for Kafka broker metrics
    prometheus.yml         # Prometheus scrape targets
  tests/
    test_producer.py       # unit tests for producer
    test_consumer.py       # unit tests for consumer (MinIO, TimescaleDB, DLQ)
    test_schema.py         # unit tests for JSON schema validation
  k8s/
    namespace.yml, configmap.yml, secrets.example.yml
    kafka/ minio/ timescaledb/ schema-registry/ producer/ consumer/
  helm/
    weather-streaming/   # Helm chart (Chart.yaml, values.yaml, templates/)
  docs/
    architecture.png
  Dockerfile               # producer container image
  Dockerfile.consumer      # consumer container image
  Dockerfile.spark         # PySpark job container image
  Dockerfile.superset      # Superset container image with PostgreSQL driver
  docker-compose.yml       # full stack orchestration
  requirements.txt         # Python dependencies
  ruff.toml                # ruff linter config
  init.sql                 # TimescaleDB schema and hypertable setup
  .env.example             # all required environment variables with descriptions
```

---

## What Each Component Does

### Producer (`src/producer/producer.py`)
Fetches 7-day weather forecast data from the National Weather Service API every 5 minutes. Parses wind speed strings into numeric values (`"5 to 15 mph"` → `10.0`). Validates each message against JSON Schema before publishing. Serializes messages in Avro format via Confluent Schema Registry. Exposes Prometheus metrics on port 8000. Uses tenacity for exponential backoff on API failures.

### Consumer (`src/consumer/consumer.py`)
Reads Avro-encoded messages from the `weather-data` Kafka topic. For each message:
- Deserializes Avro payload using Confluent Schema Registry
- Writes raw JSON to MinIO under `raw/YYYY/MM/DD/HH/partition-offset.json`
- Calculates wind power index and turbine suitability score
- Writes structured data to TimescaleDB
- Messages that fail deserialization or processing go to `weather-data.dlq`
- Exposes Prometheus metrics on port 8001

All logs are structured JSON via `python-json-logger`.

### Schema Registry (`schema-registry`)
Confluent Schema Registry stores and versions Avro schemas. Producer registers the weather forecast schema on first run. Consumer retrieves the schema to deserialize messages. Enables schema evolution — new fields can be added without breaking existing consumers.

### Wind Energy Use Case
The pipeline evaluates weather forecast data for wind turbine suitability:
- **Wind Power Index** — estimated power output using `P = 0.5 × ρ × A × v³`
- **Suitability Score** — 0-100 score based on wind speed range (optimal: 7-55 mph)
- Beverly Hills, CA (current location) mostly scores low (0–30) — demonstrating the pipeline correctly identifies marginal turbine sites

> Wind energy assessment using forecast data combines numerical weather predictions with machine learning models to estimate future power generation and optimize grid integration. In production, this pipeline would be extended with historical reanalysis datasets (ERA5, MERRA-2), real-time SCADA feeds, and ML models for power curve optimization.

### Kafka (KRaft mode)
Runs without Zookeeper. Topics created programmatically via admin client on startup. Two topics: `weather-data` (main) and `weather-data.dlq` (failed messages). Healthcheck configured to ensure Schema Registry only starts after Kafka is ready.

### MinIO (Data Lake)
S3-compatible object storage. Raw messages stored as partitioned JSON files:
```
weather-raw/raw/2026/09/16/12/0-1234.json
```
AWS S3-compatible API — switchable to real S3 by changing endpoint URL.

### TimescaleDB
PostgreSQL with TimescaleDB extension. Hypertable partitioned on `time` column. Two tables:
- `weather_forecasts` — raw structured data with wind energy metrics
- `weather_hourly_aggregates` — hourly aggregations produced by Spark

### PySpark Batch Job (`spark/weather_aggregation.py`)
Reads raw JSON files from MinIO, deduplicates forecast periods (the same period is published on every polling cycle), computes hourly aggregations (average wind speed, max wind speed, average temperature, record count), and rewrites `weather_hourly_aggregates` in TimescaleDB. Re-runs are idempotent. Runs separately from the streaming ingestion path and is triggered manually.

```bash
docker compose --profile spark run spark-job
```

### Apache Superset
Open-source BI tool connected to TimescaleDB. Used for wind energy business dashboards — visualizing hourly wind power index, suitability scores, and temperature trends. Available at `http://localhost:8088`.

### Great Expectations (`great_expectations/validate.py`)
Validates data quality in TimescaleDB. Checks temperature bounds (-50 to 130°F), wind speed ranges (0-200 mph), suitability score limits (0-100), and null values.

```bash
python great_expectations/validate.py
```

### Anomaly Detection (`ml/anomaly_detection.py`)
Uses scikit-learn's Isolation Forest to detect anomalous wind speed patterns in hourly aggregates. Flags records where wind behavior deviates significantly from historical norms.

```bash
python ml/anomaly_detection.py
```

### Observability Stack
- **JMX Exporter** — Kafka broker internals to Prometheus
- **Node Exporter** — host machine metrics
- **cAdvisor** — per-container metrics
- **Prometheus** — scrapes all targets every 15s
- **Grafana** — 21 panels, auto-provisioned on startup

### Grafana Dashboard (21 panels)
| Panel | What it shows |
|---|---|
| Producer Rate | Messages/sec published to Kafka |
| Consumer Rate | Messages/sec consumed |
| Producer vs Consumer Total | Cumulative comparison — reveals lag |
| Kafka Broker Health | Broker up/down status |
| Weather API Requests | Rate of outbound API calls |
| Producer/Consumer CPU & Memory | Process-level resource usage |
| Host CPU / Memory / Disk | Machine resource usage |
| Kafka Bytes In / Out | Per-topic throughput via JMX |
| Container CPU / Memory / Network | Container-level metrics |
| Consumer Lag per Partition | Offset lag per partition |
| Weather API Error Rate | Failed API calls over time |
| Schema Validation Errors | Messages failing JSON Schema |
| Dead Letter Queue Messages | Failed messages sent to DLQ |

---

## Getting Started

### Prerequisites
- Docker
- Docker Compose

### Setup

1. Clone the repo
```
git clone https://github.com/melisacar/weather-streaming.git
cd weather-streaming
```

2. Create your env file
```
cp .env.example .env
```

3. Start the stack
```
docker compose up --build
```

4. Verify everything is running
```
docker compose ps
```

All 12 services should be up: kafka, schema-registry, weather-production, weather-consumer, kafka-ui, prometheus, grafana, node-exporter, cadvisor, minio, timescaledb, superset.

5. Initialize Superset (first run only)
```
docker exec superset superset db upgrade
docker exec superset superset init
docker exec superset superset fab create-admin --username admin --firstname Admin --lastname Admin --email admin@admin.com --password admin
```

---

## Services

| Service | URL | Credentials |
|---|---|---|
| Kafka UI | http://localhost:8080 | — |
| Grafana | http://localhost:3000 | admin / admin |
| Prometheus | http://localhost:9090 | — |
| MinIO Console | http://localhost:9001 | minioadmin / minioadmin |
| Schema Registry | http://localhost:8081 | — |
| Superset | http://localhost:8088 | admin / admin |
| Producer metrics | http://localhost:8000/metrics | — |
| Consumer metrics | http://localhost:8001/metrics | — |
| cAdvisor | http://localhost:8085 | — |
| Node Exporter | http://localhost:9100/metrics | — |

---

## Data Source

The producer fetches from the [National Weather Service API](https://www.weather.gov) — free, no auth required, maintained by NOAA. Returns 7-day forecasts broken into day/night periods for a given grid point.

Example Kafka message:

```json
{
  "name": "Today",
  "startTime": "2026-04-29T06:00:00-07:00",
  "endTime": "2026-04-29T18:00:00-07:00",
  "isDaytime": true,
  "temperature": 72,
  "temperatureUnit": "F",
  "windSpeed": "5 to 10 mph",
  "windDirection": "W",
  "shortForecast": "Sunny",
  "wind_speed_mph": 7.5
}
```

## How to Use Your Own Location

### Step 1 — Look up your grid point
```
curl https://api.weather.gov/points/{latitude},{longitude}
```

Example for Beverly Hills, CA:
```
curl https://api.weather.gov/points/34.0947,-118.4017
```

From the response grab:
```json
"gridId": "LOX",
"gridX": 150,
"gridY": 48
```

### Step 2 — Build your forecast URL
```
https://api.weather.gov/gridpoints/{gridId}/{gridX},{gridY}/forecast
```

### Step 3 — Set it in your .env
```
WEATHER_API_URL=https://api.weather.gov/gridpoints/LOX/150,48/forecast
```

Note: This API only covers the United States.

---

## Environment Variables

See `.env.example` for the full list. Key variables:

| Variable | Description | Default |
|---|---|---|
| KAFKA_BROKERS | Kafka broker address | kafka:9092 |
| KAFKA_TOPIC | Topic name | weather-data |
| DLQ_TOPIC | Dead letter queue topic | weather-data.dlq |
| GROUP_ID | Consumer group ID | weather-group |
| PRODUCER_PORT | Producer metrics port | 8000 |
| CONSUMER_PORT | Consumer metrics port | 8001 |
| CLUSTER_ID | Kafka KRaft cluster ID | — |
| WEATHER_API_URL | NWS forecast endpoint | LOX/150,48 |
| MINIO_ENDPOINT | MinIO API endpoint | minio:9000 |
| MINIO_BUCKET | MinIO bucket name | weather-raw |
| SCHEMA_REGISTRY_URL | Schema Registry endpoint | http://schema-registry:8081 |
| TIMESCALE_HOST | TimescaleDB host | timescaledb |
| TIMESCALE_DB | Database name | weather |

---

## Testing

```
pytest
```

38 unit tests covering:
- JSON Schema validation
- Producer API fetching, message sending, error handling
- Consumer DLQ, MinIO writes, TimescaleDB writes
- Wind power calculation and suitability scoring

---

## Kubernetes

Manifests for the core pipeline are in [`k8s/`](k8s/) and a Helm chart is in [`helm/`](helm/). Tested on Minikube. See [`k8s/README.md`](k8s/README.md) and [`helm/README.md`](helm/README.md) for deployment steps.

---

## Known Limitations

- **Small data volume:** a single location and 7-day forecasts. Kafka and Spark are more than this workload needs; they are used to demonstrate the architecture.
- **Repeated forecasts:** the same forecast period is published on every polling cycle, so the Spark job deduplicates by `startTime` and `name`.
- **Small files:** each Kafka message is stored as a separate JSON file in MinIO, which makes the Spark job slow as files accumulate.
- **Not real-time:** the data is forecast data polled every 5 minutes, not live measurements.
- **Spark write is not atomic:** the job deletes existing aggregates and then appends, so a failed write leaves the table empty until the next run.
- **Kubernetes:** no persistent volumes; data is lost when pods are deleted. Spark, Superset and the monitoring stack run on Docker Compose only.

---

## Roadmap

### Done

- [x] Kafka producer fetching from Weather.gov API
- [x] Kafka consumer reading messages
- [x] Apache Kafka in KRaft mode (no Zookeeper)
- [x] Programmatic topic creation via admin client (weather-data + DLQ)
- [x] Prometheus metrics — producer, consumer, Kafka, host, container
- [x] Grafana dashboard with 21 panels auto-provisioned on startup
- [x] Environment-based configuration with .env and python-dotenv
- [x] Error handling — API timeout, Kafka broker unavailable
- [x] Retry mechanism with exponential backoff (tenacity)
- [x] Dead Letter Queue (DLQ) for failed messages
- [x] JSON Schema validation for message format
- [x] MinIO as S3-compatible data lake (raw message storage)
- [x] TimescaleDB for time-series weather data storage
- [x] Wind energy use case — power index and suitability scoring
- [x] Structured JSON logging with python-json-logger
- [x] pytest unit tests (38 tests)
- [x] GitHub Actions CI pipeline (lint + test)
- [x] PySpark batch aggregation — hourly wind energy metrics from MinIO to TimescaleDB
- [x] Apache Superset for wind energy business dashboard
- [x] Avro schema + Confluent Schema Registry
- [x] Great Expectations — data quality checks on the weather_forecasts table
- [x] Anomaly detection — ML-based wind speed anomaly flagging
- [x] Kubernetes manifests (Minikube) for the core pipeline
- [x] Helm chart

---

## Notes

- Kafka runs in KRaft mode — no Zookeeper container needed
- Topics auto-created on producer startup via `setup/topics.py`
- Grafana dashboard and datasource provisioned automatically — `docker compose down -v` safe
- Weather.gov API is free, no rate limits documented, no API key required
- MinIO is S3-compatible — switch to AWS S3 by changing `MINIO_ENDPOINT` in `.env`
- Schema Registry requires Kafka to be healthy before starting — a healthcheck is configured on the Kafka service
- Confluent Schema Registry runs in KRaft combined mode for local development. In production, use Confluent Cloud or isolated KRaft mode
- Spark binary must be downloaded manually before building the spark-job image — download `spark-3.5.1-bin-hadoop3.tgz` from https://archive.apache.org/dist/spark/spark-3.5.1/ and place it in the project root. In production this would run on AWS EMR or Databricks
- Python 3.12+ requires `kafka-python-ng` (already in `requirements.txt`) instead of `kafka-python`.
- To generate a fresh Kafka Cluster ID:
```
python -c "import uuid, base64; print(base64.b64encode(uuid.uuid4().bytes).decode())"
```

## Contributing

1. Fork the repo
2. Create your branch
```
git checkout -b feat/your-feature
```
3. Commit using conventional commits
```
feat:     new feature
fix:      bug fix
refactor: code change that is not a fix or feature
chore:    build, config, dependencies
docs:     documentation only
```
4. Push and open a pull request

## License

[MIT © ](https://github.com/melisacar)