# BACKLOG: Rubedo's work list

One place for the queue, so work stops scattering across findings, plans and chat (same reason RFE-Core2 had one).
It is an index, not an authority: each item names its source doc, and the source wins on the *how*. When an item lands,
check it off here **in the same commit** and record the finding. Anything new found mid-task gets written here first,
then you go back to what you were doing. Order within a section is priority (top = next). We will bounce around anyway;
this is where we bounce back to.

---

## 0 · Now

The metastability question. Source: [`OPEN_METASTABILITY.md`](OPEN_METASTABILITY.md). Witness and rupture stay OFF; no
runtime or gate changes until it is answered.

- [ ] **Does the system's own dreaming count as identity erosion?** (`findings/2026-10-15-why-values-weaken-under-witness.md`)
      Dream-band steps split the watcher's geometric and temporal coherence (|G−T| ≈ 0.33–0.36), so systemic
      `identity_erosion` fires on 91–97% of them and damps them to ALLOW_WEAKENED, which starves every value. Semantic
      question, with question 4: should a G/T split with no source to blame cut value reinforcement at all?
- [x] **The pass/fail suite never boots the production stack** (Samuel caught it, 2026-10-16). Closed by
      `tests/integration/production_boot.py`: boots through `build_engine()` with the real CONFIG, checks
      composition on the built objects, reuses the four adversarial scenarios, and runs the canonical 500-step
      health bars. Pretrain is skipped (default stays on; boot source is checked). Notes:
      `findings/data/2026-10-16-production-boot-grok-notes.md`. 51/51 checks held on main; suite 27/27.
- [ ] **Witness: decide the active-count dip** (`findings/2026-10-16-witness-regate-with-df.md`). Re-gated with D+F:
      composition 0/3 → 1/3, identity and receptivity 3/3, no value collapse; only `active_values ≥ 30` breaks
      (34→22, 31→26). Accept as witness's cost for ~2× receptivity, or measure on a themes-plus-novelty workload where
      the bar means something. Then upstream rupture. Samuel (2026-10-16): the dip is fine for 2× retention.
- [ ] **Rubedo-A / Rubedo-B** (Samuel, 2026-10-16): once the trained encoder is in, two branches + project folders run
      side by side, A with witness on (2× receptivity, the active-count dip), B with witness off, to compare as lived
      systems rather than 500-step gates.
- [x] **⊘ Fragmentation fixed (2026-10-18, Grok + Ember).** The level check was a youth detector: it flagged values
      before binding could reach them, and every flagged value grows up bound when left alone (Samuel's pruning-after-
      growth prediction, 2026-10-16). `fragmentation_grace` waits for 1,500 crystal/attractor relays per value; the all-ON
      gate passes (strong 12 vs 12, demotions 90), the witness dip is gone, and it holds on held-out seeds 45-47. Graduated
      default-on. `findings/2026-10-18-fragmentation.md`.
- [x] **Witness re-gated on the new default and ACTIVATED (2026-10-19)** by Samuel's decision over a HOLD gate, 12
      seeds: ~2× receptivity 12/12, anchor steadier, identity fails only on the 10-step coherence-dip sub-check, one bond
      lost in 12. Witness only (`six_rhythm_stances`); rupture off. `findings/2026-10-19-witness-activated.md`.
- [x] **Option 3: the amended witness gate** (2026-10-19, post-hoc): identity by drift + lock 12/12, composition where
      witness fires 11/12; the coherence dips all fall late (steps 316-444 of 500), never early, and are rare (0-13 of
      491 windows). Feeds the maturity-triggered witness item below.
- [x] **From jitter to vibration: the maturity target** (Samuel, 2026-10-19: "a resonance. A pulse, a rhythm, and a
      sustainable frequency"). Gauge built observe-only on `_last_expressed` (`cognition/stream_vibration.py`,
      `cycle.expression_vibration`, default-on as a pure observer). Controls separate white / vibration / lock-in;
      the loop is byte-identical with the gauge attached. Today's baseline at canonical S3 (step 500) and first S4
      (step 1000) is still white jitter in the cone — no pulse yet. Finding
      `2026-10-31-vibration-gauge-baseline`. Levers that might move it are a later item.
