# TimescaleDB

PostgreSQL with time-series optimizations and pgAdmin.

**Versions**: TimescaleDB 2.32.3 on PostgreSQL 18 | pgAdmin 9.20.0

## Environment setup

```bash
cd services/timescaledb
cp .env.example .env
# Edit .env and set database and pgAdmin credentials.
cd ../..
```

Back up existing data and check the TimescaleDB upgrade instructions before upgrading.

## Start

```bash
make up timescaledb
```

## Access

- **Database**: `localhost:5433`
- **pgAdmin**: http://localhost:5050
- **Credentials**: Use the values configured in `.env`.

## Setup

### Connect via CLI
```bash
psql postgresql://<user>:<password>@localhost:5433/<database>
```

### Connect via pgAdmin
1. Open http://localhost:5050
2. Add server:
   - Name: TimescaleDB
   - Host: `timescaledb`
   - Port: `5432`
   - Username and password: use the values configured in `.env`

## Quick Start

### 1. Create a Hypertable

```sql
-- Create table
CREATE TABLE sensor_data (
    time TIMESTAMPTZ NOT NULL,
    sensor_id INTEGER,
    temperature DOUBLE PRECISION,
    humidity DOUBLE PRECISION
);

-- Convert to hypertable
SELECT create_hypertable('sensor_data', 'time');
```

### 2. Insert Time-Series Data

```sql
INSERT INTO sensor_data (time, sensor_id, temperature, humidity)
VALUES 
    (NOW(), 1, 23.5, 45.2),
    (NOW() - INTERVAL '1 hour', 1, 23.8, 44.9),
    (NOW() - INTERVAL '2 hours', 1, 24.1, 44.5),
    (NOW(), 2, 22.9, 48.3);
```

### 3. Query with Time Functions

```sql
-- Average temperature per hour
SELECT
    time_bucket('1 hour', time) AS hour,
    sensor_id,
    AVG(temperature) as avg_temp
FROM sensor_data
WHERE time > NOW() - INTERVAL '1 day'
GROUP BY hour, sensor_id
ORDER BY hour DESC;

-- Last observation per sensor
SELECT DISTINCT ON (sensor_id)
    sensor_id,
    time,
    temperature,
    humidity
FROM sensor_data
ORDER BY sensor_id, time DESC;
```

### 4. Create Continuous Aggregate

```sql
-- Materialized view for hourly stats
CREATE MATERIALIZED VIEW sensor_hourly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', time) AS hour,
    sensor_id,
    AVG(temperature) as avg_temp,
    MAX(temperature) as max_temp,
    MIN(temperature) as min_temp
FROM sensor_data
GROUP BY hour, sensor_id;

-- Refresh policy (auto-refresh every hour)
SELECT add_continuous_aggregate_policy('sensor_hourly',
    start_offset => INTERVAL '2 hours',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');
```

### 5. Data Retention

```sql
-- Drop data older than 30 days
SELECT add_retention_policy('sensor_data', INTERVAL '30 days');
```

## Key Features

- **Automatic Partitioning**: Data partitioned by time
- **Fast Queries**: Optimized for time-series workloads
- **Continuous Aggregates**: Pre-computed rollups
- **Compression**: Up to 20x storage savings
- **Data Retention**: Automatic cleanup of old data
- **Full SQL**: All PostgreSQL features available

## Time-Series Functions

```sql
-- Time buckets (grouping)
time_bucket('5 minutes', time)
time_bucket_gapfill('1 hour', time)

-- Interpolation
interpolate(AVG(temperature))

-- First/Last values
first(temperature, time)
last(temperature, time)

-- Approximate percentiles
approx_percentile(0.95, temperature)
```

## Use Cases

- IoT sensor data
- Application metrics
- Financial tick data
- Server monitoring
- Log analytics
- Real-time dashboards

## Performance Tips

1. **Enable Compression**:
   ```sql
   ALTER TABLE sensor_data SET (
       timescaledb.compress,
       timescaledb.compress_segmentby = 'sensor_id'
   );
   
   SELECT add_compression_policy('sensor_data', INTERVAL '7 days');
   ```

2. **Use Continuous Aggregates**: Pre-compute common queries

3. **Index Strategy**: Time + frequently filtered columns
   ```sql
   CREATE INDEX ON sensor_data (sensor_id, time DESC);
   ```

4. **Chunk Sizing**: Default 7 days usually optimal

## Integration with Other Services

- **Grafana**: Built-in TimescaleDB datasource
- **Prometheus**: Use TimescaleDB as long-term storage
- **Superset**: Connect for analytics dashboards
- **Kafka**: Stream data into TimescaleDB

## Backup

```bash
# Backup
docker exec timescaledb pg_dump -U <user> <database> > backup.sql

# Restore
docker exec -i timescaledb psql -U <user> <database> < backup.sql
```
