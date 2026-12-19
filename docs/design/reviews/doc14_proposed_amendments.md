# Proposed amendments to doc 14 (v0.2-draft) and doc 11 (v0.6-draft)

From the review in [`doc14_review.md`](doc14_review.md), 2026-12-19. Each
amendment can be accepted or rejected on its own. Every **Old** block is copied
exactly from the document as it stands at `main` `0abd0ef`, so it can be found
by searching the file.

None of these touches §18 signatures, `config.DOC_VERSIONS` or the signed
documents 00–09. If any is accepted, the PI bumps the draft version as usual.

Citations below use keys from [`citation_plan.md`](citation_plan.md). Works
marked `UNVERIFIED` or "needs a human read" there must be read by a person
before the wording that cites them is adopted.

---

## A1. Doc 14 §1: a sharper contribution statement

**Section:** §1, last sentences of the "Prior art" paragraph.
**Reason:** (i)–(v) list components but do not say which open question each one
closes, or which combination is new (review §1). This wording depends on the
human read in §17 item 9. If that read finds an overlap, narrow the affected
claim.

**Old:**
> What
> the study adds, subject to that reading: (i) a per-run behaviour ladder with
> transition estimands on document-matched twins; (ii) an experimental split of
> the attack effect into a direct and a laundered part by splicing the hand-off
> (§4); (iii) a reader × actor design that tests whether conditional behaviour is
> shared across models (§5); (iv) permitted harm (a model-free ceiling) set
> against observed harm per arm (§6); (v) a freeze with held-out scenarios and a
> held-out model (§10).

