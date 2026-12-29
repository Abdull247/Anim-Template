---
name: ink-stickman-shorts
description: >
  Produce a 9:16 vertical YouTube Short (1080x1920, 30 fps) in the channel's
  signature "Ink Stickman" style: procedural ink-and-gouache character animation
  on hand-drawn background plates, deep documentary-style neural voiceover
  (Edge-TTS en-US-AndrewNeural by default; Piper en_US-ryan-medium fallback),
  procedural score,
  captions, and headless-Chromium render. Use when the user asks to create a new
  animation video / short in the channel style, recreate the "What If the Sun
  Disappeared?" look, or continue the Ink Stickman channel.
---

# Ink Stickman Shorts — Channel Production Skill

Recreate the channel's exact look, feel, sound and pipeline for a NEW topic.
The canonical template repo lives at **`/data/workspace/Anim-Template`** (instabox
sandbox) — always copy/branch from it; never restyle from scratch. If that path
does not exist (or you are not running on the instabox sandbox), clone the public
repo first and work in that copy: `git clone https://github.com/Abdull247/Anim-Template.git`. **Voice default: Edge-TTS `en-US-AndrewNeural`** (deep, documentary-style male US).
Fall back to Piper `en_US-ryan-medium` only when Edge-TTS is unreachable after
retries or the user explicitly asks for the original voice. Nothing else in the look may drift.

## 0. Non-negotiable style contract

| Item | Spec |
| --- | --- |
| Frame | 9:16 vertical, **1080 x 1920, 30 fps**, H.264 `yuv420p` |
| Audio | 48 kHz stereo AAC, loudnorm **-14 LUFS**, TP -1.5, LRA 11 |
| Runtime | **55-60 s** (YouTube Shorts) unless user says otherwise |
| Style | Hand-drawn ink-and-gouache European graphic-novel look; crisp dark-ink character over textured painted plates |
| Captions | White `#FFFFFF`, **Montserrat ExtraBold 74 px**, 12 px black stroke, soft drop shadow, centered at **70.3% height (y = 1350 px)**, short 2-4 word groups swapping on speech cues |
| Character motion order | **Eyes move first → head turns → shoulders/torso follow → limbs react → contact/realization pause → 2-frame blinks** |
| Transitions | 3-4 frame cross-dissolves (0.16-0.20 s), plus soft atmospheric whoosh SFX |

## 1. Character ("Pip") construction

Drawn procedurally on Canvas (function `drawPip` in `src/animation_engine.html`):

- Head diameter `H` (the unit of the whole rig; 185-210 px for full shots).
- Torso width `0.77 x H`; leg length `1.10 x H`.
- Limbs are **quadratic Bezier curves** `(root, bendControl, endpoint)`, ink stroke width `0.043 x H` (min ~4.5 px), rounded caps/joins.
- Independent rig params: `eyeX, eyeY, pupilScale` (eyes ALWAYS lead the motion), `headTilt, lean, crouch, shiver, breathing` (sine loop), `hairLift` (secondary physics pop on shock), `blink` (2 frames), `sweat`.
- Expressions change fast; pose/torso interpolate slowly. Positive brow rotation `+side * 0.28` lifts inner brows UP = worried/cold empathy; negative = angry.
- Outfits/props (composable): `winter` (puffer coat + fluttering crimson scarf + knit beanie + breath puffs + shiver), `helmet` (clear glass space visor, hair tuft tucked in, **hide the beanie pom-pom** so nothing pierces the glass), `mug` (hand-attached cup with steam), `silhouette` (rooftop backlit mode with moonlight rim arc).
- Model sheet (`window.renderModelSheet()`) must be regenerated for every video and inspected before animating.

### Palette (base colors, before lighting/grading)

