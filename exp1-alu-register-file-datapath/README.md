# Experiment 1 – ALU, Register File and Datapath

The basic modules that are used in the later experiments, and a small datapath that connects them. Report: [report.pdf](report.pdf)

## Modules

All sources are in [quartus-project](quartus-project).

| File | Module |
|------|--------|
| `alu.v` | Parametric-width ALU: AND, XOR, ADD, SUB, reverse SUB, versions with carry, OR, move, bit clear, move not. Produces the CO, OVF, Z and N flags |
| `reg_file.v` | 16-register file with two read ports and one write port |
| `shifter.v` | Shifter |
| `mem_unit.v` | Memory with synchronous write |
| `mux_*.v`, `decoder_*.v`, `reg_with_*.v` | Multiplexers, decoders and registers |
| `seven_segment_converter.v` | Hexadecimal to seven-segment converter |
| `datapath.v` | 8-bit datapath with its own control sequence |

The datapath performs one of three operations, selected by `OPCODE`:

| OPCODE | Operation |
|--------|-----------|
| 0 | 2's complement load |
| 1 | Multiply by 10 |
| 2 | Duplicate the first 4 bits |

## Tests

The cocotb tests are in [quartus-project/COCOTB](quartus-project/COCOTB). Each of the `ALU`, `DATAPATH` and `REGFILE` folders has its own copy of the modules under test and a `Makefile`:

```bash
cd quartus-project/COCOTB/ALU
make
```
