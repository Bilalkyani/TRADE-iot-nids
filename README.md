# TRADE: Replay, Adversarial Alignment and Distillation for Incremental IoT NIDS

Code additions and paper source for **TRADE: Trade-offs of Replay, Adversarial Alignment and
Distillation for Evolving IoT Network Intrusion Detection** (EE-981, NUST SEECS, Fall 2026).

We extend the public JointFT-Mem baseline of Cerasuolo et al.
([jmpr0/incremental-nids](https://github.com/jmpr0/incremental-nids), MIT license) with:

- **KD**: knowledge distillation from a frozen Task 0 model (`jointft_kd`)
- **DANN**: domain-adversarial training with a gradient-reversal layer (`jointft_dann`)
- **KD + DANN** combined (`jointft_dann_kd`)

Task sequence: IoT-NIDD (Task 0) to ToN-IoT (Task 1), Lopez17CNN, 100 exemplars, seeds 1, 2, 3.

## Main result (task-aware accuracy after Task 1, mean over 3 seeds, %)

| Configuration | Task 0 | Task 1 | Average | Forgetting |
|---|---|---|---|---|
| Baseline (JointFT-Mem) | 33.78 | 96.46 | 65.12 | 57.46 |
| + KD (beta = 0.3) | 56.22 | 92.24 | 74.23 | 35.01 |
| + DANN (lambda_max = 0.3) | 27.87 | 93.16 | 60.52 | 63.36 |
| + DANN + KD | 30.86 | 92.75 | 61.81 | 60.38 |

Limits: three seeds, one shared train/test split, two tasks. See the paper for details.

## Repository layout

- `src_additions/`: our approach files; copy them into `src/approach/` of the upstream repo (see its README).
- `paper/`: LaTeX source, bibliography and figure script.
- `third_party/`: upstream license text.

## How to reproduce

1. Clone the upstream code: `git clone https://github.com/jmpr0/incremental-nids`
2. Copy the files from `src_additions/` into its `src/approach/` folder.
3. From its `src/` folder, run the baseline:
   `python3 main.py --exp-name src_iot-nidd_dst_ton-iot --results-path ../results/ --datasets iot_nidd ton_iot --fields PL IAT DIR WIN --num-pkts 10 --batch-size 64 --nepochs 10 --save-models --network Lopez17CNN --approach jointft --seed 1 --num-exemplars 100`
4. Run our variants with `--approach jointft_kd`, `jointft_dann` or `jointft_dann_kd` (plus the weight options defined in our files), for seeds 1, 2, 3.

## License

MIT, see `LICENSE`. Parts derived from the upstream project keep its MIT notice (see `NOTICE`).

## Citation

See `CITATION.cff`.
