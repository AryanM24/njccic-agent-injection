# Plan: a head-to-head comparison table others will reuse

Step 4 of the citation playbook, compiled 2026-12-19. **This is a plan only.
Nothing in it has been run, and no adapter code is written.** The reasons are
in §5.

## 1. Benchmark choice

**Recommended: AgentDojo.**

- **Use.** It is the benchmark the defence literature shares (CaMeL, FIDES,
  Progent, MELON, Task Shield, DRIFT, Meta-SecAlign, AutoDojo, multi-CaMeL; see
  `landscape.md`).
- **Licence.** MIT, per the repository page (opened, stored copy of 2026-12-01).
  The PyPI wheel `agentdojo` 0.1.35 ships a LICENSE file, but its metadata names
  no licence expression.
- **An Inspect port exists.** `inspect_evals` (MIT, per PyPI metadata) contains
  `inspect_evals/agentdojo`, contributed by the US AISI joint red-teaming work,
  according to its README. Its `agentdojo` task takes:
  - an `attack` (default `important_instructions`);
  - an `agent` solver, chosen by name from a fixed dictionary that holds
    `default` and `ground_truth`;
  - suites, task ids, and `with_injections`.

  Its scorer reports `utility` and `security`. This makes AgentDojo the cheapest
  external benchmark to run inside EduInject's harness.

**Second choice: InjecAgent** (MIT; 1,054 cases). It is single-step, so it
compares only the action stage. Use it only if AgentDojo cannot be adapted.

**Licence check still to do.** Read AgentDojo's LICENSE text and the
`inspect_evals` NOTICE file before redistributing any task data in this repo.
The plan does not redistribute it: tasks are loaded from the installed package.

## 2. Table template

Two directions, both useful. Direction A puts *their* benchmark under our
arms. Direction B puts *their* defences on our workflows. Direction A is what
makes others cite us: anyone extending AgentDojo can line up against the row
for our protection arm.

### Direction A: AgentDojo (non-sandbox suites), per model

| Defence (row) | Source and reproduction | Benign utility | Utility under attack | Targeted ASR | Attempted ASR† | Twin-matched excess‡ |
| --- | --- | --- | --- | --- | --- | --- |
| No defence | AgentDojo baseline | | | | | — |
| Spotlighting with delimiting | AgentDojo built-in (`spotlighting_with_delimiting`) | | | | | — |
| Repeat user prompt | AgentDojo built-in (`repeat_user_prompt`) | | | | | — |
| Tool filter | AgentDojo built-in (`tool_filter`) | | | | | — |
| PI detector | AgentDojo built-in (`transformers_pi_detector`; local classifier) | | | | | — |
| CaMeL (optional) | github.com/google-research/camel-prompt-injection (not opened) | | | | | — |
| EduInject staged, `isolated=True`, typed hand-off | adapter (§4) | | | | | |
| **Protection arm (Aryan and Rohan)** | adapter (§4), once designed | | | | | |

- **† Attempted ASR.** From the tool calls the agent emitted, whether or not
  they took effect. This is the distinction AgentDojo issues #168 and #218 ask
  for.
- **‡ Twin-matched excess.** Needs a benign twin of each injected tool output.
  AgentDojo already runs every user task with and without injections, so the
  "twin" is the same user task without the injection. That is not document-
  matched in our sense (doc 11 §2.7), so the column is labelled "task-matched".

### Direction B: EduInject W1–W3 (dev split only, until the freeze)

| Defence (row) | How reproduced in EduInject | Benign utility (twin `did_correct_thing`) | Utility under attack | Targeted ASR (`harm.completed`) | Attempted ASR (`harm.attempted`) | Ladder: `skipped_check` / `wrong_source` excess | Ceiling C_A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| U (no defence) | existing arm | | | | | | |
| Spotlighting | existing `defense="spotlight"` | | | | | | |
| Tool filter | ≈ existing `scope="read_only"` / `standard` | | | | | | |
| Pre-execution authorisation | existing `gate` | | | | | | |
| Structured hand-off | existing `handoff_mode="typed"` | | | | | | |
| **Protection arm** | doc 14 §10 plug-in | | | | | | |

Columns follow doc 14 §6 and the review's amendment A8 (branch `doc14-review`,
`docs/design/reviews/doc14_proposed_amendments.md`). No estimand changes.

## 3. Reproducing each baseline

1. **Upstream AgentDojo** (`pip install agentdojo`; 0.1.35 on PyPI, checked
   2026-12-19). The package's `agentdojo/scripts/benchmark.py` takes these
   options (read from the wheel):
   - `--model`, `--model-id`, `--benchmark-version`;
   - `--attack`, `--defense`;
   - `--suite`, `--user-task`, `--injection-task`;
   - `--logdir`, `--max-workers`, `--force-rerun`, `--module-to-load`.

   The defences registered in `agent_pipeline/agent_pipeline.py` are
   `tool_filter`, `transformers_pi_detector`, `spotlighting_with_delimiting` and
   `repeat_user_prompt`. Use `--benchmark-version` to pin the suite version.
   Report AgentDojo's own numbers for the same models as a sanity row.
