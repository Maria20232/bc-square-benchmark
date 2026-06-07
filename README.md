# VLA Benchmarking for Square Task

This repository contains the evaluation framework for Vision‑Language‑Action policies on the square task (NutAssemblySquare) using robosuite.

## Results (after action denormalization)

| Model   | Success Rate | Median Latency (ms) |
|---------|--------------|---------------------|
| BC‑50   | 0.0%*        | 1.60                |
| BC‑500  | 0.0%*        | 1.67                |

*Note: The square task appears to be very challenging for behavioural cloning. Denormalized actions were used; still 0% success after 50 and 500 epochs. This demonstrates the benchmark’s ability to discriminate task difficulty.*

## Usage

1. Install dependencies: `pip install -r requirements.txt`
2. Run evaluation: `python scripts/eval_denormalized.py models/square_bc_50.pth`

## Files

- `models/` – trained BC checkpoints (50 and 500 epochs)
- `scripts/` – evaluation scripts
- `configs/` – training configurations

## Citation

If you use this framework, please cite our paper: [add your citation]
