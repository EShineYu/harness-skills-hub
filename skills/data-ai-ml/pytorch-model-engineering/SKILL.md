---
name: pytorch-model-engineering
description: Use when designing, implementing, reviewing, or debugging PyTorch models, training loops, data loaders, autograd, precision, device placement, checkpoints, or inference pipelines.
---

# PyTorch Model Engineering

Review PyTorch systems around reproducible model and runtime contracts:

1. Identify input shapes, dtypes, devices, batch semantics, target labels, and the expected output contract.
2. Check `nn.Module` boundaries, train/eval mode, gradient flow, optimizer ownership, scheduler order, and checkpoint contents.
3. Review data loading, shuffling, splits, augmentation, leakage, seeds, and worker behavior for reproducibility.
4. Make device placement, mixed precision, memory use, distributed assumptions, and fallback behavior explicit.
5. Separate training metrics from representative evaluation metrics; verify inference preprocessing and postprocessing match training.
6. Validate with a small deterministic fixture, representative metrics, checkpoint restore, and the project's performance or deployment checks.

Do not treat a decreasing training loss or a successful forward pass as proof that the model pipeline is correct.