| Role | Hex |
| --- | --- |
| Ink (outlines, limbs, shadows, caption stroke) | `#1B1517` |
| Warm face (cools subtly when freezing) | `#F7F5F0` |
| Shirt / morning hoodie | `#FFB017` |
| Overalls & winter puffer | `#136DAE` |
| Scarf, beanie, accents | `#E03825` |
| Cream trim (mug, cuffs, pom-pom) | `#FFF3CF` |
| Storefront teal (set continuity) | `#135155` / `#23857D` |
| Ice cyan (frost, thermometer, visor rim) | `#9DE3FF` |

## 2. Framing & composition rules

- Captions live at y = 1350 px: **keep the head/face clearly above y = 1260 px**; feet grounded near y = 1660-1715 px. Captions may cross legs/torso, never the face.
- Ground props on real planes with contact shadows; align characters/props using the Pillow coordinate-grid trick on each plate (grid over the plate, read pixel coords, then delete).
- Continuity: when a location appears twice in different states (morning vs frozen), generate the second plate via image-to-image editing of the first so architecture, camera angle and props stay identical.
- Background plates contain **NO text, NO letters, NO main character**. The engine draws dynamic elements (Sun, stars, snow, diagrams, badges, the character) on top.

## 3. Production pipeline (run in this order)

Work in a fresh copy of `/data/workspace/Anim-Template` (e.g. `/data/workspace/<video-slug>`).

**Step 1 — Script & VO first** (audio durations drive everything).
Edit `LINES` in `scripts/01_generate_vo_edge.py`: tuples `(id, scene, pause_after_s, text, ...)`. One complete sentence per line; hook lands in the first 2-3 s; `pause_after_s` buys reaction beats (the script adds a 6 s inter-line pause on top).

**Voice default: Edge-TTS `en-US-AndrewNeural`** (deep, documentary-style male US), rate `-4%`. Run `python3 scripts/01_generate_vo_edge.py` → `audio/vo_lines/*.wav` + `audio/vo_manifest.json` (`total_duration`, 6 scene boundaries at midpoints of inter-scene gaps, per-line 2-4-word caption chunks). Hard-won details:

- Build the request as `Communicate(..., boundary="WordBoundary")` — edge-tts 7.x defaults to `SentenceBoundary`, which collapses captions to one chunk per sentence and wrecks caption timing.
- The cloud endpoint drops connections mid-batch: the script retries 6x with escalating 12-27 s waits and skips lines whose WAV already exists, so it is safe to re-run/resume.
- **Fallback (only when necessary)**: Edge-TTS unreachable after all retries, or the user explicitly asks for the original voice → Piper `en_US-ryan-medium` via `scripts/01_generate_vo.py` (`assets/voices/ryan.onnx`, 61 MB, from the rhasspy/piper-voices HF repo — gitignored). Both scripts emit the identical manifest format, so downstream steps are unchanged.
- User specifies any other voice: swap only the voice name (Edge-TTS) or model file (Piper) and keep everything else identical.
- **Any voice change re-times the whole video**: re-derive every event cue timestamp (SFX hits, engine beats) from the new `vo_manifest.json` and keep them byte-identical across the soundtrack script, engine, and render script (Step 2).

**Step 2 — Soundtrack.** `scripts/02_build_soundtrack.py` synthesizes a 48 kHz stereo procedural score (numpy/scipy): music arc (curiosity motif → silence drop + sub impact → suspense ticks → cold minor bells → sparse fifths → rising tension → quiet resolution), synced SFX, and auto-ducking of music/SFX by ~9 dB (gain 0.34) under speech. Update the hard event timestamps (`SUN_VANISH_T`, `LIGHTS_OFF_T`, `GRAVITY_SNAP_T` equivalents) to land **inside the exact spoken words**, and keep them identical across the soundtrack script, engine, and render script. Final FFmpeg pass: `highpass=f=45`, +2 dB @ 3.2 kHz vocal presence, `loudnorm=I=-14:TP=-1.5:LRA=11` → `audio/master_audio.wav`.

