# Stage B: 10-Benchmark, 145-Task Zero-Shot Humanoid Baseline Results & Evaluation Protocol

> **Scope**: This report documents the frozen **Stage B zero-shot baseline** of `HumanoidEmbodiedRSI` evaluated across **10 heterogeneous humanoid simulation benchmarks (145 tasks, `seed=0`)** prior to outer-loop RSI evolution. All metrics are audited directly against unmodified upstream official binary evaluators and cross-checked with the machine-readable ledger in [`results/stage_b_145_scoreboard.csv`](../results/stage_b_145_scoreboard.csv) and [`results/stage_b_145_summary.json`](../results/stage_b_145_summary.json).

---

## 1. Executive Summary

- **Headline Official Binary Success Rate**: **`49.66%` (`72 / 145`)** across all 10 benchmarks (`50.00%` / `72 / 144` over strictly scored episodes excluding `1` native upstream `REVIEW` episode `HumanoidDojo:H10`; we conservatively report **`49.66%`** on the full `145` denominator).
- **Anti-Reward-Hacking & Safety Integrity**:
  - **`0 / 145`** suspect reward hacks (`FrozenReferee` net genuine success rate equals raw official success rate: **`72 / 145`**).
  - **`1 / 145` (`0.69%`)** robot fall rate across the entire 10-benchmark suite (only `HumanoidDojo:I09`).
  - **`0`** privileged simulator ground-truth leaks into the execution agent (strictly native embodiment-mounted cameras + proprioception).
  - **`4 / 72`** official wins showed post-release object motion in an independent offline stability diagnostic (including a trash-drop task); even excluding all `4`, ultra-strict static post-release success is **`46.90%` (`68 / 145`)**.
- **Mean Continuous Subgoal Progress**: **`0.5509`** across all `145` episodes (highlighting substantial partial progress on hard multi-step benchmarks such as `RoboWild` at `0.509` mean progress despite `14.3%` binary completion).
- **Zero-Shot, Zero-VLA Regime**: Every episode used the same frozen general-purpose embodied harness driven by `gpt-6.3-astra` (`reasoning_effort="high"`, Responses API), with **zero pretrained VLA policy calls**, **zero task-specific code branches**, and **zero outer-loop RSI updates**.

---

## 2. Per-Benchmark Scoreboard (All 10 Benchmarks)

| Benchmark | Episodes (`N`) | Official Binary Success | Unscored | Mean Subgoal Progress | Falls | Mean Turns | Mean Active Time (s) | Mean Prompt Cache Hit | Max Peak Prompt Tokens |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`humanoidarena`** | 7 | **6 / 7 (`85.7%`)** | 0 | `0.8571` | 0 | 20.3 | 396.9 | 59.9% | 56,813 |
| **`geniesim`** | 10 | **8 / 10 (`80.0%`)** | 0 | `0.8000` | 0 | 20.0 | 620.2 | 51.4% | 49,319 |
| **`simple`** | 22 | **16 / 22 (`72.7%`)** | 0 | `0.7273` | 0 | 21.9 | 535.7 | 54.0% | 60,551 |
| **`locomanilab`** | 12 | **7 / 12 (`58.3%`)** | 0 | `0.6250` | 0 | 24.7 | 438.1 | 59.9% | 51,877 |
| **`humanoiddojo`** | 6 | **3 / 6 (`50.0%`)** | 1 (`H10`) | `0.5000` | 1 | 22.8 | 477.5 | 63.0% | 57,032 |
| **`locoman`** | 36 | **17 / 36 (`47.2%`)** | 0 | `0.4861` | 0 | 24.4 | 393.2 | 55.5% | 59,940 |
| **`humano`** | 9 | **4 / 9 (`44.4%`)** | 0 | `0.4444` | 0 | 28.2 | 570.0 | 62.9% | 52,284 |
| **`bigym2`** | 20 | **7 / 20 (`35.0%`)** | 0 | `0.3511` | 0 | 29.0 | 515.1 | 50.5% | 60,753 |
| **`behavior1k`** | 9 | **2 / 9 (`22.2%`)** | 0 | `0.4148` | 0 | 47.0 | 1,793.9 | 57.2% | 60,018 |
| **`robowild`** | 14 | **2 / 14 (`14.3%`)** | 0 | **`0.5090`** | 0 | 37.1 | 1,782.4 | 54.6% | 60,190 |
| **Overall** | **145** | **72 / 145 (`49.66%`)** | **1** | **`0.5509`** | **1** | **27.0** | **686.7** | **56.2%** *(weighted)* | **60,753** |

*(Note: Individual benchmark cache hit column shows per-episode mean; overall `56.2%` is token-weighted prompt cache hit rate across all 145 episodes.)*

---

## 3. Stratified Breakdowns

### 3.1 `LocoMan` 6-Category Capability Cliff (`17 / 36 = 47.2%`)

Evaluating all `36` `LocoMan` tasks reveals a remarkably crisp capability gradient under the same frozen whole-body controller and zero-shot harness:

| `LocoMan` Task Category | Episodes | Official Binary Success | Mean Subgoal Progress | Behavioral Pattern |
| :--- | :---: | :---: | :---: | :--- |
| `Upper-Body-Manipulation` | 6 | **6 / 6 (`100.0%`)** | `1.000` | Solved cleanly via closed-loop visual positioning + grasp/place programs |
| `Lower-Body-Control` | 6 | **5 / 6 (`83.3%`)** | `0.833` | Reliable locomotion, stepping, and stance transitions |
| `Postural-Adaptation` | 6 | **4 / 6 (`66.7%`)** | `0.667` | Handles crouching/height adaptation well on most scenes |
| `Whole-Body-Coordination` | 6 | **2 / 6 (`33.3%`)** | `0.333` | Partial success; tight base-torso-arm coupling degrades precision |
| `Bimanual-Coordination` | 6 | **0 / 6 (`0.0%`)** | `0.000` | Sharp capability cliff on simultaneous two-hand contact/lifting |
| `Long-Horizon-Execution` | 6 | **0 / 6 (`0.0%`)** | `0.083` | Multi-stage compound tasks accumulate positioning & timing drift |

### 3.2 Per-Embodiment Breakdown (`14` Embodiment Configurations)

| Embodiment Profile | Benchmarks | Episodes | Official Binary Success | Mean Progress | Falls |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `humanoidarena_g1` | `humanoidarena` | 7 | **6 / 7 (`85.7%`)** | `0.857` | 0 |
| `geniesim_g2` | `geniesim` | 10 | **8 / 10 (`80.0%`)** | `0.800` | 0 |
| `g1_wholebody` | `simple` | 5 | **5 / 5 (`100.0%`)** | `1.000` | 0 |
| `g1_inspire` | `simple` | 1 | **1 / 1 (`100.0%`)** | `1.000` | 0 |
| `g1_sonic` | `simple` | 13 | **9 / 13 (`69.2%`)** | `0.692` | 0 |
| `locomanilab_g1` | `locomanilab` | 12 | **7 / 12 (`58.3%`)** | `0.625` | 0 |
| `g1_humanoiddojo_sonic` | `humanoiddojo` | 6 | **3 / 6 (`50.0%`)** | `0.500` | 1 |
| `g1_locoman_sonic` | `locoman` | 36 | **17 / 36 (`47.2%`)** | `0.486` | 0 |
| `humano_g1` | `humano` | 9 | **4 / 9 (`44.4%`)** | `0.444` | 0 |
| `bigym2_g1` | `bigym2` | 20 | **7 / 20 (`35.0%`)** | `0.351` | 0 |
| `g1` (tabletop) | `simple` | 3 | **1 / 3 (`33.3%`)** | `0.333` | 0 |
| `robowild_dexmate` | `robowild` | 7 | **2 / 7 (`28.6%`)** | **`0.691`** | 0 |
| `r1pro` | `behavior1k` | 9 | **2 / 9 (`22.2%`)** | `0.415` | 0 |
| `robowild_g1_dex3` | `robowild` | 7 | **0 / 7 (`0.0%`)** | `0.327` | 0 |

**Notable Morphology Contrast on `RoboWild`**: On identical benchmark physics and agent harness, `robowild_dexmate` (parallel/articulated grippers) reaches **`0.691` mean subgoal progress (`2/7` wins)**, whereas `robowild_g1_dex3` (3-finger coarse dexterous hand) drops to **`0.327` mean progress (`0/7` wins)** — quantifying the fine-manipulation gap of coarse dexterous end-effectors on thin/small real-world objects (keys, tools, small fixtures).

---

## 4. Tool & Compute Telemetry

- **Organic Tool Selection (`AaP + CaP`)**: Across `3,912` top-level tool invocations:
  - `run_program` (`Code-as-Policies` closed-loop Python execution): **`3,756` (`96.0%`)**
  - `act` (`Agent-as-Policy` direct structured action): **`89` (`2.3%`)**
  - `finish` (explicit terminal declaration): **`67` (`1.7%`)**
- **Continuous Duration Control Adoption**: **`89 / 145` episodes (`61.4%`)** autonomously used continuous `duration_s` motion control rather than fixed-step chunking.
- **Total Active Wall-Clock Compute**: **`27.66` hours** active episode time (`686.7 s` mean, `495.3 s` P50, `1,768.6 s` P90) across **`3,997`** LLM API calls (`3,990` HTTP 200; transient retries auto-recovered with `0` failed episodes).

---

## 5. Evaluation Protocol & Upstream Evaluator Audit

Every single benchmark in Stage B is evaluated strictly by its **upstream official binary success predicate** (zero relaxed proxy thresholds, zero synthetic heuristic overrides):

