# Experiment 3 – Multi-Cycle Processor

The same instruction set as experiment 2, executed over several clock cycles with a state machine. Instructions and data share a single memory. Report: [report.pdf](report.pdf)

A branch takes 3 cycles, data processing instructions and `STR` take 4 cycles, and `LDR` takes 5 cycles.

## Main modules

All sources are in [quartus-project](quartus-project).

| File | Module |
|------|--------|
| `Multi_Cycle_Computer.v` | Top level of the computer: controller + datapath |
| `controller.v` | State machine, instruction decoder and condition check |
| `Datapath.v` | Datapath with the registers between the cycles |
| `Memory.v` | Shared instruction/data memory |
| `Project_top_module.v` | Connections to the buttons, switches and displays of the FPGA board |

## Test

The test is in [quartus-project/CocoTB](quartus-project/CocoTB). It runs a program on the design and compares the registers with a performance model. The `HDL` folder holds the copy of the sources that the test uses.

```bash
cd quartus-project/CocoTB/Test
make
```

The output of a passing run is saved in [simulation-log/cocotb-output.txt](simulation-log/cocotb-output.txt).
