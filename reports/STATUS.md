# Project execution status

- RTL & Testbenches: Complete (rtl/*.v, tb/unit/*.v).
- Icarus Verilog Regression: Verified (12.0 devel, 14/14 suites passed, 1,678,777 checks, 0 failures). Logs in sim/*.log, summary in reports/regression_summary.md.
- Waveforms: Generated via vvp in sim/*.vcd and verified in GTKWave v3.3.108.
- Yosys Synthesis & OpenSTA: Not Executed (yosys, sta, and Liberty cell library not installed on local Windows machine).