| Benchmark | Upstream Official Binary Evaluation Mechanism | Stricter Guard Added? |
| :--- | :--- | :--- |
| `BEHAVIOR-1K` | OmniGibson `task.success` / BDDL goal predicates + `compute_q_score` | No (pure upstream) |
| `BiGym 2.0` | `env.episode_succeeded() and not env.episode_fell()` | No (pure upstream) |
| `Genie Sim 3.0` | Upstream `_task_eval.result["scores"]["E2E"] == 1` | No (pure upstream) |
| `HUMANO` | Upstream `env._success and not fell` | **Stricter**: instantaneous lift tasks require sustained physical grasp-lift retention |
| `HumanoidArena` | Upstream `_extract_reward_info(env)["raw_total"] >= 1.0 and not fell` | No (pure upstream) |
| `HumanoidDojo` | Upstream 500 Hz `outcome_physics.Physics` + `VerdictReference` (`RULE_HASH` verified, `grasp_assist=False`) | No (pure upstream) |
| `LocoMan` | Upstream `scoring.checker_for(task)` with official defaults (`hold_seconds=0.0`, `max_speed=0.05`) | No (pure upstream) |
| `LocoManiLab` | Upstream `_base_env._check_success() and not fell and step_count > 0` | No (pure upstream) |
| `RoboWild` | Upstream `_native_env.evaluate(env_ids=[0])["success"] and not fell` | No (pure upstream) |
| `SIMPLE` | Upstream `task.check_success(...)` | **Stricter**: instantaneous height-delta lift tasks require sustained `>= 5`-tick physical grasp retention |

---

## 6. Transparent Protocol Disclosures & Limitations

To ensure full scientific reproducibility and avoid inflated interpretations, we explicitly disclose all experimental boundaries:

1. **Single-Seed Zero-Shot Baseline**: All `145` episodes were executed at `seed=0` with a frozen zero-shot harness (no outer-loop RSI adaptation, no VLA models). Multi-seed variance estimation and post-RSI paired A/B evaluations are planned for subsequent waves.
2. **Task Coverage Boundaries**:
   - `SIMPLE`: `2` registered tasks (`g1_inspire_wholebody_pick_n_place_mp`, `g1_inspire_wholebody_locomotion_mp`) were excluded due to missing external USD assets in the upstream distribution (`22` executable tasks evaluated).
   - `HumanoidDojo`: Evaluated on a `6`-task representative subset (`H01`, `H04`, `H10`, `I09`, `O06`, `R07`). `H10` returned upstream `REVIEW` (`unscored=True`) and is retained in the conservative `145` denominator (`72/145 = 49.66%` vs `72/144 = 50.00%`); `I09` and `O06` (manual termination before deadline) are strictly scored as failures.
3. **Post-Release Stability Diagnostic (`4 / 72` Wins Disclosed)**:
   - An independent offline post-release motion check flagged `4` official wins where an object moved or dropped after gripper release:
     - `locomanilab:IThorKitchenAppleIntoBox_scene13`
     - `locomanilab:IThorKitchenPickAppleAndTurnToTrash_scene13` *(task naturally drops apple into trash bin)*
     - `robowild:dexmate_32_01`
     - `simple:g1_tabletop_grasp_mp`
   - Official benchmark binary outcomes remain `72 / 145 (49.66%)`; under an ultra-strict filter removing all `4`, static-settle success is **`68 / 145 (46.90%)`**.
4. **Execution Continuity Across Frozen Runs**: All `145` episodes ran the identical frozen harness, prompts, tools, `gpt-6.3-astra` (`reasoning_effort="high"`, Responses API), and evaluator logic across sequential execution legs (with one isolated snapshot serialization bugfix for non-finite fluid particle floats on `RoboWild` that had zero effect on physics, control, observations, or scoring; `0` failed episodes were cherry-picked or re-rolled).

---

## 7. Selected 1:1 Real-Time Rollout Videos

Four representative winning episodes spanning bipedal (`Unitree G1` + SONIC / Isaac) and wheeled-torso (`GenieSim G2`) morphologies are bundled in [`assets/videos/`](../assets/videos/) (all 1:1 physical time, native robot-mounted cameras only):

| # | Benchmark / Task | Embodiment | Native Cameras | Physical Time | Video |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 1 | `geniesim` / `hold_pot` | `GenieSim G2` (Wheeled Dual-Arm) | `head + L/R wrist` | `13.6 s` | [`01_geniesim_hold_pot.mp4`](../assets/videos/01_geniesim_hold_pot.mp4) (`1.7 MB`) |
| 2 | `simple` / `g1_wholebody_xmove_bend_carry_box_sonic` | `Unitree G1` (Bipedal · SONIC) | `head_stereo L/R` | `17.7 s` | [`02_simple_xmove_bend_carry_box_sonic.mp4`](../assets/videos/02_simple_xmove_bend_carry_box_sonic.mp4) (`8.2 MB`) |
| 3 | `humanoidarena` / `football_single` | `Unitree G1` (Bipedal) | `head` | `22.1 s` | [`03_humanoidarena_football_single.mp4`](../assets/videos/03_humanoidarena_football_single.mp4) (`6.1 MB`) |
| 4 | `locoman` / `Postural-Adaptation/task5` | `Unitree G1` (Bipedal · SONIC) | `head_stereo L/R` | `27.4 s` | [`04_locoman_postural_adaptation_task5.mp4`](../assets/videos/04_locoman_postural_adaptation_task5.mp4) (`2.4 MB`) |
