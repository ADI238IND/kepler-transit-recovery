# Project log

## 30 December 2026 — setup check with ChatGPT

Generated the repository from the organisers' template. ChatGPT ran the following checks on a local copy of the starter package in Python 3.12.

- `python -m pytest -q` passed all 13 tests.
- `python scripts/run_baseline.py --synthetic` recovered 4.20030 days for the 4.2-day input.
- `python scripts/run_injection_recovery.py --synthetic --fast` finished 80 trials. These use synthetic noise and cannot establish completeness for Kepler.
- A separate check of the supplied baseline on Kepler-10 Q1–3 from MAST triggered a period-grid cap warning. Check convergence with a finer local grid before interpreting a peak.

Next session for the participant: run notebooks 00 and 01, choose a second target, inspect the quality flags and gaps, and save a labelled plot. Record the choices and observations here.

This is a setup record only. No weekly student checkpoints are claimed.

## 30 December 2026 — period-grid diagnostic with ChatGPT

The starter script capped the 0.5–10 day search at 200,000 periods. To check the peak location, ChatGPT reran the same script on the same 9,828 samples with a narrow interval around the peak. The input used MAST Kepler long-cadence KIC 11904151 quarters 1–3, read with Lightkurve, stitched and stripped of NaNs. The median window stayed at 0.5 days.

| Local oversampling | Peak period (days) |
| --- | ---: |
| 1 | 0.83749790 |
| 3 | 0.83749987 |
| 6 | 0.83749972 |

The two finest grids differ by about 0.013 seconds using unrounded values. That's a numerical check on this peak only. It doesn't give a period uncertainty or establish how often a blind search would find the signal. In particular, centring a search on an injected period would bias recovery upwards.

To repeat the diagnostic with the same time, flux and flux_err columns, run the command below with oversampling 1, 3 and 6, changing the output folder each time.

```bash
python scripts/run_baseline.py --csv data/q1-q3.csv --rstar 1.065 --rstar-err 0.009 --min-period 0.836 --max-period 0.839 --window 0.5 --oversample 6 --outdir results/local6
```

The CSV is a local input and is excluded from Git. The radius arguments are the starter example values. Verify stellar parameters independently before using any fit in the report.
