# Experiment 2 – Single-Cycle Processor

A 32-bit processor that executes a subset of the ARM instruction set, one instruction per clock cycle. Report: [report.pdf](report.pdf)

The standard single-cycle datapath is extended with a shifter in front of the ALU for shifted operands and `MOV`, and with extra multiplexers for `BL` and `BX`. The report shows these changes on the datapath diagram.

## Folders

| Folder | Content |
|--------|---------|
| [quartus-project](quartus-project) | Quartus project with all Verilog sources and unit tests |
| [Single_Cycle_Test](Single_Cycle_Test) | Test of the complete computer, with a copy of the sources in `HDL` |

## Main modules

| File | Module |
|------|--------|
| `COMPUTER_MODULE.v` | Top level of the computer: controller + datapath |
| `Controller.v` | Instruction decoder and condition check |
| `datapath.v` | Program counter, register file, shifter, ALU and memories |
| `Project_top_module.v` | Connections to the buttons, switches and displays of the FPGA board |

## Tests

| Test | Folder |
|------|--------|
| Controller | `quartus-project/CocoTb_Controller` |
| Datapath | `quartus-project/CocoTb_Datapath` |
| Instruction memory | `quartus-project/CocoTb_Instruction` |
| Computer | `quartus-project/CocoTb_Main` |
| Computer, compared with a performance model | `Single_Cycle_Test/Test` |

```bash
cd Single_Cycle_Test/Test
make
```

The test program is listed in [inst_Arm.txt](Single_Cycle_Test/Test/inst_Arm.txt).
