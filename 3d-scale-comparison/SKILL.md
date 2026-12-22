---
name: 3d-scale-comparison
description: "Use when building 20-30s MetaBall-style 3D scale and size comparisons with logarithmic spacing and metric counters in scale-engine."
---

# 3D Scale & Size Comparison (`scale-engine`)

Use `%USERPROFILE%/Desktop/scale-engine` wired to `viral-studio-core` for 20–30s `1080x1920`, `30fps` MetaBall-style progressive size comparisons.

## Staging & Motion Contract
- **Real 3D Models (No Placeholder Primitives):** Never ship bare `monolith` cubes or `spire` cones for recognizable subjects (humans, animals, vehicles, landmarks). Always use recognizable multi-part procedural 3D silhouettes or `.glb`/`.blend` assets (extending `scale-engine/build_scene.py` if a subject kind is missing), even in `preview`.
- **0–1.5s Hook:** Frame the smallest relatable anchor (`Human`, object, coin) beside its giant neighbor immediately on frame 1 on a clean dark slate pedestal.
- **Logarithmic Lineup:** Space items proportionally (`gap >= 0.65*(prev_w+w) + 0.55*h`) with `bvh_overlap_pairs` verifying zero clipping.
- **Continuous Camera Sweep:** Use continuous diagonal zoom/pan (`make_bezier_camera_rig`), never jarring cut jumps between disconnected sets.
- **3D Metric Badges:** Attach scaled `make_3d_callout` counters (`m | ft | tons`) verified within `9:16` safe margins and pair jumps with `whoosh_deep` / `boom` / `sub_drop`.

## Audio & Render Gate
- Locked `Kokoro am_adam` pre-aligned via FFmpeg filter (`asetrate=<SR>*1.1096,aresample=<SR>,atempo=1.1536,loudnorm=I=-16:TP=-1.5:LRA=11`; never `edge-tts`).
- EEVEE ray tracing OFF, sequential GPU job guarded by `PearlHashGpuGuard` (`stop` + unlock VRAM, `start` in `finally`), verified via `frame_qc.py` + `4x3` contact sheet.
- Commands (`make_video.py`): `voice <ep>` -> `check <ep>` -> `preview <ep>` -> inspect `out_preview_sheet.jpg` -> `final <ep>`.
