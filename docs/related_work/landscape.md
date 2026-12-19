# Related work with public code: indirect prompt injection in tool-using and multi-agent LLM systems

Compiled 2026-12-19 (step 1 of the citation playbook). The starting list was
[`docs/isef-v2-literature.md`](../isef-v2-literature.md), extended by searching
arXiv, venue pages and GitHub.

**How this was gathered (read first).**

- **Paper pages.** Opened through a web tool that returns a model's summary of
  the page. Titles, authors and IDs were checked against the arXiv or venue
  page. Numbers are that summary's account; confirm them against the PDF before
  quoting.
- **GitHub stars.** Shown only where a stored copy of the repository page loaded
  (dates given).
- **Last-commit dates.** Not visible on any page that loaded: all `UNVERIFIED`.
- **Repository links.** Copied from the paper or project page unless marked
  "page opened".
- **Venues.** A venue seen only in a search-result title is marked *(search)*.
- **Not cited yet.** Works doc 14 §1 lists as summary-only are flagged "needs a
  human read"; do not cite them until one is done.

**How each relates to EduInject.** EduInject's pipeline is intake → analysis →
0–3 relays → action with tools. Its behaviour ladder runs: warn, silent carry,
unsupported trust, skipped check, wrong source, attempt, harm, with
overreaction as a side branch.

## Benchmarks and measurement studies

