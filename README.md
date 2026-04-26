# HTGM v2 Hindi LLM – Session 18 | 155+ Hours Training Progress

## Overview

Session 18 of HTGM v2 Hindi LLM training is now completed.

This session focused on stable checkpoint continuation, stronger optimization consistency, and pushing the model beyond the important 40K+ optimizer steps milestone.

After 155+ total training hours, the model is showing better consistency, stable validation performance, controlled perplexity, and stronger long-session reliability.

This repository documents the real progress of building a Hindi LLM from scratch using a GPT-style Transformer architecture.

---

## Session Information

- Session Number: 18
- Total Training Time: 155+ Hours
- Total Sessions Completed: 18
- Major Milestone: 40K+ Optimizer Steps Crossed

---

## Technical Details

- Model Name: HTGM v2
- Type: Hindi Large Language Model (Hindi LLM)
- Architecture: GPT-style Transformer
- Model Size: 163.4M Parameters
- Sequence Length: 2048
- Vocabulary Size: 100,000
- Dataset Size: ~41GB
- Dataset Source: AI4Bharat Sangrah + Manual Cleaning
- Training Platform: Kaggle
- GPU: 2x T4
- Tokenizer: Hugging Face BPE-based Tokenizer

---

## Training Progress

- Total Planned Optimizer Steps: 923,382
- Resumed From Checkpoint Step: 1,249,222
- Current Training Step: 40,279+
- Mid Checkpoint Saved: ckpt_s40000.pt
- Final Checkpoint Saved: ckpt_final_s1288930.pt

---

## Dataset Used

### Loaded Chunks

- chunk_1.txt
- chunk_2.txt
- chunk_3.txt

---

## Training Metrics

### Core Metrics

- Training Loss: 4.1195
- Earlier Observed Loss: 3.8403
- Final Validation Loss: 4.9291
- Final Validation Perplexity (PPL): 138.25
- Training Perplexity: 61.53

### Optimization Metrics

- Learning Rate: 3.72e-05
- Gradient Global Norm: 0.3241
- Tokens Per Second: ~2901

---

## Checkpoint Strategy

Training resumed from a previous checkpoint instead of restarting from scratch.

### Benefits

- Safe long training workflow
- Stable continuation across sessions
- Hyperparameter testing without losing progress
- Reliable optimizer and scheduler recovery

This makes long Hindi LLM experiments practical and efficient.

---

## Observations

### What Improved

- Validation remains stable near 4.92
- Perplexity stays controlled near 138
- 40K+ optimizer steps milestone achieved
- Gradient norm remains stable
- GPU performance stayed strong
- No major crashes
- W&B monitoring active
- Smooth checkpoint saving

### Why It Matters

Crossing 40K+ steps is important, but maintaining validation quality matters even more.

This session proves that better optimization is more valuable than simply training longer.

---

## Current Status

- Training is stable
- Validation remains strong
- Model learning quality is improving
- Long-session reliability is strong

Still not production-ready, but the foundation is becoming much stronger.

---

## Next Steps

- Apply Supervised Fine-Tuning (SFT)
- Improve instruction-following capability
- Better dataset structuring
- Continue longer training sessions
- Improve response quality and coherence

---

## Author

Mahesh Editor  
India AI Official

---

## Build in Public

This project is shared publicly to document real AI development, not just final results.

Every checkpoint, problem, fix, and improvement is part of the journey.
