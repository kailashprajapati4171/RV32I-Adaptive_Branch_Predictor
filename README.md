# RV32I Pipelined Processor with Adaptive Gshare Branch Prediction

## Project Overview

Design and FPGA implementation of a five-stage RV32I processor with a configurable gshare branch predictor and firmware-driven history-length adaptation. The project explores how hardware performance counters can guide branch prediction decisions to reduce control-hazard penalties across changing workloads.

**HDL:** SystemVerilog  
**Tools:** AMD Xilinx Vivado 2025.2, XSim  
**Target FPGA:** Zynq-7000 (XC7Z010CLG400-1), Zybo Z7-10

## Architecture and Theoretical Concepts

- **RISC-V processor architecture:** RV32I instruction processing through instruction fetch, decode, execute, memory access and write-back stages.
- **Pipeline hazard management:** Data forwarding, pipeline stalls and flushing to handle dependencies and incorrect control-flow predictions.
- **Dynamic branch prediction:** Gshare prediction combines program-counter information with global branch history to capture branch correlations.
- **Configurable history length:** Runtime adjustment between 2 and 8 bits to explore the trade-off between history correlation and predictor aliasing.
- **Hardware performance monitoring:** Machine-mode cycle and retired-instruction counters, together with a custom misprediction counter, expose execution statistics through control and status registers (CSRs).
- **Hardware–software co-design:** A firmware feedback mechanism uses performance-counter information to adjust predictor configuration dynamically.
- **Processor performance analysis:** Evaluation of branch mispredictions, cycles per instruction (CPI), instructions per cycle (IPC) and hardware resource utilization.

## Verification and FPGA Implementation

- RTL simulation using directed RV32I instruction programs and a processor testbench.
- Evaluation of fixed 2-, 4- and 8-bit history configurations alongside an adaptive configuration.
- Monitoring of register write-back, branch events and performance counters.
- FPGA synthesis, placement and routing, timing analysis and bitstream generation.
- Integrated Logic Analyzer (ILA) support for hardware debugging.

## Implementation Results

| Metric | Reported result |
| --- | --- |
| System clock constraint | 125 MHz (8 ns) |
| Worst setup slack | +4.598 ns |
| Worst hold slack | +0.101 ns |
| Total negative slack | 0 ns |
| Slice LUTs | 4,371 (24.84%) |
| Slice registers | 3,734 (10.61%) |
| Block RAM tiles | 4.5 (7.50%) |

The archived implementation report shows no failing endpoints among the reported timing checks. The system clock constraint is not a measurement of maximum processor operating frequency.

The archived simulation logs report PASS for the baseline and all four predictor configurations. These runs use different execution lengths and branch counts; therefore, they do not establish a controlled quantitative CPI or prediction-accuracy improvement. The adaptive run reports zero mispredictions over six counted branches, which is a preliminary observation rather than a general benchmark result.

## Repository Contents

- `g3_branch_predictor/rtl/` — Processor datapath, control logic, memory, hazard management, branch predictor and FPGA constraints.
- `g3_branch_predictor/sim/` — Testbench, instruction memory programs, simulation logs and Tcl automation scripts.
- `g3_branch_predictor/reports/` — Post-implementation timing and resource utilization reports.
- `Project_G3/` — Vivado project and generated implementation artifacts, including the FPGA bitstream.
- `g3_branch_predictor/CO_Project (1).pdf` — Technical report describing the architecture, tuning methodology and implementation results.

## Technical Contributions

Kailash: firmware feedback loop implementation, pipeline integration and FPGA synthesis. Banoth Tharun: gshare predictor design, analysis and report preparation, as credited in the technical report.

## Future Improvements

- Evaluate fixed and adaptive predictors using identical workloads and execution windows.
- Quantify CPI, IPC and misprediction-rate improvements across representative benchmarks.
- Compare predictor area and timing overhead against an equivalent baseline core.
- Improve tuning policies to balance adaptation overhead and prediction accuracy.

## References

- RISC-V Instruction Set Manual, Volume I: Unprivileged ISA.
- S. McFarling, *Combining Branch Predictors*, Technical Note TN-36, 1993.
- D. A. Patterson and J. L. Hennessy, *Computer Organization and Design: RISC-V Edition*.
