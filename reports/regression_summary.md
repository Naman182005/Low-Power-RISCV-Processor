# Regression summary

Generated from the log files in sim.

| Suite | Result | Summary line |
|---|---|---|
| tb_alu | RESULT: PASS | [tb_alu] checks=16053 failures=0 |
| tb_clock_gate | RESULT: PASS | [tb_clock_gate] checks=7081 failures=0 gclk_edges=1268 |
| tb_custom_alu_extension | RESULT: PASS | [tb_custom_alu_extension] checks=40124 failures=0 |
| tb_decoder | RESULT: PASS | [tb_decoder] checks=415715 failures=0 |
| tb_forwarding_unit | RESULT: PASS | [tb_forwarding_unit] checks=105622 failures=0 |
| tb_hazard_detection_unit | RESULT: PASS | [tb_hazard_detection_unit] checks=96574 failures=0 |
| tb_immediate_generator | RESULT: PASS | [tb_immediate_generator] checks=12569 failures=0 |
| tb_low_power_activity | RESULT: PASS | [tb_low_power_activity] programs=24 checks=81530 failures=0 |
| tb_perf_counters | RESULT: PASS | [tb_perf_counters] checks=7131 failures=0 cpi_x1000=2067 |
| tb_pipeline_registers | RESULT: PASS | [tb_pipeline_registers] checks=55622 failures=0 |
| tb_program_counter | RESULT: PASS | [tb_program_counter] checks=1038 failures=0 |
| tb_register_file | RESULT: PASS | [tb_register_file] checks=6164 failures=0 |
| tb_riscv_core_baseline | RESULT: PASS | [tb_riscv_core] programs=135 instructions=5414 reference_cycles=7038 checks=416777 failures=0 |
| tb_riscv_core_low_power | RESULT: PASS | [tb_riscv_core] programs=135 instructions=5414 reference_cycles=7038 checks=416777 failures=0 |

## Performance statistics

- PERF reference program: instructions=9 cycles=16 cpi_x1000=1777 load_use_stalls=1 redirects=1
- PERF single instruction: instructions=1 cycles=5 cpi_x1000=5000 load_use_stalls=0 redirects=0
- PERF alu ops: instructions=26 cycles=30 cpi_x1000=1153 load_use_stalls=0 redirects=0
- PERF forward ex/mem: instructions=5 cycles=9 cpi_x1000=1800 load_use_stalls=0 redirects=0
- PERF forward mem/wb: instructions=6 cycles=10 cpi_x1000=1666 load_use_stalls=0 redirects=0
- PERF load use variants: instructions=11 cycles=18 cpi_x1000=1636 load_use_stalls=3 redirects=0
- PERF load use branch: instructions=6 cycles=13 cpi_x1000=2166 load_use_stalls=1 redirects=1
- PERF branch types: instructions=20 cycles=36 cpi_x1000=1800 load_use_stalls=0 redirects=6
- PERF jumps: instructions=8 cycles=20 cpi_x1000=2500 load_use_stalls=0 redirects=4
- PERF back to back redirects: instructions=5 cycles=15 cpi_x1000=3000 load_use_stalls=0 redirects=3
- PERF x0 handling: instructions=6 cycles=10 cpi_x1000=1666 load_use_stalls=0 redirects=0
- PERF custom ops: instructions=13 cycles=18 cpi_x1000=1384 load_use_stalls=1 redirects=0
- PERF illegal instructions: instructions=7 cycles=11 cpi_x1000=1571 load_use_stalls=0 redirects=0
- PERF loads and stores: instructions=13 cycles=19 cpi_x1000=1461 load_use_stalls=2 redirects=0
- PERF two nops: instructions=2 cycles=6 cpi_x1000=3000 load_use_stalls=0 redirects=0
- PERF random programs: instructions=5276 cycles=6802 cpi_x1000=1289 load_use_stalls=70 redirects=505

## Switching activity, baseline versus low power

- ACTIVITY alu operand toggles baseline=34760 low_power=31204 reduction_permille=102
- ACTIVITY custom operand toggles baseline=27276 low_power=3500 reduction_permille=871
- ACTIVITY branch operand toggles baseline=27276 low_power=6386 reduction_permille=765
- ACTIVITY id_ex data toggles baseline=55739 low_power=53830 reduction_permille=34
- ACTIVITY ex_mem result toggles baseline=23286 low_power=21180 reduction_permille=90
- ACTIVITY regfile clock edges baseline=6912 low_power=1515 reduction_permille=780
- ACTIVITY id_ex data clock edges baseline=6912 low_power=6712 reduction_permille=28
- ACTIVITY reference clock edges=6912