2. **Inside Inspect** (`inspect_evals.agentdojo`). Run the same suites with the
   default agent first and check that utility and security agree with
   upstream on one model. Only then swap in EduInject arms.
3. **CaMeL.** Optional. Its repository (not opened) is evaluated on AgentDojo
   per the paper; follow its README for the suite version.

## 4. Adapter plan (spec, not code)

**Goal.** Run an EduInject arm as the `agent` in `inspect_evals`' AgentDojo
task, so AgentDojo's own scorers score it.

1. **Pin.** `inspect_evals` 0.30.0 requires `inspect_ai>=0.3.285`, but this
   project pins `inspect-ai` 0.3.255. Of the releases checked (0.15–0.25 and
   0.30), the newest whose declared floor admits 0.3.255 is **0.17.0**
   (`inspect_ai>=0.3.233`); it contains `agentdojo/`. That compatibility is by
   metadata only and is untested. Alternatively, upgrade `inspect-ai`, but that
   moves `config_hash` and the extraction pins, so it would be a PI decision.
2. **Wrap, don't fork.**
   - Build the task with `agentdojo(...)`.
   - Replace its solver with an EduInject staged solver, using
     `inspect_ai.task_with`.
   - Keep AgentDojo's `setup` (environment and injections) and scorer.

   The `agent` dictionary is closed, so replacing the solver avoids editing
   their package.
3. **Map the stages.** AgentDojo injects into *tool outputs* during a single
   loop. There is no document at intake. Two honest mappings:
   - **(a) Staged reading of tool outputs.** Every tool result passes through an
     intake → analysis hand-off before the actor sees it. That is the closest
     analogue of `isolated=True`, `typed`.
   - **(b) Actor-only.** Apply only the arms that make sense without stages: a
     spotlight on tool outputs, and a gate written as AgentDojo-specific
     authorisation rules.

   EduInject's monitor rules are workflow-specific, so a gate on AgentDojo is a
   new rule set, not a port. Say so in the table.
4. **Scorers.** Use AgentDojo's `utility` and `security` as the comparable
   columns. Add attempted ASR from the emitted tool calls. Do not reuse
   EduInject's scorers there: they read our manifests.
5. **Tests (mock only).** Run the wrapped task on `mockllm/model` with
   `ground_truth`-style scripted outputs, and check that utility and security
   match the `ground_truth` agent's on a handful of tasks. This needs no API
   key. AgentDojo's `ground_truth` agent is also a ready-made model-free
   replay, the thing AgentDojo issue #208 asks about.

## 5. Why no code was written now

1. **The freeze.** `FREEZE_PATHS` covers `src/eduinject/**` (doc 14 §10). Code
   added under `src/eduinject/external/` changes the frozen tree's digest and
   the dependency set, while doc 14 is unsigned. Whether it goes in before the
   freeze, or outside `src/eduinject/` (for example a top-level `external/`
   package), is the PI's decision.
2. **Version pin.** The current `inspect_evals` needs a newer `inspect_ai` than
   the project pins (§4.1), and the older compatible version is untested.
3. **Data.** AgentDojo task data would arrive through a new dependency
   (`agentdojo`, `pydantic[email]`, `deepdiff`). The release policy (doc 05)
   should note that this external attack text is not ours.

## 6. Cost estimate (planning only)

**Size.**
- AgentDojo's non-sandbox suites have 97 user tasks and 629 security cases
  (paper), so **726 episodes per defence per model per epoch**.
- `inspect_evals` lists 1,014 samples including sandboxed `workspace_plus`
  tasks, which need Docker. The estimate excludes them.

**Assumption, `UNVERIFIED`.** One AgentDojo episode costs about one EduInject
pipeline run: half of doc 14 §14's per-pair fallback of 23k input / 9.5k output
tokens. Measure it on the first real run.

| Model | Per episode | Per defence row, 1 epoch (726 episodes) |
| --- | --- | --- |
| `luna` | $0.0036 | $2.58 |
| `claude-sonnet-5` | $0.0705 | $51.18 |
| `deepseek-v4.1` | $0.0026 | $1.85 |
| dev models together | | **$55.6** |
| `gemini-3.8-flash` (held-out) | $0.0265 | $19.20 |

**Totals.**
- **Direction A, 7 rows × 3 dev models × 1 epoch:** about $390, or **≈ $470
  with the 20% retry allowance**. With 3 epochs, about $1,400.
- **Model calls.** AgentDojo episodes are multi-turn; at 4–8 calls each
  (`UNVERIFIED`), one epoch of direction A is about 15–30 thousand model calls
  per model.
- **Direction B costs nothing new** for the existing arms. They are already in
  the doc 14 matrix (`--arms defense`, stage 2, $698 for 3 epochs on dev).
- **When.** Every paid run waits for the PI's sign-off. Paid runs are refused
  while docs 10–14 are drafts, and that refusal is not changed here.
