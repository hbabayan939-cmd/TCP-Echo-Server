<div align="center">

# Usage & Learning Guide

**Run the server, understand its lifecycle, and use it as a controlled networking lab.**

[![TCP](https://img.shields.io/badge/network-TCP-0ea5e9)](https://www.rfc-editor.org/rfc/rfc9293.html)
[![Safe lab](https://img.shields.io/badge/practice-authorized%20labs-16a34a)](#3-learning-labs)
[![No runtime packages](https://img.shields.io/badge/dependencies-none-64748b)](requirements.txt)

[Build & run](#1-build-and-run) · [How it works](#2-how-the-server-works) · [Learning labs](#3-learning-labs) · [Security](#4-security-notes)

</div>

![TCP server architecture](docs/assets/architecture.svg)

> **Scope:** This program is a raw TCP echo server. It is useful for learning transport behavior and server resource controls. It is not an HTTP server, web application, scanner, or security boundary. Use network exercises only on systems you own or have explicit permission to assess.

## 1. Build and run

### Requirements

- C++17 compiler
- CMake 3.16+
- Linux or macOS with POSIX sockets
- Optional: Docker, netcat (`nc`), Python 3, Wireshark or `tcpdump` for the exercises below

### Build from source

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

### Start the default server

```sh
./build/tcp-server
```

Defaults: `127.0.0.1:5050`, 8 workers, 64 queued connections, 72 total admitted connections, 30-second I/O idle timeout, 120-second total connection lifetime, and 1 MiB maximum echoed data per connection.

### Connect and exchange bytes

In another terminal:

```sh
nc 127.0.0.1 5050
```

Enter text and observe the echo. `Ctrl+C` stops the server. To send a finite sample from a shell:

```sh
printf 'hello over TCP\n' | nc 127.0.0.1 5050
```

### Configure options

```sh
./build/tcp-server \
  --host 127.0.0.1 \
  --port 5050 \
  --workers 8 \
  --queue 64 \
  --max-connections 72 \
  --idle-timeout 30 \
  --connection-timeout 120 \
  --max-bytes 1048576
```

| Option | Default | Valid range | Meaning |
| --- | ---: | ---: | --- |
| `--host ADDRESS` | `127.0.0.1` | Address/name resolved by the OS | Local-only by default; `0.0.0.0` binds all IPv4 interfaces |
| `--port PORT` | `5050` | 1–65535 | TCP listening port |
| `--workers N` | `8` | 1–256 | Maximum clients actively handled at once |
| `--queue N` | `64` | 1–100000 | Maximum sockets waiting for a worker |
| `--max-connections N` | `72` | 1–100000 | Maximum application-accepted sockets, queued plus active; new clients are closed at the limit |
| `--idle-timeout SECONDS` | `30` | 1–86400 | Maximum wait for read/write progress |
| `--connection-timeout SECONDS` | `120` | 1–86400 | Hard lifetime from when a worker begins handling a client |
| `--max-bytes N` | `1048576` | 1–1073741824 | Maximum bytes echoed to one client |

For complete help from the executable:

```sh
./build/tcp-server --help
```

## 2. How the server works

1. **Startup and configuration.** `main.cpp` creates `ServerConfig`, then the CLI parser applies any overrides. Invalid numeric values and unknown options cause an error and a nonzero exit.
2. **Listening socket.** The networking layer resolves the configured host and port, creates a stream socket, binds it, and calls `listen()`. It then waits in `accept()` for clients.
3. **Bounded admission.** Each accepted socket is added to a fixed-size queue. A fixed worker pool consumes that queue. The connection-limit function counts accepted sockets in both the queue and workers. If `--max-connections` or `--queue` is full, the accepted socket is immediately closed; the server does not spawn unlimited threads. At defaults, up to 72 sockets are admitted: 8 active and up to 64 waiting.
4. **Echo protocol.** A worker reads up to 4 KiB at a time and writes those same bytes back. It does not build a whole-message buffer. TCP is a **byte stream**: one send can arrive through multiple reads, and multiple sends can be combined in one read. This echo handler does not interpret lines, packets, or application messages.
5. **Limits and cleanup.** The protocol waits for socket readiness with idle and hard deadlines. A connection closes when the peer disconnects, an I/O deadline expires, or the byte cap is reached. SIGINT/SIGTERM stops accepting, closes queued sockets, and joins workers after active connections finish or time out.

## 3. Learning labs

All examples below target the loopback interface. Keep experiments local and low-volume. Do not scan, stress, or intercept networks without explicit authorization.

### A. Learn TCP listening and port state

Start the server, then inspect the local listening socket:

```sh
ss -ltn
```

On macOS, use `lsof -nP -iTCP:5050 -sTCP:LISTEN`. You can check the port on your own machine with Nmap:

```sh
nmap -sT -p 5050 127.0.0.1
```

This illustrates a TCP connection attempt and listener visibility. It does not test a web application or identify vulnerabilities.

### B. Observe a TCP byte stream

Send several writes from a local Python client while reading the echoed stream:

```sh
python3 - <<'PY'
import socket

with socket.create_connection(("127.0.0.1", 5050), timeout=3) as client:
    client.sendall(b"first ")
    client.sendall(b"second\n")
    client.shutdown(socket.SHUT_WR)
    print(client.recv(1024))
PY
```

The echo is the concatenated bytes `first second\n`; TCP does not promise one server read per client `sendall()`. This demonstrates why real protocols need explicit framing, such as a delimiter or length prefix.

### C. Explore resource limits safely

Use short limits on your local instance to observe cleanup without generating load:

```sh
./build/tcp-server --host 127.0.0.1 --port 5051 \
  --workers 1 --queue 1 --idle-timeout 3 \
  --connection-timeout 8 --max-bytes 16
```

Connect with `nc 127.0.0.1 5051`, then leave it idle to observe timeout cleanup. Send more than 16 bytes to see the byte cap close the connection. With one worker, one queue slot, and `--max-connections 2`, a third client demonstrates the connection cap. Stop the server with Ctrl+C.

### D. Inspect plaintext in a lab

Because this project uses plain TCP, its echoed payload is not encrypted. On Linux, a loopback capture can be inspected with Wireshark or (where permitted) `tcpdump`:

```sh
sudo tcpdump -i lo -nn -A 'tcp port 5050'
```

On macOS the loopback interface is commonly `lo0`. Capture only your own local test traffic. This exercise demonstrates why sensitive data requires TLS; it is not a technique for intercepting other people’s communications.

### E. Understand the boundary with web security

This server **does not speak HTTP**: it has no request parser, routes, cookies, sessions, headers, browser behavior, or TLS. Sending an HTTP-looking string to it only causes those bytes to be echoed. Use it to learn the TCP transport underneath application protocols, then study web security in a purpose-built legal training application such as [OWASP Juice Shop](https://owasp.org/projects/juice-shop) and follow the [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/).

## 4. Security notes

### What the current controls do

- **Loopback bind default:** other machines cannot connect unless the bind address is changed and the host/network permits access.
- **Connection limit:** `--max-connections` caps all accepted clients across the queue and workers.
- **Bounded workers and queue:** limits active work and pending accepted clients independently.
- **Idle timeout:** frees workers when a client stops making read/write progress.
- **Hard connection lifetime:** prevents a slow client from keeping a worker forever by sending occasional bytes. The lifetime starts when a worker begins handling the connection; queued sockets are separately bounded by the queue capacity.
- **Byte limit and fixed buffer:** cap per-client echo work and avoid storing an unbounded request body.
- **Signal handling:** orderly shutdown stops new accepts and joins the worker pool.

### What is not implemented

- **No TLS:** bytes can be observed on the network.
- **No client authentication or authorization:** any reachable client can use the echo service.
- **No HTTP or application protocol validation:** the server cannot defend web routes, sessions, APIs, or application data.
- **No distributed denial-of-service protection:** local resource caps do not stop bandwidth saturation or protect a public endpoint.

Keep the server on loopback for local practice. If you bind to `0.0.0.0`, do so only in an isolated lab or behind deliberate network controls. For real sensitive services, use a maintained TLS implementation, certificate lifecycle management, authentication where appropriate, logging/monitoring, and infrastructure-level rate and network limits.

## 5. Docker

The image binds to `0.0.0.0` inside its container and runs as an unprivileged user. Publish it to host loopback for local learning:

```sh
docker build -t tcp-server .
docker run --rm -p 127.0.0.1:5050:5050 tcp-server
```

To change the port, pass matching server and Docker port options:

```sh
docker run --rm -p 127.0.0.1:9000:9000 tcp-server \
  --host 0.0.0.0 --port 9000
```

## 6. Further reading

- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html): TCP’s transport behavior and byte-stream model.
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html): a useful contrast with this raw TCP server.
- [OWASP Juice Shop](https://owasp.org/projects/juice-shop): intentionally vulnerable web application for authorized training.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/): structured web testing methodology.
- [Wireshark User’s Guide](https://www.wireshark.org/docs/wsug_html_chunked/): packet capture and protocol analysis documentation.

---

[Back to README](README.md)
