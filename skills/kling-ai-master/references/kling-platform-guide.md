# KLING AI PLATFORM GUIDE (July 2026, 3.0 series), project-agnostic

> **Header note, 2026-10-18.** This file describes the Kling 3.0 generation as of July 2026. Kling 4.0 is now the
> default model; read `kling-4-guide.md` and `kling-4-mcp-spec.md` first. Corrections since July:
> (1) 3.0 and 3.0 Omni now offer 4K (official Kling credit guide, Jul 28 2026: 30 credits/s for 3.0 in 4K mode;
> the MCP lists 4k for 3.0 / 3.0 Omni), so the "no native 4K" line in section 2 is out of date.
> (2) Kling 3.0 Turbo exists (launched Jun 17 2026, up to 1080p, audio included; community source).
> (3) Refunds: jobs that FAIL are refunded; completed but glitched outputs are not (community, citing Kling policy).
> (4) Everything else below stays valid for 3.0 jobs.
> (5) Checked against the Kling MCP on 2026-12-04: the 3.0 Omni reference-video limits in section 5 (one video,
> 3 to 10 s, 200 MB) and "no native audio with a video input" in section 2 still match what the MCP lists.

Compiled from official Kling documentation (kling.ai/quickstart: Video 3.0 User Guide, Video 3.0 Omni User Guide, Element Library User Guide, Native Lip Sync Audio Guide, Start & End Frames Guide) plus verified community sources (fal.ai official prompting guide, practitioner case studies, troubleshooting guides, creator communities).

---

## 1. MODEL LINEUP

The Kling 3.0 Model Series launched Feb 2026 on a unified multimodal training framework.

| Model | Upgraded from | What it is | When to use |
|-------|--------------|------------|-------------|
| **VIDEO 3.0** | VIDEO 2.6 | Standard generation: T2V, I2V, start/end frames, native audio, multi-shot, element binding | Standard model of the 3.0 series (the overall default is now 4.0) |
| **VIDEO 3.0 Omni** | VIDEO O1 | All-in-one multimodal: images, videos, elements and text ALL treated as prompt. @ references. Video-to-video. Voice-bound elements | 4+ locked elements, video reference, voice-bound characters |
| **IMAGE 3.0 / IMAGE 3.0 Omni** | IMAGE O1 | Image generation with element reference (up to 10 elements in Omni) | Frame and asset generation |
| **Motion Control (3.0 and 2.6)** | separate tool | Motion transfer from a reference video onto a character image | Complex physical action text I2V cannot direct (parkour, dance, flips) |
| **AI Avatar 2.0** | separate tool | Talking avatar from image + audio | Talking-head content |

### VIDEO 3.0 capability list (official)
- Text-to-Video, Image-to-Video, Start & End Frames-to-Video
- Native Audio with character referencing
- Multi-Shot (auto and custom)
- Start Frame + Element Reference (bind up to 3 elements)
- Multi-Character Coreference (3+ characters, each matched to their own line)
- 5 languages: Chinese, English, Japanese, Korean, Spanish. Plus dialects and accents
- Duration: flexible 3 to 15 seconds in one generation
- Native-level text rendering (preserves signs, captions, logos from source image)

### VIDEO 3.0 Omni adds
- Video element reference (upload or record a 3-8s character video as an element)
- Element voice control (bind a voice to an element)
- Video input as generation reference (reshape existing footage)
- Up to 7 images/elements per generation (drops to 4 total if a video is also uploaded)

---

## 2. RESOLUTION, DURATION, PRICING

Web platform outputs 1080p or 720p. There is no native 4K/60fps web mode in Video 3.0 (third-party "native 4K" claims refer to separate upscale features). **Superseded (Oct 2026):** 3.0 now has a 4K mode at 30 credits/s (official credit guide, Jul 28 2026), see the header note.

### VIDEO 3.0 credits per second
| Mode | 1080p | 720p |
|------|-------|------|
| Native Audio ON | 12 cr/s | 9 cr/s |
| Native Audio OFF | 8 cr/s | 6 cr/s |
| Voice tone control add-on | +2 cr/s | +2 cr/s |

Examples: 5s 1080p with audio = 60 credits. 5s 720p no audio = 30 credits.

### VIDEO 3.0 Omni credits per second
| Mode | 1080p | 720p |
|------|-------|------|
| No video input, audio ON | 12 cr/s | 9 cr/s |
| No video input, audio OFF | 8 cr/s | 6 cr/s |
| WITH video input, audio OFF | 16 cr/s | 12 cr/s |
| WITH video input, audio ON | NOT SUPPORTED yet | NOT SUPPORTED yet |

**Key limitation: Omni cannot generate native audio when a video is used as input.** Plan audio in post for video-reference shots.

### Membership tiers
| Tier | Monthly credits | Element slots |
|------|----------------|---------------|
| Basic (free) | 0 | 30 (no commercial use) |
| Standard | 660 | 50 |
| Pro | 3000 | 150 |
| Premier | 8000 | 150 |
| Ultra | 26000 | 500 |