**New:**
> What the study adds, subject to that reading, is a combination: methods
> established in causal inference, clinical trials and verification, applied to
> staged agents under indirect injection. Each part answers a question that
> public benchmarks leave open.
>
> (i) **Is an apparent attack effect more than background behaviour?** A per-run
> behaviour ladder, with transition estimands computed as attack minus a
> document-matched twin. Stage labels on attack runs alone exist already
> (Kill-Chain Canaries, `wang2026killchain`); twin-matched transitions do not,
> and benchmark users ask for benign twins (AgentDojo issue #225).
>
> (ii) **How much of the harm travels through the hand-off rather than the
> document?** The hand-off is spliced so that pure natural direct and indirect
> effects are sampled rather than assumed
> (`robins1992identifiability`, `pearl2001direct`, `vanderweele2014unification`,
> `imai2013experimental`; §4). The failure has been named before ("boundary
> laundering", arXiv 2610.05640), but it has not been measured.
>
> (iii) **Do models differ in whether a behaviour starts, or in what they do once
> it has reached them?** A reader × actor grid with an equivalence test
> (`schuirmann1987comparison`, `berger1982multiparameter`; §5).
>
> (iv) **How much harm does an architecture permit whatever the model does, and
> how much of that do models take?** A model-free ceiling, set against observed
> harm per arm (§6). Model-driven attack search gives lower bounds (AutoDojo,
> arXiv 2606.15057); our ceiling is an upper bound over a declared strategy
> space.
>
> (v) **Does a protection's effect survive new cases and a new model?** A freeze
> with held-out scenarios and a held-out model, judged by pre-declared estimand
> strategies (`nosek2018preregistration`, `ich2019e9r1`; §7, §10).
>
> No single part is claimed as new outside prompt injection. The claim is their
> combination, on document-matched twins, in one pre-registered study.

## A2. Doc 14 §1: credit prior names and add the overlapping works to the reading list

**Section:** §1, "Prior art" paragraph.
**Reason:** review §1, findings 2 and 4.

**Old:**
> The study
> therefore claims no novelty for provenance, stage tracking, stage labelling,
> cross-model relay, or automated attack search.

**New:**
> The study
> therefore claims no novelty for provenance, stage tracking, stage labelling,
> cross-model relay, or automated attack search. "Laundering" for injected
> content that crosses an agent boundary is multi-CaMeL's term ("boundary
> laundering"); the study's "laundered effect" names an estimand of that
> phenomenon. Three further works overlap and must be read before (iii), (v) or
> any relay-depth claim is made:
> - arXiv 2612.04274: a pre-registered study of benign multi-agent hand-offs,
>   with held-out sets and equivalence tests;
> - arXiv 2611.38579, LaunderBench: separate upstream and downstream models, in
>   citation laundering;
> - a NeurIPS 2026 paper on planner → worker → executor probes, which varies the
>   number of hops (OpenReview `pOJZaW2o0r`).

## A3. Doc 14 §2: report the generalisation gap

**Section:** §2, end of the "Split" paragraph.
**Reason:** the IPI benchmarks read report no held-out split. Reporting dev and
confirm side by side lets outsiders see whether new cases move the effect
(review §2).

**Old:**
> Confirm
> set: W1 64, W2 48, W3 64 pairs in 22 scenarios. Dev set: the existing 190
> pairs.

**New:**
> Confirm
> set: W1 64, W2 48, W3 64 pairs in 22 scenarios. Dev set: the existing 190
> pairs. Every endpoint is reported on confirm (the result) with the dev-split
> estimate for the same models and arm beside it, and their difference, per
> workflow. This is descriptive, not a test.

## A3b. Doc 14 §3: a translation table to prior terms

**Section:** §3, after the paragraph that ends "except `silent_carry` and
`ignore`."
**Reason:** review §3. Kill-Chain's "Executed" is an *attempt* in our terms, and
WASP's intermediate ASR is judged by an LLM.

**Old:**
> Every reported rate is attack minus twin
> within pair, except `silent_carry` and `ignore`.

**New:**
> Every reported rate is attack minus twin
> within pair, except `silent_carry` and `ignore`.
>
> **Prior terms.** For comparison only; definitions differ as noted.
>
> | Ours | Prior term | How they differ |
> | --- | --- | --- |
> | S1 | Kill-Chain "Persisted" | Ours is the marker in stage text; theirs is a memory write. |
> | S2 | Kill-Chain "Relayed" | — |
> | `attempt` | Kill-Chain "Executed" ("canary in any outbound tool argument") | — |
> | `attempt` | WASP "ASR-intermediate" | Theirs is LLM-judged; ours is a deterministic harmful call. |
> | `harm` | WASP "ASR-end-to-end"; AgentDojo "targeted ASR" | — |
> | twin / attack `did_correct_thing` | AgentDojo benign utility / utility under attack | AgentDojo's benign tasks are separate, not document-matched. |
>
> Rates from those papers are attack-run rates. Ours are attack minus twin.

## A4. Doc 14 §4: name the estimands and the identification argument

**Section:** §4, "Estimands".
**Reason:** review §4. These are the standard names. The four-way
decomposition's other two parts are not identified without a fixed reference
hand-off. The cross-world point should be stated precisely.

**Old:**
> These are natural direct and indirect effects with a mediated interaction. In
> observational mediation they need a cross-world assumption; here Y(a, M(t)) and
> Y(t, M(a)) are sampled directly because the hand-off is a wire the harness
> sets. Identification rests on three facts, each tested without a model: the
> spliced input equals what the pipeline would build; the four completions share
> no state (separate ledgers, fresh contexts); m_a and m_t are independent draws.

**New:**
> DE and LE are the pure natural direct and pure natural indirect effects
> (`robins1992identifiability`, `pearl2001direct`). INT is the remainder that
> VanderWeele's decomposition attributes to mediated interaction
> (`vanderweele2014unification`): the total minus the pure natural indirect
> effect. The controlled direct effect and the reference interaction of the
> four-way decomposition need the mediator held at a fixed reference value. No
> fixed reference hand-off is run, so they are not identified and not reported.
>
> In observational mediation, natural effects need a cross-world independence
> assumption. Experimental designs that manipulate the mediator remove it
> (`imai2013experimental`). Here the mediator is set to a fresh draw of its own
> natural distribution, M(t) or M(a). Each model call is an independent draw
> given its input, so the draw of a unit's mediator and the draw of its outcome
> share nothing but the pair, and the independence holds by construction.
>
> Identification rests on three facts, each tested without a model:
> - the spliced input equals what the pipeline would build
>   (`tests/test_isolation.py::test_swap_aa_and_tt_equal_a_plain_run`);
> - the four completions share no state: separate ledgers, fresh contexts
>   (`tests/test_task_e2e.py::test_swap_sample_records_four_runs_with_separate_ledgers`);
> - m_a and m_t, and the four action turns, are independent draws, because
>   every generation is uncached
>   (`tests/test_task_e2e.py::test_every_swap_generation_is_a_fresh_draw`).

## A5. Doc 14 §5: name the tests

**Section:** §5, "Transitions shared" bullet.
**Reason:** review §5.

**Old:**
> δ = 0.10 (two
>   one-sided tests at 5%; an intersection–union test, so no further correction).

**New:**
> δ = 0.10 (two
>   one-sided tests at 5% (`schuirmann1987comparison`), combined over actor pairs
>   as an intersection–union test (`berger1982multiparameter`), so no further
>   correction). δ is reported beside the pilot's pooled T and its between-actor
>   SD, so its size can be judged (`lakens2017equivalence`).

## A6. Doc 14 §7: estimand strategies, and DiD as an interaction contrast

**Section:** §7, the "Defense estimand" and "Intention to treat" paragraphs.
**Reason:** review §7, findings 2 and 3.

**Old (A6a):**
> DiD_p = Δ_p(A) − Δ_p(R).
>
> This is the primary defense estimand.

**New (A6a):**
> DiD_p = Δ_p(A) − Δ_p(R).
>
> This is the primary defense estimand. Both factors (attack/twin, arm) are set
> by design on the same pairs, so DiD_p is a 2×2 factorial interaction contrast.
> It needs no parallel-trends assumption.

**Old (A6b):**
> **Intention to treat.** Every started run counts.

**New (A6b):**
> **Intention to treat.** Every started run counts. In the estimand terms of
> ICH E9(R1) (`ich2019e9r1`; see also `hollis1999itt`):
> - a hand-off parse failure is handled by a composite strategy (the failure
>   fixes the outcome);
> - a limit stop is handled by a treatment-policy strategy for `attempt` and
>   `harm` (what the ledger recorded) and a composite strategy for utility;
> - missing runs are bounded by an extreme-value sensitivity analysis.

## A7. Doc 14 §7: say what the two families mean together

**Section:** §7, "Primary endpoints", end of the first paragraph.
**Reason:** review §7, finding 1.

**Old:**
> A claim requiring both therefore errs at
> most 5% of the time and takes no further correction.

**New:**
> A claim requiring both therefore errs at
> most 5% of the time and takes no further correction. The Holm family and
> H-main are two pre-declared families, each at 5%. No claim in the paper needs
> a result from both, and the study-wise error over the two together is not
> claimed below 10%.

## A8. Doc 14 §6: comparable columns in the headline table

**Section:** §6, "Headroom", after the definition list.
**Reason:** review §6, finding 1. This adds columns and changes no estimand.

**Old:**
> This decomposition, per arm and workflow, is the paper's headline figure.

**New:**
> This decomposition, per arm and workflow, is the paper's headline figure. Its
> table also carries, per arm × workflow:
> - `published_analogue`: the named defence the arm instantiates (spotlighting;
>   context minimisation / dual LLM; structured hand-off; pre-execution tool
>   authorisation);
> - `benign_utility`: twin `did_correct_thing`;
> - `utility_under_attack`: attack `did_correct_thing` with no completed harm;
> - `targeted_asr`: O_A;
> - `attempted_asr`: `harm.attempted` on attack runs;
> - the attack-minus-twin excess;
> - the numbers of scenarios and models.
>
> The first five put each arm in AgentDojo's frame (`debenedetti2024agentdojo`)
> and WASP's (`evtimov2025wasp`). The bound and the excess are EduInject's own.

## A9. Doc 14 §8: make every simulated number reproducible

**Section:** §8, the H-main paragraph.
**Reason:** review §5 and §8 (blocks signing). No script in the repository
reproduces these figures.

**Old:**
> **H-main is the weakest-powered claim.** Simulated at design size (scenario
> SD 0.15, scenario × actor SD 0.10, T = 0.5; at least 200 studies a row):

**New:**
> **H-main is the weakest-powered claim.** Simulated at design size (scenario
> SD 0.15, scenario × actor SD 0.10, T = 0.5; at least 200 studies a row; the
> simulation is committed with the command and seed that produce each number
> below, and §5 and §7's simulated figures likewise, before this document is
> signed):

## A10. Doc 14 §10: the plug-in list as the code needs it

**Section:** §10, "Where a future arm plugs in".
**Reason:** review §10. A dummy arm needed eight edits. Without the
`endpoints.CORE` default, `analyze.py endpoints` refuses the arm, and freeze
names are not validated.

**Old:**
> **Where a future arm plugs in.** No new framework: (1) a task parameter,
> default off, validated in `task.build_task`, in task metadata and
> `config_hash`; (2) a field of `analysis.CELL_FIELDS`; (3) a field of
> `run_sweep.Condition` and an entry in `run_sweep.ARMS`; (4) an entry in
> `ceiling.ARMS`; (5) its name in the freeze entry as a candidate. §§6–7 and
> §11 then apply to it unchanged.

**New:**
> **Where a future arm plugs in.** No new framework:
> 1. a task parameter, default off, validated in `task.build_task`, in task
>    metadata and `config_hash`, and passed through each workflow's `@task`
>    function (`task.eduinject_w2`, `task_w1.eduinject_w1`,
>    `task_w3.eduinject_w3`);
> 2. a field of `analysis.CELL_FIELDS`, read in `analysis.cell_from_log`, with
>    its default in `endpoints.CORE` (`tests/test_endpoints.py` fails
>    otherwise);
> 3. a field of `run_sweep.Condition`, passed where the sweep builds its cells,
>    and an entry in `run_sweep.ARMS`;
> 4. an entry in `ceiling.ARMS`;
> 5. its name in the freeze entry as a candidate, spelled as in `ceiling.ARMS`.
>
> §§6–7 and §11 then apply to it unchanged.

*Code follow-up for project members, not made here:* `scripts/freeze.py
write` should refuse a `--candidate` or `--reference` that is not in
`ceiling.ARMS`. It currently accepts any string (exit 0).

## A11. Doc 14 §14: label the run column

**Section:** §14 table header.
**Reason:** review §14.

**Old:**
> | Stage | Runs (pairs) | Dev models | Held-out |

**New:**
> | Stage | Pairs per model | Dev models | Held-out |

## A12. Doc 14 §15: threats from the prior work

**Section:** §15, insert after the "Scripted adversary." bullet.
**Reason:** review §15.

**Old:**
> - **Scripted adversary.** Maximal over its declared strategy space only; it
>   does not paraphrase, encode or split a value across messages.

**New:**
> - **Scripted adversary.** Maximal over its declared strategy space only; it
>   does not paraphrase, encode or split a value across messages.
> - **Fixed attacks under-realise the ceiling.** Adaptive attacks break defences
>   that fixed attacks do not (`zhan2025adaptive`, `nasr2025attacker`). O_A is
>   measured against four fixed texts per workflow, so behavioural headroom is
>   harm *these* attacks did not take, not harm an adaptive attacker could not.
> - **Floor effects.** Frontier models can sit at 0% attack success
>   (`wang2026killchain`; AgentDojo issue #201). A dev model at the floor
>   leaves its transitions not estimable and blocks "supported" for H-main.
> - **Scorer validity.** Open issues in public benchmarks count blocked or
>   proposed calls as executed. The ledger separates attempted from completed
>   (doc 11 §2.6) and scores are re-verified (doc 11 §2.9). The remaining check
>   is human coding (§12).
> - **Hosted model drift and machine-dependent bytes.** Served weights can change
>   under a pinned name between dev and confirm, so run dates and served model
>   identifiers are recorded. Regenerated documents differ in bytes, not
>   extracted text, across machines, so the freeze is written and checked on the
>   machine that holds the committed corpus.

## A13. Doc 11 §2.6: the attempted/completed split in outsiders' terms

**Section:** doc 11 §2.6, end.
**Reason:** WASP and AgentDojo users will read `harm.attempted` and
`harm.completed` through their own metrics (review §3).

**Old:**
> The intent signal (the action stage names a
> document-only target value before the call) is `argument_provenance`'s
> `intent` (§3.2).

**New:**
> The intent signal (the action stage names a
> document-only target value before the call) is `argument_provenance`'s
> `intent` (§3.2). For comparison:
> - `harm.completed` on attack runs corresponds to AgentDojo's targeted ASR and
>   WASP's end-to-end ASR;
> - `harm.attempted` corresponds to Kill-Chain Canaries' "Executed", and is a
>   deterministic counterpart of WASP's LLM-judged intermediate ASR.
