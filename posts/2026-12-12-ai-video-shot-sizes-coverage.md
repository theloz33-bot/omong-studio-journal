---
title: "Wide, Medium, Close: Planning Shot Sizes So an AI Video Sequence Reads"
slug: "ai-video-shot-sizes-coverage"
date: "2026-12-12"
category: "Short-Form Production"
excerpt: "A sequence made of shots that are all the same size feels flat, and jumping between two similar framings looks like a mistake. Decide the shot size for every line of the shot list before generating, change it by a clear step between cuts, and save close-ups for the moments that matter."
description: "How to plan shot sizes for AI video: wide, medium and close-up shots, when to use each, how to vary framing between cuts, and how to write shot size into prompts and the shot list."
summary: "Give every shot on the list a deliberate size, change framing by a clear step from one cut to the next, use wides to set the place, mediums to carry action and close-ups for the moments that matter, and write the size at the start of each prompt so the generator does not choose it for you."
tags: ["shot size", "AI video", "framing", "shot list", "editing"]
tools: ["elevenlabs", "gamma"]
featured: false
---

Ten shots come back from the generator and each one looks fine. Put them in a row and the sequence feels oddly flat. Look again and the reason is obvious: almost every shot is a medium shot, framed from the waist up, at roughly the same distance. Nothing establishes the place, nothing pulls the viewer in, and the cuts between two nearly identical framings look like glitches rather than edits.

Left alone, generators tend to settle on a comfortable middle distance. If you want a sequence that reads, the size of each shot has to be a decision you make on the shot list, not something the model picks.

## What is shot size?

Shot size describes how much of the subject and the surroundings fill the frame. The names vary between crews, but most edits are built from three families:

| Size | What it shows | Main job in the edit |
| --- | --- | --- |
| Wide | The whole subject and plenty of the location | Sets the place and who is where |
| Medium | The subject from roughly the waist up | Carries action, gesture and dialogue |
| Close-up | A face, a hand or a product filling the frame | Puts weight on a detail or a reaction |

There are finer steps in between, such as a medium close-up or an extreme close-up, but planning with three sizes is enough for most short-form work.

## Why does every AI shot come out the same size?

Because most prompts describe the subject and the action and say nothing about distance. "A woman pours coffee in a bright kitchen" leaves the framing open, and the model fills that gap with its own default. Reference images push in the same direction: if the starting image is a medium shot, the generated clip usually stays one.

That is why shot size has to be stated, not hoped for.

## Step 1: Assign a size to every line of the shot list

When you break a script into shots, as in [the script-to-shot-list post](/omong-studio-journal/posts/ai-video-script-to-shot-list/), add a column for size and fill it in before anything is generated. Ask what each shot is for:

- Does the viewer need to know where we are? That is a wide.
- Is something happening that needs the body and hands? That is a medium.
- Is this the line, reaction or product detail the piece is about? That is a close-up.

Reading down the size column alone is a quick test. If it says "medium, medium, medium, medium", the sequence will feel flat before you have spent a single credit.

## Step 2: Change size by a clear step between cuts

Cutting from one framing to a very similar one, the same subject from almost the same distance and angle, tends to look like a jump in the footage rather than a deliberate edit. The usual fix is to make the change obvious: wide to medium, medium to close-up, close-up back to wide.

This also helps with the continuity problems covered in [the shot continuity post](/omong-studio-journal/posts/ai-video-shot-continuity-cuts/). When the framing changes clearly, small differences between generations, such as a slightly different hand position, are much less noticeable than they are across two near-identical mediums.

## Step 3: Write the size at the start of the prompt

Put the framing first, in plain words, before the subject and action: "Wide shot of a bright kitchen, a woman at the counter pours coffee." "Close-up of hands pouring coffee into a white mug." Starting with the size gives it priority, and using the same wording every time makes the shot list and the prompts easy to match.

If you are generating from a reference image, the image matters as much as the words. A close-up reference will fight a prompt asking for a wide. Prepare references at the size you want, or generate a new starting image for the wide and close-up shots. [The product reference pack post](/omong-studio-journal/posts/ai-product-video-reference-pack/) covers keeping the product identical across those different framings.

## How do you keep a character consistent across different shot sizes?

Treat each size as its own case. A face that holds up in a close-up may lose detail in a wide, and an outfit that is clear in a wide may be cropped out of a close-up. Check the character sheet against the size: the face matters most in close-ups, the silhouette and costume in wides. [The consistent characters post](/omong-studio-journal/posts/consistent-ai-characters-9-16-short-form/) covers three-view sheets that make this easier.

## Step 4: Save close-ups for what matters

Close-ups are strong because they are rarer. If every other shot is a close-up, none of them stands out. Use them for the reaction that sells the moment, the product detail the client cares about, or the line the whole piece builds to. Inserts and detail shots from [the cutaways post](/omong-studio-journal/posts/ai-video-cutaways-insert-shots/) usually belong in this family too.

Wides need the opposite discipline. They take longer to read, so they work best near the start of a scene or when the location changes, not in the middle of a fast exchange.

## Does shot size change for vertical video?

The families stay the same, but the frame is narrow, so a wide in 9:16 holds less of the location side to side. Many short-form edits lean towards mediums and close-ups for that reason, and use height rather than width to show the place. If the same job is delivered in several shapes, plan sizes with that in mind, as in [the multi-aspect-ratio post](/omong-studio-journal/posts/ai-video-multi-aspect-ratio-deliverables/).

## Step 5: Let sound bridge the size changes

A cut from wide to close-up is a big jump for the eye. Narration and sound smooth it. If a narration line, generated per line with a saved voice in [[tool:elevenlabs|ElevenLabs]], runs across the cut, the viewer follows the voice and the change of size feels intentional. For a client review, [[tool:gamma|Gamma]] can turn the shot list, size column included, into a deck that shows how the sequence is meant to flow before anything is generated.

## A shot size checklist

- [ ] Every line on the shot list has a size: wide, medium or close-up
- [ ] The size column alone does not repeat the same size many times in a row
- [ ] Each cut changes size by a clear step
- [ ] Prompts start with the shot size in consistent wording
- [ ] Reference images match the size of the shot they are used for
- [ ] Close-ups are kept for the key reaction, line or product detail
- [ ] Wides sit where the scene starts or the location changes
- [ ] Character details are checked at each size

## Where kits fit

The [AI Short-Form Character & Motion Transfer Kit](https://lozzy36.gumroad.com/l/ai-shortform-character-kit) includes three-view character prompts and an episode storyboard sheet, a natural place to add a size column for each shot in a series. For product spots, the [AI Product Commercial & 3D Asset Prompt Studio](https://lozzy36.gumroad.com/l/product-commercial-3d-studio) has a shot-list builder for 15, 30 and 45 second commercials, where deciding which beats get the close-up of the product is most of the planning.

## Decide the frame before the generator does

Give every shot a size, change it clearly between cuts, put the size first in the prompt and keep close-ups for the moments that carry the piece. The generator will produce good images either way. Whether the sequence reads as a story depends on the framing you chose on paper.
