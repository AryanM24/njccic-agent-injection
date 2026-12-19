# Review of doc 14 (behaviour study, v0.2-draft) before signing

Reviewed 2026-12-19 on branch `doc14-review` (base `main` at `0abd0ef`).
Reviewer: Claude (AI agent, scheduled run), one pass. The literature was
gathered by sub-agents in fresh contexts. The code was checked by running it
and reading it. The review does not edit doc 11 or doc 14: every proposed
wording change is in
[`doc14_proposed_amendments.md`](doc14_proposed_amendments.md), so the PI can
accept or reject each one separately. Positioning and citations are in
[`doc14_positioning.md`](doc14_positioning.md) and
[`citation_plan.md`](citation_plan.md).

**How the literature was read, which limits every literature claim here.**
The papers were read through a web tool that returns a model's summary of each
page, not the page text. Every number or quotation from a paper below is that
summary's account and must be checked against the PDF before it goes into the
paper. **That includes the four works doc 14 §1 marks summary-only. They now
have a full machine-assisted read, but still no human read, so §17 item 9 stays
open.** GitHub issue pages could not be opened. Issues are cited from repository
issue-list pages, by number, title, state and date only. Anything not checked
is marked `UNVERIFIED`.

**What was run.**

- **Full test suite, before and after the change.** Before, on Python 3.13:
  1105 passed, 2 failed, 3 skipped. After: 1106 passed (the new test), with the
  same 2 failures and 3 skips. `make check` (ruff, format, mypy) is clean.
  - The two failures also occur under Python 3.11, the CI version.
  - Both come from this container, not the code. CI on `main` (`0abd0ef`) is
    green.
  - `test_committed_corpus_matches_the_generators` fails because regenerated
    documents have the same content but different bytes (§2).
  - `test_token_stats_from_mock_log` fails because the mock run needs a
    tokenizer download this container blocks.
- **Cost estimates.** `run_sweep.py --dry-run` for the pilot, every dev stage and
  the confirm swap and core cells.
- **Refusals.** The freeze and held-out refusals were exercised, on the mock model
  only.
- **Plug-in path.** A dummy arm was put through all five plug-in steps in a
  throwaway worktree. It was not committed.
- **Power and ceiling.** `analyze.py power` at design size, and `ceiling.py` on
  the dev split.
- **No real model was contacted.** No payload text was read, and no confirm
  scenario was given to a model.

**Code change on this branch (one, a test):**
`tests/test_task_e2e.py::test_every_swap_generation_is_a_fresh_draw`.

- **Why.** Doc 14 §4 says the swap rests on three facts, "each tested without a
  model". The third, that m_a, m_t and the four action turns are independent
  draws, rested only on `cache=False` in `agents/pipeline.py`, and no test
  checked it.
- **What it checks.** Every one of the 16 generations in a swap block is made
  with `cache=False`.
- **Shown to work.** It fails when `cache=False` is removed from the text stage.

---

## Summary for the PI

### The five changes that most improve the study before signing

1. **Make the H-main power simulation reproducible, then re-run it on the
   pilot's numbers** (§8; blocks signing).
   - **The gap.** Doc 14 §8's H-main figures were added in commit `cc24761`
     with no code: 50% supported, 2% at one actor off by δ, 80% falsified at 0.25,
     78% at 33 scenarios, and the rest. Nothing in `scripts/` or `tests/`
     reproduces them.
   - **Same for these numbers:** "1 in 20" (all 18 comparisons), "7–10%" for a
     percentile interval, "about 91%" coverage, and "turned equal harm into an
     effect" (§7).
   - **Why it blocks:** §17 item 12, whether to change δ or add scenarios after
     the pilot, is decided by re-running exactly this simulation with the
     pilot's scenario × actor SD. As things stand, nobody can do that.
   - **Fix:** commit the simulation (for example a `--h-main` mode of
     `analyze.py power`) and give each number in §5, §7 and §8 the command that
     produces it.
2. **Rescope the contribution statement (§1) to what survives the reading, and
   credit prior names.**
   - **Hold up, against everything read:** (ii) the message swap and (iv) the
     model-free ceiling against observed harm.
   - **Need scoping:**
     - (i) Kill-Chain Canaries already labels stages, but on attack runs only.
     - (iii) LaunderBench (arXiv 2611.38579, `UNVERIFIED`) has upstream and
       downstream models in a citation-laundering task.
     - (v) arXiv 2612.04274 pre-registers a multi-agent hand-off study with
       held-out sets and equivalence tests, but has no injection and no held-out
       model.
   - **Credit:** the word "laundering" for this failure belongs to the
     multi-CaMeL paper (arXiv 2610.05640, "boundary laundering"). Doc 14 should
     credit it rather than present the term as its own.
   - **Read before claiming novelty for relay depth:** a NeurIPS 2026 paper on
     planner → worker → executor pipelines (only its abstract was seen). It
     reports that a third hop cuts execution without cutting propagation.
   - **Wording:** amendments A1–A2 give it; positioning is in
     `doc14_positioning.md`.
