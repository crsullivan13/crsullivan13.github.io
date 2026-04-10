---
layout: default
title: FASED Memory Controller Enhancements
---

# FASED Memory Controller Enhancements

I extended [FASED](https://fires.im/micro19-slides-pdf/) (FireSim's FPGA-Accelerated DRAM simulation model) with several enhancements to improve simulation fidelity, and implemented proof-of-concept DDR4 support validated against a Micron golden model.

## Separate Read/Write Queues and Write Batching

The original FASED model used a unified transaction queue — read and write transactions were buffered together and dispatched to the command scheduler in FIFO order. Real memory controllers maintain separate read and write queues and use write batching with watermarks to minimize costly bus turnaround transitions between read and write modes.

I extended FASED with separate read/write transaction queues and parameterizable write batching watermarks, enabling significantly more realistic memory performance evaluation (see [paper](https://arxiv.org/pdf/2603.26054) for details). **Code:** [crsullivan13/DOSvBRU-firesim (dram-regulation branch)](https://github.com/crsullivan13/DOSvBRU-firesim/tree/dram-regulation/sim/midas/src/main/scala/midas/models/dram)

## DDR4 Modeling

I implemented proof-of-concept DDR4 timing support in FASED and validated the model against a Micron DDR4 golden model, laying groundwork for higher-fidelity DRAM generation support in FireSim simulations. **Code:** [crsullivan13/DOSvBRU-firesim (ddr4-dev branch)](https://github.com/crsullivan13/DOSvBRU-firesim/tree/ddr4-dev/sim/midas/src/main/scala/midas/models/dram)
