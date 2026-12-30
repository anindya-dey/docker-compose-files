# Airflow

Workflow orchestration platform with CeleryExecutor, PostgreSQL, and Redis.

**Version**: Apache Airflow 3.4.1 | PostgreSQL 19.0 | Redis 8.12.2

Back up and migrate existing PostgreSQL 18 data before starting PostgreSQL 19. The bundled database uses fixed lab-only credentials; do not expose this stack publicly.

## Setup

```bash
cp services/airflow/.env.example services/airflow/.env
# Edit services/airflow/.env and set at minimum:
#   AIRFLOW_UID       (run: id -u)
#   _AIRFLOW_WWW_USER_USERNAME
#   _AIRFLOW_WWW_USER_PASSWORD
#   AIRFLOW__CORE__FERNET_KEY (recommended if storing connections or secrets)
```

On Linux, set `AIRFLOW_UID` to your real user ID so volume-mounted DAG files are owned by you:

```bash
echo "AIRFLOW_UID=$(id -u)" >> services/airflow/.env
```

## Start

```bash
make up airflow
```

The first start runs the database migration and creates the admin account, which takes about a minute.

## Access

- **Web UI**: http://localhost:3010
- **Credentials**: Use the values you set in `.env`

## DAG Example

Create `dags/example_dag.py` in the Airflow project directory (next to `compose.yaml` by default):

```python
from airflow import DAG
from airflow.operators.bash import BashOperator
from datetime import datetime

with DAG('example', start_date=datetime(2024, 1, 1), schedule='@daily') as dag:
    task = BashOperator(task_id='hello', bash_command='echo "Hello Airflow"')
```

The DAGs folder is mounted directly, so the file will appear in the UI automatically.

## Environment Variables

See `.env.example` for all configuration options with explanations.
