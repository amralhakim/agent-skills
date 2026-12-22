---
name: tla-verifier
description: On-demand TLA+/TLC formal verification for Solidity, multi-worker concurrency, or payment state machines.
---

# TLA+ / TLC Formal Verifier

Use TLA+ (`tla2tools.jar`) as an **on-demand formal verification layer** before implementing high-stakes concurrent, financial, or stateful systems.

## Activation Boundaries
- **LOAD & RUN ON:**
  - **Smart Contracts & Crypto Finance:** Solidity staking, escrow, reward distribution, or token accounting (before deploying to Base, Polygon, or testnets).
  - **Parallel & Multi-Worker Concurrency:** Multi-worker GPU/CPU rendering (note: single `RTX 3080 Ti 12 GB` on this host — no RTX 3050 attached), concurrent `bansos_offload.py` workers, shared cache/chunk cleanup, or file-lock queues.
  - **Complex State Machines & Payment Flows:** Multi-step orders, escrow, retries, or ledgers prone to race conditions, double-spends, deadlocks, or orphaned files.
- **SKIP ON:** Sequential single-process scripts (`story.py`, basic `bpy` builders, FFmpeg encodes), frontend UI/CSS styling, or quick text/config edits.

## 4-Step Verification Workflow

1. **Model First (`specs/<feature>.tla` & `specs/<feature>.cfg`)**
   - Define state variables, `Init`, allowed transitions (`Next`), and safety/liveness invariants (`TypeOK`, `NoNegativeBalance`, `NoSharedChunkDeletion`, `NoDoubleSpend`, `ConservationOfFunds`) **before** writing production code.
   - *Optional Offload:* Draft initial `.tla` + `.cfg` boilerplate via `bansos_offload.py` (`claude-opus-5.5` or `qwen4-max`), then audit and run `tlc2.TLC` locally yourself.

2. **Bound the State Space**
   - Keep model constants minimal (`2–3` users/workers, small token/chunk counts like `MaxTokens = 4`, `MaxChunks = 3`) so `TLC` explores all reachable states in **under 30–60 seconds** instead of hitting state explosion.
   - Add a `StateConstraint` in `.cfg` if counters or retries can grow unbounded.

3. **Run TLC & Fix Counterexamples**
   - Run locally:
     ```powershell
     java -XX:+UseParallelGC -cp "$env:USERPROFILE\.tools\tla\tla2tools.jar" tlc2.TLC -workers auto specs/<feature>.tla
     ```
   - If TLC prints an invariant violation, property failure, or deadlock trace, fix the design flaw in the `.tla` model first and re-run until TLC finishes with **0 errors**.

4. **Spec-to-Code Parity Audit**
   - Implement the real Solidity/Python/TypeScript code directly from the verified transitions.
   - Explicitly audit that **every guard condition** in `Next` (atomicity, lock acquisition, balance checks, reentrancy/state-transition guards) exists in the production code.
   - For Solidity contracts, pair the verified TLA+ spec with Foundry fuzz and invariant tests (`forge test`).

## Templates
See [references/patterns.md](references/patterns.md) for copy-ready `.tla` + `.cfg` templates covering ERC-20 Staking/Escrow conservation of funds and Multi-Worker Shared Cache / GPU Render lease locking.
