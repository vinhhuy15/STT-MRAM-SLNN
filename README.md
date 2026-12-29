# SLNN-Assisted Decoding for STT-MRAM

PyTorch implementation of our paper **SLNN-Assisted Decoding of a 7/9-Rate Sparse Code for Reliable STT-MRAM** (ICEBA 2026). The single-label neural network (SLNN) uses nine cell resistance readings to select one of 128 valid codewords and recover the original seven bits.

<p align="center">
  <img src="figures/fig1.png" width="660" alt="Fig. 1. A 7/9-rate sparse encoder, the cascaded STT-MRAM channel and the SLNN decoder.">
</p>
<p align="center">
  <img src="figures/fig2.png" width="840" alt="Fig. 2. The SLNN predicts a codeword index through three hidden layers of 128, 64 and 32 neurons. A lookup table maps the index to seven bits.">
</p>

## Abstract

Spin-transfer torque magnetic random-access memory (STT-MRAM) is a promising non-volatile memory technology, but its reliability remains constrained by asymmetric write failures and read errors, which conventional maximum-likelihood (ML) decoders struggle to correct efficiently. This paper proposes a single-label neural network (SLNN)-based decoder for the existing 7/9-rate sparse code as a data-driven alternative to conventional ML decoding. The approach reformulates sparse-code decoding as a 128-class single-label classification problem, enabling the network to directly learn the nonlinear mapping between noisy received vectors and valid sparse codewords using the soft information of the received signals. A lightweight feedforward neural network is adopted to preserve low implementation complexity. Simulation results show that, compared with the conventional sparse-code decoder, the proposed decoder reduces the bit-error rate (BER) and frame-error rate (FER) by 65.9% and 65.2%, respectively, under a resistance-variation sweep, and by 75.8% and 75.2%, respectively, under a write-error-probability sweep. These results confirm the effectiveness of codeword-level neural decoding for improving STT-MRAM reliability.

## Run

```bash
pip install -r requirements.txt
python run_all_curves.py
python run_all_curves.py --p1-sweep-only --p1-sigma 10
```

The first run trains the model and varies the resistance spread. The second reuses the checkpoint and varies the write error probability at a fixed 10% resistance spread. See [results](results/) for BER and FER data and [matlab](matlab/) for plotting scripts.

[MIT License](LICENSE)
