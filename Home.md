Welcome to the TaskMaster Wiki!

TaskMaster is a high-performance DAG (Directed Acyclic Graph) workflow orchestrator built with modern C++23. It is inspired by the architecture of Apache Airflow but optimized for performance and low-latency execution.

## 🧭 Navigation

- **[Home](Home.md)** - This page
- **[Quickstart](Quickstart.md)** - Get up and running in minutes
- **[User Guide](User-Guide.md)** - Detailed instructions on using TaskMaster
- **[API Reference](API-Reference.md)** - HTTP REST and WebSocket API endpoints
- **[Architecture](Architecture.md)** - Deep dive into the internal design
- **[Development](Development.md)** - Guide for contributors
- **[Roadmap](Roadmap.md)** - Future plans for TaskMaster

## ✨ Why TaskMaster?

> **Say goodbye to Python-induced lock contention and latency.**

TaskMaster uses a Seastar-inspired sharded async runtime where each CPU core has its own `io_context` (Boost.Asio) and memory resource. We believe workflow orchestration shouldn't be the bottleneck.

- **Sharded Runtime:** Core-local `io_context` via Boost.Asio to minimize lock contention.
- **DAG Engine:** TOML-based DAGs supporting dependencies, trigger rules, branching, and sensors.
- **Executors:** Native support for Shell, Docker, and Sensor execution modes.
- **XCom:** Cross-task communication mechanism using template variables.
- **Web UI:** Real-time visualization and management powered by React 19.

## 🔗 Quick Links
- [GitHub Repository](https://github.com/CHAK-MING/taskmaster)
- [Issue Tracker](https://github.com/CHAK-MING/taskmaster/issues)
- [Changelog](https://github.com/CHAK-MING/taskmaster/blob/main/CHANGELOG.md)
