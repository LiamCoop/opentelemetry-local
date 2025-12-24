# Local OpenTelemetry Stack

A Docker Compose setup for running OpenTelemetry Collector, Loki, and Grafana locally for debugging and observability.

## Components

- **OpenTelemetry Collector**: Receives traces, metrics, and logs via OTLP protocol
- **Loki**: Stores and queries logs
- **Grafana**: Visualizes metrics and logs

## Quick Start

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down

# Stop and remove volumes (clears all data)
docker-compose down -v
```

## Endpoints

### OpenTelemetry Collector
- OTLP gRPC: `http://localhost:4317`
- OTLP HTTP: `http://localhost:4318`
- Prometheus Metrics: `http://localhost:8889/metrics`
- Health Check: `http://localhost:13133`

### Loki
- API: `http://localhost:3100`

### Grafana
- UI: `http://localhost:3000`
- No login required (anonymous access enabled)

## Sending Data to the Collector

### Using OpenTelemetry SDKs

Set the following environment variables in your application:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
```

Or for gRPC:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
```

### Example with curl (HTTP)

```bash
# Send logs
curl -X POST http://localhost:4318/v1/logs \
  -H "Content-Type: application/json" \
  -d '{
    "resourceLogs": [{
      "resource": {
        "attributes": [{
          "key": "service.name",
          "value": {"stringValue": "my-service"}
        }]
      },
      "scopeLogs": [{
        "logRecords": [{
          "timeUnixNano": "1678886400000000000",
          "severityText": "INFO",
          "body": {"stringValue": "Hello from my service"}
        }]
      }]
    }]
  }'
```

## Viewing Data in Grafana

1. Open Grafana at `http://localhost:3000`
2. Navigate to **Explore** from the left sidebar
3. Select **Loki** datasource to query logs
4. Select **Prometheus** datasource to query metrics

### Example Loki Queries

```logql
# All logs
{service_name="my-service"}

# Logs with specific level
{service_name="my-service"} |= "ERROR"

# Logs matching a pattern
{service_name="my-service"} |~ "error|failed"
```

## Configuration Files

- `docker-compose.yml`: Service orchestration
- `otel-collector-config.yaml`: OpenTelemetry Collector configuration
- `loki-config.yaml`: Loki configuration
- `grafana/datasources.yaml`: Grafana datasources provisioning

## Customization

### Adding More Exporters

Edit `otel-collector-config.yaml` to add exporters like Jaeger, Zipkin, or other backends.

### Adjusting Retention

Edit `loki-config.yaml` and modify `retention_period` under `limits_config`.

### Adding Dashboards

Add dashboard JSON files to a `grafana/dashboards/` directory and mount it in the docker-compose.yml.

## Troubleshooting

### Check service health

```bash
# OTel Collector health
curl http://localhost:13133

# Loki ready status
curl http://localhost:3100/ready

# Grafana health
curl http://localhost:3000/api/health
```

### View service logs

```bash
docker-compose logs otel-collector
docker-compose logs loki
docker-compose logs grafana
```

### Reset everything

```bash
docker-compose down -v
docker-compose up -d
```

# Railway stuff
## Services

- **Grafana** – UI at port 3000
- **Loki** – Log aggregation
- **OpenTelemetry Collector** – OTLP ingest

## Notes

- Loki uses ephemeral filesystem storage by default
- For production, configure object storage
- Grafana is anonymously accessible by default