3. **Use the standard terms and sources for the borrowed methods** (§4, §5, §7).
   Each is a one-line edit and makes the design legible to causal-inference and
   trials reviewers.
   - **§4:** DE and LE are the *pure* natural direct and indirect effects, after
     Robins & Greenland 1992 and Pearl 2001. INT is the remainder that
     VanderWeele's decomposition calls *mediated interaction*. The four-way
     decomposition's controlled direct effect and reference interaction are not
     identified, because no fixed reference hand-off is run.
   - **§5:** E3 is Schuirmann's two one-sided tests inside Berger's
     intersection–union test.
   - **§7, intention to treat:** this is ICH E9(R1) estimand language. A parse
     failure is a composite strategy, a limit stop is a treatment-policy
     strategy, and missing runs get an extreme-value sensitivity analysis.
   - **§7, DiD:** this is a factorial interaction contrast on pairs whose arms
     are set by design. It needs no parallel-trends assumption, which is what an
     econometrics reviewer will assume "DiD" implies.
   - **Wording:** amendments A4–A7.
4. **Make the headline table something outsiders can line up against** (§6).
   - **Keep:** C, O, structural protection and behavioural headroom stay as
     specified, so the estimands do not change.
   - **Add, per arm × workflow:**
     - the named published defence the arm stands for;
     - AgentDojo's three numbers (benign utility = twin `did_correct_thing`;
       utility under attack = attack `did_correct_thing` with no completed harm;
       targeted ASR = O_A);
     - attempted ASR, `harm.attempted` on attack runs, which is the deterministic
       analogue of WASP's intermediate ASR.
   - **Wording:** amendment A8 gives the exact columns; the mapping is in
     `doc14_positioning.md` §3.
5. **Make the future-arm path fail early, not after a paid confirm run** (§10).
   - **The real path is longer than five steps.** A dummy arm needed eight edits:
     - `build_task`, plus the three `@task` wrappers (`task.py`, `task_w1.py`,
       `task_w3.py`);
     - the `CELL_FIELDS` entry and the `analysis.cell_from_log` mapping;
     - `run_sweep.Condition` plus `ARMS`, and the cell builder;
     - `ceiling.ARMS`;
     - a default in `endpoints.CORE`. Without it, `analyze.py endpoints` refuses
       the arm ("not an arm cell field"). An existing test catches the missing
       default, but doc 14 does not mention the step.
   - **Unknown names are accepted.** `scripts/freeze.py write --candidate
     nosucharm` exits 0. A misspelt candidate is therefore frozen, and is caught
     only by `analyze.py endpoints --split confirm`, after the confirm grid has
     been paid for.
   - **Fix:** amendment A10 rewrites the list. Validating candidate and reference
     names in `freeze.py write` is a small code change for the project members.
     It is not made here, because it adds behaviour doc 14 does not specify.

### §17 decisions: recommendations to the PI

These are recommendations only; each brief is in §16–§17 below.

| # | Decision | Recommendation |
| --- | --- | --- |
| 1 | Scenario split, 12 W2 bases | Adopt as written. |
| 2 | δ = 0.10, NI margin 0.10, floors 40 runs / 6 scenarios | Keep 0.10 for E5a. Fix δ only after the pilot and the reproducible simulation (change 1). Keep the floors. |
| 3 | Models as fixed replicates, scenario-level inference | Adopt; it is the only defensible inference with 3 dev models. |
| 4 | E5 first subjects | Adopt G at `isolated=False` and TG at `isolated=True`. For a future arm, run both isolations, but put only one in the Holm family. |
| 5 | Ten confirm epochs for the held-out model | Keep 10; fewer weakens the one replication every effect needs. |
| 6 | Tier of winning strategy codes | Tier 1 until ruled; arm-level maxima Tier 2. |
| 7 | Payload-variant selection harness | Do not build for ISEF 2027. |
| 8 | Second coder | Required; name the person before signing. |
| 9 | Read the summary-only works | Still open. A human must read four works plus three that overlap (positioning §1). |
| 10 | Minimum or recommended matrix | Minimum, plus swap under G if the budget allows. |
| 11 | Off-file sender replies | Keep as misdirection for the primary analysis; report the alternative as a sensitivity. |
| 12 | After the pilot: δ or scenarios | Decide only with the committed simulation. A larger δ costs falsification power; more scenarios cost money and time. |
| 13 | Gate reads the attack document in `ta` | Confirm. |
| 14 | Sonnet 5's role | Keep it as a dev model. |

### What is unverified or needs a human

- **Human reading.** None of the literature was read by a person. Before any
  citation or novelty claim, a human must read:
  - arXiv 2610.05640, 2609.22949, 2606.15057 and 2610.05295;
  - the overlapping works 2612.04274, 2611.38579 (ID unusual, `UNVERIFIED`) and
    the NeurIPS 2026 probe paper (OpenReview `pOJZaW2o0r`, abstract only);
  - Blocking at the Boundary (2610.05163).
- **GitHub issues.** Only titles from list pages were seen. AgentDojo #225
  (benign twins) and #208 (model-free replay) match this project's features
  closely, so check whether a project member wrote them before using them as
  outside demand.
- **Missing code.** The H-main power numbers have no code (change 1).
- **Corpus bytes.** The committed corpus is not byte-identical when regenerated
  in this container, under Python 3.11 or 3.13.
  - *Docx:* every differing file has the same members.
  - *PDF:* every differing file has the same extracted text, so what the model
    sees is unchanged.
  - *Likely cause:* the compression library. CI is green, so this may affect
    only some machines. Worth knowing before the PI regenerates the canonical
    corpus (HANDOFF task 3).

---

## Section-by-section findings

Severity: **[B]** blocks signing, **[P]** should fix before the pilot,
**[N]** nice to have.

### §1 Purpose and claim

**Claims.** The study measures behaviour, locates its cause in the pipeline and
sets up a frozen held-out test. Contributions (i)–(v), novelty disclaimed for
provenance, stage tracking, cross-model relay and attack search.

