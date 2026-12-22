# HumanoidEmbodiedRSI

**Cross-Embodiment Humanoid Embodied Agent & Continual Recursive Self-Improvement**

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Release-Stage_B_Results_%26_Diagnostics_(Code_Upcoming)-brightgreen.svg)](#release-roadmap)
[![Benchmarks](https://img.shields.io/badge/Benchmarks-10_Humanoid_Simulators_%7C_145_Tasks-blue.svg)](#stage-b-zero-shot-baseline-results-10-benchmarks--145-tasks)

> **Release Scope Notice (2026-12-22)**: Ahead of our upcoming technical report on arXiv, this update releases the **complete Stage B zero-shot baseline results across 10 heterogeneous humanoid simulation benchmarks (145 tasks)**, **sanitized per-task scoreboards**, and **cross-benchmark failure & diagnostic analyses** (`docs/` and `results/`).  
> **Code Release Policy**: The full runtime codebase, embodiment adapters, and continual RSI engine are still undergoing active engineering refinement and sim-to-real validation, and are **intentionally not included in this documentation/results release**. Code will be open-sourced in phases per the [Release Roadmap](#release-roadmap).

---

## Stage B Zero-Shot Baseline Results (10 Benchmarks · 145 Tasks)

Under a **single frozen, zero-shot embodied agent harness** (`gpt-6.3-astra`, `reasoning_effort="high"`, **zero VLA policies**, **zero task-specific hardcoding**, **zero outer-loop RSI iterations**, `seed=0`, native embodiment-mounted cameras only), our unified `Agent-as-Policy + Code-as-Policy` (`AaP + CaP`) harness achieves **`49.66%` (`72 / 145`)** official binary task success across **10 heterogeneous humanoid & mobile-manipulator benchmarks**:

| Benchmark | Morphology / Embodiment | Tasks (`N`) | Official Binary Success | Mean Subgoal Progress | Falls | Mean Turns | Mean Active Time |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`HumanoidArena`** | Bipedal Whole-Body (`Unitree G1`) | 7 | **6 / 7 (`85.7%`)** | `0.857` | 0 | 20.3 | 397 s |
| **`Genie Sim 3.0`** | Wheeled-Torso Dual-Arm (`GenieSim G2`) | 10 | **8 / 10 (`80.0%`)** | `0.800` | 0 | 20.0 | 620 s |
| **`SIMPLE`** | Bipedal Whole-Body (`Unitree G1` + Dex-3 / Inspire) | 22 | **16 / 22 (`72.7%`)** | `0.727` | 0 | 21.9 | 536 s |
| **`LocoManiLab`** | Bipedal Whole-Body (`Unitree G1`) | 12 | **7 / 12 (`58.3%`)** | `0.625` | 0 | 24.7 | 438 s |
| **`HumanoidDojo`** | Bipedal Whole-Body (`Unitree G1` · SONIC) | 6* | **3 / 6 (`50.0%`)** | `0.500` | 1 | 22.8 | 478 s |
| **`LocoMan`** | Bipedal Whole-Body (`Unitree G1` · SONIC) | 36 | **17 / 36 (`47.2%`)** | `0.486` | 0 | 24.4 | 393 s |
| **`HUMANO`** | Bipedal Whole-Body (`Unitree G1` · SONIC) | 9 | **4 / 9 (`44.4%`)** | `0.444` | 0 | 28.2 | 570 s |
| **`BiGym 2.0`** | Bipedal Whole-Body (`Unitree G1`) | 20 | **7 / 20 (`35.0%`)** | `0.351` | 0 | 29.0 | 515 s |
| **`BEHAVIOR-1K`** | Wheeled-Torso Dual-Arm (`Galaxea R1 Pro`) | 9 | **2 / 9 (`22.2%`)** | `0.415` | 0 | 47.0 | 1,794 s |
| **`RoboWild`** | Bipedal (`G1` Dex-3) & Wheeled Dual-Arm (`DexMate`) | 14 | **2 / 14 (`14.3%`)** | **`0.509`** | 0 | 37.1 | 1,782 s |
| **Total (All 10)** | **Heterogeneous Bipedal + Wheeled Humanoids** | **145** | **72 / 145 (`49.66%`)** | **`0.5509`** | **1 (`0.69%`)** | **27.0** | **687 s** |

### Evaluation Integrity & Honest Boundaries

- **100% Upstream Official Binary Evaluators**: Every benchmark is scored strictly by its unmodified upstream official binary evaluator (with stricter sustained grasp-lift retention guards on instantaneous height-delta lift tasks in `SIMPLE` and `HUMANO` to block knock/bounce reward hacking: **`0` suspect reward hacks**).
- **Conservative Full-Denominator Reporting**: `HumanoidDojo:H10` terminated with the upstream evaluator's native `REVIEW` status (`1` unscored episode). Although scored-only accuracy is `72 / 144 (50.00%)`, we conservatively report **`49.66% (72 / 145)`** over the full denominator (and score `HumanoidDojo` `I09` / `O06` manual truncations strictly as failures).
- **Zero Cherry-Picked Retries**: Every task reflects a single frozen-policy rollout at `seed=0` (`0` policy retries on failed runs; only non-completed infrastructure/quota interruptions were resumed).
- **Coverage & Post-Release Stability Disclosures**:
  - `SIMPLE` evaluates `22 / 24` executable tasks (`2` tasks excluded due to missing external USD assets in the upstream distribution); `HumanoidDojo` evaluates a `6`-task representative subset.
  - An independent offline post-release stability check flagged **`4 / 72`** official wins with residual object motion after release (including a trash-drop task). Even if all `4` are strictly excluded, pure static-settle success remains **`46.90% (68 / 145)`**.

### Published Reports, Videos & Machine-Readable Results

- **[Stage B Results & Evaluation Protocol Report (`docs/STAGE_B_10BENCH_145TASK_RESULTS.md`)](docs/STAGE_B_10BENCH_145TASK_RESULTS.md)** — Full 10-benchmark breakdown, per-embodiment & `LocoMan` 6-category stratification, modality/tool telemetry, evaluator audit, and protocol disclosures.
- **[Cross-Benchmark Failure Analysis & Root-Cause Diagnosis (`docs/CROSS_BENCHMARK_FAILURE_ANALYSIS_AND_DIAGNOSIS.md`)](docs/CROSS_BENCHMARK_FAILURE_ANALYSIS_AND_DIAGNOSIS.md)** — Forensic failure taxonomy across all `73` non-winning episodes, separating substrate/controller-interface bottlenecks from core embodied capability frontiers (`LocoMan` bimanual/long-horizon cliff, `RoboWild` fine manipulation gap, `BiGym 2.0` self-collision over-conservatism, `BEHAVIOR-1K` base tilt latching, and long-context runtime scaling).
- **[Per-Task 145-Episode Scoreboard (`results/stage_b_145_scoreboard.csv`)](results/stage_b_145_scoreboard.csv)** & **[Aggregate Summary (`results/stage_b_145_summary.json`)](results/stage_b_145_summary.json)** — Sanitized machine-readable results for every task.

---

## Selected Real-Time Rollout Videos (1:1 Native Robot-Mounted Cameras)

All showcase clips below are rendered at **1:1 real physical time** using **only native embodiment-mounted cameras** (head / stereo / wrist views — zero external third-person cameras), directly from the frozen Stage B zero-shot baseline (`seed=0`, zero VLA). Click any preview to watch the full `.mp4`:

| **Genie Sim 3.0 · `hold_pot`** (`GenieSim G2`, Wheeled Dual-Arm)<br>Bimanual pot lift · 13 turns · `13.6 s` · `head + L/R wrist` | **SIMPLE · `xmove_bend_carry_box_sonic`** (`Unitree G1` · SONIC)<br>Crouch + bimanual box carry · 36 turns · `17.7 s` · `head_stereo L/R` |
| :---: | :---: |
| [![Genie Sim 3.0 hold_pot](assets/thumbs/01_geniesim_hold_pot.jpg)](assets/videos/01_geniesim_hold_pot.mp4)<br>[Watch 1:1 MP4 (`1.7 MB`)](assets/videos/01_geniesim_hold_pot.mp4) | [![SIMPLE bend carry box](assets/thumbs/02_simple_xmove_bend_carry_box_sonic.jpg)](assets/videos/02_simple_xmove_bend_carry_box_sonic.mp4)<br>[Watch 1:1 MP4 (`8.2 MB`)](assets/videos/02_simple_xmove_bend_carry_box_sonic.mp4) |
| **HumanoidArena · `football_single`** (`Unitree G1`, Bipedal)<br>Dynamic locomotion & ball kicking · 23 turns · `22.1 s` · `head` | **LocoMan · `Postural-Adaptation/task5`** (`Unitree G1` · SONIC)<br>Whole-body crouch & rack reach · 29 turns · `27.4 s` · `head_stereo L/R` |
| [![HumanoidArena football_single](assets/thumbs/03_humanoidarena_football_single.jpg)](assets/videos/03_humanoidarena_football_single.mp4)<br>[Watch 1:1 MP4 (`6.1 MB`)](assets/videos/03_humanoidarena_football_single.mp4) | [![LocoMan Postural-Adaptation task5](assets/thumbs/04_locoman_postural_adaptation_task5.jpg)](assets/videos/04_locoman_postural_adaptation_task5.mp4)<br>[Watch 1:1 MP4 (`2.4 MB`)](assets/videos/04_locoman_postural_adaptation_task5.mp4) |

---

## 核心愿景与定位导读（Executive Vision）

**HumanoidEmbodiedRSI** 是一套面向多构型人形机器人的**具身智能体与持续递归自进化（Embodied Recursive Self-Improvement, RSI）**系统框架，围绕三大核心阶段设计并服务于真实场景落地：

- **Stage 1 — 跨构型人形仿真闭环外骨骼与持续自进化（Cross-Embodiment Simulation Harness & RSI）**：在 `SIMPLE`、`LocoManiLab`、`BiGym 2.0`、`HumanoidArena`、`BEHAVIOR-1K`、`Genie Sim 3.0`、`RoboWild`、`LocoMan`、`HUMANO`、`HumanoidDojo` 等 **10 大仿真基准**与多种双足、轮式人形本体上，在严格防特权泄露前提下构建统一零样本具身外骨骼，并进一步驱动外环持续进化可复用技能、控制原语与跨任务记忆。
- **Stage 2 — 无损全身数据飞轮与后训练（Whole-Body Data Flywheel & Post-Training）**：长期规划打通“非参数化技能/脚手架进化”与“参数化基座后训练”，从验证通过且无安全违规的闭环轨迹中自动沉淀高层多模态推理/校验语料与高频耦合全身遥测（本轮 Stage B 仅发布零样本基准评测与诊断结果，暂不涉及飞轮后训练宣称）。
- **Stage 3 — 守卫式真机部署与真实场景持续进化（Guarded Sim-to-Real & Continual Field RSI）**：面向工厂作业、厨房操作、零售便利店等真实落地场景，支持双足及轮式人形真机平台在硬件安全监督、无特权自主结果评估与可逆复位机制下开展现场部署与持续演进。

---

## Prototype Loop Overview

```mermaid
flowchart LR
    A["Closed-Loop Embodied Agent (AaP + CaP)"] --> B["Cross-Embodiment Control Stack (Plan / Skill / WBC / Native / VLA)"]
    B --> C["10 Humanoid Sim Benchmarks & Physical Robots"]
    C -->|"Sensor-Grounded Evidence"| D["Privilege-Isolated Continual RSI"]
    D -->|"Evolved Skills, Memory & Scaffolding"| A
    C -.->|"Future Stage 2: Clean Rollouts"| E["Dual-Track Data Flywheel (VLM + Whole-Body VLA)"]
    E -.->|"Post-Training Re-Injection"| A
    E -.->|"Policy Update"| B
```

---

## Core Claims

1. **Zero-Straitjacket Closed-Loop Embodied Agency (`Agent-as-Policy + Code-as-Policy`)**  
   Unifies multimodal deliberation (`act`) and persistent closed-loop program execution (`run_program`) over heterogeneous humanoid control modalities—collision-aware motion planning, composable manipulation/locomotion skills, whole-body control (WBC), direct low-level control, and optional learned VLA policies—while grounding every step in sensor receipts and physical contact verification. In Stage B, `gpt-6.3-astra` autonomously invoked `run_program` in **`96.0%`** of action turns (`3,756` calls) without rigid scripted pipelines.

2. **Hierarchical Cross-Embodiment Generalization**  
   Separates robot-agnostic spatial geometry and active perception primitives from morphology-family controllers (bipedal whole-body, wheeled-torso, parallel-jaw, dexterous hands) and declarative per-robot kinematic/dynamic profiles, enabling one unified agent harness to operate across **10 distinct simulation stacks and 14 embodiment configurations** without task-specific branching.

3. **Privilege-Isolated & Scope-Bounded Continual `RSI`**  
   Strictly prevents ground-truth simulator leakage into execution agents or evolution diagnostics: all online decisions rely solely on native robot-mounted cameras, proprioception, and public verification receipts. Outer-loop updates are gated by frozen independent referees and paired statistical validation.

4. **Full-Stack Dual-Track Data Flywheel (Planned Stage 2)**  
   Designed to bridge non-parametric scaffolding/skill evolution with parametric foundation-model improvement once clean, verified cross-benchmark rollouts and multi-turn trajectories are curated for post-training.

5. **Sim-to-Real Continual Field Evolution (Planned Stage 3)**  
   Targets transfer from multi-benchmark humanoid simulation to physical humanoid platforms (`Unitree G1`, `Leju Kuavo`, `AgiBot Lingxi X2`, `Galbot G1`, etc.) under hardware safety supervision, privilege-free outcome verification, and infinite-session interactive runtime memory.

---

## Target Simulation Benchmarks & Humanoid Platforms

| Category | Scope |
| :--- | :--- |
| **Evaluated Simulation Benchmarks (10)** | `HumanoidArena`, `Genie Sim 3.0`, `SIMPLE`, `LocoManiLab`, `HumanoidDojo`, `LocoMan`, `HUMANO`, `BiGym 2.0`, `BEHAVIOR-1K`, `RoboWild` |
| **Humanoid Morphologies** | Bipedal Whole-Body (`Unitree G1` with Dex-3 / Inspire / parallel grippers, `Leju Kuavo`, `AgiBot Lingxi X2`), Wheeled-Torso Dual-Arm (`Galaxea R1 Pro`, `GenieSim G2`, `DexMate`, `Galbot G1`) |
| **Target Real-World Domains** | Industrial / Factory Manipulation, Kitchen Tidying & Appliance Interaction, Retail Shelf Pick-and-Restock |

---

## Release Roadmap

- [x] Research manifesto, high-level prototype architecture, and core design claims (Nov 2026)
- [x] **Stage B 10-benchmark, 145-task zero-shot baseline results, sanitized per-task scoreboard, and cross-benchmark failure diagnostics** (Dec 2026)
- [ ] Technical report on arXiv (upcoming)
- [ ] Next-generation unified infinite-session runtime, multi-tier embodied memory, and outer-loop continual RSI experimental results
- [ ] Phased open-source code release (core cross-embodiment contracts, multi-benchmark adapters, RSI engine, and hardware safety layers)

---

## Citation

If you find this work or our cross-benchmark diagnostic findings useful for your research, please consider citing:

```bibtex
@misc{humanoidembodiedrsi2026,
  author       = {xuejun7777},
  title        = {HumanoidEmbodiedRSI: Cross-Embodiment Humanoid Embodied Agent and Continual Recursive Self-Improvement},
  year         = {2026},
  howpublished = {\url{https://github.com/xuejun7777/HumanoidEmbodiedRSI}}
}
```
