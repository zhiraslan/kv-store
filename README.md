# KV-Store

A key-value storage server written from scratch in C++20.

The project focuses on building a storage system with an emphasis on performance, reliability, and efficient resource utilization.

The current implementation provides basic key-value operations (SET, GET, DEL, PING) over TCP and supports a subset of the Redis Serialization Protocol (RESP).

The architecture is being developed with a long-term focus on scalability, predictable performance, and the engineering challenges involved in building high-performance storage infrastruct

## Features

- TCP server built on Linux sockets.
- Incremental RESP parser supporting fragmented and pipelined requests.
- Basic commands: `PING`, `SET`, `GET`, `DEL`.
- In-memory storage based on `std::unordered_map`.
- RAII-based socket management.
- Handling of partial TCP reads and writes.
- Unit and component tests using GoogleTest.

## Architecture

```text
TCP Client
    |
    v
TCPServer
    |
    v
Connection
    |
    v
RESPParser
    |
    v
CommandProcessor
    |
    v
Service
    |
    v
Storage
    |
    v
std::unordered_map
```

### Components

- **TCPServer** — accepts incoming TCP connections.
- **Connection** — manages client communication and input/output data.
- **RESPParser** — incrementally parses RESP requests.
- **CommandProcessor** — dispatches commands to their handlers.
- **Service** — provides the storage service interface.
- **Storage** — stores key-value pairs in memory.

## Networking and Protocol

The server uses TCP sockets and handles the fact that TCP is a byte stream rather than a message-oriented protocol.

The implementation accounts for:

- Partial reads and writes.
- Multiple commands received in a single TCP read.
- Commands fragmented across multiple reads.
- Connection termination.
- Pipelined requests.

The parser currently supports RESP arrays containing bulk strings. It is a subset of RESP, not a complete Redis protocol implementation.

### Current limitations

- Single-threaded, blocking connection handling.
- No persistent storage.
- No replication.
- No transactions or MVCC.
- No TTL or expiration mechanism.
- No non-blocking I/O or `epoll` integration.
- Limited RESP compatibility.

## Technology Stack

- C++20
- Linux TCP sockets
- CMake
- GoogleTest
- RESP protocol subset
- `std::unordered_map`
- `memtier_benchmark`
- Linux `perf`

## Build

```bash
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release
```

## Run

```bash
./build-release/kvstore
```

The server listens on port `6380`.

## Tests

Run the test suite:

```bash
./build-release/kvtests
```

The tests cover:

- Storage operations.
- Service behavior.
- RESP parsing.
- Command processing.
- Connection handling.

## Performance Benchmarks

Initial performance measurements were collected using `memtier_benchmark` on a local Debian environment.

The comparison includes:

- KV-Store
- Redis
- Memcached

### Benchmark configuration

- 64-byte values.
- 100,000 requests per client.
- 100% GET hit rate for read benchmarks.
- One client and one benchmark thread for single-thread tests.
- Pipeline sizes: 1 and 16.
- Release builds.

Memcached was tested using the `memcache_text` protocol, while KV-Store and Redis used the Redis-compatible RESP protocol.

### GET throughput — Pipeline 1

| System | Throughput |
|---|---:|
| KV-Store | 7,592 ops/sec |
| Redis | 10,288 ops/sec |
| Memcached | 10,910 ops/sec |

### GET throughput — Pipeline 16

| System | Threads | Throughput |
|---|---:|---:|
| KV-Store | 1 | 94,512 ops/sec |
| Redis | 1 | 133,268 ops/sec |
| Memcached | 1 | 141,246 ops/sec |
| Memcached | 4 | 836,323 ops/sec |

### Latency — Pipeline 1

| System | Average | p50 | p99 |
|---|---:|---:|---:|
| KV-Store | 0.129 ms | 0.123 ms | 0.287 ms |
| Redis | 0.097 ms | 0.095 ms | 0.167 ms |
| Memcached | 0.089 ms | 0.087 ms | 0.143 ms |

### Latency — Pipeline 16

| System | Average | p50 | p99 |
|---|---:|---:|---:|
| KV-Store | 0.163 ms | 0.143 ms | 0.455 ms |
| Redis | 0.115 ms | 0.111 ms | 0.191 ms |
| Memcached (1 thread) | 0.105 ms | 0.103 ms | 0.167 ms |
| Memcached (4 threads) | 0.067 ms | 0.063 ms | 0.215 ms |

### Observations

- Pipelining significantly increases throughput for all three systems.
- Memcached achieved approximately 141K GET ops/sec with one benchmark thread and 836K ops/sec with four.
- The four-thread Memcached result demonstrates the performance potential of parallel request processing.
- KV-Store currently uses a single-threaded blocking architecture, so its scalability under concurrent workloads remains limited.
- The four-thread Memcached benchmark used four connections and 400,000 total requests, while the single-thread runs used one connection and 100,000 requests.

These are preliminary local measurements, not controlled or publication-grade benchmarks. Results depend on hardware, software versions, protocol overhead, workload, and system configuration. They should not be interpreted as universal performance figures for Redis or Memcached.

## Development Roadmap

- [x] TCP server and connection handling
- [x] RESP parser
- [x] Basic key-value commands
- [x] In-memory storage
- [x] Unit and component tests
- [x] Initial performance benchmarks
- [x] Comparison with Redis and Memcached
- [ ] CPU profiling and hotspot identification
- [ ] Reduce unnecessary allocations and copies
- [ ] TCP integration and stress tests
- [ ] Non-blocking I/O with `epoll`
- [ ] Multi-threaded architecture
- [ ] Sharded storage
- [ ] Custom hash table experiments
- [ ] TTL and expiration
- [ ] Persistent storage
- [ ] Replication

## Project Status

KV-Store is an ongoing systems programming project.

The main objective is to progressively develop a deeper understanding of high-performance C++ infrastructure, networking, memory management, concurrency, and storage systems.

The implementation is intentionally evolving: performance improvements and architectural changes are guided by profiling, benchmarking, and correctness testing.
