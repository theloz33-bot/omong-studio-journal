---
title: "Room to Cut: Planning Head and Tail Handles When Generating AI Video Shots"
slug: "ai-video-shot-handles-trim-room"
date: "2026-12-11"
category: "Short-Form Production"
excerpt: "An AI clip that is exactly as long as the moment you need leaves the editor nothing to trim. Plan a little extra before and after the action in every shot, write it into the prompt and the shot list, and pick the cut points in the edit rather than in the generator."
description: "How to plan head and tail handles for AI video shots: generate extra time around the action, keep the usable middle clean, mark in and out points and leave timing decisions to the edit."
summary: "Generate each AI shot with a little settled time before and after the action, note the usable in and out points on the shot list, and make timing decisions in the edit, because a clip with no handles cannot be trimmed, overlapped or re-timed to the music."
tags: ["editing", "AI video", "handles", "shot list", "post-production"]
tools: ["elevenlabs", "gamma"]
featured: false
---

The shot looks perfect in the preview. Then it goes on the timeline: the turn starts on the very first frame and the smile ends on the very last. There is nothing to trim and no room to start the cut a moment later. The shot is good, but it is too tight to edit.

Editors call the extra footage before and after the part you actually use "handles". Camera crews get them by rolling early and cutting late. With AI video you only get them if you ask for them.

## What are handles in video editing?

Handles are the frames at the head (start) and tail (end) of a clip that sit outside the part you intend to use. They are not wasted footage. They are what lets an editor slide a cut a few frames earlier or later, add a dissolve, let a sound start before the picture, or re-time a shot to land on a beat. A clip with no handles can only be used exactly as it was generated.

## Why do AI shots end up too tight?

Because the prompt usually describes only the moment. "She turns to camera and smiles" asks the model to fit the whole action into the clip, and it often does, from the first frame to the last. Generators also tend to offer a small set of fixed clip lengths, so it is tempting to pack as much action as possible into each one to save credits.

There is a second issue. The start and end of a generated clip are often the least reliable parts. The opening frames can still look like the starting image before the motion gets going, and the final frames are where drift, morphing or an unplanned change is most likely to creep in. If the action you need runs right up to both edges, those weak frames end up on screen.

## Step 1: Describe the shot in three parts

On the shot list, split each shot into a head, an action and a tail instead of writing the action alone.

| Part | What happens | Example |
| --- | --- | --- |
| Head | The scene is already settled before the action | She stands at the counter, still |
| Action | The moment the edit needs | She turns to camera and smiles |
| Tail | The action finishes and holds | She holds the smile, slight natural movement |

In the prompt, that becomes: "She stands still at the counter for a moment, then turns to camera and smiles, then holds the smile." The wording just needs to tell the model that the action sits in the middle of the clip.

If you already turn scripts into shot lists, as in [the script-to-shot-list post](/omong-studio-journal/posts/ai-video-script-to-shot-list/), add head and tail as two extra columns rather than a separate document.

## Step 2: Keep the action shorter than the clip

The simplest rule is to plan less action than the clip length allows. If one shot has to carry a turn, a smile, a reach for a product and a look away, split it into two shots. One clean action per clip leaves room on both sides, and it also suits the advice in [the camera movement post](/omong-studio-journal/posts/ai-video-camera-movement-one-move/): one move per shot is easier to control and easier to cut.

## Step 3: Ask for stillness at the edges

Handles are most useful when they are calm. A head where the subject is already in position and a tail where the action has clearly finished give the editor clean places to cut. Phrases such as "holds the pose", "settles", "remains still" or "the camera stays on her" at the end of a prompt help.

For product shots, let a push-in finish and rest on the product rather than stopping on the last frame. A resting tail also gives the cover frame options discussed in [the cover frame post](/omong-studio-journal/posts/ai-short-form-cover-frame/).

## Step 4: Mark in and out points after generation

When a shot comes back, do not judge it by the whole clip. Scrub through and note where the usable part begins and ends. Write those in and out points on the shot list or in your generation log, next to the prompt and settings, as described in [the generation log post](/omong-studio-journal/posts/ai-generation-log-regenerate-shots/).

This changes how you approve shots. A clip with a wobbly last moment may be perfectly usable if the out point lands before the wobble.

## How much handle should each shot have?

Enough that the action does not touch either edge, with a settled moment on both sides. There is no single correct length, because it depends on the generator's clip lengths, the pace of the edit and how the shot will be joined to its neighbours. Shots that will carry a dissolve, an overlapping sound or a music cut need more room than shots that will be hard-cut in the middle of the action.

## Step 5: Make timing decisions in the edit

With handles in place, the timing work moves to where it belongs. In the edit you can:

- start a shot a beat later so the action lands on the music
- let the next line of narration begin over the tail of the previous shot
- trim the head to remove the moment where the image is still waking up
- overlap two shots for a dissolve without running out of frames

If narration is generated per line, for example with a saved voice in [[tool:elevenlabs|ElevenLabs]], each line can be slid against the picture, and handles mean the picture can move too. Ambience and effects, as in [the sound layer post](/omong-studio-journal/posts/ai-video-sound-layer-ambience-sfx/), can lead into a shot only if it has a head.

## Does this help with client revisions?

Yes. Many revision notes are about timing: "start that shot a little later", "hold on the product longer". With handles, those are trims in the edit. Without them, they become regenerations, which may change the shot. [[tool:gamma|Gamma]] can turn the shot list, with its head and tail columns, into a deck a client can read.

## A handles checklist

- [ ] Each shot on the list has a head, an action and a tail
- [ ] One clean action per clip, with room on both sides
- [ ] Prompts ask for stillness or a settled hold at the edges
- [ ] Camera moves finish and rest before the clip ends
- [ ] In and out points are recorded in the generation log
- [ ] Shots are approved on the usable middle, not the whole clip
- [ ] Shots that need dissolves or music cuts have extra room

## Where kits fit

The [AI Short-Form Character & Motion Transfer Kit](https://lozzy36.gumroad.com/l/ai-shortform-character-kit) includes an episode storyboard sheet, which is a natural place to add head and tail notes for each shot in a series. For music-led edits, the [Cinematic AI MV & Suno v6 Prompt Vault](https://lozzy36.gumroad.com/l/ai-mv-suno-prompt-vault) organises shot prompts by shot type and song section, and leaving handles on those shots is what lets the cuts land on the music.

## Leave the cut to the editor

Describe each shot as head, action and tail, keep the action in the middle, mark in and out points, and let the edit decide the timing. The generator's job is good material with room around it; choosing the frame to cut on is the editor's job.
