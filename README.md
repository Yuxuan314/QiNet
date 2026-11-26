# QiNet: Language Models Are Native Long-Horizon Learners

**QiNet Open Research Lab**

📄 **Paper:** [`QiNet.pdf`](./QiNet.pdf)

---

## Overview

**QiNet-200T** is an open-source, **200-trillion-parameter** ultra-sparse Mixture-of-Experts foundation model (200T total parameters, 18.6B active per token, 4M-token native context) designed from the ground up as a *native long-horizon learner*.

### Key Contributions

- **Multi-Scale Horizon State Memory (HSM):** Pairs 4K sliding-window attention with four logarithmically spaced delta-rule associative memory banks ($\tau \in \{64, 1\text{K}, 16\text{K}, 256\text{K}\}$) for $O(1)$-memory, linear-time recall up to 4M tokens (95.6% causal dependency recall at 4M context).
- **Horizon-Conditioned Ultra-Sparse MoE (200T Parameters):** 128 layers with 32,768 fine-grained experts per layer routed via hierarchical Product-Key Memory (PKM) conditioned on both the current hidden state and slow HSM horizon state.
- **Native Hindsight Credit Propagation (HCP):** A critic-free, fully differentiable pretraining objective using chunked eligibility traces to propagate delayed outcome signals across $10^5$-step trajectories with only 3.1% compute overhead.
- **Open-Source Release:** Weights, `QiCorpus-42T` curriculum recipe, hierarchical expert-parallelism kernels, and evaluation suite released under Apache 2.0.

### Headline Results

| Benchmark                 | DeepSeek-V3-671B (Open) | Frontier-X (Closed) | **QiNet-200T (Open, Ours)** |
| :------------------------ | :---------------------: | :-----------------: | :-------------------------------: |
| **HorizonBench-1K** |          49.5          |        59.6        |          **74.2**          |
| **SWE-Long**        |          44.1          |        55.0        |          **68.7**          |
| **OSWorld-Ext**     |          45.8          |        56.3        |          **67.4**          |
| **ScienceLoop**     |          41.0          |        51.2        |          **64.9**          |
| **Tau-Bench-Pro**   |          62.3          |        72.4        |          **76.3**          |
| **Average**         |          48.5          |        58.9        |          **70.3**          |

---

## Citation

```bibtex
@article{qinet2026,
  title   = {QiNet: Language Models Are Native Long-Horizon Learners},
  author  = {{QiNet Open Research Lab}},
  year    = {2026},
  url     = {https://github.com/Yuxuan314/QiNet}
}
```

## License

Released under the [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0).
