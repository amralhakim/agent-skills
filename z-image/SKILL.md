---
name: z-image
description: "Generate/edit images via Pollinations into Pictures/AI Images."
metadata:
  opencode/autoinvoke: false
---
# Image Prompt Director & Generator (Pollinations Cloud Default + Local SwarmUI)
Use this skill whenever user asks you to write prompts, generate, or edit images.
## 0. Cloud Fast Path (Pollinations — Default, Keeps RTX 3080 Ti Mining Untouched)
- Script: `node <HOME>\.config\opencode\scripts\pollinations_image.mjs` (works without a key through the free endpoint; reads `POLLINATIONS_API_KEY` from env or `~/.config/opencode/.env` for higher limits and for `--init-image` edits; saves to `<HOME>\Pictures\AI Images\raw\YYYY-MM-DD\`).
- Models (`--model`):
- `flex` (`black-forest-labs/flux.2-flex`, default): highest quality Quest FLUX model (~1,028 Elo, supports both text-to-image and `--init-image` edits).
- `zimage` (`tongyi-mai/z-image-turbo`): fastest / cheapest text-to-image (~936-938 T2I Elo, ~250/$1, 60 RPM, text-only).
- `kontext` (`black-forest-labs/flux.1-kontext-pro`) / `klein` (`black-forest-labs/flux.2-klein-4b`): alternative Quest edit models.
- Invocation (`--prompt -` avoids shell quoting issues):
```powershell
@'
<expanded natural-language positive prompt>
'@ | node "<HOME>\.config\opencode\scripts\pollinations_image.mjs" --prompt - --model flex --size 1024x1024
```
For edits (`--init-image`):
```powershell
@'
<edit instruction>
'@ | node "<HOME>\.config\opencode\scripts\pollinations_image.mjs" --prompt - --model flex --init-image "C:\path\to\ref.png"
```
Use Section 3 (Local SwarmUI) only when user explicitly requests `local` / `--local` / SwarmUI / offline generation. NOTE: `C:\AI\SwarmUI` is not installed on this PC now, so local generation is unavailable. Use this cloud path instead.
## 1. Local Model & Prompt Engineering Blueprint (SwarmUI)
- Default Preset: `FLUX.2 Klein 9B Q5_K_M` (`flux-2-klein-9b-Q5_K_M.gguf`, `qwen_3_8b.safetensors`, `flux2-vae.safetensors`) — `--steps 4 --cfg 1.0` (`euler` / `flux2`, native `promptimages` `ReferenceLatent` for edits, no negative prompt needed, ~32–40s per frame).
- Fallback Preset: `--preset "Z-Image Base Q8"` (`z-image-Q8_0.gguf`, `qwen_3_4b.safetensors`, `ae.safetensors`) — `--steps 25 --cfg 3.5` (`res_multistep` / `simple`, `Sigma Shift 3`, ~95–130s per frame).
1. Subject & Micro-Details: exact pose, facial expression, gaze, anatomy, wardrobe fabric/weave/fit, surface details (pores, flyaway hair, droplets, worn metal, stylized textures).
2. Camera & Optics: framing (`close-up portrait`, `three-quarter editorial`, `wide architectural`), focal length (`35mm`, `50mm`, `85mm f/1.4`), lens character (`shallow depth of field`, `natural optical bokeh`, `subtle film grain`).
3. Lighting & Contrast: light direction and temperature (`warm 3200K tungsten key`, `cool overcast sky fill`, `crisp rim light`), reflections, cast shadows, atmospheric mist.
4. Environment & Depth: concrete foreground, midground, and background anchors.
5. Color & Medium: cohesive palette and aesthetic (`Kodak Portra 400 editorial photography`, `rich storybook oil & gouache illustration`, `architectural magazine spread`).
- Strict Bans: Do not pad with SD1.5/SDXL tag soup (`masterpiece, best quality, 8k, ultra detailed, score_9`). Keep prompts 100% local (`enablebasetenpromptdirector: false`).
## 2. Negative Prompt & CFG Rules
- FLUX.2 Klein 9B Q5_K_M (Default): Distilled 4-step flow model (`--steps 4 --cfg 1.0`). Do not pass `--negative` unless needed (CFG 1.0 ignores negative conditioning). For edits (`--init-image`), uses native `promptimages` `ReferenceLatent` conditioning — no `prep_init.py` highlight tinting or `post_pixel.py` needed.
- Z-Image Base (`--preset "Z-Image Base Q8"`): Undistilled, defaults to `--cfg 3.5 --steps 25` (`res_multistep` / `simple`, `Sigma Shift 3`), so negative prompts are actively enforced:
- Always pass crisp, scene-specific `--negative` tailored to prevent artifacts without conflicting with positive prompt (e.g., for portraits: `plastic airbrushed skin, extra fingers, fused limbs, malformed hands, crossed eyes, blurry smear, watermark, signature, text, jpeg artifacts, flat cutout lighting`; for illustrations: `photorealistic collage paste-on, plain featureless surface, blurry smear, watermark, text, jpeg artifacts`).
- Safe Base tuning range: `--steps 25` to `35`, `--cfg 3.0` to `4.5`.
## 3. Execution Tool & VRAM Guard
- NOT INSTALLED: `C:\AI\SwarmUI` and `C:\AI\FamilyImageChat` were not found on this PC (checked 2026-12-21). The steps below only work after SwarmUI is installed again. Until then, use the Pollinations cloud path in Section 0.
- Script: `C:\AI\SwarmUI\dlbackend\comfy\python_embeded\python.exe -s C:\AI\SwarmUI\generate_zimage.py`
- Default Preset: `FLUX.2 Klein 9B Q5_K_M` (`flux-2-klein-9b-Q5_K_M.gguf`, `qwen_3_8b.safetensors`, `flux2-vae.safetensors`)
- Fallback Preset: `Z-Image Base Q8` (`z-image-Q8_0.gguf`, `qwen_3_4b.safetensors`, `ae.safetensors`)
- Output Folder: `<HOME>\Pictures\AI Images\raw\YYYY-MM-DD\`
- Lifecycle: Reuses already-open SwarmUI on `127.0.0.1:7801` (leaves it running), or auto-boots headless (`~32–40s` per frame for FLUX.2 Klein 9B, `~95–130s` for Z-Image Base on RTX 3080 Ti). `generate_zimage.py` automatically acquires GPU lock via `http://127.0.0.1:3000/api/gpu/acquire` (or stops BzMiner directly via `4014/api/mining` `{"action":"stop"}` + unlocks `mem_clock_mhz: 0` if port `3000` is offline), checks `>= 9400 MiB` free for `>= 1920x1024` (`8000 MiB` otherwise), and releases cleanly into `server.mjs`'s `120s` cooldown before SwarmUI closes (`0 MB` VRAM) and BzMiner resumes at `810 MHz`. NEVER pass `FAMILY_CHAT_MANAGED=1` from standalone callers. If another app holds VRAM, stop it (`llama-server.exe` -> `/stop-qwen`, or heavy overlays/tabs).
### Safe Invocation Pattern (`--prompt -` avoids quote/newline escaping issues)
Text-to-image (`FLUX.2 Klein 9B Q5_K_M`, 4 steps, CFG 1.0):
```powershell
@'
<expanded natural-language positive prompt>
'@ | & "C:\AI\SwarmUI\dlbackend\comfy\python_embeded\python.exe" -s "C:\AI\SwarmUI\generate_zimage.py" --prompt - --width 1024 --height 1024
```
Image-to-image (`--init-image`, optional `--mask-image`, `--creativity 0.0-1.0` default `0.6`, or `--style-lock 0.0-1.0`):
```powershell
@'
<prompt describing desired edit or style transformation>
'@ | & "C:\AI\SwarmUI\dlbackend\comfy\python_embeded\python.exe" -s "C:\AI\SwarmUI\generate_zimage.py" --prompt - --init-image "C:\path\to\ref.png" --style-lock 0.35 --negative "<negative prompt>"
```
- `--init-image` is repeatable; when >1 init image is passed, they are composited side-by-side onto single `initimage` canvas (since Z-Image uses single-image `initimage`).
- Omit `--width`/`--height` on single `--init-image` to auto-match reference aspect ratio cleanly (snapped to multiples of 16), or pass `--width`/`--height` explicitly (CLI flags override preset dimensions/steps).
- `--json` prints multi-line JSON (`indent=2`) with keys `seconds` and `images[].path` (not single-line `files[]`).
- Avoid `--mask-image` on Z-Image Base when SwarmUI ComfyUI hangs at `AutoencodingEngine`: for replacing blown-out white windows/skies in img2img, pre-tint pure white (`>=230`) areas with subtly textured color gradient before passing `--init-image` (see `C:\AI\FamilyImageChat\prep_init.py`).
- Always print expanded positive prompt and negative prompt cleanly along with exact output PNG path returned by `generate_zimage.py`.
## 4. User's Pixel-Art Dark-Fantasy Reference Images (saved on disk)
user's three reference images are saved as real files and can be passed to `--init-image`:
- `<HOME>\Pictures\AI Images\refs\pixelref_1_c94490fa465d.jpg` (415×737).
- `<HOME>\Pictures\AI Images\refs\pixelref_2_8bba4f690bb0.jpg` (554×554).
- `<HOME>\Pictures\AI Images\refs\pixelref_3_8f7c5496e3f5.jpg` (600×600).
They read as pixel art because of *fine ordered-Bayer dither texture across flat areas* (and CRT scanlines in ref 2) plus tight limited palette.
1. Run `--init-image <one of the above refs> --creativity 0.3` (tight lock), matching ref's aspect ratio (416×736, 560×560, or 592×592). `--creativity 0.5` drifts palette/moon face; `0.3` faithfully reproduces ref's look.
2. Do not nearest-neighbour upscale.
3. If prompting from scratch rather than using ref, use ordered 8×8 Bayer dither quantization (32-color palette) as post-step to get dense pixel texture.
- user wants moon as full round disc with sly closed-mouth grin (never crescent, jack-o'-lantern teeth, or blush-cheek cute smile).
