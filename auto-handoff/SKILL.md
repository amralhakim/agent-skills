---
name: auto-handoff
description: "Session handover checklist before context compaction."
effort: high
metadata:
  opencode/autoinvoke: false
---
# Auto-Handoff: Hospital Shift-Change Protocol
deterministic context handover protocol based on high-stakes shift changes (e.g., intensive care nursing handovers).
## 1. Core Principles
1. Signal Over Volume (Prune Stale Tangents): Carry forward ONLY context, decisions, and artifacts relevant to active objective. Collapse closed or paused side-quests into at most single line under Current State—never bloat handover with unrelated history.
2. Never Lock In Degraded Fallback: If key tool for user's quality bar is missing (e.g., Blender missing for photoreal 3D video, or uninstalled CLI/SDK), MUST NEVER hardcode lower-quality workaround (e.g., `"MUST use Three.js SwiftShader instead of Blender"`) as settled constraint. Record it as Open Tooling/Quality Blocker so Turn 1 asks user (install real tool vs accept tradeoff) before building.
3. Preserve Domain Skills & Quality Bar: Creative, 3D, video, and UI handovers MUST explicitly list mandatory quality skills to read on Turn 1 (e.g., `3d-shorts`, `motion-craft`, `visual-auditor`, `kinetic-director`, `ui-craft`) and aesthetic/motion standard—never reduce motion or rendering to bare math/CLI specs alone.
4. Pilot-First Gate (No Blind Batch Execution): For multi-item, video, 3D, or UI builds, Section 5 (`NEXT IMMEDIATE ACTION`) MUST NEVER tell Turn 1 to batch-render or batch-generate everything at once. It MUST require: (a) resolve any tooling/quality blockers, (b) build 1 pilot and visually audit it, (c) get user approval before scaling to batch.
5. Verified vs. Unbuilt Separation: Explicitly separate what is verified on disk (and visually/empirically passed) from what is only planned.
6. Judge-Gated Done: Pending judge verdict or unrendered animatic = NOT DONE for video deliverables.
## 2. 5 Mandatory Handover Sections
Every Auto-Handoff chart MUST contain all 5 sections without generic placeholders:
RUN/SEE: scripts/extracted_01_0a2976.txt (37 lines, verbatim)
## 3. Automation Protocol & Storage
When executing Auto-Handoff:
1. Audit your draft against all 5 Core Principles in Section 1 (no stale bloat, no silent degraded fallbacks, domain skills preserved, pilot-first Turn 1).
2. Output 5-section Master Handover Prompt in single markdown code block for user.
3. Simultaneously write persistent snapshot to: `<HOME>/.gemini/antigravity/scratch/LATEST_HANDOVER.md`
4. Confirm to user that file is saved to disk and prompt them to open fresh session.
