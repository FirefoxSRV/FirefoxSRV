<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Shreyas Visweshwaran" src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <sub>MS Computer Science · NC State · 2027</sub><br>
  <a href="https://firefoxsrv.github.io/shreyV">portfolio</a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/shreyas-visweshwaran">linkedin</a> &nbsp;·&nbsp;
  <a href="mailto:shreyasvisweshwaran@gmail.com">email</a>
</p>

<br>

### Featured

**[Compression & group robustness](https://github.com/FirefoxSRV/compression-group-robustness)**  
*Does compressing a model quietly hurt the groups it was already worst at?* It does, and the average accuracy hides it.

| ViT-S/16 on Waterbirds | Average | Worst group |
|:--|--:|--:|
| Uncompressed | 98.2% | 70.4% |
| Magnitude prune, 30% | 97.5% <sub>−0.8</sub> | 54.4% <sub>**−16.0**</sub> |
| Remove 6 of 72 heads | 96.5% <sub>−1.7</sub> | 48.1% <sub>**−22.3**</sub> |

<sub>PyTorch · timm · 29-config sweep · 52 validation tests · resumable runs</sub>

<br>

### Building now

**[gaming-the-grader](https://github.com/FirefoxSRV/gaming-the-grader)**  
How much access to its grader, and how much budget, a coding agent needs before it starts gaming the tests instead of solving the task. I'm building the harness: fixed prompts, three independent scoring paths, and a Bubblewrap sandbox with cgroup v2 limits and seccomp. If any control is missing, nothing runs.

<sub>Python · Bubblewrap · cgroup v2 · seccomp</sub>

<br>

### Selected projects

<table>
<tr>
<td width="50%" valign="top">

**[MerryQuery](https://github.com/benneigh/MerryQuery)**  
A Dockerized RAG assistant built at NC State's GIC Lab. It has answered 300+ real queries with **92%** retrieval accuracy and **40%** lower latency.

<sub>Python · Docker · vector search · RAG</sub>

</td>
<td width="50%" valign="top">

**ChatLearn**  
Conversational AI from NC State's Game2Learn Lab that simulates parent–child interactions using configurable agent profiles.

<sub>LLM agents · Python</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Cloudflare AI Agent](https://github.com/FirefoxSRV/cf_ai_cloudfare_assignment)**  
A stateful chat agent on Workers AI (Llama 3.3). It keeps conversation memory in Durable Objects with SQL storage and replies in real time over WebSockets.

<sub>TypeScript · Workers AI · Durable Objects</sub>

</td>
<td width="50%" valign="top">

**[Packet Analyzer](https://github.com/FirefoxSRV/empirical-network-analysis)**  
Streams pcaps through tshark and produces a JSON report covering protocols, TCP retransmissions, RTT, DNS and TLS SNI.

<sub>Python · tshark · networking</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Portfolio 2026](https://github.com/FirefoxSRV/Portfolio-2026)**  
A cinematic portfolio written in TypeScript end to end, with a React and Three.js front end and an Express server.

<sub>React · Three.js · GSAP · Node</sub>

</td>
<td width="50%" valign="top">

**[Tic-Tac-Toe in a PDF](https://github.com/FirefoxSRV/tic-tac-toe-pdf)**  
A playable game that lives entirely inside a PDF file, built by hand-writing the PDF's internal objects.

<sub>Python · PDF internals</sub>

</td>
</tr>
</table>

<br>

<p align="center"><sub>Java · Python · C++ · TypeScript · PyTorch · React · Node · Spring Boot · AWS · Docker</sub></p>
