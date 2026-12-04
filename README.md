### hey, i'm Shreyas 👋

MS CS at NC State (graduating 2027). I build backend services and LLM systems, and then I measure whether they actually work.
Software Engineering Summer Analyst at Goldman Sachs, summer 2026.

---

### 🔨 Building now

**[gaming-the-grader](https://github.com/FirefoxSRV/gaming-the-grader)**: how much a coding agent games its grader when it can see the grader, and how much it has to spend to do it.
I'm building the harness: fixed prompts, three independent scoring paths, and untrusted code run inside a Bubblewrap sandbox with cgroup v2 limits and seccomp. If any of those controls is missing, nothing runs.

**[compression-group-robustness](https://github.com/FirefoxSRV/compression-group-robustness), phase 2**: does a model made robust with data pruning stay robust after you compress it?

---

### 📊 Proof

**Compression hides damage in the average.** I pruned 30% of a fine-tuned ViT-S/16's weights on Waterbirds:

| | Average acc | Worst-group acc |
|---|---|---|
| uncompressed | 98.2% | 70.4% |
| magnitude prune 30% | 97.5% (−0.8) | 54.4% (**−16.0**) |
| remove 6 of 72 heads | 96.5% (−1.7) | 48.1% (**−22.3**) |

The worst group drops 21x more than the average, and per-channel vs per-tensor 4-bit quantization matters more than the bit width. The sweep covers 29 configs, is backed by 52 validation tests, and resumes if it gets interrupted. → [repo](https://github.com/FirefoxSRV/compression-group-robustness)

**Shipped at work and in the lab**
- **Goldman Sachs**: built a release reconciliation dashboard (React, TypeScript, Node, MongoDB) that replaced 2.5 hours of manual comparison per release, plus a tool-calling assistant on the internal LLM platform.
- **MerryQuery** (NC State GIC Lab): a Dockerized RAG assistant that has answered 300+ real queries, with 92% retrieval accuracy and 40% lower latency.
- **LLM serving** (Purplespot): INT8-quantized OpenOrca-7B, using 32% less memory and getting 29% more throughput, serving 500+ drivers in real time.

**Small things that work**
- [cf_ai_cloudfare_assignment](https://github.com/FirefoxSRV/cf_ai_cloudfare_assignment): a chat agent on Cloudflare Workers AI (Llama 3.3), using Durable Objects, SQL-backed memory, and WebSockets.
- [empirical-network-analysis](https://github.com/FirefoxSRV/empirical-network-analysis): streams pcaps through tshark and turns them into a protocol, TCP-retransmission, RTT, DNS, and TLS-SNI report in JSON.
- [tic-tac-toe-pdf](https://github.com/FirefoxSRV/tic-tac-toe-pdf): a playable tic-tac-toe game that lives entirely inside a PDF.
- [Portfolio-2026](https://github.com/FirefoxSRV/Portfolio-2026): React, Three.js, GSAP, and an Express backend, TypeScript end to end.

**Published**: *An Empirical Study on ML Models with Glass Classification Dataset*, ICCIS 2023, Springer. [doi](https://doi.org/10.1007/978-981-97-2079-8_30)

---

<sub>Java · Python · C++ · TypeScript · PyTorch · React · Node · Spring Boot · AWS · Docker</sub>

[linkedin](https://linkedin.com/in/shreyas-visweshwaran) · [portfolio](https://firefoxsrv.github.io/shreyV) · shreyasvisweshwaran@gmail.com
