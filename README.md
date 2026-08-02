# Seq2Seq Chatbot with Attention

A sequence-to-sequence chatbot using GRU encoder-decoder architecture with Luong attention.

## Overview
Implements a Seq2Seq chatbot with:
- Bidirectional GRU encoder
- Luong attention mechanism
- Beam search decoding

## Setup
```bash
pip install -r requirements.txt
```

## Usage

**Training:**
```bash
python main.py --train path/to/corpus.txt --iteration 10000
```

**Interactive Testing:**
```bash
python main.py --test path/to/saved_model.tar --input
```

## Arguments
| Flag | Description | Default |
|------|-------------|---------|
| `--train` | Path to training corpus | — |
| `--iteration` | Number of training iterations | 10000 |
| `--hidden` | Hidden size of GRU | 256 |
| `--layer` | Number of GRU layers | 1 |
| `--batch_size` | Batch size | 64 |
| `--learning_rate` | Learning rate | 0.01 |
| `--beam` | Beam search width (1 = greedy) | 1 |
