# ICIT 2026 Experimental Artifacts

This package contains all experimental artifacts, results, and code for reproducing the results presented in the ICIT 2026 paper submission on deployment-oriented controller evaluation for heavy-duty vehicle longitudinal control.

## Package Contents

```
ICIT2026/
├── README_SUBMISSION.md          # This file
├── requirements.txt               # Python dependencies
├── TEST_RESULTS_FULL.md          # Complete experimental results and analysis
│
├── E0_harness_check/             # Timer validation experiment
│   ├── run_e0.sh                 # Run script
│   ├── test_harness_standalone.py
│   └── results/                  # Results (trace, summary, plots)
│
├── E1_desktop_timing/            # Desktop performance profiling
│   ├── run_e1.py                 # Run script
│   └── results/                  # Results (timing, RSS, performance metrics)
│
├── E2_hil_pi/                    # RPi 4B HIL with RT scheduling
│   ├── run_e2_10000_steps.sh     # Run script (10,000-step validation)
│   ├── start_hil_server.sh       # HIL server (run on workstation)
│   └── results/                  # Results (FIFO/DEADLINE, 10k-step traces)
│
├── E4_lut_sweep/                 # LUT grid size ablation study
│   ├── run_e4.sh                 # Run script
│   ├── luts/                     # Precomputed LUT files
│   └── results/                  # Results (timing, RSS across grid sizes)
│
├── E5_acados_sweep/              # acados N/Ts parameter sweep
│   ├── run_e5.sh                 # Run script
│   └── results/                  # Results (timing across N/Ts configurations)
│
├── E6_rpi_acados/                # acados-NMPC on RPi 4B HIL
│   ├── run_e6_10000_steps.sh     # Run script (10,000-step validation)
│   └── results/                  # Results (FIFO/DEADLINE, 10k-step traces)
│
├── plots/                        # Plot generation scripts
│   ├── plot_fig1_timing_feasibility.py
│   ├── plot_fig2_latency_cdf.py
│   ├── plot_fig2c_latency_cdf_acados.py
│   ├── plot_fig3_pareto.py
│   └── *.png                     # Generated figures
│
├── tables/                       # Generated tables
│   ├── table1_computational_metrics.md
│   ├── table2_performance_metrics.md
│   └── table3_rpi_realtime.md
│
└── tools/                        # Analysis and utility scripts
    ├── statistical_analysis.py
    ├── generate_memory_table.py
    └── ...
```

## Prerequisites

### System Requirements

- **Linux** (tested on Fedora 42, Ubuntu 20.04+)
- **Python 3.8+**
- **Raspberry Pi 4B** (for E2 and E6 experiments) with:
  - PREEMPT_RT kernel patch
  - acados compiled and installed (for E6)
  - Network connectivity to workstation

### Python Dependencies

Install dependencies from `requirements.txt`:

```bash
pip install -r requirements.txt
```

### Additional Requirements for E2/E6 (RPi)

- **Real-time scheduling**: Requires `sudo` or `CAP_SYS_NICE` capability
- **CPU pinning**: Requires appropriate permissions
- **acados** (E6 only): Must be compiled and installed on RPi
  - Set `ACADOS_SOURCE_DIR` environment variable
  - Ensure `LD_LIBRARY_PATH` includes acados lib directory

## Running Experiments

### E0: Harness Check (Desktop)

Validates timer accuracy and percentile computation:

```bash
cd E0_harness_check
./run_e0.sh
```

**Output**: `results/harness_summary.json`, `results/harness_trace.jsonl`

**Expected runtime**: < 1 minute

---

### E1: Desktop Timing (All Controllers)

Runs all controllers on desktop with timing collection:

```bash
cd E1_desktop_timing
python run_e1.py
```

**Output**: `results/all_controllers_summary.json`, `results/all_controllers_trace.jsonl`

**Expected runtime**: 2-4 hours (300 tracks × 1000 steps × 6 controllers)

**Note**: Requires trained model checkpoint at `../../checkpoints/best_model_overall.pth`

---

### E2: RPi 4B HIL (PID and Memo-LUT)

Hardware-in-the-loop testing on Raspberry Pi 4B with real-time scheduling.

#### On Workstation (run first):

```bash
cd E2_hil_pi
TRACK_LENGTH=10120 ./start_hil_server.sh
```

#### On Raspberry Pi:

```bash
cd E2_hil_pi
./run_e2_10000_steps.sh
```

This script runs all 4 configurations sequentially:
- PID with SCHED_FIFO (10,000 steps)
- PID with SCHED_DEADLINE (10,000 steps)
- Memo-LUT with SCHED_FIFO (10,000 steps)
- Memo-LUT with SCHED_DEADLINE (10,000 steps)

**Output**: `results/hil_*_10000_*.json`, `results/hil_*_10000_*.jsonl`

**Expected runtime**: ~30-60 minutes per configuration

**Note**: Requires network connectivity between RPi and workstation. Update `HOST_IP` in scripts if needed.

---

### E4: LUT Grid Sweep

Ablation study on LUT grid sizes:

```bash
cd E4_lut_sweep
./run_e4.sh
```

**Output**: `results/lut_*_summary.json` for each grid configuration

**Expected runtime**: 1-2 hours

---

### E5: acados Parameter Sweep

Sweeps acados horizon N and sampling time Ts:

```bash
cd E5_acados_sweep
./run_e5.sh
```

**Output**: `results/acados_N*_Ts*_summary_*.json` for each configuration

