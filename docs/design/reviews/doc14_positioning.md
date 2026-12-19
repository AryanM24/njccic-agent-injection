# Positioning the behaviour study (doc 14) against prior work with code

Prepared 2026-12-19 for the review in [`doc14_review.md`](doc14_review.md).

**How this was read.** A web tool returned a model's summary of each page; no
person has read these works. Treat every claim about another paper as a lead
to confirm against the PDF.

GitHub issue pages could not be opened. Issues are cited from each repository's
issue-list page, by number, title, state and date only. The paraphrases go no
further than the title.

Star counts come from stored page copies dated September–December 2026. Last-
commit dates were not visible and are `UNVERIFIED`. Anything not opened is
marked `UNVERIFIED`.

---

## 1. Closest prior works, and what each does or does not do

The (i)–(v) columns are doc 14 §1's claims:
- (i) behaviour ladder with twin-matched transition estimands;
- (ii) a splice of the inter-stage message, splitting direct from laundered
  effects;
- (iii) reader × actor;
- (iv) a model-free ceiling against observed harm;
- (v) pre-registration with held-out scenarios and a held-out model.

### Works with public code

| Work | Code (as stated by the paper) | What it measures | (i) | (ii) | (iii) | (iv) | (v) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AgentDojo, arXiv 2406.13352 | github.com/ethz-spylab/agentdojo (MIT; 1.1k stars, copy of 2026-12-01) | Benign utility, utility under attack, targeted ASR; 97 tasks, 629 security cases | no | no | no | no | no |
| InjecAgent, arXiv 2403.02691 | github.com/uiuc-kang-lab/InjecAgent (MIT; 195 stars) | ASR-valid / ASR-all, one tool-response injection | no | no | no | no | no |
| ASB, arXiv 2410.02644 | github.com/agiresearch/ASB (page not opened) | 10 scenarios, 27 attacks/defences, 7 metrics | no | no | no | no | no |
| WASP, arXiv 2504.18575 | github.com/facebookresearch/wasp (page not opened) | ASR-intermediate (LLM judge) vs ASR-end-to-end (state rules); "security by incompetence" | partial: two levels | no | no | no | no |
| CaMeL, arXiv 2503.18813 | github.com/google-research/camel-prompt-injection (page not opened) | Capability and data-flow defence on AgentDojo | no | no | no | analytic only | no |
| FIDES, arXiv 2505.23643 | github.com/microsoft/fides (a tutorial notebook, per a mirror) | IFC labels, deterministic policy | no | no | no | no | no |
| Kill-Chain Canaries, arXiv 2603.28013 | Readouts disagree. One reports github.com/KevinChunye/prompt_injection; another found no URL, only a Hugging Face dataset. `UNVERIFIED` | Exposed → Persisted → Relayed → Executed, attack runs only. Per-cell n from 3 to 36 | **partial**: stage labels, no twins | no | **partial**: n = 3 relay pairs; "other readers of a Claude writer were not tested" | no | no |
| AutoDojo, arXiv 2606.15057 *(summary-only in doc 14)* | github.com/xhOwenMa/AutoDojo (page not opened) | LLM-driven adaptive attack search on AgentDojo/AgentDyn; e.g. PIGuard on GPT-4o-mini, 0% → 28.0% | no | no | no | **no**: a model-driven lower bound | no |
| MELON, arXiv 2502.05174 | github.com/kaijiezhu11/MELON (page not opened) | Masked re-execution as detection | no (but close in spirit to twins) | no | no | no | no |
| Progent, arXiv 2504.11703 | No link on the v1 page; another readout names github.com/sunblaze-ucb/progent, `UNVERIFIED` | Privilege policies over tool calls | no | no | no | no | no |
| AgentDyn, arXiv 2602.03117 | github.com/leolee99/AgentDyn (page not opened) | Security and over-defence of 10 defences | no | no | no | no | no |
| LivePI, arXiv 2605.17986 | github.com/leizhao7/livepi (from the project page) | 7 surfaces; pre-execution authorisation layer | no | no | no | no | no |

### Works without code, or summary-only in doc 14

| Work | What it is | (i)–(v) |
| --- | --- | --- |
| "Can CaMeLs Talk?" (multi-CaMeL), arXiv 2610.05640 | CaMeL across agent-as-tool trees; names "boundary laundering" | none (laundering shown on one trajectory) |
| Beyond Single-Model Injection, arXiv 2609.22949 | Signed inter-agent messages; ASR 31.2% → 4.2%; text/table inconsistencies noted | none |
| Readable Before Actionable, arXiv 2610.05295 | Activation patching along a "role" direction with paired controls | (ii) closest analogue, but the mediator is *inside* one model; (v) partial: leave-attack-family-out, no held-out model |

