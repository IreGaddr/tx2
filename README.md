# TX-2

**A cross-platform isomorphic ECS framework for building applications with a unified world model.**

TX-2 is a complete ecosystem for building applications where the same Entity-Component-System world runs everywhere - web, native, CLI - with automatic synchronization, persistence, and time-travel debugging. One codebase, one world model, many views.

## Vision

Instead of separate state models for each platform, TX-2 uses a single ECS world:

- **Entities** represent everything: users, game objects, UI panels, sessions, agents, posts
- **Components** are pure data: `Position`, `Velocity`, `Health`, `UserProfile`, `Window`
- **Systems** are pure logic operating on queries of components

Different frontends are just **different renderers** of the same world:

- A native game renderer (wgpu/Vulkan) renders 3D scenes
- A web UI renderer (DOM/React) renders dashboards and HUDs
- A CLI renderer prints text from the same state
- A mobile app shows a different view of the same world

**One world, many cameras.**

## The Stack

TX-2 consists of five main components:

### 1. tx2-ecs (TypeScript/Node)

The web runtime with reactive rendering and SSR.

**Features:**
- ECS world implementation in TypeScript
- Reactive components + systems
- Server-side rendering + hydration
- DOM rendering
- Network sync with delta compression
- Rate limiting

**Status:** Production-ready
- Repository: https://github.com/IreGaddr/tx2-ecs
- Used for web dashboards, agent IDEs, collaborative tools

### 2. tx2-core (Rust) [![Crates.io](https://img.shields.io/crates/v/tx2-core.svg)](https://crates.io/crates/tx2-core)

The native engine for desktop and high-performance applications.

**Features:**
- Type-safe ECS with compile-time guarantees
- GPU-accelerated rendering via wgpu
- Cross-platform windowing (Windows, macOS, Linux)
- Render batching and instancing
- System scheduling
- World serialization

**Installation:**
```bash
cargo add tx2-core
```

**Example:**
```rust
use tx2_core::{World, Component};
use serde::{Serialize, Deserialize};

#[derive(Component, Serialize, Deserialize, Clone)]
struct Position { x: f32, y: f32 }

let mut world = World::new();
world.register_component::<Position>();

let entity = world.create_entity();
world.add_component(entity, Position { x: 10.0, y: 20.0 });
```

**Repository:** https://github.com/IreGaddr/tx2-core

### 3. tx2-link (Rust) [![Crates.io](https://img.shields.io/crates/v/tx2-link.svg)](https://crates.io/crates/tx2-link)

The bridge protocol for syncing worlds between runtimes.

**Features:**
- Field-level delta compression (1171× benchmarked)
- Multiple serialization formats (MessagePack, Bincode, JSON)
- Transport abstractions (WebSocket, IPC, stdio)
- Rate limiting (token bucket, sliding window)
- Schema versioning
- Debug mode with JSON logging

**Installation:**
```bash
cargo add tx2-link
```

**Example:**
```rust
use tx2_link::DeltaCompressor;

let mut compressor = DeltaCompressor::new();
let delta = compressor.create_delta(current_snapshot);

// Delta is 1171× smaller than full snapshot
// 1.2MB → 1KB for 10% entity churn
```

**Repository:** https://github.com/IreGaddr/tx2-link

### 4. tx2-pack (Rust) [![Crates.io](https://img.shields.io/crates/v/tx2-pack.svg)](https://crates.io/crates/tx2-pack)

Binary world snapshot format for persistence and time-travel.

**Features:**
- Struct-of-arrays layout for cache efficiency
- Compression (Zstd, LZ4)
- AES-256-GCM encryption
- Checkpoint system with parent tracking
- Replay engine (forward/backward/seek)
- Time-travel with time-based indexing
- SHA-256 checksums

**Installation:**
```bash
cargo add tx2-pack
```

