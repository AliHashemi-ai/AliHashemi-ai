<div align="center">
  <img src="assets/banner.svg" alt="Ali Hashemi, Senior LLM Researcher and Tech Lead" width="100%">
</div>

<br>

I am a Senior LLM Researcher and Tech Lead at [Multiverse Computing](https://multiversecomputing.com/). I work on making model quality measurable, so that compressed and post-trained LLMs ship with evidence instead of guesses. Before LLMs, I did a Ph.D. at TU Berlin on hierarchical Bayesian learning and worked on brain imaging at Charité and QAI Labs. At BIFOLD I worked on distilling foundation models.

## What I work on

- **Evaluation and release gates.** Benchmark design, eval harnesses, LLM-as-judge grading, regression testing and failure analysis that decide whether a model is ready to ship.
- **Model factory.** I lead the evaluation part of the [model factory](https://multiversecomputing.com/model-factory), one system for data preparation, training and evaluation. [Try the interactive demo](https://multiversecomputing.com/model-factory/demo).
- **Compression and distillation.** Knowledge distillation, block removal and quantization-aware healing for compressed LLMs, plus collaborations on compression and evaluation of [HyperNova 60B](https://huggingface.co/MultiverseComputingCAI/Hypernova-60B-2605) and [Pulsar 16B](https://huggingface.co/MultiverseComputingCAI/Pulsar-16B-BF16).
- **Pretraining and post-training.** Pretraining of large mixture-of-experts models on H200 and B300 clusters, and post-training with SFT, RLHF, DPO and GRPO.
- **Agentic coding workflows.** Multi-agent coding setups with Claude Code and Codex CLI, with quality gates for AI-written code.

## Featured

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/AliHashemi-ai/awesome-llm-engineering">awesome-llm-engineering</a></b><br>
      A curated reading list and notes on LLM training, data, evaluation, inference and systems.
    </td>
    <td width="50%" valign="top">
      <b><a href="https://alihashemi-ai.github.io/">alihashemi-ai.github.io</a></b><br>
      My website: projects, publications and CV, built with Hugo.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/CompactifAI/Full-Chunked-KL-Loss">Full-Chunked-KL-Loss</a></b><br>
      A fully chunked KL loss kernel that cuts VRAM usage for knowledge distillation of LLMs.
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/braindatalab/BSI-Zoo">BSI-Zoo</a></b><br>
      A benchmark of brain source imaging methods. I am a main contributor.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/AliHashemi-ai/Dugh-NeurIPS-2021">Dugh-NeurIPS-2021</a></b><br>
      Code for efficient hierarchical Bayesian inference for spatio-temporal regression models (NeurIPS 2021).
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/AliHashemi-ai/FUN-Learning">FUN-Learning</a></b><br>
      Code for joint hierarchical Bayesian learning of full-structure noise for brain source imaging.
    </td>
  </tr>
</table>

## Selected publications

- [Quantization-Aware Healing: A Practical Recipe for Recovering Compressed, 4-Bit LLMs](https://arxiv.org/abs/2608.20953), arXiv 2026
- [Efficient Knowledge Distillation for LLMs: Offline Top-K Logits and a Fused Chunked KL Loss](https://arxiv.org/abs/2608.03796), arXiv 2026
- [LLM Compression by Block Removal with Constrained Binary Optimization](https://arxiv.org/abs/2602.00161), arXiv 2026
- [Distilling Lightweight Domain Experts from Large ML Models by Identifying Relevant Subspaces](https://arxiv.org/abs/2601.05913), arXiv 2026
- [How forgiving are M/EEG inverse solutions to noise level misspecification?](https://doi.org/10.1109/TBME.2026.3716156), IEEE TBME 2026
- [Efficient hierarchical Bayesian inference for spatio-temporal regression models in neuroimaging](https://nips.cc/virtual/2021/poster/26345), NeurIPS 2021

All publications are on my [website](https://alihashemi-ai.github.io/publications/) and [Google Scholar](https://scholar.google.com/citations?user=rCcFTFgAAAAJ&hl=en).

## Tech

<img src="https://skillicons.dev/icons?i=python,pytorch,linux,docker,git,latex&theme=dark" alt="Python, PyTorch, Linux, Docker, Git, LaTeX">

## Connect

<p>
  <a href="https://alihashemi-ai.github.io/"><img alt="Website" src="https://img.shields.io/static/v1?label=Website&message=alihashemi-ai.github.io&style=for-the-badge&labelColor=1c2027&color=1d4e6b&logo=googlechrome&logoColor=white"></a>
<a href="https://www.linkedin.com/in/alihashemi-ai/"><img alt="LinkedIn" src="https://img.shields.io/static/v1?label=LinkedIn&message=alihashemi-ai&style=for-the-badge&labelColor=1c2027&color=1d4e6b&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D"></a>
<a href="https://scholar.google.com/citations?user=rCcFTFgAAAAJ&hl=en"><img alt="Google Scholar" src="https://img.shields.io/static/v1?label=Google%20Scholar&message=Publications&style=for-the-badge&labelColor=1c2027&color=1d4e6b&logo=googlescholar&logoColor=white"></a>
<a href="https://orcid.org/0000-0003-4957-4630"><img alt="ORCID" src="https://img.shields.io/static/v1?label=ORCID&message=0000-0003-4957-4630&style=for-the-badge&labelColor=1c2027&color=1d4e6b&logo=orcid&logoColor=white"></a>
<a href="https://x.com/alihashemi_ai"><img alt="X" src="https://img.shields.io/static/v1?label=X&message=alihashemi_ai&style=for-the-badge&labelColor=1c2027&color=1d4e6b&logo=x&logoColor=white"></a>
</p>