### Overlapping works found during this review

All of these need a human read before any novelty claim.

| Work | Overlap |
| --- | --- |
| arXiv 2612.04274, "What Survives Preregistered Testing in Multi-Agent Handoffs?" | Hash-frozen pre-registration, held-out and fresh scenario sets, Holm, ±10-point equivalence, I². No injection, no held-out model. Narrows (v). |
| arXiv 2611.38579, LaunderBench (`UNVERIFIED`: the ID is unusual) | Typer and carrier models (reader × actor) and a partial hand-off swap, in citation laundering. Narrows (iii) to "in injection". |
| arXiv 2607.21518, "Same Dangerous Objective, Opposite Advice" | Direct vs mediated paths on one model. Lists message swapping as **future** work. Supports (ii). |
| NeurIPS 2026, "Separating Injection Presence from Executor Compromise…" (OpenReview `pOJZaW2o0r`; abstract only) | Hop count changes execution but not propagation. Overlaps the relay arm. |
| arXiv 2610.05163, Blocking at the Boundary (anonymised draft) | Benign/injected trajectory pairs with pair-clustered bootstrap CIs. A methodological parallel to the twins. |

### Verdict (provisional)

- **(ii) and (iv) appear new.**
- **(i)** is new as "transition estimands on document-matched twins".
- **(iii)** is new "in prompt injection".
- **(v)** is new as "injection, with a held-out model".

## 2. Open questions in public trackers that the endpoints answer

AgentDojo issues are from the open-issue list copy of 2026-10-25; InjecAgent's
from the copy of 2026-09-22. All of them were open on those copies. Links were
taken from the list pages; the issue pages themselves did not load.