**Step 3 — Background plates.** Generate 6 cohesive 9:16 plates into `assets/plates/`. Prompt anchor: *"Vertical 9:16 hand-drawn 2D comic illustration background environment, no characters, no people, no text, no letters. Crisp hand-drawn dark ink outlines (#1B1517), textured gouache brush grain, bold flat color blocks, matching European graphic-novel animation style."* Leave dynamic elements out of the plate (e.g. no Sun disc if the Sun must vanish).

**Step 4 — Engine.** `src/animation_engine.html` is self-contained and deterministic (seeded rand). Public API for the renderer: `window.assetsReady`, `window.setTimeline(vo_manifest)`, `window.renderFrame(t)`, `window.renderModelSheet()`. Adapt `PLATE_FILES`, the six `renderSceneN` functions, `SC_FUNCS`, event timestamps, and the narration-driven beats. Reuse the FX library: `drawSun, drawEarth, drawCloud, drawBreathPuff, drawBadge, drawFrostOverlay, drawSnow, drawStars`, `mixHex`. Update `audio/vo_manifest.json` input via `setTimeline`.

**Step 5 — Preview pass (mandatory).** `python3 scripts/03_render_video.py --mode preview` → inspect `output/model_sheet.png` + `scratch/previews/preview_sheet.jpg` (13 keyframes). Check: faces clear of captions, props grounded with shadows, overlays legible, continuity across cuts. Fix and re-run until clean. **Never render ~1,700 frames blind.**

**Step 6 — Full render.** `python3 scripts/03_render_video.py --mode full` — Playwright headless Chromium streams JPEG q95 into FFmpeg `image2pipe` (~4.5 min CPU, ~6.3 fps). Master out ~41 MB CRF 18. Then make the under-20 MB shareable copy with the 2-pass slow H.264 settings from `doc/README.md` (b:v 2200k, maxrate 3200k, bufsize 4400k, `+faststart`, AAC 128k 48 kHz).

**Step 7 — QC.** ffprobe stream specs; `ebur128` loudness ≈ -14 LUFS; extract frames from the **finished MP4** (not HTML previews) at ~14 timestamps and inspect; checklist: format specs, 55-60 s, hook inside 3 s, clean final frame, caption accuracy/placement, continuity at every cut. Watch once muted (visual clarity), once with audio (sync). Verify every scientific claim and document it in `output/PRODUCTION_BIBLE.md` (timed shot list, VO script, fact checks, SFX cue sheet, credits).

## 4. Known production traps (learned the hard way)

1. Eyebrow tilt sign conventions (see Section 1) — wrong sign reads as angry instead of worried.
2. Hide the beanie when `helmet: true` (pom-pom pierces the visor).
3. Orbital escape tangent sign `(tx, ty)` — planet must fly into open sky, not behind the captions.
4. Thermometer/badge overlays need generous horizontal margins (e.g. `-68°C` must not crowd borders).
5. Keep the three event timestamps byte-identical across all three scripts/files.
6. Dependencies: `ffmpeg`, Python `numpy scipy pillow playwright piper-tts edge-tts`, Chromium (Playwright's if no `/usr/bin/google-chrome`; then drop `executable_path` from the render script).
7. Never commit the voice model, secrets, or render caches (`scratch/`).
8. Edge-TTS needs `boundary="WordBoundary"` and the retry loop — the 7.x `SentenceBoundary` default breaks caption chunking, and bare calls die on cloud drops.
9. Switching the VO voice shifts every line time: re-derive all event cues from the new manifest before rebuilding the soundtrack, or SFX land on the wrong words.

## 5. Reference material in the repo

- `doc/README.md` — full step-by-step agent build playbook (commands, FFmpeg lines, grid helper).
- `guide/SKILL.md` — original style study (character construction, demo shot breakdown, set colours).
- `output/PRODUCTION_BIBLE.md` — the exemplar video's timed shot list, music/SFX cue sheet, fact checks.
- `output/model_sheet.png` — canonical character proportions, outfits, expressions, palette.
- `audio/vo_manifest.json` — exemplar scene timing / caption chunking to imitate.
- `output/*.mp4` — the reference finished video; watch it before starting a new one.
