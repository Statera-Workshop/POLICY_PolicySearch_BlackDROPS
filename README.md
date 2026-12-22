# POLICY_PolicySearch_BlackDROPS

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `not_applicable (learning algorithm)` |
| Learning paradigm (method) | reinforcement (model-based) |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 3/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | synthetic reaching demonstrations / simulated pendulum (code/robot.py) |
| Verdict | **pass** - return clearly above the random episode |
| Metric | mean return, last 3 episodes = **-1322.3909** (reference: chance / trivial baseline = -1593.8212) |
| Compute | 0.028 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 3/4 pass |


## Notes

Black-DROPS: GP model + CMA-ES policy search on model roll-outs (black-box, noise-robust); Workshop: own pendulum, own small CMA-ES, 20 roll-outs per evaluation; returns [np.float64(-1593.8), np.float64(-1354.5), np.float64(-1487.1), np.float64(-1366.6), np.float64(-1235.8), np.float64(-1301.8), np.float64(-1500.2), np.float64(-1361.7), np.float64(-1605.3), np.float64(-1355.3), np.float64(-1472.8), np.float64(-1333.9), np.float64(-1160.4)]; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/robot.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/robot.py --model black_drops
python - <<'EOF'
import json; print(json.load(open("runs/rp_black_drops/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
