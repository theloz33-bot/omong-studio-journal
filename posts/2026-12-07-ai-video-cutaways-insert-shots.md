---
title: "Cutaways That Save the Edit: Planning Insert Shots and B-Roll for AI Video"
slug: "ai-video-cutaways-insert-shots"
date: "2026-12-07"
category: "Short-Form Production"
excerpt: "Cutaways and insert shots are the cheapest repair kit in an AI video edit. Planned on the shot list and generated as a small batch, they hide drift between hero shots, cover voiceover changes and let the edit breathe without regenerating the shots that already work."
description: "How to plan cutaways, insert shots and B-roll for AI video: what to put on the shot list, how to prompt them so they match the hero shots, how to use them in the edit and when a cutaway is the wrong fix."
summary: "Plan a small set of cutaways and insert shots on the shot list before generating, prompt them with the same look and references as the hero shots, and use them in the edit to cover drift, timing changes and revised lines instead of regenerating hero shots that already work."
tags: ["cutaways", "insert shots", "B-roll", "AI video", "editing", "shot list"]
tools: ["elevenlabs", "gamma"]
featured: false
---

The hero shot is perfect for four seconds. Then the character's hand grows an extra knuckle, or the sleeve changes colour, and the clip you need runs six seconds. Regenerating might fix it, or it might give you a new problem in a different place.

Editors working with live footage have an old answer to this: cut away. A close-up of hands, a detail of the product, a glance out of the window, then back to the main shot once the problem has passed. In AI video the same trick is even more useful, because the shots most likely to drift are long ones, and cutaways are short, simple and quick to generate.

This post covers how to plan cutaways and insert shots before you generate, how to prompt them so they belong to the same film, and how to use them in the edit.

## What is the difference between a cutaway and an insert shot?

The terms overlap, and nobody will mind if you mix them up, but the distinction helps when planning:

| Type | What it shows | Typical use |
| --- | --- | --- |
| Insert | A close detail from inside the main scene: hands, an object, a screen | Shows what the character is doing or holding |
| Cutaway | Something outside the main action: a window, a street, a reaction | Breaks up a long shot, marks time passing |
| B-roll | General supporting footage for the topic | Covers voiceover, sets the mood |

All three do the same job in an edit: they give you somewhere to go when the main shot cannot carry the time on its own.

## Why do AI edits need more cutaways than live footage?

Two reasons. First, AI shots are more reliable short than long. A two- or three-second insert of a cup being lifted asks the model for much less than a continuous shot of a person walking, talking and picking up the cup. Second, the problems in AI shots are usually local and temporary: a hand, a face turning, a background sign. If you can leave the shot for a moment, the problem often never reaches the viewer.

Cutaways also help when the client changes a line after the picture is cut. A new voiceover read is rarely the same length as the old one, and a short insert absorbs the difference without touching the hero shots.

## Step 1: Put cutaways on the shot list

Do not wait until the edit to discover you need them. When you break the script into shots, as in [the script-to-shot-list post](/omong-studio-journal/posts/ai-video-script-to-shot-list/), add a column for planned cutaways next to each hero shot. For a short ad, a handful is usually enough. Good candidates are:

- **Hands doing the action:** opening, pouring, typing, pressing.
- **The product or object in detail:** the texture, the cap, the screen.
- **The place:** a window, a doorway, an empty corner of the set.
- **A reaction:** a face listening rather than speaking, which hides lip sync.
- **A time marker:** light changing, a kettle steaming, a simple sign that time has passed.

Mark which hero shot each cutaway belongs to, so it is generated with the same location and light.

## Step 2: Prompt them from the same look

A cutaway that looks like it came from a different film is worse than no cutaway. Reuse the hero shot's look in every insert prompt: the same lighting line, colour words and lens description. If you keep a style sheet per client, as in [the repeat-client style sheet post](/omong-studio-journal/posts/ai-video-repeat-client-style-sheet/), copy the look lines straight from it.

For product inserts, use the product reference pack from [the reference pack post](/omong-studio-journal/posts/ai-product-video-reference-pack/), so the close-up matches the product in the wide shot. For characters, keep clothing and hands consistent with the character sheet. If the insert shows only hands, describe the sleeves and any rings or nail colour, because those are what the viewer will compare.

Generate cutaways as a small batch at the same time as the hero shots, not one by one at the end. Log them in your generation log with the hero shot they belong to, so you can find and regenerate them later.

## Step 3: Use them in the edit

In the edit, cutaways have a few clear jobs:

1. **Cover drift.** Cut to the insert just before the problem appears in the hero shot, and cut back after it has passed.
2. **Join two takes.** If the best start and the best end of a hero shot come from different generations, put an insert between them. The cut is invisible because the viewer is looking at something else.
3. **Absorb timing changes.** Lengthen or shorten a cutaway when a voiceover line changes, instead of re-timing the hero shots.
4. **Hide lip sync.** Cut to a reaction or an insert during lines where the mouth movement does not match.

Keep screen direction in mind when you cut away and back. If a character is looking left before the cutaway, they should still be looking left after it. The rules in [the shot continuity post](/omong-studio-journal/posts/ai-video-shot-continuity-cuts/) apply to cutaways as much as to the main shots.

## When is a cutaway the wrong fix?

When the problem is in the moment the viewer must see. If the hero shot is the product reveal and the label drifts during the reveal, cutting away hides the reveal too. In that case regenerate, or composite the real product. A cutaway is also the wrong fix when the edit already has too many: if every second shot is an insert, the main action loses its weight, and the piece starts to feel like a slideshow.

## How do I keep the voiceover steady across cutaways?

Record the voiceover per line with one saved voice, so a line can be regenerated or re-timed without the rest of the read changing. In [[tool:elevenlabs|ElevenLabs]] a saved voice per project keeps the narrator the same across every line, which matters when cutaways have shifted the timing of the edit. If the client needs to approve the shot plan first, [[tool:gamma|Gamma]] can turn the shot list, cutaway column included, into a short deck.

## A cutaway checklist

- [ ] Each hero shot has at least one planned insert or cutaway on the shot list
- [ ] Cutaway prompts reuse the hero shot's look lines
- [ ] Product inserts use the reference pack
- [ ] Hands, sleeves and props match the hero shot
- [ ] Cutaways are logged with the hero shot they belong to
- [ ] Screen direction is the same before and after the cutaway
- [ ] The edit still feels led by the main action, not by inserts

## Where kits fit

For product work, the [AI Product Commercial & 3D Asset Prompt Studio](https://lozzy36.gumroad.com/l/product-commercial-3d-studio) has lighting and material prompts that suit close inserts, and a shot-list builder you can add a cutaway column to. For episodic shorts with a recurring character, the [AI Short-Form Character & Motion Transfer Kit](https://lozzy36.gumroad.com/l/ai-shortform-character-kit) includes a storyboard sheet where inserts can be planned per episode.

## Plan the repair kit before you need it

Cutaways are short, cheap and forgiving, and they are the first thing an editor reaches for when a shot runs out. Put them on the shot list, generate them with the same look as the hero shots, and keep them in the job folder. When a hero shot drifts in its last two seconds, you will already have somewhere to cut to.
