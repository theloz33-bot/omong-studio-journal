---
title: "The Same Bottle in Every Shot: Building a Product Reference Pack for AI Video"
slug: "ai-product-video-reference-pack"
date: "2026-12-06"
category: "Short-Form Production"
excerpt: "In AI product ads, the product is the one thing that must not drift. A small reference pack, prepared before the first generation, keeps the label, shape and colour the same across every shot and makes drifted shots easy to spot."
description: "How to prepare a product reference pack for AI video ads: clean photos from fixed angles, a written product sheet, prompt wording, a drift check on the timeline and when to composite the real product instead."
summary: "A product stays the same across AI shots when one reference pack, with clean photos from fixed angles and a short written sheet of shape, colour, label and scale, is prepared before generating and reused in every prompt, and when each shot is checked against that pack rather than against the previous shot."
tags: ["product video", "AI video", "reference images", "product ad", "consistency", "workflow"]
tools: ["elevenlabs"]
featured: false
---

A client sends a bottle of hand cream and asks for a short vertical ad. The first shot looks great. In the second, the cap has turned silver. In the third, the label has an extra line of text that nobody wrote, and the bottle is suddenly the size of a wine bottle next to the model's hand.

Characters drifting between shots is a familiar problem, and there are habits for it, such as the three-view sheets in [the consistent characters post](/omong-studio-journal/posts/consistent-ai-characters-9-16-short-form/). Products drift too, and in an ad the product is the one thing the client will check frame by frame. This post covers the reference pack that keeps it steady: what to photograph, what to write down, how to use it in prompts and how to check the result.

## Why does the product change between AI shots?

Each generation reads its prompt and references and fills in everything else. If the prompt says "a white cosmetic bottle", the model chooses the cap, the proportions and the label for you, and it may choose differently every time. Small text on a label is particularly hard to reproduce, so it tends to blur or turn into letter-shaped noise.

The fix is not a longer prompt for each shot. It is one set of references and one description, prepared once and reused in every shot, so that the model is told the same thing every time.

## Step 1: Photograph the product on purpose

Phone photos sent over a chat app are a poor starting point: mixed light, busy backgrounds and compressed files. If you can get the physical product, or ask the client for clean photos, aim for a small, consistent set.

| View | What it shows | Notes |
| --- | --- | --- |
| Front, straight on | Label layout, main colour | Camera at label height |
| Three-quarter | Shape and depth | Same light as the front |
| Side | Profile, thickness | Shows cap and base shape |
| Back | Back label, if it will be seen | Skip if never on screen |
| In hand | Real scale | A plain hand, no rings |
| Open or in use | Cap off, pump, texture | Only if the script needs it |

The table is a starting layout, not a rule. Shoot on a plain background in soft, even light, and keep the camera distance the same between views. If the product is glossy, move the light until the label is readable without a hot spot across it. Name the files by view so you can find them in a hurry.

## Step 2: Write the product sheet

Photos show the model what the product looks like. A short written sheet tells you, and the prompt, what must not change. Keep it to a few lines:

- **Shape:** for example, "tall rounded bottle, flat shoulders, short pump".
- **Colours:** body, cap, label and text, in plain words, plus the brand's colour codes if the client has supplied them.
- **Label:** the exact brand name and product name as printed, and which side faces the camera.
- **Scale:** what it is next to a hand. "Fits in one palm" is more useful to a model than a measurement.
- **Material:** matte, glossy, frosted, transparent.
- **Do not:** anything the client has ruled out, such as showing the back label or placing it next to a competitor's colour.

Keep the sheet in the job folder beside the photos. If you already keep one folder per job, as in [the project folder post](/omong-studio-journal/posts/ai-video-project-folder-backup-archive/), give it its own references subfolder. For a client you work with again, the sheet becomes part of their style sheet.

## Step 3: Use the same words in every prompt

Copy the shape, colour and material lines from the sheet into every prompt that shows the product, word for word. Use the same reference image for the same view each time instead of choosing a new favourite photo per shot.

Leave the label text out of the generated image where you can. Ask for a clean label area, or frame the shot so the label is turned slightly away, and plan to show the real label another way (see step 5). A model that is not asked to draw small text cannot misspell it.

For scale, describe the product next to something the viewer knows: a hand, a cup, a sink. In wide shots, the product often grows or shrinks, and a familiar object in frame is the easiest anchor.

## Step 4: Check each shot against the pack

When a product shot comes back, do not compare it only with the shot before it. Small changes add up when each shot is checked against its neighbour, until the last shot no longer matches the first. Put the reference photo next to the frame and check the same few points every time:

- [ ] Shape and proportions match the reference
- [ ] Cap, pump and base are the right colour and form
- [ ] Label area is clean, or the real label is used
- [ ] Scale is right next to the hand or object in frame
- [ ] Material reads correctly: matte stays matte, glass stays clear
- [ ] Nothing from the "do not" line appears

Record which point failed in your generation log, as described in [the generation log post](/omong-studio-journal/posts/ai-generation-log-regenerate-shots/). A note such as "cap silver, regenerate with side reference" saves you from repeating the same failure later. Then judge the shot in place on the timeline as well, the way the pre-delivery QC pass does it.

## When should I use the real product photo instead of generating it?

When the label must be readable, or when the client checks packaging closely, place the real product in post. Generate the scene with a clean space or a stand-in where the product goes, then composite the photographed product over it, matching light direction and adding a soft shadow. A fully generated product is fine for quick motion, wide shots and moments where the label is not the point. A composited product is safer for the hero shot and the end card.

## How do I keep the product name sounding the same in the voiceover?

Decide the pronunciation once and keep it in the product sheet, written the way it should sound. Then record every line with the same saved voice. In [[tool:elevenlabs|ElevenLabs]] a saved voice per project means the brand name in the last line matches the brand name in the first, and you can regenerate a single line without the rest of the read changing.

## Where kits fit

The [AI Product Commercial & 3D Asset Prompt Studio](https://lozzy36.gumroad.com/l/product-commercial-3d-studio) covers the product side: lighting and material prompts, and a 15/30/45s shot-list builder you can add product-sheet columns to. If the product ad uses a recurring presenter or mascot, the three-view prompts in the [AI Short-Form Character & Motion Transfer Kit](https://lozzy36.gumroad.com/l/ai-shortform-character-kit) give that character its own reference set, so both the person and the product stay put.

## The pack is the brief for the product

A reference pack is a handful of photos and a few lines of text, and it usually takes less time to make than a single round of regenerating drifted shots. Prepare it before the first prompt, reuse it in every shot, and check against it rather than against the last clip. The shots that still drift are then easy to spot and quick to fix.
