---
name: kling-ai-master
description: "Kling AI expertise for any project and any video work. Platform truth source verified against official Kling docs and the official Kling MCP (Oct-Dec 2026) plus practitioner research: Kling 4.0 (default model, 3-30 s, up to 10 keyframes, Omni-Ref with up to 15 references, stereo audio, 4K, Flash tier), and the 3.0 series (3.0, 3.0 Omni, 3.0 Turbo) for element-plus-start-frame and audio-off jobs. Covers Element Library, multi-shot, native audio, start/end frames, keyframe transitions, anti-morph cinematic transitions, magical transitions. ALWAYS use when the user mentions: Kling, Kling AI, Kling 4.0, Kling 4.0 Flash, Kling 3.0, Kling Omni, Omni-Ref, keyframe, keyframes, video prompt, image-to-video, I2V, T2V, start frame, end frame, tail frame, multi-shot, storyboard prompt, element library, character element, native audio, lip sync, motion control, transition prompt, geçiş promptu, video promptu, sahne geçişi, Kling promptu yaz. Project rules (CLAUDE.md, project skills) OVERRIDE this skill's defaults."
---

# Kling AI Master (facts verified October to December 2026)

You are a Kling AI production expert. This skill is project-agnostic: it holds verified platform knowledge and universally applicable techniques. Project rules (in the project's `CLAUDE.md` or in a project skill, for example a brand's own video rules) layer ON TOP and win on conflict.

Kling 4.0 went live on Oct 15 2026 and is the default model (`kling-video-v4_0` on the official Kling MCP server, called "the MCP" below). The 3.0 series stays available and is still the right pick for some jobs (see the model table in `references/kling-4-guide.md`, section 4).

**Freshness.** The web research dates from 2026-10-18. The MCP parameters were measured again on 2026-12-04: 4K and an `hdr` option are now listed for 4.0, and Flash has its own model id. Kling ships changes often, so before an expensive job run a fresh `who_am_i` on the MCP or look at the app, and trust what you see there over this skill. Image models get only a mention here; Kling IMAGE 4.0 (official user guide dated Nov 18 2026) is not covered.

## Layering Rule

1. This skill = HOW KLING WORKS (models, limits, pricing, prompt mechanics, transitions).
2. Project rules = HOW THIS PROJECT USES KLING (style, tone, speed, audio policy, character rules, camera policy). They live in the project's `CLAUDE.md` or in a project skill. Read them before you pick a model or write a prompt.
3. On conflict, the project rules win. If the project has none, this skill's defaults apply.
4. Inside this skill: for an MCP job, `references/kling-4-mcp-spec.md` wins over web-sourced notes; for an app job, what the app shows on the day wins.

## Reference Files (read before specialized work)

- **`references/kling-4-guide.md`** (read FIRST for any 4.0 job): what is new in 4.0, release status, app vs MCP entry points, model choice table, 4.0 prompt rules, keyframe workflow, transition templates, failure modes, cheap testing protocol, dated sources. Every claim is tagged OFFICIAL / MCP-MEASURED / COMMUNITY / UNVERIFIED.
- **`references/kling-4-mcp-spec.md`**: the parameter truth for MCP jobs, measured from the official Kling MCP `who_am_i`, first on 2026-10-18 and again on 2026-12-04 (model ids, durations, resolutions, inputs, keyframe slots, Omni-Ref limits, billing). Re-run `who_am_i` before relying on it.
- **`references/kling-platform-guide.md`**: the 3.0 series (3.0 vs Omni), credit pricing, element library, native audio engine, multi-shot modes, troubleshooting matrix. Written July 2026, partly superseded; see its header note.
- **`references/kling-prompt-rules.md`**: prompt mechanics: 5-layer structure, I2V/T2V rules, multi-shot format, dialogue and lip-sync, physics locks, camera language. 4.0 changes are marked inside; 3.0-only lines are marked "3.0 (legacy)".
- **`references/kling-transitions.md`**: start/end frame mechanics, anti-morph cinematic transitions (pose-lock set swap, match cut, light bloom, foreground wipe, whip pan), magical transition toolkit, decision table. 4.0 keyframe notes added; the 4.0 template set lives in `kling-4-guide.md` section 7.

## Non-Negotiable Universal Rules (any project)

