# KLING PROMPT MECHANICS (updated October 2026), project-agnostic

First written July 2026 for Kling 3.0, verified then against official Kling docs and the fal.ai official prompting guide. Updated 2026-10-18 for Kling 4.0 from the official Kling 4.0 User Guide (Oct 14 2026), Kling's Oct 16 prompt guide and the Kling MCP. Lines marked **3.0 (legacy)** are still correct for the 3.0 series but changed on 4.0. Full 4.0 detail, evidence tags and sources: `kling-4-guide.md`. Project rules (a project's `CLAUDE.md` or a project skill) define style, tone, speed, and audio policy on top of these mechanics.

## FUNDAMENTAL PRINCIPLE

Kling understands cinematic intent, NOT keyword lists. You are a director writing a shooting script, not a photographer describing a still. Video is a temporal medium: specify movement, rhythm, and camera language or Kling guesses.

**4.0 addition (official):** a simple prompt gets EXPANDED by the model ("filling in the storyline, scene blocking, and camera movements"); a sufficiently clear prompt is followed "faithfully without adding its own interpretation". So on 4.0 what you leave out, the model invents, and what you write, it executes, contradictions included.

---

## 5-LAYER PROMPT STRUCTURE

**Layer 1: Scene Definition.** Specific location, named light sources, time of day.
**Layer 2: Character Specification.** Consistent identifiers, never pronouns. With elements bound, the element handles appearance and your prompt handles MOTION.
**Layer 3: Action Timeline.** One primary action per shot or time range, sequential steps ("First A, then B, finally C"), motion endpoints ("walks to the door and stops"), micro-movements for life.
**Layer 4: Camera Direction.** Every move motivated (reveal, emotion, action, scale). If you cannot say WHY the camera moves, make it STATIC and say so.
**Layer 5: Audio and Style.** Speaker descriptions, ambient sounds, the project's audio/music policy, concrete style words.

**4.0 official equivalents.** Single prompt: Subject + Action and Motion + Environment + Camera Movement + Lighting + Style and Pacing + Constraints. Omni Reference: four blocks `[Asset Roles]`, `[Overall Settings]`, `[Sequence of Events]` (timed), `[Audio]`. The five layers map onto both.

---

## IMAGE-TO-VIDEO (I2V) AND KEYFRAMES

The image IS the scene. Kling already sees everything in it.

**Golden rule (all versions): NEVER re-describe what is visible in the image.** Describe what moves, what changes, and what stays still.

```
[Camera movement]. [Subject does primary action], [micro-movements]. [Environment motion]. [Mood].
```

Rules:
1. **3.0 (legacy):** 20 to 40 words maximum.
   **4.0:** length scales with duration. Short simple clips stay short (about 25 to 50 words for 5 s); clips over about 6 s are written as ordered beats, roughly one beat per 2 to 3 s, with time ranges. A thin prompt on a 10 s clip invites invented actions.
2. Motion and camera, plus on 4.0: the cut policy, the audio policy, and what must stay unchanged.
3. Focus on what MOVES vs what STAYS STILL. On 4.0 name the still things explicitly ("the camera stays locked; the cart and the fence do not move").
4. One primary action + subtle secondary motions per beat.
5. Specify motion endpoints.
6. Anchor hands to objects: "fingers grip the edge of the book", never "she moves her hands".

**4.0 frame lines (official opening phrases):**
- "Use @Image1 as the first frame", then what happens next.
- "Use @Image1 as the first frame and @Image2 as the last frame", then the process in between.
- "Use @Image1 as the last frame", then what happens before it.
- Middle keyframes: one line per segment, `0-4s | Keyframe 1: [what happens]`.
- On the MCP the slots (`first_image`, `keyframe_1..10`, `tail_image`) replace the @ names. Write "Begin exactly on the first frame and end exactly on the last frame" and refer to "keyframe 1" in the matching time range (mapping not yet verified, test it).
- The aspect ratio follows the first keyframe. Prompt order must match keyframe order and timing.

---

## TEXT-TO-VIDEO (T2V)

No image, so describe everything, all 5 layers:
```
[Environment + lighting]. [Character description + position]. [Sequential action with endpoints]. [Camera movement + framing]. [Mood + style].
```
- **3.0 (legacy):** 60 to 120 words.
- **4.0:** up to 8,000 tokens accepted; not a target. Start from one sentence (subject, scene, action, emotion) and add only what matters: camera, timing, audio, preservation. For longer clips write timed segments.

---

## MULTI-SHOT FORMAT

