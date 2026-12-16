# AI System Design & GPU Performance Engineering — 9-Week Progress Tracker

**Target Goal:** Master production AI system architecture, low-latency GPU inference, kernel profiling, and multi-GPU scaling.  
**Daily Commitment:** 3–4 Hours/Day (21–28 Hours/Week)  
**Start Date:** `[YYYY-MM-DD]`  
**Target Completion Date:** `[YYYY-MM-DD]`  
**Primary GPU Environment:** `[e.g., RunPod A100 80GB / Local RTX 4090 / Lambda L40S]`

---

## High-Level Milestone Dashboard

| Phase | Weeks | Core Focus | Primary Readings | Milestone Status | Completion Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | Weeks 1–3 | Production Architecture & Quantization | *Designing ML Systems*, *AI Engineering*, *LLM Engineer's Handbook* | `[ ] Not Started` | — |
| **Phase 2** | Weeks 4–6 | High-Throughput GPU Inference & Serving | *Inference Engineering* (Full Book) | `[ ] Not Started` | — |
| **Phase 3** | Weeks 7–9 | GPU Kernel Profiling & Multi-GPU Scaling | *AI Systems Performance Engineering*, *ML Eng Open Book*, *AI GPU Infrastructure* | `[ ] Not Started` | — |

---

## Daily Study Routine Template (3–4 Hours)

*   [ ] **Block 1 (90 mins) — Deep Reading & Active Notes:** Read assigned chapters and document memory, compute, or network bottlenecks.
*   [ ] **Block 2 (90–120 mins) — Hands-On Lab & Profiling:** Write code, run inference/training workloads, and collect GPU metrics.
*   [ ] **Block 3 (30 mins) — Engineering Synthesis:** Log benchmark numbers, trace findings, and architecture takeaways below.

---

## Phase 1: Production Architecture & Model Optimization (Weeks 1–3)

### Week 1: Production System Design & Bottleneck Analysis
*   **Reading Checklist:**
    *   [ ] *Designing Machine Learning Systems* — Ch. 1: Overview of Machine Learning Systems
    *   [ ] *Designing Machine Learning Systems* — Ch. 7: Data Distribution Shifts and Monitoring
    *   [ ] *Designing Machine Learning Systems* — Ch. 8: Continual Learning and Test in Production
    *   [ ] *Designing Machine Learning Systems* — Ch. 9: Infrastructure and Tooling for MLOps
    *   [ ] *AI Engineering* — Chapters on Inference Optimization, Fine-Tuning, and System Architecture
*   **Hands-On Lab & Milestone:**
    *   [ ] Build a baseline FastAPI inference wrapper around an open-weight 7B/8B model.
    *   [ ] Benchmark cold-start latency, p50/p95/p99 latency, and baseline VRAM footprint under concurrent requests.
*   **Week 1 Benchmark Log:**
    *   *Model & GPU Used:* `...`
    *   *Baseline p50 / p99 Latency:* `... ms / ... ms`
    *   *Peak VRAM Usage:* `... GB`
    *   *Key Bottlenecks Identified:* `...`

### Weeks 2–3: Fine-Tuning, Quantization & Production Pipelines
*   **Reading Checklist:**
    *   [ ] *LLM Engineer's Handbook* — Data Engineering & Supervised Fine-Tuning (SFT) Pipelines
    *   [ ] *LLM Engineer's Handbook* — Parameter-Efficient Fine-Tuning (LoRA / QLoRA)
    *   [ ] *LLM Engineer's Handbook* — Model Optimization & Quantization (GPTQ, AWQ, FP8, INT4)
    *   [ ] *LLM Engineer's Handbook* — Production Inference & Deployment Architecture
*   **Hands-On Lab & Milestone:**
    *   [ ] Fine-tune a 7B/8B model using QLoRA and track VRAM savings vs. full fine-tuning.
    *   [ ] Quantize the model to **INT4 (AWQ/GPTQ)** and **FP8**, measuring perplexity degradation vs. tokens/sec and VRAM reduction.
*   **Weeks 2–3 Benchmark Log:**
    *   *FP16 vs. FP8 vs. INT4 VRAM:* `... GB / ... GB / ... GB`
    *   *FP16 vs. FP8 vs. INT4 Throughput (tok/s):* `... / ... / ...`
    *   *Quality / Perplexity Notes:* `...`

---

## Phase 2: High-Throughput GPU Inference & Serving (Weeks 4–6)

### Week 4: KV Cache Mechanics & Batching Math
*   **Reading Checklist:**
    *   [ ] *Inference Engineering* — Part 1: Transformer Inference Math & Arithmetic Intensity (Compute vs. Memory Bound)
    *   [ ] *Inference Engineering* — Part 2: KV Cache Sizing, Memory Bandwidth Limits & Continuous Batching
*   **Hands-On Lab & Milestone:**
    *   [ ] Write a script/calculator to compute theoretical KV cache memory per token and max concurrent batch size for your target GPU.
    *   [ ] Validate theoretical OOM thresholds against live GPU execution.
