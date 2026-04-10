---
layout: default
title: Cache Way Partitioning for Deterministic Memory
---

# Cache Way Partitioning for Deterministic Memory

**Code:** [crsullivan13/rocket-chip-inclusive-cache (detmem branch)](https://github.com/crsullivan13/rocket-chip-inclusive-cache/tree/detmem)

## Background

[*Deterministic Memory*](https://drops.dagstuhl.de/storage/00lipics/lipics-vol106-ecrts2018/LIPIcs.ECRTS.2018.1/LIPIcs.ECRTS.2018.1.pdf) (Farshchi et al., ECRTS 2018) is a memory abstraction in which the platform — spanning the OS and hardware — guarantees small, tightly bounded worst-case memory access timing. The key insight is that not all memory accesses need the same timing guarantees: by distinguishing *deterministic* (time-critical) from *best-effort* memory at the page granularity, the system can apply strict resource management to deterministic accesses while allowing best-effort accesses to benefit from sharing, avoiding the performance sacrifice of blanket isolation.

I implemented the hardware cache component of this abstraction in the Rocket Chip inclusive cache within Chipyard, enabling full-system simulation in FireSim.

## Baseline Way Selection

In the unmodified inclusive cache, victim ways are selected pseudo-randomly across all ways. The result is a roughly uniform distribution — no isolation between tasks sharing the cache.

<img src="/assets/img/baseline-select.png" alt="Baseline victim way selection frequency" style="width:100%; height:auto; display:block;">

## Way Partitioning

The first thrust was implementing baseline way partitioning, restricting each task to a fixed subset of ways. The chart below shows victim selection confined to ways 8–15, with ways 0–7 reserved for another partition.

<img src="/assets/img/baseline-way.png" alt="Partitioned victim way selection frequency" style="width:100%; height:auto; display:block;">

## Deterministic Memory Way Selection

The second thrust extended partitioning to support the full Deterministic Memory abstraction. Cache ways are split between deterministic and best-effort accesses, with the hardware routing each access to the appropriate partition based on a per-access determinism flag. The chart below shows victim selection broken out by type — deterministic accesses (green) and best-effort accesses (purple) are directed to separate ways.

<img src="/assets/img/detmem-way.png" alt="Deterministic memory victim way selection" style="width:100%; height:auto; display:block;">