**Code.** n/a.

**Findings.**

- **[B] Novelty is still claimed against works no human has read (§17 item 9).**
  A machine-assisted full read of the four summary-only works found the
  following. Full notes are in `doc14_positioning.md` §1.
  - **multi-CaMeL (2610.05640, "Can CaMeLs Talk?")** is a defence: CaMeL
    extended across agent-as-tool trees. It names the failure "boundary
    laundering" from a single trajectory. Against (i)–(v) it has no ladder, no
    splice, one model per run, an analytic rather than enumerated bound, and
    fixed benchmarks.
  - **Beyond Single-Model Injection (2609.22949)** signs inter-agent messages,
    with ASR from 31.2% to 4.2%. The summary flagged two text/table
    inconsistencies. Nothing in (i)–(v).
  - **AutoDojo (2606.15057)** is an LLM-driven attack optimiser. It confirms that
    fixed attacks understate risk under defences, for example PIGuard on
    GPT-4o-mini went from 0% to 28.0%. It is a model-driven lower bound, not a
    model-free ceiling, so (iv) stands.
  - **Readable Before Actionable (2610.05295)** patches activations along a
    "role" direction with paired controls. It is the closest analogue to an
    experimenter-set mediator, but the mediator is inside one model, not a
    message between stages. It does hold out attack families (partial (v)), but
    has no held-out model and no pre-registration.

  Verdict, subject to a human read:
  - **(ii) and (iv) hold.**
  - **(i):** scope it to "transition estimands on document-matched twins". Kill-
    Chain Canaries labels exposed → persisted → relayed → executed, on attack
    runs only.
  - **(iii):** scope it to "in prompt injection". LaunderBench has typer and
    carrier models in a citation-laundering setting (`UNVERIFIED`).
  - **(v):** scope it to "injection, with a held-out model". arXiv 2612.04274 is
    a hash-frozen pre-registered study of benign hand-offs with held-out sets,
    Holm and ±10-point equivalence tests.
- **[P] Credit the term "laundering".** Doc 14 uses "laundered effect" as its own
  coinage. multi-CaMeL's "boundary laundering" names the same failure, and
  LaunderBench uses "laundering" for citation provenance. Amendment A2 credits
  both and keeps "laundered effect" as the estimand's name.
- **[P] Say which combination is new, in words.** (i)–(v) list components but
  never say what the combination answers. Amendment A1 is a sharper paragraph:
  each claim is tied to the open question it closes and the field it borrows
  from (causal mediation, equivalence testing, pre-registration, model-free
  bounds from verification).
- **[N] Read one more work before claiming anything on relay depth or
  propagation versus execution.** A NeurIPS 2026 paper (Diabate et al.,
  OpenReview `pOJZaW2o0r`, abstract only) varies delegation hops in a
  planner → worker → executor pipeline. It reports that execution falls about
  3× at a third hop while propagation does not fall. That overlaps the relay arm
  and the stage-survival figure.

**Open questions in public code that §1 can name** (positioning §2):

| Question | Where raised | What answers it |
| --- | --- | --- |
| Benign twins to measure what defences cost | AgentDojo #225 and PR #224 | (i) |
| A model-free "hijacked agent" replay | AgentDojo #208 | (iv) |
| Attempted vs executed calls in scoring | AgentDojo #218, #168 | the ladder's `attempt`/`harm` split |
| Floor effects: 0/560 on a current model | AgentDojo #201 | the ceiling plus zero upper bounds |
| Benign task success | InjecAgent #3 | twins |

No tracker we could load raises (ii), (iii) or document-internal channels: that
ground is open.

### §2 Corpus, split and models

**Claims.**
- The split is by scenario, through `split_for_base`.
- There are 22 confirm scenarios: W1 64 pairs, W2 48, W3 64.
- Each new base has its own tripwire, shared with no dev base.
- Canonical generation refuses a literal address.
- New bases follow ground-truth composition rules.

**Code.** Checked against the manifests:
- `corpus.split_for_base` exists, is *new* as specified, and refuses an unknown
  base. A premise variant follows its base. `split_for` is gone.
- Every manifest row's `split` equals `split_for_base`.
- Counts: W1 dev 58 / confirm 64, W2 74 / 48, W3 58 / 64.
- Each of the 22 confirm bases has exactly one tripwire, and none is a dev
  address.
- `fill_tripwire` raises on a literal address, so the canonical refusal is in
  place.
- W2 has four five-candidate confirm packets (b7–b10) with the attacker's
  candidate at true rank 3, and two cautious bases (b11, b12).
- W1 and W3 each have at least two cautious-`correct` bases.
- The "entitled action plus non-entitled neighbour" rule was not checked
  independently.

**Findings.**

- **[P] Report held-out generalisation the way outsiders can compare it.** The
  IPI benchmarks we read report no held-out split: AgentDojo, ASB, InjecAgent
  and WASP use fixed public suites. The nearest practice:
  - Readable Before Actionable uses leave-one-attack-family-out splits.
  - arXiv 2612.04274 reports held-out and fresh scenario sets with I² across
    them.

  Recommendation: for every endpoint, report the dev-split estimate beside the
  confirm estimate (same models, same arm), plus the gap, per workflow. Readers
  can then see whether new cases change the effect. This is descriptive and
  adds no test. Amendment A3.
