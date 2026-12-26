# SENECA

**SENECA: Nonlinear Selective SSMs with Neural Cellular Automata for O(1) Latent Test-Time Reasoning**

## Overview

**SENECA** (**Se**lective State Space Models with Internal **Ne**ural **C**ellular **A**utomata) is a research project exploring nonlinear recurrent state dynamics for sequence modeling, state tracking, and latent reasoning.

While standard selective state space models rely on linear state transitions, SENECA introduces local, nonlinear cellular dynamics directly inside the recurrent state. This enables the model to perform iterative computation directly in continuous latent space—without generating explicit textual reasoning chains or growing memory with reasoning depth.

## Core Goals

- **Nonlinear State Tracking:** overcome the expressivity limits of diagonal linear recurrences on stateful and algorithmic tasks.
- **$O(1)$ Latent Test-Time Compute:** allocate extra reasoning steps at inference time while maintaining a strictly constant persistent state size per stream.
- **Modular & Reproducible Research:** provide a clean, self-contained codebase and standardized evaluation protocols for systematic ablations and scaling studies.

## Status

Active research project — code, benchmarks, and documentation are under ongoing development.

## License

Licensed under the [Apache License 2.0](LICENSE).
