# Hands-on project ideas

These are ideas to build yourself, not preconfigured applications. Pick one, start with the smallest working version, and add services gradually. The [main README](../README.md) explains service setup and networking between separate Compose stacks.

## 1. Inventory API

**Services:** [PostgreSQL](../services/postgres/), [Redis](../services/redis/), [Keycloak](../services/keycloak/)

Build an API for products and stock levels.

1. Store products and stock changes in PostgreSQL; add endpoints to create, list and update them.
2. Cache product reads in Redis and invalidate the cache when a product changes.
3. Add Keycloak login: allow users to view products and admins to change stock.

**Practice:** SQL, API design, cache invalidation, authentication and roles. Check that a stock update appears immediately and a non-admin cannot change stock.

## 2. Order processing

**Services:** [PostgreSQL](../services/postgres/), [Kafka](../services/kafka/), [Prometheus + Grafana](../services/monitoring/)

Build a small order service and a separate worker that processes order events.

1. Save an order and publish an event to Kafka.
2. Have a consumer process events and record their status; handle a repeated event without processing it twice.
3. Expose application metrics and add them to Prometheus; graph order counts and failures in Grafana.

**Practice:** event-driven design, consumers, retries, idempotency and observability. Try stopping the worker temporarily and observe what happens when it returns.

## 3. Home sensor dashboard

**Services:** Arduino Uno, Raspberry Pi, [Kafka](../services/kafka/), [TimescaleDB](../services/timescaledb/), [Grafana](../services/monitoring/)

Track temperature or another sensor reading over time.

1. Connect the sensor to the Arduino and send readings to the Pi over USB serial.
2. Write a Pi program that publishes readings to Kafka; write a consumer that saves them in TimescaleDB.
3. Configure TimescaleDB as a Grafana data source and graph recent readings.

**Practice:** hardware integration, serial I/O, streaming and time-series queries. When the Pi connects to Kafka on another machine, configure broker advertised addresses reachable from the Pi; see the [Kafka README](../services/kafka/). A single broker or a broker on another computer is more practical than the full cluster on a Pi. Use a trusted network: this lab's Kafka listeners are unauthenticated.

## 4. Scheduled sales reports

**Services:** [PostgreSQL](../services/postgres/), [Airflow](../services/airflow/), [Superset](../services/superset/)

Turn sample order data into a daily sales dashboard.

1. Create a PostgreSQL table and load a small set of sample orders.
2. Build an Airflow DAG that computes a daily sales summary.
3. Connect Superset to the database and create charts for sales over time.

**Practice:** scheduled jobs, SQL aggregation, data pipelines and dashboards. Run the DAG twice and check that it does not double-count the same orders.

## 5. Local document assistant

**Services:** [PostgreSQL](../services/postgres/), [Ollama](../services/ollama/), [Keycloak](../services/keycloak/)

Build a local app that answers questions about documents you provide.

1. Store test documents in PostgreSQL and add an interface to search or select them.
2. Send selected document text and a question to Ollama; show the answer and the source documents.
3. Add Keycloak login and enforce document access for each user before sending text to the model.

**Practice:** API integration, prompt design, document retrieval and authorization. Test that one user cannot retrieve another user's document. Use disposable documents while experimenting.
