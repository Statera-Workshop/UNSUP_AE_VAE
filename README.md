# UNSUP_AE_VAE

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 |
| Verdict | **pass** - converged, probe above random-init |
| Metric | probe top1 = **0.7146** (reference: chance / trivial baseline = 0.6282) |
| Training loss, first 10 % → last 10 % | 440.40742 → 141.08018 |
| Compute | 0.007 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

latent 64; steps 4000

## Method and Workshop deviations

See the docstring at the top of `code/unsup.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/unsup.py --model vae
python - <<'EOF'
import json; print(json.load(open("runs/unsup_vae/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
