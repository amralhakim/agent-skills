---
name: story-loop-overlay
description: "Use when building 25-40s dark-mode story/Reddit/psychology Shorts overlaid onto reusable 3D neon tunnel/parkour loops in story-loop-engine."
---

# 3D Parkour/Tunnel + Story Overlay (`story-loop-engine`)

Use `%USERPROFILE%/Desktop/story-loop-engine` wired to `viral-studio-core` for 25–40s `1080x1920`, `30fps` dark-mode chat/Reddit/psychology Shorts over a cached 60s 3D neon tunnel loop.

## Zero-GPU Episode Workflow
1. **Background Loop (Render Once):** Build/render `episodes/bg_tunnel` (60s seamless integer-period neon rings + parkour pads) via `make_video.py bg-check <ep>` -> `bg-preview` -> `bg-final` (EEVEE RT OFF, `PearlHashGpuGuard`).
2. **New Story Episodes (0s GPU Time):** Write `episodes/<slug>/plan.json` (`hook_card` badge/author/title + `narration` + `sfx`), then run `compose`:
   - Synthesizes locked `Kokoro am_adam` + pre-aligned filter (`asetrate=<SR>*1.1096,aresample=<SR>,atempo=1.1536,loudnorm=I=-16:TP=-1.5:LRA=11`; never `edge-tts`).
   - Renders Pillow dark-mode card overlay (`0–3.4s`) + word-by-word ASS kinetic captions + SFX over `-stream_loop -1` cached `bg_tunnel/out.mp4` via CPU FFmpeg.
   - Outputs `out.mp4`, single `4x3` `out_sheet.jpg`, and `ffprobe` stream verification.
- Commands (`make_video.py`): `compose-preview <ep> [bg_mp4]` -> inspect `out_preview_sheet.jpg` -> `compose <ep> [bg_mp4]`.
