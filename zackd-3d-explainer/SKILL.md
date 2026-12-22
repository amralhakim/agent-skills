---
name: zackd-3d-explainer
description: "Use when building 22-32s ZackD-style 3D explainers with X-ray cutaways, Bezier camera tracking, and 3D callout labels in explainer-engine."
---

# ZackD-Style 3D Explainer (`explainer-engine`)

Use `%USERPROFILE%/Desktop/explainer-engine` wired to `viral-studio-core` for 22–32s `1080x1920`, `30fps` educational/mechanical/anatomical 3D Shorts (zero character-comedy cast).

## Reference Contract
- **0–1.5s Hook:** Open mid-action with close motion on the focal mechanism (zero static intro cards).
- **Shaders & Rigs:** Fade outer shells using `make_xray_material` (`CutawayMix`), animate projectiles/organs along `monotone_spline`, and track via `make_bezier_camera_rig` into macro close-up.
- **3D Callouts & Safe Zones:** Add beveled `make_3d_callout` badges (`SPEED`, `FORCE`, `DEPTH`, `TEMP`) and `make_3d_arrow` pointers verified inside `9:16` safe margins + `bvh_overlap_pairs` anti-clipping (`0 problem(s)`).

## Audio & Render Gate
- Locked `Kokoro am_adam` only (`voice_kokoro.py` applies `asetrate=<SR>*1.1096,aresample=<SR>,atempo=1.1536,loudnorm=I=-16:TP=-1.5:LRA=11` before word alignment; never `edge-tts`).
- EEVEE (`BLENDER_EEVEE`, ray tracing OFF), single GPU job guarded by `PearlHashGpuGuard` (`4815`/`4015` stop + `mem_clock_mhz: 0` unlock, `start` in `finally`).
- Commands (`make_video.py`):
  `voice <ep>` -> `check <ep>` -> `preview <ep>` -> inspect `<ep>/out_preview_sheet.jpg` (`4x3`) -> `final <ep>` -> verify `out.mp4` + `out_sheet.jpg`.
