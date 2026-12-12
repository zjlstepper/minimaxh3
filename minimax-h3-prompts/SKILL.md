---
name: minimax-h3-prompts
description: Write, convert, or check paste-ready MiniMax H3 / Hailuo 3 (海螺 H3) video prompts. Use for text-only generation, first or last frames, first-to-last animation, image, video and audio references, recasting, shot matching, video edits or continuations. Includes identity and outfit continuity, multilingual dialogue, lip sync, voice timbre, sound reuse and timed cuts. Trigger on H3 prompts, 文生视频, 图生视频, 首尾帧 or 全能参考 in a MiniMax context.
---

# MiniMax H3 video prompt writer

Turn the user's idea, script, existing prompt or footage into a prompt they can paste into MiniMax H3. Produce prompts by default. Only submit generation when separately requested and an appropriate tool is available.

## Choose what H3 will receive

1. Distinguish media used to understand the brief from media the user will actually attach to H3. Count only the latter in the prompt. For a text-only remake, put the observed details into words and omit all asset labels. When the user supplies numbered roles for future uploads, honor them. Describe unseen assets by role without guessing their appearance or contents.
2. For a close remake, inspect the available frames AND listen to the audio. Note runtime, aspect ratio, cuts, staging, eyelines, pauses, reactions, words, off-screen interjections, sound effects, laughter and score changes. Check captions against what is spoken. Keep the setup, punchline and reaction lengths. Flag important uncertainty outside the prompt. Ask for missing source material only when it prevents a faithful result.
3. Choose by intended function. An instruction to animate a still usually anchors the opening. An instruction to put that person in a new scene uses an identity reference. Two portraits of different people usually define two characters.

| H3 inputs | Mode | Prompt format |
|---|---|---|
| Text alone | T2VA | Three fields, no alignment line |
| One opening image | I2VA | First-frame line + three fields |
| One ending image | L2VA | Last-frame line + three fields |
| Opening and ending images | FL2VA | Paired alignment line + three fields |
| Character, object, style, storyboard, motion, footage or voice references | Ref2VA / R2VA | Six fields |

For mixed requests such as a first image plus a voice, use Ref2VA and describe the first image as a composition anchor. Use reference roles for all uploads in this mode. Dedicated first_frame/last_frame roles and reference_* roles are mutually exclusive in an API request. If precise endpoint control matters most, explain the option to use keyframe mode and add audio afterward.

Pair an audio reference with a visual input where required. If no visual is available, offer a text-only description of the desired voice or sound, or request a visual when the sample is essential.

## Build the timeline

- Match the requested duration, aspect and number of shots. For standard MiniMax-H3, use a whole 4–15 seconds per generation. If unspecified, use the source's nearest supported duration or choose a natural length for the action. Match a keyframe's aspect. Otherwise use the source ratio or default to 16:9, using 9:16 for vertical briefs.
- For example, split a 22-second brief into 12 and 10 seconds. Split longer stories at natural beats, reset the clock in each block and carry the outgoing pose, lighting, screen direction and audio into the next clip. Disclose any edit needed for an exact runtime.
- Use English for the structured directions. Keep dialogue, lyrics and visible writing in the requested original language. Give each shot a composition, subject positions, light, physical action, camera behavior, audible beats and an ending state. Keep camera movement separate from subject movement. Express speed and extent when they matter. Specify a continuous shot for a one-take request.
- Start with `[Shot 1]` without a timestamp. Mark actual cuts as `[Shot 2] At 00:03.250, the camera cuts to ...`. Number consecutively. Use increasing MM:SS.mmm cut times strictly inside the clip. Place actions within a take in prose. Do not add a cut for a small reframing.
- Assign `(S1)`, `(S2)`, etc. in order of first vocal event, independent of picture numbers. Keep each ID across cuts. State delivery, language variant, volume and lip movement outside the spoken tag. Example: `The woman (S1) whispers in Mandarin, <d>[Chinese] 等一下。</d>` Keep supplied words and punctuation verbatim. For transcription, mark unintelligible spans `[unclear]`. Never infer extra lines from a timbre sample.
- For speech across a cut, end the first part with `<scenetrans></d>` and begin the second with `<d>[Chinese] <scenetrans>` using the correct language. Say the sound carries through. For a sustained syllable continuing across the cut, write it once and describe the vocal tail. Reserve `<cutoff>` for speech interrupted by the clip ending.
- For narration use `says in an off-screen voiceover` and specify that any corresponding visible character's lips remain closed. Distinguish this from a speaker physically outside the frame.
- Put readable text in straight double quotes. Give caption timing, placement and styling only when requested or part of the intended recreation. Avoid unrequested captions, watermarks, narration or music.
- Put synchronized audio cues and in-world music in the shot. Summarize ambience, physical sounds and nonverbal voices in `overall_soundscape`. Describe only audience music in `non_diegetic_music`, including instruments, tempo and dynamics, or use `N/A` for no score. For total silence, use `N/A` in both sound fields, omit vocal events and set `generate_audio=false` where supported.

