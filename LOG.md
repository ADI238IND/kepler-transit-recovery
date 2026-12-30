# Project log

## 30 December 2026 — setup check with ChatGPT

Generated the repository from the organisers' template. ChatGPT ran the following checks on a local copy of the starter package in Python 3.12.

- `python -m pytest -q` passed all 13 tests.
- `python scripts/run_baseline.py --synthetic` recovered 4.20030 days for the 4.2-day input.
- `python scripts/run_injection_recovery.py --synthetic --fast` finished 80 trials. These use synthetic noise and cannot establish completeness for Kepler.
- A separate check of the supplied baseline on Kepler-10 Q1–3 from MAST triggered a period-grid cap warning. Check convergence with a finer local grid before interpreting a peak.

Next session for the participant: run notebooks 00 and 01, choose a second target, inspect the quality flags and gaps, and save a labelled plot. Record the choices and observations here.

This is a setup record only. No weekly student checkpoints are claimed.
