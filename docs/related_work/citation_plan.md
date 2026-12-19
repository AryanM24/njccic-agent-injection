# Citation plan

Step 5 of the citation playbook, 2026-12-19.

The paper's reference list is decided in **one** place:
`docs/design/reviews/citation_plan.md` on branch `doc14-review`. That file:
- lists 26 works, each with where it is cited in the v2 paper and why
  (benchmark we compare to, defence an arm instantiates, finding we confirm or
  contradict, method we transplant);
- gives each work's read status;
- adds the verified BibTeX entries to `paper/references.bib` on that branch.

This file does not repeat it. It adds what steps 1–3 here found, and it flags
what still needs a human.

## Additions from steps 1–3

Each is cited only if the paper uses the step it supports.

| Work | Where it would be cited | Real reason | Status |
| --- | --- | --- | --- |
| AgentDyn (`li2026agentdyn`, in both plans) | Results, utility | Over-defence is the question our `overreaction` and twin-utility columns answer | Record opened; read before citing |
| `inspect_evals` AgentDojo port (software; MIT per PyPI metadata) | Methods, if direction A of `comparison_table_plan.md` is run | The harness the comparison runs on | Wheel contents read; cite as software |
| Greenland & Longnecker 1992 (dose–response trend) | Methods, if transplant option 1 is chosen | Source of the trend test | Record opened |
| Enck et al. 2010 (TaintDroid) / Denning 1976 | Methods, if option 3 is chosen | Taint and information-flow measurement | Records opened (Denning's DOI not confirmed) |
| Cohen, Rosenfeld & Kolter 2019 | Discussion, if option 4 is chosen | "Certified against a declared threat space" framing | Record opened |
| Basiri et al. 2016 (chaos engineering) | Methods, if option 2 is chosen | Fault-injection framing for the splice mechanism | Record opened |

BibTeX for the landscape works is in `paper/related_work_candidates.bib`
(30 entries, metadata checked). For the transplant sources, the BibTeX is in
the working notes that produced this plan. They are not committed, because
none is cited until an option is chosen.

## Needs a human to read before citing

These are the same flags as in the doc 14 review:
- the four works doc 14 §1 marks summary-only: arXiv 2610.05640, 2609.22949,
  2606.15057 and 2610.05295;
- the overlapping works: arXiv 2612.04274, 2611.38579 (ID `UNVERIFIED`),
  2607.21518, the NeurIPS 2026 probe paper (OpenReview `pOJZaW2o0r`) and
  2610.05163.

Separately, **every** entry must be checked by a person before submission. The
ISEF rules forbid using generative AI "to create citations", and all metadata
here was gathered with machine help.

## On "citing people on purpose"

The playbook's step 5 aims at citation alerts reaching authors. Nothing on the
list was added for that reason: every entry has a technical reason in the
paper. A citation added only to trigger an alert would not survive review, and
the ISEF citation rule makes it a risk.