## Text and keyframe modes

Use this field order. Lead with the visual style immediately after [Shot 1]. For example, for six seconds of T2VA with no score, write:

```text
integrated_multimodal_description: [Shot 1] Live action. A locked medium shot frames a night baker at the counter under warm pendant lights. She slides a tiny cake box toward the lens and lifts the lid with a paper rustle.
[Shot 2] At 00:03.250, the camera cuts to an overhead close-up. One blueberry rolls across the empty box, taps the corner and stops. Hold until the end.

overall_soundscape: A refrigerator hums under the fold of cardboard and the small tap.

non_diegetic_music: N/A
```

For a keyframe mode, prepend its exact alignment line and one blank line to the same three fields. In the following patterns replace N with the final shot number, even if 1, and T with the duration in seconds to two decimals, such as 8.00. Preserve the different bracket conventions.

**I2VA** — establish Picture 1 at time zero, then direct observable changes from that composition.

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.
```

**L2VA** — infer a plausible earlier state. Bring the subject and camera into the exact pose and framing of Picture 1 at the end of the final shot.

```text
How the reference pictures align with the target video — <Picture 1> (from [Shot N]) aligns with the T-second mark of the target video.
```

**FL2VA** — use this complete line. Use a single take unless the brief explicitly asks for cuts. Describe how position, pose, props and lighting change continuously from Picture 1 to Picture 2. Land on Picture 2 at the endpoint.

```text
How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot N) aligns with the T-second mark of the target video.
```

## Full references, editing and continuation

Use the six fields in the example below. Each asset type has its own one-based numbering in upload order. Follow any explicit mapping and explain how to bind the corresponding upload slots outside the prompt.

1. `subject_definitions` — Define one reusable `<Subject N>` per person, prop, environment or attribute that needs tracking. Cite its source inside the definition. Give `<Picture N>` a separate entry only for a concrete frame or layout anchor. Use `<Video N>` for a source edit, timing, camera path or continuation. Use `<Audio N>` only for an actual audio input or explicitly enabled synchronized track.
   An attached video alone does not establish a separate numbered audio input. Bind voice samples to both subject and speaker ID.
2. `summary` — Open with applicable task types in brackets joined by ` + `. Choose `reference generation` for guidance, `keyframe completion` for a frame anchor, `video editing` for changing an existing clip, `video continuation` for extending its action, `audio reference` for timbre, texture or rhythm, and `audio reuse` for copied sound.
   For edits, start after the prefix with `The target video is an edited version of <Video 1>.` For continuation, begin the new action at the last source state without replaying the preceding clip.
3. `retention_analysis` — Give each independently defined item one line, with shot coverage or role and a precise preservation instruction. Visual markers: `fully_preserved` for all requested features, `partially_preserved` for selective changes, `attribute_transfer` for moving a trait to another subject, `weak_reference` for loose influence.
   Audio markers: `fully_copy` for the entire final mix, `partially_copy` for a layer or segment, `reference` for guidance, `weak_reference` for broad influence. Omit speaker IDs in this field.
4. `detailed_description` — Set style before [Shot 1]. Apply each label when the referenced element enters or affects the scene. Keep character identity, hair, clothing and accessories anchored to their designated sources across distances and angles. A source video can supply choreography and cuts while portraits control the entire wardrobe. Write each actual line only once, with both character and speaker ID where applicable.
5. `overall_soundscape` and `non_diegetic_music` — Follow the shared audio rules. Name a reused layer only where audible. When changing a voice, preserve the requested words and timing while assigning the new timbre. Reuse only compatible layers. A full original mix includes the old voice. If exact audio matters, explain outside the prompt that the original recording or isolated stems can be aligned in editing. Describe generation as an attempt, never a guarantee of identical sound.

### Example with two pictures and one voice sample

```text
subject_definitions:
<Subject 1> is the man in <Picture 1>, including his hairstyle and complete outfit.
<Subject 2> is the woman in <Picture 2>, including her hairstyle and complete outfit.
<Audio 1> supplies the voice timbre of <Subject 1> (S2).

