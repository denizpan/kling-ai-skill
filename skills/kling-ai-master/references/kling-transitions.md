# KLING TRANSITIONS GUIDE (updated October 2026), project-agnostic

Part 1: Start/End frame mechanics (official Kling docs + community). Part 2: Natural cinematic transitions without morph (practitioner research: Artlist case study, Morphic match-cut guide, MindStudio workflow, invideo Kling secrets). Part 3: Magical transition toolkit. Part 4 (new): what Kling 4.0 changes. Adapt palette, speed, and tone to the active project's style rules.

Written July 2026 for Kling 3.0; updated 2026-10-18 for Kling 4.0. Lines marked **3.0 (legacy)** stay correct for the 3.0 series. The ready 4.0 template set (T1 to T12) lives in `kling-4-guide.md` section 7.

---

# PART 1: START/END FRAME MECHANICS

## Official facts
1. **3.0 (legacy):** "Add End Frame" option, top right of Image-to-Video. **4.0:** the Keyframes entry (images only) covers first frame, first + last, last only, and middle keyframes, up to 10 images in total. On the MCP: `first_image`, `tail_image`, `keyframe_1..10` on `image_to_video` with `kling-video-v4_0`. Not on Flash.
2. **3.0 (legacy):** similar images with the same theme transition smoothly within 5 seconds, the official sweet spot. **4.0:** 3 to 30 s, default 10 s; Kling publishes no sweet spot. Rehearse a joint at about 5 s, then place it in the longer clip.
3. Large differences between frames may trigger a "lens switch" (Kling cuts instead of transitioning). **4.0:** shot splitting is always on, so a big difference is even more likely to become a cut. Want a move, not a cut: bring the frames closer and write "one continuous shot with no cuts, angle changes, or scene changes". Want the cut: write "Hard cut at Xs".
4. Official workflow: generate a SIMILAR image pair first (small controlled differences), then feed both to start/end.
5. **3.0 (legacy):** element binding works on start+end generations (up to 3 elements, visible in the frames). **4.0:** keyframes and reference assets (elements) cannot be combined in one task. Identity on a 4.0 keyframe clip comes from the frames themselves, so generate every keyframe from the same character references. For element + start frame in one job, use 3.0 / 3.0 Omni.

## Hard technical rules (community-verified)
- **The START frame's aspect ratio drives the whole clip.** The end frame is cropped or expanded to match. Generate both frames at the SAME aspect ratio. (4.0 official: "the aspect ratio follows the first keyframe"; on the MCP omit `aspect_ratio` when a first image is given.)
- **3.0 (legacy):** 5 seconds is optimal for a dynamic transition; 10 s for complex transformations only. **4.0:** let the beats decide the length, keep each transition segment short, and give it its own time range.
- **Same image as start AND end = perfect seamless loop.** Optional prompt: "360 roll to original frame, seamless loop." On 4.0 keep loops short (3 to 5 s): long durations invite added story.
- Wildly different color, style, or lighting between frames breaks the transition. Match palette and light direction first.
- **One clear transition per clip or per segment.** Multiple competing transformations fail.
- Start frame ONLY for open-ended ambient motion (subtle smile, drifting clouds). Start+end for controlled motion with a destination. Character movement always gets start+end. On 4.0 add middle keyframes when the path matters.

## When to use start/end INSTEAD of two separate generations (credit saver)
Default to a single start/end transition when: two consecutive script moments share the same location, camera is static or one continuous move, and the event between them is continuous (no narrative cut). 3.0 (legacy) duration bound: total ≤ 6 to 7 s. On 4.0 the same logic holds up to 30 s, with keyframes for the in-between states. Covers: calm setup then sudden action, character entering frame, object falling and landing, expression change, light/atmosphere shift. Splitting these into two I2V generations doubles cost AND inserts a cut where a continuous beat belongs.

## When to go promptless
**3.0 (legacy):** both frames very similar in composition, palette, subject; the change is subtle; or previous prompted attempts came out jittery. Try promptless FIRST, add a short prompt only if direction is needed.
**4.0:** the MCP accepts an empty prompt "for pure animation", but Kling says the model expands simple prompts with its own storyline, blocking and camera. Promptless behaviour on 4.0 is untested. Safer first try: a short constraint prompt, for example "Begin exactly on the first frame and end exactly on the last frame. One continuous shot, the camera stays locked, [the one motion]. No dialogue, no background music."

