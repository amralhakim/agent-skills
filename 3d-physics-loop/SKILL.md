---
name: 3d-physics-loop
description: "Use when building 8-15s seamless looping 3D physics, pendulum wave, or ASMR simulations in physics-loop-engine."
---

# Seamless 3D Physics & ASMR Loop (`physics-loop-engine`)

Use `%USERPROFILE%/Desktop/physics-loop-engine` wired to `viral-studio-core` for 8–15s `1080x1920`, `30fps` hypnotic 3D physics loops engineered for `120%+` replay retention.

## Loop Continuity Contract
- **Exact Frame-0 to Frame-N Wrap:** In `pendulum_wave` mode, every element executes integer harmonic cycles (`phase = (f - 1) / N`), and camera orbit completes 1 periodic cycle so end wraps invisibly back to frame 1 (`frame_qc.py --loop` checks pixel diff).
- **Rigid Body Option (`rigid_marble`):** Always bake `ptcache.bake_all(bake=True)` inside Blender 5.3 before auditing/rendering; zero unbaked caches.
- **Audio Sync:** Omit narration by default (`"narration": ""`), auto-populate pentatonic `chime` / `metallic_clink` events synced to zero-crossings or impacts at 48 kHz stereo.

## Render Gate
- EEVEE ray tracing OFF, `bvh_overlap_pairs` zero collisions at sample frame, `PearlHashGpuGuard` pauses/resumes PearlHash around preview/final GPU runs, inspect single `4x3` contact sheet + `ffprobe`.
- Commands (`make_video.py`): `check <ep>` -> `smoke <ep>` -> `preview <ep>` -> inspect `out_preview_sheet.jpg` -> `final <ep>`.
