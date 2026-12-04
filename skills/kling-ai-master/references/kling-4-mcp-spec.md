# Kling 4.0: what the Kling MCP actually exposes (measured 2026-12-04)

Source: `who_am_i` on the official Kling MCP, mcpVersion 1.3.4, called 2026-12-04. First measured on 2026-10-18
with mcpVersion 1.3.3; what changed between the two dates is marked **[changed since Oct 18]**. This is the
parameter truth for generating through the MCP. Web articles may describe app features the MCP does not expose
yet; when the two disagree for an MCP job, this file wins. Re-run `who_am_i` before relying on it: allowed values
can differ by membership tier, and on both dates the server reported that its tool list had been updated and
asked for a reconnect, so a reconnect may add tools.

Input files: every image, video and audio input must be a URL returned by the MCP's `file_upload` tool or a
publicly reachable URL. Local file paths are not accepted.

Model ids: **`kling-video-v4_0`** (alias "Kling 4.0", 可灵4.0) and **`kling-video-v4_0_flash`** (alias "Kling 4.0
Flash") **[changed since Oct 18: Flash had no id of its own]**. `kling-video-v4_0` is the DEFAULT model for
`image_to_video`, `text_to_video` and `omni_ref_video`. Older models stay available: kling-video-v3_0,
kling-video-v3_0_omni, kling-video-v3_0_turbo, kling-video-o1, kling-video-v2_6, kling-video-v2_5
(`omni_ref_video` lists only 4.0, 4.0 Flash, o1 and 3.0 Omni).

## image_to_video with kling-video-v4_0

- `prompt` required (empty string allowed for pure animation). The first-frame image is the primary driver.
- `duration` 3 to 30 seconds, default **10**. (3.0 maxes at 15 and defaults to 5.)
- `resolution` 720p default; members may also choose 1080p or **4k** **[changed since Oct 18: 4K was not enabled]**.
- `hdr`: `none` (default) or `hdr`; available at 1080p and 4k, not at 720p **[changed since Oct 18: new argument]**.
  The spec does not state the bit depth, and no HDR job has been run for this file.
- `aspect_ratio` 16:9, 9:16, 1:1, **21:9**. With a first-frame image, omit it and let the first keyframe decide;
  there is no auto/smart ratio on this keyframe entry.
- `imageCount` 1 to 4.
- Inputs: `first_image` (optional), `tail_image` (optional last frame), and **`keyframe_1` .. `keyframe_10`:
  in-between keyframes in time order**. first + tail + keyframes together are capped at **10 images**. Each image
  at most 30 MB, aspect between 2:5 and 5:2, short edge at least 300 px. Numbering may skip.
- Keyframes cannot be combined with reference videos or subjects; the MCP's input check refuses the combination.
- No `enable_audio` and no `prefer_multi_shots` argument is listed for 4.0 image_to_video (3.0 has both), so sound
  cannot be switched on or off here. Kling's official 4.0 guide says audio-visual sync is on by default with no toggle, so expect a sound track;
  whether this MCP entry actually returns one is unverified: check the downloaded file. Either way, write the audio
  line in the prompt (see SKILL.md rule 7).

## text_to_video with kling-video-v4_0

- `duration` 3 to 30 s (default 10), `resolution` 720p / 1080p / 4k (1080p and 4k for members), `hdr` as above,
  `aspect_ratio` 16:9, 9:16, 1:1, 21:9. The spec's default field says 16:9 while its description says the default
  is auto, so pass the ratio explicitly. No subjects/elements on text_to_video, and no `enable_audio` or
  `prefer_multi_shots` argument.

## omni_ref_video with kling-video-v4_0 (Omni-Ref, 全能参考)

- Mix text + images + videos + Element ids + audio in one job.
- **Billed per second, and input video duration counts toward the billed total.** The MCP instructs that the user
  MUST be told this before running it.
- Inputs: up to **10 images** (`image_1..image_10`, each at most 30 MB, at least 300 px per side, aspect 2:5 to 5:2,
  referenced in the prompt as 图片1, 图片2 …), up to **5 videos** (`video_1..video_5`, 3 to 30 s each, ≤300 MB, SDR
  only, combined duration of videos plus video subjects 3 to 30 s, referenced as 视频1 …), up to **3 audio clips**
  (`audio_1..audio_3`, 5 to 30 s, ≤50 MB, referenced as 音频1 …).
- `elements`: up to 7 subjects (image + video combined), at most 3 video subjects; JSON array of
  `{id, bindName, type}` from `element_get`; place `<<<id>>>` in the prompt where each subject appears.
- Combined cap: images + videos + audio + elements ≤ **15**.
- `duration` 3 to 30 s (default 10). `aspect_ratio` auto (only when an image or video is given), 21:9, 16:9, 9:16,
  1:1. `resolution` 720p / 1080p / 4k (1080p and 4k for members) and `hdr` as above **[changed since Oct 18]**.
  `prefer_multi_shots` must stay **true**.
- Sound: `enable_audio` (new synced audio, default true) OR `keepOriginalSound` (keep the reference video's sound),
  never both.

## Kling 4.0 Flash: kling-video-v4_0_flash [changed since Oct 18]

Flash is selected by its model id, on all three tools.

- `duration` 3 to 20 s (default 10). `resolution` **720p only**. No `hdr` argument. Aspect ratios as on 4.0.
- `image_to_video`: `first_image` is required and is the only image input. No `tail_image`, no keyframes.
- `text_to_video`: same arguments as 4.0 within the Flash limits.
- `omni_ref_video`: images, videos and elements as on 4.0, but no audio inputs are listed; reference videos 3 to
  20 s each and 3 to 20 s combined; `prefer_multi_shots` must stay true; `enable_audio` OR `keepOriginalSound`.
  Billed per second with input video seconds counted, like 4.0.

## Element (subject) rules from the MCP description

- `image_to_video`: an image subject can be bound on the models whose entry lists `elements` (3.0, 3.0 Omni, O1).
  A video subject can be bound only on kling-video-v3_0_omni and kling-video-v3_0, not on O1. This comes from the
  tool's own description; the `who_am_i` output lists `elements` for these models without naming a subject type.
- `omni_ref_video` (from the `elements` entries in `who_am_i`): 4.0, 4.0 Flash and 3.0 Omni take image and video
  subjects, up to 7 subjects in total and at most 3 of them video. On 3.0 Omni, when a reference video is given,
  a video subject is allowed only if the job has no images and no image subjects, and then at most 1. O1 takes
  image subjects only, up to 7, and no video subjects.
- `image_to_image`: image subjects work on the models that list `elements`. text_to_image and text_to_video take no
  subjects.
- Always call `element_get` before you bind a subject: it shows whether the subject is an image subject or a video
  subject, and the rules above depend on that. Take subject ids from the element tools (`element_get`,
  `element_list`), never from memory.
- The 4.0 image_to_video entry lists no `elements` argument: for a character element with 4.0, use omni_ref_video.

## The 3.0 series on the MCP, for comparison (same measurement)

- `image_to_video` + `kling-video-v3_0`: `first_image` (required) and `tail_image`, an `elements` argument (up to
  3), `enable_audio` true/false (default true), `prefer_multi_shots` true/false (default true), 3 to 15 s (default
  5), 720p / 1080p / 4k (4k for members), no `aspect_ratio` argument. This is the entry for a start frame plus a
  subject with the sound switched off.
- `image_to_video` + `kling-video-v3_0_omni`: reference images `image_1..image_7` (the first is required) rather
  than a first/tail pair, plus `elements` (up to 7) and `enable_audio`; `prefer_multi_shots` defaults to false;
  3 to 15 s; 720p / 1080p / 4k; aspect 16:9, 9:16 or 1:1.
- `omni_ref_video` + `kling-video-v3_0_omni`: one reference video at most (MP4/MOV, 3 to 10 s, ≤200 MB, 720 to
  2160 px, 24 to 60 fps); images + elements ≤ 7 without a video and ≤ 4 with one; with a video, `enable_audio`
  must be false.
- `kling-video-v3_0_turbo`: a single `first_image` or text only, 3 to 15 s, 720p / 1080p, no `elements` and no
  `enable_audio` argument listed.
- Defaults differ: the 3.0 models default to 1080p, 4.0 and Flash to 720p. No 3.0 video model lists 21:9.

## Practical consequences

1. Long single takes: 4.0 goes to 30 s, so a scene that needed two chained 15 s clips can be one job.
2. Controlled motion: keyframes between first and last frame let you pin a path (pose A, mid pose, pose B) instead
   of hoping the model finds it. This is the main new tool for clean transitions.
3. 4K: 4.0 now lists `4k` for members on all three tools, as 3.0 and 3.0 Omni do. No 4.0 4K rate was measured;
   read the live quote before choosing it.
4. Cost: Omni-Ref on 4.0 bills per second and counts the input video seconds. By that rule a 30 s job with a 10 s
   reference video would bill 40 s (derived from the rule, not measured). Quote before running.
5. Flash is for drafts of wording, action and camera: 720p, up to 20 s, no tail frame, no keyframes.
