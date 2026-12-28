## Applied Agricultural AI Research Agenda/Engineering Specification.Fostering collaborative R&amp;D in multi-model AI architectures and trustworthy, science-validated advisory systems.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Directive 2.4.2]([suspicious link removed])](#-executive-abstract--system-vision)
[![Program AI-Sana]([suspicious link removed])](https://nasec.kz/ru/#/)
[![Institution NASEC]([suspicious link removed])](https://nasec.kz/ru/#/)

> **Repository:** `aisana-qairu-agro-ai`  
> **Initiative Context:** State Program "AI-Sana" | Presidential Directive 2.4.2  
> **Lead Academic & Coordination Partner:** National Agrarian Science and Education Center (NASEC)  
> **Target Academic Partners:** Qazaq AI Research University, National Universities (KazNU, ENU, Satbayev), and Cross-Institutional CS/AI Research Labs  

---
## 📋 Table of Contents
- [Executive Overview & Research Objective](#-executive-overview--research-objective)
- [System Architecture Overview](#-system-architecture-overview)
- [Research Tasks & Relevant Scientific Publications](#-research-tasks--relevant-scientific-publications)
  - [Track 1: Agricultural MoE Architecture Development](#-track-1-agricultural-moe-architecture-development)
  - [Track 2: Model-Agnostic Architecture](#-track-2-model-agnostic-architecture)
  - [Track 3: Efficient Edge Deployment](#-track-3-efficient-edge-deployment)
- [Methodological Note](#-methodological-note)
- [Repository Structure](#-repository-structure)
- [Getting Started & Setup](#-getting-started--setup)
- [Citation & Academic Reference](#-citation--academic-reference)
- [License](#-license)

---

## 💡 Executive Overview & Research Objective

> [!IMPORTANT]
> **Research Objective:**  
> Develop a modular, model-agnostic **Agricultural Mixture-of-Experts (MoE)** architecture that combines specialized agricultural experts through adaptive routing and can operate with different foundation LLMs, including in **offline, CPU-based environments**.

---
# 🔬 Agricultural AI Research Agenda: MoE Architecture & Scientific Publications

> **Research Objective:**  
> Develop a modular, model-agnostic Agricultural MoE architecture that combines specialized agricultural experts through adaptive routing and can operate with different foundation LLMs, including in offline, CPU-based environments.

---


# 🔬 Research Tasks & Relevant Scientific Publications

| # | Research Task | Relevant Scientific Publications |
| :--- | :--- | :--- |
| **1** | **Agricultural MoE Architecture Development**<br><br>Research and develop a specialized Agricultural Mixture-of-Experts architecture integrating domain-specific AI experts, mathematical models and scientific tools through an adaptive gating and orchestration mechanism. | 1. **Application of Mixture of Experts Models for the Recognition of Pests and Diseases in Maize** (2025) — agricultural MoE and expert routing.<br>2. **Cross-Architectural Mixture-of-Experts with Adaptive Soft Routing for Plant Leaf Disease Classification** (2026) — adaptive routing across different neural architectures.<br>3. **Plant Disease Classification in the Wild Using Vision Transformers and Mixture of Experts** (2025) — vision-based expert selection.<br>4. **A Framework for AI-Integrated Models to Assess Agricultural Resilience** (2026) — integration of APSIM, GTAP and AI orchestration.<br>5. **AgriWorld** (2026) — LLM agents and agricultural computational tools.<br>6. **Multimodal Agricultural Agent Architecture (MA3, 2025)** — agricultural model and tool selection. |
| **2** | **Model-Agnostic Architecture**<br><br>Develop a modular architecture that enables the Agricultural MoE Layer to operate with different foundation LLMs without modifying their original weights or core architecture. | 1. **RouteLLM** (2024) — trainable routing between different LLMs.<br>2. **HuggingGPT** (2023) — LLM-based coordination of external AI models.<br>3. **MRKL Systems** (2022) — modular integration of LLMs and specialized expert systems. |
| **3** | **Efficient Edge Deployment**<br><br>Optimize the proposed architecture for resource-constrained environments, enabling efficient inference and autonomous offline operation on CPU-based devices without permanent internet connectivity. | 1. **RouteLLM** (2024) — model routing and efficiency considerations.<br>2. **HuggingGPT** (2023) — modular model orchestration.<br>3. **MRKL Systems** (2022) — modular architecture for specialized systems. |


> [!NOTE]  
> **Methodological Note:** The cited studies provide relevant research foundations and examples of individual architectural components. They do not necessarily implement the complete proposed NASEC architecture. Edge deployment and CPU-only operation should be treated as additional research requirements.
>
> 🔬 Research Tasks & Relevant Scientific Publications
Summary Matrix
| # | Research Task | Core Focus | Publications Covered | | :-: | :--- | :--- | :-: | | 1 | Agricultural MoE Architecture Development | Dynamic gating, multi-model orchestration & specialized experts | 6 Papers (2025–2026) | | 2 | Model-Agnostic Architecture | Decoupled controller interface for hot-swapping foundation LLMs | 3 Papers (2022–2024) | | 3 | Efficient Edge Deployment | CPU quantization, latency reduction & offline rural operation | 3 Papers (2022–2024) |

Track 1: Agricultural MoE Architecture Development
[!NOTE] Task Scope: Research and develop a specialized Agricultural Mixture-of-Experts architecture integrating domain-specific AI experts, mathematical models, and scientific tools through an adaptive gating and orchestration mechanism.

Relevant Scientific Publications:
Application of Mixture of Experts Models for the Recognition of Pests and Diseases in Maize (2025) — agricultural MoE and expert routing.
Cross-Architectural Mixture-of-Experts with Adaptive Soft Routing for Plant Leaf Disease Classification (2026) — adaptive routing across different neural architectures.
Plant Disease Classification in the Wild Using Vision Transformers and Mixture of Experts (2025) — vision-based expert selection.
A Framework for AI-Integrated Models to Assess Agricultural Resilience (2026) — integration of APSIM, GTAP and AI orchestration.
AgriWorld (2026) — LLM agents and agricultural computational tools.
Multimodal Agricultural Agent Architecture (MA3, 2025) — agricultural model and tool selection.
Track 2: Model-Agnostic Architecture
[!NOTE] Task Scope: Develop a modular architecture that enables the Agricultural MoE Layer to operate with different foundation LLMs without modifying their original weights or core architecture.

Relevant Scientific Publications:
RouteLLM (2024) — trainable routing between different LLMs.
HuggingGPT (2023) — LLM-based coordination of external AI models.
MRKL Systems (2022) — modular integration of LLMs and specialized expert systems.
Track 3: Efficient Edge Deployment
[!NOTE] Task Scope: Optimize the proposed architecture for resource-constrained environments, enabling efficient inference and autonomous offline operation on CPU-based devices without permanent internet connectivity.

Relevant Scientific Publications:
RouteLLM (2024) — model routing and efficiency considerations.
HuggingGPT (2023) — modular model orchestration.
MRKL Systems (2022) — modular architecture for specialized systems.
📌 Methodological Note
[!WARNING] Architectural Precondition:
The cited studies provide relevant research foundations and examples of individual architectural components. They do not necessarily implement the complete proposed NASEC architecture. Edge deployment and CPU-only operation should be treated as additional research requirements.

📁 Repository Structure
aisana-qairu-agro-ai/
├── .github/
│   └── ISSUE_TEMPLATE/       # GitHub Issue templates for Research Tracks 1-3
├── docs/
│   ├── architecture/         # Architectural Decision Records (ADRs)
│   └── references/           # Literature synthesis & DOI index
├── src/
│   ├── moe_router/           # Adaptive gating mechanism & routing logic
│   ├── controller/           # Model-agnostic LLM abstraction layer
│   ├── experts/              # Specialized domain experts (Vision, APSIM, GTAP)
│   └── edge/                 # CPU quantization & offline execution scripts
├── tests/                    # Unit, integration, and biophysical tests
├── LICENSE                   # MIT License
└── README.md                 # Project Specification Document
🚀 Getting Started & Setup
Prerequisites
Python 3.10+
Git
# Clone the repository
git clone git@github.com:nase-center/aisana-qairu-agro-ai.git
cd aisana-qairu-agro-ai

# Set up virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install development dependencies
pip install --upgrade pip
pip install -r requirements.txt
📑 Citation & Academic Reference
If you use this research agenda or architecture specification in your academic work, please cite:

@techreport{nasec_qairu_aisana_2026,
  author       = {{National Agrarian Science and Education Center (NASEC)}},
  title        = {Applied Agricultural AI Research Agenda \& Engineering Specification: MoE Architecture},
  institution  = {Qazaq AI Research University \& State Program "AI-Sana"},
  year         = {2026},
  number       = {Directive 2.4.2}
}
📜 License
Distributed under the MIT License. See LICENSE for details.


