# Architecture

TaskMaster is a high-performance DAG (Directed Acyclic Graph) workflow orchestrator built with modern C++23. It is inspired by the architecture of Apache Airflow but optimized for performance and low-latency execution.

## Core Concepts

- **Sharded Runtime:** Uses a Seastar-inspired sharded async runtime where each CPU core has its own `io_context` (Boost.Asio) and memory resource to minimize lock contention.
- **DAG Engine:** TOML-based DAG definitions with support for dependencies, trigger rules, sensors, and branching.
- **Executors:** Supports Shell, Docker, and Sensor execution modes.
- **Persistence:** Mysql-based storage using `Boost.mysql` with async persistence and watermark-based crash recovery.
- **XCom:** Cross-task communication mechanism using template variables.
- **Web UI:** Modern React 19 dashboard for real-time visualization and management.

## Tech Stack

### Backend (C++23)
- **Standard:** C++23 (requires GCC 14+ or Clang 19+).
- **Core Libraries:**
  - `Boost.Asio`: Asynchronous I/O and networking.
  - `Boost.Process v2`: Subprocess management.
  - `Boost.Mysql`: Mysql library.
  - `glaze`: Extremely fast JSON/TOML serialization/deserialization.
  - `CLI11`: Command-line interface parser.
  - `liburing`: (Optional) Linux io_uring support for high-performance I/O.
- **Testing:** Google Test (GTest) and Google Benchmark.

### Frontend (TypeScript/React)
- **Framework:** React 19.
- **Build Tool:** Vite.
- **Styling:** Tailwind CSS + shadcn/ui.
- **Workflow Visualization:** React Flow.
- **State Management:** TanStack Query (React Query).

## Development Conventions

- **Concurrency:** Prefer sharding and message passing (Event Bus) over global locks. Use `taskmaster::Runtime` to schedule coroutines on specific shards.
- **Async Programming:** Use C++20 coroutines (`taskmaster::Result<T>` and `async_yield`/`async_sleep`).
- **Error Handling:** Use `taskmaster::Result<T>` (based on `std::expected`) for error propagation.
- **Configuration:** All system configurations are in TOML and mapped to structs via `glaze`.
- **DAG Definitions:** Located in the `dags/` directory as TOML files.
- **Formatting:** Adhere to `.clang-format` and `.clang-tidy` rules.

## Key Directory Structure

- `include/taskmaster/core/`: Runtime, shards, and low-level async primitives.
- `include/taskmaster/dag/`: DAG logic, validation, and run management.
- `include/taskmaster/executor/`: Task execution implementations (Shell, Docker, etc.).
- `include/taskmaster/scheduler/`: Cron scheduling and task dispatching.
- `src/taskmaster/app/http/`: Custom async HTTP server and REST API.
- `web-ui/src/`: Frontend React components and hooks.
- `dags/`: Example DAG definitions.