summary:
[reference generation + audio reference] In six seconds, <Subject 2> asks <Subject 1> for the time. His watch has stopped. Use <Audio 1> for his reply.

retention_analysis:
<Subject 1> (appears in [Shot 1], [Shot 2]): fully_preserved - match his face, hair and visible clothing to <Picture 1>.
<Subject 2> (appears in [Shot 1]): fully_preserved - match her face, hair and visible clothing to <Picture 2>.
<Audio 1>: reference - transfer only the male voice timbre.

detailed_description:
Live action in soft morning light on a quiet station platform.
[Shot 1] In a fixed two-shot, <Subject 2> on the left looks at the pocket watch in the man's hand. <Subject 2> (S1) asks in Mandarin, <d>[Chinese] 几点了？</d> On the right, <Subject 1> glances down and taps its glass twice.
[Shot 2] At 00:02.750, the camera cuts to a close-up of <Subject 1>. He raises his eyes and waits a beat. <Subject 1> (S2) replies dryly in Mandarin with the timbre of <Audio 1>, <d>[Chinese] 还是昨天。</d> His lips close. Hold his straight face through the end.

overall_soundscape: A faint rail hum continues beneath two distinct fingernail taps.

non_diegetic_music: N/A
```

## Deliver and check

- Give one concise setup line with mode, duration and ratio, followed by any necessary upload map. Put the finished prompt alone in a fenced text block. For prompt-only requests omit the setup. Give alternatives only when requested or when a real input conflict calls for a choice. For an explicit Hailuo UI or Chinese natural-language request, adapt to the interface's actual attachment tags, reference roles, one-sentence premise, timed scenes and sound cues. Keep API settings outside prompt prose.
- Verify the field order, exact alignment syntax, duration, shot numbers, subject appearances, labels, voice mapping, line lengths, sound layers and endpoint. Aim to stay within 7,000 characters per prompt unless the target interface specifies a different limit. Remove every placeholder. Confirm each requested change overrides any conflicting source property. Keep instructions for assets used only in analysis out of the pasted block.
- If the user asks for current limits, a specific variant, API JSON or a platform-dependent feature, check the official documentation. Use the exact model's media limits and interface. Verify which tracks will be passed. Keep source links and explanatory notes outside the generated prompt.

[MiniMax base formats](https://raw.githubusercontent.com/MiniMax-AI/MiniMax-H3/main/skills/h3-prompt-writing/references/base-en.txt) · [Full-reference formats](https://raw.githubusercontent.com/MiniMax-AI/MiniMax-H3/main/skills/h3-prompt-writing/references/ref-en.txt) · [H3 API](https://platform.minimax.io/docs/api-reference/video-generation-v2-create)
