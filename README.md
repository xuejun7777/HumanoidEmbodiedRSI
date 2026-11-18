# HumanoidEmbodiedRSI

**Cross-Embodiment Humanoid Embodied Agent & Continual Recursive Self-Improvement**

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Release-Architecture_Manifesto_%26_Claims-orange.svg)](#release-roadmap)

> **Release Note**: This repository currently publishes the **research manifesto, conceptual prototype overview, and core design claims** for **HumanoidEmbodiedRSI**. The full codebase, multi-benchmark simulation adapters, continual evolution engine, and physical robot deployment modules are undergoing active lab validation and sim-to-real testing, and will be open-sourced in phases.

---

## 核心愿景与定位导读（Executive Vision）

**HumanoidEmbodiedRSI** 是一套面向多构型人形机器人的**具身智能体与持续递归自进化（Embodied Recursive Self-Improvement, RSI）**系统框架，围绕三大核心阶段设计并服务于真实场景落地：

- **跨构型人形仿真闭环进化（Cross-Embodiment Simulation RSI）**：在 `SIMPLE`、`LocoManiLab`、`BiGym 2.0`、`HumanoidArena`、`BEHAVIOR-1K`、`Genie Sim 3.0` 六大仿真基准与多种双足、轮式人形本体上，在严格防特权泄露前提下持续进化闭环决策引擎，沉淀跨任务与跨构型可复用的技能、控制原语与经验教训。
- **全栈大小脑双轨数据飞轮（Full-Stack VLM + VLA Data Flywheel）**：打通“非参数化技能/脚手架进化”与“参数化基座后训练”——从验证通过且无安全违规的闭环执行轨迹中自动蒸馏高层多模态推理与校验语料（SFT / DPO / Verifier Calibration）及高频底层动作块（`LeRobot`-format Action Chunks），形成大小脑协同自提升闭环。
- **真机部署与真实场景持续进化（Sim-to-Real & Continual Field RSI）**：面向工厂作业、厨房操作、零售便利店等真实落地场景，支持双足及轮式人形真机平台在硬件安全监督、无特权自主结果评估与可逆复位机制下开展现场部署与持续迭代进化。

---

## Prototype Loop Overview

```mermaid
flowchart LR
    A["Closed-Loop Agent (AaP + CaP)"] --> B["Cross-Embodiment Control Stack (Plan / Skill / WBC / VLA)"]
    B --> C["Sim & Real Humanoid Environments"]
    C -->|"Sensor-Grounded Evidence"| D["Privilege-Isolated Continual RSI"]
    D -->|"Evolved Skills & Scaffolding"| A
    C -->|"Verified Clean Rollouts"| E["Dual-Track Data Flywheel (VLM + VLA)"]
    E -.->|"Post-Training Re-Injection"| A
    E -.->|"Policy Update"| B
```

---

## Core Claims

1. **Closed-Loop Hybrid Embodied Agency (`Agent-as-Policy + Code-as-Policy`)**  
   Unifies multimodal deliberation and closed-loop program execution over heterogeneous humanoid control modalities—collision-free motion planning, reusable manipulation/locomotion skills, whole-body control (WBC), and learned Vision-Language-Action (VLA) policies—enforcing inspect-before-continue feedback and physical contact/in-hand verification at every step.

2. **Hierarchical Cross-Embodiment Generalization**  
   Separates robot-agnostic spatial geometry and active perception primitives from morphology-family controllers (e.g., bipedal whole-body, wheeled-torso, parallel-jaw, dexterous hands, and suction grippers) and declarative per-robot kinematic/dynamic profiles, enabling skill evolution across heterogeneous humanoid hardware without brittle robot-specific branching inside core skills.

3. **Privilege-Isolated & Scope-Bounded Continual `RSI`**  
   Strictly prevents ground-truth simulator leakage into execution agents or evolution diagnostics: all online decisions and offline attribution rely solely on calibrated RGB-D sensing, proprioception, and public verification evidence. Candidate updates are validated under blast-radius-scoped gating (`profile` → `morphology family` → `global`) alongside cumulative anti-forgetting anchors to preserve gains across task cohorts.

4. **Full-Stack Dual-Track Data Flywheel (`VLM + VLA`)**  
   Bridges non-parametric scaffolding/skill evolution with parametric foundation-model improvement. Verified, safety-clean trajectories are automatically curated into both high-level multimodal reasoning/verifier calibration datasets and synchronized high-frequency `LeRobot`-compatible motor action chunks for continual policy refinement.

5. **Sim-to-Real Continual Field Evolution**  
   Bridges multi-benchmark humanoid simulation (`SIMPLE`, `LocoManiLab`, `BiGym 2.0`, `HumanoidArena`, `BEHAVIOR-1K`, `Genie Sim 3.0`) and physical humanoid fleets (`Unitree G1`, `Leju Kuavo`, `AgiBot Lingxi X2`, `Galbot G1`, etc.) for continual real-world operation under hardware safety supervision, privilege-free `pass / fail / uncertain` outcome judgment, and reversible operator/autonomous reset protocols.

---

## Target Simulation Benchmarks & Humanoid Platforms

| Category | Scope |
| :--- | :--- |
| **Simulation Benchmarks** | `SIMPLE`, `LocoManiLab`, `BiGym 2.0`, `HumanoidArena`, `BEHAVIOR-1K`, `Genie Sim 3.0` |
| **Humanoid Morphologies** | Bipedal Whole-Body (`Unitree G1`, `Leju Kuavo`, `AgiBot Lingxi X2`), Wheeled-Torso Dual-Arm (`Galaxea R1 Pro`, `GenieSim G2`, `Galbot G1`) |
| **Target Real-World Domains** | Industrial / Factory Manipulation, Kitchen Tidying & Appliance Interaction, Retail Shelf Pick-and-Restock |

---

## Release Roadmap

- [x] Research manifesto, high-level prototype architecture, and core design claims
- [ ] Core cross-embodiment contracts (`L0 / L1 / L2`) and symmetric closed-loop execution sandbox
- [ ] Multi-benchmark humanoid simulation adapters and motion-planning integration
- [ ] Privilege-isolated continual RSI engine, scoped verification gate, and dual-track VLM/VLA flywheel exporter
- [ ] Hardware safety supervisor and real-world humanoid field RSI adapters

---

## Citation

If you find this architecture vision useful for your research, please consider citing:

```bibtex
@misc{humanoidembodiedrsi2026,
  author       = {xuejun7777},
  title        = {HumanoidEmbodiedRSI: Cross-Embodiment Humanoid Embodied Agent and Continual Recursive Self-Improvement},
  year         = {2026},
  howpublished = {\url{https://github.com/xuejun7777/HumanoidEmbodiedRSI}}
}
```