**Expected runtime**: 2-4 hours

**Note**: Requires acados installed on desktop system.

---

### E6: acados-NMPC on RPi 4B HIL

Hardware-in-the-loop testing of acados-NMPC on Raspberry Pi 4B.

#### On Workstation (run first):

```bash
cd E2_hil_pi  # Uses same server as E2
TRACK_LENGTH=10120 ./start_hil_server.sh
```

#### On Raspberry Pi:

```bash
cd E6_rpi_acados
./run_e6_10000_steps.sh --acados-N 10 --acados-Ts 1.0
```

This script runs both configurations sequentially:
- acados-NMPC with SCHED_FIFO (10,000 steps)
- acados-NMPC with SCHED_DEADLINE (10,000 steps)

**Output**: `results/hil_acados_N10_Ts1.0_10000_*.json`, `results/hil_acados_N10_Ts1.0_10000_*.jsonl`

**Expected runtime**: ~2-3 hours per configuration

**Note**: 
- Requires acados compiled and installed on RPi
- Set `ACADOS_SOURCE_DIR` environment variable
- Ensure `LD_LIBRARY_PATH` includes acados lib directory

---

## Generating Figures and Tables

### Figures

Generate all paper figures:

```bash
cd plots

# Fig. 1: Timing Feasibility
python plot_fig1_timing_feasibility.py

# Fig. 2a: Latency CDF (PID)
python plot_fig2_latency_cdf.py

# Fig. 2c: Latency CDF (acados-NMPC)
python plot_fig2c_latency_cdf_acados.py

# Fig. 3: Pareto (Energy vs RMSE)
python plot_fig3_pareto.py
```

**Output**: `plots/fig*.png`

### Tables

Tables are generated from results using scripts in the root directory:

```bash
# Table 1: Computational Metrics
python generate_table1.py

# Table 2: Performance Metrics
python generate_table2.py

# Table 3: RPi Real-Time Summary
python generate_table3.py
```

**Output**: `tables/table*.md`

---

## Results Summary

All experimental results are documented in `TEST_RESULTS_FULL.md`, which includes:

- **E0**: Timer validation (p50, p95, p99, WCET)
- **E1**: Desktop timing for all controllers (P, PID, acados-NMPC, MPC-PyTorch, Memo-LUT)
- **E2**: RPi 4B HIL results (PID and Memo-LUT, FIFO/DEADLINE, 10,000-step validation)
- **E4**: LUT grid size ablation (coarse, medium, dense)
- **E5**: acados parameter sweep (N=10-30, Ts=0.5-1.0s)
- **E6**: acados-NMPC on RPi 4B (FIFO/DEADLINE, 10,000-step validation)

### Key Findings

1. **Timer Accuracy**: E0 validates nanosecond-precision timing capability
2. **Controller Latency**: P/PID achieve <1ms median latency on desktop
3. **Real-Time Scheduling**: SCHED_FIFO and SCHED_DEADLINE provide similar deterministic behavior
4. **Embedded NMPC Feasibility**: acados-NMPC demonstrates ms-class performance on RPi-4B (p50: 26.4ms, validated with 10,000 steps)
5. **WCET Analysis**: acados-NMPC WCET (195-196ms) exceeds 100ms deadline, but miss rate is extremely low (0.0100%)
6. **Statistical Analysis**: acados-NMPC and Memo-LUT are statistically equivalent in energy consumption

---

## File Formats

### Trace Files (`.jsonl`)

Line-delimited JSON, one record per control step:

```json
{"step": 0, "dt_ms": 0.625, "rss_mb": 245.0, "cpu_percent": 12.5}
{"step": 1, "dt_ms": 0.627, "rss_mb": 245.1, "cpu_percent": 12.3}
```

### Summary Files (`.json`)

Aggregated statistics:

```json
{
  "controller": "PID",
  "sched_policy": "fifo",
  "p50_ms": 0.627,
  "p95_ms": 0.675,
  "p99_ms": 0.692,
  "wcet_ms": 0.809,
  "n_samples": 10000,
  "rss_mb": 245.0
}
```

---

## Troubleshooting

### E2/E6: Connection Issues

- Ensure HIL server is running on workstation before starting RPi client
- Check network connectivity: `ping <WORKSTATION_IP>`
- Verify firewall allows connections on port 65432
- Update `HOST_IP` in client scripts if needed

### E6: acados Import Errors

- Verify `ACADOS_SOURCE_DIR` is set: `echo $ACADOS_SOURCE_DIR`
- Check `LD_LIBRARY_PATH` includes acados lib: `echo $LD_LIBRARY_PATH`
- Run `test_acados_install.sh` to diagnose issues

### Real-Time Scheduling Errors

- Ensure running with `sudo` or appropriate capabilities
- Verify PREEMPT_RT kernel is installed: `uname -r` should show `-rt` suffix
- Check CPU governor is set to performance mode

### Missing Dependencies

- Install from `requirements.txt`: `pip install -r requirements.txt`
- For statistical analysis, ensure `scipy` is installed
- For plotting, ensure `matplotlib` is installed

---

## Citation

If you use these experimental artifacts, please cite:

```
[ICIT 2026 Paper Citation]
```

---

## Contact

For questions or issues, please contact the authors or open an issue in the repository.

---

## License

[Specify license if applicable]

---

**Last Updated**: 2025-11-14  
**Package Version**: 1.0  
**Paper**: ICIT 2026 Submission