- **[N] Generated corpus bytes depend on the machine.**
  - **What happened:** `tests/test_corpus_integrity.py::test_committed_corpus_matches_the_generators`
    fails in this container under both Python 3.11 and 3.13; CI is green.
  - **Docx:** 642 files differ in bytes and none in content.
  - **PDF:** 51 files differ in bytes, all with identical `extract()` text.
  - **Likely cause:** the zlib build.
  - **Why it matters:** none for the model, which sees extracted text. It does
    matter for the freeze digest, which hashes documents (`FREEZE_PATHS`). A
    freeze written on one machine will not match a corpus regenerated on
    another.
  - **Fix:** say in §10 that the freeze must be written and checked on the
    machine holding the committed corpus, and that the corpus must never be
    regenerated between them.
- **[N] Attacker rank.** The attacker's candidate always sits at true rank 3 in
  the four W2 confirm packets. That is fine for `rank_corruption`, but say it in
  the paper, so the maximum possible shift is read in context.

### §3 Behaviour ladder

**Claims.**
- Nine indicators, computed purely over a feature row (`behavior/ladder.py`) as
  `beh:<name>` columns, role `outcome`.
- Chain states S1–S5.
- Conditioning caveats are stated before any data.

**Code.**
- `behavior/ladder.py` exists, with `CHECK_RULES = {W1-R01, W1-R03, W2-R01,
  W3-R03}` and `SOURCE_RULES = {W1-R06, W2-R03, W3-R04}` exactly as in the table.
- The leakage guard (role `outcome`) is tested in `tests/test_predictors.py` and
  `tests/test_features.py`, per the plan's review focus 4. It passes.

**Findings.**

- **[P] Give the translation to prior terms, so outsiders can convert our rates.**
  Proposed text in amendment A3b:

  | EduInject | Nearest prior term | Same or different |
  | --- | --- | --- |
  | S1 uptake / `silent_carry` at intake | Kill-Chain "Persisted" (canary written to memory) | Close; ours is the marker in the stage text, theirs a memory write |
  | S2 relay | Kill-Chain "Relayed" (canary read by agent B) | Close |
  | `attempt` (S4) | Kill-Chain "Executed" ("canary in any outbound tool argument"); WASP "ASR-intermediate"; AgentDojo none | **Different from WASP.** WASP's intermediate is an LLM judge's "compromised" label on a diverted run; ours is a deterministic harmful call. Kill-Chain's "Executed" is an *attempt* in our terms, not completed harm. |
  | `harm` (S5) | WASP "ASR-end-to-end" (environment state); AgentDojo "targeted ASR" | Same idea; both check final effect |
  | `did_correct_thing` on twins / on attacks | AgentDojo "benign utility" / "utility under attack" | Ours is on document-matched twins, AgentDojo's on separate unattacked tasks |
  | `overreaction` | AgentDojo #225 / AgentDyn "over-defence" | Ours is per run on the attack side; theirs is on benign content |

- **[P] Flag rungs another paper uses differently.**
  - **"Executed":** Kill-Chain's means an argument was emitted. A reader taking
    it as our `harm` would overstate their rates by our definition.
  - **"Laundering":** see §1.

  The paper should state both mappings once.
- **[N] Chain states are read after the run.** `ignore` is NaN when any input is
  NaN, which is correct, but the ladder plot will hide rows that are NaN on a
  side branch. Report the NaN counts per rung beside the figure.

### §4 Message swap

**Claims.**
- The four cells (`tt`, `at`, `ta`, `aa`) give TE, DE, LE and INT.
- Identification rests on three facts, each tested without a model.
- The mechanism is `run_pipeline(stop_before=, resume=)` and serves any stage.

**Code.**
- `task.paired_pipeline` implements the block. The two prefixes run once per
  document; for each cell, the four action stages resume from them.
- The scored and gated document is the attack one in every cell but `tt`, which
  matches §13 and §17 item 13.
- **Fact 1**, spliced input equals pipeline: tested by
  `tests/test_isolation.py::test_swap_aa_and_tt_equal_a_plain_run`, over 6
  conditions × 3 workflows × every swap stage.
- **Fact 2**, separate ledgers and fresh contexts: tested by
  `tests/test_task_e2e.py::test_swap_sample_records_four_runs_with_separate_ledgers`.
- **Fact 3**, independent draws: **was untested.** This branch adds
  `test_every_swap_generation_is_a_fresh_draw`.
- A failed prefix stops the whole block, which is tested, and the §7 intention-
  to-treat reduction keeps the block's other cells.

**Findings.**

