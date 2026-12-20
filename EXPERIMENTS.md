# EXPERIMENTS.md — Active Research Sandbox (`experiments/v1.03-candidates`)

This branch is the open experimentation sandbox for candidate improvements targeting future **GigaBTC** releases (`v1.03` / `v1.10`).

- **`main`** always stays frozen on the latest verified production baseline (`GigaBTC v1.02`, Ensemble E 1–48M: Log-RMSE `0.364`, MdAE `27%`, Bias `0%`, 80% Cov `0.73`, Pinball `L_0.80 = 0.185`).
- **`experiments/v1.03-candidates`** hosts open hypotheses and candidate experiments that external researchers and autonomous AI agents can test, fork, and benchmark immediately.

## How to Test an Idea in 1 Command

```bash
git checkout experiments/v1.03-candidates
# Edit model/*.py (never alter benchmark.py or eval_results.json)
python3 verify_candidate.py
```

Every candidate must pass `Causality / Anti-Leakage Check: PASS (max_abs_diff = 0.0)` and demonstrate a verified out-of-sample walk-forward improvement over `eval_results.json` before promotion to `main`.

---

## Active Open Candidate Tracks

### Track 1 — Long-Horizon Corridor Calibration (`48M–60M`, Target: `v1.03`)
- **Problem:** Real-time 80% interval coverage is well-calibrated through `36M` (`12M: 0.77`, `24M: 0.73`, `36M: 0.73`), but drops at `48M` (`0.44`, `n=20`) and `60M` (`0.31`, `n=15`).
- **Goal:** Improve `48M–60M` out-of-sample coverage toward `~0.75–0.80` while keeping `1–36M` Pinball Loss (`L_0.80`) flat or lower and remaining strictly non-parametric.
- **Target File:** `model/corridor.py`

### Track 2 — Macro Regime Conditioning (`BTC / DXY` & Liquidity, Target: `v1.10`)
- **Problem:** Strong U.S. Dollar tightening cycles (`dxy_broad`, `dxy_6m_logchg`) and global liquidity shifts compress upside tails and steepen drawdowns.
- **Goal:** Test a strictly causal, low-degree-of-freedom macro regime adjustment using existing lagged panel columns (`m2_lag2`, `m2_yoy_lag2`, `dxy_broad`, `dxy_6m_logchg`).
- **Target Files:** `model/component_a.py`, `model/ensemble.py`

### Track 3 — On-Chain Valuation Conditioning (`MVRV`, `Realized`, `Hash Ribbon`, Target: `v1.10`)
- **Problem:** Deep-value troughs (`mvrv < 1.0`) and late-cycle euphoria exhibit asymmetric forward return distributions.
- **Goal:** Test causal, low-parameter conditioning that improves `1–48M` Log-RMSE or `L_0.80` Pinball Loss without overfitting the 4 completed halving cycles.
- **Target Files:** `model/component_b.py`, `model/corridor.py`

### Track 4 — Regime-Aware Probabilistic DCA Zones
- **Problem:** Static quantile thresholds treat early recovery and late-cycle expansion symmetrically.
- **Goal:** Evaluate regime-conditioned quantile bands that preserve milestone stability (`Road to $1M`) while improving tail calibration.

---

## Promotion Gate to `main`
1. `python3 verify_candidate.py` reports `PASS` (`max_abs_diff == 0.0`).
2. Strict walk-forward improvement on `1–48M` (`Log-RMSE` and/or `Pinball Loss L_0.80`) with no hidden degradation on shorter horizons.
3. Full corridor (`q10/q50/q90`) and milestone impact diff documented in the Pull Request.
