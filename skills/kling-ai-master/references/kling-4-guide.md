# KLING 4.0 GUIDE (October 2026), project-agnostic

Researched 2026-10-18, three days after the full launch. On 2026-12-04 the MCP was measured again and three
official pages were spot-checked; lines changed by that pass carry "Dec 4" in their tag. Read this before any Kling 4.0
job. Project rules (a project's `CLAUDE.md` or a project skill) layer their own style, speed, audio and character
rules on top and win on conflict.

## 0. Evidence tags and which source wins

- **[OFFICIAL]** Kling's own pages: the Kling 4.0 User Guide (kling.ai/quickstart, Oct 14 2026; the page carried
  the date Nov 4 2026 when checked again on Dec 4), Kling blog posts (Sep 30 and Oct 16 2026), the feature page, and the
  two launch press releases (Oct 16 2026).
- **[MCP-MEASURED]** `references/kling-4-mcp-spec.md`, read from the official Kling MCP `who_am_i` on 2026-10-18
  and again on 2026-12-04.
- **[COMMUNITY, source, date]** creator tests, platform blogs, press hands-on pieces.
- **[UNVERIFIED]** could not be confirmed. Test before relying on it.
- **[RECOMMENDATION]** this guide's working rule, derived from the above, not measured by anyone yet.

Short names inside the tags: "guide" and "FAQ" are the Kling 4.0 User Guide and its FAQ section; "vs blog" is the
"Kling 4.0 vs 3.0" post; "keyframe blog", "prompt blog" and "transitions blog" are the three Kling blog posts with
those subjects. Section 11 lists every source in full.

Precedence: for an MCP job, the MCP spec wins. For an app job, what the app UI shows on the day wins. Web pages
come after both. Launch-week sources disagree with each other in several places; every disagreement is written
down below instead of being smoothed over.

Caution on the community layer: the full model has been public since the evening of Oct 15 (Beijing time). Most
"reviews" were written before that, many by invited early-access testers or by platforms that resell models. Only a
handful of pieces report real 4.0 generations, and several of those tested Flash, not the full model.

---

## 1. Release status (as of 2026-10-18; MCP rows updated 2026-12-04)

| Item | Status | Tag |
|---|---|---|
| Announcement + spec sheet | Sep 28 2026 | [OFFICIAL blog Sep 30] |
| Kling 4.0 Flash | Early access from Sep 28 for a limited group (reported as Ultra yearly members) | [OFFICIAL blog Sep 30; COMMUNITY kie.ai Oct 16] |
| Full Kling 4.0 on klingai.com | Live from Oct 15 evening, global announcement Oct 16 | [OFFICIAL press releases Oct 16] |
| Kling MCP and CLI | 4.0 integrated; MCP default model is `kling-video-v4_0`; Flash has its own id, `kling-video-v4_0_flash` | [OFFICIAL press release; MCP-MEASURED Dec 4] |
| Developer / enterprise API | "Soon", no date, no published model id or price | [OFFICIAL press release Oct 16] |
| 10-bit HDR (1080p and 4K) | Marked "coming soon" in the user guide, still so in its Nov 4 version; the MCP lists an `hdr` option for 1080p and 4K, untested | [OFFICIAL user guide + press release; MCP-MEASURED Dec 4] |
| Video extension to 2 minutes | Coming soon (still so in the Nov 4 guide) | [OFFICIAL] |
| 4K on 4.0 | Listed for members on the MCP since the Dec 4 measurement, see below | [MCP-MEASURED Dec 4] |
| 21:9 | Available in the MCP and listed as live in the user guide; the press release calls it "will also support" | [MCP-MEASURED; OFFICIAL] |

**4K on 4.0.** At launch the sources disagreed: the Oct 14 user guide listed 720p, 1080p and 4K, the Oct 16 press
release said Kling 4.0 "will also support" 4K, 1080p and 21:9, the MCP on Oct 18 did not enable 4K, and launch-day
pricing posts only showed 720p and 1080p [COMMUNITY juejin Oct 17]. On 2026-12-04 the MCP lists `4k` for members on
all three 4.0 tools, and the user guide still lists 720p / 1080p / 4K [MCP-MEASURED Dec 4; OFFICIAL]. No 4.0 4K
rate or 4K output was measured for this guide: read the live quote and check the first file. 3.0 and 3.0 Omni
offer 4K too. Flash stays at 720p.

---

## 2. What is new in 4.0 compared with the 3.0 series