**3.0 (legacy):** Multi-Shot switch, Custom Multi-Shot for production.
```
Shot 1 (3s): [Framing]. [Subject + action]. [Camera]. [Details].
Shot 2 (4s): ...
```
- Up to 6 shots / 15 s. Sweet spot 3 to 4 shots.

**4.0:** multi-shot is ON by default with no toggle; the model splits shots itself. You steer it in the prompt:
- Deliberate cuts: `Shot 1 (5s):` (duration only) or `Shot 1 (0-4s):` (time range). Kling's own examples use both, and "Hard cuts at 3.0, 5.0, 8.0 seconds". Kling's 30 s dragon example has six shots; no published shot cap for 4.0.
- One take: "The entire video is one continuous shot with no cuts, angle changes, or scene changes." This lowers the cut risk but users still report cuts; keep one subject, one action, one camera rule, one end state.
- MCP `omni_ref_video`: `prefer_multi_shots` must stay true.

All versions:
- "Shot", never "Scene".
- Identical character identifiers across all shots, no pronouns.
- Vary durations, contrast framing between consecutive shots, one action per shot.
- Timestamp blocks: `[00:00 - 00:02] Medium shot: ... Audio: ...` (3.0 official) and `0.0-3.0s:` segments (4.0 official).
- Long single takes: time anchors ("At the 4th second...", "In the final 3 seconds...").
- Ranges contiguous and non-overlapping.

---

## DIALOGUE FORMAT

**3.0 (legacy) tag format:**
```
[Action first]. [Character: Name, voice quality, pace]: "Line." [Reaction].
```

**4.0 official format:** describe the speaker, then the line in quotes in its language:
```
[Action first]. [Name], [age], speaks in [language] [tone, pace, emotion]: "Line." [Reaction].
```
Kling's own examples follow that form. For instance: `She speaks in English, warmly and without hurry: "..."`. Voiceover goes in the audio block with timed lines (`0.8s: "Red."`).

Rules (all versions unless marked):
1. Identify every speaker explicitly, unique names, no pronouns.
2. Voice quality AND pace (soft, cheerful, whisper, raspy; slow, steady, rapid, halting); on 4.0 also age and emotion. Skip voice description entirely for characters with a bound voice.
3. Under 12 words per 5 s shot, under 20 per 10 s. (3.0 measured limit; 4.0 lip-sync is reported much better, keep it as a safe default until tested.)
4. Line physically close to the speaker's name.
5. Physical action around dialogue, characters should not just stand and talk.
6. Timing words control rhythm and speaker switches: "Immediately," "Pause," "After a beat". On 4.0 Kling also says lines must not overlap.
7. Languages. **3.0 (legacy):** EN, ZH, JA, KO, ES only; others auto-translate to English. **4.0:** adds PT, DE, FR, HI "and more", accents (American, British, Indian English) and Chinese dialects. Languages outside the list (Turkish, for example) are unverified on 4.0: test, or produce the voice outside Kling.
8. **4.0:** burned-in subtitles appear only when asked for; otherwise write "no subtitles".

---

## SILENT SHOTS

Kling animates mouths by default.

**3.0 (legacy):** switch audio off and open the prompt with a silence lock, repeated at the end:
```
Silent scene. No character speaks. No lip movement. No mouth animation. No talking. Mouths stay completely closed throughout.
```
Add frame-state freeze ("mouth and lips remain frozen in their starting closed state for the entire duration") and a positive alternative ("only soft natural breathing through the nose"). Elders, wizards, narrator-type faces are the worst offenders.

**4.0:** audio cannot be switched off and Kling advises few negatives. Use the positive form plus the audio policy:
```
Nobody speaks; no dialogue. [Name]'s mouth stays gently closed the whole time; only soft breathing through the nose and slow blinks. Audio: [ambience only], no background music.
```
If a mouth still moves, add the 3.0 frame-state sentence once, and listen to the downloaded file.

---

## PHYSICS AND STABILITY LOCKS (Positive Framing)

