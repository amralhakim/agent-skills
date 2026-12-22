---
name: visual-auditor
description: "MANDATORY visual check before delivering video, UI, or crops."
metadata:
  opencode/autoinvoke: false
---
# Visual Auditor: Media QA Gate & Visual Defect Inspector
Visual Auditor enforces strict separation of concerns: creators must never self-approve visual output without objective, adversarial audit pass.
## 1. Philosophy & Activation Triggers
### 1.1 "Never Grade Your Own Homework" Mandate
Generative models and creative pipelines inherently suffer from confirmation bias and sunk-cost blindness.
Visual Auditor operates as independent, adversarial critic.
### 1.2 Activation Triggers
Activate `visual-auditor` skill when:
- Avatar & Talking-Head Delivery: Reviewing synthesized video with talking characters, 2D/3D avatars, or facial animations (e.g., HeyGen, SadTalker, Live2D, Unreal MetaHuman).
- Kinetic Video Production: Checking motion graphics, kinetic typography, screen recording zooms, or Remotion/GSAP timeline renders.
- Web UI & Interface Completion: Validating frontend implementations, responsive landing pages, dashboards, or design system components before claiming completion.
- Visual Regression Checks: Verifying theme toggling, dark/light mode shifts, responsive reflow, and mobile viewport containment.
## 2. Core Architectural Pillars
```mermaid
flowchart TD
    A["Artifact Candidate (Video / Web UI)"] --> B["Visual Auditor Gatekeeper"]
    B --> C{"Inspection Domain"}
    C -->|Avatar / Talking Head| D["Lip-Sync, Eye Blinks & Mesh Integrity"]
    C -->|Motion Graphics| E["Audio-Visual Sync (±50ms Transient Alignment)"]
    C -->|Web UI / Frontend| F["Multi-Viewport Capture, Contrast & Overflow"]
    D --> G["Strict Verdict Engine"]
    E --> G
    F --> G
    G -->|All Clear| H["PASS: Hand Off to User"]
    G -->|Actionable Defects| I["REVISE: Timestamp + Coordinate Fixes"]
    G -->|Structural Collapse| J["FAIL: Regenerate / Redesign"]
```
### 2.1 Character & Avatar Defect Analysis
1. Viseme / Mouth Continuity:
- Bilateral Plosive Closures: Lips must achieve 0px vertical gap on bilabial phonemes (`/m/`, `/b/`, `/p/`).
- Pop Elimination: Detects abrupt transition jumps (> 15% opening delta in single frame) between resting and active speech states.
- Coordinate Drift: Prevents mouth bounding box from sliding relative to facial skeletal anchors.
- Mesh Tearing & Internal Oral Geometry: Flags polygon tearing at oral commissures or teeth/tongue geometry clipping through outer skin.
2. Eyelid & Eye Blink Integrity:
- 1-Frame Flickering: Flags unnatural 1-frame eyelid blinks ($\le 33\text{ms}$ at 30fps). Natural blinks must follow 100ms–250ms curve (closing, closed, opening ease).
- Stuck Half-Lids: Detects drooping lids arrested between 30%–60% closure for $> 500\text{ms}$.
- Pupil Displacement & Strabismus: Verifies smooth saccades and prevents unnatural binocular ocular divergence.
3. Layer Clipping & Boundary Artifacts:
- Inspects neck-to-collar seams during head rotations.
- Detects edge alpha halation, matte line bleeding, and chroma fringe.
### 2.2 Motion & Audio-Visual Sync Verification
- 50ms Rule: Audio transients (beat drops, sound effect dings, plosive attacks) and visual triggers (camera cuts, kinetic scale zooms, text reveal starts) must synchronize within $\pm 50\text{ms}$ (max 3 frames at 60fps, 1.5 frames at 30fps).
- Asymmetric Perceptual Thresholds:
- Audio leading visual: Maximum allowable lead is 20ms.
- Visual leading audio: Maximum allowable lead is 40ms.
- Offsets exceeding 50ms trigger mandatory `REVISE`; offsets $> 150\text{ms}$ trigger `FAIL`.
- Easing Continuity: Velocity curves must not terminate with abrupt linear truncation without settling frames.
### 2.3 Web UI & Viewport Inspection
- Automated Viewport Matrix: Captures screenshots across standard breakpoints:
- Mobile Portrait: `375 x 812`
- Tablet Portrait: `768 x 1024`
- Desktop Standard: `1280 x 800`
- Desktop Wide: `1920 x 1080`
- Zero Horizontal Overflow: `document.documentElement.scrollWidth <= window.innerWidth` strictly enforced.
- Contrast & Legibility (WCAG 2.1):
- Standard text: Minimum contrast ratio 4.5:1 (AA).
- Large text & interactive icons: Minimum contrast ratio 3.0:1 (AA).
- Cumulative Layout Shift (CLS): Dynamic shifts during load/hydration must remain below 0.05.
### 2.4 Strict Verdict System
Every audit concludes with one of three deterministic verdicts:
- `PASS`: 0 Critical defects, 0 High defects, $\le 2$ Low non-blocking visual polish notes.
- `REVISE`: 0 Critical defects, but actionable High or Medium defects identified. Must provide exact timestamps (`MM:SS.mmm`), spatial bounding boxes (`[X, Y, W, H]`), and deterministic remediation steps.
- `FAIL`: 1 or more Critical defects (desync $> 150\text{ms}$, layout overflow bleed, mesh disintegration, broken 404 assets). Requires structural pipeline re-run.
## 3. Step-by-Step Execution Protocols
### Protocol A: Video & Avatar Audit Workflow
RUN/SEE: scripts/extracted_01_4af232.txt (18 lines, verbatim)
1. Frame, Contact Sheet & Waveform Sampling:
- Extract high-res milestone stills AND dense 4×4 contact sheet (`fps=7.5`, `tile=4x4`) across every scene transition and final 2 seconds (`ffmpeg -y -ss <start> -i output.mp4 -vf "fps=7.5,scale=480:-1,tile=4x4" -frames:v 1 contact.png`).
- Check consecutive cells for teleport jumps (mismatched piecewise coordinates at frame boundaries), dead/blank transition frames (outgoing layer unmounted before incoming layer covers viewport), and ghosted low-opacity text pops.
- Map audio waveform peaks against visual velocity curves.
2. Facial Feature Bounding Box Analysis:
- Track mouth aperture: $[Y_{\text{lower\_lip}} - Y_{\text{upper\_lip}}]$. Ensure plosive closure matches phoneme audio cues.
- Track eyelid aperture: $[Y_{\text{upper\_lid}} - Y_{\text{lower\_lid}}]$. Flag blinks occurring in $\le 1$ frame.
3. Boundary & Matte Inspection:
- Check silhouette edges against dark, light, and complex backgrounds.
4. Compile Structured Report:
- Document all findings with exact frame indices and millisecond timestamps.
### Protocol B: Web UI & Viewport Audit Workflow
1. Headless Multi-Viewport Capture:
- Execute Playwright headless browser session against target URL or local dev server.
- Render and capture screenshots at `375px`, `768px`, `1280px`, and `1920px` widths.
2. DOM Geometry Evaluation:
- Execute `document.documentElement.scrollWidth > window.innerWidth` to detect horizontal bleed.
- Verify all image elements have `naturalWidth > 0` and completed load events.
3. Accessibility & Contrast Verification:
- Check computed text colors against effective background colors.
- Ensure tap targets on mobile viewports are at least $44\text{px} \times 44\text{px}$.
4. Visual Comparison & State Auditing:
- Verify hover, active, and focused states for interactive elements.
- Validate modal overlays, popovers, and sticky headers for z-index clobbering.
## 4. Code Patterns & Implementation Standards
### 4.1 Automated UI Audit Script Execution
Use bundled Playwright audit tool to inspect web applications headlessly:
```bash
# Run automated multi-viewport inspection
node <HOME>\.gemini\config\skills\visual-auditor\scripts\playwright_audit.js http://localhost:3000 ./audit-output
```
script produces:
- `screenshot-mobile.png` (375x812 @ 2x)
- `screenshot-tablet.png` (768x1024 @ 2x)
- `screenshot-desktop.png` (1280x800 @ 1x)
- `screenshot-ultrawide.png` (1920x1080 @ 1x)
- `audit-report.json` with layout overflow, contrast, and broken asset metrics.
### 4.2 Standardized Audit Verdict Report Format
Every Visual Auditor report must strictly conform to this format:
RUN/SEE: scripts/extracted_02_3d93d1.txt (29 lines, verbatim)
## 5. Anti-Patterns & Quality Checkpoints
### Strictly Prohibited Anti-Patterns
- ❌ Self-Graded Deliveries: Declaring UI or video deliverable "complete" without executing Visual Auditor checklist.
- ❌ Subjective "Looks Good to Me" (LGTM): Issuing audit approval without recording specific viewport metrics, frame rates, and sync delta measurements.
- ❌ Tolerating 1-Frame Glitches: Ignoring single-frame eye pops or polygon flashes as "imperceptible." High-resolution displays and repeat viewings expose 1-frame defects immediately.
- ❌ Desktop-Only Verification: Auditing only standard 1280px or 1920px screens while skipping mobile (375px) horizontal scroll overflow.
- ❌ Hand-Waving Audio Drift: Allowing audio transients to misalign by $> 50\text{ms}$ without correction.
### Production Pre-Delivery Checklist
Before certifying any visual asset:
- [ ] Character visemes close fully on bilabial plosives (`M`, `B`, `P`).
- [ ] Eye blinks follow natural curve ($\ge 100\text{ms}$) with zero 1-frame snaps.
- [ ] No mesh tearing or internal oral clipping visible at mouth corners.
- [ ] Audio transients align with visual impacts/cuts within $\pm 50\text{ms}$.
- [ ] Web layouts verified at 375px, 768px, 1280px, and 1920px with 0px horizontal scroll bleed.
- [ ] Contrast ratios meet WCAG 2.1 AA thresholds (4.5:1 text, 3:1 graphical).
- [ ] Formal audit report generated with timestamped and coordinate-bounded triage.
## 6. Deep Reference Rubric
For complete catalog of quantitative defect thresholds, tolerance windows, and triage rules: See [audit_checklist.md](file:///<HOME>/.gemini/config/skills/visual-auditor/references/audit_checklist.md).