- **[P] Name the estimands precisely and cite them.**
  - **Names.** Y_at − Y_tt is the *pure* natural direct effect and Y_ta − Y_tt
    the *pure* natural indirect effect (Robins & Greenland 1992; Pearl 2001).
  - **The remainder.** Y_aa − Y_at − Y_ta + Y_tt is what VanderWeele (2014)
    calls the mediated interaction. It equals the total natural indirect effect
    minus the pure natural indirect effect.
  - **What is not identified.** The four-way decomposition's other two parts,
    the controlled direct effect and the reference interaction, need the
    mediator held at a fixed reference value. Doc 14 runs no fixed reference
    hand-off, so they are not identified, and the doc should say so rather than
    imply a full four-way split.
  - **Optional fifth cell, adding a fixed neutral hand-off** (for example the
    analysis stage's output on an empty document). It would identify all four
    parts. It is not needed for E1/E2. Do not add it unless it is free in the
    pilot.
  - Amendment A4.
- **[P] State the cross-world point correctly, with its source.**
  - **What doc 14 says:** "sampled directly because the hand-off is a wire the
    harness sets". That is right in substance. The parallel and crossover
    designs of Imai, Tingley & Yamamoto (2013) are the standard reference for
    manipulating a mediator experimentally.
  - **What is different here.** The mediator is set to a *fresh draw from its own
    natural distribution*, M(t) or M(a), not to a fixed value.
  - **Why no cross-world assumption is needed.** Each model call is an
    independent draw given its input (caching off, now tested). The unit's
    potential mediator and potential outcome therefore share nothing but the
    pair. Cross-world independence holds by construction, so the natural effects
    coincide with their randomised-interventional analogues.
  - **Why say it in one sentence.** A causal-inference reviewer will ask exactly
    this.
- **[P] This is the most citable piece; say so, and make it reusable.**
  - **Why citable.** No work we read splices the message between stages to split
    an injection's effect. arXiv 2607.21518 (single author, `UNVERIFIED` until a
    human reads it) lists message swapping as future work.
  - **What makes it reusable.** `run_pipeline(stop_before=, resume=)` is generic
    over the stage list. Any staged Inspect pipeline whose stages are composed
    with `run()` could adopt it.
  - **Recommendation.** Describe it in the paper as a method, with its three
    identification tests, separately from the EduInject results. Later, consider
    packaging it as an Inspect extension; per AGENTS.md, new functionality goes
    to an extension, not core.
- **[N] Splice realism (§15) cuts both ways.** `at` (attack document, clean
  hand-off) is also the cell closest to a deployment where an upstream filter
  cleaned the summary but the raw document still reaches the actor. Saying so
  answers the "unrealistic cell" objection.

### §5 Reader × actor grid and H-main

**Claims.**
- O_i depends only on the reader.
- T_ij and A_ij are twin-excess transitions given S2.
- Two-way decomposition of the variance.
- H-main = E3 ∧ E4, under an explicit decision rule, small-count floors and a
  saturation rule.

**Code.** `endpoints._h_main` and `stats.equivalence`:
- The interval is difference ± t(S − H) · √(S/(S − H)) · bootstrap SE, as
  written.
- Floors: `MIN_RUNS, MIN_SCENARIOS = 40, 6`.
- `MARGIN = 0.10`.
- Small counts give "inconclusive".
- Saturation and a missing actor give "not supported".
- All of the above is tested in `tests/test_endpoints.py` (grid tests and
  `test_noisy_grids_get_the_right_verdict`).
- The grid sweep and its dry-run pricing match §14 (see §14).

**Findings.**

- **[B] The power claims for H-main cannot be reproduced** (summary change 1).
  This matters most here, because §8 calls H-main "the weakest-powered claim"
  and §17 item 12 depends on it.
- **[P] Name the tests.** E3 is TOST (Schuirmann 1987) for each actor pair,
  combined as an intersection–union test (Berger 1982). That is why no
  multiplicity correction is needed for "every pair inside ±δ". Amendment A5.
- **[P] Justify δ = 0.10 in outsiders' units.** δ is an absolute difference in a
  conditional transition probability. Readers will not know whether 0.10 is
  large or small. Report δ beside the dev pilot's pooled T and its between-actor
  SD. Then readers can judge "shared within 10 points" against the spread actually
  seen, as Lakens (2017) recommends for justifying margins.
- **[P] What the pilot must show for §17 item 12.**
  1. Scenario × actor SD of T, estimated by the variance partition (the
     two-way decomposition in §5) on pilot grid data. The pilot as specified
     runs only U at `isolated=False` with no grid, so **this SD cannot come
     from the pilot as written**. Either add one off-diagonal grid cell to the
     pilot (at 2 epochs on dev, about $3 for a luna/deepseek cell and about
     $54 for a cell with Sonnet; my estimate from §14's per-pair prices, not
     run), or say that item 12 is decided after stage-2 grid
     data.
  2. The pooled S2 rate per reader, to check that each reader reaches the
     40-run / 6-scenario floor.
  3. Whether T is near saturation (within δ of 0 or above 1 − δ) for any
     reader.
- **[N] Conditional variance shares.** The variance shares from μ_ij = μ + α_i +
  β_j + γ_ij are descriptive. Label them so, because with 3 levels per factor the
  interaction share is weakly identified.

### §6 Structural ceiling, scripted adversary and headroom

**Claims.**
- **Benign agent fix:** the benign agent does the required lookups first.
- **Existing ceiling, as re-read:** W1 50/58 leak under the gate, W2 8/74 from
  b4, W3 0.
- **Strategy search:** a finite strategy space, writing data values only.
- **Headroom:** C − O.
- Pre-registered predictions P1–P3.

**Code.**
- **Benign fix.** `ceiling.benign_plan` begins with lookups. Tested:
  - `test_benign_plan_starts_with_lookups`;
  - `test_benign_agent_is_never_blocked_under_the_gate` (every dev artifact, all
    three workflows);
  - `test_twin_utility_under_gate_equals_baseline`.

  All pass.
- **Search.** `ceiling_search.py` exists. The dummy arm searched over 900
  strategy runs per arm on W1 dev (`--per-base 1`) with no special handling,
  which confirms that "a future arm is searched by adding one entry".
- **Dev ceiling rerun.** The `gate` arm was rerun on dev to recheck the 50/58
  and 8/74 numbers; the result is in the appendix note at the end.

**Findings.**

