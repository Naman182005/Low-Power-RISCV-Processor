# Synthesis results

Status: Not Executed (Toolchain Unavailable in Local Environment)

- Yosys: Not installed (yosys.exe not found on system)
- OpenSTA (sta): Not installed (sta.exe not found on system)
- Standard-cell Liberty library: Not available on disk
- Synthesized netlists, timing, area, and power reports: Not run

Reproducible command once OSS CAD Suite is installed:
powershell -ExecutionPolicy Bypass -File synthesis\run_synthesis.ps1 -Liberty C:\path\to\sky130_fd_sc_hd__tt_025C_1v80.lib
