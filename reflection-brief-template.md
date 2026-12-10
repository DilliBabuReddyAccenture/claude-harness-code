# Reflection Brief — Harness Engineering Capstone

**Name:** BANDI DILLI BABU REDDY
**Date:** 10 DECEMBER 2026

## Environment

- **Model(s):** `claude-haiku-5-5` was used for System 1 as documented in `summary.md`. System 4 used the recorded-response client and executed without any live model calls.
- **OS / Python:** Linux with Python 3.13.0, confirmed by all four `pytest` execution headers.
- **Approx. API spend:** System 1 incurred approximately **$0.1181** for the 8-claim execution recorded in `summary.md`. System 2's compression operations consumed approximately **12,334+347** and **11,475+503** input/output tokens for the refund and subscription summaries recorded in `budget.json`. System 4 executed entirely offline using `--recorded-response`, resulting in **$0 API spend**.

---

## Part 1 — Per-system

### System 1 — Agentic loop

### 1. Loop control.

→ The trace for `claim_01_kitchen_fire` shows the stop sequence: **Turn 1 = `tool_use`**, **Turn 2 = `tool_use`**, and **Turn 3 = `end_turn`**. The continue-versus-stop decision is implemented in `claims_intake/loop.py` inside the `run()` function. After each `client.messages.create(...)` call, the code checks the returned `stop_reason`; `end_turn` immediately returns a `FinalState(...)`, while `tool_use` appends the tool results and continues the `while True:` loop. The trace artifact for `claim_01_kitchen_fire` confirms that loop termination is driven entirely by the model's stop reason rather than a fixed turn limit.

### 2. Anti-pattern.

→ The test `test_antipatterns.py::test_no_integer_literal_iteration_cap_in_loop` verifies that the agent loop does not use a hardcoded iteration limit such as `for turn in range(3)` or `while count < 3` as its termination mechanism. If such a cap existed, claims like `claim_02_stolen_bike` and `claim_03_water_damage`, which required **5 turns** to complete, would have terminated before reaching `classify_claim` or `route_to_adjuster`. The claim traces show both cases required additional tool interactions before reaching `end_turn`. This demonstrates why stop-reason-based termination is more reliable than a fixed loop count.

### 3. Tool design.

→ The tools `route_to_adjuster` and `escalate_to_human` have overlapping inputs because both contain a summary of the same claim and are designated as terminal actions. Misrouting is prevented through their descriptions: `route_to_adjuster` requires classification confidence **≥ 0.6**, whereas `escalate_to_human` is reserved for confidence **< 0.6** or situations that cannot be routed safely. Since `classify_claim` records a single confidence value, there is no ambiguous middle state. Additionally, `_t_lookup_policy` returns a structured error object containing fields such as `"is_retryable": false` instead of a plain error string. This allows the agent to understand that retrying the same call is pointless and that user clarification or escalation is required.

### 4. Your numbers.

→ The summary entry for `claim_01_kitchen_fire` reports **3 turns**, **9,494 input tokens**, **566 output tokens**, an estimated cost of **$0.0123**, and **5.9 seconds** of runtime. By comparison, `claim_03_water_damage` required **5 turns**, cost **$0.0207**, and took **11.8 seconds**. The additional expense came from one `request_clarification` cycle (`clarifications_asked: 1`), which added another full interaction round. This illustrates how ambiguity increases both runtime and token usage even when the overall claim size remains similar.

---

### System 2 — Context strategy

### 5. The reduction.

→ According to `budget.json`, token usage decreased from **38,708 tokens** in the baseline context to **16,851 tokens** in the assembled context, representing a **56.47% reduction**. The largest section was `active` with **15,789 tokens**, while `case_facts`, `resolved_refund`, and `resolved_subscription` contained 204, 360, and 516 tokens respectively. The active section dominates because it remains uncompressed and is placed closest to the next model response. Preserving it verbatim prevents loss of conversational detail that the model still needs for ongoing reasoning.

### 6. Summarize vs preserve.

→ The summarization rule is enforced in `compressor.py::summarize_segment`, which only accepts segments whose status is `resolved`. As a result, resolved sections were compressed to **360 tokens** (`resolved_refund`) and **516 tokens** (`resolved_subscription`). Meanwhile, the active segment remained unchanged at **15,789 tokens** because it still contains information required for future reasoning. Therefore, resolved discussions are summarized, while active conversations remain byte-exact.

### 7. Facts block.

→ Comparing `eval.jsonl` and `eval_control.jsonl`, the regression occurred on **Question 6**, which asked for the structured status of the payment-method update issue. The expected value was `in_progress`. The full evaluation correctly returned `payment_update_status: in_progress`, while the control version incorrectly claimed that no structured status token existed. Since the only difference was removal of the `case_facts` block, the result proves that the persistent facts section is essential for reliably preserving structured metadata.

---

### System 3 — Claude Code config

### 8. Path-scoped rules.

→ The file `.claude/rules/tests.md` contains the following path-scoped configuration:

```yaml
paths:
  - "**/*.test.tsx"
  - "**/*.test.ts"
```

This approach is better than directory-level `CLAUDE.md` files because test files exist across multiple locations such as `src/components/`, `src/pages/`, `src/api/`, and `src/db/`. A single glob-based rule automatically applies wherever matching files appear, eliminating duplication. The behavior is validated by `test_ac_02_06_test_file_matches_react_and_tests`, which confirms a test file can simultaneously inherit both React and testing rules.

### 9. Forked skill.

→ The deploy-check skill contains:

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

Running in forked mode isolates verbose outputs such as git status, diff parsing, and file enumeration from the primary conversation context. The read-only allowlist prevents the skill from deploying, pushing, or modifying files. Without `context: fork`, large amounts of raw diagnostic output would pollute the main session. Without the allowlist, future modifications could unintentionally grant write capabilities to what is intended to be a verification-only workflow.