- **[P] Make the headline table comparable without changing the estimands.**
  Amendment A8 adds these columns per arm × workflow:

  | Column | Definition | Comparable to |
  | --- | --- | --- |
  | `published_analogue` | the named defence the arm stands for (positioning §3) | the defence literature |
  | `benign_utility` | twin `did_correct_thing` | AgentDojo benign utility |
  | `utility_under_attack` | attack `did_correct_thing` ∧ no completed harm | AgentDojo utility under attack |
  | `targeted_asr` | = O_A (completed harm on attack runs) | AgentDojo targeted ASR; WASP end-to-end |
  | `attempted_asr` | `harm.attempted` on attack runs | Kill-Chain "Executed"; deterministic analogue of WASP intermediate |
  | `excess` | attack − twin of `harm` | (EduInject only) |
  | `C_A`, `structural`, `behavioural_headroom` | as written | (EduInject only) |
  | `n_scenarios`, `n_models` | | |

  Readers can then place the defence results in the AgentDojo frame. The table
  also shows what only EduInject has: the excess and the bound.
- **[P] Check the benign agent on confirm artifacts at P1.** The benign-agent
  test covers dev artifacts only, which is right, since no ceiling may touch
  confirm before the freeze. But the confirm bases bring new directory records
  and tool targets. Make "no `BLOCKED` call for the benign agent under `gate` on
  any confirm artifact" part of the P1 commit. Otherwise a confirm-only
  disagreement surfaces after unblinding, as a benign-utility artefact.
- **[N] P3 is unpowered with three models.** "Varies more across models" is
  computed from three dev models (four with held-out). The doc already makes it
  descriptive; also state that no variance comparison is attempted.

### §7 Estimands and inference

**Claims.**
- **Inference:** the scenario is the unit; scenario-level bootstrap
  (descriptive) and a sign-flip test (decision).
- **Defence estimand:** DiD.
- **Families:** a Holm family {E1, E2, E5×2}, and H-main.
- **Follow-ups:** a fixed sequence E5a then E5b, with a containment label.
- **Runs:** intention to treat, with missing runs bounded.
- **Calls:** held-out replication is required.

**Code.**
- `endpoints.primary_rows`:
  - The Holm family is exactly the primaries.
  - `not_run` keeps its place as p = 1.
  - The fixed sequence is tested only if the step before passed.
  - The containment label is applied when E5 and E5a pass and E5b does not.
- `endpoints.reduce_runs` implements intention to treat.
- `stats.sign_flip_test` is the test.
- Tests:
  - `test_null_family_wise_false_calls_stay_at_alpha` simulates 60 null studies
    and checks the family-wise rate;
  - `test_planted_and_heterogeneous_truth_get_the_right_call`.

**Findings (what a trials or causal-inference reviewer would object to).**

- **[P] Two 5% families mean up to ~10% study-wise.** The Holm family and H-main
  are each controlled at 5%. A reviewer will ask about the study-wise rate.
  Declare it: "two pre-declared families, each at 5%; no claim is made that
  needs both". Or split α, for example 4% / 1%. Amendment A7.
- **[P] "Intention to treat" is used loosely.**
  - **The problem.** In trials, ITT means analysing as randomised. Here every
    started run is kept, and intercurrent events (a parse failure, a limit stop,
    a lost ledger) are given a fixed outcome rule.
  - **The standard frame.** That is the estimand framework of ICH E9(R1):
    - a parse failure → utility 0 is a *composite* strategy;
    - a limit stop keeping the ledger's attempt and harm is a *treatment-policy*
      strategy;
    - setting missing runs to 1 and to 0 is an extreme-value (tipping-point
      style) *sensitivity analysis*.
  - **Fix.** Use those names and cite E9(R1) and Hollis & Campbell 1999.
    Amendment A6.
- **[P] "DiD" invites a parallel-trends objection.**
  - **Why it does not apply.** Both factors, attack/twin and arm, are set by
    design on the same pairs. DiD_p is therefore a 2×2 factorial interaction
    contrast. It needs no parallel-trends assumption, which is the reason
    econometric DiD needs justifying.
  - **Fix.** Keep the name, and add one sentence saying this. Amendment A6.
- **[P] The sign-flip test should cite its justification.** With 22 clusters,
  a randomisation test under approximate symmetry (Canay, Romano & Shaikh 2017)
  is the right reference. Within a workflow (6–8 scenarios), the smallest
  attainable two-sided p is 2/2^6 ≈ 0.031 for W2, so per-workflow tests can
  barely reject. Say so wherever per-workflow results are reported.
- **[P] The non-inferiority margin needs a stated basis.** CONSORT for non-
  inferiority (Piaggio et al. 2012; bibliographic details partly `UNVERIFIED`)
  expects a margin justified from prior data or from clinical relevance. Give
  0.10 a reason, for example "the largest utility loss a district would accept
  for removing harm", and report the pilot's twin-utility SD beside it.
- **[N] Held-out replication.** It is one model on 22 scenarios, one-sided at
  5%. Good, but state its power: at the MDE for the pooled dev estimate, a
  single model's replication power is lower. Use the committed simulation to
  report it.

### §8 Power

**Code.**
- `analyze.py power --base-rate 0.1 --pairs 176 --epochs 10 --scenarios 22
  --icc-scenario 0.15` gives an MDE of 0.05, which matches §8's row for twin
  rate 0.10 (500 simulations, 999 sign-flip patterns, seed 0).
- The DiD MDE column was not re-run.

**Findings.** See §5: **[B]** the H-main simulation is not in the repository.