**Example:**
```rust
use tx2_pack::{SnapshotWriter, CheckpointManager};

// Save checkpoint
let writer = SnapshotWriter::new()
    .with_compression(CompressionCodec::zstd_default());
writer.write_to_file(&snapshot, "save.tx2pack")?;

// Time-travel replay
let mut replay = ReplayEngine::new();
replay.load_from_manager(&mut manager)?;
replay.next(); // Step forward
replay.previous(); // Step backward
```

**Repository:** https://github.com/IreGaddr/tx2-pack

### 5. tx2-query (Rust) [![Crates.io](https://img.shields.io/crates/v/tx2-query.svg)](https://crates.io/crates/tx2-query)

SQL analytics layer for querying ECS data with standard SQL tools.

**Features:**
- One-way ECS → SQL synchronization
- Automatic component → table schema generation
- PostgreSQL and SQLite backends
- Incremental change tracking with batching
- Query builder API for ergonomic SQL construction
- Aggregate functions and complex queries
- External BI tool integration

**Installation:**
```bash
cargo add tx2-query
```

**Example:**
```rust
use tx2_query::prelude::*;

// Register component schema
let mut schema_gen = SchemaGenerator::new();
schema_gen.register::<Player>(
    "Player",
    vec![
        ("name", SqlType::Text, false),
        ("score", SqlType::Integer, false),
    ],
)?;

// Connect to database
let backend = SqliteBackend::memory().await?;
let sync = QuerySync::new(backend, schema_gen);
sync.initialize_schema().await?;

// Track ECS changes
sync.track_component_change(entity_id, type_id, "Player", data).await?;
sync.flush().await?;

// Query with builder
let query = SelectBuilder::new("Player")
    .select(vec!["name", "score"])
    .where_gt("score", json!(1000))
    .order_desc("score")
    .limit(10)
    .build()?;

let results = sync.query(&query).await?;
```

**Use Cases:**
- Analytics dashboards with SQL queries
- BI tool integration (Metabase, Grafana, Tableau)
- Complex reporting on ECS data
- Leaderboards and statistics
- Historical data analysis

**Repository:** https://github.com/IreGaddr/tx2-query

### 6. tx2-cli (Rust) [![Crates.io](https://img.shields.io/crates/v/tx2-cli.svg)](https://crates.io/crates/tx2-cli)

Command-line interface for inspecting, debugging, and managing TX-2 applications.

**Features:**
- **Snapshot Management**: List, inspect, export, diff, replay, and validate snapshots
- **SQL Analytics**: Execute queries against SQLite, PostgreSQL, and DuckDB databases
- **Live Connection**: Connect to running applications with REPL and TUI modes
- **Schema Tools**: Generate, validate, diff, and migrate database schemas
- **Development Tools**: Generate test data, benchmark, profile, and fuzz test
- **Network Debugging**: Monitor, dump, replay, and analyze network traffic
- **Project Scaffolding**: Create new TX-2 projects from templates
- **TUI Mode**: Full-featured terminal UI with ratatui for visual world inspection
- **Multiple Output Formats**: Table, JSON, CSV, YAML

**Installation:**
```bash
cargo install tx2-cli
```

**Example Usage:**
```bash
# Connect to running application with TUI
tx2 connect ws://localhost:8080 --tui

# Query ECS data with SQL
tx2 query --db sqlite://game.db "SELECT * FROM Player WHERE score > 1000"

# Interactive REPL mode
tx2 query --db duckdb://analytics.db --interactive

# Inspect snapshots
tx2 snapshot list ./saves
tx2 snapshot diff save_001.snap save_002.snap --visual

# Monitor network traffic
tx2 network monitor ws://localhost:8080

# Create new project
tx2 new my-game --template game
```

**TUI Mode:**
```
┌─────────────────────────────────────────────────────────────┐
│ TX-2 World Inspector - ws://localhost:8080                  │
├──────────────────┬──────────────────────────────────────────┤
│  Entities        │  Component Inspector                     │
│  > Entity_0      │  Entity: Entity_0                        │
│    Entity_1      │  Components:                             │
│    Entity_2      │    Position: x: 0.0, y: 0.0              │
│    ...           │    Velocity: dx: 0.00, dy: 1.00          │
│                  │    Health: current: 100, max: 100        │
├──────────────────┴──────────────────────────────────────────┤
│ [q] Quit  [↑↓/jk] Navigate  [r] Refresh                    │
└─────────────────────────────────────────────────────────────┘
```

