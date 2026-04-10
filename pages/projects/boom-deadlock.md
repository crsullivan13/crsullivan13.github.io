---
layout: default
title: BOOM Core Deadlock Fix
---

# BOOM Core Deadlock Fix

Source code available: [Pull Request](https://github.com/riscv-boom/riscv-boom/pull/723)

## The Deadlock

I identified a circular-wait deadlock caused by a mismatch between the BOOM data cache MSHR state machine and the inclusive cache state machine.

The diagram below illustrates the problematic state transition path. When an MSHR receives a *Grant* (refill response) from the LLC, it enters the *Refill Response* state. Under cache-coherent TileLink (TL-C), it must respond with a *GrantAck* to complete the transaction — but in BOOM, this is deferred until the final *Mem Finish* state. If the refill requires evicting a dirty line, the MSHR first attempts a writeback. If the writeback buffer is full, the MSHR stalls without ever sending the *GrantAck*.

The writeback buffer never drains because the LLC only processes writebacks when one of its own MSHRs is active — and those MSHRs are blocked waiting on the missing *GrantAck*. The result is a circular wait: the private cache stalls on the LLC, and the LLC stalls on the private cache.

<img src="/assets/img/boom-deadlock-1.png" alt="BOOM MSHR Deadlock Diagram" style="width:100%; height:auto; display:block;">

## The Fix

I added a new *Early GrantAck* state to the BOOM MSHR state machine. When a refill requires a writeback, the MSHR now sends the *GrantAck* before attempting the writeback — breaking the circular dependency, freeing the LLC MSHR, and allowing writeback buffers to drain. The fix is merged upstream and enabled evaluation of cache contention on a quad-core SoC in FireSim.