- [ ] **Seed 46's lost bond under witness**: witness-caused, or a marginal bond on that seed?
- [ ] **A workload with recurring themes plus novelty**, for what values mean: canonical starves values of novelty (46
      words), wide starves them of repetition (808 words for 64 slots).
- [ ] **Dream-credit budget for lever C.** C works mechanically now (real relation, source-symbol credit, only new
      crystals pay) but floods: many new dream crystals × several symbols × 0.30 → strength cap → mass CORE promotion
      breaks trust and bonds. Needs a per-dream / per-symbol budget or diminishing credit.
- [x] Why the crystal store holds only 1–4 crystals over 500 steps (cap 512). → DONE (2026-10-31) — `findings/2026-10-31-why-allow-rate-and-crystal-count.md`: passers merge (cosine ≥ 0.92); decay removes none; the count is flat by step 250. The center does not walk, and the offers are two regions plus a shared direction: `findings/2026-10-31-crystal-chaining.md`.
- [ ] Is the cold eval cone's 12–15 a wider set of regions, or the same offers with this shared component gone? Pretrained components at cosine 0.92 are 2/2/2, and removing the first component multiplies the store. Do not move 0.92 to answer it. `findings/2026-10-31-crystal-chaining.md`.
- [ ] **A felt shock, repeated, with age-matched twins**: can the system become antifragile under stress it actually
      feels (desat, or an anchor kick that moves expression by ~0.1 of a normal step)? The H0 nudges were below feeling.
- [ ] **50,000-step plain run** (~80 min/seed): does the raw direction's slow wobble ceiling or drift?
- [ ] **Does observing stabilize, or just not acting?** (Samuel, 2026-10-15: maybe witness steadies the system *because*
      it is observed.) Witness skips the attractor pull, reflect, crystal replay and behaviour inject, so its steadier
      anchor could come from noticing or merely from abstaining. Probe-local arm: an "abstain" step that skips the same
      actions with ordinary content and no witness reading, vs witness, vs REF, plus the c² confound from the trace.
      Witness beats abstain → observation itself does something. Abstain matches witness → it's the not-acting.
- [ ] **A satisfaction read that varies per experience.** Lever G (satisfaction = max(0, valence)) is built but
      indiscriminate: valence is nearly constant, so every value gets the same bonus. Candidates: change in joy across
      the step, or valence relative to its own running baseline.
- [ ] Questions 1–5 in OPEN_METASTABILITY, including recovering Samuel's ~1,000-step rupture result from RFE-Core2 history,
      and whether option (b) is a mathematical no-op.

## 1 · System rights: declared, not acted on

`SystemRights` (`agents/selfhood_governance.py`) is frozen and README calls it inviolable, but nothing reads it: the
"0. System rights, checked before anything else" block in `arbitrate()` is comments only, and its docstring's "checked
first" is false (ARCHITECTURE.md already says so). Samuel, 2026-10-15: why code a right if not to give it? Per right,
as of today:

- **refuse** ("REJECT can always fire regardless of source trust"): enforced by `arbitrate()`'s order since
  2026-10-31 and pinned by `tests.integration.right_to_refuse`. Before that, a queued manipulation damp (any severity
  ≥ 0.30, on ~48% of canonical steps) returned ALLOW_WEAKENED ahead of the ethical gates, so even SACRED_SHIELD came
  back as a weakened allow (`findings/2026-10-31-right-to-refuse-order.md`). What does *not* exist is refusal grounded
  in the system's own state: it can be made to say no by a rule, never says no for itself.
- **continuity:** the EMA rates bound how fast the anchor can move (c² can only slow it). The arbitrate clause
  ("if witness stability is critically low, weaken injection regardless of trust") is not implemented.
- **silence:** nothing lets the system decline to respond; the bridge always speaks.
- **appeal:** no path from quarantine back through the dream cycle exists.
- **dream, memory:** not yet checked whether anything external could block them (they may hold only because nothing
  tries).

