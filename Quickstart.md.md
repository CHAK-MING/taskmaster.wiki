# Quickstart

This guide will help you get TaskMaster up and running quickly.

## 1) Download Release Package (Recommended)

```bash
# Download from GitHub Releases (replace version as needed)
curl -LO https://github.com/CHAK-MING/taskmaster/releases/download/0.1.0-beta/taskmaster-0.1.0-beta-linux-x86_64.tar.gz
tar -xzf taskmaster-0.1.0-beta-linux-x86_64.tar.gz
cd taskmaster-0.1.0-beta-linux-x86_64
```

Binary: `./bin/taskmaster`

## 2) Prepare MySQL

```sql
-- Run as MySQL root
CREATE DATABASE taskmaster CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'taskmaster'@'%' IDENTIFIED BY 'taskmaster';
GRANT ALL PRIVILEGES ON taskmaster.* TO 'taskmaster'@'%';
FLUSH PRIVILEGES;
```

## 3) Configure

```bash
cp system_config.toml my_config.local.toml
export TASKMASTER_CONFIG=my_config.local.toml
```

## 4) Init DB + Validate DAGs

```bash
taskmaster db init
taskmaster validate
```

## 5) Start Service (Release Package)

```bash
taskmaster serve start

# Optional overrides
taskmaster serve start --log-level debug --shards 4
# Daemon mode
taskmaster serve start --daemon --log-file taskmaster.log
```

API/UI: `http://127.0.0.1:8888`

## 6) Trigger and Inspect

```bash
taskmaster trigger hello_world --wait
taskmaster inspect hello_world --latest
taskmaster logs hello_world --latest
```

## Alternative: Build From Source

```bash
cmake --preset default
cmake --build --preset default
./build/bin/taskmaster serve start
```

## Alternative: Docker Compose

```bash
docker compose up -d
docker compose logs -f taskmaster
```