*   **Week 4 Engineering Notes:**
    *   *Theoretical Max Concurrency @ 4k Context:* `... requests`
    *   *Observed OOM Threshold:* `... requests`
    *   *Key Takeaways:* `...`

### Weeks 5–6: Production Serving Engines & Advanced Decoding
*   **Reading Checklist:**
    *   [ ] *Inference Engineering* — Part 3: PagedAttention, Prefix Caching & FlashAttention Mechanics
    *   [ ] *Inference Engineering* — Part 4: Speculative Decoding & Disaggregated Prefill/Decode
*   **Hands-On Lab & Milestone:**
    *   [ ] Deploy your target model using **vLLM** and **TensorRT-LLM** (or **SGLang**).
    *   [ ] Run load tests (`guidellm` or `locust`) to tune Time-To-First-Token (TTFT) and Inter-Token Latency (ITL) across varying concurrency levels.
    *   [ ] Enable prefix caching and speculative decoding; record latency and throughput deltas.
*   **Weeks 5–6 Benchmark Log:**
    *   *vLLM vs. TensorRT-LLM Throughput (req/s & tok/s):* `...`
    *   *TTFT (p50 / p99):* `... ms / ... ms`
    *   *ITL (p50 / p99):* `... ms / ... ms`
    *   *Impact of Prefix Caching / Speculative Decoding:* `...`

---

## Phase 3: GPU Kernel Profiling & Multi-GPU Scaling (Weeks 7–9)

### Weeks 7–8: GPU Memory Hierarchy, Kernels & PyTorch Optimization
*   **Reading Checklist:**
    *   [ ] *AI Systems Performance Engineering* — GPU Architecture (SMs, HBM vs. SRAM, Memory Coalescing)
    *   [ ] *AI Systems Performance Engineering* — PyTorch Profiling & NVIDIA Nsight Systems / Nsight Compute
    *   [ ] *AI Systems Performance Engineering* — Kernel Fusion, `torch.compile`, Triton & CUDA Kernel Fundamentals
*   **Hands-On Lab & Milestone:**
    *   [ ] Capture a trace of an unoptimized PyTorch inference/training step in **PyTorch Profiler** and **NVIDIA Nsight Systems**.
    *   [ ] Diagnose CPU launch overhead, un-fused elementwise ops, or HBM bandwidth bottlenecks.
    *   [ ] Apply `torch.compile` and FlashAttention, then capture a comparison trace verifying kernel fusion and speedup.
*   **Weeks 7–8 Profiling Log:**
    *   *Baseline Step Time:* `... ms`
    *   *Optimized Step Time (`torch.compile` + FlashAttention):* `... ms`
    *   *Primary Bottleneck Resolved (CPU / Memory BW / Compute):* `...`

### Week 9: Multi-GPU Parallelism & Production Cluster Ops
*   **Reading Checklist:**
    *   [ ] *Machine Learning Engineering Open Book* — Tensor Parallelism (TP), Pipeline Parallelism (PP), and Data Parallelism (DP/FSDP)
    *   [ ] *Machine Learning Engineering Open Book* — NCCL Collectives, NVLink vs. PCIe, and Multi-Node Networking (InfiniBand/RoCE)
    *   [ ] *AI GPU Infrastructure and Data Center Architecture* — Cluster Topology, Hardware Sizing, Power & Thermal Constraints
*   **Hands-On Lab & Milestone:**
    *   [ ] Shard a 30B–70B parameter model across 2–4 GPUs using **Tensor Parallelism** in vLLM.
    *   [ ] Profile NCCL all-reduce communication overhead and calculate multi-GPU scaling efficiency.
*   **Week 9 Scaling Log:**
    *   *Hardware Topology (e.g., 2x A100 PCIe vs. 4x H100 NVLink):* `...`
    *   *Single-GPU vs. Multi-GPU Throughput Scaling Efficiency:* `... %`
    *   *NCCL Communication Overhead Notes:* `...`

---

## Weekly Retrospective & Accountability Log

| Week | Hours Logged | Key Concept Mastered | Biggest Blocker / Debugging Lesson | Next Week Priority |
| :--- | :--- | :--- | :--- | :--- |
| **Week 1** | `0 / 24 hrs` | | | |
| **Week 2** | `0 / 24 hrs` | | | |
| **Week 3** | `0 / 24 hrs` | | | |
| **Week 4** | `0 / 24 hrs` | | | |
| **Week 5** | `0 / 24 hrs` | | | |
| **Week 6** | `0 / 24 hrs` | | | |
| **Week 7** | `0 / 24 hrs` | | | |
| **Week 8** | `0 / 24 hrs` | | | |
| **Week 9** | `0 / 24 hrs` | | | |

---

## Final Capstone Portfolio Checklist

*   [ ] **Repo 1:** Production quantized model serving API with automated p50/p99 latency and VRAM benchmark suite.
*   [ ] **Repo 2:** High-throughput vLLM / TensorRT-LLM deployment config with KV cache sizing calculator and load-test reports.
*   [ ] **Repo 3:** NVIDIA Nsight Systems profiling case study demonstrating kernel fusion (`torch.compile`) and multi-GPU Tensor Parallel scaling.
