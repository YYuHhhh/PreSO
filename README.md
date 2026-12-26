<h1 align="center">PreSO</h1>
<p align="center"><strong>Privileged Representation Isolation for On-Policy Self-Distillation</strong></p>
<p align="center">🎉 PreSO has been accepted at <strong>ICLR 2027</strong>!</p>

<p align="center">
  <a href="https://arxiv.org/abs/2610.14001"><strong>arXiv</strong></a>
</p>

## TL;DR

**What can a model learn from a hint it won’t see at inference time?** PreSO compares the model’s hidden states with and without a short hint along its own reasoning trajectory. It projects the difference onto a low-rank subspace learned from related problems and uses the projected change to guide self-distillation.

Across five math benchmarks, PreSO improves mean peak accuracy over the base model by **6.8, 9.0, and 10.0 percentage points** on Qwen3-1.7B, 4B, and 8B, respectively.

**Code release** — We will open-source the code once it clears internal review.

## Training curves

These curves come from an additional 500-step run with the same settings as our main experiments.

![PreSO training curves over 500 steps. The shaded region marks the first 150 warm-up steps.](assets/PreSO-training-curves.png)
# PreSO