Element creation is FREE. AI multi-view completion: members 3 free/day, then 5 credits. Downgrading keeps existing elements usable but blocks new creation past the limit.

### Credit-saving workflow (community-validated)
1. Test risky prompts at 720p, audio OFF. Regenerate the winner at 1080p.
2. Test a 5s version before committing to 15s.
3. Kling does NOT refund credits for glitched or truncated output. (A job that fails outright is refunded, per Kling policy as cited by community reviews, Oct 2026.)
4. Better source images save more credits than prompt iteration. Fix the frame first.
5. Generation wait can reach 8 to 12 minutes at peak. Batch submissions.

---

## 3. MULTI-SHOT

Two modes, both require the Multi-Shot switch ON:

### Mode A: Multi-Shot (auto)
Model auto-plans shot transitions, framing, camera changes from one flowing prompt. May stay single-shot if that suits the scene. Exploration only.

### Mode B: Custom Multi-Shot (production standard)
Define shot count and per-shot duration, model STRICTLY follows. On some interfaces the main prompt box stays empty and each Shot Prompt field carries its own duration control.

### Official format (confirmed by Kling's own examples)
```
Shot 1 (2s): [framing]. [subject + action]. [camera]. [details].
Shot 2 (3s): ...
```
- Official terminology is **"Shot"**, never "Scene".
- Timestamp block format also works: `[00:00 - 00:02] Medium shot: ...` with optional Audio line per block.
- Inside ONE continuous long take, use time anchors: "At the 4th second..., in the final 3 seconds...".
- Up to 6 shots per generation, 15s total. 3 to 4 shots is the quality sweet spot.
- Kling natively understands: shot-reverse-shot dialogue, cross-cutting, voice-over, profile shot, macro close-up, tracking, POV.

### Rules that survive production
1. Define characters at the start, reuse identical identifiers every shot, never pronouns.
2. One clear action per shot.
3. Vary durations (2-3s cut then 4-5s hold reads cinematic).
4. Contrast framing between consecutive shots (wide to close-up cuts clean).
5. Character drift begins around shot 3 WITHOUT element binding. 4+ speakers degrade after shot 4-5. Bind elements, keep casts small.

---

## 4. NATIVE AUDIO

### What it does
Dialogue, sound effects, ambience, and lip movement generated together. Multi-character coreference: pair each character directly with their line and the model matches speaker to mouth.

### Prompt patterns (both official)
```
[Character: Name, voice quality, pace]: "Line."
Mom (softly, in a surprised tone): "Line."
```

### Language rules (CRITICAL)
- Supported: Chinese, English, Japanese, Korean, Spanish. Mixed-language and code-switching supported.
- Dialects/accents taggable: American, British, Indian English; Cantonese, Sichuanese etc.
- **Dialogue in any unsupported language is AUTO-TRANSLATED INTO ENGLISH.**

### Voice tone binding rule
If a character element has a voice bound in the Element Library, do NOT re-specify voice tone in the prompt. Bound voice wins, prompt tone tags fight it. Convey emotion via described expression and action instead.

### Lip-sync quality rules
1. Short punchy lines. Drift starts on 10+ word sentences. Budget: under 12 words per 5s shot, under 20 per 10s.
2. Keep the speaking face readable in frame.
3. Keep each speaker's line CLOSE to the character name.
4. Delivery notes only when they matter (whisper, hesitation, low voice).
5. Action first, then the line. Unanchored dialogue gets assigned to the wrong mouth.
6. Timing trick: speak the line aloud and count seconds.

