# Verification report

Complete RTL verification executed using Icarus Verilog 12.0 (devel) and GTKWave v3.3.108 on Windows. All 14 regression suites passed (1,678,777 total checks, 0 failures). Logs are in sim/*.log, VCD waveforms in sim/*.vcd, and summary in reports/regression_summary.md.

- SystemVerilog keyword fix (dist -> skip_words, before -> edges_before): Verified clean compilation under iverilog -g2012 (416,777 checks, 0 failures in both LOW_POWER=0 and LOW_POWER=1).
- Synthesis & OpenSTA: Not executed (yosys, sta, and Liberty .lib not installed on local machine).