- Walking: "each step lands heel-first with visible weight transfer", "feet press firmly on the path". Prevents AI moonwalk.
- Hands: always anchored to objects. Unanchored hands cause extra fingers and distortion (Kling's own 4.0 examples still guard against extra fingers).
- Rigidity: "objects remain solid", "keep proportions", "maintain scale", "preserve silhouette". Prevents warping and morph.
- Identity: "facial features remain stable and consistent throughout".
- Micro-movements: everything visible gets a subtle motion (breathing, blinking, hair sway, leaves rustle, water flows, flames flicker). Nothing frozen.
- **4.0:** physics is better but not complete (a crushed box deforms only briefly, a candle does not melt in testers' runs). Describe the physical result and how long it lasts, or pin the end state as a keyframe. Hard stunts tend to be simplified; pin the key moment or use a video reference.

---

## CAMERA QUICK REFERENCE

| Movement | Term | Best for |
|---|---|---|
| Still | Static camera / locked tripod | Dialogue, emotion, close-ups |
| Toward | Slow push-in / dolly forward | Intimacy, discovery |
| Away | Pull back / dolly back | Reveals, endings |
| Rotate horizontal | Pan left/right | Following, reveals |
| Rotate vertical | Tilt up/down | Height, sky, small things |
| Follow | Tracking shot | Walking, adventure |
| Rise | Crane up / boom up | Epic reveals |
| Descend | Crane down | Arrivals |
| Circle | Orbit / arc | Introductions |
| POV | FPV | Immersion |
| Lateral | Truck left/right | Parallel movement |

- **3.0 (legacy):** max 2 combined movements.
- **4.0:** one main camera move per shot; split extra moves into separate shots. When the camera moves a lot, the subject moves a little, and the other way round. Push-in, pull-out, pan, truck, tracking and orbit are officially "more natural and stable". No separate camera-control parameter is documented; camera goes in the prompt. Kling's own examples state optics and handling literally ("24mm, 74° horizontal FOV, low-angle environmental wide", "obvious physical handheld instability").
- Start camera moves 0.5 to 1 s into the shot, let them settle before the cut. Match camera speed to emotional tone.
- Name what the camera shows ("close-up on her hands"), not an effect ("a revealing shot").

## FRAMING TYPES

Extreme wide (establishing), wide (full character + environment), medium (waist up, dialogue), medium close-up (chest up, emotion), close-up (face), extreme close-up (eyes/hands, discovery), macro (tiny detail).

Multi-shot progression: contrast consecutive framings (Wide > Medium > Close-up, or Close-up > Wide). Never two similar framings back to back.

---

## NEGATIVES AND CONSTRAINTS

- All versions: one prompt, no separate negative field.
- **4.0 official:** "Negative prompts can increase the likelihood of errors." Necessary ones: "no subtitles" and "no background music". Rewrite the rest as what you DO want ("the dog keeps its eyes on the ball", not "don't let the dog look at the camera").
- Short concrete boundaries are fine and appear in Kling's own examples ("no cuts", "no watermarks, no UI"). Long abstract "no X" lists are weak.
- Avoid abstract quality words ("premium look", "cinematic feel", "vintage"); name light, material, composition.
- Animation styles: explicitly exclude photorealism.

---

## REFERENCES (4.0 Omni-Ref)

- App: `@Image1`, `@Video1`, `@Element1`, numbered in upload order. MCP: `图片1`, `视频1`, `音频1`, `<<<element_id>>>`.
- One job per asset, plus what it must NOT pass on ("@Video1 provides only the fighting moves and timing; take appearance from @Image1 and @Image2").
- Editing: start with "Edit @Video1" and add "Keep everything else unchanged" plus a list.
- Storyboard references: follow shot order and framing, do not draw the grid, titles or notes.
- Only voice can be uploaded as audio; music and SFX are written in the audio block.

---

## MOTION CONTROL (Different Rules)

Motion comes from the reference video. The prompt must NOT describe motion. Prompt is for: character identity descriptors, environment, lighting, style. Reference video: single character, one continuous shot, no cuts, no camera moves, 3 to 30 s, moderate speed. Character image framing must match reference framing (full-body vs half-body).

**4.0:** a video reference inside Omni-Ref can also carry action, performance, camera path and pacing, and it can be combined with character images, but then the prompt must say which parts of the video to take and which to ignore.

---

## DO / DON'T

DO: think in cinematic intent, micro-movements everywhere, anchor hands, walking physics, element binding (Omni-Ref on 4.0), start/end frames and keyframes for movement, vary durations and framing, motivate the camera, set the duration explicitly, write the audio policy, write the cut policy, identical labels, timing words, split what struggles.

DON'T: re-describe the image in I2V, leave a long 4.0 clip under-described, stack actions in one shot, stack camera moves, cram a story into one prompt, mix "Shot" and "Scene", describe motion in Motion Control prompts, let hands float, write "walks" without ground contact, repeat the same framing consecutively, pile up negatives. 3.0 (legacy): exceed 40 words in I2V.