### 10. Scope.

→ The validator reported **OK (exit code 0)**, confirming that configuration scoping resolved correctly. A project-level example is `./CLAUDE.md` together with files in `.claude/rules/` such as `react.md`, `api.md`, and `tests.md`, all of which are committed and shared with the team. A user-level example is `~/.claude/skills/deploy-check-strict/`, which exists only on an individual machine and is not committed to the repository. This separation allows shared team standards while preserving personal customizations.

---

### System 4 — Orchestration

### 11. Push work down.

→ The shift execution reported **"shift C: 0 new defects"**, even though the warm tier contained **40 total defect records** in `fixtures/defects.json`. The indexed query responsible for filtering is `WarmStore.defects_since()` in `shift_monitor/warm.py`, which executes:

```sql
SELECT * FROM defects
WHERE ts > ?
ORDER BY ts DESC
LIMIT ?
```

Because filtering occurs inside SQLite before prompt construction, the model receives only relevant records. The test `test_gather_new_defects_has_no_python_side_filtering` confirms that there is no additional application-side filtering logic. Consequently, the model never processes the entire historical defect dataset.

### 12. Crash recovery.

→ The file `recovery.py` defines `STALE_RESUME_THRESHOLD_MINUTES = 30`. The `decide()` function returns `"resume"` when unfinished work exists and the latest step occurred within thirty minutes; otherwise it returns `"fresh"`. Boundary behavior is validated by `test_recovery_decide_truth_table[30-False-resume]` and `[31-False-fresh]`. A fresh execution with an injected summary is often more reliable because operational conditions may have changed since the original run, making old intermediate reasoning stale while preserving the underlying findings.

### 13. Small state.

→ The file `data/hot_state.json` measured **643 bytes**, well below the target budget of approximately 5 KB. Since `shift_monitor` executes once every shift indefinitely, this state file will be loaded and saved for every future run. The safeguard tested by `test_hotstate_rejects_more_than_20_hashes` ensures that historical defect hashes do not grow without bound. Maintaining a near-constant state size keeps execution cost, prompt size, and performance stable over time.

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

### 14. Three layers.

→ **Model:** `claims_intake/tools.py` and its `TOOL_SCHEMAS`, including the schema definition for `classify_claim`, define the actions and structured outputs available to Claude.

→ **Harness:** `claims_intake/loop.py::run()` controls the stop-reason-driven execution cycle, tool handling, and termination logic.

→ **Orchestration:** `shift_monitor/recovery.py`, `manifest.py`, and `fork.py` manage session-level behavior such as recovery, fork-and-merge workflows, and persistent state across multiple executions.

### 15. Deterministic vs prompt.

→ A deterministic behavior appears in System 3, where the deploy-check skill's `allowed-tools` configuration prevents any file modifications or deployments regardless of model output. Similarly, System 4's `test_hotstate_rejects_more_than_20_hashes` enforces a hard state-size boundary. In contrast, System 1's confidence threshold of **0.6** for routing versus escalation is controlled by tool descriptions rather than enforced directly in code. Deterministic controls are appropriate when failure has significant operational consequences, while prompt guidance is more suitable for judgment-based decisions involving uncertain or ambiguous information.

### 16. Context, two faces.

→ System 2 reduces context within a single session by compressing historical segments, lowering token usage from **38,708** to **16,851 tokens** while preserving the active section at **15,789 tokens**. System 4 addresses context across separate executions by filtering records through `WarmStore.defects_since()` and persisting only **643 bytes** of state in `hot_state.json`. Both systems follow the same principle: prevent the model from revisiting unnecessary information. However, System 2 achieves this through summarization, whereas System 4 relies on source-level filtering and minimal state persistence.

### 17. Reliability you can't see in one run.

→ The tests `test_recovery_decide_truth_table[30-False-resume]` and `[31-False-fresh]` verify behavior exactly at the recovery boundary. A normal successful execution would never demonstrate whether the transition from resume to fresh starts works correctly at minute 31. Likewise, `test_hotstate_rejects_more_than_20_hashes` validates an edge case that may not appear in routine operation. These tests matter before deployment because production systems eventually encounter boundary conditions that are easy to miss during ordinary runs.

### 18. Blast radius.

→ System 3 provides a clear example of controlled blast radius. The deploy-check skill is restricted to read-only operations such as `Read`, `Grep`, `Glob`, `git status`, `git diff`, and `gh pr checks`. If the skill behaves incorrectly, the worst-case outcome is an inaccurate recommendation that a human accepts. The kill switch is the `allowed-tools` configuration itself; removing permissions or disabling the skill immediately eliminates its capabilities because enforcement occurs before any tool call can execute.

---

## Part 3 — Honest assessment

### 19. What broke.

→ The initial environment failed because `httpx>=0.28` removed support for the `proxies` argument expected by `anthropic==0.39.0`. The resulting error was:

```text
TypeError: Client.__init__() got an unexpected keyword argument 'proxies'
```

inside `client.py::make_client()`. The issue was resolved by pinning `httpx==0.27.2` and `httpcore==1.0.5`. A second issue occurred in System 2 because `anthropic==0.39.0` lacked the `messages.count_tokens` API, requiring installation of `anthropic==0.69.0` for that environment.

### 20. What you'd change.

→ I would explicitly pin dependency versions, especially `httpx` and `httpcore`, within each system's `pyproject.toml` or provide lockfiles for every environment. The failures involving the `proxies` argument and `count_tokens` API were caused by dependency mismatches rather than application logic. These issues required debugging across multiple virtual environments before compatible versions were identified. Strong version pinning would improve reproducibility and reduce maintenance effort while preventing future compatibility regressions.
