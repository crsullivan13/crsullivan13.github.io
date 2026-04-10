---
layout: default
title: RISC-V CBQRI Compliant Bandwidth Regulators
---

# RISC-V CBQRI Compliant Bandwidth Regulators

I designed and implemented two RISC-V [CBQRI](https://github.com/riscv-non-isa/riscv-cbqri)-compliant bandwidth regulation IPs in the [Chipyard](https://github.com/ucb-bar/chipyard) ecosystem, simulated in FireSim and tested with custom Linux kernel drivers. Each regulator targets a different level of the memory hierarchy and is backed by a published paper.

## LLC Bandwidth Regulator

**Code:** [crsullivan13/BwReg (cbqri branch)](https://github.com/crsullivan13/BwReg/tree/cbqri)  
**Paper:** [*Per-Bank Bandwidth Regulation of Shared Last-Level Cache for Real-Time Systems*](https://arxiv.org/pdf/2410.14003) — IEEE RTSS 2024

Traditional LLC bandwidth regulators throttle all cache accesses uniformly across banks. I implemented a per-bank bandwidth regulator that tracks and enforces bandwidth limits independently for each cache bank. This prevents unnecessary throttling of accesses to non-contended banks while still protecting real-time tasks from co-running interference, including cache bank-aware denial-of-service attacks. Compared to bank-oblivious throttling, per-bank regulation achieves up to 3.66× better throughput for best-effort tasks while maintaining isolation guarantees.

<img src="/assets/img/bru-1.png" alt="LLC Bandwidth Regulator Diagram" style="width:100%; height:auto; display:block;">

## DRAM Bandwidth Regulator

**Code:** [crsullivan13/rocket-chip-inclusive-cache (cbqri branch)](https://github.com/crsullivan13/rocket-chip-inclusive-cache/tree/cbqri)  
**Paper:** [*Per-Bank Memory Bandwidth Regulation for Predictable and Performant Real-Time Systems*](https://arxiv.org/pdf/2603.26054) — IEEE RTAS 2026

DRAM interference is fundamentally a bank-level phenomenon — contention occurs when multiple cores issue requests to the same DRAM bank simultaneously. I extended the DRAM bandwidth regulator to operate at the per-bank granularity, implemented in the Rocket Chip inclusive cache as it is the last point of control before requests reach the memory controller. Per-bank DRAM regulation effectively mitigates adversarial bank contention and achieves a 5.74× average throughput improvement for best-effort workloads compared to traditional approaches, while maintaining equivalent performance isolation for real-time tasks.

<img src="/assets/img/dram-reg-1.png" alt="DRAM Bandwidth Regulator Diagram" style="width:100%; height:auto; display:block;">
