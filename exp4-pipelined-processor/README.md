# Experiment 4 – Pipelined Processor

A five-stage pipelined version of the processor (Fetch, Decode, Execute, Memory, Write-back) with a hazard unit. Report: [report.pdf](report.pdf)

## Hazard handling

[Hazard_unit.v](Exp4/Hazard_unit.v) handles the hazards in three ways:

- **Forwarding** – results in the Memory and Write-back stages are forwarded to the ALU inputs
- **Stalling** – the pipeline waits one cycle when an instruction needs a value that is still being loaded by `LDR`
- **Flushing** – wrongly fetched instructions are removed when a branch is taken or the program counter is written

## Folders

| Folder | Content |
|--------|---------|
| [Exp4](Exp4) | Quartus project with the final Verilog sources (Cyclone V, 5CGXFC7C7F23C8) |
| [Pipeline_ARM/Test](Pipeline_ARM/Test) | cocotb test that compares the design with a performance model |
| [Pipeline_ARM/HDL](Pipeline_ARM/HDL) | Earlier copy of the sources without the hazard unit, not used by the test |
| [simulation-log](simulation-log) | Output of a passing test run |

The test `Makefile` reads the sources from `../../Exp4`, so the `Exp4` and `Pipeline_ARM` folders must stay next to each other.

## Main modules

| File | Module |
|------|--------|
| `Pipeline_Computer.v` | Top level of the computer |
| `Controller_unit.v`, `Controller.v` | Control signals and their pipeline registers |
| `datapath.v` | Datapath with the pipeline registers |
| `Hazard_unit.v` | Forwarding, stall and flush logic |
| `Condition_Check.v` | Conditional execution |
| `Project_top_module.v` | Connections to the buttons, switches and displays of the FPGA board |

## Test

```bash
cd Pipeline_ARM/Test
make
```
