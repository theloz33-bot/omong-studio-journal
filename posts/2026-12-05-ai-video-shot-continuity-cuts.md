---
title: "Shots That Cut Together: Screen Direction, Eyelines and Match Cuts for AI Video"
slug: "ai-video-shot-continuity-cuts"
date: "2026-12-05"
category: "Short-Form Production"
excerpt: "AI shots that look great on their own often jump when placed side by side. Deciding screen direction, eyelines and cut points in the shot list, before generating, is what makes separate generations read as one scene."
description: "How to make separately generated AI video shots cut together: keep screen direction, match eyelines, plan action and motion cuts, and check continuity on the timeline before regenerating."
summary: "Separately generated AI shots cut together when the shot list fixes screen direction, eyeline and the action each shot starts and ends on before any prompt is written, and when every questionable cut is judged on the timeline next to its neighbours rather than as a single clip."
tags: ["continuity", "editing", "match cut", "screen direction", "AI video", "shot list", "workflow"]
tools: ["elevenlabs"]
featured: false
---

You have eight shots for a short ad, and each one looks right. The character walks well, the light is good, the product is sharp. Then you drop them on the timeline and the scene falls apart: she walks left in one shot and right in the next, looks up at someone who is standing beside her, and picks up a cup that was already in her hand.

None of these are generation failures. Each clip was generated on its own, and nothing told the model what came before or after it. This post covers the few continuity rules that do most of the work, and where to write them down so they reach every prompt.

## Why do AI shots jump when they are cut together?

Every generation starts from nothing but its prompt and references. A model has no idea which way the previous shot was moving, where the other character was standing, or what state the props were left in. If those things are not in the prompt, each shot makes its own choice, and the choices rarely agree.

The fix is to decide those things once, in the shot list, and copy them into each prompt. If your shot list already has a row per shot, as described in [the script-to-shot-list post](/omong-studio-journal/posts/ai-video-script-to-shot-list/), continuity is a few extra columns.

## Rule 1: Keep screen direction

Screen direction is the side of the frame a subject moves toward or faces. If a character leaves a shot moving to the right, the audience expects her to enter the next one moving to the right as well. Flip it and she appears to have turned around.

- **Pick a direction for each journey.** "Home to station: left to right" is enough. Write it in the notes column for every shot in that journey.
- **Put it in the prompt in plain words.** "Walking from frame left to frame right" is clearer to most models than a vague "walking down the street".
- **Change direction on screen, not between shots.** If the story needs her to turn back, show the turn, or cut away to a neutral shot first.

A head-on or straight-away shot, where the subject moves toward or away from the camera, is neutral. It is a useful bridge when you need to change direction between two sections.

## Rule 2: Match eyelines in conversations

When two people talk in separate shots, one should look slightly to one side of the lens and the other toward the opposite side, so that they seem to look at each other across the cut. If both look the same way, they appear to be talking to someone off screen.

Draw a simple floor plan: where each person stands and where the camera is for each shot. Keep every camera position on one side of the line between the two characters. Then the prompt for each close-up states which side of frame the person is looking toward, and whether they are looking up or down at the other.

For recurring characters, keep the eyeline notes next to the character reference in the same row.

## Rule 3: Decide where each shot starts and ends

A cut on action, where one shot ends partway through a movement and the next shot finishes it, hides the join better than a cut between two still moments. For that to work, the outgoing shot and the incoming shot have to agree on the movement.

| # | Starts on | Ends on | Direction | Cut type |
| --- | --- | --- | --- | --- |
| 4 | Hand reaching for door | Door half open | Left to right | Cut on action |
| 5 | Door half open | Character steps through | Left to right | Cut on action |
| 6 | Street, empty | Character enters frame | Left to right | Straight cut |

The table is an example layout. The point is that row 4 ends where row 5 begins, and both rows say so. When you write the prompts, describe the starting pose of each shot as well as the action, and generate a little extra at the head and tail so there is room to find the exact cut frame.

## Rule 4: Track props and states

Small things break continuity fastest: a cup that changes hands, a coat that is open in one shot and buttoned in the next, a screen that is lit and then dark. Add a short "state" note to each row: what is in the character's hands, what they are wearing and how, and any prop that has changed since the last shot.

If you keep a generation log, as in [the generation log post](/omong-studio-journal/posts/ai-generation-log-regenerate-shots/), record the state note alongside the prompt. When a shot has to be regenerated later, the state comes with it.

## Rule 5: Let sound carry the join

A cut that is slightly rough in picture often feels fine when the sound runs across it. Letting the ambience of the next shot start a moment early, or letting a line of dialogue continue over the cut, gives the viewer one continuous event instead of two clips.

This is also why the voiceover should be timed before shots are generated. A scratch read in [[tool:elevenlabs|ElevenLabs]] tells you where the line breaks fall, and cut points placed on those breaks or deliberately across them are easier to plan than cuts placed by guesswork. For bed and voice prompts and a mastering playbook to finish that layer, the [Podcast & Faceless YouTube Audio Production Kit](https://lozzy36.gumroad.com/l/podcast-faceless-audio-kit) covers the audio side.

## How do I check continuity before regenerating a shot?

Watch the shot in place on the timeline, with the shot before and after it, at full speed and with sound. A shot that looks wrong on its own may cut fine in context, and a shot that looks perfect alone may be the one that breaks the sequence. Only regenerate after you can name which rule the cut breaks: direction, eyeline, action, or state.

## What if a shot breaks continuity and cannot be regenerated?

Use a cutaway. A neutral insert, a reaction or a detail of the location placed between the two shots resets the viewer's sense of direction and state. This is what the cover shots in your shot list are for. Mirroring a clip horizontally is another option for a wrong direction, but it also flips any text, logos and asymmetric details, so check the whole frame before using it.

## Continuity columns to add to the shot list

- [ ] Screen direction for every moving subject
- [ ] Eyeline side, and up or down, for every close-up in a conversation
- [ ] Starting pose and ending pose per shot
- [ ] Cut type into the next shot
- [ ] State note: hands, clothing, props
- [ ] Cover shots marked for each sequence

## Where kits fit

For music-video and ad work, a prompt library organised by camera move makes it easier to keep framing and movement consistent across rows. The [Cinematic AI MV & Suno v6 Prompt Vault](https://lozzy36.gumroad.com/l/ai-mv-suno-prompt-vault) is arranged that way. For product spots, the 15/30/45s shot-list builder in the [AI Product Commercial & 3D Asset Prompt Studio](https://lozzy36.gumroad.com/l/product-commercial-3d-studio) gives you a row structure to add these columns to.

## The habit that matters

Continuity is a handful of decisions written into the shot list and copied into every prompt. Once direction, eyeline, start and end, and state are on the page, separate generations have a fair chance of reading as one scene, and the shots that still break are easy to name and redo.
