# Redwood — a Redis-compatible server in Go

**Timeline:** 14 days, 3–4 h/day (~50 h)
**Language:** Go 1.27
**Definition of done:** `valkey-cli -p 6380 SET k v` works, data survives `kill -9`,
and a replica syncs from a master — verified by scripts, not by claims.

---

## Ground rules

1. **Type every line yourself.** Use an AI to explain an error, review a diff, or
   quiz you. Never to generate a file you haven't read.
2. **Commit every day.** Small commits. The git history is part of the portfolio.
3. **Write the test before the fix** for every bug you hit. A bug you can't
   reproduce is a bug you don't understand.
4. **Never fake a number.** If a benchmark is bad, publish it and explain why.
5. **If a day slips, cut scope from the bottom of the stretch list — never skip a
   buffer day.**

---

## Target architecture

```
client (valkey-cli / redis-py / node-redis)
        |
        |  TCP, RESP2
        v
+----------------------------------------------+
|  listener  ->  per-connection handler        |
|                    |                         |
|              RESP reader --> dispatcher      |
|                                 |            |
|      +--------------------------+------+     |
|      |              |           |      |     |
|      v              v           v      v     |
|   store       AOF writer    replica  metrics |
|  (sharded)    (fsync)       fanout           |
|  + expiry                                    |
+----------------------------------------------+
        |                    |
     disk                 replicas
   (appendonly.aof)
```

### Packages

| Path | Responsibility |
|---|---|
| `cmd/redwood/main.go` | flags, wiring, graceful shutdown |
| `internal/resp` | RESP2 encode/decode — imports nothing internal |
| `internal/store` | key space, expiry, type dispatch |
| `internal/server` | listener, client lifecycle, dispatch |
| `internal/aof` | append, fsync policy, replay |
| `internal/repl` | handshake, full resync, propagation |
| `internal/command` | command table: name -> arity, flags, handler |

**Invariant:** `internal/resp` and `internal/store` must have zero knowledge of
networking. If either imports `net`, the abstraction is wrong.

**Why this matters:** the RESP parser and the store become trivially unit-testable
when they don't know sockets exist. Every hour spent keeping that boundary clean
pays back double during the crash-recovery and replication days.

---

## Day-by-day

### Day 1 — Socket to PONG

- `net.Listen` on `:6380`, accept loop, goroutine per client.
- `internal/resp` reader: parse `*N\r\n$len\r\n<bytes>\r\n` into `[]string`.
- Writer: encode simple string, error, integer, bulk string, array.
- Answer `PING` -> `+PONG`, `ECHO` -> bulk.

**Accept:** `valkey-cli -p 6380 PING` returns PONG. `ECHO hi` returns `"hi"`.
**Learn:** TCP is a byte stream, not messages. Framing is your problem.
**Test:** feed the parser a command split across two TCP segments.

### Day 2 — Command table, GET/SET/DEL

- `command` package: registry of handlers with arity checks and a `WRITE` flag.
- Concurrency-safe map (start with one `sync.RWMutex`; shard on Day 4).
- Unsupported command -> `-ERR unknown command`.
- `SIGINT`/`SIGTERM` -> stop accepting, drain in-flight, exit 0.

**Accept:** `valkey-cli` set/get/del round-trip; two concurrent sessions both
work; Ctrl-C exits cleanly with no goroutine leak (`go test -race`).
**Learn:** dispatch tables, arity validation, graceful shutdown.

### Day 3 — Expiry

- `SET k v PX n` / `EX n`; store an **absolute deadline**, never a duration.
- `TTL` / `PTTL` / `PERSIST`.
- **Lazy expiry** on read, **active expiry** via a background ticker sampling keys.

**Accept:** `SET k v PX 100` disappears on its own; `TTL` counts down correctly;
10k keys written with a 1 s TTL shows memory flat, not climbing.
**Learn:** why you need both strategies — lazy alone leaks, active alone burns CPU.

### Day 4 — Concurrency under load

- Shard the map: 64 shards, FNV-1a hash of the key, one mutex each.
- `INCR` / `DECR` (read-modify-write needs a write lock, not `RLock`).
- Run everything under `-race`. Write a load test: 100 goroutines hammering keys.

**Accept:** `go test -race ./...` clean; 100 concurrent clients, no panic, no lost
`INCR`.
**Learn:** lock granularity, why `RWMutex` isn't free, cache-line contention.

### Day 5 — Durability: AOF

- Append every write command as RESP to `appendonly.aof`.
- `--appendfsync always|everysec|no` as a flag.
- Replay the file at startup, **before** accepting connections.
- `BGREWRITEAOF` is stretch — skip today.

**Accept:** write 1000 keys, restart, all 1000 present. `always` vs `everysec`
measurably changes throughput — record both numbers.
**Learn:** the durability/latency tradeoff, and why the order
`write -> append -> fsync -> reply` matters.

### Day 6 — Crash recovery

- Truncated tail: a partial command at EOF must be **dropped**, not panic.
- Corrupt middle: stop replay, log, refuse to start (fail loud).
- Write `scripts/crash_test.sh`: spawn server, write N keys, `kill -9`, restart,
  count keys.

**Accept:** the script passes 10 consecutive runs. Manually truncating the AOF
mid-command yields a clean start, not a crash.
**Learn:** atomicity at the file level; that `write()` returning means nothing
without `fsync`.
**This is the day that separates you from every other Redis clone on GitHub.**

### Day 7 — Buffer + presentable repo

- Catch up. Then: README with the architecture diagram, `Makefile`
  (`build`, `test`, `run`, `bench`, `crash-test`), `Dockerfile`.
- Cut the repo down to what a stranger can run in 3 commands.

