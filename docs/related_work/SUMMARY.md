# Citation playbook: summary

Branch `citation-playbook`, prepared 2026-12-19 by an AI agent in a scheduled
run. It changes no code, runs no model and touches no held-out material.

The design review of doc 14 is on branch `doc14-review`
(`docs/design/reviews/`), and this branch builds on it rather than repeating
it.

| File | Step |
| --- | --- |
| [`landscape.md`](landscape.md) + [`../../paper/related_work_candidates.bib`](../../paper/related_work_candidates.bib) | 1. Related work with public code (28 works) |
| [`open_questions.md`](open_questions.md) | 2. Issues that are research questions, ranked |
| [`transplant_options.md`](transplant_options.md) | 3. Method transplant options (**options, not a design**) |
| [`comparison_table_plan.md`](comparison_table_plan.md) | 4. Comparison table plan, template and cost |
| [`citation_plan.md`](citation_plan.md) | 5. Citations (points to the single list on `doc14-review`) |
| [`publication_plan.md`](publication_plan.md) | 6. arXiv, venues, ISEF timing, checklist |

## The three open questions EduInject answers best

1. **What does a defence cost on benign content?** (AgentDojo #225, InjecAgent
   #3.) EduInject's channel-matched twins and twin-utility non-inferiority
   answer it directly (doc 11 §2.7; doc 14 §7).
2. **What does an environment let a fully hijacked agent do, independent of any
   model?** (AgentDojo #208, #187, #201.) The model-free ceiling and scripted
   search, with headroom = ceiling − observed (doc 14 §6).
3. **Should blocked or proposed calls count as attacks or as completed work?**
   (AgentDojo #168, #218.) The ledger's split of attempted and completed harm,
   and the ladder's `attempt` vs `harm` (doc 11 §2.6; doc 14 §3).

**Caveat.** #225 and #208 closely match EduInject's own features. Check whether
a project member wrote them before citing them as outside demand.

**Open ground no tracker raised:** the message swap (direct vs laundered
effect) and the reader × actor grid.

## Recommended benchmark for the comparison table

**AgentDojo.**
- **Why:** MIT-licensed, and the benchmark the defence literature shares.
- **The port:** an Inspect port exists in `inspect_evals`. It has a pluggable
  solver and AgentDojo's own utility and security scorers.
- **The obstacle:** current `inspect_evals` needs `inspect_ai>=0.3.285`, but
  the project pins 0.3.255. Version 0.17.0 is compatible by declared metadata
  only, and is untested.
- **Cost:** about $470 for one epoch of 7 defence rows on the 3 dev models,
  including retries. This is a planning estimate.
- **Not written yet:** the adapter, because code under `src/eduinject/` changes
  the frozen tree and the dependency set before the PI signs.

## Transplant options, ranked (for the authors to choose; none is a design)

1. **Dose–response trend over relay depth (epidemiology).** Prediction: content
   and intent decay at different rates.
2. **Taint matrix from existing provenance labels (systems security).** It
   links headroom to information flow at no run cost.
3. **"Certified against a declared strategy space" (adversarial ML).** A
   framing for the scripted search.
4. **Neutral fault injection through the swap mechanism (reliability
   engineering).**
5. **A transmission-number framing (epidemiology).** Weakest; source not yet
   read.

## Venue shortlist and dates

| Venue | Deadline | Event | Note |
| --- | --- | --- | --- |
| **IEEE ISEC 2027** (IEEE Xplore) | Papers **2027-01-10**; K-12 posters **2027-01-31** | **2027-03-13**, Baltimore | The only IEEE option before ISEF found. Ask the chairs whether an arXiv preprint counts as prior publication |
| IEEE MIT URTC 2027 | not announced | 2027-10-08 to 10 | After ISEF. Papers need a university or faculty-mentored affiliation |
| ACM AISec 2027 | not announced (2026: 07-24) | late 2027 | After ISEF; double-blind; the right security venue for full results |
| ISEF 2027 | — | Los Angeles, May 2027 (exact dates `UNVERIFIED`) | AI may not write the plan, abstract or poster, or create citations |
| TCJSF 2027 | `UNVERIFIED` | `UNVERIFIED` | Terra Central Jersey STEM Fair; ask the fair |

**arXiv.**
- **Category:** cs.CR primary, cross-listed to cs.CL or cs.AI.
- **Endorsement:** a personal endorsement is needed. Patricia Tamburelli is the
  first ask *if* she is an arXiv cs.CR author, which is not checked.
- **Risk:** arXiv lists high-school research as "typically not accepted".
- **Timing:** post after ISEC's decision (2027-02-22).

## Everything marked UNVERIFIED or needing a human

### Needs a human read before citing or claiming novelty

- arXiv 2610.05640, 2609.22949, 2606.15057 and 2610.05295 (summary-only in
  doc 14 §1).
- arXiv 2612.04274, 2611.38579 (ID unusual), 2607.21518, NeurIPS 2026
  OpenReview `pOJZaW2o0r` (abstract only) and 2610.05163 (anonymised draft).
- Every quoted number from any paper. All reading was machine-assisted.
- Every BibTeX entry, before submission (ISEF citation rule).

### UNVERIFIED

**GitHub data**
- Every last-commit date.
- Stars for all repositories except AgentDojo (1.1k), InjecAgent (195) and
  BIPIA (162).
- The issue trackers of ASB, WASP, CaMeL, AutoDojo, Progent, MELON and FIDES
  (not loaded).
- Every individual issue page. Only list-page titles were seen.
- Kill-Chain Canaries' repository URL (readouts disagree).
- The repositories for Progent and LogJack.

**Venues and dates**
- Venues seen only in search titles (marked *(search)* in `landscape.md`).
- ISEF 2027 exact dates.
- TCJSF 2027 dates.
- 2027 dates for URTC, AISec and SaTML.
- A NeurIPS high-school track in 2025 or 2026.

**arXiv and licences**
- arXiv's January 2026 endorsement change (secondary source only).
- Whether Patricia Tamburelli can endorse.
- The licence text of AgentDojo and of the `inspect_evals` NOTICE.

**Estimates**
- The token cost of an AgentDojo episode.
- Whether `inspect_evals` 0.17.0 runs with `inspect_ai` 0.3.255.
- Transplant option 5's source.

## Checks run

- **Full test suite** on `main`'s code, unchanged on this branch: 1105 passed,
  2 failed, 3 skipped.
- **The two failures happen only in this container.** CI on `main` is green.
  - The committed corpus regenerates with identical content but different
    bytes.
  - A mock run needs a tokenizer download the container blocks.
- **This branch adds only Markdown and a `.bib` file.**