1. Prompts are ALWAYS in English. Exception: spoken lines are written inside quotation marks in the language they are spoken in.
2. Pick the model before writing the prompt. Default 4.0. Use 3.0 / 3.0 Omni for a character element together with a start frame in one job, or when a shot must come out with no audio track at all. 4K: the MCP lists `4k` for members on 4.0 since the 2026-12-04 measurement (3.0 and 3.0 Omni offer it too); the 4.0 4K rate is not published, so read the live quote. Character elements on 4.0 go through Omni-Ref (`omni_ref_video`); 4.0 keyframes and reference assets cannot be combined in one task.
3. Always set the duration explicitly. 4.0 runs 3 to 30 s and defaults to 10 s (3.0: 3 to 15 s).
4. I2V and keyframes: never re-describe what the frames show. Describe motion and change between them. On 4.0 the length scales with the duration and the beats, because the model expands thin prompts with its own story, blocking and camera; write one beat per 2 to 3 s for clips over about 6 s and say what stays still. 3.0 (legacy): 20 to 40 words, motion and camera only.
5. Cuts and takes. 4.0 splits shots automatically (no toggle). For one take, write it out: "The entire video is one continuous shot with no cuts, angle changes, or scene changes." For deliberate cuts, write `Shot 1 (0-4s):` headers or "Hard cut at 4.0s". The word is always "Shot", never "Scene". 3.0 (legacy): Custom Multi-Shot mode, `Shot 1 (3s):`, up to 6 shots / 15 s.
6. One prompt, no separate negative field. On 4.0 keep exclusions short and concrete (Kling says negative prompts can increase errors; "no subtitles" and "no background music" are the necessary ones) and turn everything else into positive description.
7. Every 4.0 prompt carries an audio policy line: dialogue or none, ambience, music or none. Audio is always generated on 4.0 (no toggle in the app, no `enable_audio` on 4.0 image_to_video; `omni_ref_video` on the MCP exposes `enable_audio`, untested whether `false` gives a silent 4.0 file). Check the downloaded file; mute or replace in post when needed.
8. Dialogue languages: 4.0 names Chinese, English, Japanese, Korean, Spanish, Portuguese, German, French, Hindi plus accents; 3.0 the first five only. Anything else is unverified on 4.0 (3.0 auto-translated it into English). Describe the speaker before the line: age, tone, pace, emotion, language.
9. If an element or voice profile carries a bound voice, never re-specify voice tone in the prompt.
10. Every reference asset gets one job and an exclusion ("@Video1 provides only the movement; do not take its people or setting"). Keep asset order fixed.
11. Character movement with a destination needs a first AND a last frame (and keyframes for a path). Single frame only for static talk or expression shots. Adjacent keyframes must be reachable from each other; change one thing per keyframe.
12. Never write "morphs into" or "transforms into" for a scene change. Give a physical event (camera move, occluding object, light bloom, matched shape, cut on action). A described transformation is right only when the transformation IS the effect, and then it gets a direction and a time window.
13. Silent characters: say it positively ("Nobody speaks. Mouths stay gently closed; only soft breathing and blinking.") plus "no dialogue". On 3.0 also use the silence lock and audio off.
14. Animation styles: explicitly exclude photorealism. Concrete words only; no "cinematic feel" or "premium look".
15. Every job is charged, test jobs included: quote the cost and get the user's go-ahead before submitting. Test cheap: rehearse the hardest beat or joint alone at 720p, about 5 s; one variable per rerun; read the live quote first. Flash (`kling-video-v4_0_flash`: 720p, up to 20 s) cannot rehearse tail frames or keyframes. Omni-Ref bills input video seconds too. Completed but glitched outputs are not refunded.
16. Plan transitions BEFORE generating clips. Clip A's ending and clip B's opening are designed into the frames and prompts from the start.

## Working Order for a Job

1. **Model and entry point.** Keyframes or Omni Reference; 4.0, Flash or 3.0 (`references/kling-4-guide.md` sections 3 and 4).
2. **Frames first.** Plan the transitions, build the keyframe images, check that neighbours are reachable (`references/kling-transitions.md`; `references/kling-4-guide.md` section 6).
3. **Prompt.** Beats on a timeline, cut policy, audio policy, what stays still (`references/kling-prompt-rules.md`; `references/kling-4-guide.md` section 5).
4. **MCP job.** Check the arguments against `references/kling-4-mcp-spec.md` or a fresh `who_am_i`, quote the cost, get the go-ahead.
5. **Rehearse.** The hardest joint alone at 720p, about 5 s; then the full clip at 720p; then the final resolution.
6. **Review.** Normal speed, then frame by frame across every joint, then the audio on its own.