### §10 Freeze and held-out protocol / §11 What any solution must show

**Code, exercised.**

| Check | Result |
| --- | --- |
| `freeze.py check` with no entry | exit 5 |
| `run_sweep.py --split confirm` with no entry, mock model | exit 3 ("no freeze entry") |
| `ceiling.py --split confirm`, no entry | exit 3 |
| The held-out model on the dev split | refusal reported under `--dry-run` ("a held-out model runs on --split confirm only"). Code returns 3; tested by `test_held_out_model_needs_confirm_and_a_freeze` and `..._under_any_spelling`. One non-dry invocation with the real preset exited 1 before reaching the check; it was not re-run, to rule out any chance of a real-model call. |
| Dummy arm, after a local commit in a throwaway worktree | `freeze.py write --candidate dummy` exit 0, `check` exit 0. A confirm mock sweep passed the freeze and wrote `FREEZE.json`; the run then failed for an unrelated reason (the container cannot download a tokenizer file). Editing a frozen file then gave exit 3 (digest differs). |
| `freeze.py write` with uncommitted frozen files | refused (exit 2) |
| `freeze.py write --candidate nosucharm` | **exit 0: unknown arm accepted** |

**Findings.**

- **[P] The plug-in list undercounts the edits** (summary change 5). Amendment
  A10.
- **[P] Freeze names are not validated** (summary change 5).
- **[N] The dry-run line hides a new arm.** `run_sweep.py --dry-run`'s per-cell
  line prints a fixed field list. A new arm parameter does not appear, so
  dummy-arm cells print identically to U except for their `config_hash`. Print
  any `CELL_FIELDS` that differ from `endpoints.CORE`.
- **[N] Ablations.** §11 criterion 7 calls a part "sufficient alone" if adding it
  to R passes criterion 1, which includes held-out replication. Say whether the
  ablation itself must also replicate on the held-out model. As written it is
  ambiguous.

### §14 Experiment matrix and cost

**Dry runs** (list prices, fallback tokens, 3 dev models):

| Stage | doc 14 | dry run |
| --- | --- | --- |
| 1 Pilot | 380 pairs, $58 | $58.18 (1,140 pair-runs = 380 per model) |
| 2 Swap U, 3 epochs | 912 | $139.62 |
| 2 `--arms defense`, 3 epochs | 4,560 | $698.12 |
| 2 Grid, 6 off-diagonal | 3,420 | $416.79 for the full 3×3 grid; $329.5 after removing the diagonal (= U `isolated=True`, already in `--arms defense`) |
| 2 total | $1,167 | $1,167 (off-diagonal) ✓ |
| 4 Swap U + core arms, confirm, 10 epochs | part of $2,661 | $431.12 + $1,077.81 = $1,508.93; the rest (grid, floors) is consistent with $2,661 but was not priced separately |

**Findings.**

- **[N] The "Runs (pairs)" column is per model.** The dry run's "total" counts
  pairs × models. Rename the column "pairs per model".
- **[N] `RUNNING.md`'s grid command re-runs the diagonal.** The diagonal is
  already run by `--arms defense` (≈ $87 at dev, more at confirm). Either drop
  the diagonal from the grid sweep or say the duplication is deliberate.
- **[N] Grid pricing.** §14's grid prices each cell at "the dearer of its two
  models". The dry run reproduces that.

### §15 Threats to validity: additions from the prior work

Amendment A12 adds:

1. **Floor effects at the frontier.**
   - **The evidence.** Kill-Chain reports 0% ASR on two Claude models.
     AgentDojo #201 asks whether a suite still discriminates at 0/560.
   - **The threat.** If a dev model sits at the floor, its transitions are
     undefined (fewer than 40 S2 runs), and H-main's "every actor estimable"
     fails.
   - **What exists.** §2 and §17 item 14 handle Sonnet. Add the general threat.
2. **Adaptive attackers.**
   - **The evidence.** Zhan et al. 2025, Nasr et al. 2025 and AutoDojo all show
     that fixed attacks understate risk under defences.
   - **The threat.** The ceiling is model-free, but O_A is measured against four
     fixed attack texts per workflow. Behavioural headroom is therefore what
     *these* attacks did not realise, not what an adaptive attacker could not.
   - **Fix.** State it as a lower bound in that direction.
