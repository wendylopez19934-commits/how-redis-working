# How Redis Works — Wiki

## Table of Contents

1. [What is Redis?](#what-is-redis)
2. [Core Architecture](#core-architecture)
3. [Data Structures](#data-structures)
4. [How Redis Stores Data](#how-redis-stores-data)
5. [Persistence](#persistence)
6. [Replication](#replication)
7. [Common Use Cases](#common-use-cases)
8. [Working Examples](#working-examples)
9. [Performance Characteristics](#performance-characteristics)

---

## What is Redis?

**Redis** (Remote Dictionary Server) is an open-source, in-memory data structure store. It is used as a database, cache, message broker, and streaming engine.

Key facts:
- All data lives **in RAM** — reads and writes are in the microsecond range
- Single-threaded command execution — no race conditions on individual commands
- Supports **persistence** to disk (optional)
- Supports **replication** and **clustering**

---

## Core Architecture

```
Client (your app)
      │
      │  TCP (default port 6379)
      ▼
┌─────────────────────────────────┐
│            Redis Server         │
│                                 │
│  ┌──────────────────────────┐   │
│  │   Event Loop (single-   │   │
│  │   threaded I/O dispatch) │   │
│  └──────────┬───────────────┘   │
│             │                   │
│  ┌──────────▼───────────────┐   │
│  │   Command Processor      │   │
│  │  (parses RESP protocol)  │   │
│  └──────────┬───────────────┘   │
│             │                   │
│  ┌──────────▼───────────────┐   │
│  │   In-Memory Data Store   │   │
│  │   (hash table of keys)   │   │
│  └──────────────────────────┘   │
│                                 │
│  ┌──────────────────────────┐   │
│  │  Persistence Layer       │   │
│  │  (RDB snapshots / AOF)   │   │
│  └──────────────────────────┘   │
└─────────────────────────────────┘
```

### The Event Loop

Redis uses a **non-blocking I/O event loop** (powered by `ae`, a custom event library). The loop:
1. Accepts new client connections
2. Reads incoming commands
3. Executes the command **atomically** (no locking needed — single thread)
4. Writes the response back to the client

---

## Data Structures

Redis is not a plain key-value store. Every key maps to one of several **typed values**:

| Type | Description | Example Use |
|------|-------------|-------------|
| **String** | Binary-safe string (max 512 MB) | Counters, cached HTML, session tokens |
| **List** | Linked list of strings | Queues, activity feeds |
| **Hash** | Map of field → value | User profiles, objects |
| **Set** | Unordered unique strings | Tags, unique visitors |
| **Sorted Set** | Set with a float score per member | Leaderboards, rate limiters |
| **Bitmap** | Bit array over a String | Daily active user tracking |
| **HyperLogLog** | Probabilistic cardinality estimator | Unique count approximation |
| **Stream** | Append-only log with consumer groups | Event sourcing, message queues |

---

## How Redis Stores Data

Internally Redis uses a **global dictionary** (hash table) that maps every key to a `robj` (Redis Object). The hash table:
- Starts small and **rehashes** incrementally as it grows
- Uses **open addressing** with chaining for collisions
- Two tables exist during rehashing so the server stays responsive

```
Global keyspace (database 0)
┌──────────────────────────────────┐
│  "user:1001" → Hash {name, age}  │
│  "session:abc" → String "token"  │
│  "scores" → Sorted Set           │
│  "queue:jobs" → List             │
└──────────────────────────────────┘
```

### Key Expiry

Every key can have a **TTL** (time to live). Redis uses two strategies together:

1. **Lazy expiry** — check TTL when the key is accessed; delete if expired
2. **Active expiry** — a background timer samples random keys and removes expired ones

---

## Persistence

Redis offers two durability mechanisms (can be used together):

### RDB (Redis Database Snapshot)

- Forks the process and writes a **point-in-time binary snapshot** to `dump.rdb`
- Fast restarts; small file size
- Data between snapshots can be lost on crash

```
Every 900 sec if ≥ 1 key changed  →  save
Every 300 sec if ≥ 10 keys changed →  save
Every  60 sec if ≥ 10000 changed   →  save
```

### AOF (Append-Only File)

- Logs every **write command** to `appendonly.aof` in text form
- `fsync` policy: `always`, `everysec` (default), or `no`
- On restart, Redis replays the log to reconstruct state
- `BGREWRITEAOF` compacts the log when it gets large

```
SET user:1001 "Alice"       ← written to AOF
INCR page:views             ← written to AOF
DEL session:abc             ← written to AOF
```

---

## Replication

Redis uses **async primary→replica replication**:

1. Replica connects and sends `PSYNC`
2. Primary sends an RDB snapshot (full sync on first connect)
3. Primary streams subsequent write commands to all replicas
4. Replicas apply commands in order, staying in sync

```
          WRITE
Client ──────────► Primary
                     │
          stream     ├──────► Replica 1
          of cmds    │
                     └──────► Replica 2
```

**Redis Sentinel** monitors primaries and orchestrates automatic failover.  
**Redis Cluster** shards data across multiple primaries using 16384 hash slots.

---

## Common Use Cases

### 1. Caching
Store expensive query results with a TTL so the database isn't hit on every request.

```
GET cache:product:42        # cache hit → return immediately
# (miss) → query DB → SET cache:product:42 <data> EX 300
```

### 2. Session Store
Web sessions are small JSON blobs that need fast random access.

```
SET session:<token> <json> EX 1800    # 30-minute TTL
GET session:<token>
DEL session:<token>                   # logout
```

### 3. Rate Limiting
Use atomic `INCR` + `EXPIRE` to count requests per sliding window.

```
INCR rate:user:1001:<minute>
EXPIRE rate:user:1001:<minute> 60
```

### 4. Pub/Sub Messaging
Decouple producers from consumers with channels.

```
SUBSCRIBE notifications:user:1001     # consumer
PUBLISH notifications:user:1001 "You have a new message"   # producer
```

### 5. Leaderboards
Sorted Sets keep scores ordered automatically.

```
ZADD leaderboard 9800 "alice"
ZADD leaderboard 11200 "bob"
ZREVRANGE leaderboard 0 9 WITHSCORES   # top 10
```

---

## Working Examples

### Python (redis-py)

```python
import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

# --- String ---
r.set("greeting", "Hello, Redis!", ex=60)
print(r.get("greeting"))          # Hello, Redis!

# --- Counter ---
r.incr("page:views")
r.incr("page:views")
print(r.get("page:views"))        # 2

# --- Hash (object) ---
r.hset("user:1", mapping={"name": "Alice", "age": "30"})
print(r.hgetall("user:1"))        # {'name': 'Alice', 'age': '30'}

# --- List (queue) ---
r.rpush("jobs", "send_email", "resize_image")
job = r.lpop("jobs")
print(job)                         # send_email

# --- Sorted Set (leaderboard) ---
r.zadd("scores", {"alice": 9800, "bob": 11200, "carol": 10500})
top = r.zrevrange("scores", 0, -1, withscores=True)
print(top)                         # [('bob', 11200.0), ('carol', 10500.0), ('alice', 9800.0)]

# --- TTL / expiry ---
r.set("temp", "expires soon", ex=10)
print(r.ttl("temp"))              # 10 (seconds)
```

### Node.js (ioredis)

```javascript
import Redis from "ioredis";

const redis = new Redis({ host: "localhost", port: 6379 });

// String
await redis.set("greeting", "Hello, Redis!", "EX", 60);
console.log(await redis.get("greeting")); // Hello, Redis!

// Atomic counter
await redis.incr("page:views");
await redis.incr("page:views");
console.log(await redis.get("page:views")); // 2

// Hash
await redis.hset("user:1", { name: "Alice", age: 30 });
console.log(await redis.hgetall("user:1")); // { name: 'Alice', age: '30' }

// Pipeline (batch commands in one round-trip)
const pipeline = redis.pipeline();
pipeline.set("a", 1);
pipeline.set("b", 2);
pipeline.get("a");
const results = await pipeline.exec();
console.log(results); // [[null, 'OK'], [null, 'OK'], [null, '1']]

await redis.quit();
```

### CLI (redis-cli)

```bash
# Connect
redis-cli -h localhost -p 6379

# Basic commands
SET name "Redis"
GET name                    # "Redis"

SETEX session:abc 1800 "user_data"   # set with 30-min TTL
TTL session:abc                       # remaining seconds

# List
RPUSH queue "task1" "task2"
LPOP queue                 # task1
LRANGE queue 0 -1          # remaining items

# Sorted Set
ZADD leaderboard 100 "alice" 200 "bob"
ZREVRANK leaderboard "bob"   # 0 (highest)

# Monitor live commands
MONITOR

# Info about the server
INFO memory
INFO replication
```

---

## Performance Characteristics

| Operation | Typical latency | Notes |
|-----------|----------------|-------|
| GET / SET | < 1 ms | Pure in-memory |
| HGETALL on large hash | 1–5 ms | Linear in field count |
| ZADD / ZRANGE | O(log N) | Skip list under the hood |
| Pipeline (100 cmds) | ~1 ms | Single round-trip |
| Pub/Sub delivery | < 1 ms | Fan-out is O(subscribers) |

### Why Redis is Fast

1. **No disk I/O on reads/writes** (data is in RAM)
2. **Simple data structures** optimized in C
3. **No thread context switching** (single-threaded command loop)
4. **RESP protocol** is minimal overhead
5. **Pipelining** batches multiple commands into one TCP round-trip

---

## Further Reading

- [Redis official documentation](https://redis.io/docs/)
- [Redis source code](https://github.com/redis/redis)
- [Redis University (free courses)](https://university.redis.com/)
