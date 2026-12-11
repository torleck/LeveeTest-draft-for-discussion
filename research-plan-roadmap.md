# Research Plan & Development Roadmap

## Overtopping–Piping Coupled Levee Breach: SPHinXsim Simulation and Reinforcement-Learning Design

**Author:** Xingshuo Yang (Northeastern University)  
**Prepared for:** Prof. Xiangyu Hu, Technical University of Munich  
**Status:** Draft — for online discussion  
**Date:** December 2026

---

## 1. Motivation

Earth levees and embankments are critical infrastructure for protecting polders
and low-lying regions from flooding. Under extreme weather, however, they are
prone to breach through two coupled mechanisms:

1. **Overtopping** — water flowing over the crest and eroding the downstream face.
2. **Piping** — seepage through the foundation that progressively erodes an
   internal channel until the levee collapses.

A breach of this kind can cause severe casualties and property loss, which makes
an intelligent disaster-prevention and mitigation plan urgently necessary. This
research proposes to:

- **Open a water–soil erosion channel first** — i.e. simulate the coupled
  overtopping–piping breach with SPHinXsim, and
- **Then use reinforcement learning (RL) to make the breach evolution optimizable**
  — i.e. learn blocking (rescue) strategies that minimize the damage.

The overall pipeline is: **numerical simulation → RL training → optimized
blocking plan**, closing the loop between *forecast* and *action*.

---

## 2. Scope and Uniqueness

The study explicitly considers scenarios that are rarely treated together in a
single benchmark:

- **Pipes in the foundation** (piping initiation channels),
- **Anti-seepage wall** cases, and
- **Mixed levee** (layered / composite) cases.

This combination — a coupled overtopping–piping breach, run through SPHinXsim and
steered by an RL agent that optimizes pile-sinking blocking — is the distinctive
contribution of the work.

---

## 3. Research Plan (from the proposal)

The research is organized around a closed control loop:

![Closed-loop reinforcement-learning design](images/rl-control-loop.png)

*The RL control loop: SPHinXsim simulation provides the environment and state maps
(`Map t₁ … t₄`); a neural-network agent forecasts breach evolution and outputs a
pile-sinking blocking action (pile spacing, burial depth, number of rows); the
environment returns a reward that closes the training loop.*

Key components of the plan:

| Component | Role |
|---|---|
| **Numerical simulation** (SPHinXsim) | Forward model of the breach; produces state maps `Map t_1 … t_4` |
| **Forecast** | Predicts breach evolution from the current state |
| **State maps** `Map t_1 … t_4` | Temporal snapshots fed to the agent |
| **Agent** (neural network) | Chooses the blocking **action** |
| **Action** | Pile-sinking blocking plan (see below) |
| **Environment** | Initial environment; evolves under the agent's actions |
| **Reward** | Quantifies breach damage reduction |
| **Training** | RL loop over many simulated episodes |

The **blocking plan** is parameterized by three design variables the agent
controls:

- **Pile spacing**,
- **Number of rows of piles**, and
- **Burial depth** of the piles.

The reference blocking strategy is a **pile-sinking blocking test**, which is the
physical intervention the RL agent learns to optimize.

---

## 4. Reference Case: Current Status

The SPHinXsim side of this research is anchored by a concrete reference case — the
**dam overtopping with a breach notch** — described in
[`docs/reference-case-overtopping.md`](reference-case-overtopping.md).

A concise summary of where things stand:

| Aspect | Status |
|---|---|
| `fluid_dynamics` free-surface SPH | ✅ available |
| Rigid structural bodies (levee, foundation, walls) | ✅ available |
| `triangle_mesh` / STL import for a through-thickness notch | ✅ working, with manual mesh authoring |
| Coupled piping (foundation pipes) | ⬜ to be added |
| Anti-seepage wall / mixed levee cases | ⬜ to be added |
| Pile-sinking blocking model | ⬜ to be added |
| RL agent ↔ SPHinXsim interface | ⬜ to be developed |

The model views and scenario sketches for the case are shown below.