## Transition prompt process (when a prompt is needed)
1. Analyze both images: subjects, environment, light, motion candidates, palette, camera perspective.
2. Find visual anchors present in BOTH frames (same river, same sky, same light, same character). The anchor is the thread that prevents jarring jumps.
3. Design the camera journey: **Entry > Travel > Arrival.** How the camera leaves frame 1, what it experiences in between, how it settles into frame 2.
4. Animate EVERYTHING visible in both frames (water flows, leaves rustle, particles drift, characters breathe). Nothing stays frozen.
5. Write the prompt about the JOURNEY, not the endpoints.
6. **4.0:** give the journey time ranges that match the keyframe order, and name the transition type of each joint (continuous move, hard cut, occlusion, fade).

## Prompt rules
- Power verbs: glides, dives, soars, emerges, blooms, dissolves. Not: changes, moves, appears, goes.
- Describe ALL changes specifically, not "the scene changes".
- **3.0 (legacy)** length by complexity: 20-50 words simple, 50-80 scene change, 80-120 max for different worlds, never over 120. **4.0:** no published cap below 8,000 tokens; write as many timed beats as the clip has, and no more.
- Consistency locks when needed: "maintain character proportions throughout", "keep silhouette identical", "preserve facial features".

## Template
```
[Camera movement verb + direction]. [Bridge element behavior]. [What passes by during travel]. [Arriving element emerges]. [Destination micro-movements].
```

## Formula (community standard)
```
Create a [duration] transition from the start frame to the end frame, keeping [subject/composition] consistent, with [camera motion], [lighting change], [mood]. [Protective locks].
```
Protective locks: "same composition", "same subject identity", "stable background", "consistent proportions".

---

# PART 2: NATURAL CINEMATIC TRANSITIONS WITHOUT MORPH

## The golden rule of anti-morph
Morph happens when Kling must TRANSFORM one thing into another with no physical explanation. Every technique below gives the model a PHYSICAL EVENT that explains the change (camera movement, an object crossing the lens, light blooming, a matched shape) so nothing has to melt. Never write "transforms into" or "morphs into" for scene changes.

**4.0 exception, by design:** when the transformation IS the intended effect (live look becomes a painting, day becomes night), Kling's own guide describes it directly, with a direction and a time window (in its example the change "progresses from the edges toward the center" and is complete by a stated second), and pins the result as the last frame. That is a directed transformation, not a morph between unrelated scenes.

## Technique 1: Pose-lock set swap (highest success rate, the Artlist method)
1. Start frame: character in a clear pose.
2. End frame: change ONLY the environment (and outfit if needed), keeping the character's pose, position, scale, and framing IDENTICAL. Image prompt, in this spirit: "Same pose, same position in the frame, same framing. Only the background changes, to [new location]."
3. Kling start/end with a minimal prompt: "The background changes gradually." Or with rotation: "The camera makes one full orbit around the character, and the background changes smoothly during the move."
4. The world swaps around a stable character. Reads as elegant set design change, zero morph.

