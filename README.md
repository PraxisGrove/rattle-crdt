# rattle-crdt

Pure-Rattle **Conflict-Free Replicated Data Types (`CRDTs`)** and causal logical clocks (`HlcClock`, `VectorClock`) with mathematically convergent join-semilattice merge semantics (commutative, associative, idempotent).

## Features

- **Hybrid Logical Clock (`HlcClock`, `HlcTimestamp`)**: Monotonic causal timestamps combining physical Unix milliseconds, logical counters, and replica IDs with configurable clock-drift protection.
- **Vector Clock (`VectorClock`)**: Exact partial causal ordering (`Before`, `After`, `Equal`, `Concurrent`).
- **Convergent State CRDTs**:
  - `GCounter` & `PNCounter` (grow-only and positive-negative distributed counters)
  - `LWWRegister<T>` & `LWWMap<K, V>` (HLC-ordered Last-Writer-Wins register and tombstone-safe map)
  - `ORSet<T>` (Observed-Remove / Add-Wins set immune to concurrent add/remove anomalies)

## License

Apache-2.0