**Use Cases:**
- Live debugging of running applications
- Post-mortem analysis with snapshot inspection
- Analytics pipeline with SQL queries
- Time-travel debugging with snapshot replay
- Performance benchmarking and profiling
- Network traffic analysis

**Repository:** https://github.com/IreGaddr/tx2-cli

## How It All Fits Together

```
┌─────────────────────────────────────────────────────────────┐
│                        Your Application                      │
│  (Game, Agent IDE, Social App, Simulation, Dashboard)       │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼──────────────────────┐
        │                     │                      │
        ▼                     ▼                      ▼
   ┌─────────┐          ┌─────────┐          ┌────────────┐
   │ Web UI  │          │ Native  │          │  tx2-cli   │
   │(tx2-ecs)│          │(tx2-core)│         │ REPL / TUI │
   │  DOM    │          │  wgpu   │          │   Debug    │
   └─────────┘          └─────────┘          └────────────┘
        │                     │                      │
        │                     │                      │
        └──────────tx2-link (sync)───────────────────┘
                          │
                          │
                ┌─────────┼─────────┐
                │         │         │
                ▼         ▼         ▼
          ┌──────────┐ ┌────────┐ ┌──────────┐
          │ Network  │ │  Disk  │ │   SQL    │
          │WebSocket │ │tx2-pack│ │tx2-query │
          │   IPC    │ │Snapshot│ │Analytics │
          └──────────┘ └────────┘ └─────┬────┘
                 ▲                       │
                 │                       ▼
           ┌─────────┐            ┌──────────┐
           │ tx2-cli │            │PostgreSQL│
           │ Network │            │  SQLite  │
           │ Monitor │            │  DuckDB  │
           └─────────┘            │BI Tools  │
                                  └──────────┘
```

### Communication Flow

1. **Server ↔ Browser**
   - tx2-core (Rust server) ↔ tx2-ecs (browser)
   - Via tx2-link over WebSocket
   - Delta compressed updates

2. **Native ↔ Webview**
   - tx2-core (Rust) ↔ tx2-ecs (embedded webview)
   - Via tx2-link over IPC
   - For hybrid desktop apps with web UI

3. **Process ↔ CLI**
   - tx2-core (server) ↔ CLI tools
   - Via tx2-link over stdio pipes
   - For debugging and scripting

4. **Persistence**
   - Any runtime → tx2-pack
   - Save/load checkpoints
   - Time-travel replay

5. **Analytics**
   - tx2-core → tx2-query → SQL databases
   - One-way ECS synchronization
   - BI tools and dashboards

## Use Cases

### 1. Multiplayer Games

**Server (tx2-core):**
- Authoritative game simulation
- Physics, AI, combat systems
- Persists to tx2-pack for save games

**Client (tx2-core or tx2-ecs):**
- 3D rendering with wgpu
- Receives deltas via tx2-link
- Interpolates and predicts

**Web Dashboard (tx2-ecs):**
- Admin panel showing live game state
- Same world, different view

**Analytics (tx2-query):**
- Player statistics and leaderboards
- Game balance metrics in SQL
- BI dashboards (Grafana, Metabase)

### 2. Agent IDEs

**Server (tx2-core):**
- Agent execution environment
- File system, tools, models
- Session persistence with tx2-pack

**Web UI (tx2-ecs):**
- Code editor, chat, file browser
- All UI state in the world
- Synchronized via tx2-link

**Time-Travel:**
- Replay agent sessions
- Fork from any point
- Debug decisions

**Analytics (tx2-query):**
- Agent performance metrics
- Token usage tracking
- Session analytics and reporting

### 3. Collaborative Apps

**Server (tx2-core):**
- Authoritative state
- Multi-user sessions
- Real-time sync via tx2-link

