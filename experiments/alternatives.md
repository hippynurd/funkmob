# Alternatives to `llama.cpp` RPC for Distributed CPU Inference

Date: 2026-04-02

## Bottom Line

For this lab's specific goal, there are very few realistic alternatives that are both:

- multi-node
- CPU-capable on x86 Linux
- intended for inference, not training
- practical to stand up on commodity nodes

The strongest next candidate is:

1. `distributed-llama`

The weaker or less suitable options are:

2. Petals
3. Intel `llm-on-ray`
4. `vLLM` on CPU with Ray / multi-node serving
5. DeepSpeed-based paths

## Decision Summary

### Best Next Attempt: `distributed-llama`

Why it stands out:

- explicitly targets distributed LLM inference
- explicitly supports Linux and `x86_64 AVX2` CPUs
- explicitly splits RAM and work across nodes
- documents root/worker architecture
- already shows model support in the Llama / Qwen family, including `Llama 3.3 70B Instruct Q40`

What upstream says:

- repo describes it as "Distributed LLM inference"
- "Supports Linux, macOS, and Windows. Optimized for ARM and x86_64 AVX2 CPUs."
- supports root/worker layout with worker addresses
- RAM usage is split across nodes

Model support shown in README:

- `Llama 3.1 8B Instruct Q40`
- `Llama 3.1 405B Instruct Q40`
- `Llama 3.2 1B Instruct Q40`
- `Llama 3.2 3B Instruct Q40`
- `Llama 3.3 70B Instruct Q40`
- multiple `Qwen 3` models
- `DeepSeek R1 Distill Llama 8B Q40`

Setup difficulty:

- moderate
- requires Python 3 and a C++ compiler
- may require model conversion / accepted quantization formats
- more opinionated than `llama.cpp`

Important limitations:

- only `1, 2, 4... 2^n` nodes
- max nodes tied to KV head count
- only limited quantization formats are supported

Assessment for this lab:

- best fit among currently visible open-source CPU-distributed inference projects
- worth testing next on `FunkMob03-07`

Primary source:

- https://github.com/b4rtaz/distributed-llama

## Petals

What it is:

- a peer-to-peer / swarm-style distributed inference and fine-tuning system

Why it is interesting:

- proven concept for distributing very large models across many hosts
- real project with working public/private swarm concepts

Why it is a poor fit here:

- upstream hosting examples are GPU-centric
- README focuses on NVIDIA / AMD / Apple GPU hosting
- operational model is very different from a simple fixed home LAN cluster
- less attractive for a small CPU-only x86 cluster

What upstream says:

- it is a community-run system where people share GPUs
- hosting examples are for GPU-backed nodes
- it can host large models such as `Meta-Llama-3.1-405B-Instruct`

Setup difficulty:

- moderate to high
- Python stack
- Hugging Face auth / model access
- likely more moving parts than desired for this lab

Model support:

- large HF transformer models supported by the Petals ecosystem
- practical examples are centered on large Llama-class models

Assessment for this lab:

- not the best next move for x86 Linux CPU nodes
- better suited if GPU-backed nodes are available or if joining a swarm model is acceptable

Primary source:

- https://github.com/bigscience-workshop/petals

## Intel `llm-on-ray`

What it is:

- Intel's Ray-based framework for pretraining, finetuning, and serving LLMs on Intel platforms

Why it matters:

- upstream explicitly says it works on Intel CPU
- supports serving and OpenAI-like APIs
- integrates multiple backends including `llama.cpp`, `DeepSpeed`, `Intel Extension for PyTorch`, `IPEX-LLM`, and `vLLM`

What upstream says:

- "built to operate across various hardware setups, including Intel CPU"
- can serve models through `llm_on_ray-serve`
- for distributed finetuning / DeepSpeed paths, `oneCCL` and Intel MPI may need to be linked before Ray starts

Setup difficulty:

- high
- Ray cluster setup
- Python / Conda environment
- backend-specific tuning
- likely more operational overhead than desired for a quick lab proof

Model support:

- broad, backend-dependent
- examples include GPT-2 and various configurable serving backends

Assessment for this lab:

- plausible if the goal shifts from "simple direct distributed inference" to "heavier orchestration on Intel CPU"
- not the simplest next experiment
- stronger as a platform project than as a quick replacement for `llama.cpp` RPC

Primary source:

- https://github.com/intel/llm-on-ray

## `vLLM` on CPU

What it is:

- a modern high-performance serving stack with OpenAI-compatible APIs

What upstream clearly supports:

- CPU installation on x86 platforms
- multi-node serving documentation exists

What is unclear for this exact use case:

- whether the documented / proven multi-node path is a good fit for pure x86 Linux CPU tensor-split inference across small commodity nodes
- the most mature `vLLM` distributed stories are generally associated with accelerator-backed setups

Assessment:

- useful if the goal becomes "stronger serving framework" rather than "easy CPU tensor split across old small nodes"
- not the clearest next path for this exact cluster

This is an inference from the docs, not an explicit upstream claim:

- `vLLM` clearly supports CPU install and distributed serving features, but the docs do not make this CPU-only home-cluster use case look like a first-class path

Primary source:

- https://docs.vllm.ai/en/latest/getting_started/installation/cpu/

## DeepSpeed-Based Approaches

What they are:

- PyTorch/Transformers inference paths using DeepSpeed model parallelism

Why they are lower priority here:

- official inference tutorial is centered on multi-GPU model parallel inference
- not a turnkey answer for a small x86 Linux CPU-only cluster
- likely requires a heavier custom stack with Intel-specific libraries if pushed onto CPU

Assessment:

- technically possible territory for custom engineering
- poor fit if the goal is a quick and reliable replacement for `llama.cpp` RPC

Primary source:

- https://www.deepspeed.ai/tutorials/inference-tutorial/

## Recommended Next Order

1. Try `distributed-llama` on a reduced 2-node test first, then expand if stable.
2. If that fails, evaluate `llm-on-ray` only if a heavier orchestration stack is acceptable.
3. Treat Petals as a research path, not the primary next implementation.
4. Treat `vLLM` and DeepSpeed as lower-priority for this exact CPU-only cluster unless requirements change.

## Practical Recommendation

For this lab, the most pragmatic next step is:

- stop spending time on `llama.cpp` RPC
- keep `llama.cpp` for proven single-node serving
- test `distributed-llama` as the first serious replacement for distributed CPU inference

That is the only alternative found in this pass that looks explicitly aligned with:

- Linux
- x86 CPU
- multi-node inference
- model/RAM split across nodes
