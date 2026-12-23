# KV-Store

**A lightweight in-memory key-value server written in modern C++.**

KV-Store is an experimental Redis-compatible key-value storage project built from scratch in C++20. Its primary goal is to explore the engineering principles behind networked storage systems: TCP communication, protocol parsing, command execution, memory management, and performance optimization.

The project is being developed incrementally, with an emphasis on correctness, modular architecture, testing, and performance measurement.

---

## Overview

KV-Store provides a simple in-memory key-value interface over TCP using a subset of the Redis Serialization Protocol (RESP).

It currently supports:

| Command | Description |
|---|---|
| `PING` | Check server availability |
| `SET key value` | Store a string value |
| `GET key` | Retrieve a value by key |
| `DEL key [key ...]` | Delete one or more keys |

The storage engine is based on `std::unordered_map`.

### Example

Connect using `redis-cli`:

```bash
redis-cli -p 6380
```

Execute commands:

```text
127.0.0.1:6380> PING
PONG

127.0.0.1:6380> SET user Alice
OK

127.0.0.1:6380> GET user
"Alice"

127.0.0.1:6380> DEL user
(integer) 1

127.0.0.1:6380> GET user
(nil)
```

---

## Architecture

The project follows a layered architecture that separates networking, protocol parsing, command execution, and data storage.

```text
                   TCP Client
                       |
                       v
                  TCP Server
                       |
                       v
                   Connection
                       |
                       v
                   RESP Parser
                       |
                       v
                Command Processor
                       |
                       v
                    Service
                       |
                       v
                    Storage
                       |
                       v
                 unordered_map
```

### Components

| Component | Responsibility |
|---|---|
| `TCPServer` | Creates the listening socket and accepts client connections |
| `Connection` | Handles client communication, receives data and sends responses |
| `Socket` | RAII wrapper responsible for socket resource ownership |
| `RESPParser` | Incrementally parses incoming RESP messages |
| `CommandProcessor` | Validates and dispatches supported commands |
| `Service` | Provides an interface between command execution and storage |
| `Storage` | Implements the in-memory key-value data structure |

### Networking

The server uses the Linux TCP socket API.

The connection layer handles TCP as a byte stream rather than assuming that each `recv()` call contains exactly one complete command.

The implementation includes:

- RAII-based socket ownership.
- Handling of interrupted system calls (`EINTR`).
- Partial write handling.
- Support for fragmented requests.
- Processing of multiple commands received in a single buffer.
- Graceful handling of client disconnections and protocol errors.

The current server uses a **single-threaded, blocking connection model**. A connected client is serviced before the server proceeds to accept another connection.

### Protocol parsing

The RESP parser is designed to process incomplete input incrementally.

It maintains parsing state between received chunks and distinguishes three outcomes:

- `COMPLETE` — a complete command has been parsed.
- `INCOMPLETE` — more input is required.
- `ERROR` — the input violates the supported protocol format.

Basic input limits are defined to constrain array length, payload size, and command size.

The current implementation supports arrays of bulk strings, which is sufficient for the implemented command set. It does not aim to provide full RESP2 compatibility yet.

---

## Technology Stack

- **Language:** C++20
- **Build system:** CMake
- **Networking:** Linux TCP sockets
- **Protocol:** RESP subset
- **Storage:** `std::unordered_map`
- **Testing:** GoogleTest
- **Performance testing:** memtier_benchmark
- **Profiling:** Linux perf

---

## Build and Run

### Requirements

- Linux
- C++20-compatible compiler
- CMake 3.20 or newer
- GoogleTest

### Build

Clone the repository:

```bash
git clone https://github.com/zhiraslan/kv-store.git
cd kv-store
```

Configure a Release build:

```bash
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
```

Compile:

```bash
cmake --build build-release
```

### Run the server

```bash
./build-release/kvstore
```

By default, the server listens on:

```text
127.0.0.1:6380
```

### Run tests

```bash
./build-release/kvtests
```

Or use CTest:

```bash
ctest --test-dir build-release --output-on-failure
```

---

## Testing

The project includes unit tests covering the main components:

- Storage operations.
- Service behavior.
- RESP parsing.
- Command processing.
- Connection handling.

The tests are built with GoogleTest.

---

## Performance

Performance is an active area of development.

Initial local measurements have been collected using `memtier_benchmark` with Redis as a reference implementation.

Preliminary GET throughput:

| Configuration | KV-Store | Redis |
|---|---:|---:|
| 1 client, pipeline 1 | ~7.6K ops/sec | ~10.3K ops/sec |
| 1 client, pipeline 16 | ~94.5K ops/sec | ~133.3K ops/sec |

Test parameters:

- 1 client.
- 1 benchmark thread.
- 64-byte values.
- 100,000 requests.
- GET-only workload.
- Local TCP connections.

These numbers represent initial development measurements, not production benchmarks. More controlled runs, profiling, and optimization are required before drawing broader performance conclusions.

The project uses `perf` to investigate CPU utilization and identify potential bottlenecks.

---

## Development Direction

The project is evolving towards a more capable and efficient storage engine.

Areas of planned development include:

- [ ] Improve protocol parser and connection handling.
- [ ] Expand automated and integration test coverage.
- [ ] Profile CPU usage and identify performance bottlenecks.
- [ ] Reduce unnecessary memory allocations and data copying.
- [ ] Improve network I/O efficiency.
- [ ] Introduce non-blocking I/O using `epoll`.
- [ ] Develop a concurrent request-processing architecture.
- [ ] Explore custom hash-table implementations.
- [ ] Add data expiration (TTL).
- [ ] Explore persistence and recovery mechanisms.
- [ ] Investigate replication and distributed storage.

The development process prioritizes correctness and measurable improvements over premature optimization.

---

## Project Status

KV-Store is an experimental project under active development.

It is intended for systems programming exploration and engineering research. It is not currently designed as a production-ready database or a drop-in replacement for Redis.

The long-term objective is to develop a high-performance, reliable, and scalable in-memory key-value storage system while gaining a deeper understanding of database and distributed systems internals.

---

## License

No license has been specified yet.