**Web Clients (tx2-ecs):**
- Reactive UI updates
- Offline support
- Conflict resolution

**Persistence:**
- Auto-save with tx2-pack
- Version history
- Undo/redo via checkpoints

### 4. Simulations

**Core (tx2-core):**
- High-performance simulation
- Thousands of entities
- Parallel system execution

**Visualization:**
- 3D view (tx2-core + wgpu)
- Web dashboard (tx2-ecs)
- Data export (CLI)

**Analysis:**
- Record entire simulation with tx2-pack
- Replay at any speed
- Fork and explore alternate timelines

**Analytics (tx2-query):**
- Aggregate statistics over simulation runs
- Export results to SQL for analysis
- Time-series data in PostgreSQL

## Quick Start

### Rust Native App

```rust
use tx2_core::{World, Component, App};
use serde::{Serialize, Deserialize};

#[derive(Component, Serialize, Deserialize, Clone)]
struct Position { x: f32, y: f32 }

#[derive(Component, Serialize, Deserialize, Clone)]
struct Velocity { dx: f32, dy: f32 }

fn main() -> anyhow::Result<()> {
    let mut app = App::new("My Game", 800, 600)?;

    app.world.register_component::<Position>();
    app.world.register_component::<Velocity>();

    // Spawn entity
    let entity = app.world.create_entity();
    app.world.add_component(entity, Position { x: 0.0, y: 0.0 });
    app.world.add_component(entity, Velocity { dx: 1.0, dy: 0.5 });

    app.run(|world, delta_time| {
        // Update systems
        for (entity, (pos, vel)) in world.query::<(&mut Position, &Velocity)>() {
            pos.x += vel.dx * delta_time;
            pos.y += vel.dy * delta_time;
        }
    });

    Ok(())
}
```

### Sync Over Network

```rust
use tx2_link::{DeltaCompressor, BinarySerializer, BinaryFormat};
use tx2_core::World;

// Server
let mut compressor = DeltaCompressor::new();
let serializer = BinarySerializer::new(BinaryFormat::MessagePack);

loop {
    // Generate delta
    let snapshot = world.create_snapshot();
    let delta = compressor.create_delta(snapshot);

    // Serialize and send
    let bytes = serializer.serialize_delta(&delta)?;
    transport.send(&bytes).await?;
}

// Client
loop {
    let bytes = transport.receive().await?;
    let delta = serializer.deserialize_delta(&bytes)?;

    // Apply to local world
    world.apply_delta(&delta)?;
}
```

### Save/Load with Checkpoints

```rust
use tx2_pack::{CheckpointManager, SnapshotWriter};

// Save checkpoint
let mut manager = CheckpointManager::new("./saves")?;
let snapshot = world.create_snapshot();
manager.create_checkpoint("save-001".to_string(), snapshot)?;

// Load checkpoint
let checkpoint = manager.load_checkpoint("save-001")?;
world.restore_from_snapshot(&checkpoint.snapshot)?;

// Time-travel replay
let mut replay = ReplayEngine::new();
replay.load_from_manager(&mut manager)?;

replay.next();      // Step forward
replay.previous();  // Step backward
replay.seek(10)?;   // Jump to checkpoint 10
```

## Performance

### Delta Compression (tx2-link)

Benchmarked with 10,000 entities, 10% churn rate:

| Metric | Value |
|--------|-------|
| Full snapshot | 1,232,875 bytes |
| Delta | 1,052 bytes |
| **Compression ratio** | **1171×** |
| Delta generation | 2ms |
| Delta application | 1.5ms |

### Serialization (tx2-link)

| Format | Serialize | Deserialize | Size |
|--------|-----------|-------------|------|
| MessagePack | 180µs | 250µs | 1.05MB |
| Bincode | 140µs | 195µs | 1.12MB |
| JSON | 420µs | 350µs | 2.28MB |

### Rate Limiting (tx2-link)

- **Check throughput**: 357k checks/sec
- **Overhead**: ~3µs per check
- **Enforcement**: 1k msg/sec cap maintained

