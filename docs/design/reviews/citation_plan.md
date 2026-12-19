# Citation plan for the v2 (ISEF 2027) paper

Prepared 2026-12-19. Each work is cited for one specific reason: a benchmark we
compare to, a method we borrow, or a finding we confirm or contradict. Keys
match `paper/references.bib`. Entries marked "added" were appended to it on
branch `doc14-review`, with metadata checked on the arXiv or publisher page.

**Read status legend**
- **R**: read for `docs/isef-v2-literature.md` (2026-10-25).
- **M**: machine-assisted read on 2026-12-19 (a tool's summary of the page, not
  a person's reading).
- **B**: bibliographic record opened only.
- **H**: a human must read before citing.

Under the project's rule, nothing marked **H** is cited in the paper until a
person has read it.

## Cited (26)

### Prior benchmarks and measurement designs (we compare to these)

| # | Key | Where in the v2 paper | Why | Status |
| --- | --- | --- | --- | --- |
| 1 | `greshake2023what` | Introduction | Defines indirect prompt injection | R (in v1) |
| 2 | `debenedetti2024agentdojo` | Related work; headline table | The three metrics the table reports beside ours | R, M |
| 3 | `zhan2024injecagent` | Related work | Single tool-response benchmark: our 0-relay analogue; its open issue #3 asks for task success, which twins give | R |
| 4 | `zhang2024asb` (added) | Related work | Breadth benchmark: contrast with our depth in one domain | R (abstract) |
| 5 | `evtimov2025wasp` (added) | Related work; §3 ladder | Partial vs end-to-end success. We confirm "security by incompetence" or contradict it, using `attempt` vs `harm` | R, M |
| 6 | `wang2026killchain` (added) | Related work; §3 | Closest prior stage labels (attack runs only); we add twins and state the mapping. Title and authors differ by arXiv version: cite the version you read | R, M |

### Defences that the arms instantiate (headline table rows)

| # | Key | Where | Why | Status |
| --- | --- | --- | --- | --- |
| 7 | `hines2024spotlighting` | Methods (arms) | `spotlight` is their datamarking | R (in v1) |
| 8 | `beurerkellner2025design` (added) | Methods (arms) | Isolation is context minimisation / a weak dual LLM; typed is a structured hand-off | R |
| 9 | `debenedetti2025camel` | Methods; Discussion | The design-level extreme of the typed and isolated family. We say what we do not do (no interpreter or capabilities) | R (in v1) |
| 10 | `costa2025fides` (added) | Methods (gate) | The gate is a deterministic policy over provenance labels, FIDES-style | R (abstract) |
| 11 | `shi2025progent` (added) | Methods (gate, guard) | Hand-written privilege policies over tools | R (abstract) |
| 12 | `zhu2025melon` (added) | Related work | Masked re-execution: a run-time cousin of attack/twin differencing | R (abstract) |
| 13 | `li2026agentdyn` (added) | Results (utility) | Over-defence measurement: our `overreaction` and twin utility answer the same question | B |

### Findings we confirm or contradict

| # | Key | Where | Why | Status |
| --- | --- | --- | --- | --- |
| 14 | `zhan2025adaptive` (added) | Threats | Fixed attacks understate risk; our headroom is a lower bound in that direction | R |
| 15 | `nasr2025attacker` (added) | Threats | Same, at scale | R (abstract) |
| 16 | `lee2024infection` | Related work | Injection spreads between agents; local messaging reduces it (our isolation) | R (in v1) |
| 17 | `triedman2025mas` (added) | Discussion | Component safety does not compose. Supports measuring at the end of the pipeline | R |

### Methods transplanted from other fields

| # | Key | Where | Why | Status |
| --- | --- | --- | --- | --- |
| 18 | `robins1992identifiability` (added) | §4 swap | Pure natural direct and indirect effects | B |
| 19 | `pearl2001direct` (added) | §4 | Natural effects | B |
| 20 | `vanderweele2014unification` (added) | §4 | Mediated interaction; why the four-way split is not fully identified here | B |
| 21 | `imai2013experimental` (added) | §4 | Experimental manipulation of a mediator removes the cross-world problem | B (first half of PDF, machine-read) |
| 22 | `schuirmann1987comparison` (added) | §5 | TOST | B |
| 23 | `berger1982multiparameter` (added) | §5 | Intersection–union test | B |
| 24 | `ich2019e9r1` (added) | §7 | Estimand strategies for parse failures, limit stops and missing runs | B |
| 25 | `nosek2018preregistration` (added) | §10 | Pre-registration with a frozen confirmatory set | B |
| 26 | `holm1979simple` (added) | §7 | The primary family's adjustment | B |

### Secondary (cite only if space)

- `lakens2017equivalence` (justifying δ).
- `canay2017randomization` (sign-flip test with few clusters).
- `hollis1999itt` (ITT).
- Miller 2024, "Adding Error Bars to Evals" (arXiv 2411.00640; read for the v1
  review; clustered errors). Not yet in the bib.
- The v1 school-context references (`ferpa`, `njacRecords`, district documents)
  stay as they are.

## Pending: needs a human read before citing (do not cite yet)

| Work | Why it matters | Status |
| --- | --- | --- |
| arXiv 2610.05640, "Can CaMeLs Talk?" (multi-CaMeL) | Coins "boundary laundering"; credit for the term | M, H |
| arXiv 2609.22949, Beyond Single-Model Injection | Signed inter-agent provenance | M, H |
| arXiv 2606.15057, AutoDojo | Model-driven attack search; contrast with our model-free ceiling | M, H (Appendix I partly unread; title may have changed) |
| arXiv 2610.05295, Readable Before Actionable | Closest experimenter-set mediator (inside a model) | M, H |
| arXiv 2612.04274, pre-registered multi-agent hand-offs | Narrows the pre-registration claim | M (to §11), H |
| arXiv 2611.38579, LaunderBench | Reader × actor and "laundering" in another domain | M, H; ID `UNVERIFIED` |
| arXiv 2607.21518, direct vs mediated advice | Lists message swap as future work | M, H |
| NeurIPS 2026, OpenReview `pOJZaW2o0r` | Hop count and execution vs propagation | abstract only, H |
| arXiv 2610.05163, Blocking at the Boundary | Benign/injected pairs with pair-clustered CIs | M, H |
| VanderWeele 2013, three-way decomposition (Epidemiology) | Would be the exact reference for TE = PNDE + PNIE + INT_med | `UNVERIFIED`: not opened |

## Not cited, and why

- **INFUSE, LivePI, AgentRedBench, DRIFT, PromptArmor, StruQ, SecAlign,
  AgentVigil, TAMAS.** Relevant, but nothing in the v2 claims depends on them.
  They go in the Task B landscape (`docs/related_work/landscape.md` on branch
  `citation-playbook`), not the paper.
- **Card & Krueger 1994 / Angrist & Pischke 2009.** The DiD here is a factorial
  interaction contrast (amendment A6), so the econometric source would mislead.