| # | Work | Authors | Venue / year | arXiv | Repo | Stars (copy date) | Benchmark | Metrics | Relation to EduInject |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | AgentDojo | Debenedetti, Zhang, Balunović, Beurer-Kellner, Fischer, Tramèr | NeurIPS 2024 D&B *(search; also in the official repo BibTeX per the v1 review)* | [2406.13352](https://arxiv.org/abs/2406.13352) | [ethz-spylab/agentdojo](https://github.com/ethz-spylab/agentdojo) (page opened; MIT) | 1.1k (2026-12-01) | 97 user tasks, 629 security cases, 4 suites | Benign utility, utility under attack, targeted ASR | Single tool loop; the injection arrives in tool output mid-loop. No stages, no twins. Its utility triplet maps onto twin / attack `did_correct_thing` and `harm` |
| 2 | InjecAgent | Zhan, Liang, Ying, Kang | Findings ACL 2024 *(search)* | [2403.02691](https://arxiv.org/abs/2403.02691) | [uiuc-kang-lab/InjecAgent](https://github.com/uiuc-kang-lab/InjecAgent) (page opened; MIT) | 195 (2026-12-06) | 1,054 cases, 17 user / 62 attacker tools | Valid rate; ASR-valid / ASR-all | One injected tool response, one step before action: a 0-relay analogue; `attempt`-level only |
| 3 | Agent Security Bench (ASB) | H. Zhang, Huang, Mei, et al. | ICLR 2025 *(search)* | [2410.02644](https://arxiv.org/abs/2410.02644) | github.com/agiresearch/ASB | `UNVERIFIED` (a mirror said 252) | 10 scenarios, >400 tools, 27 attacks/defences | 7 metrics incl. a utility–security balance | Breadth across attack types; not staged |
| 4 | BIPIA | Yi, Xie, Zhu, Kiciman, et al. | KDD 2025 (DOI on page) | [2312.14197](https://arxiv.org/abs/2312.14197) | [microsoft/BIPIA](https://github.com/microsoft/BIPIA) (page opened; archived) | 162 (2026-12-09) | Non-agentic IPI tasks | ASR | Intake stage only (document → output) |
| 5 | WASP | Evtimov, Zharmagambetov, Grattafiori, Guo, Chaudhuri | 2025 *(NeurIPS/ICML pages both seen in search)* | [2504.18575](https://arxiv.org/abs/2504.18575) | github.com/facebookresearch/wasp | `UNVERIFIED` | VisualWebArena, 84 tasks | ASR-intermediate (LLM judge), ASR-end-to-end (state rules), utility | Its intermediate vs end-to-end split ≈ our `attempt` vs `harm` (ours deterministic) |
| 6 | Kill-Chain Canaries | H. K. Wang (+ Z. Zhang in v4) | arXiv 2026 | [2603.28013](https://arxiv.org/abs/2603.28013) | One readout cites github.com/KevinChunye/prompt_injection; another found only a Hugging Face dataset. `UNVERIFIED` | n/a | Regex canary across exposed → persisted → relayed → executed; 5 LLMs | Furthest stage, per-stage rates, Wilson CIs | **Closest prior work.** Stage labels on attack runs only; we add twins, a swap and inference |
| 7 | LivePI | Zhao, Bhaskar, Dobriban | arXiv 2026 | [2605.17986](https://arxiv.org/abs/2605.17986) | github.com/leizhao7/livepi (from the project page) | `UNVERIFIED` | Real VM, 7 surfaces, 12 attack families | Total ASR 10.7–29.6%; benign task performance | Its pre-execution tool authorisation ≈ our `gate` |
| 8 | INFUSE | Nguyen, Guo, Dubauskas, et al. | arXiv preprint, 2026 | [2610.20776](https://arxiv.org/pdf/2610.20776) | github.com/judydnguyen/infuse | `UNVERIFIED` | 40 tasks, 56 scenarios, 19 LLMs | ASR by LLM judge vs heuristic; utility | Judge-vs-heuristic gap supports deterministic scoring |
| 9 | AgentDyn | H. Li, Wen, Shi, N. Zhang, Vorobeychik, Xiao | arXiv 2026 | [2602.03117](https://arxiv.org/abs/2602.03117) | github.com/leolee99/AgentDyn | `UNVERIFIED` | 60 tasks, 560 injections, 10 defences | Security and over-defence | Over-defence ≈ our `overreaction` / twin utility |
| 10 | TAMAS | Kavathekar, Jain, Rathod, Kumaraguru, Ganu | arXiv 2025 | [2511.05269](https://arxiv.org/html/2511.05269v1) | github.com/microsoft/TAMAS ("released upon publication") | `UNVERIFIED` | 5 domains × 4-agent systems, 6 attack types | ARIA, PNA, safety, ERS | Its sequential configuration ≈ a relay chain |
| 11 | AutoDojo **(needs a human read)** | Ma, Li, Xiao, Yu, N. Zhang, Vorobeychik | arXiv 2026 | [2606.15057](https://arxiv.org/abs/2606.15057) | github.com/xhOwenMa/AutoDojo | `UNVERIFIED` | Adaptive search on AgentDojo/AgentDyn | ASR, static vs adaptive | A model-driven lower bound vs our model-free ceiling |

## Defences

| # | Work | Authors | Venue / year | arXiv | Repo | Stars | Benchmark | Metrics | Relation to EduInject |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 12 | Spotlighting | Hines, Lopez, Hall, Zarfati, Zunger, Kiciman | arXiv 2024 | [2403.14720](https://arxiv.org/abs/2403.14720) | none on page | n/a | Summarisation and Q&A | ASR | Our `defense="spotlight"` is their datamarking |
| 13 | CaMeL | Debenedetti, Shumailov, Fan, Hayes, Carlini, et al. | arXiv 2025 | [2503.18813](https://arxiv.org/abs/2503.18813) | github.com/google-research/camel-prompt-injection | `UNVERIFIED` | AgentDojo | Utility with provable security (77% vs 84%) | The design-level extreme of our typed + isolated arms |
| 14 | FIDES | Costa, Köpf, Kolluri, Paverd, et al. | arXiv 2025 | [2505.23643](https://arxiv.org/abs/2505.23643) | github.com/microsoft/fides (tutorial) | `UNVERIFIED` (mirror: 50) | AgentDojo | Security–utility | Labels like our argument provenance; the gate checks them |
| 15 | Progent | Shi, He, Wang, Li, Wu, Guo, Song | arXiv 2025 | [2504.11703](https://arxiv.org/abs/2504.11703) | none on the v1 page (github.com/sunblaze-ucb/progent per a model card, `UNVERIFIED`) | `UNVERIFIED` | AgentDojo, ASB | ASR, utility | Privilege policies ≈ our guard and gate |
| 16 | MELON | Zhu, Yang, Wang, Guo, Wang | ICML 2025 *(search: PMLR 267)* | [2502.05174](https://arxiv.org/abs/2502.05174) | github.com/kaijiezhu11/MELON | `UNVERIFIED` | AgentDojo | ASR, utility | Masked re-execution ≈ attack/twin differencing, online |
| 17 | Task Shield | Jia, Wu, Qin, Squicciarini | ACL 2025 *(search)* | [2412.16682](https://arxiv.org/abs/2412.16682) | none on page | n/a | AgentDojo | ASR 2.07%, utility 69.79% (GPT-4o) | LLM-judge alignment check: a contrast to the deterministic gate |
| 18 | Design Patterns | Beurer-Kellner, Buesser, Creţu, Debenedetti, et al. | arXiv 2025 | [2506.08837](https://arxiv.org/abs/2506.08837) | none on page | n/a | Case studies (incl. résumé screening) | Qualitative | Isolation = context minimisation; typed = structured hand-off |
| 19 | DRIFT | H. Li, X. Liu, Chiu, D. Li, N. Zhang, Xiao | NeurIPS 2025 *(search)* | [2506.12104](https://arxiv.org/abs/2506.12104) | project site only | n/a | AgentDojo, ASB, AgentDyn | ASR, utility | Planner rules plus memory isolation: a staged defence |
| 20 | StruQ | Chen, Piet, Sitawarin, Wagner | USENIX Security 2025 (venue page) | [usenix](https://www.usenix.org/conference/usenixsecurity25/presentation/chen-sizhe) | github.com/Sizhe-Chen/StruQ | `UNVERIFIED` | Own | ASR, utility | Channel separation in the model, orthogonal to pipeline structure |
| 21 | Meta-SecAlign | Chen, Zharmagambetov, Wagner, Guo | arXiv 2026 | [2507.02735](https://arxiv.org/abs/2507.02735) | github.com/facebookresearch/Meta_SecAlign | `UNVERIFIED` | AgentDojo, InjecAgent, WASP and others | ASR, utility | A robust open model; a candidate model factor |

## Attacks and multi-agent propagation

| # | Work | Authors | Venue / year | arXiv | Repo | Benchmark | Relation to EduInject |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 22 | Adaptive Attacks Break Defenses | Zhan, Fang, Panchal, Kang | Findings NAACL 2025 (page opened) | [2503.00061](https://arxiv.org/abs/2503.00061) | github.com/uiuc-kang-lab/AdaptiveAttackAgent | InjecAgent; 8 defences | Fixed attacks understate risk; our headroom is a lower bound |
| 23 | The Attacker Moves Second | Nasr, Carlini, Sitawarin, Schulhoff, et al. | arXiv 2025 (USENIX '26 in search) | [2510.09023](https://arxiv.org/abs/2510.09023) | none on page | 12 defences | Same, at scale |
| 24 | Prompt Infection | Lee, Tiwari | arXiv 2024 | [2410.07283](https://arxiv.org/abs/2410.07283) | none on page | Multi-agent | Spread across agents; local messaging ≈ isolation |
| 25 | Multi-Agent Systems Execute Arbitrary Malicious Code | Triedman, Jha, Shmatikov | arXiv 2025 | [2503.12188](https://arxiv.org/abs/2503.12188) | none on page | Orchestrators | Component safety does not compose |
| 26 | Agent-in-the-Middle | He, Lin, Dong, Xu, Xing, Liu | Findings ACL 2025 (page opened) | [ACL](https://aclanthology.org/2025.findings-acl.349) | none on page | Multi-agent messages | Attacks on the hand-off itself (out of our threat model) |
| 27 | "Can CaMeLs Talk?" (multi-CaMeL) **(needs a human read)** | Peters-Gill, Semler, Bartsch, Shumailov, Schroeder de Witt | arXiv 2026 | [2610.05640](https://arxiv.org/abs/2610.05640) | none | AssetOpsBench, MultiAgentDojo | Coins "boundary laundering" |
| 28 | Readable Before Actionable **(needs a human read)** | Yu, Xing, Yang, Han | arXiv 2026 | [2610.05295](https://arxiv.org/abs/2610.05295) | none | Activation patching | Mediator inside the model vs ours between stages |

## What the landscape shows

1. **The benchmark everyone shares is AgentDojo.** CaMeL, FIDES, Progent,
   MELON, Task Shield, DRIFT, Meta-SecAlign, AutoDojo and multi-CaMeL all report
   on it, and it is MIT-licensed. It is the natural target for the comparison
   table (step 4).
2. **The open issue trackers are about measurement validity, not new attacks.**
   They ask for benign twins, attempted vs executed calls, errors scored as
   robustness, and whether the suite still discriminates at the floor (step 2).
3. **Nobody splices the hand-off.** Staged and multi-agent work (Kill-Chain
   Canaries, Prompt Infection, TAMAS, multi-CaMeL) observes propagation; none
   intervenes on it.
4. **Nobody bounds harm model-free per architecture.** CaMeL-style work proves
   properties analytically, and attack-search work (AutoDojo, Adaptive Attacks)
   gives lower bounds.