**Accept:** fresh clone + `make run` + `valkey-cli PING` works. No placeholder text.
**Learn:** a repo nobody can run is a repo nobody credits.

### Days 8–10 — Replication

**Day 8 — handshake and full resync**
- `--replicaof host port`; `REPLCONF` handshake; `PSYNC` ->
  `+FULLRESYNC <replid> <offset>` -> `+OK`; master streams its dataset as one bulk
  payload.
- Replica loads it, then switches to streaming mode.

**Day 9 — propagation**
- Fan write commands to replicas from a single replication goroutine. Never block
  the client path on a slow replica.
- Replica applies them; replica rejects writes with `-READONLY`.

**Day 10 — offsets, ACKs, visibility**
- `REPLCONF ACK <offset>` from replica every second.
- `INFO replication` on both sides: role, replid, offset, `master_link_status`.

**Accept:** `docker compose up` brings up master + 2 replicas; a write to the
master is visible on both replicas; `INFO replication` on a replica shows
`role:slave` and a non-zero offset. Kill the master — replicas keep their data and
report `master_link_status:down`.
**Learn:** the single most valuable concept in the project — what replication
maintains, and what it deliberately doesn't (no automatic failover; that's
Sentinel's job and out of scope).

### Day 11 — Pipelining + one data structure

- Pipelining is nearly free if your reader loops — but verify it: 10k commands on
  one connection must not cost 10k round trips. Measure.
- Then pick **one**: `MULTI`/`EXEC`/`DISCARD`, or pub/sub, or `LPUSH`/`LRANGE`
  on a deque.

**Accept:** 10k pipelined SETs in under 100 ms locally; the benchmark shows the
multiple over sequential.
**Learn:** throughput vs latency; batching is the cheapest performance win there is.

### Day 12 — Measure and optimize

- `valkey-benchmark -p 6380 -n 100000 -c 50 -t set,get` against yours and real
  valkey on the same box.
- `pprof` the hot path. Pick **one** optimization — likely allocation reduction in
  the RESP reader, or a `sync.Pool` for buffers.
- Record before/after.

**Accept:** README benchmark table: ops/sec and p50/p99 for both servers, plus a
paragraph explaining the gap.
**Learn:** profiling beats guessing. "30% faster by removing one allocation per
command" is a senior sentence.

### Day 13 — Polish

- Docker Compose: master + 2 replicas + a benchmark service.
- GitHub Actions: build, `go test -race`, spin up the server, run the crash test.
- `docs/design.md`: architecture, key decisions, **what I'd do differently**.

**Accept:** CI green on a fresh push; `docker compose up` works from a clone.

### Day 14 — Sell it

- Demo GIF (asciinema or `vhs`): PING -> SET -> expiry -> `kill -9` -> restart ->
  data intact -> replica sync.
- Tighten the README: problem, what I built, what I learned, how to run, benchmarks.
- Resume bullets. Rehearse the interview answers below.

**Accept:** a stranger can run it from the README alone; you can answer every
question in the last section without notes.

---

## Scope control

**Cut first, in this order, when behind:**
`WAIT`/ACKs -> pub/sub -> `MULTI`/`EXEC` -> `BGREWRITEAOF` -> RDB snapshots

**Never cut:** AOF, crash recovery, the benchmark table, `docs/design.md`, the demo GIF.

**Stretch, only if a full day is free:** `SCAN`, `EXPIRE` conditions (`NX`/`XX`/`GT`/`LT`),
keyspace notifications, minimal `WATCH`.

---

## Testing strategy

| Layer | How |
|---|---|
| `internal/resp` | table tests, including split-buffer and partial-payload cases |
| `internal/store` | expiry races with a fake clock; concurrent `INCR` |
| `internal/aof` | write -> truncate -> replay; truncated tail must not panic |
| end-to-end | real `valkey-cli` / `valkey-benchmark` against a spawned server |
| compatibility | run the `redis-py` test subset if time allows |

Target ~40% coverage overall. `resp` should be near 100% — that's where the bugs are.

---

## Commands you'll use constantly

```bash
make run                       # start on :6380
valkey-cli -p 6380 PING
go test -race ./...
go test -run TestParser -v ./internal/resp
valkey-benchmark -p 6380 -n 100000 -c 50 -t set,get
kill -9 $(pgrep -f redwood)    # the crash test, by hand
```

---

## Interview answers you must own by day 14

1. Why is Redis single-threaded, and why is that fast? (You'll have built both.)
2. What exactly does `fsync` guarantee — and what does it not?
3. What happens if the process dies between `write()` and `fsync()`?
4. How do you handle a command split across two TCP reads?
5. Why shard the lock instead of one global mutex? What does it cost?
6. In your replication, what happens to a write that reaches the master but not the
   replica? What would `WAIT` change?
7. Where does your server lose to real Redis, and why?

---

## Resume line this earns

> Built a Redis-compatible server in Go from scratch: RESP2 protocol over raw TCP,
> sharded in-memory store with dual expiry, append-only persistence with verified
> crash recovery under SIGKILL, and leader-follower replication with full resync.
> Benchmarked at N ops/sec (p99 X ms) vs Redis's M on identical hardware; gap
> analyzed with pprof.

---

## Resources

- Anthony GG, *Simple Redis Server From Scratch in Golang* (6 h, free)
  https://www.youtube.com/watch?v=LMrxfWB6sbQ
- Arpit Bhayani, *Redis Internals* series (Go, free on YouTube)
  https://arpitbhayani.me/redis-internals/
- *Build Your Own Redis with C/C++*, free online — read the event-loop and AOF
  chapters even though you're writing Go
  https://build-your-own.org/redis/
- RESP protocol spec (your primary source — read before writing the parser)
  https://redis.io/docs/latest/develop/reference/protocol-spec/
