# Archived Pilot Study (v0 / v1)

This folder preserves the original November 3-market Polymarket pilot (`iran`, `maduro`, `nobel` vs matched BTC controls) and pre-registered v0/v1 null tests (`Gate 1` / `Gate 2`) for historical reproducibility.

For the full **PMIT Dataset v2.0.0** (`111` cases, `280` claims, `72.7M` fills, Kalshi public market bars, benchmarks), see the root [`README.md`](../README.md) and [`dataset/release/`](../dataset/release/).

## Running Pilot Tests
```bash
cd pilot
python3 -m pytest -q tests
```
