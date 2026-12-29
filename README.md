# SLNN-Assisted Decoding for STT-MRAM

PyTorch implementation of our paper **SLNN-Assisted Decoding of a 7/9-Rate Sparse Code for Reliable STT-MRAM** (ICEBA 2026). The single-label neural network (SLNN) uses nine cell resistance readings to select one of 128 valid codewords and recover the original seven bits.

<p align="center">
  <img src="figures/fig1.png" width="660" alt="Fig. 1. A 7/9-rate sparse encoder, the cascaded STT-MRAM channel and the SLNN decoder.">
</p>
<p align="center">
  <img src="figures/fig2.png" width="840" alt="Fig. 2. The SLNN predicts a codeword index through three hidden layers of 128, 64 and 32 neurons. A lookup table maps the index to seven bits.">
</p>

## Run

```bash
pip install -r requirements.txt
python run_all_curves.py
python run_all_curves.py --p1-sweep-only --p1-sigma 10
```

The first run trains the model and varies the resistance spread. The second reuses the checkpoint and varies the write error probability at a fixed 10% resistance spread. See [results](results/) for BER and FER data and [matlab](matlab/) for plotting scripts.

[MIT License](LICENSE)
