# Cross-Benchmark Failure Analysis & Root-Cause Diagnosis (Stage B · 145 Episodes)

> **Purpose**: A primary motivation for running a 145-task frozen baseline across 10 diverse humanoid simulators is to perform **forensic, evidence-backed attribution** before launching continual self-improvement (`RSI`). Rather than conflating simulator-interface bugs with agent intelligence deficits, this document strictly separates:
> 1. **Deterministic Substrate & Simulation-Interface Bottlenecks** (engineering defects to be fixed cleanly in the platform layer);
> 2. **Core Embodied Capability & Continual RSI Frontiers** (high-leverage generalization challenges to be solved via improved runtime memory, skill evolution, and whole-body control upgrades).

---

## 1. Full Failure Taxonomy Across All 73 Non-Winning Episodes

| Failure Mode | Count (`N=73`) | Share of Failures | Primary Affected Benchmarks | Diagnostic Interpretation |
| :--- | :---: | :---: | :--- | :--- |
| `zero_prog_manipulation_or_strategy` | **32** | `43.8%` | `locoman` (9), `bigym2` (5), `humano` (4), `locomanilab` (4), `simple` (4) | Contact/grasp geometry, bimanual alignment, or sub-optimal strategy |
| `zero_prog_kinematics_planner_blocked` | **12** | `16.4%` | `bigym2` (4), `locoman` (3), `behavior1k` (2), `simple` (2), `geniesim` (1) | Over-conservative self-collision capsules, IK reachability, or limit rejections |
| `budget_or_turn_exhausted_zero_prog` | **10** | `13.7%` | `locoman` (6), `bigym2` (3), `humano` (1) | Repeated local retries without escape strategy until turn/time cap |
| `partial_progress_0<prog<0.5` | **6** | `8.2%` | `robowild` (4), `behavior1k` (1), `bigym2` (1) | Completes early approach/manipulation stages, stalls mid-task |
| `late_stage_near_miss_prog>=0.5` | **6** | `8.2%` | `robowild` (4), `behavior1k` (1), `locoman` (1) | Reaches `50%–82%` completion; misses final precision placement or verification |
| `budget_or_turn_exhausted_mid_progress` | **5** | `6.8%` | `behavior1k` (2), `robowild` (2), `locomanilab` (1) | Strong multi-step progress truncated by fixed turn/wall-clock ceilings |
| `unscored:official_review` | **1** | `1.4%` | `humanoiddojo` (`H10`) | Upstream evaluator returned `REVIEW` status after full budget |
| `fell_balance_loss` | **1** | `1.4%` | `humanoiddojo` (`I09`) | Only balance-loss fall across all 145 episodes (`0.69%` fall rate) |

A striking quantitative finding: **`17 / 73` (`23.3%`)** of all non-winning episodes already achieved meaningful partial or near-miss subgoal progress (`partial_progress`, `late_stage_near_miss`, or `budget_exhausted_mid_progress`), including **`robowild:dexmate_30_06` (`0.818` = 9/11 subgoals)** and **`behavior1k:tidying_bedroom` (`0.667`)**.

---

## 2. Category A — Deterministic Substrate & Interface Bottlenecks (Platform Fixes)

Forensic inspection of `5,315` structured action receipts across all `145` episodes uncovered **4 concrete substrate/infrastructure bottlenecks** that artificially depressed zero-shot performance:

### A1. `[P0]` `BiGym 2.0` Adjacent Shoulder–Torso Self-Collision Over-Conservatism
- **Evidence**: `BiGym 2.0` triggered **`115` `self_collision_path_rejected` blocks** across **`14 / 20` episodes** — accounting for **`55.6%` (`115 / 207`)** of all self-collision rejections across the entire 10-benchmark suite.
- **Dominant False-Positive Pairs**: Adjacent kinematic links (`torso_link <-> right_shoulder_yaw`: `22`, `torso_link <-> left_shoulder_yaw`: `15`, `torso_link <-> left_shoulder_roll`: `5`, `left_hip_roll_link <-> left_dex1`: `6`).
- **Task Impact**: Directly blocked natural reaching motions inside dishwasher racks and cabinet shelves, dragging `dishwasher_*` (`0/4`) and `store_*` (`0/3`) down — and even caused terminal settle rejection on `dishwasher_close`.
- **Root-Cause Remedy**: Calibrate the adjacent-link collision ignore matrix and shoulder/torso capsule radii against exact robot mesh geometry rather than forcing the agent to contort around false-positive collision spheres.

### A2. `[P0]` `BEHAVIOR-1K` Wheeled-Base Tilt Fault Latch & Coupled Shoulder–Wrist IK Stalls
- **Evidence**: Across just `9` `BEHAVIOR-1K` episodes (`Galaxea R1 Pro`), low-level safety guards fired **`130` times**:
  - `wheeled_base_tilt_exceeded` (`33` events) escalating into a **permanently latched `base_tilt_fault_latched`** (`3` episodes) that cannot recover even after backing away from minor door/table contact;
  - `ik_unreachable_coupled_shoulder_wrist` (`29` rejections);
  - `ik_branch_or_contact_stalled` (`35+` events) and `ik_tracking_diverged` (`6+` events).
- **Task Impact**: Even tasks where the agent solved high-level planning cleanly suffered repeated control stalls and hard lockouts when opening heavy articulated appliances (refrigerators, cabinets).
- **Root-Cause Remedy**: Separate recoverable transient contact-induced micro-tilt (allowing compliant back-off recovery) from genuine tip-over instability, and improve coupled torso-arm IK seeding for `R1 Pro`.

### A3. `[P1]` Context-Budget Estimator Drift Near 60K & Long-Horizon Truncation
- **Evidence**:
  - **`25 / 145` episodes (`17.2%`)** reached peak prompt tokens `>= 55,000`, with **`7` episodes** slightly exceeding the nominal `60,000` token cap (`60,018 – 60,753`) without triggering block eviction because local token estimation systematically under-estimated server-side multimodal + tool-output token counts by `~5%–8%` (no crashes occurred only because the backing model window exceeded 60K).
  - **`16 / 145` episodes (`11.0%`)** hit fixed turn or wall-clock ceilings (`policy_censored`), cutting off high-progress long-horizon runs right near completion (e.g., `robowild:dexmate_30_06` at `0.818`, `behavior1k:tidying_bedroom` at `0.667`).
- **Root-Cause Remedy**: Replace open-loop token estimation with closed-loop calibration against the previous turn's exact API-reported `prompt_tokens`, and transition to an **infinite-session-ready hierarchical context/memory architecture** so long-horizon tasks compact cleanly instead of hard-truncating.

### A4. `[P1]` Minor Contract Friction & Terminal Verifier Calibration Insights
- **Upper-Body Joint Limit Rejections (`SIMPLE`)**: Autonomous `run_program` trajectories triggered `23` minor upper-body joint-limit rejections (`limit_exceeded`), indicating a need for cleaner in-sandbox kinematic clamping / pre-check exposure.
- **Empirical Validation of Audit-Only Terminal Verifier (`L2`) Cold Start**: Across `63` terminal self-audit samples logged across all benchmarks, overall accuracy was `95.2%` (`TP=9, FP=2, TN=51, FN=1`), **but** `LocoManiLab` alone exhibited `FPR = 50.0%` (`2` false positives on `4` negative samples). Keeping the terminal `L2` critic strictly in silent `audit` mode until per-benchmark statistical calibration (`>= 30` samples, `TPR >= 85%`, `FPR <= 10%`) prevented premature false-positive early termination.

---

## 3. Category B — Core Embodied Capability & Continual RSI Frontiers

Once deterministic substrate bugs are factored out, the Stage B baseline cleanly exposes **three fundamental embodied intelligence frontiers** that will drive our next research wave:

### B1. Bimanual Synchronization & Coupled Whole-Body Coordination (`LocoMan` `0 / 12` Cliff)
- **Observation**: On `LocoMan`, the exact same agent scores **`100%` (`6/6`)** on single-arm upper-body manipulation and **`83.3%` (`5/6`)** on lower-body locomotion, yet drops to **`33.3%` (`2/6`)** on whole-body coordination and **`0.0%` (`0/12`)** across `Bimanual-Coordination` (`0/6`) and `Long-Horizon-Execution` (`0/6`) — generating **`58` progress-stall alerts** across `13` episodes (highest of all 10 benchmarks).
- **Root Cause**:
  1. Simultaneous dual-hand object clamping requires synchronized opposing-force closure, bilateral pose symmetry, and visual-tactile confirmation before lifting — a coupled closed-loop control skill that zero-shot code generation rarely nails in one shot without prior embodied experience.
  2. Whole-body base sway / posture settling during low-reach tasks introduces `2–5 cm` end-effector drift between visual localization and grasp execution.
- **Next-Step Direction**: Evaluate whole-body controller alternatives alongside `SONIC` under paired A/B testing, and allow continual RSI + embodied memory to distill reusable bimanual clamping and base-settle-before-grasp skills.

### B2. Fine-Grained Dexterous Manipulation & Morphology Gap (`RoboWild` `0.509` Progress vs `14.3%` Win)
- **Observation**: `RoboWild` achieves the most dramatic gap between continuous progress (**`0.509`**) and binary completion (**`2 / 14 = 14.3%`**). Eight failing episodes reached `0.333–0.818` progress.
- **Morphology Disparity**: `robowild_dexmate` achieved `0.691` mean progress (`2/7` wins), while `robowild_g1_dex3` scored `0.327` mean progress (`0/7` wins).
- **Root Cause**: Coarse 3-finger dexterous hands (`Dex-3`) struggle with millimeter-scale pinch grasps on cluttered tabletops (small keyrings, thin tools, recessed switches) without proactive clutter clearing, wrist-reoriented approach angles, and multi-view visual servoing.
- **Next-Step Direction**: Equip outer-loop RSI and multi-tier embodied memory with morphology-scoped manipulation lessons and reusable active-perception / decluttering / re-grasp skills, plus hardware-matched dexterous hand profiles.

### B3. Persistent Multi-Turn Failure Recovery & Stall Escape
- **Observation**: Across all `145` episodes, `35` episodes triggered `150` total progress-stall alerts — frequently when an initial grasp pose or door-opening angle failed and the agent repeated nearly identical perturbations rather than executing a strategic reset (backing up, re-orienting the base, clearing nearby clutter, or switching hands/grasp axes).
- **Next-Step Direction**: Introduce structured **episodic working memory + cross-task procedural lesson/skill memory** so the agent explicitly tracks failed physical hypotheses in-episode and transfers verified recovery strategies across tasks via continual RSI.

---

## 4. Prioritized Roadmap Derived From Stage B Diagnostics

1. **Wave 1 — Clean Substrate Closure**: Fix `BiGym 2.0` adjacent-link self-collision geometry, `BEHAVIOR-1K` recoverable micro-tilt vs fall separation + coupled IK seeding, and server-feedback-calibrated context budgeting.
2. **Wave 2 — Unified Infinite-Session Runtime & Multi-Tier Embodied Memory**: Unify bounded benchmark rollouts and unbounded interactive real-robot sessions under one memory-backed execution runtime (`working` / `episodic` / `spatial` / `procedural skill & lesson` memory).
3. **Wave 3 — Continual Outer-Loop RSI (`L3`) & Paired Confirmation**: Launch privilege-isolated outer-loop skill/prompt/memory evolution over this frozen `49.66%` (`72 / 145`) baseline, validating every candidate promotion via fresh paired ABBA testing under an independent frozen referee.
