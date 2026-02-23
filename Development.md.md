# Development & Contributing

We welcome contributions! TaskMaster is fully open source (Apache 2.0), and we encourage the community to:

- Report bugs and suggest features.
- Improve documentation.
- Submit code improvements and optimization PRs.
- Create new Executors and Sensors.

Check our **[Roadmap](Roadmap.md)** for planned features and priorities.

## Building from Source

### Prerequisites
- GCC 14+ or Clang 19+.
- CMake 3.25+.
- Boost 1.87+.
- Node.js (for Web UI).

### Backend Build
```bash
# Configure with presets
cmake --preset default

# Build
cmake --build --preset default
```

### Running the Service
```bash
./build/bin/taskmaster serve -c system_config.toml
```

### Web UI Development
```bash
cd web-ui
npm install
npm run dev
```

### Running Tests
```bash
# Ensure tests are enabled in CMake
cmake -DTASKMASTER_ENABLE_TESTS=ON --preset default
cmake --build --preset default
ctest --test-dir build
```

## Resources

- **[Changelog](../CHANGELOG.md)** - See recent notable updates.
- **[GitHub Issues](https://github.com/CHAK-MING/taskmaster/issues)** - Report bugs or request features.