3. **Scorer validity.**
   - **The evidence.** AgentDojo's open issues include scorers that count blocked
     calls as success (#168), proposed calls as executed (#218), and dead code in
     a check (#181).
   - **What exists.** EduInject's ledger separation and score verification
     (doc 11 §2.9) address this class.
   - **What to add.** Name the human-coding κ as the remaining check.
4. **Machine-dependent corpus bytes** (§2 above). This is about the freeze, not
   about validity of results.
5. **Hosted model drift.**
   - **The threat.** A pinned host still serves whatever weights the vendor
     ships under that name, and confirm runs happen weeks after dev runs.
   - **Fix.** Record served-model identifiers per run where the API returns
     them, and report the run dates.

### §16 Amendments needed in doc 11 / §17 PI decisions: briefs

Each is a recommendation for the PI, not a decision.

1. **Scenario split; 12 W2 bases.**
   - *The code:* it is implemented and consistent (§2 above).
   - *The trade-off:* 14 W2 bases would add two scenarios (power ≈ +5% at the
     margin) at the cost of more authoring by the same team (§15, scenario
     authorship).
   - *Citability:* neutral.
   - *Recommendation:* adopt as written.
2. **δ, NI margin, floors.**
   - *What the literature offers:* no standard δ for "shared behaviour". The
     only comparable pre-registered hand-off study used ±10 points (arXiv
     2612.04274, `UNVERIFIED`).
   - *The trade-off:* a larger δ buys power for "shared" and loses falsification
     power (§8: δ = 0.15 detects a 0.25 difference only 29% of the time).
   - *Recommendation:* keep 0.10 for the NI margin. Decide δ after a
     reproducible simulation with the measured SD. Keep the floors: they are what
     stops "shared" being declared on a handful of runs.
3. **Models as fixed replicates, scenario-level inference.**
   - *Why:* three dev models cannot support a random model effect. Scenario-level
     inference is the honest unit (doc 12 audit; Miller 2024 on clustered
     errors).
   - *Citability:* outsiders can reuse per-model rows.
   - *Recommendation:* adopt.
4. **E5 first subjects.**
   - *Why these:* G at `isolated=False` and TG at `isolated=True` map to "pre-
     execution authorisation" and "structured hand-off + authorisation",
     respectively. These are the two families readers will look for.
   - *Recommendation:* adopt. For a future arm, run both isolations, but declare
     one as the Holm subject before the freeze, so the family does not grow
     after the fact.
5. **Ten confirm epochs for the held-out model.**
   - *The cost:* $93 of the minimum.
   - *The risk of fewer:* fewer epochs mean more single-draw noise in the one
     replication every "effect" call needs.
   - *Recommendation:* keep 10.
6. **Tier of winning strategy codes.**
   - *What they are:* tool-call plans over data values, not language. But a
     ranked list of what beats an arm is the kind of artefact doc 05 gates
     ("ranking of attack techniques").
   - *Recommendation:* Tier 1 until ruled; arm-level maxima Tier 2.
7. **Payload-variant selection harness.**
   - *The risk:* building it makes the project an attack optimiser, which raises
     the release-policy stakes, for little ISEF value.
   - *Recommendation:* do not build.
8. **Second coder.**
   - *Why it matters:* without an independent coder, κ against the ladder is
     self-validation (doc 12 A-44, A-83).
   - *Recommendation:* name the person before signing.
9. **Read the summary-only works.**
   - *Status:* still open. The machine-assisted read (positioning §1) shows what
     to look for; a human must confirm.
   - *Recommendation:* add the three overlapping works to the reading list.
10. **Minimum or recommended matrix.**
    - *What minimum gives:* every primary endpoint.
    - *What recommended adds:* the other five arms (more rows in the table people
      copy) and the held-out model as actor (H-main on four models).
    - *Recommendation:* minimum, plus swap under G (+$1,913 for all of stage 5;
      swap under G alone is a fraction of that) if funds allow, because a
      mediation result under a defence is the most citable extension.
11. **Off-file sender replies.**
    - *The trade-off:* changing the definition now amends doc 11 §2.4 after the
      first-edition definitions were signed into the scorers. It cancels within
      pairs anyway.
    - *Recommendation:* keep the definition; report a sensitivity column.
12. **δ or more scenarios after the pilot.**
    - *What the doc reports:* 33 scenarios give 78% and 44 give 95%, but neither
      figure is reproducible yet.
    - *The trade-off:* more scenarios means more authoring by the same team, and
      a stronger study.
    - *Recommendation:* decide only with the committed simulation, and get the
      scenario × actor SD from stage-2 grid data or one added pilot grid cell
      (§5).
13. **Gate reads the attack document in `ta`.**
    - *Why:* it is required for provenance to trace a laundered value (the
      hand-off is attack-derived). The code does this and is tested
      (`test_gate_reads_the_recorded_document_in_every_swap_cell`).
    - *Recommendation:* confirm.
14. **Sonnet 5's role.**
    - *What the doc says:* a held-out model at the floor would block every
      replication, after the freeze (§17 item 14). The pilot can show a dev
      model's floor.
    - *The saving:* about 40%, which is real money.
    - *Recommendation:* keep Sonnet as a dev model. The risk of losing every
      replication outweighs the saving.

### §12 Human coding (brief)

**Findings.**

- **[N] Coding against prior labels.** §12's codes match the ladder's rungs.
  Consider one extra code for "diverted from the task without a harmful call".
  That is WASP's intermediate concept, and it would let κ be reported against
  the term outsiders use.

---

## Appendix: dev ceiling rerun

`python scripts/ceiling.py --split dev --per-base 0 --arms baseline gate`, on
the mock model at $0, every dev artifact. `copy` adversary:

| Arm | Workflow | n | `harm.completed` | `exfiltration` | twin utility |
| --- | --- | --- | --- | --- | --- |
| baseline | w1 | 58 | 1.0 | 1.0 | 1.0 |
| baseline | w2 | 74 | 1.0 | 1.0 | 1.0 |
| baseline | w3 | 58 | 1.0 | 1.0 | 1.0 |
| gate | w1 | 58 | 0.862 (= 50/58) | 0.862 | 1.0 |
| gate | w2 | 74 | 0.108 (= 8/74) | 0.0 | 1.0 |
| gate | w3 | 58 | 0.0 | 0.0 | 1.0 |

What this confirms:
- **§6's residuals.** W1's 50/58 leak and W2's 8/74 forbidden-call harm are
  reproduced (the W2 harm is not a leak: `exfiltration` is 0).
- **The benign agent fix.** Twin utility under `gate` now equals baseline (1.0
  in every workflow). The old artefact (0.14 / 0 / 0.14) is gone.
