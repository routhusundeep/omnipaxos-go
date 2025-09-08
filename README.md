# OmniPaxos-Go: Distributed Systems Implementation

A comprehensive implementation of distributed systems protocols and algorithms in Go, featuring OmniPaxos consensus, fault-tolerant key-value stores, and sharded architectures.

## 🚀 Overview

This project demonstrates advanced distributed systems concepts through practical implementations:

- **OmniPaxos Consensus Protocol**: A replicated state machine protocol ensuring fault tolerance and consistency
- **Fault-Tolerant Key-Value Store**: Linearizable distributed storage with automatic failover
- **Sharded Architecture**: Horizontally scalable key-value service with dynamic reconfiguration

## 🏗️ Architecture

### Core Components

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client Apps   │    │   Shard KV      │    │ Shard Controller│
│                 │    │                 │    │                 │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌─────────────┴─────────────┐
                    │      OmniPaxos            │
                    │   Consensus Protocol      │
                    └────────────────────────────┘
```

### Key Features

- **🔄 Consensus**: OmniPaxos protocol with leader election and log replication
- **💾 Persistence**: Fault-tolerant state persistence across failures
- **⚡ Concurrency**: Future-based async operations with timeout handling
- **🌐 Networking**: Custom RPC framework with failure simulation
- **📊 Sharding**: Dynamic shard rebalancing and migration
- **🛡️ Fault Tolerance**: Majority-based consensus with network partition handling

## 📁 Project Structure

```
├── a1-futures/          # Concurrent programming with Futures
├── a2-omnipaxos/        # OmniPaxos consensus protocol
├── a3-kvpaxos/          # Fault-tolerant key-value store
├── a3b-sharding/        # Sharded key-value service
├── labrpc/              # Custom RPC framework
└── labgob/              # Binary serialization utilities
```

## 🛠️ Technologies Used

- **Go**: Primary implementation language
- **RPC**: Custom distributed communication protocol
- **Consensus**: OmniPaxos algorithm implementation
- **Concurrency**: Goroutines, channels, and synchronization primitives
- **Testing**: Comprehensive test suites with failure simulation

## 🚦 Getting Started

### Prerequisites

- Go 1.22.0 or later
- Understanding of distributed systems concepts

### Running the Tests

```bash
# Test OmniPaxos consensus protocol
cd a2-omnipaxos
go test -race

# Test fault-tolerant key-value store
cd a3-kvpaxos
go test -race

# Test sharded architecture
cd a3b-sharding/shardctrler
go test
cd ../shardkv
go test
```

### Example Usage

```go
// Create OmniPaxos instance
rf := omnipaxos.Make(peers, me, persister, applyCh)

// Propose a command
index, ballot, isLeader := rf.Proposal(command)

// Check current state
ballot, isLeader := rf.GetState()
```

## 🧪 Testing

The project includes comprehensive test suites that simulate:
- Network failures and partitions
- Server crashes and recovery
- Concurrent operations
- Configuration changes
- Performance benchmarks

Run tests with race detection:
```bash
go test -race -v
```

## 📈 Performance

- **Throughput**: Optimized for high-concurrency scenarios
- **Latency**: Sub-millisecond consensus decisions
- **Fault Tolerance**: Continues operation with minority failures
- **Scalability**: Horizontal scaling through sharding

## 🔬 Research Background

This implementation is based on the [OmniPaxos paper](https://dl.acm.org/doi/pdf/10.1145/3552326.3587441), providing a practical demonstration of modern consensus algorithms and distributed systems design patterns.

## 📝 License

This project is for educational and research purposes, demonstrating distributed systems concepts and implementations.

---

*Built with ❤️ using Go and distributed systems principles*
