 # LLM4Rocq — AI-Powered Theorem Proving with the Rocq Prover

  We build open-source tools that connect large language models to the
  [Rocq](https://rocq-prover.org) (formerly Coq) proof assistant —
  from interactive proof development to large-scale ML training pipelines.

  ## Tools

  | Project | Description |
  |---------|-------------|
  | [Pytanque](https://github.com/LLM4Rocq/pytanque) | Python API for lightweight communication with Rocq via coq-lsp — backbone of the other tools |
  | [Rocq-MCP](https://github.com/LLM4Rocq/rocq-mcp) | MCP server that gives AI agents direct access to the Rocq prover: compile, step through proofs, query the environment, and verify results |
  | [rocq-mcp-evolve](https://github.com/LLM4Rocq/rocq-mcp-evolve) | Minimal MCP server written in OCaml on the Rocq runtime API: live proof sessions with step / try / rollback, automation finishers, and whole-file checking — outperforms Rocq-MCP on miniF2F-Rocq ([dashboard](https://llm4rocq.github.io/rocq-mcp-evolve/)) — [arXiv:2609.39544](https://arxiv.org/abs/2609.39544) |
  | [Rocq Skills](https://github.com/LLM4Rocq/rocq-skills) | Host-agnostic workflow pack (Claude Code, Codex, Gemini CLI, Cursor, …) with prove / review / golf loops, library search, and safety guardrails |
  | [MathComp-Skills](https://github.com/LLM4Rocq/mathcomp-skills) | Agent skill for writing idiomatic MathComp / MathComp-Analysis code |
  | [rocq-ml-toolbox](https://github.com/LLM4Rocq/rocq-ml-toolbox) | Scalable inference server, proof/AST parser, Docker helpers, and safe proof-checking for ML training pipelines |

  ## Benchmarks & Results

  | Project | Description |
  |---------|-------------|
  | [Lean-Rocq-bench](https://github.com/LLM4Rocq/lean-rocq-bench) | 46 problems (from PutnamBench and CombiBench) stated in both Lean 4 / Mathlib and Rocq / MathComp, to compare provers across the two systems on the same problems |
  | [miniF2F-rocq](https://github.com/LLM4Rocq/miniF2F-rocq) | Rocq translation of the miniF2F benchmark (from Lean/Isabelle) — [arXiv:2503.04763](https://arxiv.org/abs/2503.04763) |
  | [Putnam2025-Rocq](https://github.com/LLM4Rocq/Putnam2025-Rocq) | 2025 Putnam Competition — 12/12 problems formalized and proved — [arXiv:2603.20405](https://arxiv.org/abs/2603.20405) |
  | [mathcomp-qbs](https://github.com/LLM4Rocq/mathcomp-qbs) | Rocq / MathComp analysis formalization of Quasi-Borel Spaces (QBS) |
  | [icones-rocq](https://github.com/LLM4Rocq/icones-rocq) | Rocq / MathComp analysis formalization of *Integration in Cones* (Ehrhard & Geoffroy, LMCS 2025) |
  | [mathcomp-eulerian](https://github.com/LLM4Rocq/mathcomp-eulerian) | Rocq / MathComp formalization of permutation descent statistics, Eulerian numbers, and the set-refined β-numbers |
  | [small-prime-gap](https://github.com/LLM4Rocq/small-prime-gap) | Rocq mechanisation of the computer-aided step of Proposition 4.3 (2) in Maynard's "Small gaps between primes" (AITP 2026) — [HAL](https://hal.science/hal-05766713) |

  ## Research Projects

  | Project | Description |
  |---------|-------------|
  | [CRRRocq](https://github.com/LLM4Rocq/crrrocq) | Chain-of-thought + RAG + recursive tool calling for Rocq proofs |
  | [Babel-Formal](https://github.com/LLM4Rocq/babel-formal) | Cross-prover proof translation between Rocq and Lean |
  | [LLM4Docq](https://github.com/LLM4Rocq/LLM4Docq-MathComp) | Automatic docstring generation for MathComp |
  | [NLIR](https://github.com/LLM4Rocq/nlir) | Natural-language intermediate representations for Rocq proving (NeurIPS 2024 MATH-AI) |

  ## Publications
  - **PPDL: LLM-Based Flows as Probabilistic Programs**
    Mandel, Baudart, Vaziri, Hirzel. *ICML 2026* [OpenReview](https://openreview.net/forum?id=37hqMR7Cbx)
  - **Library Before Proof: Making LLM-Generated Rocq Usable by Mathematicians**
    Baudart, Lelarge. *ICML 2026 workshop AI4Research* [OpenReview](https://openreview.net/forum?id=uHPxM9N0Il)
  - **Growing an Agent/Prover Interface: Evolutionary Tool Design for Cost-Efficient Theorem Proving in Rocq and Lean**
    Viennot, Baudart, Lelarge. *Preprint, 2026.* [arXiv:2609.39544](https://arxiv.org/abs/2609.39544)
  - **A Case Study in Mechanizing Computer-Aided Proofs: Small Gaps Between Primes**
    Baudart, Mahboubi. *AITP 2026.* [HAL](https://hal.science/hal-05766713)
  - **NLIR: Natural Language Intermediate Representation for Mechanized Theorem Proving**
    Teodorescu, Baudart, Gallego Arias, Lelarge. *NeurIPS 2024 Workshop MATH-AI.* [HAL](https://hal.science/hal-04886208)
  - **MiniF2F in Rocq: Automatic Translation Between Proof Assistants — A Case Study**
    Viennot, Baudart, Gallego Arias, Lelarge. *NeurIPS 2025 Workshop MATH-AI.* [arXiv:2503.04763](https://arxiv.org/abs/2503.04763)
  - **Babel-Formal: Translation of Proofs between Lean and Rocq**
    Stoskopf, Cohen, Tabareau. *NeurIPS 2025 Workshop MATH-AI.* [HAL](https://hal.science/hal-05342510/)
  - **Tacq: Context Aware Tactic Recommendation for Rocq**
    Viennot, Baudart, Gallego Arias, Lelarge, Stoskopf. *JFLA 2026.* [HAL](https://ens-lyon.hal.science/hal-05428141v1)
  - **LLM4Docq: Bootstrapping Documentation for MathComp with LLMs and Expert Feedback**
    Stoskopf, Viennot, Cohen. *Rocqshop@ITP 2025.* [Abstract](https://coq-workshop.gitlab.io/2025/files/EA9.pdf)
  - **Putnam 2025 — Rocq Formalization**
    [arXiv:2603.20405](https://arxiv.org/abs/2603.20405)
