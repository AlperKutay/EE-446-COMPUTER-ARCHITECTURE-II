# EE446 – Computer Architecture II

Verilog designs from the EE446 Computer Architecture II laboratory at METU Electrical and Electronics Engineering (Spring 2024). The experiments build up step by step from basic datapath modules to a pipelined 32-bit processor that runs a subset of the ARM instruction set.

| # | Experiment | What is designed |
|---|------------|------------------|
| 1 | [ALU, register file and datapath](exp1-alu-register-file-datapath) | Basic modules and a small 8-bit datapath |
| 2 | [Single-cycle processor](exp2-single-cycle-processor) | Every instruction completes in one clock cycle |
| 3 | [Multi-cycle processor](exp3-multi-cycle-processor) | State-machine controller, shared instruction/data memory |
| 4 | [Pipelined processor](exp4-pipelined-processor) | Five-stage pipeline with a hazard unit |

Each experiment folder contains the Verilog source with its Quartus project, the [cocotb](https://www.cocotb.org/) tests, the lab report (`report.pdf`) and the files as they were submitted (`submission.zip`).

## Supported instructions (experiments 2–4)

| Type | Instructions |
|------|--------------|
| Data processing | `ADD`, `SUB`, `AND`, `ORR`, `MOV`, `CMP`, with shifted register operands |
| Memory | `LDR`, `STR` |
| Branch | `B`, `BL`, `BX` |

Instructions can be executed conditionally with `EQ`, `NE` and `AL`.

## Tools

- **Quartus** – open the `.qpf` file in the project folder. Experiments 1–3 were created with version 13.1 and experiment 4 with version 23.1 Lite.
- **cocotb and Icarus Verilog** – go to the folder that contains the `Makefile` and run `make`.

The top modules for the FPGA board (`Project_top_module.v`) use the push buttons as clock and reset, the switches to select a register, and the seven-segment displays to show the selected register and the program counter.

The memory modules load `instructions.hex`, while the files are named `Instructions.hex`. This works on Windows, but on a case-sensitive system such as Linux the file has to be copied or linked with the lowercase name.
