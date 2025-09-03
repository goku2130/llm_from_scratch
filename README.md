# CS336 Assignment 1 – Transformer Language Model (From Scratch)

This repository contains my implementation of **CS336 Assignment 1 (Spring 2025)**: building a Transformer Language Model (LM) from scratch.  
The goal of this project is to implement all components of a modern Transformer LM step by step — including the tokenizer, model, optimizer, and training loop — while learning how each piece works at a low level.

---

## Assignment Overview

The assignment is divided into four major parts:

1. **Byte-Pair Encoding (BPE) Tokenizer**  
   - Train a byte-level BPE tokenizer on TinyStories / OpenWebText.  
   - Encode & decode text into integer IDs.  

2. **Transformer Language Model**  
   - Implement embeddings, Transformer blocks, attention, feed-forward layers, and Rotary Position Embeddings (RoPE).  
   - Build a full decoder-only Transformer LM.  

3. **Loss Function & Optimizer**  
   - Implement cross-entropy loss.  
   - Implement the AdamW optimizer from scratch.  

4. **Training & Evaluation**  
   - Train the LM on TinyStories and OpenWebText.  
   - Generate samples & compute perplexity.  
   - Submit perplexities to the public leaderboard.

---

## Repository Structure

cs336_basics/ # My implementations (empty starter folder provided by instructors)
adapters.py # Glue code to connect my implementations to the test suite
tests/ # Instructor-provided tests (do not edit)
data/ # Datasets (TinyStories, OpenWebText)

## Setup Instructions

1. Clone the course starter repo:

   ```bash
   git clone https://github.com/stanford-cs336/assignment1-basics.git
   cd assignment1-basics
    ```

2. Install dependencies:
    ```bash
    uv venv
    uv pip install -r requirements.txt
    ```

3. Download datasets:

    TinyStories: [Eldan & Li, 2023]

    OpenWebText: [Gokaslan et al., 2019]

Follow instructions in the assignment PDF.

## Running Tests

Each component must pass the provided test suite. For example:
```bash
uv run pytest tests/test_train_bpe.py
uv run pytest tests/test_tokenizer.py
uv run pytest -k test_transformer_block
```