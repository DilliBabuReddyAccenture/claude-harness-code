# Reflection Brief: Harness Engineering Capstone

**Name:** BANDI DILLI BABU REDDY  
**Date:** 14 December 2026

## Environment

- **Model(s):** `claude-haiku-5-5` (run summary).
- **OS / Python:** Linux; Python 3.13.18; pytest 8.4.2 (shown in `system2/pytest_system2.log`, `system3/pytest_system3.log`, and `system4/pytest_system4.log`).
- **Approx. API spend:** $0.0218 USD estimated total for 8 fixtures (run summary dated `20261210_103503`).

---

## Part 1: Per-system

### System 1: Agentic loop

#### 1. Loop control

**Question:** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.

**Answer:** In my kitchen-fire trace (`claim_01_kitchen_fire.jsonl`), the stop-reason sequence is **`tool_use → tool_use → tool_use → end_turn`**. The control-flow decision is implemented in **`claims_intake/loop.py`, function `run()`**. It continues the loop only for `tool_use` (executes the requested tools, appends their results, and asks the model again), returns the final state for `end_turn`, and raises `UnexpectedStopReason` for any other value. This makes the API's `stop_reason`, rather than the assistant's natural-language text, the authoritative termination signal.

#### 2. Anti-pattern

**Question:** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?

**Answer:** One audited anti-pattern is **text-content completion checking**: stopping because the assistant response looks finished, instead of checking `response.stop_reason == "end_turn"`. The related AST audit also guards against natural-language termination such as `"done" in text` and a fixed integer turn cap as the primary stop mechanism. If the kitchen-fire loop used text inspection, an ordinary explanatory phrase could terminate the run before its remaining tool calls, or a response that says it is done could be mistaken for a real terminal response. The audit lives in System 1's `tests/test_antipatterns.py` and inspects `claims_intake/loop.py`.

#### 3. Tool design

**Question:** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?

**Answer:** `classify_claim` and `route_to_adjuster` both carry a claim category (`claim_type` versus `queue`), but their descriptions separate their jobs: `classify_claim` commits to the model's classification with confidence and rationale after gathering facts, while `route_to_adjuster` is a terminal action that sends a concise claim summary to the selected queue. Their descriptions also specify when to call each tool and the confidence/terminal conditions, reducing the chance that a classification is mistaken for routing. In `claims_intake/tools.py`, `_err()` serializes `is_error`, `error_category`, `is_retryable`, and `message`; for example, an unknown policy returns a permanent, non-retryable error (`policy_id ... not found`). That structure lets the model distinguish a bad input/not-found condition from a transient failure and decide whether correcting the input or retrying is appropriate, instead of guessing from an unstructured string.

#### 4. Your numbers

**Question:** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?

**Answer:** In my run `20261210_103503`, `claim_06_low_confidence_escalation` took **7 turns**, asked **1 clarification**, escalated, and cost an estimated **$0.0051 USD**. The README's expected end-to-end sample processes 8 fixtures (7 routed, 1 escalated) at approximately **$0.05**; my run processed the same 8 fixtures with the same overall outcome split, at **$0.0218** total. That is approximately **56.4% lower** than the README estimate. These are estimated API costs, so the difference should be treated as an observed run comparison, not a guaranteed saving. One behavioral difference is that the README says `claim_03_water_damage` routes after a clarification, whereas my summary records 0 clarifications for claim 03 and 1 for claim 06. `claim_01_kitchen_fire` took 4 turns and cost **$0.0025** in my run.

### System 2: Context strategy

#### 5. The reduction

**Question:** From `system2/budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?

**Answer:** `system2/budget.json` reports **52,347 baseline tokens**, **22,696 assembled tokens**, and a **56.64% reduction**. The `active` section dominates at **21,374 tokens**, compared with `case_facts` at 270, `resolved_refund` at 557, and `resolved_subscription` at 516. The active segment should remain verbatim because it represents the current/live conversation state; rewriting it risks changing exact facts, wording, or status values needed to answer current questions. The exact-byte preservation requirement is also covered by `test_assembled_context_active_segment_byte_exact` in `system2/pytest_system2.log`.

#### 6. Summarize vs preserve

**Question:** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.

**Answer:** The rule demonstrated by `system2/budget.json` is to compress resolved historical segments while preserving the active segment byte-for-byte. The resolved refund and subscription sections are only **557** and **516** tokens after compression, while the active section remains **21,374** tokens; the extracted case-facts block is **270** tokens. The compression records show refund input/output of **16,357/1,024 tokens** and subscription input/output of **15,836/802 tokens**. `system2/pytest_system2.log` confirms the active segment is not compressed (`test_summarize_segment_refuses_to_compress_the_active_segment`) and remains byte-exact after assembly.

#### 7. Facts block

**Question:** Compare `system2/eval.jsonl` to `system2/eval_control.jsonl`. Which question regressed, and what does that prove?

**Answer:** **Q6** regressed in `system2/eval_control.jsonl`: its `model_answer` is empty and `passed` is `false`. In `system2/eval.jsonl`, Q6 passes with the exact structured token `payment_update_status: in_progress`. The screenshot's evaluation output also reports **6/6 passed** for the facts-injected evaluation and **1/2 control questions regressed**. This demonstrates that injecting a compact, structured facts block can preserve an exact status value that the control context/answer failed to return; it also shows why exact-token evaluation matters rather than accepting a paraphrase.

### System 3: Claude Code config

#### 8. Path-scoped rules

**Question:** Quote the glob frontmatter from one rule file. Why is it better than a directory-level `CLAUDE.md` for cross-cutting conventions?

**Answer:** `.claude/rules/tests.md` begins with this glob frontmatter:

```yaml
paths:
  - "**/*.test.tsx"
  - "**/*.test.ts"