## Debug Mode

All TX-2 Rust crates support debug mode for transparent protocol inspection:

```bash
# JSON pretty-print all messages
TX2_DEBUG=1 cargo run

# Human-readable traces with timing
TX2_TRACE=1 cargo run

# Both
TX2_DEBUG=1 TX2_TRACE=1 cargo run
```

Output:
```
[TX2-LINK] Delta Summary:
  Timestamp: 2.0 (base: 1.0)
  Total changes: 5
  + 1 entities added
  ~ 2 components modified

[TX2-LINK] Delta compression: 1232875 bytes → 1052 bytes (1171.79×) in 2134µs
```

Makes binary protocols "vibe coding friendly" - see exactly what's happening on the wire without packet capture tools.

## Architecture Principles

### 1. World-First Design

The ECS world is the source of truth. Everything else (databases, files, UI state) is derived.

- **No ORM**: The world is the model
- **No separate state**: UI state lives in components
- **No impedance mismatch**: Same structure everywhere

### 2. Isomorphic State

The same component definitions work in Rust and TypeScript.

```rust
// Rust
#[derive(Component, Serialize, Deserialize)]
struct Position { x: f32, y: f32 }
```

```typescript
// TypeScript
interface Position {
  x: number
  y: number
}
```

tx2-link handles the synchronization.

### 3. Pure ECS

Components are data, systems are logic, strictly separated.

- **No component methods**: Components are POD structs
- **No inheritance**: Composition over inheritance
- **No hidden state**: Everything in the world is visible

### 4. Deterministic Simulation

Systems execute in defined order with fixed timestep.

- **Reproducible**: Same inputs = same outputs
- **Replayable**: Record and replay entire sessions
- **Testable**: Snapshot state at any point

## Development Status

| Component | Status | Version | Repository |
|-----------|--------|---------|------------|
| **tx2-ecs** | Production | - | https://github.com/IreGaddr/tx2-ecs |
| **tx2-core** | Alpha | 0.1.0 | https://github.com/IreGaddr/tx2-core |
| **tx2-link** | Alpha | 0.1.0 | https://github.com/IreGaddr/tx2-link |
| **tx2-pack** | Alpha | 0.1.0 | https://github.com/IreGaddr/tx2-pack |
| **tx2-query** | Alpha | 0.1.0 | https://github.com/IreGaddr/tx2-query |

### Roadmap

- [ ] WASM builds for tx2-core (run in browser)
- [ ] Conflict-free replicated data types (CRDTs) for offline sync
- [ ] Incremental snapshots (only changed archetypes)
- [ ] Compression for tx2-link deltas (zstd/lz4)
- [ ] Encryption for tx2-link streams
- [ ] TypeScript bindings for tx2-pack (WASM)
- [ ] Hot-reload system definitions
- [ ] Distributed systems (multi-server simulation)

## Examples

Check each repository for examples:

- **tx2-core**: `examples/hello_window.rs` - Basic windowing and rendering
- **tx2-link**: Benchmarks showing delta compression in action
- **tx2-pack**: Tests demonstrating checkpoint/replay

## Community

- **Issues**: File issues on individual component repositories
- **Discussions**: Use GitHub Discussions on the main repos
- **Contributing**: Pull requests welcome!

## Philosophy

TX-2 is built on the belief that:

1. **State should be unified**, not scattered across databases, caches, and UI frameworks
2. **Networking is just rendering to a different output** (the wire instead of the screen)
3. **Time-travel should be built in**, not bolted on
4. **The same code should run everywhere**, with platform-specific renderers

This makes building complex applications simpler: you model your domain once as entities and components, write systems that operate on them, and everything else (UI, persistence, networking, debugging) falls out naturally.

## License

All TX-2 components are licensed under the MIT License.

## Credits

TX-2 started as a TypeScript ECS web framework and evolved into a complete cross-platform ecosystem. Built with Rust, TypeScript, wgpu, and a lot of delta compression.

---

**One world, many views. Build once, run everywhere.**
