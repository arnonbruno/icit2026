# ICIT 2026 Experimental Artifacts

This repository accompanies the published paper [“Latency-Aware Industrial CPS
for Connected Mobility: Real-Time Benchmarks from NMPC to Edge Lookup Policies”
(IEEE ICIT 2026)](https://doi.org/10.1109/ICIT64854.2026.11491157). It studies
the trade-off between control quality and execution latency for heavy-duty
vehicle controllers, including desktop and Raspberry Pi hardware-in-the-loop
measurements.

The original artifact is stored as [`Archive.zip`](Archive.zip). It contains
scripts and recorded outputs, but the full benchmark has not yet been verified
from this repository alone: some scripts expect external project files,
checkpoints, specialized hardware or acados. The paper reports 300 desktop
routes and 10,000-step embedded evaluations; those results have not been
reproduced by the standalone check below.

```mermaid
flowchart LR
    A[Vehicle routes and controller inputs] --> B[Controllers]
    B --> C[Desktop timing or Raspberry Pi HIL]
    C --> D[Latency, energy and tracking summaries]
```

## Extract the artifact

Run the following from the repository root. The extracted directory is a
working copy; the original ZIP remains unchanged.

```bash
python3 -m zipfile -e Archive.zip artifact
cd artifact
```

The historical instructions below refer to files inside this extracted copy.
Review individual scripts before running them: for example, the original E0
shell script attempts to change CPU governors with `sudo` and expects external
project paths. The standalone E0 check below does not make those changes.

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

The archive lists dependencies in `requirements.txt`; versions are not pinned
and a complete clean installation has not yet been verified:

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

The standalone check exercises Linux's monotonic timer and percentile
calculation without the full controller stack or elevated privileges:

```bash
python E0_harness_check/test_harness_standalone.py
```

**Output**: `results/harness_summary.json`, `results/harness_trace.jsonl`

**Expected runtime**: < 1 minute

The script writes new files under `E0_harness_check/results/` in the extracted
copy. Its printed `WCET` is the maximum observed in that run, not a formal
worst-case execution-time guarantee.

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

## License

A repository-wide license has not yet been established. Contact the authors
before reusing the code or included materials.

---

**Last Updated**: 2025-11-14  
**Package Version**: 1.0  
**Paper**: Published at IEEE ICIT 2026; see the [paper DOI](https://doi.org/10.1109/ICIT64854.2026.11491157) and [`CITATION.cff`](CITATION.cff).

