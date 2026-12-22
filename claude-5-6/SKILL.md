---
name: claude-5-6
description: "Prompting, API migration, and effort-tuning playbook for Claude Opus 5.6 and Claude Sonnet 5.6."
metadata:
  opencode/autoinvoke: false
---
# Claude 5.6 Playbook (Opus 5.6 & Sonnet 5.6)

Use when prompting, migrating to, or building agentic/API workflows on `claude-opus-5-6` or `claude-sonnet-5-6`.

## 1. Model Selection & Pricing

| Model ID | Best For | Pricing (Input / Output per MTok) | Context / Max Output | Default Effort |
| :--- | :--- | :--- | :--- | :--- |
| `claude-opus-5-6` | Multi-hour agentic coding, large refactors, systems engineering, deep research, computer use | `$4.00 / $20.00` | `1M / 128K` | `medium` |
| `claude-sonnet-5-6` | High-volume production, balanced speed/intelligence, everyday coding & writing (Free plan default) | `$2.00 / $10.00` | `1M / 128K` | `medium` |

- Unchanged token prices vs. 5.5 predecessors.
- Available on Claude API, Amazon Bedrock, Google Cloud (Vertex AI / Anthropic-managed), and Microsoft Foundry.
- **Data retention:** `claude-opus-5-6` requires 30-day data retention by default unless provisioned for Zero Data Retention (ZDR); otherwise requests return `HTTP 400`.

## 2. Prompting Rules (5.6-Specific)

1. **Goal-oriented, not micro-managed.** Give the complete objective plus a concrete verification check (test, metric, schema, or acceptance bar). Do not spell out rigid step-by-step recipes that constrain native adaptive reasoning.
2. **Scope tests explicitly.** 5.6 reads deeper and verifies more conscientiously than 5.5, which can cause redundant test runs in coding loops. Put this rule in your system prompt or `CLAUDE.md`:
   > Run tests for what you changed, once. Run the full suite once at the end. Do not benchmark or re-run passing tests unless explicitly requested.
3. **Attach visuals directly.** Pass screenshots, wireframes, charts, or UI sketches as native image blocks instead of describing layouts in text. 5.6 has major upgrades in spatial reasoning, dense chart reading, and 3D Artifact builds.
4. **Two-pass complex work.** For large documents, UIs, or architecture plans, draft/scaffold in turn 1 and run a targeted critique/polish pass in turn 2.
5. **Calibrate long-running runs.** Provide a loose scope/time hint (e.g., thorough review cycle vs. quick patch) so adaptive thinking allocates depth proportionally.

## 3. Effort Levels & Adaptive Thinking

- Thinking is **always-on** on both `claude-opus-5-6` and `claude-sonnet-5-6`.
- Valid `output_config.effort` tiers: `low`, `medium`, `high`, `xhigh`, `max`.
- **Critical migration gotcha:** `claude-sonnet-5-5` defaulted to `high`. `claude-sonnet-5-6` defaults to **`medium`**. Never do a blind model-ID swap—explicitly set `output_config: { "effort": "..." }`:
  - `low` / `medium`: Routine edits, classification, high-throughput pipelines, or Opus 5.6 tasks where 5.5 previously needed `high`.
  - `high`: Parity with Sonnet 5.5 default behavior; multi-file feature work and debugging.
  - `xhigh` / `max`: Hard architectural decisions, ambiguous root-cause analysis, complex proofs/migrations.

```json
{
  "model": "claude-sonnet-5-6",
  "max_tokens": 16384,
  "output_config": { "effort": "high" },
  "messages": [{ "role": "user", "content": "..." }]
}
```

## 4. Breaking API Changes & Migration Checklist

Before swapping `*-5-5` to `*-5-6` in production:

- [ ] **Remove disabled-thinking flags.** Passing `thinking: false` or attempting to disable thinking returns **`HTTP 400`**.
- [ ] **Explicitly set `output_config.effort`.** Do not rely on implicit defaults (especially when upgrading from `claude-sonnet-5-5`).
- [ ] **Update streaming thinking UI.** Thinking summaries arrive *after* reasoning concludes rather than streaming live chunks concurrently. Show a separate progress indicator while reasoning runs.
- [ ] **Keep history immutable.** Do not mutate system prompts, tool definitions, or historical message turns mid-stream (`HTTP 400`).
- [ ] **Account for Opus 5.6 prompt-cache offset.** Opus 5.6 injects a short, unbilled system note about writing speed, shifting exact token counts near cache boundaries.
- [ ] **Handle `max_tokens` for large outputs.** Both models support up to `128K` output tokens; raise `max_tokens` where long code/doc generation previously truncated.
- [ ] **Check safety fallback behavior.** Prompts triggering safeguards for biology, advanced cybersecurity, cryptography, or restricted AI pretraining may automatically route/fallback to older models (`Claude Opus 5` / `Claude Sonnet 5.5`). Log the returned `model` field if downstream parsing depends on exact model behavior.
- [ ] **Verify ZDR eligibility** before deploying `claude-opus-5-6` in zero-retention environments.
