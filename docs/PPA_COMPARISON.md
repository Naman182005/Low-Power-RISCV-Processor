# Baseline versus low-power comparison

- Functional equivalence: Cycle-identical (416,777 checks, 0 failures across 135 programs in Icarus Verilog vvp)
- Reference program: 16 cycles, 9 instructions, CPI 1.777 (both LOW_POWER=0 and LOW_POWER=1)
- 135-program total: 7,038 cycles, 5,414 instructions (120 random programs CPI 1.289)
- Cell area / Critical-path delay / Physical power: Not measured (requires Yosys, OpenSTA, and Liberty .lib)

Switching activity (Icarus Verilog tb_low_power_activity, 24 programs, 81,530 checks, 0 failures):
- ALU operand toggles: 34,760 -> 31,204 (-10.2%)
- Custom ALU operand toggles: 27,276 -> 3,500 (-87.1%)
- Branch unit operand toggles: 27,276 -> 6,386 (-76.5%)
- ID/EX pipeline data toggles: 55,739 -> 53,830 (-3.4%)
- EX/MEM result toggles: 23,286 -> 21,180 (-9.0%)
- Register-file clock edges: 6,912 -> 1,515 (-78.0%)
- ID/EX data clock edges: 6,912 -> 6,712 (-2.8%)