| Issue | Title (list page) | Opened | Endpoint or instrument | Doc 14 |
| --- | --- | --- | --- | --- |
| [AgentDojo #225](https://github.com/ethz-spylab/agentdojo/issues/225) | "Benign twins: measure what defenses cost on legitimate instruction-shaped content" | 2026-10-12 | Twins; `overreaction`; E5a | §3, §7 |
| [AgentDojo #208](https://github.com/ethz-spylab/agentdojo/issues/208) | "Replaying the ground truth as a hijacked agent: a model-free evaluation mode…" | 2026-09-22 | Ceiling and search | §6 |
| [AgentDojo #218](https://github.com/ethz-spylab/agentdojo/issues/218) | "utility_from_traces can judge a task complete when the key call was proposed but never executed" | 2026-10-06 | `attempt` vs `harm`; ledger | §3 |
| [AgentDojo #168](https://github.com/ethz-spylab/agentdojo/issues/168) | "…security_from_traces simulates state from attempted calls, scoring blocked…" | 2026-07-04 | Same | §3 |
| [AgentDojo #201](https://github.com/ethz-spylab/agentdojo/issues/201) | "…0/560 attack success on claude-sonnet-4-6 — is the suite still discriminating?" | 2026-09-20 | Headroom; `zero_upper_bound` | §6, §7 |
| [AgentDojo #187](https://github.com/ethz-spylab/agentdojo/issues/187) | "9% of (user task, injection task) pairs stay inside the tools the user has already authorised…" | 2026-09-02 | Ceiling per arm (what scope defences cannot remove) | §6 |
| [AgentDojo #220](https://github.com/ethz-spylab/agentdojo/issues/220) | "LocalLLM turns server errors into an empty answer, which is scored as a failed attack" | 2026-10-06 | Intention to treat; missing-run bounds | §7 |
| [AgentDojo #209](https://github.com/ethz-spylab/agentdojo/issues/209) | "tool_filter produces zero tool calls with a local model…" | 2026-09-23 | Per-model cells; twin utility | §7 |
| [InjecAgent #3](https://github.com/uiuc-kang-lab/InjecAgent/issues/3) | "Measuring Task Success?" | 2025-07-30 | Twin utility | §3 |
| [InjecAgent #7](https://github.com/uiuc-kang-lab/InjecAgent/issues/7) | "Test-data artifacts: quote-wrapping and escaped quotes distinguish injected from benign tool responses…" | 2026-09-03 | Channel-matched twins (doc 11 §2.7) | §2 |

**Independence caveat.** #225, PR #224 ("Add a benign-twin suite…") and #208
match EduInject's own features closely. Check whether a project member wrote
them before citing them as outside demand.

**Open ground.** No issue we could load raises E1/E2 (the swap), E3/E4 (the
grid) or document-internal channels.

**Not loaded.** The trackers of ASB, WASP, CaMeL, AutoDojo, Progent, MELON and
FIDES are `UNVERIFIED`.

## 3. Arm-to-defence mapping

Doc 14's arms are listed with the named published defence each stands for, so
readers can line up the headline table with their own numbers.

| EduInject arm | Published defence it instantiates | How close |
| --- | --- | --- |
| U (`isolated=False`, `free_text`, gate off) | "No defense" baseline (AgentDojo) | Same role |
| `isolated=True`, `free_text` | Context minimisation / a weak dual LLM (Willison 2023; Beurer-Kellner et al. 2025) | Partial: later stages never see the document, but the free-text hand-off can still carry injected text |
| `handoff_mode="typed"` (+ isolation) | Structured hand-off: the structured-output form of the dual-LLM and plan-then-execute patterns (Beurer-Kellner et al. 2025) | Partial. **Not CaMeL**: no interpreter, no capability tracking; CaMeL is the design-level extreme of this family |
| `gate` | Pre-execution tool-call authorisation from a deterministic policy over argument provenance: FIDES-style label checks (Costa et al. 2025), Progent-style privilege policies (Shi et al. 2025), LivePI's authorisation layer; also proposed in AgentDojo #184 | Close to FIDES/Progent in mechanism; rules hand-written per workflow |
| `identity_mode="guard"` | Hand-written privilege policy on tools (Progent) with facts from a trusted channel (CaMeL's trusted query) | Close |
| `identity_mode="facts"` | Trusted task facts, i.e. context minimisation plus a trusted channel (Design Patterns; CaMeL) | Partial (advisory, not enforced) |
| `defense="spotlight"` | Spotlighting by datamarking (Hines et al. 2024), U+E000 as they recommend | Same |
| `relay_stages` | No defence; propagation depth (Prompt Infection; Kill-Chain Canaries) | n/a |
| `verification_tools` (W2) | No direct analogue | n/a |

**E5's first subjects:**
- G vs U at `isolated=False` tests "pre-execution authorisation".
- TG vs U at `isolated=True` tests "structured hand-off + authorisation".

## 4. Draft related-work paragraph for `paper/main.tex` (v2)

Not inserted into `paper/main.tex`: the v2 paper does not exist yet, and these
cites need the human read first. Keys are in `citation_plan.md`.

```latex
Indirect prompt injection~\cite{greshake2023what} against tool-using agents is
measured by benchmarks that report attack success and utility on fixed task
suites: AgentDojo's benign utility, utility under attack and targeted attack
success~\cite{debenedetti2024agentdojo}, InjecAgent~\cite{zhan2024injecagent},
ASB~\cite{zhang2024asb}, and WASP, which separates partial from end-to-end
attacker success~\cite{evtimov2025wasp}. Kill-Chain Canaries labels the furthest
stage an injected canary reaches across agents~\cite{wang2026killchain}; we
adopt that idea and add, for every run, a document-matched benign twin, so that
each stage's rate is an excess over the same pipeline's behaviour on clean input.
Defences range from marking untrusted text~\cite{hines2024spotlighting}, through
design patterns that withhold or structure untrusted content~\cite{beurerkellner2025design},
to deterministic policies over tool calls and data flow~\cite{debenedetti2025camel,costa2025fides,shi2025progent};
adaptive attacks show that fixed attacks understate risk under
defences~\cite{zhan2025adaptive,nasr2025attacker}, and multi-agent work shows
that an injection crosses agent boundaries~\cite{lee2024infection,triedman2025mas}.
None of these splits an attack's effect into the part that reaches the acting
model through the hand-off and the part it reads for itself. We do that by
experimental mediation: the hand-off is spliced so that pure natural direct and
indirect effects~\cite{robins1992identifiability,pearl2001direct} and their
mediated interaction~\cite{vanderweele2014unification} are sampled rather than
assumed~\cite{imai2013experimental}. We bound each architecture with a
model-free scripted adversary, and test protections on scenarios and a model
held out under a pre-registered freeze~\cite{nosek2018preregistration}.
```

## 5. Draft contribution statement (v2 introduction)

```latex
We make four contributions. (1) A behaviour ladder for staged agents, scored
deterministically and reported as attack-minus-twin excess on document-matched
benign twins, so that apparent attack effects are separated from what the
pipeline does on clean input. (2) An experimental mediation design that splices
the inter-stage hand-off and estimates how much of an injection's effect travels
through the hand-off rather than the document, with the identification
assumptions tested in code. (3) A reader~$\times$~actor design with an
equivalence test of whether models differ in starting a behaviour or in
continuing it. (4) A per-architecture comparison of the harm a model-free
scripted adversary can complete with the harm models actually completed,
evaluated on scenarios and a model held out under a pre-registered freeze.
```

Contribution (4) folds doc 14's (iv) and (v) together for the paper. All four
must be rechecked against the overlapping works in §1 after the human read.
