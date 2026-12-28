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

# 🔬 Agricultural AI Research Agenda: MoE Architecture & Scientific Publications

> **Research Objective:**  
> Develop a modular, model-agnostic Agricultural MoE architecture that combines specialized agricultural experts through adaptive routing and can operate with different foundation LLMs, including in offline, CPU-based environments.

---

## 📋 Research Tasks & Relevant Scientific Publications

| # | Research Task | Description | Relevant Scientific Publications |
| :--- | :--- | :--- | :--- |
| **1** | **Agricultural MoE Layer Development** | Research and develop a specialized Agricultural Mixture-of-Experts (MoE) Layer, including domain-specific experts and an adaptive gating mechanism for dynamic expert selection and combination across agricultural tasks. | 1. **Application of Mixture of Experts Models for the Recognition of Pests and Diseases in Maize** (2025) — agricultural MoE and expert routing.<br>2. **Cross-Architectural Mixture-of-Experts with Adaptive Soft Routing for Plant Leaf Disease Classification** (2026) — adaptive routing across different neural architectures.<br>3. **Plant Disease Classification in the Wild Using Vision Transformers and Mixture of Experts** (2025) — vision-based expert selection for plant disease diagnosis.<br>4. **Multimodal Agricultural Agent Architecture (MA3)** (2025) — agricultural model and tool selection. |
| **2** | **Model-Agnostic Architecture** | Develop a modular architecture that enables the Agricultural MoE Layer to work with different foundation LLMs without modifying their original weights or core architecture. | 1. **RouteLLM** (2024) — trainable routing between different LLMs.<br>2. **HuggingGPT** (2023) — LLM-based coordination of external AI models.<br>3. **MRKL Systems** (2022) — modular integration of LLMs and specialized expert systems. |
| **3** | **Hybrid AI and Scientific Model Orchestration** | Explore the coordination of LLMs, ML/Vision models, mathematical and statistical models, simulators and scientific knowledge systems, enabling information exchange and combined reasoning across different agricultural domains. | 1. **A Framework for AI-Integrated Models to Assess Agricultural Resilience** (2026) — integration of APSIM, GTAP and AI orchestration.<br>2. **AgriWorld** (2026) — LLM agents and agricultural computational tools.<br>3. **BOLE: A Knowledge-Enhanced Multi-Agent Framework for Intelligent Genomic Breeding** (2026) — multi-agent framework for genomic breeding.<br>4. **Bridging Agronomic Science and Context-Specific Farm-Level Advisory** (2026) — integration of LLMs and agronomic models. |
| **4** | **Efficient Edge Deployment** | Optimize the proposed architecture for resource-constrained environments, enabling efficient inference and autonomous operation on CPU-based devices without permanent internet connectivity. | 1. **RouteLLM** (2024) — efficient routing between models.<br>2. **HuggingGPT** (2023) — modular orchestration of external models.<br>3. **MRKL Systems** (2022) — modular architecture for combining specialized systems. |

---

## 📌 Detailed Breakdown

### 📌 Task 1: Agricultural MoE Layer Development
* **Description:** Research and develop a specialized Agricultural Mixture-of-Experts (MoE) Layer, including domain-specific experts and an adaptive gating mechanism for dynamic expert selection and combination across agricultural tasks.
* **Relevant Literature & Foundations:**
  1. *Application of Mixture of Experts Models for the Recognition of Pests and Diseases in Maize* (2025) — agricultural MoE and expert routing.
  2. *Cross-Architectural Mixture-of-Experts with Adaptive Soft Routing for Plant Leaf Disease Classification* (2026) — adaptive routing across different neural architectures.
  3. *Plant Disease Classification in the Wild Using Vision Transformers and Mixture of Experts* (2025) — vision-based expert selection for plant disease diagnosis.
  4. *Multimodal Agricultural Agent Architecture (MA3, 2025)* — agricultural model and tool selection.

### 📌 Task 2: Model-Agnostic Architecture
* **Description:** Develop a modular architecture that enables the Agricultural MoE Layer to work with different foundation LLMs without modifying their original weights or core architecture.
* **Relevant Literature & Foundations:**
  1. *RouteLLM* (2024) — trainable routing between different LLMs.
  2. *HuggingGPT* (2023) — LLM-based coordination of external AI models.
  3. *MRKL Systems* (2022) — modular integration of LLMs and specialized expert systems.

### 📌 Task 3: Hybrid AI and Scientific Model Orchestration
* **Description:** Explore the coordination of LLMs, ML/Vision models, mathematical and statistical models, simulators and scientific knowledge systems, enabling information exchange and combined reasoning across different agricultural domains.
* **Relevant Literature & Foundations:**
  1. *A Framework for AI-Integrated Models to Assess Agricultural Resilience* (2026) — integration of APSIM, GTAP and AI orchestration.
  2. *AgriWorld* (2026) — LLM agents and agricultural computational tools.
  3. *BOLE: A Knowledge-Enhanced Multi-Agent Framework for Intelligent Genomic Breeding* (2026) — multi-agent framework for genomic breeding.
  4. *Bridging Agronomic Science and Context-Specific Farm-Level Advisory* (2026) — integration of LLMs and agronomic models.

### 📌 Task 4: Efficient Edge Deployment
* **Description:** Optimize the proposed architecture for resource-constrained environments, enabling efficient inference and autonomous operation on CPU-based devices without permanent internet connectivity.
* **Relevant Literature & Foundations:**
  1. *RouteLLM* (2024) — efficient routing between models.
  2. *HuggingGPT* (2023) — modular orchestration of external models.
  3. *MRKL Systems* (2022) — modular architecture for combining specialized systems.

---

> [!NOTE]  
> **Methodological Note:** The cited studies provide relevant research foundations and examples of individual architectural components. They do not necessarily implement the complete proposed NASEC architecture. Edge deployment and CPU-only operation should be treated as additional research requirements.