```

This makes the testing conventions apply to test files throughout the repository, including co-located tests in different feature directories. A directory-level `CLAUDE.md` would scope guidance to one directory subtree and could miss test files elsewhere. `pytest_system3.log` confirms the intended matching behavior: a test file matches both applicable React and test rules, while API and React files match their own rules.

#### 9. Forked skill

**Question:** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?

**Answer:** `.claude/skills/deploy-check/SKILL.md` declares:

```yaml
context: fork
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(git status:*)
  - Bash(git diff:*)
  - Bash(git log:*)
  - Bash(git rev-parse:*)
  - Bash(git ls-files:*)
  - Bash(gh pr view:*)
  - Bash(gh pr checks:*)
```

The fork keeps verbose repository discovery and diff output out of the main session, returning only the concise deployment verdict. The read-only allowlist prevents the check from changing files, pushing, or deploying. Without the fork, intermediate output would consume the main conversation context; without the read-only restriction, a validation skill could have an unnecessarily large mutation/deployment blast radius. `pytest_system3.log` shows the fork and read-only allowlist checks passed.

#### 10. Scope

**Question:** From the validator output: project-level vs user-level scope. Give one example of each from this config.

**Answer:** `validator_output.txt` contains `OK`, indicating the configuration validator completed successfully. The project-level example is the root `CLAUDE.md` and shared `.claude/rules/` / `.claude/standards/` files, which are version-controlled for the team. A user-level example is `~/.claude/CLAUDE.md` (or a personal command/skill under `~/.claude/`), which remains on an individual's machine and is not shared through repository version control. This distinction is explicitly documented in the uploaded `CLAUDE.md`.

### System 4: Orchestration

#### 11. Push work down

**Question:** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?

**Answer:** I seeded `data/warm.sqlite` from `fixtures/defects.json`; the command printed **Total defects: 40**. I then ran Shift C with `--since 2026-04-01T00:00:00Z` and the recorded response fixture. The saved terminal log `system4_filtered_run.log` records `run_shift done: shift=C new=17` and `shift C: 17 new defects`. The indexed query is `WarmStore.defects_since()` in `shift_monitor/warm.py`:

```sql
SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?;
```

It is supported by `idx_defects_ts` (with `idx_defects_shift_ts` also defined for shift/time access). `shift_monitor/pipeline.py` calls this through `gather_new_defects()` and passes only the selected subset into prompt construction. Thus, the model receives the filtered set of 17 qualifying records rather than the entire 40-record warm history; filtering and limiting happen in SQLite before the prompt is assembled. The corrected evidence bundle contains the resulting `system4/evidence-hot-state.json` (965 bytes) and `system4/evidence-scratchpad.jsonl`.

#### 12. Crash recovery

**Question:** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?

**Answer:** `shift_monitor/recovery.py`, function `decide()`, uses `STALE_RESUME_THRESHOLD_MINUTES = 30`. It returns `fresh` when there are no recorded steps or the manifest is already complete; for an incomplete manifest it resumes when the latest step is no more than 30 minutes old, and starts fresh when it is older. `pytest_system4.log` covers the boundary: 30 minutes resumes, 31 minutes starts fresh, and an empty manifest starts fresh. A fresh invocation with the prior findings injected as a summary avoids relying on stale or partially written conversational state while retaining the important conclusions.

**Fork isolation:** `shift_monitor/fork.py` implements `fork_for_hypothesis()` by copying the base `hot_state.json` into a hypothesis-specific directory. Each hypothesis writes to its own `scratchpad.jsonl`, so parallel investigations do not mutate the main state or each other's notes. `merge_findings()` reads those fork scratchpads and appends each finding to the main scratchpad; it does not rewrite the main file. The isolation behavior is covered by `test_fork_for_hypothesis_copies_state_without_mutating_base`, `test_two_forks_produce_independent_scratchpads`, and `test_merge_findings_appends_without_rewriting_existing` in `pytest_system4.log`.

#### 13. Small state

**Question:** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?

**Answer:** In the verified 14 December Shift C run, `wc -c evidence-hot-state.json` reported **965 bytes** in the System 4 evidence folder. This is the run-specific evidence snapshot; the earlier `hot_state_size.txt` artifact records a different baseline file at 643 bytes, so the two values refer to different snapshots and should not be conflated. A bounded hot-state file keeps each shift invocation predictable, limits the amount of state read or rewritten, and prevents indefinitely accumulating context. `pytest_system4.log` separately verifies the hot-state size budget, rejection of more than 20 hashes, and atomic writes.

---

## Part 2: Synthesis

#### 14. Three layers

**Question:** Point to a file/artifact for each layer and justify.

**Answer:**

- **Model:** The model is `claude-haiku-5-5`, whose reasoning is guided by `claims_intake/system_prompt.py` and the `TOOL_SCHEMAS` in `claims_intake/tools.py`. For example, `classify_claim` has an enum-constrained `input_schema` that defines the structured actions Claude may request. The model's decisions are visible in `claim_01_kitchen_fire.jsonl`, but the reasoning itself is not implemented in the Python loop.
- **Harness:** `claims_intake/loop.py`, particularly `run()`, implements the `stop_reason`-driven agentic loop. It executes tool requests, feeds tool results back to the model, applies execution controls, and determines whether to continue (`tool_use`), finish (`end_turn`), or raise an error for unexpected termination. This is the deterministic control layer surrounding a single model interaction sequence.
- **Orchestration:** `shift_monitor/recovery.py`, `shift_monitor/manifest.py`, `shift_monitor/fork.py`, `shift_monitor/pipeline.py`, and `shift_monitor/warm.py` handle concerns spanning invocations: crash recovery, recorded progress, isolated hypothesis investigations, merging findings, and warm-tier filtering. These mechanisms coordinate work across shifts rather than controlling one model/tool loop.

#### 15. Deterministic vs prompt

**Question:** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?

**Answer:** A deterministic boundary is the `stop_reason` triage in `claims_intake/loop.py`: `tool_use` continues, `end_turn` returns, and unexpected values raise. Another is the read-only allowlist in `.claude/skills/deploy-check/SKILL.md`, validated by `pytest_system3.log`. Prompt-guided behavior is the quality-analysis instruction assembled by `shift_monitor/invocation.py` (`rich()`), which guides the model in interpreting new defects and writing a shift summary. Use code for invariants and safety boundaries that must be enforced exactly; use prompts for domain interpretation and language generation where the model needs to weigh evidence.

#### 16. Context, two faces

**Question:** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism: how?

**Answer:** System 2 reduces an intra-session context from **52,347 to 22,696 tokens (56.64%)**, while preserving the active segment at **21,374 tokens** (`system2/budget.json`). System 4 controls cross-session state with a **965-byte** evidence hot-state snapshot from the 14 December run (`system4/evidence-hot-state.json`) and a **30-minute** recovery threshold (`pytest_system4.log`). Both systems keep the model's working context bounded and preserve high-value information; System 2 does it by compressing resolved conversation sections, while System 4 does it by tiering state, querying only recent/new records, and deciding whether to resume or rebuild after interruption.

#### 17. Reliability you can't see in one run

**Question:** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?

**Answer:** `pytest_system4.log` tests crash-recovery boundaries at 30 and 31 minutes, plus recovery from an empty manifest. A single successful shift run would not reveal whether the system behaves correctly after a crash or a long interruption. This matters before shipping because stale state can silently omit or duplicate defect analysis across shifts. The test suite's explicit truth-table cases make that boundary behavior repeatable rather than relying on a lucky live run.

#### 18. Blast radius

**Question:** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.

**Answer:** For System 4, a bad orchestration decision could omit defects from a shift summary, repeat old findings, or carry stale state into a new shift; downstream operators could then make an incorrect quality decision. The risk is bounded by the indexed/limited defect query, the prompt-size test (under 4,000 characters), hot-state size/hash limits, and atomic state writes in `pytest_system4.log`. The operational kill switch is to stop invoking the shift runner and fall back to a manual review of the warm/cold records while preserving the existing state files for investigation. The uploaded artifacts do not show a dedicated automated kill-switch command, so this is the safe operational response rather than a claimed built-in feature.

---

## Part 3: Honest assessment

#### 19. What broke

**Question:** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)

**Answer:** My first System 4 shift run reported **0 new defects** because the CLI's default `--since` value was later than the timestamps in the fixture dataset. The warm store itself was populated, but the default time filter excluded the fixture rows; this is why the earlier `shift_run_output.txt` showed `shift C: 0 new defects`. I fixed it by passing the explicit earlier cutoff, `--since 2026-04-01T00:00:00Z`, to `run-shift`. The corrected run then reported **17 new defects** from the 40-record warm store, as captured in `system4_filtered_run.log`. The test logs now show all four suites passing: **30 tests (System 1), 30 (System 2), 35 (System 3), and 33 (System 4)**.

#### 20. What you'd change

**Question:** One architectural decision you'd make differently, grounded in what you observed.

**Answer:** I would add a single machine-readable run manifest that links each claim/shift result to its trace, test run, context-budget report, and source revision. The supplied run summary `20261210_103503` gives useful per-claim cost and turn counts, while the separate `system2/budget.json`, pytest logs, and orchestration artifacts hold other parts of the evidence. A machine-readable manifest would simplify comparisons against README baselines, connect individual decisions to their supporting evidence, and make the complete execution history easier to audit.

---

## Evidence Index

This index maps the reflection's claims to the run artifacts. File names are shown as they appear in the project or in the supplied evidence bundle.

### System 1: Claims Intake Agent

| Reflection claims | Supporting evidence | What it supports |
|---|---|---|
| Q1, Q2, Q3, Q15 | `system1/claim_01_kitchen_fire.jsonl`; `claims_intake/loop.py`; `claims_intake/tools.py`; `claims_intake/system_prompt.py` | Observed stop-reason/tool-use sequence, loop termination behavior, tool dispatch, and prompt-guided claim handling. |
| Q4, Q19 | `system1/summary.md` (run `20261210_103503`); System 1 README, Exercise 3 section | Actual eight-claim outcomes, per-claim turns/costs, total estimated cost ($0.0218), and comparison with the README baseline (7 routed, 1 escalated; approximately $0.05). |
| Q19 | `system1/pytest_system1.log` | System 1 test-suite result: 30 passed in 5.23s. |

### System 2: Long-Conversation Context Strategy

| Reflection claims | Supporting evidence | What it supports |
|---|---|---|
| Q5, Q16 | `system2/budget.json` | Baseline and assembled token counts (52,347 and 22,696), 56.64% reduction, section counts, and compression API token counts. |
| Q6, Q7 | `system2/eval.jsonl`; `system2/eval_control.jsonl` | Six-question compressed-context evaluation and the stripped-facts control comparison, including the observed regression. |
| Q14, Q19 | `system2/pytest_system2.log` | System 2 implementation/test validation; 30 tests passed. |

### System 3: Claude Code Monorepo Configuration

| Reflection claims | Supporting evidence | What it supports |
|---|---|---|
| Q8, Q10, Q14 | `system3/CLAUDE.md`; `system3/claude_dir_structure.txt`; `system3/evidence_rule_api.md`; `system3/evidence_rule_claude.md`; `system3/evidence_rule_react.md`; `system3/evidence_rule_review.md`; `system3/evidence_rule_skill.md`; `system3/evidence_rule_tests.md` | Project/user configuration hierarchy, shared standards, repository layout, and path-scoped API/React/test rules. |
| Q9, Q14, Q15 | `system3/evidence_rule_skill.md`; `system3/evidence_rule_review.md`; `system3/ok_output.png` | Forked deploy-check skill, read-only allowed-tools list, review command, and deterministic permission boundaries. |
| Q19 | `system3/validator_output.txt`; `system3/pytest_system3.log` | Validator output and 35 passing tests. |

### System 4: Multi-Shift Quality Monitoring

| Reflection claims | Supporting evidence | What it supports |
|---|---|---|
| Q11, Q12, Q14, Q15 | `shift_monitor/warm.py`; `shift_monitor/pipeline.py`; `shift_monitor/recovery.py`; `shift_monitor/manifest.py`; `shift_monitor/fork.py` | Timestamp-filtered SQL query and indexes, pipeline selection, recovery/manifest decisions, and isolated hypothesis forks. |
| Q13, Q16 | `system4/evidence-hot-state.json`; `system4/hot_state_size.txt` | Hot-state snapshot and its recorded size (965 bytes for the corrected run). |
| Q12, Q17, Q18, Q19 | `system4/pytest_system4.log` | Recovery-boundary, empty-manifest, fork-isolation, and other System 4 tests; 33 tests passed. |
| Q11, Q19 | `system4/system4_filtered_run.log`; `system4/evidence-scratchpad.jsonl`; `system4/shift_run_output.txt` | Corrected Shift C run using `--since 2026-04-01T00:00:00Z`, 17 new defects from the 40-record warm store, and the recorded finding. Use `system4_filtered_run.log` as the authoritative corrected-run log. |