| Area | 3.0 / 3.0 Omni / 3.0 Turbo | 4.0 | Tag |
|---|---|---|---|
| Duration per generation | 3 to 15 s | 3 to 30 s, 1 s steps | [OFFICIAL vs blog; MCP] |
| Default duration | 5 s on the MCP | **10 s** | [OFFICIAL guide; MCP-MEASURED Dec 4] |
| Frame control | first frame, first + last frame | first, first + last, last only, plus **middle keyframes**: up to 10 images in total | [OFFICIAL; MCP: first + tail + keyframe_1..10, max 10 images] |
| Resolution | 720p, 1080p, 4K (3.0 4K is 30 credits/s) | 720p, 1080p, 4K (1080p and 4K for members on the MCP; section 1) | [OFFICIAL credit guide Jul 28; MCP-MEASURED Dec 4] |
| Dynamic range | 8-bit SDR | 8-bit SDR; the guide's spec table lists 10-bit HDR at 1080p and 4K while its highlights still say "coming soon"; the MCP exposes `hdr` (untested) | [OFFICIAL; MCP-MEASURED Dec 4] |
| Aspect ratios | 16:9, 9:16, 1:1 | adds **21:9** (marked "new" in the spec tables); Auto (Auto not available on the MCP keyframe entry) | [OFFICIAL blog Sep 30; COMMUNITY fal Sep 29; MCP] |
| Audio | single channel, can be switched off | **two-channel stereo**, generated by default, **no toggle in the app**; no `enable_audio` argument on MCP 4.0 image_to_video | [OFFICIAL vs blog + guide FAQ; MCP] |
| Dialogue languages | ZH, EN, JA, KO, ES | adds **PT, DE, FR, HI** "and more"; accents: American, British, Indian English; Chinese dialects incl. Cantonese, Sichuanese, Beijing, Taiwanese, Northeastern | [OFFICIAL guide + press release]. One spec table copy names Indonesian [COMMUNITY Atlas Oct 10, unconfirmed] |
| Lip-sync | drift on long lines was the known 3.0 weakness | "more accurate"; testers report drift largely gone | [OFFICIAL; COMMUNITY MindStudio Oct 2 (Flash), 163.com Oct 16] |
| Prompt length | not published | **8,000 tokens** | [OFFICIAL] |
| Short prompts | not documented for 3.0; an older Kling guide describes a separate "Enhance Prompt" option [UNVERIFIED which version] | model **expands** a short prompt (storyline, blocking, camera); a detailed prompt is **followed faithfully** | [OFFICIAL guide] |
| Multi-shot | switch: auto or Custom Multi-Shot, up to 6 shots / 15 s | **on by default, no toggle**, the model splits shots itself ("Smart Storyboard"); you steer it in the prompt | [OFFICIAL guide FAQ]; MCP omni `prefer_multi_shots` must be true |
| Reference images / elements | 7 without video, 4 with a video (Omni) | up to 10 images, up to 7 elements (max 3 video elements, source 3 to 8 s) | [OFFICIAL; MCP] |
| Reference video | 1 clip, 3 to 10 s (3.0 Omni) | up to 5 clips, 30 s combined (shared with editing videos and video elements) | [OFFICIAL; MCP-MEASURED Dec 4] |
| Voice references | element-bound voice | up to 3 voice profiles, 5 to 30 s each; only voice can be uploaded, music and SFX come from the prompt | [OFFICIAL guide FAQ; MCP audio_1..3] |
| Total references per task | 7, or 1 video + 4 | 15 | [OFFICIAL; MCP] |
| On-screen text | strong | multilingual text, logos, emoji, stays clearer during camera moves | [OFFICIAL] |
| Editing existing footage | through 3.0 Omni | built in: "Edit @Video1", up to 5 clips | [OFFICIAL] |
| Creative Recreation | n/a | borrow pacing and shot structure of a reference video, replace cast/product | [OFFICIAL] |
| Motion | | steadier large motion, fights, sports, fast camera; physics improved but not perfect | [OFFICIAL; COMMUNITY juejin Oct 17, 163.com Oct 16] |
| Camera | | push-ins, pull-outs, pans, trucking, tracking, orbits "more natural and stable" | [OFFICIAL] |
| Frame rate | | **not published** by anyone | [UNVERIFIED] measure the first output with ffprobe |
| Generation time | | not published; Flash described as faster | [UNVERIFIED; OFFICIAL for Flash] |

### Flash tier

- [OFFICIAL guide FAQ] Flash: quick iteration, up to **20 s**, **720p**, **no first-and-last frames, no multiple
  keyframes**. Text-to-video, image-to-video from a first frame, and Omni Reference are listed as supported.
- [MCP-MEASURED Dec 4] Flash is selected by its own model id, `kling-video-v4_0_flash`, on `text_to_video`,
  `image_to_video` (a first frame is required; no `tail_image`, no `keyframe_*`) and `omni_ref_video` (no audio
  inputs listed; reference videos 3 to 20 s). 3 to 20 s, 720p only, no `hdr`.
- [OFFICIAL guide, Nov 4 version] Flash outputs 8-bit SDR (first reported by Atlas Cloud, Oct 10).
- Consequence: Flash can rehearse wording, action and camera, but it cannot rehearse a keyframe transition.

### Cost (read the live quote before every job; no official 4.0 rate card found)

| Item | Figure | Tag |
|---|---|---|
| 4.0 at 1080p | about 15 credits/s; 30 s = 450 credits | [COMMUNITY: one measured run (Khazix) via kie.ai Oct 16; juejin Oct 17] |
| 4.0 at 720p | about 10 credits/s | [COMMUNITY kie.ai Oct 16, arithmetic only] |
| 4.0 at 4K, or with `hdr` | not measured; read the live quote | [UNVERIFIED] |
| 4.0 Flash at 720p | 6 credits/s; 20 s = 120 credits | [COMMUNITY smzdm Oct 4; DEV/ReelDance Oct 16] |
| Omni-Ref on 4.0 | billed per second, **input video seconds count toward the bill** (by that rule a 30 s output with a 10 s reference video would bill 40 s; derived, not measured) | [MCP-MEASURED for the rule] |
| Audio | no audio-off discount exists on 4.0 because audio cannot be switched off | [derived from OFFICIAL FAQ] |
| 3.0 for comparison | 720p 6 (audio off) / 9 (on); 1080p 8 / 12; 4K 30 credits/s | [OFFICIAL 3.0 guide; OFFICIAL credit guide Jul 28] |
| Refunds | jobs that FAIL are refunded; completed but glitched outputs are not | [COMMUNITY myclaw Oct 16 citing Kling policy] |
| Credit price | about 66 credits per USD | [COMMUNITY myclaw Oct 16, marcandrews] |

---

## 3. Entry points: how the app and the MCP map onto each other

**App [OFFICIAL guide].** Two entry points that **cannot be combined in one task**:

1. **Omni Reference** (default): text, images, videos, voice profiles, elements. Also covers text-to-video. Use
   it for reference assets, character consistency, editing, recreation, open ideas.
2. **Keyframes**: **images only** (first frame, first + last, last only, middle frames at any timeline position).
   No reference assets. The aspect ratio follows the first keyframe. This is the old image-to-video workflow.

**MCP [MCP-MEASURED].**

| MCP tool + model | Equals app entry | Inputs |
|---|---|---|
| `image_to_video`, `kling-video-v4_0` | Keyframes | `first_image`, `tail_image`, `keyframe_1`..`keyframe_10` in time order, max 10 images total, each up to 30 MB, aspect 2:5 to 5:2. **No elements. No enable_audio.** Omit `aspect_ratio` when a first image is given |
| `text_to_video`, `kling-video-v4_0` | Omni Reference, text only | no subjects/elements |
| `omni_ref_video`, `kling-video-v4_0` | Omni Reference | `image_1..10`, `video_1..5`, `audio_1..3`, up to 7 `elements` (`<<<id>>>` in the prompt), max 15 combined, `prefer_multi_shots` true, `enable_audio` OR `keepOriginalSound` |

