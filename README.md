# SLNN-Assisted Decoding for STT-MRAM

Code for our paper **"SLNN-Assisted Decoding of a 7/9-Rate Sparse Code for Reliable STT-MRAM"**, accepted at ICEBA 2026 and to appear in Springer's Lecture Notes in Electrical Engineering (LNEE). The paper link will be added once it is online.

The idea: replace the Euclidean lookup decoder of the 7/9-rate sparse code with a small feed-forward network (16,288 parameters, 9 → 128 → 64 → 32 → 128 classes), and also use it as the inner decoder under a BCH(31,16) outer code. Everything is simulated in Python/PyTorch on an STT-MRAM channel with write errors, read disturbance and resistance spread `sigma_mu`. We compare BER and FER against:

- no coding (hard threshold)
- BCH only
- sparse code with the original ML/Euclidean decoder
- BCH + sparse code with the network as the inner decoder

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Running

Sweep `sigma_mu` from 10% to 15% with `P1 = 2e-4`:

```bash
python run_all_curves.py
python run_all_curves.py --sigmas 9 10 11      # pick your own points
```

Sweep `P1` at a fixed `sigma_mu`:

```bash
python run_all_curves.py --p1-sweep-only --p1-sigma 10
python run_all_curves.py --p1-sweep-only --p1-sigma 9 --skip-only-bch   # Fig. 6 setting
```

The model checkpoint (`models/deep_ffnn_model.pt`) is not in the repo. On the first run, the script trains it: one network on 1.5M samples mixed over `sigma_mu` = 8–15%, up to 30 epochs. This takes a while on CPU. After that, the saved checkpoint is reused. Use `--retrain` to train from scratch again, or `--finetune` to keep training the existing model (you can't use both). `--help` lists the other options.

Results go to `results/` as CSV, along with a JSON manifest of the settings used. The CSVs we used for the paper figures are already there. The MATLAB scripts in `matlab/` redraw the BER/FER figures from those numbers.

The seed is fixed to 42.

## Layout

```
run_all_curves.py   main script: training, simulation, all curves
paper79/            channel model, codebook, BCH + sparse helpers, distance decoders
matlab/             plotting scripts for the paper figures
results/            CSV results and run manifests
tests/              pytest checks for the decoders
```

## License

MIT
