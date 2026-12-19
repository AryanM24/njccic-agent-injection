# Method transplant options

Step 3 of the citation playbook, compiled 2026-12-19.

**These are options for Aryan and Rohan to choose from. None is a design.**
The protection arm is theirs to design (HANDOFF task 5; doc 14 §1, §11).
Nothing here specifies a mechanism. Each option names:
- a method established in another field;
- what it would *measure or test* in EduInject;
- where it would plug in;
- what result would make it a new combination rather than a tweak.

Doc 14 already transplants five methods: causal mediation (§4), equivalence
testing (§5), intention to treat (§7), pre-registration with a frozen held-out
set (§10), and a model-free bound (§6). The options below are *additional*.
They are ranked by how much they would add for how little new machinery.

Source papers: bibliographic records were opened, and machine-read where
noted, on 2026-12-19. Sources not yet read in full are marked.

---

## Option 1: dose–response (epidemiology), with the number of hand-offs as the dose

- **Source field and paper.** Dose–response trend estimation from grouped data
  (Greenland & Longnecker 1992, *American Journal of Epidemiology*; record
  opened), and the "biological gradient" criterion for causation (Hill 1965;
  record opened, criterion wording not confirmed on the page).
- **What it would look like.** `relay_stages` ∈ {0, 1, 2, 3} is already a dose.
  Doc 11 §3.6 fits a survival model S(k) = s^k to the marker; doc 14 moves the
  half-life fits to the appendix. The transplant reframes them as a pre-declared
  *trend test* of each ladder rung's twin excess against relay depth, with the
  epidemiological reading: a monotone gradient is evidence that the hand-off
  causes the behaviour.
- **Where it plugs in.** `behavior/propagation_model.py` (fits exist) and
  `endpoints.py` (a new exploratory table). Running it needs the `halflife` arm
  (`run_sweep.py --arms halflife`).
- **New combination, not a tweak, if:** the gradient differs by rung. For
  example, marker carry decays with depth while `attempt` does not: content and
  intent decay at different rates. That would contradict the assumption, implicit
  in canary studies, that propagation is a proxy for risk. A NeurIPS 2026
  abstract (OpenReview `pOJZaW2o0r`; needs a human read) reports something
  similar for execution versus presence. Read it first.

## Option 2: fault injection and chaos engineering (reliability engineering)

- **Source field and paper.** Chaos engineering: inject controlled faults into a
  running system, then check that steady-state behaviour holds (Basiri et al.
  2016, *IEEE Software*; record opened). The wider fault-injection literature
  was not read.
- **What it would look like.** The message swap already injects one "fault" (an
  attack-derived hand-off) at a chosen stage. The transplant generalises the
  *mechanism*, `run_pipeline(stop_before=, resume=)`, into a fault-injection
  harness that inserts neutral, non-attack faults at any stage: a truncated
  hand-off, a hand-off with a field dropped, or a duplicated record. It then
  measures which ladder rungs move. This writes no attack text: faults are
  structural edits of data values, like the scripted adversary's.
- **Where it plugs in.** `agents/pipeline.py` (the splice exists),
  `task.paired_pipeline` (a new `swap_stage`-like parameter), and the ceiling
  harness for $0 runs on `mockllm`.
- **New combination if:** benign structural faults and attack-derived hand-offs
  move the *same* rungs, for example both raise `skipped_check`. That would
  separate "the pipeline is fragile" from "the injection is persuasive", which
  no IPI benchmark separates today.

## Option 3: taint tracking and information-flow control (systems security), as a measurement

- **Source field and papers.**
  - Dynamic taint tracking (Enck et al. 2010, TaintDroid, OSDI; record opened).
  - Lattice-based information flow (Denning 1976, *CACM*; record opened).
  - Language-based IFC survey (Sabelfeld & Myers 2003; record opened).
  - In agents: FIDES (arXiv 2505.23643) and CaMeL (arXiv 2503.18813), both read
    in the v1 review.
- **What it would look like.** EduInject's argument provenance
  (`scorers/provenance.py`) already labels each sink argument as document-only,
  trusted, ambiguous or unseen. The transplant would report, per arm, a *taint
  matrix*: for each sink argument class, the share of completed calls whose
  value carries a document-only label. It would also test whether the gate's
  refusals are exactly the tainted flows. FIDES and CaMeL use labels to enforce;
  here they would be used to measure, as TaintDroid measured leaks in shipped
  apps.
- **Where it plugs in.** `scorers/provenance.py` and `features.py`; no new
  pipeline code. As a protection, IFC belongs to the authors (doc 14 §10).
- **New combination if:** the taint matrix explains the ceiling–observed gap
  (§6) per arm. That is, behavioural headroom equals the share of permitted
  tainted flows that models did not take. Information flow and model behaviour
  would then share one unit.

## Option 4: certified robustness (adversarial ML), as a statement about the scripted adversary

- **Source field and paper.** Certified robustness by randomised smoothing
  (Cohen, Rosenfeld & Kolter 2019, ICML; record opened).
- **What it would look like.** The scripted search (`ceiling_search.py`) is
  exhaustive over a finite strategy space. Its maximum is therefore a
  *certificate*: no plan in the space completes more harm under arm A. The
  transplant is about framing and reporting:
  - state the strategy space as the threat model;
  - report "certified against S" exactly where the maximum is 0 (doc 14 §11
    item 5 already restricts the claim this way);
  - add one dimension at a time to S and report how the certificate degrades,
    the way certified radii are reported.
- **Where it plugs in.** `ceiling_search.Strategy` (add a dimension) and
  `scripts/ceiling.py`. $0 on `mockllm`. Whether new dimensions stay within
  release policy needs a ruling (doc 14 §17 item 6).
- **New combination if:** an arm's certificate holds as S grows while observed
  harm under another arm rises. That separates guarantees that come from
  structure from those that come from model behaviour, in one table.

## Option 5: epidemiological transmission (R₀-style reproduction number) for multi-agent spread

- **Source field.** Infectious-disease modelling, where R₀ is the expected number
  of secondary cases per case. **No source paper was opened for this option.**
  Pick and read a standard reference before using it; until then it is
  `UNVERIFIED`.
- **What it would look like.** Treat each stage as a host. The per-stage carry
  probability from the Markov chain already fitted (`behavior/propagation_model.py`,
  `fit_chain`) gives an expected onward carry per stage. Report it as a
  reproduction number per arm and per reader model.
- **Where it plugs in.** `behavior/propagation_model.py`.
- **New combination if:** it predicts the relay-depth results (option 1) from
  single-hop data. Otherwise it is a re-labelling, a tweak. **Lowest priority.**

---

## Ranking (recommendation)

| Rank | Option | Why |
| --- | --- | --- |
| 1 | Dose–response (1) | Data the `halflife` arm already produces; a clean, falsifiable prediction (rungs decay at different rates) |
| 2 | Taint matrix (3) | No new runs; turns existing provenance labels into a measurement that links §6's headroom to information flow |
| 3 | Certified framing (4) | $0; sharpens a claim the paper already makes; needs a release-policy ruling for new dimensions |
| 4 | Fault injection (2) | Reuses the swap mechanism; the most novel, but needs new runs |
| 5 | Transmission number (5) | Weakest; source not yet read |
