# Hi, I'm Sarnik Malakar 👋

**Forward Deployed Engineer | AI Systems, Agentic Infrastructure & Low-Latency Runtimes**

I build production-grade AI systems and high-throughput backend infrastructure—bridging the gap between messy real-world enterprise environments and bare-metal performance. Whether deploying multi-agent workflows with strict governance guardrails or writing lock-free C++20 inference runtimes, I focus on shipping reliable, low-latency software that holds up under production constraints.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sarnik--malakar-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/sarnik-malakar)
[![Email](https://img.shields.io/badge/Email-sarnikmalakar%40gmail.com-EA4335?style=flat-square&logo=gmail)](mailto:sarnikmalakar@gmail.com)

---

### 🚀 What I Build & Solve (FDE Focus)

* **Production AI & Agentic Orchestration:** Architecting multi-agent workflows, MCP tool integrations, and real-time voice/text pipelines with deterministic guardrails, schema validation, and full observability.
* **Enterprise Integration & Reliability:** Shipping event-driven automations, hierarchical rate limiting, multi-tenant sandboxes, and centralized audit logging in complex customer environments.
* **Systems & Inference Performance:** Eliminating bottlenecks from the application layer down to the CPU—optimizing TTFT/TPOT, lock-free shared-memory IPC, cache locality, and database query paths.

---

### 🛠️ Featured Engineering Work

#### **AI Infrastructure & Governance**
* **[Agent-Forge](https://github.com/sarnikmalakar/Agent-Forge)** — *Multi-Agent Orchestration Platform*
  * Built a dynamic orchestration engine using **LangGraph**, **AutoGen**, and **MCP** for collaborative agent workflows and reusable tool registries.
  * Implemented real-time execution streaming and persistent tracing for token usage, cost, latency, and guardrail outcomes (`Python`, `FastAPI`, `Docker`).
* **[Anvil](https://github.com/sarnikmalakar)** — *AI Agent Governance & Security Layer*
  * Engineered a framework-agnostic runtime security proxy enforcing tool permissions, execution sequences, prompt-injection scanning, and strict Pydantic schema validation before external tool invocation (`Python`, `FastAPI`, `Pytest`).

#### **Low-Latency Systems & Inference Runtimes**
* **[InfernoPD](https://github.com/sarnikmalakar)** — *Disaggregated LLM Inference Runtime*
  * Prototyped a Linux/x86-64 **C++20** multi-process runtime separating prefill and decode workers via versioned POSIX shared-memory SPSC rings (`release`/`acquire` atomics) and a 1-GiB lock-free paged KV arena.
  * Wrote AVX2/FMA GEMV and cache-tiled GEMM kernels benchmarked with a seeded Poisson open-loop load generator measuring TTFT/TPOT and joint-SLO goodput.
* **[Nano-Fence](https://github.com/sarnikmalakar/Nano-Fence)** — *Microarchitectural Subsystem Evaluator*
  * Built a deterministic **C++20 / x86-64 Assembly** benchmarking harness (`LFENCE+RDTSC`) reducing measurement overhead by **4.9×** (162 → 33 cycles) to profile L1/L2/L3/DRAM latency and 2 MiB TLB thrashing penalties.

---

### 🏆 Highlights & Credentials

* **ICPC 2026 Online Challenge (powered by Huawei):** Ranked in the **Top 2.71% globally** out of 33,953+ participants.
* **Certifications:** *Safe and Reliable AI via Guardrails* (Guardrails AI) · *Building and Evaluating Advanced RAG* (LlamaIndex) · *Fast LLM Inference* (Cerebras).

---

### ⚙️ Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | Python, C++20, C, x86-64 Assembly, JavaScript, SQL |
| **AI & Agents** | LangGraph, AutoGen, MCP, Anthropic API, RAG, Guardrails, Whisper, ElevenLabs |
| **Backend & Cloud** | FastAPI, Node.js, REST APIs, AWS (Lambda, S3, CloudWatch), Docker, Kubernetes |
| **Data & Observability** | PostgreSQL, Redis, DynamoDB, SQLite, Sentry |
| **Systems & Perf** | Linux, POSIX IPC, Lock-Free Atomics, AVX2/FMA, Google Benchmark, `perf`, CMake |
