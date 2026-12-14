# Digital-Task_Round-robin_Arbiter

A four-requester round-robin arbiter written in Verilog, with a testbench and a project report.

## Overview

A round-robin arbiter is a digital circuit that decides which of several requesters may use a shared resource. This project implements one for four requesters. The arbiter is a finite state machine: after serving one requester, it checks the following requesters in rotating order, so that no requester is permanently favoured and none is starved. When no request is active the arbiter returns to an idle state.

The design was produced as a Digital Electronics course project (Cairo University, Faculty of Engineering, Systems and Biomedical Department, 2022/2023, as stated on the report's title page). Full design notes, the state diagram and table, the simulation waveform, and a discussion of challenges and future work are in [round_robin.pdf](/round_robin.pdf).

## Key features

- Four request inputs and four one-hot grant outputs.
- Fair, deterministic rotation of access between requesters.
- Asynchronous active-low reset (`rst`) and rising-edge clocked state register.
- Self-contained testbench ([round_robin_tb.v](/round_robin_tb.v)) that drives a sequence of request patterns and writes a waveform dump.

## Applications

- Bus arbitration among multiple devices or modules.
- Shared-memory controllers allocating access among requesting devices or processors.
- Task scheduling, allocating CPU time among processes or threads.

## Tech stack

- Verilog HDL (RTL design and testbench)

## Repository structure

```
.
├── round_robin.v       # Arbiter RTL (module round_robin)
├── round_robin_tb.v    # Testbench (module fixed_priority_arbiter, instantiates round_robin)
├── round_robin.pdf     # Project report: design, state table, waveform, future work
└── README.md
```

## Circuit operation

**Ports**

| Port    | Direction | Width | Description |
|---------|-----------|-------|-------------|
| `clk`   | input     | 1     | Clock |
| `rst`   | input     | 1     | Reset, active low, asynchronous |
| `req`   | input     | 4     | Requests from four sources |
| `grant` | output    | 4     | One-hot grant, one bit per source |

**States** (3-bit `state` / `next_state` registers): `s_ideal` (no grant), and `s0` to `s3` (grant to source 0 to 3).

**Behaviour**

1. On reset the arbiter enters `s_ideal`.
2. From `s_ideal`, the lowest-indexed active request is served first.
3. From `sN`, the next requests are checked in order N+1, N+2, N+3 (wrapping around), and finally N itself. The first active one is served. If none is active, the arbiter returns to `s_ideal`.
4. `grant` depends only on the current state: `s0` gives `0001`, `s1` gives `0010`, `s2` gives `0100`, `s3` gives `1000`, and any other state gives `0000`.

## Installation

No dependencies beyond a Verilog simulator are needed. The testbench uses `$dumpfile` / `$dumpvars`, so any simulator that supports VCD output will work, together with a waveform viewer such as GTKWave. For example, with Icarus Verilog installed:

```bash
git clone https://github.com/Ziyad-HF/Digital-Task_Round-robin_Arbiter.git
cd Digital-Task_Round-robin_Arbiter
```

## Usage

Compile and run the testbench (Icarus Verilog shown as an example):

```bash
iverilog -o round_robin_sim round_robin.v round_robin_tb.v
vvp round_robin_sim
```

The run writes `dump.vcd`, which can be opened in a waveform viewer:

```bash
gtkwave dump.vcd
```

The testbench toggles the clock every 5 time units, releases reset, applies a series of request patterns (including all four requesters active at once, single requests, and mixed patterns), then asserts reset again and finishes.

## Data

This project uses no external dataset.

## Results

Simulation waveforms and the state diagram and table are included in the report: [round_robin.pdf](/round_robin.pdf).

## Team / credits

- [Ziyad ElFayoumy](https://github.com/Ziyad-HF)
- [Omar Shaban](https://github.com/omarshaban02)
- [Mahmoud Mohamed](https://github.com/Mahmoudm007)
- [Mahmoud Magdy](https://github.com/MahmoudMagdy404)

The report lists the project supervisors as Dr. Mohamed Islam and Eng. Samar Taher.

## Contact

LinkedIn: [Ziyad El Fayoumy](https://www.linkedin.com/in/ziyad-el-fayoumy)