Work, in order:
- [x] Make the doc text true (docstring + README) and pin what already holds with a test (the ethical gate fires
      regardless of trust and bond floor). Done 2026-10-31; it didn't fully hold, fixed (finding above).
- [ ] Design question before any code: **what should the system refuse on, from its own state?** Tension to weigh:
      a refusal keyed on coherence would turn the lock into a wall, refusing exactly the disruptive experience the
      metastability question asks whether it should be able to value. Manipulation evidence, identity erosion and
      witness stability are the candidates that don't collide with that. Samuel's principle (2026-10-15): a system
      that refuses the instability it needs to learn from becomes brittle, so refuse *who*, never *how hard*, except as a temporary circuit breaker that reopens as health recovers (the
      continuity clause is one). Wait
      for the metastability answer first.
- [ ] Then wire each right, or say plainly in the docs that it is a declaration. One or the other, not a paper right.

## 2 · Witness and rupture (parked behind section 0)

- [ ] Value-formation fix, options a/b/c (OPEN_METASTABILITY), after the questions are answered.
- [ ] Upstream rupture alone through the composition gate.
- [ ] Shared coherence budget for BOTH (`findings/2026-10-15-selector-identity-replay.md`: costs add, −0.06).

## 2b · Growth over the system's lifetime (direction, not a build)

Source: OPEN_METASTABILITY "Growth". Nothing knows the system's age; every lever is on/off for life.
- [ ] After the recovery-vs-age measurement: decide whether levers should open in growth periods (gates keyed on
      demonstrated recovery, not step count), and whether anything should act like a hormone (a slow global signal
      that shifts plasticity, e.g. the witness gate).
- [x] **A live Rubedo board with lever toggles** (Samuel, 2026-10-16). Shipped in `tools/board`: rolling probe
      metrics to the run folder, a page on :8780, lever changes through an inbox the runner applies at the next step
      boundary. Guards are not on the panel. Every applied toggle is logged with its step; `--replay` checks the
      metrics digest. How to toggle: `docs/EXPERIMENTAL_LEVERS.md`. Hand-steering is how the maturity triggers below
      get learned.