**Why it works:** if the character moves between frames, the transition falls apart.
**Chain rule:** end frame of sequence N = start frame of sequence N+1. Chain several and cut in the editor where each clip ends exactly where the next begins. This is how seamless multi-world videos are made.
**4.0 extension (untested, this guide's method):** add a middle keyframe that pins the bridge (frame filled with light or particles, character faintly visible in the same pose), see `kling-4-guide.md` T3.

## Technique 2: Match cut (composition rhyme)
End clip A and start clip B with compositions that rhyme.
Three categories:
1. **Shape match:** round object fills frame, cut to another round object at same size and center (coin to moon, ball to sun).
2. **Action match:** a reach, jump, or head turn BEGINS in clip A and COMPLETES in clip B on a different subject or location.
3. **Scale jump:** object keeps its trajectory but changes magnitude (pebble arc becomes meteor arc).

Prompt construction, three parts: outgoing shot (match element prominent at the END), incoming shot (SAME element at same frame position and scale at the START), and the rhyme named explicitly ("matched size and center", "continued motion left to right", "same color").
Rules: keep frame center and scale aligned, cut on motion, land the cut on the music beat.
**4.0:** the match cut can live inside ONE generation: pin the two rhyming frames as consecutive keyframes and write "Hard cut at Xs" between them (`kling-4-guide.md` T7).

## Technique 3: Light flash / bloom bridge (most forgiving)
- End clip A: "light blooms and gently overexposes the frame" (sun flare, lamp, glow source).
- Start clip B: "shot emerges from bright overexposure, light fades to reveal [new scene]".
- In the editor: 2-3 frame soft flash overlay at the cut point welds them.
Forgiving because overexposed frames hide any mismatch between scenes.
**4.0:** the bloom frame can be a pinned keyframe inside one clip, or the shared tail/first frame of two clips (`kling-4-guide.md` T4).

## Technique 4: Foreground wipe (object crosses the lens)
Something passes close in front of the camera and the cut hides behind it: a tree trunk during a slow truck, a person walking past the lens, a wing, a door frame.
- End clip A: "[object] passes close in front of the camera, briefly filling the frame".
- Start clip B: "the frame opens as [same or similar object] clears the lens, revealing [new scene]".
- Cut at the fully-covered frame.
Kling's 4.0 guide uses occlusion transitions in its own keyframe example. Watch the object's edges: a gap gives the edit away.

## Technique 5: Whip pan bookends (energy transitions)
- End clip A: "camera whips right, motion blur fills the frame at the end".
- Start clip B: "camera emerging from a fast pan from the left, motion blur fades to reveal [new location]".
- Cut at peak blur in both clips. Matched blur disguises the edit as one continuous move.
Caution: breaks frame carry-over for the next shot, and violates slow-camera project styles. Check project rules before using.
**4.0:** Kling's own text-to-video example does the whole whip pan in one generation (fast move right, blur fills the frame, the move continues in the same direction and slows onto the new place). Keep direction and speed constant through the blur.

## Universal anti-morph locks
"preserve silhouette", "keep proportions", "maintain scale", "objects remain solid", "same subject identity", "stable background". Define light direction once and repeat it in ALL frames and the prompt: mismatched light is the #1 "AI footage" tell.

## Planning rules (from creators who ship)
1. **Plan transitions BEFORE generating clips.** The ending of clip A and opening of clip B are designed into the prompts from the start. Generating clips first and improvising transitions later is backward.
2. One primary camera movement per clip or per shot.
3. Generate the same location from multiple angles (wide, medium, close, movement) to build believable 20-30 s sequences. On 4.0 one generation can already hold this.
4. 3-5 takes per critical transition, pick the best. On 4.0 rehearse the joint alone first (two keyframes, 720p, about 5 s).
5. Color grade for unity: one consistent LUT across all clips of a sequence.

---

# PART 3: MAGICAL TRANSITIONS TOOLKIT

Magic transitions are still PHYSICAL EVENTS: particles, light, wind, petals moving through the frame. Never "the scene magically transforms" (invites morph). Palette and speed follow the active project's style rules.

## M1: Particle swirl wipe
- End clip A: "[sparkles/particles] swirl inward from the edges, multiplying until they gently fill the frame with glowing light".
- Start clip B: "particles drift apart and dissolve, revealing [new scene], a few linger and fade".
- **Credit saver:** generate ONE reusable "frame filled with glow/particles" image. Use it as the END frame of any outgoing clip and the START frame of any incoming clip: one universal bridge asset for a whole series. On 4.0 it can also sit as a middle keyframe inside one clip.

## M2: Glowing object push-in
Camera pushes slowly into a glowing object (crystal ball, lantern, portal, screen), the glow blooms to fill the frame, light clears to reveal the scene inside. Works in reverse: pull OUT of a glowing object to leave a scene. Strong series-opening convention.

## M3: Trail wipe
A moving source (wand, brush, firefly, comet) sweeps across the frame leaving a widening trail that briefly covers the lens; the new scene is revealed as the trail settles. Character-driven: the magic physically paints the next scene.

## M4: Nature storm wipe
"A gust of wind carries a swarm of [leaves/petals/snow] across the frame, briefly filling it, then clearing to reveal [new scene]." Nature version of the particle wipe, ideal for outdoor location changes. Petals for gentle emotional scenes, snow for winter, embers for dramatic.

## M5: Dust dissolve (emotional, very slow)
Fine glowing dust rises softly from the ground or an object, drifts up past the lens as light warms, settles down into the new scene. For quiet emotional beats and endings. Very slow, "gentle", "soft", "delicate".

## M6: Glow pulse reveal
A glowing object in scene A pulses brighter on each beat, the third pulse blooms to fill the frame, light fades into scene B where a matching glow source dims to normal. Match cut logic + light bloom combined. Strongest when the glow objects rhyme in position and size.

## Magical transition rules
1. Particles must MOVE every frame: drift, swirl, rise, scatter. Static sparkles read as dead pixels.
2. The magic must have a SOURCE in the scene (wand, crystal, mushrooms, wind). Sourceless magic feels random.
3. Palette follows project style (e.g. warm golds for cozy children's content, cool blues for sci-fi).
4. Pair with start/end frames or keyframes whenever possible: the bridge frame = frame mostly filled with light/particles. Cheap, controlled, reusable target.
5. Shimmer/chime sparkle sounds are diegetic magic sounds; state the project's music policy explicitly in the prompt. On 4.0 audio is always generated, so the audio line is not optional.
6. In the editor, overlap magic transitions 2-4 frames with a soft glow overlay to weld the cut.

---

# PART 4: WHAT KLING 4.0 CHANGES FOR TRANSITIONS

1. **Pinned bridges.** Up to 10 frames per clip (first + middle + last). The bridge frame of any technique above (bloom, particles, occluder, rhyming shape) can be pinned at an exact time.
2. **Cuts inside one generation.** Shot splitting is on by default. Write `Shot 1 (0-4s):` headers or "Hard cut at 4.0s" for deliberate cuts; write the no-cut sentence for a single take. Users still report occasional unwanted cuts.
3. **Reachable neighbours.** Adjacent keyframes must be physically and narratively reachable. A room-to-street jump with new clothes and new light forces an invented transition: insert an intermediate keyframe or a bridge frame.
4. **One change per keyframe; fewer keyframes beat more.** Ten keyframes in a short clip produce abrupt joints.
5. **No elements on keyframe clips.** Identity has to be in the frames, or the shot moves to Omni-Ref (elements, no pinned frames), or to 3.0 / 3.0 Omni (element + start frame).
6. **Bridge clip for bad endings.** Last clean frame of clip A as first frame, planned ending as last frame, generate only the connection (3 to 5 s).
7. **Audio crosses the cut.** J cuts and L cuts (sound leads or trails the picture) are a real transition tool; on 4.0 write the sound bridge into the audio block, or build it in the edit.

Full templates with confidence ratings: `kling-4-guide.md` section 7.

---

# WHICH TRANSITION WHEN (decision table)

| Narrative moment | Transition | Why |
|---|---|---|
| Same location, continuous beat | Start/end frame, minimal prompt (3.0: promptless first) | Cheapest, most natural |
| Same location, path through several states (4.0) | Keyframes with one change each, one continuous shot | Pins the path instead of hoping |
| Location change inside a sequence | Pose-lock set swap OR particle swirl wipe (4.0: pinned bridge keyframe) | Character continuity or magic energy |
| Episode/act opening with a signature object | Glowing object push-in | Series signature |
| Scene ends on discovery/wonder | Glow pulse reveal or light bloom | Matches emotion |
| Outdoor to outdoor travel | Nature storm wipe or foreground wipe | Natural, in-world |
| Quiet emotional ending | Dust dissolve, very slow | Gentle landing |
| Comedy beat / hard punchline | HARD CUT, no transition (4.0: "Hard cut at Xs" inside the clip) | Transitions kill comedy timing |
| Shape/object symmetry available | Match cut (4.0: two consecutive keyframes) | Most cinematic, most intentional |
| High-energy chase | Whip pan bookends or one-generation whip pan | Energy (check project camera rules first) |
| Time passing in one place (4.0) | State progression keyframes, locked camera | Official 4.0 use case |
| Style change as the effect (4.0) | Directed transformation into a pinned last frame | Official 4.0 pattern |

# TROUBLESHOOTING

| Problem | Solution |
|---|---|
| Kling CUTS instead of transitioning (lens switch) | Frames too different. Bring composition, palette, lighting closer. On 4.0 add the no-cut sentence and a middle keyframe. Or accept the cut if it serves the edit |
| Unwanted cut in a 4.0 "continuous" clip | One subject, one action, one camera rule, one end state; if it persists, plan an edit point or a bridge clip |
| End frame cropped/stretched | Aspect ratio mismatch. Regenerate all frames at the identical ratio |
| Character identity shifts mid-transition | 3.0: bind the character element (visible in both frames) + "same subject identity" lock. 4.0 keyframes: make every frame from the same character references; or move to Omni-Ref, or to 3.0 / 3.0 Omni with a bound element |
| Morph looks ugly | Never write "morph". Describe a physical journey (camera passing, light flash, object crossing) |
| Transition jarring | Closer palette and style between frames; on 4.0 longer segment or an intermediate keyframe |
| Abrupt joints on 4.0 | Too many keyframes or too many changes per keyframe; remove frames |
| Too much motion/jitter | Simplify prompt, remove camera directions, say the camera is locked |
| Result ignores prompt | 3.0: promptless first for similar frames. 4.0: check that prompt order and timing match keyframe order |
| Music or voice appears in a 4.0 transition | Write the audio policy ("no dialogue, no background music, [ambience] only"), check the file, mute in post |
