# Quickstart

This guide will help you get DAGForge up and running quickly.

## 1) Download Release Package (Recommended)

```bash
# Download from GitHub Releases (replace version as needed)
curl -LO https://github.com/CHAK-MING/dagforge/releases/download/0.1.0-beta/dagforge-0.1.0-beta-linux-x86_64.tar.gz
tar -xzf dagforge-0.1.0-beta-linux-x86_64.tar.gz
cd dagforge-0.1.0-beta-linux-x86_64
```

Binary: `./bin/dagforge`

## 2) Prepare MySQL

```sql
-- Run as MySQL root
CREATE DATABASE dagforge CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'dagforge'@'%' IDENTIFIED BY 'dagforge';
GRANT ALL PRIVILEGES ON dagforge.* TO 'dagforge'@'%';
FLUSH PRIVILEGES;
```

## 3) Configure

```bash
cp system_config.toml my_config.local.toml
export DAGFORGE_CONFIG=my_config.local.toml
```

## 4) Init DB + Validate DAGs

```bash
dagforge db init
dagforge validate
```

## 5) Start Service (Release Package)

```bash
dagforge serve start

# Optional overrides
dagforge serve start --log-level debug --shards 4
# Daemon mode
dagforge serve start --daemon --log-file dagforge.log
```

API/UI: `http://127.0.0.1:8888`

## 6) Trigger and Inspect

```bash
dagforge trigger hello_world --wait
dagforge inspect hello_world --latest
dagforge logs hello_world --latest
```

## Alternative: Build From Source

```bash
cmake --preset default
cmake --build --preset default
./build/bin/dagforge serve start
```

## Alternative: Docker Compose

```bash
docker compose up -d
docker compose logs -f dagforge
```