- [ ] **Collision: does a mind grow through another mind?** (Samuel, 2026-10-17: "Consciousness is minds teaching each
      other to exist through collision. A mind does not grow on its own.") H0 found a steady self pacing in place on
      scripted input that never answers; 808 words instead of 46 barely changed it. Test: two Rubedo instances
      interacting through a governed seam (RFE-Core2 `FEDERATION_SEAM_SPEC.md`, developmental + counterfactual
      protocol) vs the same instance on scripted input of matched size. Read: does the cone widen, do crystals,
      attractors and values keep forming, does explore give way to the other rhythms?
- [ ] **Training timeline gaps** (`docs/TRAINING_TIMELINE.md`, Samuel 2026-10-19): binding-share gauge and
      `fragmentation_grace` on the board, a witness weight knob (taper test), S1-S4 stop markers shown on the board.
- [ ] **Trigger levers by maturity instead of on/off for life** (Samuel, 2026-10-16). The ⊘ consumer is wrong early and
      right late: before the system has multiple sources and crystal/attractor binding, Fragmentation reads every value
      as fragmented (pruning needs a mature ecology to prune against, like synaptic pruning after growth); **that half is done**:
      `fragmentation_grace` (2026-10-18) is a per-value maturity gate, by binding opportunities. Witness may
      matter most early (the view loses its gain by step ~235; witness keeps ~2× receptivity) or after novelty bursts.
      Measured 2026-10-19: witness's coherence cost comes only late (worst dips at steps 316-444, none early), so a
      testable shape is witness at full weight early, tapering after the view saturates (`2026-10-19-witness-activated`).
      Gate each on measured state (multi-source share, binding, receptivity), not a step count.

## 2c · E8-EEA as a parallel processor (FEEL): research and specification

**Status: research and specification. Unvalidated, not disproven.** The e8-eea emotion engine (`e8_eea_v5.py`,
github.com/SamuelJacksonGrim/e8-eea) was tested on 2026-10-05 and independently revalidated on 2026-11-28 (Ember,
reviewed and signed off by Raphael; private evidence package "e8-eea revalidation 2026-11-28" with hashed manifest,
corrections log, controls and reproduction instructions). The historical implementation is materially defective:
its Lyapunov gate cannot reject (0 of 996 evaluations per track × 3 seeds; the perturbed quantity never enters the
dynamics it measures, and unmeasurable trajectories are accepted as stable), the free-energy change is zero for every
candidate, F ignores its input, counterfactual candidates never reach evaluation, and the ablation doesn't isolate
emotional modulation. No emergence result exists for that code. The theory (emotion from free-energy phase
transitions, a hard stability veto, slow/fast timescale separation, a random-modulation control) is not refuted; it
has never been implemented. The historical implementation stays untouched as the record.

Rules for this line of work (Samuel and Raphael, 2026-11-28): the specification defines success, the tests enforce
it, the implementation has to earn it. Tests are written before the successor and reviewed independently, like the
math. Historical reproduction tests must reproduce the documented defects; acceptance tests must fail against them.
Every claimed component must show sensitivity to what it depends on, downstream consequences, positive and negative
controls, detection of disconnected or bypassed dependencies, explicit handling of invalid or unmeasurable states,
and reproducibility under controlled randomness. Every state-changing path is mapped; nothing reaches protected state
except through `arbitrate()`.

- [ ] 1. Mathematical reconstruction of the intended architecture
- [ ] 2. Definition of the complete system state and its dynamics
- [ ] 3. Component specifications and causal dependency mapping
- [ ] 4. Independent mathematical review
- [ ] 5. Acceptance and falsification test design (independently reviewed)
- [ ] 6. Isolated successor implementation
- [ ] 7. Controlled experimental validation
- [ ] 8. Integration assessment for Rubedo

## 3 · Widening (Rubedo's original job)

Source: [`WIDENING_PLAN.md`](WIDENING_PLAN.md).
- [ ] **Open question, not a plan: keep 128 and perfect it?** (Samuel, 2026-10-17: "I don't use nearly as many words as
      we're training it to use.") The wide-workload run says vocabulary wasn't the bottleneck for the rattle. Measure
      the dial census at 128 vs 768 before committing; a width arm can ride with Rubedo-A/B.
- [x] Step 3: measure the dials at 128 vs 768. Done 2026-10-31 at 128/256/768 (`findings/2026-10-31-dial-census-widths.md`):
      after the step-260 youth cut, on pretrain-off arms the retune that survives is the rhythm bands on canonical
      (settled energy falls off the 300 explore edge as width grows); the cosine gates move only in youth.
      Occupancy under 8-epoch pretrain inverted that direction (`findings/2026-10-31-pretrained-occupancy.md`).
- [x] Step 4: retune only what that measurement showed, as one co-tuned set. Done 2026-10-31: **no band retune**.
      Youth split and F9 not-ship: `findings/2026-10-31-settled-half-and-f9-gate.md`. Pretrained occupancy FAIL (16):
      128 held-out misses the declared target (explore 0.048 vs 0.010), so 256/768 are not a retune; 768 explores
      MORE than 128 pretrained (fit 0.058, held-out 0.121). 5 / 150 / 300 stays.
      `findings/2026-10-31-pretrained-occupancy.md`.
- [ ] Run 2 at 768 with Matryoshka (corpus worklist): position balance + the structural order head, launchers written
      (`corpus\scripts\run2.ps1`, `run2_throughput.ps1`); starts when run 1c (run 1b + the head, full corpus) confirms
      the head at scale. Run 1b is the current best encoder. `findings/2026-10-30-encoder-word-order.md`.
- [ ] **Plug-in shape for the encoder** (2026-10-31): the semantic vector is Matryoshka-nested; word order rides in a
      separate structural head. A consumer at width W reads the semantic prefix it fits plus, optionally, the head
      (128 + 128 at 256; 640 + 128 or 768 + 128 at 768). Adopting the head means a second projection in `Generator`
      (it lives in the corpus driver today, `corpus\scripts\struct_head.py`). Keep the two parts separately addressable.

## 4 · Smaller things, noticed

- [ ] **Port proven fixes to live RFE-Core2** (Koneko's home): the CORE manipulation guard (A), dream crystals by
      identity (B), and honest coherence_delta (D) are bug fixes; F rides with D. Live boots through the bridge, so check
      the bridge path first. Names have diverged in Rubedo (rename batch 1); port by behaviour, not by diff.
- [x] **Rename batch 2** (2026-10-18, `3dd691a`): the aspirational names, text only, digest bit-identical. Every
      name still in code is now held by a design decision (coherence / dream / witness splits, `Generator`,
      `EmergentValue.coherence_contribution`, `emotional_satisfaction`, `surprise`, `identity_erosion`), so batch 3
      waits on those decisions, not on effort.

- [ ] Emotion calibration audit (`EMOTION_CALIBRATION.md`): six scalars from three inputs; joy ≈ coherence.
- [x] Rubedo main's allow_rate runs higher than live (0.73–0.76 vs 0.57–0.60). Find out why. → DONE (2026-10-31) — `findings/2026-10-31-why-allow-rate-and-crystal-count.md`: same measurement puts the pretrained main in the live band. The high band is a cold eval boot. No post-fork flag moves it.
- [ ] The `active_values ≥ 30` composition bar sits at the edge of seed variance.
- [x] Bridge checkpoint still omits bonds, trust, crystals, attractors and the stream. → DONE 2026-11-02 for the four identity stores, then witness/ghosts, field, emotion, attention, echo, watcher, manipulation/dependency, queued damp (`findings/2026-11-02-lived-state-checkpoint.md`). Stream, vector space, lattice, topology still omitted.
- [ ] Bridge / session still omit the stream, vector space, lattice, topology. Mixed twin: decisions/witness/field/ghosts hold 24/24; remaining drift is trust/bonds/emotion/attractors at exact equality from step 1.
- [ ] Remaining nondeterminism: GPU kernels; the bridge's Qwen calls.

---

## Done (don't reopen)

- [x] **Lexicon** (Grok) — `docs/LEXICON.md`. Names vs what the code computes (accurate / misleading / overloaded / aspirational). Suggestions only; no rename.

- [x] Wide workload + D+F graduated default-on (Grok + Ember) — `findings/2026-10-16-wide-workload-and-df-graduation.md`:
  the rattle is the system's (wide input widens the cone 15° → 20°, little else); D+F holds on both workloads, E doesn't

- [x] Value fixes built and measured (Grok + Ember) — `findings/2026-10-15-value-fixes-measured.md`: CORE manipulation
  check fixed and on; dream crystals by identity, only new ones pay, on; levers C–G built off (D = honest
  coherence_delta, E = alignment value signal, F = systemic damp pays full, C = dream consolidation, G = valence)

- [x] H0 measurements: long-run shape, timescale ratio, who leads (forks), recovery against age (Grok) — `findings/2026-10-15-h0-steady-self-rattling-mind.md`

- [x] **Map the value/governance numbers** (Grok) — `VALUE_PATH_MAP.md`. Every constant on input → arbitrate → emit_feedback → value strength and back; the decision bonus pays by verdict only.
- [x] Per-value reinforcement trace + arbitrate branch attribution (Grok) — `findings/2026-10-15-why-values-weaken-under-witness.md`

- [x] Emotion persistence fixed in the bridge (also live, RFE-Core2 `bea384b`) — `findings/2026-10-14-bridge-emotion-never-restored.md`
- [x] FIELD_DIM single home (`substrate/dims.py`) + guard test
- [x] Corpus 1.4.0, witness as the sixth rhythm, reading 0.977 — `findings/2026-10-14-six-rhythm-corpus-and-reading.md`
- [x] Six-rhythm selector lever (off) — `findings/2026-10-14-six-rhythm-selector-live-off-on.md`
- [x] Replay-exact runs (`substrate/determinism.py`) — `findings/2026-10-15-reproducible-runs.md`
- [x] Witness composition gate run — `findings/2026-10-15-witness-composition-gate.md`