All three 4.0 tools take `resolution` 720p / 1080p / 4k (1080p and 4k for members) and `hdr` none / hdr. Flash is
the same three tools with model `kling-video-v4_0_flash` and tighter limits [MCP-MEASURED Dec 4; details in
`kling-4-mcp-spec.md`].

**Reference syntax.**
- App: assets are numbered in upload order and called as `@Image1`, `@Video1`, `@Element1` [OFFICIAL guide; spacing
  in Kling's own examples varies, "@Video 1" also appears].
- MCP: images `图片1`, videos `视频1`, audio `音频1`, elements `<<<element_id>>>` where the subject appears [MCP-MEASURED].
- 3.0 Omni used `@Name` for elements and plain names on 3.0 standard [legacy, see platform guide].

**Consequences.**
- A character **element and keyframes cannot be used together on 4.0** in one job. Choose:
  (a) Keyframes entry, where identity comes from the keyframe images themselves (generate every keyframe in an image
  tool with the same character references, same light, same ratio), or
  (b) Omni Reference with elements and a timed prompt, without pinned frames, or
  (c) 3.0 / 3.0 Omni image_to_video with a start frame plus a subject. On the MCP an image subject can be bound
  on the image_to_video models that list `elements` (3.0, 3.0 Omni, O1); a video subject only on 3.0 and 3.0 Omni,
  not on O1 [MCP tool description, read Dec 4]. In the 3.0 app, up to 3 elements bind to a start frame [OFFICIAL,
  July 2026].
- [UNVERIFIED] The guide also says "Keyframe-to-Video" is available through Omni Reference, while saying the two
  entries cannot be combined. Whether "Use 图片1 as the first frame" inside `omni_ref_video` really pins frame one is
  untested. Test once at 720p, 5 s before building on it.
- [UNVERIFIED] The MCP keyframe slots carry order, not timestamps. Timing comes from the prompt's time ranges. Test
  whether the model honours prompt timing for MCP keyframes before a 30 s job.

---

## 4. Which model when

| Need | Pick | Why |
|---|---|---|
| Long continuous take, 16 to 30 s | 4.0 | only model above 15 s [OFFICIAL; MCP] |
| A controlled path through mid poses (A, then B, then C) | 4.0 `image_to_video` with keyframes | new in 4.0 [OFFICIAL; MCP] |
| Locked character element (and bound voice) in a 4.0 clip | 4.0 `omni_ref_video` | 4.0 i2v has no elements [MCP-MEASURED] |
| Element + start frame in the same job | 3.0 or 3.0 Omni `image_to_video` (image subject, or a video subject; on `image_to_video`, video subjects work on these two models only) | combination not possible on 4.0 [OFFICIAL; MCP tool description, Dec 4] |
| 4K delivery | 4.0, 3.0 or 3.0 Omni (members) | all three list `4k` on the MCP [MCP-MEASURED Dec 4]; 3.0 4K is 30 credits/s, the 4.0 4K rate is not published, so read the quote |
| Shot must be guaranteed silent | 3.0 with audio off, or 4.0 and mute in post | the 4.0 app has no audio toggle [OFFICIAL FAQ]; MCP 4.0 image_to_video has no `enable_audio`; MCP `omni_ref_video` exposes `enable_audio`, but what `false` does on 4.0 is untested [MCP-MEASURED; UNVERIFIED] |
| Cheap drafts of wording, action, camera | 4.0 Flash (text, first frame or Omni Reference; no tail frame, no keyframes) or 3.0 Turbo | Flash 6 credits/s at 720p [COMMUNITY]; 3.0 Turbo launched Jun 17 2026, up to 1080p, audio included [COMMUNITY Atlas Cloud] |
| Rehearsing a keyframe transition | 4.0 full at 720p, short duration | Flash has no keyframes [OFFICIAL] |
| Short, strictly prompt-led clip with exact per-shot durations | 3.0 Custom Multi-Shot, or 4.0 with explicit shot headers | Kling itself says 3.0 stays useful for short, prompt-led and Multi-Shot work [OFFICIAL vs blog Sep 30] |
| Copy movement, choreography or camera path from a video | 4.0 Omni Reference with a video reference ("Reference the fighting moves and attack timing in @Video1") | [OFFICIAL]; the separate Motion Control tool also remains [MCP tool list] |
| Edit an existing clip (remove, replace, restyle) | 4.0 Omni Reference, prompt starts "Edit @Video1" | [OFFICIAL] |
| Dialogue in a language outside the 4.0 list (Turkish, for example) | none natively | [UNVERIFIED on 4.0]; 3.0 auto-translated unsupported dialogue into English. Generate the voice outside Kling and lip-sync, or keep the shot non-speaking |

---

## 5. Prompt rules for 4.0

### 5.1 How 4.0 reads a prompt (the change that matters most)
[OFFICIAL guide] Kling states both halves. A simple prompt is expanded by the model, which adds storyline, blocking
and camera moves of its own. A description that is already clear enough is followed as written, with nothing
added.

What this changes:
- A thin prompt is no longer a "safe, calm" prompt. With a 10 s default and shot splitting on, a one-line prompt
  invites invented business, extra cuts and camera moves. Early testers saw exactly that: unprompted gestures and an
  invented jacket [COMMUNITY MindStudio Oct 2, Flash].
- For controlled work (children's content, brand work) write every beat, say what stays still, and state the camera
  and the cut policy. Silence about something is permission.
- Everything you write gets executed, contradictions included. Re-read for conflicts (static camera plus fast push-in,
  close-up that also shows the whole valley) [OFFICIAL prompt blog Oct 16].

### 5.2 Length
- Limit 8,000 tokens; Kling says longer is not always better [OFFICIAL keyframe blog].
- Kling's method: start with one sentence covering subject, scene, action and emotion, then add only what matters:
  camera, timing, audio, preservation requirements [OFFICIAL guide FAQ].
- Scale the action to the duration. A clip over about 6 s needs several ordered beats; one beat every 2 to 3 s is a
  starting ratio [COMMUNITY ScreenWeaver Oct 15, not tested on 4.0].
- [RECOMMENDATION] Working bands: 5 s simple keyframe/I2V clip 25 to 50 words; 10 s 60 to 120 words; 30 s written as
  timed blocks, roughly 150 to 350 words. A creator's 30 s fight used about 1,000 characters and worked
  [OFFICIAL blog, Johnson Sheng Oct 2].

### 5.3 Structure
- Single prompt [OFFICIAL prompt blog Oct 16]: Subject + Action and Motion + Environment + Camera Movement + Lighting +
  Style and Pacing + Constraints. Kling's Sep 30 version: Subject + Action + Setting + Camera + Lighting + Pacing + Sound.
- Omni Reference [OFFICIAL guide], four blocks in this order:
  `[Asset Roles]` what each @asset provides and what it must NOT pass on.
  `[Overall Settings]` scene, materials, visual style, camera tone.
  `[Sequence of Events]` timed segments: visuals, action, emotion, camera movement, closing shot.
  `[Audio]` dialogue or voiceover, ambience, music, sound effects.

### 5.4 Frames and keyframes
- The golden rule survives: never re-describe what the frames already show. Describe motion and change between them
  [OFFICIAL keyframe blog: the keyframes fix the important moments, the prompt covers how the video gets from one
  to the next].
- Official opening phrases [OFFICIAL guide]:
  - first frame: "Use @Image1 as the first frame", then what happens next.
  - first + last: "Use @Image1 as the first frame and @Image2 as the last frame", then the process in between.
  - last only: "Use @Image1 as the last frame", then what happens before it.
  - middle frames: one line per segment, time range then "Keyframe N:" then what happens (Kling's own separator is a
    vertical bar: `0-4s | Keyframe 1: ...`).
- On the MCP, the slots replace the @ names. Write "Begin exactly on the first frame and end exactly on the last
  frame" [phrase from COMMUNITY Atlas Oct 9] and refer to "keyframe 1", "keyframe 2" in the time ranges
  [RECOMMENDATION, mapping UNVERIFIED].
- Event order in the prompt must match keyframe order and timing; if a keyframe sits at 6 s, do not describe it at
  10 s [OFFICIAL keyframe blog; COMMUNITY eachlabs Oct 7].

### 5.5 Time codes and shots
- Official examples write segments as `0.0-3.0s`, cut instructions as "Hard cuts at 3.0, 5.0, 8.0, 10.0, and 11.0
  seconds", and shot headers in two styles: duration only (`Shot 1 (5s):`) and range (`SHOT 1, 0.0-4.0s:`; Kling
  uses a long dash after the number, this skill writes the range in brackets: `Shot 1 (0-4s):`) [OFFICIAL guide].
- Keep ranges contiguous and non-overlapping, one main action per range [OFFICIAL keyframe blog; COMMUNITY Pixo Oct 16].
- The word is still "Shot", never "Scene".

### 5.6 Multi-shot and single takes
- Multi-shot is ON by default with no toggle; the model splits shots and paces them from the content
  [OFFICIAL guide FAQ]. On the MCP, `prefer_multi_shots` must stay true for omni_ref_video [MCP-MEASURED].
- One take: say so in plain words. Kling's own examples spend a full sentence on it: the whole video is one
  continuous shot of a named kind (a lateral tracking shot, a master shot), "with no cuts, angle changes, or scene
  changes" or "with no visible cuts" [OFFICIAL guide].
- It is not a switch. Users report cuts despite continuous-shot wording [COMMUNITY DEV/ReelDance Oct 16 citing a
  Reddit report; Atlas Oct 9]. Reduce the risk: one subject, one action, one camera rule, one end state, and a
  "locked tripod camera" when the camera is static. If it still cuts, plan an edit point or a bridge clip.
- Deliberate cuts: write Shot headers with durations or "Hard cut at 4.0s", and cut on action or on a sound cue
  [OFFICIAL guide examples].

### 5.7 Negatives
- Still one prompt, no separate field.
- [OFFICIAL guide] "Negative prompts can increase the likelihood of errors." The only negatives it calls necessary:
  "no subtitles" and "no background music". Describe what you want instead: not "Don't let the dog look at the
  camera" but "The dog keeps its eyes on the ball the whole time."
- Kling's own long examples still carry a few concrete exclusions ("no subtitles, no watermarks, no UI", "No hard cuts,
  white flashes, page-turn effects", "no cuts"). So: short, concrete boundaries are fine; long lists of abstract
  "no X" are weak [COMMUNITY Pixo Oct 16].
- [RECOMMENDATION] End a 4.0 prompt with at most one short line of exclusions: the audio and subtitle policy, the cut
  policy if needed, and one or two concrete items that failed in a previous take. Turn everything else into positive
  description ("anatomically correct hands holding the cup" instead of "no extra fingers").

### 5.8 Concrete words only
Avoid "premium look", "cinematic feel", "vintage feel", "epic movement", "dynamic energy". Name the light, the
material, the composition, the visible motion [OFFICIAL guide; OFFICIAL prompt blog].

### 5.9 Camera
- No separate camera-control parameter is documented for 4.0; camera lives in the prompt text [COMMUNITY eachlabs
  Oct 7; the MCP spec lists none].
- Kling's examples write optics and handling literally: "24mm, 74° horizontal FOV, low-angle environmental wide",
  "All cameras have obvious physical handheld instability" [OFFICIAL guide].
- One main camera move per shot; split extra moves into shots. When the camera moves a lot, the subject moves a little,
  and the other way round [COMMUNITY ScreenWeaver Oct 15, citing Kling's 3.0 guidance].
- Stable moves on 4.0: push-in, pull-out, pan, truck, tracking, orbit [OFFICIAL].

### 5.9b Motion verbs and speed
- Movement cues must describe what the viewer can see; "dynamic energy" or "epic movement" gives the model nothing to
  animate, and pace words only work when they show up in the scene [COMMUNITY ScreenWeaver Oct 15, citing Kling's guide].
- [RECOMMENDATION] Show speed through visible evidence: "walks at a calm pace, each step lands heel-first", "leaves
  drift down slowly", "the cart rolls to a stop over two seconds". Physics verbs (accelerates, eases, settles, comes to
  rest) read better than adverbs alone.
- [RECOMMENDATION] 4.0 is tuned for fast action and fast camera work [OFFICIAL]. A project that wants calm motion must
  say so in every beat; do not rely on the model's default energy.
- Power verbs for transitions (glides, drifts, blooms, emerges, settles) still apply; see `kling-transitions.md`.

### 5.10 Dialogue and voiceover
- Write the line in quotation marks in the target language. Describe the speaker before the line: age, tone, pace,
  emotion, and name the language. Kling's examples follow one form: who, "speaks in [language]", the manner, a
  colon, then the quoted line [OFFICIAL guide]. For instance: `She speaks in English, warmly and without hurry: "..."`.
  Kling's 4.0 examples use no bracketed speaker tags.
- [RECOMMENDATION] With two or more characters, keep the 3.0 discipline: unique names, action before the line, line
  next to the name, no pronouns. Nothing on 4.0 says this stopped mattering.
- Voiceover goes in the audio section with timed lines, Kling's pattern: `AUDIO VOICEOVER: [who] speaks in English
  ... 0.8s: "Red." 2.0s: "Red like the apple."` [OFFICIAL guide, counting example; the sample lines are this guide's].
- Burned-in subtitles only on request (font size, alignment, timing); otherwise write "no subtitles" [OFFICIAL guide].
- A bound voice (voice profile or video element) wins; do not re-describe its tone [carried from 3.0].
- Kling's tourist example says dialogue lines must not overlap [OFFICIAL guide].

### 5.11 Audio is always on
- [OFFICIAL guide FAQ] Audio-visual synchronization is on by default, with no toggle. [MCP-MEASURED] No
  `enable_audio` on 4.0 image_to_video; omni_ref_video has `enable_audio` or `keepOriginalSound`.
- Only voice can be uploaded; background music and sound effects are generated from the prompt, so describe them in
  the audio block [OFFICIAL FAQ].
- Write an explicit audio policy in EVERY 4.0 prompt, for example: "Audio: no dialogue, no background music; soft
  wind through leaves and distant birdsong only." Then listen to the downloaded file. A "no music" line is not a
  guarantee [COMMUNITY Atlas Oct 9; myclaw Oct 16 snippets].
- Stereo is real but left/right placement was weak in one test [COMMUNITY 163.com Oct 16]. Sound effects are a
  weaker area [OFFICIAL blog, Oasis Oct 10]. For precise spatial sound or SFX, mix in post.
- Silent characters: describe it positively and add the dialogue policy: "Nobody speaks. Mouths stay gently closed;
  only soft breathing and blinking." [RECOMMENDATION, the 3.0 silence-lock idea in 4.0's positive style]

### 5.12 References
- Give every @asset one job and say what it must not pass on: "@Video1 provides only the movement and camera rhythm;
  do not take its people, clothing or setting." [OFFICIAL guide: assign roles, exclude carry-over explicitly;
  COMMUNITY Pixo Oct 16 lists motion references leaking people and setting as a failure].
- Undefined roles give less predictable results [OFFICIAL].
- Keep the asset order fixed and labelled; changing input order changed results in a community test
  [COMMUNITY Atlas Oct 13].
- Storyboard references: tell the model to follow shot order and framing and NOT to draw the grid, titles, arrows or
  notes [OFFICIAL guide].
- Character packs: one subject per image, even light, clean front view plus side and back views; one clear identity
  reference beats several conflicting ones [COMMUNITY eachlabs Oct 7; Atlas Oct 16].

### 5.13 Style
- When you name an animation style, also rule out photorealism in so many words; otherwise the output can mix the
  two looks [OFFICIAL guide].
- Kling's own examples name studios. This skill's default stays descriptive style language without brand, studio or
  artist names; project rules decide.

### 5.14 Editing
- Start with "Edit @Video1". "Reference @Video1" may be read as reference generation instead [OFFICIAL].
- Add "Keep everything else unchanged" and list what must stay [OFFICIAL].
- Split big edits into passes (people and text first, then background and grade); in one test an added person looked
  stiff and the background jumped during a style change [COMMUNITY 163.com Oct 16].

---

## 6. Keyframe workflow, step by step

1. **Write the story as beats on a timeline** with times. Kling's 30 s example puts keyframes at 0, 6, 12, 20, 28 s
   [OFFICIAL keyframe blog].
2. **Choose keyframes only where the visible state must change.** Ask of each: what must the viewer see at this moment?
   Removal test: delete it, keep it only if an important state would otherwise go unchecked [OFFICIAL; COMMUNITY Atlas Oct 13].
   Using all 10 because you can is a listed mistake [OFFICIAL].
3. **Build the keyframe images first**, in an image tool, from the same character references: same aspect ratio, same
   light direction, same palette, same lens feel. Change ONE thing per keyframe [OFFICIAL "changing too many things in
   one keyframe" is a listed mistake; COMMUNITY Seedance blog worked example].
4. **Keep neighbours reachable.** Adjacent keyframes must be physically and narratively plausible neighbours; a jump
   from a small room to an outdoor street with new clothes and new light forces the model to invent a big transition
   [COMMUNITY aiidelist Sep 28]. Similar neighbours give continuity, clearly different neighbours give a transition,
   and the size of the difference sets the strength of the change [COMMUNITY Weibo post, date unclear].
5. **Spacing.** Tighter spacing leaves less room for motion: keep motion small in short segments
   [COMMUNITY Weibo]. No official spacing rule exists [OFFICIAL guide is silent].
6. **Write the prompt as timed segments** mapped to the keyframes, describing motion between them and the transition
   type of each joint (continuous move, hard cut, occlusion, fade).
7. **Rehearse the hardest joint alone**: its two keyframes as first + tail, 720p, 5 s.
8. **Review the full clip** at 0, 5, 10, 15, 20, 25, 30 s, then frame by frame across every joint; a planned change
   at the right moment is progression, the same change early is drift [COMMUNITY Atlas Oct 16].

MCP specifics [MCP-MEASURED]: `first_image` is the opening state, `keyframe_1..10` in time order, `tail_image` the
closing state, at most 10 images in total. Numbering may skip. Omit `aspect_ratio` when a first image is present; the
first keyframe sets it. Not on Flash.

Practical proof that keyframes hold: a 10-keyframe age progression (16 to 80) kept order, clothing, hair and
expression per stage, while the same story from one reference image lagged and then jumped [COMMUNITY 163.com Oct 16].
Lesson: when progression matters, draw the states; do not ask the model to invent them.

---

## 7. Transition toolkit for 4.0

The anti-morph rule from 3.0 still holds: give the model a physical event (camera move, occluding object, light,
matched shape, cut on action). What 4.0 adds: you can PIN the bridge frame as a keyframe, cut inside one 30 s
generation, and Kling's guide itself writes transitions per segment ("Hard cut", occlusion, "gentle fade to black",
"one continuous shot", a transformation that "progresses from the edges toward the center").

Placeholders are in brackets. Replace the audio line with the project's audio policy. Use `@Image1` / `@Image2` in the
app; on the MCP use the slot wording shown.

### T1. One continuous move between two states (first + last frame) [confidence: high, mirrors Kling's tracking example]
```
Begin exactly on the first frame and end exactly on the last frame. The entire video is one continuous [lateral tracking shot / slow push-in], with no cuts, angle changes, or scene changes. 0-3s: [character] [first action with a clear endpoint], [breathing, blinking, hair moving]. 3-7s: [main action]; the camera [single move] at [walking pace / a slow, even speed]. 7-10s: [character] settles into the pose of the last frame and [what comes to rest]. Light stays [soft, from the left] throughout. Audio: [ambience only], no dialogue, no background music. No subtitles.
```
App variant first sentence: "Use @Image1 as the first frame and @Image2 as the last frame."

### T2. Hard cut inside one generation, matched on action [confidence: high, Kling's own examples use timed hard cuts]
```
[Scene, light, style in one sentence]. Shot 1 (0-4s): Wide shot. [Character] reaches for [object] on [surface]. Static camera. Shot 2 (4-7s): Hard cut on the reach to a close-up of [character]'s hand closing around [object]. Static camera. Shot 3 (7-10s): Medium shot. [Character] turns toward [window] holding [object]; slow push-in. Same character, same clothing, same light from [side] in every shot. Audio: [ambience], no background music. No subtitles.
```
Contrast framing between shots (wide, close, medium). Cut on movement or on a sound cue.

### T3. Pose-lock set swap with a pinned bridge keyframe [confidence: medium; the method is proven on 3.0 (Artlist), the keyframe version is this guide's 4.0 extension]
Frames: first = character in pose in world A. Keyframe 1 = the same framing with warm light filling most of the frame,
character still faintly visible in the same pose. Tail = same pose, position, scale and framing in world B.
```
Begin on the first frame and end on the last frame. One continuous shot with no cuts. [Character] keeps the same pose, position and scale for the whole video and only breathes and blinks. 0-4s: [light source in world A] grows brighter until soft warm light fills the frame (keyframe 1). 4-7s: the light thins and [world B] appears around [character]. 7-10s: [world B motion: leaves, water, particles]; the camera holds still. Light comes from [side] in every moment. Audio: [ambience], no background music. No subtitles.
```

### T4. Light bloom bridge, reusable asset [confidence: medium-high; 3.0-proven, 4.0 adds the pinned frame]
Make ONE image of a frame almost filled with soft light in the series palette. Use it as `tail_image` of the outgoing
clip and `first_image` of the incoming clip, or as a middle keyframe inside one clip.
- Outgoing ending: "In the final 2 seconds, [light source] blooms and gently overexposes the frame, ending on the last frame."
- Incoming opening: "Begin on the bright first frame; the light fades over 2 seconds to reveal [scene]."
In the edit, a 2 to 3 frame soft flash welds the cut.

### T5. Foreground occlusion wipe [confidence: medium; Kling's guide uses occlusion transitions, the wording is this guide's]
```
0-5s: the camera trucks slowly right along [scene A]. At 5s, [tree trunk / passing figure / door frame] passes close in front of the lens and briefly fills the frame. 5-10s: the frame opens as it clears the lens, revealing [scene B]; the camera keeps the same rightward truck at the same speed and eases to a stop.
```
With keyframes: pin the fully covered frame as a keyframe at the cut time. Watch the object's edges; a gap gives the
edit away [OFFICIAL transitions blog].

### T6. Whip pan [confidence: high in text-to-video, Kling's transitions post shows one; check project camera rules]
```
0-4s: [scene A action]; the camera holds steady. At 4s the camera whips to the right and motion blur fills the frame. The camera keeps travelling right, slows over the next second and settles on [scene B]. One direction and one speed through the whole blur.
```
Kling's own caution: a change of direction or speed mid-blur reads as jarring [OFFICIAL transitions blog].

### T7. Match cut through two keyframes [confidence: medium]
Keyframe at the cut point: [round object A] centred, filling about a third of the frame. Next keyframe right after:
[round object B] at the same centre and size.
```
0-5s: [scene A action]; the camera pushes in slowly until [object A] sits in the centre of the frame (keyframe 1). Hard cut at 5.0s to [object B] at the same position and size (keyframe 2). 5-10s: the camera pulls back slowly to reveal [scene B]. Matched size and centre across the cut.
```

### T8. State progression in one take (day to night, season, growth) [confidence: high, an official 4.0 use case]
Keyframes: the same framing at each state (morning, golden hour, dusk, night). Only the light and sky change.
```
One continuous locked-off shot, no cuts. 0-8s: morning light; [small motions]. 8-16s: the light warms and lengthens toward golden hour (keyframe 1). 16-24s: dusk; [lamps in the windows] switch on one by one (keyframe 2). 24-30s: night; [stars, fireflies] appear and the scene rests (last frame). The camera, the buildings and every object stay exactly in place.
```

### T9. Directed style transformation (live look to painting, storybook, clay) [confidence: high, mirrors Kling's last-frame example]
```
Use the last frame as the final image. One continuous shot with a slow pull-back; no cuts, no flash frames, no wipes. 0-8s: [action in the opening look]. 8-12s: the action pauses on a held composition. 12-15s: the image turns into [target style] starting at the edges of the frame and moving toward the centre, until it matches the last frame.
```
This is the one place where a described transformation is right: the transformation IS the effect. Give it a direction
and a time window. For animation targets, exclude photorealism in the style line.

### T10. Bridge clip between two existing clips [confidence: high, standard practice]
Take the last clean frame of clip A as `first_image` and the first frame of clip B as `tail_image`. Generate only the
connecting clip, 3 to 5 s.
```
Begin exactly on the first frame and end exactly on the last frame. One continuous shot, no cuts. [The one motion that connects them]. Light and colour stay matched to both frames.
```
[COMMUNITY Atlas Oct 9 bridge wording]. Also the fix when a 4.0 clip ends badly or cuts in the wrong place.

### T11. Seamless loop [confidence: high on 3.0, expected to carry]
Same image as first and tail frame. "One continuous shot. [Gentle ambient motion]. The final moment returns exactly to
the opening frame." On 4.0 keep the duration short (3 to 5 s): longer durations invite added story.

### T12. Magical particle swirl with a pinned bridge [confidence: medium]
Bridge keyframe: frame mostly filled with drifting glowing particles in the series palette, with a visible source
(wand, crystal, lantern) at the edge.
```
0-4s: [source] glows and sends particles swirling in from the edges until they fill the frame (keyframe 1). 4-7s: the particles drift apart and dissolve, revealing [scene B]; a few linger and fade. 7-10s: [scene B motion]. Particles move in every frame.
```

### What still morphs on 4.0, and the fix
| Cause | Fix |
|---|---|
| Neighbouring keyframes differ in room, clothes and light at once | Insert an intermediate keyframe, or put a bloom/occlusion frame between them (T3, T4, T5) [COMMUNITY aiidelist Sep 28] |
| All 10 keyframes in a short clip | Fewer keyframes, longer segments [OFFICIAL; COMMUNITY Pixo] |
| Several changes in one keyframe | One change per keyframe [OFFICIAL] |
| Keyframes that act like a mood board (different grades, subjects) | Same grade, same subject, same lens across the set [COMMUNITY Atlas Oct 13] |
| Near-duplicate keyframes | Remove; they add nothing and can stall motion [COMMUNITY Atlas Oct 13] |
| Prompt order differs from keyframe order | Rewrite the timeline to match [OFFICIAL] |
| Animation and photoreal mixing | Exclude photorealism explicitly [OFFICIAL] |
| "morphs into", "transforms into" for a location change | Write a physical event instead (T2 to T7) |

---

## 8. Known failure modes on 4.0 and workarounds

| Failure | Evidence | Workaround |
|---|---|---|
| Cuts inside a "continuous" clip | [COMMUNITY DEV/ReelDance Oct 16 citing Reddit; Atlas Oct 9] | One subject, one action, one camera rule, one end state; Kling's no-cut sentence; plan an edit point or bridge (T10) |
| Invented actions and details in thin prompts | [COMMUNITY MindStudio Oct 2, Flash] | Detailed beats; say what stays still; name what must not change |
| Action simplified (a vault becomes a lean, a forced door becomes an open one) | [COMMUNITY 163.com Oct 16] | Pin the hard moment as a keyframe; use a video reference for the move; split the beat |
| Face features shifting, exaggerated expressions | [OFFICIAL blog, Oasis Oct 10, as a watch item] | One identity reference, identical descriptor block, ask for subtle realistic performance and name the micro-actions |
| Flat performance | [COMMUNITY MindStudio Oct 2] | Concrete physical acting notes per beat (gaze, hands, breath) rather than emotion words |
| Unwanted background music | [COMMUNITY Atlas Oct 9; myclaw Oct 16] | "no background music" (official), check the file, mute or replace in post |
| Weak left/right stereo placement | [COMMUNITY 163.com Oct 16] | Mix spatial sound in post |
| Weak sound effects | [OFFICIAL blog, Oasis Oct 10] | Add SFX in post |
| Storyboard grid, labels or arrows drawn into the video | [OFFICIAL tip; COMMUNITY Pixo Oct 16] | Tell the model not to render grids, titles or notes |
| Motion reference leaks its people or setting | [COMMUNITY Pixo Oct 16] | State that the video gives movement only |
| Extra fingers, warped set positions, a steady camera turning shaky | Kling's own keyframe example guards against these [OFFICIAL guide] | Anchor hands to objects, describe correct anatomy positively, state camera handling once |
| Physics partly right (a crushed box deforms only briefly, a candle does not melt) | [COMMUNITY juejin Oct 17; MindStudio Oct 2] | Describe the physical result and its duration; add a keyframe of the end state |
| Added element looks stiff; background jumps in a style edit | [COMMUNITY 163.com Oct 16] | Edit in passes |
| Soft detail in wide shots | [COMMUNITY myclaw Oct 16 snippets, Flash] | Final at 1080p on the full model |
| Tails, extra appendages, species features appearing | No 4.0-specific report found [UNVERIFIED] | Keep the 3.0 practice: describe the anatomy positively per character, check every take; project rules hold the character rules |
| Text on screen | Improved [OFFICIAL] | Large clean lettering in the source frame; for anything that must be exact, add it in the edit [COMMUNITY TopMediai Sep 30] |

---

## 9. Testing cheaply before a long job

1. Read the live quote before submitting. On the MCP every job is charged; ask before any test job.
2. Set `duration` explicitly every time. The 4.0 default is 10 s, not 5.
3. Do the cheap work first: storyboard and keyframe images in an image tool. Fixing a frame is cheaper than rerolling video.
4. Rehearse only the risk: the hardest beat or the hardest joint, 720p, 5 s. Wording and action can go to Flash
   (no tail frame, no keyframes); a keyframe or tail-frame transition must be rehearsed on the full 4.0 model.
5. Change one variable per rerun. Cap drafts at three per problem [COMMUNITY Atlas Sep 29].
6. Run the full duration at 720p once the parts pass; render the final resolution (1080p or 4K) only for the winner.
7. Omni-Ref: input video seconds are billed too; trim reference videos to the part you need [MCP-MEASURED].
8. Log per run: model id, duration, ratio, resolution, inputs and their order, quoted cost, the defect, keep or reject
   [COMMUNITY Atlas Oct 9 and Oct 16].
9. Review at normal speed, then frame by frame across joints; listen to the downloaded audio separately.
10. Measure the first output's frame rate (`ffprobe`) and write it down; nobody has published it.

---

## 10. Quick diff: 3.0 rules that change on 4.0

| 3.0 rule | 4.0 rule |
|---|---|
| I2V prompt 20 to 40 words, motion only | Still motion only, but length scales with duration; thin prompts get expanded by the model |
| Multi-shot via switch, Custom Multi-Shot up to 6 shots / 15 s | Shot splitting always on; steer it with shot headers, hard-cut times, or the no-cut sentence |
| Audio on/off toggle; silent shot = audio off plus silence lock | Audio always generated; write the audio policy and a positive closed-mouth description; mute in post if needed |
| Five dialogue languages | Nine named languages plus accents; Turkish and others unverified |
| Start/end frames, 5 s sweet spot | Up to 10 frames, 3 to 30 s, default 10 s; rehearse the joint at 5 s |
| Elements bound to the start frame (up to 3) | Elements only through Omni Reference on 4.0; keyframes and references cannot be mixed in one job |
| 4K not on 3.0 web (July note) | 3.0 now offers 4K (30 credits/s); 4.0 lists 4K for members on the MCP since the Dec 4 measurement, rate not published |
| Inline negatives at the end | Kling advises few negatives; keep "no subtitles", "no background music" and only concrete boundaries |

---

## 11. Sources (accessed 2026-10-18 unless a later date is given)

Official (Kling / Kuaishou)
- Kling 4.0 User Guide, kling.ai/quickstart/kling-4-model-user-guide, Oct 14 2026; spot-checked 2026-12-04, when the
  page carried the date Nov 4 2026.
- "Inside Kling 4.0: A Complete Guide to AI Video Creation", kling.ai/blog/kling-4-ai-video-model, Sep 30 2026.
- "Kling 4.0 Multiple Keyframes: How to Control a 30-Second AI Video", kling.ai/blog/kling-4-multiple-keyframes-guide, Sep 30 2026; spot-checked 2026-12-04.
- "Kling 4.0 vs 3.0", kling.ai/blog/kling-4-vs-3, Sep 30 2026.
- Kling 4.0 feature page, kling.ai/feature/kling-4-ai-video-generation, undated.
- "AI Video Prompt Guide", kling.ai/blog/ai-video-prompt, Oct 16 2026.
- "Video Transitions Explained with 10 Types and Examples", kling.ai/blog/video-transitions, Oct 16 2026; spot-checked 2026-12-04.
- Creator pieces on Kling's blog (vendor-selected): Johnson Sheng, Oct 2 2026; Oasis, Oct 10 2026; "The Beat", Oct 15 2026.
- Kling 3.0 Omni native lip sync guide, Jul 3 2026; Kling 3.0 credit cost guide, Jul 28 2026.
- Press releases via GlobeNewswire / Yahoo Finance, Oct 16 2026 (global launch; "next-generation Kling 4.0").
- Kling MCP `who_am_i`, mcpVersion 1.3.3 on 2026-10-18 and mcpVersion 1.3.4 on 2026-12-04 (see `kling-4-mcp-spec.md`).
- Kling MCP tool descriptions (the text each tool carries, for example `image_to_video`), read 2026-12-04; cited in
  tags as "MCP tool description".

Community (hands-on)
- 光子星球 via 163.com, "实测Kling 4.0：长镜头不崩了", Oct 16 2026 (full model, real tests).
- Juejin launch roundup, Oct 17 2026; Juejin hands-on, Oct 6 2026 (early access).
- ifanr / APPSO hands-on, Sep 29 2026 (invited early access, promotional).
- MindStudio "Kling 4.0 First Look", Oct 2 2026 (Flash only).
- DEV Community / ReelDance review, Oct 16 2026.
- kie.ai release analysis, Oct 16 2026 (pricing from a rate card and one measured run).
- SMZDM roundup of Flash pricing, Oct 4 2026.
- Weibo post on keyframe transitions, date unclear.

Community (platform guides, mostly untested on 4.0)
- Atlas Cloud: Flash vs full spec table, Oct 10; Flash problems and fixes, Oct 9; reference images and keyframes,
  Oct 13; 30-second consistency test, Oct 16; credit burn workflow, Sep 29; Kling 3.0 Turbo launch, Jun 17 2026.
- eachlabs, Kling 4.0 Prompting Guide, Oct 7 2026. ScreenWeaver, Kling prompting guide, Oct 15 2026.
- Pixo, Kling 4 Prompt Guide, Oct 16 2026 (updated Oct 17). Morphic how-to, undated, pre-launch.
- fal, "What is Kling 4.0", Sep 29 2026 (pre-launch). OpenArt Kling 4.0 model page, undated, "coming soon".
- aiidelist, Sep 28 2026; TopMediai, Sep 30 2026; JXP, Sep 29 2026; myclaw, Oct 16 2026 (no own generations).
- Let's Data Science, Oct 16 2026; Creaa tracker, Oct 16 2026.
- Seedance blog, "Kling 4.0 keyframes and Omni Reference" (seen via search summary only, undated).

Not found: any Reddit thread content (only cited second-hand), X posts (only cited second-hand), a watchable YouTube
tutorial transcript (one Flash test video exists), Higgsfield or Freepik pages for Kling 4.0, a 4.0 page on
docs.qingque.cn, an official 4.0 rate card, frame rate, generation time, or the developer API schema.
