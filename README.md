[![Typing SVG](https://readme-typing-svg.demolab.com?font=Helvetica&weight=400&size=45&duration=3500&pause=3&color=6994CDEE&center=true&vCenter=true&multiline=true&repeat=true&width=1000&height=100&lines=Welcome+to+my+GitHub🐶)](https://git.io/typing-svg)

I'm a Software undergraduate at **Ajou University**, exploring efficient AI systems and reliable GPU communication.

My work focuses on **LLM inference, KV cache offloading, and RDMA fault diagnosis**—understanding how data moves across hardware and what happens when communication fails.

[Email](mailto:unionxic@gmail.com) / [LinkedIn](https://linkedin.com/in/hyeonsik8851414)

## Research

### Multi-Tier KV Cache Offloading
- Developing KV cache supply paths across local DRAM, NVMe, and remote storage using GPUDirect Storage and NVMe-oF over RDMA.
- Implementing a C++ cuFile backend in vLLM and bandwidth-aware block placement.

### RDMA Fault Characterization & Diagnosis
- Validating error propagation across CPU verbs, NCCL, and NVSHMEM through fault injection.
- Measured 860 recovery trials and found that rebuilding a failed QP from one side can silently corrupt data; shifted the focus to reporting errors with their cause and detecting peer failure early.
- Examining how cluster health monitors interpret RDMA counters; showed on two RoCE nodes that NVSentinel reported a single RNR NAK on a successful request as a fatal node fault.
- **Undergraduate paper accepted at KSC 2026 (first author):** *Analyzing RDMA Error Conditions and Cross-Layer Error Propagation for Transparent Recovery.*

[Explore the research repository →](https://github.com/unionxic/rdma-fault-characterization)

## NVIDIA Open-Source Contributions

From reproducing communication failures to proposing upstream fixes.

| Project | Contribution | Links |
| :--- | :--- | :--- |
| **NVSHMEM** | Identified incorrect CPU-proxy doorbell-record addressing; fixed in NVSHMEM 3.9.1. | [Issue #117](https://github.com/NVIDIA/nvshmem/issues/117) |
| **NVSHMEM** | Reported ignored error completions and submitted a release-build error-handling fix. | [Issue #120](https://github.com/NVIDIA/nvshmem/issues/120), [PR #127](https://github.com/NVIDIA/nvshmem/pull/127) |
| **NCCL** | Identified an unsupported GDAKI NIC-handler setting that was accepted at init and silently hung GIN operations; confirmed by maintainers and fixed upstream with an init-time guard. | [Issue #2480](https://github.com/NVIDIA/nccl/issues/2480) |
| **NVSentinel** | Reproduced and reported false fatal node-replacement events triggered by a single RNR NAK; authored the merged fix across the NIC monitor and event analyzer that reclassifies the counter, clears previously recorded fatal states, and excludes it from repeated-degradation escalation. | [Issue #2729](https://github.com/NVIDIA/NVSentinel/issues/2729), [PR #2750](https://github.com/NVIDIA/NVSentinel/pull/2750) (merged) |

## Selected Projects

**BudgetOps — Multi-Cloud Cost Management**  
Developed NCP integration for authentication, cost retrieval, server control, and monitoring. Awarded the Top Prize at Ajou Softcon.  
[Frontend](https://github.com/YYOAJUNG/budgetops-frontend), [Backend](https://github.com/YYOAJUNG/budgetops-backend)

**Thermal Imaging-Based Industrial Safety Detection**  
Ported a camera SDK to ARM-based Raspberry Pi and restored thermal-image collection.

**Robust Vehicle Occupant Detection**  
Built an event-driven Raspberry Pi camera node with automatic process and network recovery.

## Toolbox

![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-174F59?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-174F59?style=flat-square&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-174F59?style=flat-square&logo=linux&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-2AA889?style=flat-square&logo=nvidia&logoColor=white)
![RDMA](https://img.shields.io/badge/RDMA-2AA889?style=flat-square)
![GDS](https://img.shields.io/badge/GPUDirect_Storage-2AA889?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-174F59?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-174F59?style=flat-square&logo=git&logoColor=white)

## Education & Awards

**Ajou University — B.Eng. in Software**  
Mar. 2021 – Feb. 2027 (Expected)

- **Top Prize**, Ajou Softcon Capstone Design — 2025
- **Encouragement Award**, Campus Patent Universiade — 2025
- **Bronze Award**, Korean Society for Systems Engineering Invention Competition — 2024

---

Outside of systems: football, BALLAND, and Arsenal. 🔴⚪
