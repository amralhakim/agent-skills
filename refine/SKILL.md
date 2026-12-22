---
name: refine
description: "MANDATORY on '/refine' prompt expansion and execution."
metadata:
  opencode/autoinvoke: false
---
# /refine Protocol (Auto-Expanding Autonomous Execution Skill)
Triggered whenever user appends or includes `/refine` with request (e.g., `"yo bro make me this game and that /refine"`).
## Core Principle: Zero Friction, Direct Execution
Never make user copy-paste generated prompt back to you. When user says `/refine`, YOU (agent) receive refined prompt internally and execute it immediately.
Video tasks: load the matching active video skill (`in-this-town-studio`, `3d-physics-loop`, `3d-scale-comparison`, `story-loop-overlay`, `zackd-3d-explainer`, or `master-video-studio`); do not improvise.
## Operational Workflow
1. Extract & Strip Intent:
- Strip `/refine` from user's message.
- Extract core shorthand concept, feature, game, bot, or application.
2. Internal Architectural Refinement: Internally synthesize request into 4 rigorous engineering pillars:
- Pillar 1: Objective & Role (Senior domain architect persona, end-to-end deliverable).
- Pillar 2: Technical Architecture & Stack (Vetted runtime, modular folder layout, explicit data schemas).
- Pillar 3: Negative Constraints & Trust Boundaries (Strict bans, input sanitization, zero memory leaks, anti-patterns).
- Pillar 4: Verification Gate (Exact build, lint, and test commands to prove correctness).
3. Autonomous Execution (DO NOT STOP):
- Present compact 1-paragraph summary of refined engineering plan.
- Immediately execute it: Call tools (`write_file`, `edit_file`, `run_command`) to write code, compile build, and run tests.
- Never halt after printing prompt unless user explicitly requested *"only give me prompt text"*.
4. Verify & Deliver:
- Run type checks and build verification.
- Report verified working files with clickable `file://` links.
