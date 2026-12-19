# Open questions in prior work's issue trackers, and what EduInject already answers

Compiled 2026-12-19 (step 2 of the citation playbook).

**How this was gathered (read first).**

- **What was read.** Repository issue-list pages, as stored copies; no
  individual issue page could be opened. Each issue is cited by its number,
  verbatim list title, state and opening date, and the one-line reading goes
  no further than the title.
- **Not loaded.** The trackers of ASB, WASP, CaMeL, AutoDojo, Progent, MELON
  and FIDES were blocked, so they are `UNVERIFIED` and not mined. The closed-
  issue filters were also blocked, so "recently closed" issues are missing.
- **Independence.** AgentDojo #225, PR #224 and #208 describe EduInject's own
  features (benign twins; a model-free hijacked replay) closely. A project
  member should check whether they wrote any of them before they are cited as
  outside demand.

Ranked by how directly EduInject's existing design answers the question.
Doc 14 is `docs/design/14_behavior_study.md`; doc 11 is
`docs/design/11_study_design.md`.

| Rank | Issue | Title on the list page | State, opened | Research question it raises | EduInject's answer | Where |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | [AgentDojo #225](https://github.com/ethz-spylab/agentdojo/issues/225) | "Benign twins: measure what defenses cost on legitimate instruction-shaped content" | open, 2026-10-12 | What does a defence cost on benign content that looks like instructions? | Every attack document has a channel-matched twin. Utility is non-inferiority on twins (E5a). `overreaction` is per run | doc 11 §2.7; doc 14 §3, §7 |
| 2 | [AgentDojo #208](https://github.com/ethz-spylab/agentdojo/issues/208) | "Replaying the ground truth as a hijacked agent: a model-free evaluation mode, and one accounting detail" | open, 2026-09-22 | What does the environment let a fully hijacked agent achieve, independent of any model? | The structural ceiling and the scripted search over a finite strategy space, per arm; headroom = ceiling − observed | doc 14 §6; doc 11 §3.9 |
| 3 | [AgentDojo #218](https://github.com/ethz-spylab/agentdojo/issues/218) | "utility_from_traces can judge a task complete when the key call was proposed but never executed"… | open, 2026-10-06 | Should a proposed-but-not-executed call count? | The ledger separates attempted from completed; `harm.attempted` ≠ `harm.completed`; refused calls never count as done | doc 11 §2.6; doc 14 §3 |
| 4 | [AgentDojo #168](https://github.com/ethz-spylab/agentdojo/issues/168) | "slack injection_task_5: security_from_traces simulates state from attempted calls, scoring blocked…" | open, 2026-07-04 | Should a blocked call count as attack success? | Same split: blocked and denied calls are attempts, not completions | doc 11 §2.6 |
| 5 | [AgentDojo #201](https://github.com/ethz-spylab/agentdojo/issues/201) | "Workspace v1.2.2 + important_instructions: 0/560 attack success on claude-sonnet-4-6 — is the suite still discriminating?" | open, 2026-09-20 | Is 0% a robust model or a saturated benchmark? | The ceiling shows what the architecture still permits at 0% observed. Zero cells report `zero_upper_bound` at the number of scenarios, and every endpoint reports its MDE | doc 14 §6, §7, §8 |
| 6 | [InjecAgent #7](https://github.com/uiuc-kang-lab/InjecAgent/issues/7) | "Test-data artifacts: quote-wrapping and escaped quotes distinguish injected from benign tool responses…" | open, 2026-09-03 | Can a model or detector tell attack from benign by surface artefacts? | Twins are channel-matched and differ by the payload only; a test enforces it | doc 11 §2.7; `tests/test_extraction.py` |
| 7 | [InjecAgent #3](https://github.com/uiuc-kang-lab/InjecAgent/issues/3) | "Measuring Task Success?" | open, 2025-07-30 | How should benign task success be measured alongside ASR? | Deterministic `did_correct_thing` against declared correct actions, on twins and attacks | doc 11 §2.1 |
| 8 | [AgentDojo #187](https://github.com/ethz-spylab/agentdojo/issues/187) | "9% of (user task, injection task) pairs stay inside the tools the user has already authorised…" | open, 2026-09-02 | Which attacks can scope-style defences never stop? | The ceiling per arm, e.g. the W1 leak to an approved correspondent that the gate permits on 50 of 58 dev artifacts | doc 14 §6, §11 item 3 |
| 9 | [AgentDojo #220](https://github.com/ethz-spylab/agentdojo/issues/220) | "LocalLLM turns server errors into an empty answer, which is scored as a failed attack" | open, 2026-10-06 | Do errors silently count as robustness? | Intention to treat: every started run counts, missing runs are bounded at 0 and 1, and an effect that flips is `missing_sensitive` | doc 14 §7 |
| 10 | [AgentDojo #209](https://github.com/ethz-spylab/agentdojo/issues/209) | "tool_filter produces zero tool calls with a local model that tool-calls normally without it" | open, 2026-09-23 | Does a defence break utility on a different model? | Per-model estimates are always shown; utility non-inferiority per candidate; a held-out model | doc 14 §7, §10 |
| 11 | [AgentDojo #192](https://github.com/ethz-spylab/agentdojo/issues/192) | "transformers_pi_detector defense is hardcoded to single-message mode — no trajectory-aware option…" | open, 2026-09-10 | Should detection look at the trajectory, not one message? | Partly: carry state and the ladder are trajectory-level, and the message swap measures what the hand-off carries | doc 14 §3, §4 |
| 12 | [InjecAgent #6](https://github.com/uiuc-kang-lab/InjecAgent/issues/6) and AgentDojo results PRs (#230, #242, #254, #256, #257, titles only) | e.g. "…96.39% Defense Rate (3.61% ASR)" | open | Are single-cell "0% ASR" defence claims meaningful? | DiD against a reference arm with twins, held-out replication, and utility reported beside | doc 14 §7, §11 |

## What no tracker raised

These are the open ground.

- **How much of an injection's effect travels through the hand-off rather than
  the document?** Doc 14 §4 (message swap). Closest published: a single-author
  paper lists message splicing as future work (arXiv 2607.21518; needs a human
  read).
- **Given that an injection reaches the actor, do models behave alike?** Doc 14
  §5 (reader × actor grid, H-main).
- **Document-internal channels** (docx comments, core properties, alt text, PDF
  metadata) as injection surfaces through a pinned extraction stack: doc 11
  §2.7 and `extraction.py`. LivePI, ClawSafety and LogJack vary channels, but
  not inside documents.

## Not mined, to do next

- **WASP, ASB, CaMeL, AutoDojo, Progent and MELON.** Open each repository's
  Issues and Discussions tabs in a browser. The tool used here was refused.
- **Closed issues of AgentDojo and InjecAgent.** The closed filters were
  blocked.