### Known audio failure modes
| Failure | Looks like | Fix |
|---------|-----------|-----|
| Silent mumble | Lips move 2-3s after audio ends | Shorten line and shot |
| Phoneme mismatch | Mouth lags on O and P sounds | Shorter lines, clearer framing |
| Vocal hallucination | Gibberish instead of script | Regenerate, or replace audio externally + lip-sync tool remap |
| Temporal drift | Sync degrades past ~5s continuous speech | Split dialogue across shots |
| Unprompted speech in silent shots | Mouths animate by default | Silence lock at top of prompt: "Silent scene. No character speaks. No lip movement. No mouth animation. Mouths stay completely closed throughout." Repeat at end. Helpful extra phrases: frozen lips, stiff jaw, only soft breathing through the nose |
| Unwanted background music | Model scores the scene | Explicitly state the audio policy: "no background music, no ambient music, natural diegetic sounds only" (or your project's policy) |

### Soundscapes
Describe the acoustic environment plainly and pair with visual action ("subtle air-conditioner hum", "wind through leaves"). Timestamp blocks can carry per-shot Audio lines.

---

## 5. ELEMENT LIBRARY (Consistency Engine)

Element types: Characters, Animals, Props, Costumes/Accessories, Scenes, Special Effects.

### Multi-image elements
- 2 to 4 reference images: 1 main (front-facing recommended) + 1 to 3 supplementary.
- **Angular diversity is what makes binding work:** close-up + full body + side profile beats four near-identical frontals.
- AI multi-view completion can generate extra angles from one main image.
- Name must be UNIQUE in the library.
- Description best practice (official): (1) core characteristics, (2) key details, (3) features the model should IGNORE.
- Character elements can bind a voice: 5-30s clean single-person speech (mp3, wav, mp4, m4a, mov), moderate pace, neutral consistent emotion, no background noise.

### Video character elements (Omni)
Upload or record a 3-8s single-character video. Model extracts appearance AND native voice. Richest identity source available.

### Element limits per generation (official)
| Context | Limit |
|---------|-------|
| Video 3.0, start frame or start+end | Bind up to **3** elements, each MUST be visible in the reference frames |
| Omni / O1, no video input | Up to 7 images/elements |
| Omni / O1, with video input | Up to 4 images/elements |
| Image Omni / Image O1 | Up to 10 images/elements |

### Where elements are used
- **Omni:** type `@` to call an element (`@Name`, `@Image1`). **@ syntax is OMNI ONLY.**
- **Video 3.0:** upload start frame, then "Bind elements to enhance consistency". Prompt uses PLAIN NAMES, no @.

### Input file specs (Omni)
Images: up to 7, min 300px per side, ≤10MB, jpg/jpeg/png. Video: exactly 1, 3-10s, ≤200MB, ≤2K.

---

## 6. OMNI MODE

Core idea: **images, videos, elements, and text are ALL prompt.**

- Reference syntax: `@ElementName`, `@Image`, `@Image1`. Kling's own examples mix image and element references in one sentence. A line in that pattern: "The room from @Image1. @Anna reads at the table while @Tom comes in carrying @Lantern."
- Locks each character/prop independently across dramatic scene changes.
- Video-to-video: reshapes footage preserving core action and composition. 16 cr/s 1080p, NO native audio.
- vs O1: better consistency, better text responsiveness, fewer distortions, 15s instead of 10s.

### When to reach for Omni over Video 3.0
1. More than 3 elements needed in one shot.
2. A locked scene element plus multiple characters must all stay pinned.
3. Video reference work.
4. Voice-bound character elements.

---

## 7. NATIVE TEXT RENDERING

Video 3.0 preserves and generates legible text: signs, captions, logos from the source image stay stable. Keep title text large and clean in the source image, verify per generation.

---

## 8. 15-SECOND LONG TAKES

Control tool: **in-prompt time anchors** ("At the 4th second, the camera accelerates...", "In the final 3 seconds..."). Rules:
1. Describe PROGRESSION: beginning state, evolving action, arrival state.
2. One continuous camera logic.
3. Emotion arcs work in a single take.
4. Precise comedy/beat timing is safer in Custom Multi-Shot where durations are enforced.

---

## 9. COMMUNITY WISDOM (Verified)

1. **Descriptor locking:** reuse the character description block byte-for-byte identical across generations. Paraphrasing is the #1 cause of face drift.
2. **Frame carry-over:** a clip's final frame becomes the next clip's start frame. This is the continuity backbone, and the reason unplanned camera moves are dangerous: they break the next start frame.
3. **Element binding beats prompt-only consistency** in every community test.
4. **Crowd scenes degrade.** Keep background characters generic and few.
5. **Extending clips fades identity.** Fresh generations cut together beat long extension chains.
6. **Prompt like a director, not a photographer.** Kling rewards intent over object lists.
7. **Structured shot-list prompting** cut one tester's failure rate from 35% to under 10%.
8. **Professional Mode does not fix lip-sync problems.**
9. **Positive-framed guardrails work:** "feet press firmly with visible weight transfer" beats "no sliding feet". Rigidity language prevents warping: "objects remain solid", "keep proportions", "maintain scale".
10. **Single-lever iteration:** change ONE variable per retry (zoom, lighting, motion speed) so you know what fixed it.

---

## 10. TROUBLESHOOTING MATRIX

| Problem | First fix | Second fix |
|---------|-----------|------------|
| Face drifts across shots | Bind element (visible in start frame) | Identical descriptor block, shorter clips |
| Character talks in silent shot | Silence lock top + end of prompt | Frozen-mouth frame-state language, regenerate |
| Wrong character speaks | Name speaker, line adjacent to name, action anchors line | Reduce cast, one speaker per shot |
| Lip-sync drifts late in line | Cut line under 12 words per 5s | Split across shots, external audio + lip-sync remap |
| Music appears | Explicit audio policy line in prompt | Strip mood words implying score ("music swells") |
| Multi-shot timing ignored | Custom Multi-Shot with explicit durations | Time anchors inside the shot |
| Motion direction wrong | START+END frames | Motion Control with reference video |
| Output truncated | Simplify, one action per shot | Test at 720p first, no refunds |
| Element ignored | Element not visible in start frame (3.0 requirement) | Re-bind, or Omni with @ reference |
| Text/sign garbled | Larger cleaner lettering in source image | Regenerate from image, not prompt-invented text |
| Unsupported language line comes out English | Expected behavior | Write dialogue in a supported language |
