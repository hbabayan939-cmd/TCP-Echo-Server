<div align="center">

# TCP Server Creator

**A small, modular C++17 TCP echo server for learning sockets, protocols, and server design.**

[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![CMake](https://img.shields.io/badge/CMake-3.16%2B-064F8C?logo=cmake&logoColor=white)](https://cmake.org/)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS-lightgrey)](#requirements)
[![Learning project](https://img.shields.io/badge/purpose-education-8b5cf6)](USAGE.md)

[Quick start](#quick-start) · [Architecture](#architecture) · [Usage guide](USAGE.md)

</div>

![TCP server architecture](docs/assets/architecture.svg)

## Overview

This project accepts TCP connections and sends each client’s bytes back to that client. Its code is separated into application, configuration, networking, and protocol responsibilities. It is intended as an educational starting point, not a production-ready public service.

## Features

- C++17 implementation with a CMake build
- Bounded worker pool, pending queue, and configurable total connection limit
- Non-root Docker runtime
- Localhost binding by default
- Per-operation idle timeout, hard connection lifetime, and per-client byte limit
- Graceful stop on Ctrl+C or SIGTERM
- Docker build support

## Quick start

### Requirements

A C++17 compiler, CMake 3.16 or newer, and POSIX sockets (Linux or macOS).

### Build and run

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
./build/tcp-server
```

The default listener is `127.0.0.1:5050`. In another terminal, connect with netcat:

```sh
nc 127.0.0.1 5050
```

Type a line; the server echoes the bytes it receives. Stop the server with Ctrl+C.

## Architecture

| Folder | Responsibility |
| --- | --- |
| `src/app/`, `include/tcp_creator/app/` | Command-line options and help |
| `include/tcp_creator/config/` | Defaults and server settings |
| `src/net/`, `include/tcp_creator/net/` | Listener, bounded queue, connection admission, and worker lifecycle |
| `src/protocol/`, `include/tcp_creator/protocol/` | Echo behavior over a TCP byte stream |

## Security boundary

The defaults and resource limits reduce accidental exposure and basic resource exhaustion. The server does **not** implement TLS, authentication, HTTP, or application-level authorization. Keep it on localhost or a controlled lab network; do not send secrets through it. See [USAGE.md](USAGE.md) for safe exercises and limitations.

## Documentation

- **[USAGE.md](USAGE.md)** — run options, protocol walkthrough, lab exercises, security notes, and references
- **[requirements.txt](requirements.txt)** — no Python packages are required

## Docker

```sh
docker build -t tcp-server .
docker run --rm -p 127.0.0.1:5050:5050 tcp-server
```

The container binds internally to `0.0.0.0`; the example publishes the port only on the host’s loopback interface.
