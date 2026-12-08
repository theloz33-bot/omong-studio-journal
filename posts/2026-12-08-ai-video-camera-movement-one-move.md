---
title: "One Move per Shot: Planning and Prompting Camera Movement in AI Video"
slug: "ai-video-camera-movement-one-move"
date: "2026-12-08"
category: "Short-Form Production"
excerpt: "Camera movement in AI video works best when each shot gets one planned move with a clear start and end, written on the shot list before prompting. Mixed or vague moves are a common cause of warped backgrounds and shots that will not cut together."
description: "How to plan and prompt camera movement for AI video: choose one move per shot, write it on the shot list, phrase it clearly in the prompt, keep moves consistent across a sequence and know when a locked-off shot is the better choice."
summary: "Give every AI video shot one planned camera move, or none, write it on the shot list with a reason, phrase it as a single clear instruction in the prompt, and check that neighbouring shots move in compatible ways before generating the batch."
tags: ["camera movement", "AI video", "prompting", "shot list", "cinematography"]
tools: ["elevenlabs", "gamma"]
featured: false
---

The prompt asked for a slow push-in while the camera orbits the character and tilts up to the sky. The result does a bit of each, the background bends as it turns, and the shot ends somewhere nobody planned. It looks busy, it does not cut against the shot before it, and regenerating gives a different kind of busy.

Camera movement is one of the easiest things to ask an AI video model for and one of the easiest things to overdo. This post covers a simple rule that keeps it under control: one move per shot, chosen on purpose, written down before you prompt.

## Why does camera movement go wrong in AI video?

Most problems come from asking for too much at once. When a prompt combines several moves, the model has to decide how to blend them, and the blend is rarely what you pictured. Background details have to stay solid while the viewpoint changes, and the more the viewpoint changes, the more chances there are for a wall, a sign or a hand to drift.

The other common problem is vagueness. "Cinematic camera movement" or "dynamic shot" leaves the choice to the model, so you get a different move on every generation. That makes it hard to plan the edit, because you do not know whether the shot will push in, pull back or drift sideways until it arrives.

## Step 1: Choose the move on the shot list

When you break the script into shots, as in [the script-to-shot-list post](/omong-studio-journal/posts/ai-video-script-to-shot-list/), add a column for camera movement. For each shot, write one move, or write "locked off" if the camera should stay still. Next to it, write why.

| Move | What it does for the viewer | Good for |
| --- | --- | --- |
| Locked off | Lets the action carry the shot | Product details, dialogue, anything that must stay readable |
| Push-in | Draws attention towards something | A reveal, a realisation, a key line |
| Pull-back | Shows more of the scene | Revealing where we are, ending a sequence |
| Pan or truck | Follows or reveals sideways | Following a walk, showing a row of things |
| Tilt | Reveals up or down | A tall object, a character standing up |
| Orbit | Shows a subject from changing angles | A hero product moment, used sparingly |

If you cannot write a reason, the shot probably does not need a move. A locked-off shot is not a failure of ambition. In a short ad, a few still shots make the moving ones feel stronger.

## Step 2: Phrase the move as one clear instruction

Put the camera instruction in its own short sentence, separate from what the subject is doing. Name the move, its direction and its pace, and say where it starts and ends if that matters:

- "Slow push-in from a medium shot to a close-up on her hands."
- "Camera locked off. She lifts the cup and looks out of the window."
- "Slow pan left following him along the shop counter."

Keep the subject's action simple when the camera moves. A walking character plus a tracking camera is already two things in motion. If the action also involves turning, picking something up and talking, consider splitting it into two shots, one moving and one still.

Avoid words that hide several moves, such as "sweeping" or "dynamic", unless you are happy to accept whatever the model chooses. If the tool you use has separate camera controls, use those rather than describing the move in the prompt, and note the setting in your generation log so the shot can be repeated.

## Step 3: Start from an approved still

Camera moves behave better when the first frame is already right. Generate and approve the starting still, then animate from it, as described in [the consistent characters post](/omong-studio-journal/posts/consistent-ai-characters-9-16-short-form/). For a push-in, compose the still a little wider than the final framing you want, so the move has somewhere to go. For a pull-back, make sure the edges of the frame contain something worth revealing, or the model will have to invent it.

For product shots, the product reference pack from [the reference pack post](/omong-studio-journal/posts/ai-product-video-reference-pack/) matters even more when the camera moves, because a changing angle shows sides of the product that a still frame hides.

## Step 4: Check moves across the sequence

A good move in isolation can still fight the shots around it. Before generating the batch, read the camera column from top to bottom:

1. **Direction.** If one shot pans left and the next pans right, the cut can feel like a jolt. Matching or continuing directions usually cut more smoothly.
2. **Pace.** A fast move followed by a very slow one feels uneven unless the change is the point.
3. **Rhythm.** Alternating moving and still shots gives the eye somewhere to rest.
4. **Screen direction.** The rules in [the shot continuity post](/omong-studio-journal/posts/ai-video-shot-continuity-cuts/) still apply. A camera move should not flip which side of the frame a character is facing between cuts.

If the shot plan has to go to a client before generating, [[tool:gamma|Gamma]] can turn the shot list, camera column included, into a short deck that is easier to approve than a spreadsheet.

## How long should a moving shot be?

As long as the shot list says, and no longer. Moving shots are where drift tends to build up, so plan them to the length the edit actually needs rather than generating long and trimming later. Timing comes from the voiceover: a scratch read per line, for example from a saved voice in [[tool:elevenlabs|ElevenLabs]], tells you how long each shot has to hold before you prompt it. If a move needs more time than the line allows, slow the move or cut it, rather than stretching the shot.

## When should the camera stay still?

When the viewer has to read something. Product labels, on-screen text, a price, a face delivering an important line: all of these are easier to take in when the frame is steady. A locked-off shot is also the safer choice for any shot that has drifted on previous attempts. If a moving version keeps warping, try the same shot still, and move the energy into the cut instead.

## A camera movement checklist

- [ ] Every shot on the list has one move or "locked off"
- [ ] Each move has a written reason
- [ ] The camera instruction is a separate, specific sentence in the prompt
- [ ] Subject action is simple when the camera moves
- [ ] The starting still is approved and composed for the move
- [ ] Directions and pace make sense from shot to shot
- [ ] Camera settings are recorded in the generation log
- [ ] Shots that must be read are locked off

## Where kits fit

The [Cinematic AI MV & Suno v6 Prompt Vault](https://lozzy36.gumroad.com/l/ai-mv-suno-prompt-vault) organises its shot libraries by camera move, which makes it a quick starting point when filling in the camera column. For product spots, the [AI Product Commercial & 3D Asset Prompt Studio](https://lozzy36.gumroad.com/l/product-commercial-3d-studio) has a shot-list builder and lighting prompts that suit slow product moves and locked-off detail shots.

## Move less, on purpose

Camera movement is a tool for directing attention, and like any tool it works best when it is used for a reason. Decide the move on the shot list, ask for it in one clear sentence, and let the still shots do their share of the work. The edit will be calmer, the shots will cut together, and the moves you keep will mean something.
