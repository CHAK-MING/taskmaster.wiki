# User Guide

This guide provides detailed instructions on using TaskMaster, covering DAG definitions, trigger rules, XCom, and more.

## DAG Hot-Reload

The service scans the DAG source directory every `scan_interval_sec` seconds (default: 60). Changes to `.toml` files are picked up automatically — **no restart required**.

```toml
[dag_source]
directory         = "./dags"
scan_interval_sec = 60    # set to 0 to scan only at startup
```

## Trigger Rules

Trigger rules control **when a task becomes eligible to run** based on the states of its upstream dependencies.

| Rule | Runs when… | Typical use case |
|---|---|---|
| `all_success` | All upstreams succeeded | Normal pipeline step *(default)* |
| `all_failed` | All upstreams failed | Fallback / compensating action |
| `all_done` | All upstreams finished (any state) | Cleanup that must always run |
| `one_success` | ≥1 upstream succeeded | Fan-in after branching |
| `one_failed` | ≥1 upstream failed | Alert on first failure |
| `one_done` | ≥1 upstream finished | Early-exit aggregation |
| `none_failed` | No upstream failed (success or skipped OK) | Lenient pipeline — skips are fine |
| `none_skipped` | No upstream was skipped | Strict pipeline — all must run |
| `none_failed_min_one_success` | No failures AND ≥1 success | Safe fan-in with skips allowed |
| `all_done_min_one_success` | All done AND ≥1 success | Aggregate after mixed results |
| `all_skipped` | All upstreams were skipped | Branch not taken handler |
| `always` | Regardless of upstream state | Notifications, teardown |

## XCom — Cross-Task Communication

XCom lets tasks share data. Values are stored in MySQL (`xcom_values` table) and resolved at task startup via template substitution.

### Example: Pass a count between tasks

```toml
id = "count_pipeline"

[[tasks]]
id      = "count_rows"
command = "wc -l < /data/input.csv | tr -d ' '"

[[tasks.xcom_push]]
key    = "row_count"
source = "stdout"       # captures the last non-empty stdout line

[[tasks]]
id           = "process"
command      = "echo Processing {{xcom_pull(count_rows, row_count)}} rows"
dependencies = ["count_rows"]
```

## Sensor Tasks

Sensors poll an external condition and block until it is met (or timeout).

```toml
[[tasks]]
id            = "wait_for_file"
executor      = "sensor"
sensor_type   = "file"
sensor_target = "/data/input/ready.flag"
sensor_interval = 10      # poll every 10 seconds
timeout       = 3600      # fail after 1 hour
```

## Docker Tasks

Run tasks inside a Docker container. 

```toml
[[tasks]]
id           = "transform"
executor     = "docker"
command      = "python /app/transform.py --date {{ds}}"
docker_image = "myorg/etl:latest"
pull_policy  = "IfNotPresent"
```

## Branching DAGs

A branch task outputs a JSON array of task IDs to run. All other downstream tasks are skipped.

```toml
id = "branching_example"

[[tasks]]
id        = "decide"
command   = '''
SIZE=$(wc -l < /data/input.csv)
if [ $SIZE -gt 10000 ]; then
  echo '["process_large"]'
else
  echo '["process_small"]'
fi
'''
is_branch = true

[[tasks.xcom_push]]
key    = "branch"
source = "json"

[[tasks]]
id           = "process_large"
command      = "./batch_process.sh --mode large"
dependencies = ["decide"]

[[tasks]]
id           = "process_small"
command      = "./batch_process.sh --mode small"
dependencies = ["decide"]

[[tasks]]
id           = "finalize"
command      = "./finalize.sh"
dependencies = ["process_large", "process_small"]
trigger_rule = "one_success"
```

## CLI Cheatsheet

```bash
# Service
taskmaster serve start  [-c file] [--daemon/-d] [--log-file path] [--no-api] [--log-level trace|debug|info|warn|error] [--shards N]
taskmaster serve status [-c file] [--json]
taskmaster serve stop   [-c file] [--timeout N] [--force]

# Trigger & Test
taskmaster trigger <dag_id> [--wait] [-e execution_date] [--no-api] [--json]
taskmaster test <dag_id> <task_id> [--json]

# Listing
taskmaster list dags  [--include-stale] [--limit N] [--json]
taskmaster list runs  [dag_id] [--state failed|success|running] [--limit N] [--json]
taskmaster list tasks [dag_id] [--json]

# Inspection and Logs
taskmaster inspect <dag_id> [--run id|--latest] [--xcom] [--details] [--json]
taskmaster logs <dag_id> [--run id|--latest] [--task task_id] [--attempt N] [-f|--follow] [--short-time] [--json]

# DAG Control
taskmaster pause <dag_id> [--json]
taskmaster unpause <dag_id> [--json]
taskmaster clear <dag_id> --run <run_id> [--task id|--failed|--all] [--downstream] [--json]

# Database
taskmaster db init
taskmaster db migrate
taskmaster db prune-stale [--dry-run]

# Validate
taskmaster validate [-c file | -f dag.toml] [--json]
```
