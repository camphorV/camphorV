### Apoorv Bhardwaj

Second-year B.Tech CSE undergraduate at Manipal Institute of Technology, Manipal, working on connectome-constrained reinforcement learning, neural computation, LLM security, and controlled empirical evaluations.

Website: [camphorv.github.io](https://camphorv.github.io/) · [LinkedIn](https://www.linkedin.com/in/bhardwajapoorv) · `notapoorvbhardwaj@gmail.com`

#### Focus Areas

- **Connectome-Constrained RL:** Training recurrent agents whose connectivity follows biological wiring graphs rather than unconstrained dense layers.
- **Neural Computation & Interpretability:** Encoding discrete algorithms directly in ReLU network weights and measuring how network width bounds gradient-descent learnability.
- **Self-Repairing Models:** Running controlled perturbation studies on neural cellular automata to isolate local state-propagation limits.
- **LLM Security & Empirical Evaluation:** Running prompt-injection, jailbreaking, failure-mode, and knowledge-distillation evaluations with pre-registered baselines.

#### Selected Work

- **[Fly-Wired Pilot](https://github.com/camphorV/fly-wired-pilot)** — Recurrent PPO agent constrained to a signed FlyWire v783 eye-to-steering connectome (1,842 cell types, 42K connections) rather than dense unconstrained layers, benchmarked via a pre-registered experiment against structure-matched rewired baselines and a parameter-matched GRU. Includes a GPU environment and an interactive [browser simulator](https://camphorv.github.io/fly-wired-pilot/). *(PyTorch, JavaScript)*
- **[Neuato](https://github.com/camphorV/neuato)** — Neural cellular automata trained to grow and regenerate pixel-art sprites, evaluated across 1,736 paired trials on 119 models to separate cut-size effects (96% recovery on 7x7 cuts vs. 75% on 9x9 cuts) from perturbation distance. Includes an [interactive repair report](https://camphorv.github.io/neuato/). *(PyTorch, JavaScript)*
- **[TinyRM-8](https://github.com/camphorV/tinyrm-8)** — Bit-exact 8-bit register machine and ALU encoded in ReLU weights at 98.3% parameter sparsity with zero drift across 65,536 exhaustive adder pairs and 1,005 sequential steps, paired with width-sweep learnability experiments and a FastAPI state visualizer. *(PyTorch, FastAPI)*
- **[Auto-LyricsGPT](https://github.com/camphorV/Auto-LyricsGPT)** — 30.0M-parameter decoder-only Transformer implemented in PyTorch without high-level model wrappers (6 layers, 6 heads, 384-dim, 256-token context, Pre-LayerNorm, weight tying, GPT-2 BPE), pre-trained on 21.2M poem characters (4.63 val loss) and fine-tuned on 1.88M rap tokens (3.98 val loss), alongside 7.0M–51.2M scaling runs. Includes [project site](https://camphorv.github.io/Auto-LyricsGPT/). *(PyTorch, Transformers)*
- **[Kerdos](https://github.com/camphorV/kerdos)** — Relational risk-scoring and contagion-prevention platform for Joint-Liability Group microfinance lending combining graph neural networks with tabular credit models. *(Flutter, Python)*
- **[Distilling Vision Transformers](https://github.com/camphorV/distilling-vision-transformers)** — Empirical comparison of knowledge distillation methods for Vision Transformers on CIFAR-100 across 10%–100% training-data scales. *(PyTorch, Gradio)*