**Levee model views**

![Levee 3D numerical model](images/levee-3d-model.png)

*The 3D numerical model: trapezoidal levee body (grey) over a layered foundation,
with the surrounding computational domain boundary.*

![Levee side view](images/levee-side-view.png)

*Side view of the levee–foundation numerical model section.*

**Reference / scenario sketches**

![Seepage cross-section reference model](images/levee-seepage-cross-section.png)

*Reference model: seepage cross-section with phreatic line and geological layers.*

![Anti-seepage wall case](images/levee-anti-seepage-wall.png)

*Case of anti-seepage wall.*

![Mixed levee case](images/levee-mixed-case.png)

*Case of mixed levee.*

**Simulation target**

![SPH–DEM breach simulation](images/levee-breach-sphdem.png)

*Simulation target: SPH–DEM coupled failure of a dam with a preset breach notch
(adapted from a reference study).*

---

## 5. Development Roadmap

> Short, incremental, and reviewable in the two-step PR flow described in
> `project/README.md`. Each phase produces a runnable artefact.

### Phase 0 — Reference case as-is (current)

Land the overtopping notch reference case (JSON + mesh + discussion) as a draft
PR, so the case becomes a shared, runnable baseline for the discussion.

**Deliverable:** `kuiba_overtopping.json` + `dam_full.stl` + this document.

### Phase 1 — Extend the physics to the coupled breach

- Add **foundation pipes** to the reference case (piping initiation channels).
- Add the **anti-seepage wall** and **mixed levee** configurations as named
  scenarios.
- Validate the erosion front qualitatively against the expected overtopping–piping
  interaction.

**Deliverable:** a set of runnable JSON scenarios covering piping + anti-seepage
wall + mixed levee.

### Phase 2 — Quantitative breach metrics

- Add reduced quantities to make the breach *quantitative* rather than
  qualitative: breach width growth, outflow discharge, downstream water depth.
- Use these metrics as the **reward** signal for the RL loop.

**Deliverable:** instrumented simulation that outputs breach metrics per time step.

### Phase 3 — RL interface and blocking action space

- Define the **action space** (pile spacing, number of rows, burial depth).
- Define the **observation** (state maps `Map t_1 … t_4`, forecast).
- Define the **reward** (damage reduction).
- Build the agent ↔ SPHinXsim interface and run the first training loop.

**Deliverable:** a minimal end-to-end RL ↔ SPHinXsim training pipeline.

### Phase 4 — Evaluation and validation

- Compare the learned blocking plan against the baseline (no intervention).
- Sweep the design variables to characterize the optimized plan.
- Validate against experimental or reference data where available.

**Deliverable:** results report + optimized blocking plan.

### Phase 5 — Promotion

- Move hardened features into `sphinxsim/sph_simulation/`, relocate cases into
  `tests/`, and add CI coverage, following the two-step workflow.

---

## 6. Open Questions for the Discussion

- Should the coupled **piping** be modeled as a second fluid phase, an erosion
  model, or a prescribed internal channel? Which is most tractable in SPHinXsim?
- What is the appropriate **reward function** — breach width, outflow volume,
  downstream inundation area, or a combination?
- What RL algorithm (e.g. DQN, PPO) and **action discretization** best suit the
  pile-sinking blocking action space?
- How should the **simulation speed** be managed to make RL training (which needs
  many episodes) feasible — reduced-order models, coarser spacing, or GPU?
- Which scenario (piping, anti-seepage wall, mixed levee) should be the first
  validation target?

---

## 7. Relation to the Platform Feature Gaps

This research depends on the platform capabilities tracked in
[`docs/reference-case-overtopping.md`](reference-case-overtopping.md) §4. The
most relevant gaps for this roadmap are:

1. Robust mesh / geometry conditioning for complex levee cross-sections.
2. Declarative support for breach / notch / pipe features (instead of hand-built
   STL).
3. Quantitative, breach-specific observers (discharge, front position) needed as
   the RL reward signal.
4. A stable, scriptable interface for the RL loop to drive and read the solver.
